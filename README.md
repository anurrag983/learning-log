# Learning Log

## 2026-12-16 — `ffmpeg` and `qrencode`

### 1. Tools Met
- **`ffmpeg`** (`7.1`)
- **`qrencode`** (`4.1.1`)

### 2. What Each One Is For
- **`ffmpeg`:** A command-line tool that converts, trims, resizes, and extracts frames or GIFs from video and audio files.
- **`qrencode`:** A command-line tool that turns text or a web link into a scannable QR code image.

### 3. Commands That Worked
Extract one frame as a JPG (`43K`):
```bash
ffmpeg -i clip.mp4 -vframes 1 frame.jpg
```

Convert the 5-second video (`1.9M`) into a full GIF (`6.5M`):
```bash
ffmpeg -i clip.mp4 raw.gif
```

Trim the GIF to the first 2 seconds (`2.6M`):
```bash
ffmpeg -i clip.mp4 -t 2 short.gif
```

Reduce frame rate to 10 fps and scale width to 480 px (`168K`):
```bash
ffmpeg -i clip.mp4 -t 2 -vf "fps=10,scale=480:-1" final.gif
```

Generate a QR code for plain text (`296B`):
```bash
qrencode -o hello.png "hello world"
```

Generate a QR code for my Lecture 12 GitHub repo URL (`404B`):
```bash
qrencode -o loglab.png "https://github.com/anurrag983/log-lab"
```

### 4. What Broke, and What Fixed It
1. **Unsupported output extension (`ffmpeg -i clip.mp4 bad.xyz`):**
   - *Error:* `Unable to choose an output format for 'bad.xyz'; use a standard extension for the filename or specify the format manually.`
   - *Fix:* Use a real format extension like `.gif` or `.jpg` because `ffmpeg` picks the output format from the file extension.
2. **Misspelled video filter (`ffmpeg -i clip.mp4 -t 2 -vf "fpss=10,scale=480:-1" bad.gif`):**
   - *Error:* `Error parsing filterchain 'fpss=10,scale=480:-1'` / `No option name near '10'`.
   - *Fix:* Fix the spelling back to `fps=10` and wrap the `-vf` string in quotes.
3. **Empty input string (`qrencode -o fail.png ""`):**
   - *Error:* `Failed to encode the input data: Invalid argument`.
   - *Fix:* Pass non-empty text (and wrap URLs with `:` and `/` in quotes).

### 5. The Five Steps (Method for Learning Any New Tool)
1. **What is this for** — Read the docs and summarize it in one sentence in your own words.
2. **Find the shape** — Check `--help` or `-h` to see the command pattern (options, input, output).
3. **Run the smallest thing that works** — Test the simplest possible example first.
4. **Change exactly one thing** — Predict what will change, run it, and explain the difference.
5. **Break it on purpose** — Trigger an error while calm so you know how to read its error messages later.

### 6. Next Thing to Try
Combine `ffmpeg` with the `reverse` filter to make a looping forward-and-backward GIF, or adjust QR code module size with `qrencode -s` so it scans easily from across a room.

---

## 2026-12-17 — `pyfiglet` (`1.0.4`) *(plus `qrcode` & `Pillow`)*

- **What it's for:** `pyfiglet` turns plain text into large ASCII-art banners in the terminal.
- **Command that worked:** `python3 -m pip install pyfiglet` followed by `python3 -c 'import pyfiglet; print(pyfiglet.figlet_format("ANURAG", font="slant"))'`
- **What broke:** Passing an unknown font name (`font="no_such_font"`) raised `pyfiglet.FontNotFound: no_such_font` (fixed by choosing a real font like `"slant"` or omitting `font`).
- **What I'd try next:** Render a `pyfiglet` banner onto a PNG image using `Pillow`'s `ImageDraw` (and also keep using `qrcode` + `Pillow` for captioned QR cards).
