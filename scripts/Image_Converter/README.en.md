[简体中文](README.md) | **English**

# LVGL Image Conversion Tools

This directory contains two Python scripts for processing images and converting them to LVGL format:

## 1. LVGLImage (LVGLImage.py)

The [LVGLImage.py](https://github.com/lvgl/lvgl/blob/master/scripts/LVGLImage.py) conversion script from the [official LVGL repository](https://github.com/lvgl/lvgl).

## 2. LVGL image conversion tool (lvgl_tools_gui.py)

Calls `LVGLImage.py` to convert images to LVGL format in batches. It can be used to change Xiaozhi's default expressions; see [this video tutorial (Chinese)](https://www.bilibili.com/video/BV12FQkYeEJ3/).

### Features

- Graphical interface
- Batch image conversion
- Detects the image format and chooses the best color format automatically
- Multiple resolutions

### Usage

Create a virtual environment:

```bash
# Create the venv
python -m venv venv
# Activate it
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate      # Windows
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the conversion tool:

```bash
# Activate the environment
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate      # Windows
# Run
python lvgl_tools_gui.py
```
