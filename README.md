#!/usr/bin/env python3
"""
Braille Art Converter & Terminal Video Player.

Конвертирует изображения и видео в Unicode Braille-арт (⠀–⣿):
  • Проигрывает видео прямо в терминале с автоподстройкой под размер окна
  • Экспортирует картинку или кадр из видео в .txt, .md (для GitHub README) или .svg
"""

from __future__ import annotations

import argparse
import html
import os
import shutil
import sys
import time
from pathlib import Path
from typing import Iterable, Sequence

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
    char_aspect: float = 0.5,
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
    threshold: int = 128,
    invert: bool = False,
    dither: bool = False,
) -> list[str]:
    """Преобразует матрицу яркости размером (rows*4) x (cols*2) в строки Брайля."""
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


def image_to_braille(
    path: Path,
    width: int | None,
    threshold: int,
    invert: bool,
    dither: bool,
) -> list[str]:
    try:
        from PIL import Image
    except ImportError as exc:
        raise SystemExit("Установите Pillow: pip install Pillow") from exc

    img = Image.open(path).convert("L")
    term = shutil.get_terminal_size((128, 40))
    cols, rows = pick_size(img.width, img.height, width or 90, term)
    resized = img.resize((cols * 2, rows * 4), Image.Resampling.LANCZOS)
    pixels = list(resized.getdata())
    w2 = cols * 2
    gray = [pixels[y * w2 : (y + 1) * w2] for y in range(rows * 4)]
    return gray_grid_to_braille(gray, cols, rows, threshold, invert, dither)


def frame_bgr_to_braille(
    frame,
    cols: int,
    rows: int,
    threshold: int,
    invert: bool,
    dither: bool,
) -> list[str]:
    import cv2

    gray_img = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    resized = cv2.resize(gray_img, (cols * 2, rows * 4), interpolation=cv2.INTER_AREA)
    return gray_grid_to_braille(resized.tolist(), cols, rows, threshold, invert, dither)


def save_output(lines: Iterable[str], out_path: Path) -> None:
    lines = list(lines)
    ext = out_path.suffix.lower()

    if ext == ".md":
        content = "```text\n" + "\n".join(lines) + "\n```\n"
    elif ext == ".svg":
        font_size = 13
        line_height = 15.5
        pad_x, pad_y = 24, 26
        cols = max((len(line) for line in lines), default=1)
        svg_w = int(pad_x * 2 + cols * font_size * 0.62)
        svg_h = int(pad_y * 2 + len(lines) * line_height)
        body = "\n".join(
            f'    <text x="{pad_x}" y="{pad_y + (i + 1) * line_height - 3:.1f}" '
            f'xml:space="preserve">{html.escape(line)}</text>'
            for i, line in enumerate(lines)
        )
        content = (
            f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {svg_w} {svg_h}" '
            f'width="{svg_w}" height="{svg_h}">\n'
            '  <rect width="100%" height="100%" rx="10" fill="#0d1117" '
            'stroke="#30363d" stroke-width="1"/>\n'
            '  <g fill="#e6edf3" font-family="ui-monospace, SFMono-Regular, Menlo, '
            f'Monaco, Consolas, monospace" font-size="{font_size}">\n'
            f"{body}\n"
            "  </g>\n"
            "</svg>\n"
        )
    else:
        content = "\n".join(lines) + "\n"

    out_path.write_text(content, encoding="utf-8")
    print(f"Сохранено: {out_path}")


def play_video(args: argparse.Namespace, path: Path) -> None:
    try:
        import cv2
    except ImportError as exc:
        raise SystemExit("Для работы с видео установите OpenCV: pip install opencv-python") from exc

    cap = cv2.VideoCapture(str(path))
    if not cap.isOpened():
        raise SystemExit(f"Не удалось открыть video: {path}")

    src_w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    src_h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    fps = args.fps or cap.get(cv2.CAP_PROP_FPS) or 24.0
    frame_delay = 1.0 / max(1.0, fps)

    if args.frame is not None or args.out is not None:
        target_frame = args.frame or 0
        cap.set(cv2.CAP_PROP_POS_FRAMES, target_frame)
        ok, frame = cap.read()
        cap.release()
        if not ok:
            raise SystemExit(f"Не удалось прочитать кадр #{target_frame} из {path}")
        term = shutil.get_terminal_size((128, 40))
        cols, rows = pick_size(src_w, src_h, args.width or 90, term)
        lines = frame_bgr_to_braille(frame, cols, rows, args.threshold, args.invert, args.dither)
        if args.out:
            save_output(lines, Path(args.out))
        else:
            print("\n".join(lines))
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

            lines = frame_bgr_to_braille(
                frame, cols, rows, args.threshold, args.invert, args.dither
            )
            rendered = "\n".join(lines)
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
        description="Конвертер изображений и видео в Braille-арт для терминала и GitHub."
    )
    p.add_argument("input", help="Путь к изображению (.png/.jpg) или видео (.mp4/.gif)")
    p.add_argument("-w", "--width", type=int, default=None, help="Ширина в символах (для GitHub лучше 80–95)")
    p.add_argument("-t", "--threshold", type=int, default=128, help="Порог яркости 0..255 (по умолчанию 128)")
    p.add_argument("--invert", action="store_true", help="Инвертировать цвета")
    p.add_argument("--dither", action="store_true", help="Включить дизеринг (Floyd–Steinberg)")
    p.add_argument("--fps", type=float, default=None, help="Переопределить FPS для видео")
    p.add_argument("--loop", action="store_true", help="Зациклить воспроизведение видео")
    p.add_argument("--frame", type=int, default=None, help="Взять конкретный кадр видео для экспорта")
    p.add_argument("-o", "--out", type=str, default=None, help="Сохранить результат в .txt, .md или .svg")
    return p.parse_args()


def main() -> None:
    args = parse_args()
    path = Path(args.input)
    if not path.exists():
        raise SystemExit(f"Файл не найден: {path}")

    if path.suffix.lower() in VIDEO_EXTS:
        play_video(args, path)
    else:
        lines = image_to_braille(path, args.width, args.threshold, args.invert, args.dither)
        if args.out:
            save_output(lines, Path(args.out))
        else:
            print("\n".join(lines))


if __name__ == "__main__":
    main()
