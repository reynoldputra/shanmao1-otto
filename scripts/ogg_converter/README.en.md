[简体中文](README.md) | **English**

# Xiaozhi AI OGG Batch Converter

This script converts audio files in batches to the OGG format used by Xiaozhi.

It is based on the third-party Python library `ffmpeg-python` and **requires** `ffmpeg`.

It supports conversion between OGG and other audio formats, loudness adjustment and more.

## Create and activate a virtual environment

```bash
# Create the virtual environment
python -m venv venv
# Activate it
source venv/bin/activate # Mac/Linux
venv\Scripts\activate # Windows
```

## Download FFmpeg

[Download FFmpeg](https://ffmpeg.org/download.html) for your operating system. Put the `ffmpeg` executable in the script's directory, or add its directory to your `PATH` environment variable.

## Install the dependency

Run this in the virtual environment:

```bash
pip install ffmpeg-python
```

## Run the script

```bash
python xiaozhi_ogg_converter.py
```
