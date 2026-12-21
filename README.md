#!/usr/bin/env python3
"""
Braille Art Converter & Terminal Video Player.

Конвертирует изображения и видео в Unicode Braille-арт (⠀–⣿):
  • Проигрывает видео прямо в терминале с автоподстройкой под размер окна
  • Экспортирует картинку или кадр из видео в:
      - .svg — реалистичный светящийся векторный Braille-арт (не зависит от шрифтов ОС!)
      - .md  — готовый блок кода для GitHub README
      - .txt — чистый Unicode Braille текст
"""

from __future__ import annotations

import argparse
import os
import shutil
import sys
import time
from pathlib import Path
from typing import Sequence

BRAILLE_BITS = (
    (0, 0, 0x01),
    (0, 1, 0x02),
    (0, 2, 0x04),
    (0, 3, 0x40),
    (1, 0, 0x08),
    (1, 1, 0x10),
    (1, 2, 0x20),
    (1, 3, 0x80),
)

VIDEO_EXTS = {".mp4", ".mov", ".avi", ".mkv", ".webm", ".m4v", ".gif"}


def pick_size(
    src_w: int,
    src_h: int,
    width: int | None,
    term_size: os.terminal_size,
    char_aspect: float = 0.46,
) -> tuple[int, int]:
    """Подбирает (cols, rows) в символах терминала с сохранением пропорций."""
    if width is not None:
        cols = max(8, width)
        rows = max(4, int(round(cols * (src_h / src_w) * char_aspect)))
        return cols, rows

    max_cols = max(16, term_size.columns - 1)
    max_rows = max(8, term_size.lines - 1)

    cols = max_cols
    rows = int(round(cols * (src_h / src_w) * char_aspect))
    if rows > max_rows:
        rows = max_rows
        cols = max(8, int(round(rows / ((src_h / src_w) * char_aspect))))
    return cols, max(4, rows)


def _floyd_steinberg(gray: list[list[float]], threshold: int) -> list[list[bool]]:
    h = len(gray)
    w = len(gray[0]) if h else 0
    buf = [row[:] for row in gray]
    out = [[False] * w for _ in range(h)]
    for y in range(h):
        for x in range(w):
            old = buf[y][x]
            new = 255.0 if old >= threshold else 0.0
            out[y][x] = new > 0
            err = old - new
            if x + 1 < w:
                buf[y][x + 1] += err * (7 / 16)
            if y + 1 < h:
                if x > 0:
                    buf[y + 1][x - 1] += err * (3 / 16)
                buf[y + 1][x] += err * (5 / 16)
                if x + 1 < w:
                    buf[y + 1][x + 1] += err * (1 / 16)
    return out


def gray_grid_to_braille(
    gray: Sequence[Sequence[float]],
    cols: int,
    rows: int,
    threshold: int = 100,
    invert: bool = False,
    dither: bool = False,
) -> list[str]:
    """Преобразует матрицу яркости (rows*4) x (cols*2) в строки Unicode Брайля."""
    if dither:
        bits_grid = _floyd_steinberg([list(r) for r in gray], threshold)
        if invert:
            bits_grid = [[not v for v in r] for r in bits_grid]
    else:
        if invert:
            bits_grid = [[px < threshold for px in r] for r in gray]
        else:
            bits_grid = [[px >= threshold for px in r] for r in gray]

    lines: list[str] = []
    for r in range(rows):
        y0 = r * 4
        chars: list[str] = []
        for c in range(cols):
            x0 = c * 2
            mask = 0
            for dx, dy, bit in BRAILLE_BITS:
                if bits_grid[y0 + dy][x0 + dx]:
                    mask |= bit
            chars.append(chr(0x2800 | mask))
        lines.append("".join(chars))
    return lines


