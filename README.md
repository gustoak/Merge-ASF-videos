# 📄 ASF Video Merger

A Python script to **merge all `.ASF` video files** from a directory into a single video file using **FFmpeg**. Fast, efficient, and compatible with videos using the same codec.

---

## 📝 Description

This project provides a Python script to merge all `.ASF` video files from a directory into a single video file. The process uses **FFmpeg**, ensuring speed and compatibility with videos using the same codec.

---

## ⚙️ Prerequisites

### Python 3
Download and install: [Python Downloads](https://www.python.org/downloads/)

Verify installation in PowerShell:

```powershell
python --version
```

### FFmpeg
Download the full build for Windows: [FFmpeg Downloads](https://ffmpeg.org/download.html)  
Extract it to `C:\ffmpeg` (or any folder you prefer) and **add `C:\ffmpeg\bin` to your system PATH**.

Test in PowerShell:

```powershell
ffmpeg -version
```

### Python Libraries
This script uses the built-in `os` and `subprocess` modules.  
No external packages are required, but optionally you can use `moviepy`:

```powershell
pip install moviepy
```

---

## 🚀 Usage

1. Place all `.ASF` videos in a single directory.
2. Update the Python script with your paths:

```python
input_dir = r"C:\path\to\your\ASF_videos"
output_file = r"C:\path\to\your\ASF_videos\merged_video.asf"
```

3. Run the script from PowerShell:

```powershell
python merge_asf_videos.py
```

---

## 🐍 Python Script

```python
import os
import subprocess

# Directory containing ASF videos
input_dir = r"C:\path\to\your\ASF_videos"
output_file = r"C:\path\to\your\ASF_videos\merged_video.asf"

# Create a temporary file list for FFmpeg
file_list = "file_list.txt"
with open(file_list, "w", encoding="utf-8") as f:
    for file in sorted(os.listdir(input_dir)):
        if file.lower().endswith(".asf"):
            full_path = os.path.join(input_dir, file)
            f.write(f"file '{full_path}'\n")

# FFmpeg command to concatenate videos
cmd = [
    "ffmpeg",
    "-f", "concat",
    "-safe", "0",
    "-i", file_list,
    "-c", "copy",
    output_file
]

# Execute the command
subprocess.run(cmd, shell=True)

print("✅ Videos successfully merged into:", output_file)
```

---

## ⚠️ Notes

- The `.ASF` files must have the **same codec, resolution, and frame rate** for `-c copy` to work.
- If the videos are incompatible, re-encoding is required:

```python
cmd = [
    "ffmpeg",
    "-f", "concat",
    "-safe", "0",
    "-i", file_list,
    "-c:v", "libx264", "-crf", "23", "-preset", "fast",
    "-c:a", "aac",
    output_file
]
```

- Some warnings about timestamps may appear, but the output video will play normally in most players.

---

## ✅ Example Output

```
Videos successfully merged into: C:\path\to\your\ASF_videos\merged_video.asf
```

---

This README is **ready to use on GitHub**, but can be further enhanced with badges, GIFs, or example folder structures for a polished presentation.

