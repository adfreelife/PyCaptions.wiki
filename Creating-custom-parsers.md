The following imports are likely all the necessary components for creating a custom parser that works with everything else.
```python
from pycaptions.development import CaptionsFormat, Block, BlockType, captionsDetector, captionsReader, captionsWriter
from pycaptions import MicroTime as MT
from pycaptions.styling import Styling
```

## Custom detector
To create a custom detector you need to use two decorators @staticmethod and @captionsDetector
```python
@staticmethod
@captionsDetector
def customDetector(content: str | io.IOBase) -> bool:
    # your logic here that returns True
    return False
```

## Custom reader
```python
@captionsReader
def customReader(self, content: str | io.IOBase, languages: list[str] = None, **kwargs):
    # your logic here
```

## Custom writer
extensions - variable name in `captionsFormat.save_extensions`
generator_type - name of a function in `Styling` if you don't specify you need to pass a generator*
```python
@captionsWriter({extension: str}, {generator_type: str = None}, {new_line: str = "\n"})
def customSaver(self, filename: str, languages: list[str] = None, generator: list = None, 
            file: io.FileIO = None, **kwargs):
    # defining variables, getting custom arguments...
    for text, data in generator:
        # your logic here
```

*[generator](https://docs.python.org/3/reference/expressions.html#generator-expressions) is in format (list[str], Block). It can also be just a regular list of tuples, but it's better to avoid doing it like this for performance reasons.

## Custom class
Creating a custom class derived from `CaptionsFormat` requires assigning values to three corresponding functions and importing all savers from other formats. While it's possible to import other readers and detectors, doing so will result in a `Captions` class without its conveniences.
```python
class Custom(CaptionsFormat):
    detect = staticmethod(customDetector)
    _read = customReader
    _save = customSaver

    from pycaptions.{format}.functions import {format_save_function}
```
