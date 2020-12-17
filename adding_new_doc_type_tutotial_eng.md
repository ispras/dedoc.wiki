## Adding support for a new document type to Dedoc


Suppose you need to add support for a new type "newtype".
Several ways of document processing exist:
* **Converter** - you can write a converter from one document format to another;
* **Reader** - you can write special format-specific handler;
* **AttachmentExtractor** - if a document contains attachments, the attachment extractor can allow you to extract them.

### General scheme of adding Converter
1. In `dedoc/converters/concrete_converters` create file `newtype_converter.py`
and implement the class `NewtypeConverter`. This class must inherit
the abstract class `BaseConverter` from `dedoc/converters/base_converter.py`.
You should call the constructor of the base class in the constructor of the current class.

    ```python
    from dedoc.converters.base_converter import BaseConverter
   
    class NewtypeConverter(BaseConverter):
       def __init__(self):
           super().__init__()
    ```
2. You should implement `can_convert()` and `do_convert()` methods to convert other formats to this format.

    ```python
    class NewtypeConverter(BaseConverter):
   
       def __init__(self):
           super().__init__()

       def can_convert(self, 
                       extension: str, 
                       mime: str) -> bool:
           pass  # some code here
       def do_convert(self, 
                      tmp_dir: str, 
                      filename: str, 
                      extension: str) -> str:
            pass  # some code here
    ```
    * **`can_convert()` method** checks if the new converter can process the file, for example, you can return True for the list of some specific file extensions.

    * **`do_convert()` method** performs the required file conversion.
    Don't worry about the file name containing spaces or other unwanted characters because the file has been renamed by the manager.
    
3. Add the converter to `dedoc/manager_config.py`.

   You should add `NewtypeConverter()` to `_config` (`converters`) along with other converters.
   
### General scheme of adding Reader
1. Add new package `newtype_reader` to `dedoc/readers`, `newtype` is a new type which you need to add.
2. In `dedoc/readers/newtype_reader` create file `newtype_reader.py` and implement class `NewtypeReader`. This class must inherit
the abstract class `BaseReader` from `dedoc/readers/base_readers.py`.
    ```python
    from dedoc.readers.base_reader import BaseReader
   
    class NewtypeReader(BaseReader):
        pass
    ```
3. You should implement `can_read()` and `read()` methods according to specific file format processing.

    ```python
    class NewtypeReader(BaseReader):
    
        def can_read(self, 
                     path: str, 
                     mime: str, 
                     extension: str, 
                     document_type: Optional[str]) -> bool:
            pass  # some code here
        def read(self,
                 path: str,
                 document_type: Optional[str] = None,
                 parameters: Optional[dict] = None) -> Tuple[UnstructuredDocument, bool]:
            pass  # some code here
    ```
    * **`can_read()` method** checks if the given file can be processed. For processing the following information is required: the path to the file, file extension, mime and document type (for example, you can process only articles). It is better to make this method fast because it will be called frequently. 
    * **`read()` method** must form `UnstructuredDocument`. This method must also report if the given document can contain attachments.
    
4. Add a new reader to `dedoc/manager_config.py`.

   You should add `NewtypeReader()` to  `_config` (`readers`) along with other readers.
   
### General scheme of adding AttachmentExtractor
1. In `dedoc/attachments_extractors/concrete_attach_extractors` create file `newtype_attachment_extractor.py` and implement the class `NewtypeAttachmentsExtractor`. This class must inherit the abstract class `BaseConcreteAttachmentsExtractor` from `dedoc/attachments_extractors/base_concrete_attach_extractor.py`.
    ```python
    from dedoc.attachments_extractors.base_concrete_attach_extractor import BaseConcreteAttachmentsExtractor
   
    class NewtypeAttachmentsExtractor(BaseConcreteAttachmentsExtractor):
        pass
    ```
2. You should implement `can_extract()` and `get_attachments()` methods according to the specifics of extracting attachments for this format.
    ```python
    from typing import List, Union
   
    class NewtypeAttachmentsExtractor(BaseConcreteAttachmentsExtractor):
    
        def can_extract(self, 
                        mime: str, 
                        filename: str) -> bool:
            pass  # some code here
        def get_attachments(self, 
                            tmpdir: str, 
                            filename: str, 
                            parameters: dict) -> List[List[Union[str, bytes]]]:
            pass  # some code here
    ```
    * **`can_extract()` method** checks if attachments can be extracted from the given file.
    * **`get_attachments()` method** should return a list of attachments that were extracted from the document: for each attachment, the name of the attachment file and its binary content are returned.
    
