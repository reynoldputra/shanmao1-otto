[简体中文](README.md) | **English**

# SPIFFS Assets Builder

This script builds the SPIFFS assets partition for the ESP32 project, packing resource files into a format the device can use.

## Features

- Processes the wake word model (WakeNet Model)
- Integrates a text font file
- Processes an emoji image collection
- Generates the asset index file automatically
- Packs everything into the final `assets.bin`

## Requirements

- Python 3.6+
- The relevant resource files

## Usage

### Basic syntax

```bash
./build.py --wakenet_model <wakenet_model_dir> \
    --text_font <text_font_file> \
    --emoji_collection <emoji_collection_dir>
```

### Parameters

| Parameter | Type | Required | Description |
|------|------|------|------|
| `--wakenet_model` | Directory path | No | WakeNet model directory |
| `--text_font` | File path | No | Text font file |
| `--emoji_collection` | Directory path | No | Emoji image collection directory |

### Examples

```bash
# All parameters
./build.py \
    --wakenet_model ../../managed_components/espressif__esp-sr/model/wakenet_model/wn9_nihaoxiaozhi_tts \
    --text_font ../../components/noto-fonts/cbin/font_noto_sans_common_20_4.bin \
    --emoji_collection ../../components/noto-fonts/png/noto-color-emoji_64/

# Font file only
./build.py --text_font ../../components/noto-fonts/cbin/font_noto_sans_common_20_4.bin

# Emoji only
./build.py --emoji_collection ../../components/noto-fonts/png/noto-color-emoji_64/
```

## Workflow

1. **Create the build directory structure**
   - `build/` - main build directory
   - `build/assets/` - asset files
   - `build/output/` - output files

2. **Process the WakeNet model**
   - Copy the model files to the build directory
   - Generate `srmodels.bin` with `pack_model.py`
   - Copy the generated model file to the assets directory

3. **Process the text font**
   - Copy the font file to the assets directory
   - Supports `.bin` font files

4. **Process the emoji collection**
   - Scan the given directory for image files
   - Supports `.png` and `.gif`
   - Generate the emoji index automatically

5. **Generate the configuration files**
   - `index.json` - asset index
   - `config.json` - build configuration

6. **Pack the final assets**
   - Generate `assets.bin` with `spiffs_assets_gen.py`
   - Copy it to the build root directory

## Output files

After the build, `build/` contains:

- `assets/` - all asset files
- `assets.bin` - final SPIFFS assets file
- `config.json` - build configuration
- `output/` - intermediate output files

## Supported formats

- **Models**: `.bin` (processed by pack_model.py)
- **Fonts**: `.bin`
- **Images**: `.png`, `.gif`
- **Configuration**: `.json`

## Error handling

The script:

- Checks that source files/directories exist
- Verifies subprocess results
- Provides detailed errors and warnings

## Notes

1. Keep all the required Python scripts in the same directory
2. Use absolute resource paths, or paths relative to the script's directory
3. The build cleans up files from previous builds
4. The size of `assets.bin` is limited by the SPIFFS partition size
