[简体中文](README.md) | **English**

# P3 Audio Conversion and Playback Tools

This directory contains Python scripts for working with P3 audio files:

## 1. Audio conversion tool (convert_audio_to_p3.py)

Converts ordinary audio files to P3 format (a stream of 4-byte headers and Opus packets) and normalizes their loudness.

### Usage

```bash
python convert_audio_to_p3.py <input audio file> <output P3 file> [-l LUFS] [-d]
```

The optional `-l` sets the target loudness for normalization, -16 LUFS by default. The optional `-d` disables loudness normalization.

Using `-d` is recommended if any of the following applies to the input:
- The audio is very short
- Its loudness has already been adjusted
- It comes from the default TTS (the TTS currently used by Xiaozhi already defaults to -16 LUFS)

For example:

```bash
python convert_audio_to_p3.py input.mp3 output.p3
```

## 2. P3 playback tool (play_p3.py)

Plays P3 audio files.

### Features

- Decodes and plays P3 audio files
- Fades out at the end of playback or on user interruption to avoid pops
- Takes the file to play as a command-line argument

### Usage

```bash
python play_p3.py <P3 file path>
```

For example:

```bash
python play_p3.py output.p3
```

## 3. P3 to audio tool (convert_p3_to_audio.py)

Converts P3 files back to ordinary audio files.

### Usage

```bash
python convert_p3_to_audio.py <input P3 file> <output audio file>
```

The output file name must have an extension.

For example:

```bash
python convert_p3_to_audio.py input.p3 output.wav
```

## 4. Audio/P3 batch conversion tool

A graphical tool for batch conversion from audio to P3 and from P3 to audio.

![Batch conversion tool](./img/img.png)

### Usage

```bash
python batch_convert_gui.py
```

## Installing dependencies

Install the required Python libraries before using these scripts:

```bash
pip install librosa opuslib numpy tqdm sounddevice pyloudnorm soundfile
```

Or use the provided requirements.txt:

```bash
pip install -r requirements.txt
```

## P3 format

P3 is a simple streaming audio format:
- Each audio frame consists of a 4-byte header and one Opus-encoded packet
- Header format: [1 byte type, 1 byte reserved, 2 bytes length]
- The sample rate is fixed at 16000Hz, mono
- Each frame is 60ms long