3. Add attachments extractor to `dedoc/manager_config.py`.

   You should add `NewtypeAttachmentsExtractor()` to the list `concrete_attachments_extractors` along with other extractors.
   
### Example of adding pdf/djvu handlers

Suppose we want to add the ability to handle pdf / djvu documents with a text layer.
We don't want to deal with two formats, because we can convert djvu to pdf.
The following steps are proposed:
1. Implementing the converter from djvu to pdf DjvuConverter.
2. Implementing of PdfReader.
3. Implementing of PdfAttachmentsExtractor.
4. Adding the implemented handlers to the manager config.

Let's describe each step in more detail.

#### Implementing the converter from djvu to pdf DjvuConverter

In `dedoc/converters/concrete_converters` create file `djvu_converter.py` for `DjvuConverter` implementing.

```python
from dedoc.converters.base_converter import BaseConverter
   
class DjvuConverter(BaseConverter):
    def __init__(self):
       super().__init__()
```

You should implement the following methods: 
* `can_convert()`: return True if file extension is `.djvu`. You can see the file `dedoc/extensions.py` for more accurate work with extensions.
* `do_convert()`: use `ddjvu` utility and run it using `os.system`. `_await_for_conversion()` method ensures that the converted file was saved.

```python
import os
from dedoc.converters.base_converter import BaseConverter

class DjvuConverter(BaseConverter):

   def __init__(self):
       super().__init__()

   def can_convert(self, 
                   extension: str, 
                   mime: str) -> bool:
       return extension == '.djvu'

   def do_convert(self, 
                  tmp_dir: str, 
                  filename: str, 
                  extension: str) -> str:
        os.system(f"ddjvu -format=pdf {tmp_dir}/{filename}{extension} {tmp_dir}/{filename}.pdf")
        self._await_for_conversion(filename + '.pdf', tmp_dir)
        return filename + '.pdf'
```

#### Implementing of PdfReader

Add new package `pdf_reader` to `dedoc/readers`.
In `dedoc/readers/pdf_reader` create file `pdf_reader.py` for `PdfReader` implementing.

```python
from dedoc.readers.base_reader import BaseReader

class PdfReader(BaseReader):
    pass
```

You should implement the following methods: 
* `can_read()`: use file extension or mime to check if we could read the given file. You can learn more about extensions and mime using file `dedoc/extensions.py`.
* `read()`: return True, because pdf-document can contain extensions. 
Returns document content `UnstructuredDocument`, consisting of a list of document lines `LineWithMeta` and tables `Table`.
For each line, you need to add its text, metadata, hierarchy level (if exists) and annotations (if exist).
For tables, you need to add a list of rows (each row is a list of table cells) and metadata.
You can use `dedoc/data_structures` to learn more about all the described structures.
We use PyPDF2 to extract the text and tabula to extract tables. They must be added to `requirements.txt` of the project.
                
```python
from dedoc.extensions import recognized_extensions, recognized_mimes
from dedoc.data_structures.paragraph_metadata import ParagraphMetadata
from dedoc.data_structures.table import Table
from dedoc.data_structures.table_metadata import TableMetadata
from dedoc.data_structures.unstructured_document import UnstructuredDocument
from dedoc.readers.base_reader import BaseReader
from dedoc.data_structures.line_with_meta import LineWithMeta
from dedoc.readers.utils.hierarch_level_extractor import HierarchyLevelExtractor
from typing import Tuple, Optional, List

from PyPDF2 import PdfFileReader
import tabula


class PdfReader(BaseReader):

    def __init__(self):
        self.hierarchy_level_extractor = HierarchyLevelExtractor()

    def can_read(self,
                 path: str,
                 mime: str,
                 extension: str,
                 document_type: Optional[str]) -> bool:
        return ((extension in recognized_extensions.pdf_like_format
                 or mime in recognized_mimes.pdf_like_format) and not document_type)

    def read(self,
             path: str,
             document_type: Optional[str] = None,
             parameters: Optional[dict] = None) -> Tuple[UnstructuredDocument, bool]:
        lines = self._process_lines(path)
        tables = self._process_tables(path)
        return UnstructuredDocument(lines=lines, tables=tables), True

    @staticmethod
    def _process_tables(path: str) -> List[Table]:
        dfs = tabula.read_pdf(path, stream=True, pages="all")
        tables = []
        for df in dfs:
            metadata = TableMetadata(page_id=None)
            cells = df.values.tolist()
            tables.append(Table(cells=cells, metadata=metadata))
        return tables

    def _process_lines(self, path: str) -> List[LineWithMeta]:
        with open(path, "rb") as file:
            lines_with_meta = []
            pdf = PdfFileReader(file)
            num_pages = pdf.getNumPages()
            for page_id in range(num_pages):
                page = pdf.getPage(page_id)
                text = page.extractText()
                lines = text.split('\n')
                for line_id, line in enumerate(lines):
                    metadata = ParagraphMetadata(paragraph_type="raw_text",
                                                 predicted_classes=None,
                                                 page_id=page_id,
                                                 line_id=line_id)
                    lines_with_meta.append(LineWithMeta(line=line,
                                                        hierarchy_level=None,
                                                        metadata=metadata,
                                                        annotations=[]))
        lines_with_meta = self.hierarchy_level_extractor.get_hierarchy_level(lines_with_meta)
        return lines_with_meta
```
#### Implementing of PdfAttachmentsExtractor

