# Subtitle Sync

A lightweight desktop application built with Python and Kivy for displaying timed subtitles independently of a video player.

## Features

- Automatic subtitle playback based on timestamps.
- Previous, current and upcoming subtitle previews.
- Manual forward and backward navigation.
- Multiline subtitle parsing.
- Compact graphical user interface.

## Technologies

- Python
- Kivy

## How It Works

The application parses subtitle timestamps and converts them into playback intervals. Kivy's Clock scheduler updates the displayed text according to these intervals.

Navigation controls allow users to manually adjust their position during playback.

## Installation

Clone the repository.

```bash
git clone https://github.com/HarmonicHarm/subtitle-sync.git
cd subtitle-sync
```

Install Kivy.

```bash
python -m pip install kivy
```

## Usage

1. Place an SRT subtitle file in the project directory.
2. Open `subreader.py`.
3. Replace `insert file name here` with your subtitle filename.

```python
with open('subtitles.srt', 'r') as subs:
```

4. Run the application.

```bash
python subreader.py
```

## Future Improvements

- GUI-based file selection.
- Pause and resume controls.
- Adjustable timing offsets.
- Keyboard shortcuts.
- Customizable font sizes and window appearance.
