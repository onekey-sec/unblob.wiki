## Handler Asbtract Class

Every handler inherits from the abstract class `Handler` located in [unblob/models.py](https://github.com/onekey-sec/unblob/blob/main/unblob/models.py#L157):

```python
class Handler(abc.ABC):
    """A file type handler is responsible for searching, validating and "unblobbing" files from Blobs."""

    NAME: str
    PATTERNS: str
    # We need this, because not every match reflects the actual start
    # (e.g. tar magic is in the middle of the header)
    PATTERN_MATCH_OFFSET: int = 0

    EXTRACTOR: Optional[Extractor]

    @classmethod
    def get_dependencies(cls):
        """Returns external command dependencies needed for this handler to work."""
        if cls.EXTRACTOR:
            return cls.EXTRACTOR.get_dependencies()
        return []

    @abc.abstractmethod
    def calculate_chunk(
        self, file: io.BufferedIOBase, start_offset: int
    ) -> Optional[ValidChunk]:
        """Calculate the Chunk offsets from the Blob and the file type headers."""

    def extract(self, inpath: Path, outdir: Path):
        if self.EXTRACTOR is None:
            logger.debug("Skipping file: no extractor.", path=inpath)
            raise ExtractError()
        # We only extract every blob once, it's a mistake to extract the same blob again
        outdir.mkdir(parents=True, exist_ok=False)
        self.EXTRACTOR.extract(inpath, outdir)
```

The Handler class defines the following attributes:

- `NAME` - a unique name for this handler, this value will be appended at the end of carved out chunks
- `PATTERNS` - an array of Hyperscan rules
- `PATTERN_MATCH_OFFSET` - an offset from the Yara match to the actual start offset, this happens when the magic is not the first field in a file header
- `EXTRACTOR` - an optional Extractor value, it can be set to None if the handler is supposed to only carve files

It also defines the following functions:

- `get_dependencies` - return the extractor dependencies, this helps unblob keep track of third party dependencies
- `calculate_chunk` - this is the function that needs to be overridden in your handler. It receives a `file` object and the effective `start_offset` of your chunk, this is where you implement the logic to compute the `end_offset` and return a `ValidChunk` object. 

## StructHandler Class

`StructHandler` is a specialized subclass of `Handler` that provides a structure parsing API based on the `dissect.cstruct` library:

```python
class StructHandler(Handler):
    C_DEFINITIONS: str
    # A struct from the C_DEFINITIONS used to parse the file's header
    HEADER_STRUCT: str

    def __init__(self):
        self._struct_parser = StructParser(self.C_DEFINITIONS)

    @property
    def cparser_le(self):
        return self._struct_parser.cparser_le

    @property
    def cparser_be(self):
        return self._struct_parser.cparser_be

    def parse_header(self, file: io.BufferedIOBase, endian=Endian.LITTLE):
        header = self._struct_parser.parse(self.HEADER_STRUCT, file, endian)
        logger.debug("Header parsed", header=header, _verbosity=3)
        return header
```

This class defines two new attributes:

1. `C_DEFINITIONS` - a string holding one or multiple structures definitions in C, which will be used to parse the format.
2. `HEADER_STRUCT` - the name of your C structure that you'll use to parse the format header.

It also expose a new function:

- `parse_header` - it will parse the file from the current offset in `endian` endianness into a `HEADER_STRUCT` structure using the `HEADER_STRUCT` structure defined in `C_DEFINITIONS`.

If you need to parse structure using different endianness, the class expose two properties:

- `cparser_le` - dissect.cstruct parser configured in little endian
- `cparser_be` - dissect.cstruct parser configured in big endian

#### A note on C_DEFINITIONS

We follow the following standard to define structs:

```C
typedef struct my_struct {
  uint8 whatever;
} my_struct_t;
```

## Handler Implementation Demonstration

Let's imagine that we have a custom file format that always starts with the magic `UNBLOB!!`, followed by the size of the file (header included) as an unsigned 32 bit integer.

First, we create a file in `unblob/handlers/archive/unblob.py` and write the skeleton of our handler. We need to match on our custom magic so we write 

```python
class UnblobHandler(StructHandler):
    NAME = "unblob"

    PATTERNS = r""""""
    C_DEFINITIONS= r""
    HEADER_STRUCT= ""
    EXTRACTOR = None

    def calculate_chunk(
        self, file: io.BufferedIOBase, start_offset: int
    ) -> Optional[ValidChunk]:
        return
```

To find the right offset, we need to match on the `UNBLOB!!` magic, so we add our yara rule:

```python
class UnblobHandler(StructHandler):
    NAME = "unblob"

    PATTERNS = [
        HexString("55 4E 42 4C 4F 42 21 21"),  # "UNBLOB!!"
    ]

    C_DEFINITIONS= r""
    HEADER_STRUCT= ""
    EXTRACTOR = None

    def calculate_chunk(
        self, file: io.BufferedIOBase, start_offset: int
    ) -> Optional[ValidChunk]:
        return
```

Then we need to parse the header, so we define a C structure in `C_DEFINITIONS` and adapt `HEADER_STRUCT` accordingly:

```python
class UnblobHandler(StructHandler):
    NAME = "unblob"

    PATTERNS = [
        HexString("55 4E 42 4C 4F 42 21 21"),  # "UNBLOB!!"
    ]
    C_DEFINITIONS= r"""
        typedef struct unblob_header {
            char magic[8];
            uint32 size;
        } unblob_header_t;
    """
    HEADER_STRUCT= "unblob_header_t"
    EXTRACTOR = None

    def calculate_chunk(
        self, file: io.BufferedIOBase, start_offset: int
    ) -> Optional[ValidChunk]:
        return
```

With everything set, all that is need is to implement the `calculate_chunk` function:

```python
class UnblobHandler(StructHandler):
    NAME = "unblob"

    PATTERNS = [
        HexString("55 4E 42 4C 4F 42 21 21"),  # "UNBLOB!!"
    ]

    C_DEFINITIONS= r"""
        typedef struct unblob_header {
            char magic[8];
            uint32 size;
        } unblob_header_t;
    """
    HEADER_STRUCT= "unblob_header_t"
    EXTRACTOR = None

    def calculate_chunk(
        self, file: io.BufferedIOBase, start_offset: int
    ) -> Optional[ValidChunk]:
        header = self.parse_header(file, Endian.LITTLE)
        end_offset = start_offset + header.size
        return ValidChunk(start_offset=start_offset, end_offset=end_offset)
```

And that's it !

## Utilities Functions

We developed a bunch of utils functions to help us during the development of existing unblob handlers. Do not hesitate to take a look at them in [unblob/file_utils.py](https://github.com/onekey-sec/unblob/blob/main/unblob/file_utils.py) to see if any of those function could help you during your own handler development.

## Hyperscan Rules

Our hyperscan-based implementation accepts two different kinds of rules definitions: `Regex` and `HexString`.

### Regex

This object simply represents any regular expression. Example:

```python
PATTERNS = [
    Regex(r"-lh0-")
]
```

### HexString

This object can be used to write rules using the same DSL than Yara. The only limitation is that we do not support multi-line comments and unbounded jumps. Here's an example of an Hyperscan rule based on HexString:

```python
PATTERNS = [
    HexString("""
        // this is a comment
        AA 00 [2] 01
    """)
]
```

## A Word About Extractors

We support custom Python based extractors as part of unblob (see [Creating an unblob Extractor](Creating-an-unblob-Extractor)), but unless you write a handler for an exotic format, you should check if the `Command` extractor is not sufficient for your needs. This extractor simply runs a command line tool on the carved out file (`inpath`) to extract into the extraction directory (`outdir`).

Below is the Command extractor instanciation of the ZIP handler:

```python
EXTRACTOR = Command("7z", "x", "-p", "-y", "{inpath}", "-o{outdir}")
```

## Recommendations

If you format allows it, we strongly recommend you to inherit from the StructHandler given that it will be strongly typed and less prone to errors.