In `dedoc/attachments_extractors/concrete_attach_extractors` create file `pdf_attachment_extractor.py` for `PdfAttachmentsExtractor` implementing.

```python
from dedoc.attachments_extractors.base_concrete_attach_extractor import BaseConcreteAttachmentsExtractor

class PdfAttachmentsExtractor(BaseConcreteAttachmentsExtractor):
    pass
```

You should implement the following methods: 
* `can_extract()`: use mime for checking (learn more from `dedoc/extensions.py`).
* `get_attachments()`: use information about file path and file name to extract attachments from the given file. The method returns the list of pairs: the name of the attached file and binary content of the file.

```python
from typing import List, Union
from dedoc.attachments_extractors.base_concrete_attach_extractor import BaseConcreteAttachmentsExtractor
from dedoc.extensions import recognized_mimes
from dedoc.utils import splitext_
import os
import PyPDF2

class PdfAttachmentsExtractor(BaseConcreteAttachmentsExtractor):

    def can_extract(self,
                    mime: str,
                    filename: str) -> bool:
        if mime in recognized_mimes.pdf_like_format:
            name, ext = splitext_(filename)
            return ext == '.pdf'
        return False

    def get_attachments(self,
                        tmpdir: str,
                        filename: str,
                        parameters: dict) -> List[List[Union[str, bytes]]]:
        handler = open(os.path.join(tmpdir, filename), 'rb')
        reader = PyPDF2.PdfFileReader(handler)
        catalog = reader.trailer["/Root"]
        filenames = catalog['/Names']['/EmbeddedFiles']['/Names']
        attachments = []
        for filename in filenames:
            if isinstance(filename, str):
                name = filename
                data_index = filenames.index(filename) + 1
                f_dict = filenames[data_index].getObject()
                f_data = f_dict['/EF']['/F'].getData()
                attachments.append([name, f_data])
        return attachments
```

#### Adding the implemented handlers to the manager config

Let part of the contents of the file `dedoc / manager_config.py` looks like this:

```python
# some code above
concrete_attachments_extractors = [ExcelAttachmentsExtractor(), DocxAttachmentsExtractor()]
_config = dict(
    converters=[DocxConverter(), ExcelConverter()],
    readers=[DocxReader(),
             ExcelReader(),
             CSVReader(),
             RawTextReader(),
             JsonReader(),
             ],
    structure_constructor=TreeConstructor(),
    metadata_extractor=BasicMetadataExtractor(),
    attachments_extractor=AttachmentsExtractor(extractors=concrete_attachments_extractors)
)
# some code below
```

The imports of the classes described above should be added to the beginning of the file:

```python
from dedoc.attachments_extractors.concrete_attach_extractors.pdf_attachment_extractor import \
    PdfAttachmentsExtractor
from dedoc.converters.concrete_converters.pdf_converter import PdfConverter
from dedoc.readers.pdf_reader.pdf_reader import PdfReader
```

Then you need to extend `concrete_attachments_extractors` and `_config` as follows:

```python
# some code above
concrete_attachments_extractors = [ExcelAttachmentsExtractor(), 
                                   DocxAttachmentsExtractor(),
                                   PdfAttachmentsExtractor()]
_config = dict(
    converters=[DocxConverter(), ExcelConverter(), PdfConverter()],
    readers=[DocxReader(),
             ExcelReader(),
             CSVReader(),
             RawTextReader(),
             JsonReader(),
             PdfReader(),
             ],
    structure_constructor=TreeConstructor(),
    metadata_extractor=BasicMetadataExtractor(),
    attachments_extractor=AttachmentsExtractor(extractors=concrete_attachments_extractors)
)
# some code below
```

Adding support for a new document type is completed.