def render_realistic_svg(
    gray: Sequence[Sequence[float]],
    cols: int,
    rows: int,
    threshold: int = 80,
    invert: bool = False,
) -> str:
    """Генерирует векторный SVG с точными пропорциями Windows Terminal и свечением."""
    cell_w, cell_h = 7.2, 15.4
    pad_x, pad_y = 22.0, 20.0
    vb_w = int(round(pad_x * 2 + cols * cell_w))
    vb_h = int(round(pad_y * 2 + rows * cell_h))
    disp_w = min(780, vb_w)
    disp_h = int(round(disp_w * (vb_h / vb_w)))

    dot_w, dot_h = 2.45, 2.55
    dx_pos = (0.85, 3.90)
    dy_pos = (1.60, 4.65, 7.70, 10.75)

    tiers: dict[int, list[str]] = {0: [], 1: [], 2: [], 3: []}
    for r in range(rows):
        y0 = r * 4
        for c in range(cols):
            x0 = c * 2
            for dx, dy, _ in BRAILLE_BITS:
                px = float(gray[y0 + dy][x0 + dx])
                if invert:
                    px = 255.0 - px
                if px < threshold:
                    continue
                b = min(1.0, max(0.35, (px - threshold * 0.75) / max(1.0, 240.0 - threshold * 0.75)))
                t = 0 if b < 0.55 else (1 if b < 0.75 else (2 if b < 0.90 else 3))
                x = pad_x + c * cell_w + dx_pos[dx]
                y = pad_y + r * cell_h + dy_pos[dy]
                tiers[t].append(f"M{x:.1f},{y:.1f}h{dot_w:.2f}v{dot_h:.2f}h-{dot_w:.2f}z")

    tier_styles = [
        ("#7b8494", "0.70"),
        ("#b6c0cf", "0.86"),
        ("#e1e7f0", "0.95"),
        ("#ffffff", "1.00"),
    ]
    path_elems: list[str] = []
    glow_elems: list[str] = []
    for t in range(4):
        if not tiers[t]:
            continue
        d = "".join(tiers[t])
        color, op = tier_styles[t]
        path_elems.append(f'    <path d="{d}" fill="{color}" fill-opacity="{op}"/>')
        if t >= 2:
            glow_elems.append(f'    <path d="{d}" fill="#dce9ff" fill-opacity="0.32"/>')

    return (
        f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {vb_w} {vb_h}" '
        f'width="{disp_w}" height="{disp_h}">\n'
        "  <defs>\n"
        '    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">\n'
        '      <stop offset="0%" stop-color="#0b0c10"/>\n'
        '      <stop offset="50%" stop-color="#111319"/>\n'
        '      <stop offset="100%" stop-color="#090a0e"/>\n'
        "    </linearGradient>\n"
        '    <filter id="glow" x="-5%" y="-5%" width="110%" height="110%">\n'
        '      <feGaussianBlur stdDeviation="2.2"/>\n'
        "    </filter>\n"
        "  </defs>\n"
        '  <rect width="100%" height="100%" rx="10" fill="url(#bg)" stroke="#242933" stroke-width="1"/>\n'
        '  <g filter="url(#glow)">\n'
        + "\n".join(glow_elems)
        + "\n  </g>\n"
        '  <g shape-rendering="geometricPrecision">\n'
        + "\n".join(path_elems)
        + "\n  </g>\n"
        "</svg>\n"
    )


def save_output(
    gray: Sequence[Sequence[float]],
    cols: int,
    rows: int,
    args: argparse.Namespace,
    out_path: Path,
) -> None:
    ext = out_path.suffix.lower()
    if ext == ".svg":
        content = render_realistic_svg(gray, cols, rows, args.threshold, args.invert)
    else:
        lines = gray_grid_to_braille(gray, cols, rows, args.threshold, args.invert, args.dither)
        if ext == ".md":
            content = "```text\n" + "\n".join(lines) + "\n```\n"
        else:
            content = "\n".join(lines) + "\n"
    out_path.write_text(content, encoding="utf-8")
    print(f"Сохранено: {out_path}")


def process_image(args: argparse.Namespace, path: Path) -> None:
    try:
        from PIL import Image
    except ImportError as exc:
        raise SystemExit("Установите Pillow: pip install Pillow") from exc

    img = Image.open(path).convert("L")
    term = shutil.get_terminal_size((128, 40))
    cols, rows = pick_size(img.width, img.height, args.width or 127, term)
    resized = img.resize((cols * 2, rows * 4), Image.Resampling.LANCZOS)
    pixels = list(resized.getdata())
    w2 = cols * 2
    gray = [pixels[y * w2 : (y + 1) * w2] for y in range(rows * 4)]

    if args.out:
        save_output(gray, cols, rows, args, Path(args.out))
    else:
        lines = gray_grid_to_braille(gray, cols, rows, args.threshold, args.invert, args.dither)
        print("\n".join(lines))


