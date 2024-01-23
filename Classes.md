# Main
## [Captions](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/captions.py)
Generic class used to read and save any type of format, by default it saves the same format as read.

## [MicroTime](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/microTime.py)
Used for offsetting time of captions.

## [FileExtensions](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/captionsFormat.py)
Change extensions for file formats.

Example:
- Changing ttml extension from .ttml to .xml
```python
from pycaptions import save_extensions

save_extensions.TTML = ".xml"
```

## [Styling](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/styling.py)
Used to change a style that is not inline.

# Development
## [CaptionsFormat](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/captionsFormat.py)
Generic class that Captions and all specific file format classes are derived from
## [Block](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/block.py)
Stores data of specific type.
## [BlockType](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/block.py)
Stores types of blocks. A block can be of type:
- `BlockType.CAPTION` 
- `BlockType.COMMENT`
- `BlockType.STYLE`
- `BlockType.LAYOUT`
- `BlockType.METADATA`

# Specific file format
These classes avoid extra checking for reading and saving files.
- [SubRip](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/srt.py)
- [MicroDVD](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/sub.py)
- [TTML](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/ttml.py)
- [WebVTT](https://github.com/adfreelife/PyCaptions/blob/main/pycaptions/vtt.py)