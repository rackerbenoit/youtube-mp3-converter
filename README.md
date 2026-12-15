# YouTube to MP3 Converter for macOS

A simple command-line tool that downloads audio from YouTube and YouTube Music and converts to MP3 format.

## Features

- Simple command-line interface
- Download from YouTube and YouTube Music
- Automatic conversion to MP3 (192kbps quality)
- Real-time download progress
- Configurable download location
- Pass URL as argument for quick downloads

## Quick Start

For experienced users who already have Homebrew, Python 3.11+, FFmpeg, and Node.js 22+ installed:

```bash
cd youtube-mp3-converter
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 youtube_mp3_cli.py
```

---

## Complete Setup Guide (New Mac)

### 1. Install Homebrew

Open Terminal (`Command + Space`, type "Terminal"):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Important:** After installation, follow the on-screen instructions to add Homebrew to your PATH. You'll need to run two commands that look like:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Close and reopen Terminal, then verify:

```bash
brew --version
```

### 2. Install Required Tools

```bash
brew install python3 ffmpeg node
```

Verify installations:

```bash
python3 --version  # Should be 3.11 or higher
node --version     # Should be v22 or higher
```

### 3. Install Python Dependencies

Navigate to the project folder:

```bash
cd /path/to/youtube-mp3-converter
```

Create a virtual environment and install yt-dlp plus its current helper dependencies, including `yt-dlp-ejs`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

When you return to the project later, activate the environment again before running the script:

```bash
source .venv/bin/activate
```

---

## Usage

### Interactive Mode

```bash
python3 youtube_mp3_cli.py
```

You'll be prompted for:
1. YouTube URL
2. Download location (press Enter for default: `~/Music/YouTube Downloads`)

### Quick Mode (URL as Argument)

```bash
python3 youtube_mp3_cli.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

### Example Session

```bash
$ python3 youtube_mp3_cli.py
============================================================
YouTube to MP3 Converter (Command Line)
============================================================

Enter YouTube URL: https://www.youtube.com/watch?v=dQw4w9WgXcQ

Download folder (press Enter for default):
[/Users/yourname/Music/YouTube Downloads]:

Downloading from: https://www.youtube.com/watch?v=dQw4w9WgXcQ
Saving to: /Users/yourname/Music/YouTube Downloads

[download] 100% of 3.50MiB in 00:02
[ffmpeg] Correcting container in "Rick Astley - Never Gonna Give You Up.webm"
[ffmpeg] Destination: Rick Astley - Never Gonna Give You Up.mp3

✓ Successfully downloaded and converted: Rick Astley - Never Gonna Give You Up
✓ Saved to: /Users/yourname/Music/YouTube Downloads
```

---

## Configuration

- **Default download location:** `~/Music/YouTube Downloads`
- **MP3 quality:** 192kbps (good balance of quality and file size)
- **Output filename:** Based on video title

---

## Troubleshooting

### Installation Issues

**"externally-managed-environment" error**
```bash
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```
The virtual environment avoids this error; don't install project dependencies into the system Python.

**"brew: command not found"**
- Homebrew isn't installed or not in PATH
- Install Homebrew (see Step 1)
- Make sure you ran the PATH commands after installation

**"pip3: command not found"**
```bash
brew install python3
```
Close and reopen Terminal after installation.

**"Could not find a version that satisfies the requirement yt-dlp"**
- Your Python version is too old (need 3.11+)
- Upgrade Python: `brew upgrade python3`
- Verify: `python3 --version`

### Runtime Issues

**"No module named 'yt_dlp'"**
```bash
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

**"FFmpeg not found"**
```bash
brew install ffmpeg
```

**"No supported JavaScript runtime could be found" or "n challenge solving failed"**
```bash
brew install node
```
Node.js **22 or newer** is required to solve YouTube's JavaScript challenges. The script detects a supported Node.js runtime automatically. If your PATH still points to an older version, upgrade Node or make a newer version available on PATH.

The `yt-dlp[default]` requirement installs `yt-dlp-ejs`, the helper package used for challenge solving.

**Download fails or video unavailable**
- Verify the URL is correct
- Check your internet connection
- Some videos may be age-restricted or region-locked
- Activate the virtual environment and update dependencies: `python3 -m pip install --upgrade -r requirements.txt`
- Ensure Node.js 22+ is installed: `node --version`

---

## Legal Notice

This tool is for personal use only. Respect copyright laws and YouTube's Terms of Service. Only download content you have permission to download or that is in the public domain.

---

## Project Structure

```
youtube-mp3-converter/
├── youtube_mp3_cli.py      # Main application
├── requirements.txt        # Python dependencies
└── README.md              # This file
```