def play_video(args: argparse.Namespace, path: Path) -> None:
    try:
        import cv2
    except ImportError as exc:
        raise SystemExit("Для видео установите OpenCV: pip install opencv-python") from exc

    cap = cv2.VideoCapture(str(path))
    if not cap.isOpened():
        raise SystemExit(f"Не удалось открыть video: {path}")

    src_w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    src_h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    fps = args.fps or cap.get(cv2.CAP_PROP_FPS) or 24.0
    frame_delay = 1.0 / max(1.0, fps)

    def frame_to_gray(frame, c: int, r: int) -> list[list[int]]:
        g = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        return cv2.resize(g, (c * 2, r * 4), interpolation=cv2.INTER_AREA).tolist()

    if args.frame is not None or args.out is not None:
        target = args.frame or 0
        cap.set(cv2.CAP_PROP_POS_FRAMES, target)
        ok, frame = cap.read()
        cap.release()
        if not ok:
            raise SystemExit(f"Не удалось прочитать кадр #{target} из {path}")
        term = shutil.get_terminal_size((128, 40))
        cols, rows = pick_size(src_w, src_h, args.width or 127, term)
        gray = frame_to_gray(frame, cols, rows)
        if args.out:
            save_output(gray, cols, rows, args, Path(args.out))
        else:
            print("\n".join(gray_grid_to_braille(gray, cols, rows, args.threshold, args.invert, args.dither)))
        return

    term = shutil.get_terminal_size((128, 40))
    cols, rows = pick_size(src_w, src_h, args.width, term)
    prev = ""
    n = 0

    sys.stdout.write("\x1b[?25l\x1b[2J")
    sys.stdout.flush()
    try:
        while True:
            t0 = time.perf_counter()
            ok, frame = cap.read()
            if not ok:
                if args.loop:
                    cap.set(cv2.CAP_PROP_POS_FRAMES, 0)
                    continue
                break
            n += 1

            if args.width is None:
                current_term = shutil.get_terminal_size((128, 40))
                new_cols, new_rows = pick_size(src_w, src_h, None, current_term)
                if (new_cols, new_rows) != (cols, rows):
                    cols, rows = new_cols, new_rows
                    prev = ""
                    sys.stdout.write("\x1b[2J")

            gray = frame_to_gray(frame, cols, rows)
            rendered = "\n".join(
                gray_grid_to_braille(gray, cols, rows, args.threshold, args.invert, args.dither)
            )
            if rendered != prev:
                sys.stdout.write("\x1b[H" + rendered)
                sys.stdout.flush()
                prev = rendered

            sleep_for = frame_delay - (time.perf_counter() - t0)
            if sleep_for > 0:
                time.sleep(sleep_for)
    except KeyboardInterrupt:
        pass
    finally:
        cap.release()
        sys.stdout.write("\x1b[?25h\n")
        sys.stdout.flush()


def parse_args() -> argparse.Namespace:
    p = argparse.ArgumentParser(
        description="Конвертер изображений и видео в реалистичный Braille-арт для терминала и GitHub."
    )
    p.add_argument("input", help="Путь к изображению (.png/.jpg) или видео (.mp4/.gif)")
    p.add_argument("-w", "--width", type=int, default=None, help="Ширина в символах (по умолчанию 127)")
    p.add_argument("-t", "--threshold", type=int, default=80, help="Порог яркости 0..255 (по умолчанию 80)")
    p.add_argument("--invert", action="store_true", help="Инвертировать цвета")
    p.add_argument("--dither", action="store_true", help="Дизеринг (Floyd–Steinberg) для .txt/.md")
    p.add_argument("--fps", type=float, default=None, help="Переопределить FPS для видео")
    p.add_argument("--loop", action="store_true", help="Зациклить воспроизведение видео")
    p.add_argument("--frame", type=int, default=None, help="Выбрать конкретный кадр видео для экспорта")
    p.add_argument("-o", "--out", type=str, default=None, help="Сохранить в .svg (реалистичный), .md или .txt")
    return p.parse_args()


def main() -> None:
    args = parse_args()
    path = Path(args.input)
    if not path.exists():
        raise SystemExit(f"Файл не найден: {path}")

    if path.suffix.lower() in VIDEO_EXTS:
        play_video(args, path)
    else:
        process_image(args, path)


if __name__ == "__main__":
    main()
