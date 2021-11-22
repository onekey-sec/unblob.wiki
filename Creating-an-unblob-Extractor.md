## Extractor Abstract Class

The Extractor abstract class is defined in [unblob/models.py](https://github.com/onekey-sec/unblob/blob/main/unblob/models.py):

```python
class Extractor(abc.ABC):
    def get_dependencies(self) -> List[str]:
        """Returns the external command dependencies."""
        return []

    @abc.abstractmethod
    def extract(self, inpath: Path, outdir: Path):
        """Extract the carved out chunk.
        Raises ExtractError on failure.
        """
```

Two functions are exposed by this class:

- `get_dependencies` - you should override it if your custom extractor rely on external dependencies such as command line tools
- `extract` - you must override this function, this is where you'll perform the extraction of `inpath` content into `outdir` extraction directory

## Extractor Implementation Example

Extractors are quite complex beasts, so rather than trying to come up with a fake example, we recommend you to read through our [RomFS extractor](https://github.com/onekey-sec/unblob/blob/main/unblob/handlers/filesystem/romfs.py#L334) code to see what it looks like in real world applications.