## Adding support for a new document type to Dedoc


Suppose you need to add support for a new type "newtype".
Several ways of document processing exist:
* **Converter** - you can write a converter from one document format to another;
* **Reader** - you can write special format-specific handler;
* **AttachmentExtractor** - if a document contains attachments, the attachment extractor can allow you to extract them.

### General scheme of adding Converter

When there is a parser for a document in a format to which another format is well converted, it's convenient to make a converter. For example, if we know how to parse documents in docx format, but we need to process documents in doc format, we can write a converter from doc to docx.

1. In `dedoc/converters/concrete_converters` create file `newtype_converter.py`
and implement the class `NewtypeConverter` (it isn't necessary to create the class in this particular directory, you can use a different location). This class must inherit
the abstract class `AbstractConverter` from `dedoc/converters/concrete_converters/abstract_converter.py`.
You should call the constructor of the base class in the constructor of the current class.

    ```python
    from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter
   
    class NewtypeConverter(AbstractConverter):
       def __init__(self, config):
           super().__init__(config=config)
    ```
2. You should implement `can_convert()` and `do_convert()` methods to convert other formats to this format.

    ```python
    class NewtypeConverter(AbstractConverter):
   
       def __init__(self, config):
           super().__init__(config=config)

       def can_convert(self, 
                       extension: str, 
                       mime: str, 
                       parameters: Optional[dict] = None) -> bool:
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

   You should add `NewtypeConverter()` in function `get_manager_config` to `converter` field of the dictionary along with other converters.
   
### General scheme of adding Reader
1. Add new package `newtype_reader` to `dedoc/readers`, `newtype` is a new type which you need to add.
2. In `dedoc/readers/newtype_reader` create file `newtype_reader.py` and implement class `NewtypeReader`. This class must inherit
the abstract class `BaseReader` from `dedoc/readers/base_reader.py`.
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
                     document_type: Optional[str],
                     parameters: Optional[dict] = None) -> bool:
            pass  # some code here
   
        def read(self,
                 path: str,
                 document_type: Optional[str] = None,
                 parameters: Optional[dict] = None) -> UnstructuredDocument:
            pass  # some code here
    ```
    * **`can_read()` method** checks if the given file can be processed. For processing the following information is required: the path to the file, file extension, mime and document type (for example, you can process only articles). It is better to make this method fast because it will be called frequently. 
    * **`read()` method** must form `UnstructuredDocument` (document lines, tables and attachments).
    
4. Add a new reader to `dedoc/manager_config.py`.

   You should add `NewtypeReader()` in function `get_manager_config` to `reader` field of the dictionary along with other readers.
   
### General scheme of adding AttachmentExtractor
1. In `dedoc/attachments_extractors` create file `newtype_attachment_extractor.py` and implement the class `NewtypeAttachmentsExtractor`. 
   This class must inherit the abstract class `AbstractAttachmentsExtractor` from `dedoc/attachments_extractors/abstract_attachment_extractor.py`.
    ```python
    from dedoc.attachment_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor
   
    class NewtypeAttachmentsExtractor(AbstractAttachmentsExtractor):
        pass
    ```
2. You should implement `get_attachments()` and `can_extract()` methods according to the specifics of extracting attachments for this format.
    ```python
    from typing import List
    from dedoc.data_structures.attached_file import AttachedFile
   
    class NewtypeAttachmentsExtractor(AbstractAttachmentsExtractor):
        def can_extract(self, 
                        extension: str, 
                        mime: str, 
                        parameters: Optional[dict] = None) -> bool:
             pass # some code here


    
        def get_attachments(self, 
                            tmpdir: str, 
                            filename: str, 
                            parameters: dict) -> List[AttachedFile]:
            pass  # some code here
    ```
    * **`can_extract()` method** checks if the new extractor can process the file, for example, you can return True for the list of some specific file extensions.
    * **`get_attachments()` method** should return a list of attachments that were extracted from the document: 
      for each attachment `AttachedFile` is returned, you can see its code in `dedoc/data_structures/attached_file.py`.

    
3. Add attachments extractor to the reader's code `newtype_reader.py`.

   You should add line `self.attachment_extractor = NewtypeAttachmentsExtractor()` to the constructor of `NewtypeReader` class
   and add attachments extraction to `read` method (see the example below).

### Example of adding pdf/djvu handlers

Suppose we want to add the ability to handle pdf / djvu documents with a text layer.
We don't want to deal with two formats, because we can convert djvu to pdf.
The following steps are proposed:
1. Implementing the converter from djvu to pdf DjvuConverter.
2. Implementing of PdfAttachmentsExtractor.
3. Implementing of PdfReader.
4. Adding the implemented handlers to the manager config.

Let's describe each step in more detail.

#### Implementing the converter from djvu to pdf DjvuConverter

In `dedoc/converters/concrete_converters` create file `djvu_converter.py` for `DjvuConverter` implementing.

```python
from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter
   
class DjvuConverter(AbstractConverter):
    def __init__(self, config):
       super().__init__(config=config)
```

You should implement the following methods: 
* `can_convert()`: return True if file extension is `.djvu`. You can see the file `dedoc/extensions.py` for more accurate work with extensions.
* `do_convert()`: use `ddjvu` utility and run it using `os.system`. `_await_for_conversion()` method ensures that the converted file was saved.

```python
import os
from typing import Optional

from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter


class DjvuConverter(AbstractConverter):
    def __init__(self, config):
        super().__init__(config=config)

    def can_convert(self,
                    extension: str,
                    mime: str,
                    parameters: Optional[dict] = None) -> bool:
        return extension == '.djvu'

    def do_convert(self,
                   tmp_dir: str,
                   filename: str,
                   extension: str) -> str:
        os.system("ddjvu -format=pdf "
                  "{tmp_dir}/{filename}{extension} {tmp_dir}/{filename}.pdf".format(tmp_dir=tmp_dir,
                                                                                    filename=filename,
                                                                                    extension=extension))
        self._await_for_conversion(filename + '.pdf', tmp_dir)
        return filename + '.pdf'
```

#### Implementing of PdfAttachmentsExtractor

In `dedoc/attachments_extractors` create file `pdf_attachment_extractor.py` for `PdfAttachmentsExtractor` implementing.

```python
from dedoc.attachment_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor

class PdfAttachmentsExtractor(AbstractAttachmentsExtractor):
    pass
```

You should implement the following methods: 
* `can_extract()`: use file extension or mime to check if we could read the given file. You can learn more about extensions and mime using file `dedoc/extensions.py`.
* `get_attachments()`: use information about file path and file name to extract attachments from the given file. 
The method returns the list of `AttachedFile` using `_content2attach_file` method.
This method is inherited from the abstract class, it makes the list of `AttachedFile` from the list of tuples: 
the name of the attached file and binary content of the file.

```python
import os
from typing import List, Union, Optional

import PyPDF2

from dedoc.attachments_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor
from dedoc.extensions import recognized_extensions, recognized_mimes


class PdfAttachmentsExtractor(AbstractAttachmentsExtractor):
    def can_extract(self, extension: str, mime: str, parameters: Optional[dict] = None) -> bool:
            return ((extension in recognized_extensions.pdf_like_format
                 or mime in recognized_mimes.pdf_like_format))

    def get_attachments(self,
                        tmpdir: str,
                        filename: str,
                        parameters: dict) -> List[List[Union[str, bytes]]]:
        handler = open(os.path.join(tmpdir, filename), 'rb')
        reader = PyPDF2.PdfFileReader(handler)
        catalog = reader.trailer["/Root"]
        attachments = []
        if '/Names' not in catalog or'/EmbeddedFiles' not in catalog['/Names']:
            return attachments
        filenames = catalog['/Names']['/EmbeddedFiles']['/Names']
        for filename in filenames:
            if isinstance(filename, str):
                name = filename
                data_index = filenames.index(filename) + 1
                f_dict = filenames[data_index].getObject()
                f_data = f_dict['/EF']['/F'].getData()
                attachments.append((name, f_data))
        attachments = self._content2attach_file(content=attachments, tmpdir=tmpdir)
        return attachments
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
* `read()`: Returns document content `UnstructuredDocument`, consisting of a list of document lines `LineWithMeta`, tables `Table` and attachments `AttachedFile`.
For each line, you need to add its text, metadata, hierarchy level (if exists) and annotations (if exist).
For tables, you need to add a list of rows (each row is a list of table cells) and metadata.
You can use `dedoc/data_structures` to learn more about all the described structures.
We use PyPDF2 to extract the text and tabula to extract tables. They must be added to `requirements.txt` of the project.
We use class `PdfAttachmentsExtractor` for attachments extraction (it was mentioned before). 
It must be added to the reader's constructor and used in `read` method.
                
```python
import os
from typing import Optional, List

import tabula
from PyPDF2 import PdfFileReader

from dedoc.attachments_extractors.pdf_attachment_extractor import PdfAttachmentsExtractor
from dedoc.data_structures import LineMetadata
from dedoc.data_structures.line_with_meta import LineWithMeta
from dedoc.data_structures.table import Table
from dedoc.data_structures.table_metadata import TableMetadata
from dedoc.data_structures.unstructured_document import UnstructuredDocument
from dedoc.extensions import recognized_extensions, recognized_mimes
from dedoc.readers.base_reader import BaseReader


class PdfReader(BaseReader):
    def __init__(self):
        self.attachment_extractor = PdfAttachmentsExtractor()

    def can_read(self, path: str, mime: str, extension: str, document_type: Optional[str] = None, parameters: Optional[dict] = None) -> bool:
        return ((extension in recognized_extensions.pdf_like_format
                 or mime in recognized_mimes.pdf_like_format) and not document_type)

    def read(self,
             path: str,
             document_type: Optional[str] = None,
             parameters: Optional[dict] = None) -> UnstructuredDocument:
        lines = self._process_lines(path)
        tables = self._process_tables(path)
        attachments = self.attachment_extractor.get_attachments(tmpdir=os.path.dirname(path),
                                                                filename=os.path.basename(path),
                                                                parameters=parameters)
        return UnstructuredDocument(lines=lines, tables=tables, attachments=attachments)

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
                    metadata = LineMetadata(page_id=page_id, line_id=line_id)
                    lines_with_meta.append(LineWithMeta(line=line,
                                                        metadata=metadata,
                                                        annotations=[]))
        # lines_with_meta = self.hierarchy_level_extractor.get_hierarchy_level(lines_with_meta)
        return lines_with_meta
```

#### Adding the implemented handlers to the manager config

Let part of the contents of the file `dedoc / manager_config.py` looks like this:

```python
# some code above
def get_manager_config(config: dict):
    return dict(
        converter=FileConverterComposition(converters=[DocxConverter(), ExcelConverter()]),

        reader=ReaderComposition(readers=[DocxReader(),
                                          ExcelReader()
                                          ]),

        structure_constructor=StructureConstructorComposition(
            constructors={"linear": LinearConstructor(), "tree": TreeConstructor()},
            default_constructor=LinearConstructor()
        ),

        document_metadata_extractor=MetadataExtractorComposition(extractors=[
            DocxMetadataExtractor(),
            BaseMetadataExtractor()
        ]),

        attachments_extractor=AttachmentsHandler(config=config)
    )
```

The imports of the classes described above should be added to the beginning of the file:

```python
from dedoc.converters.concrete_converters.djvu_converter import DjvuConverter
from dedoc.readers.pdf_reader.pdf_reader import PdfReader
```

Then you need to add classes to the dictionary in function `get_manager_config` as follows:

```python
# some code above
def get_manager_config(config: dict):
    return dict(
        converter=FileConverterComposition(converters=[DocxConverter(config=config), ExcelConverter(config=config), DjvuConverter(config=config)]),

        reader=ReaderComposition(readers=[DocxReader(config=config),
                                          ExcelReader(),
                                          PdfReader()
                                          ]),

        structure_constructor=StructureConstructorComposition(
            constructors={"linear": LinearConstructor(), "tree": TreeConstructor()},
            default_constructor=LinearConstructor()
        ),

        document_metadata_extractor=MetadataExtractorComposition(extractors=[
            DocxMetadataExtractor(),
            BaseMetadataExtractor()
        ]),

        attachments_extractor=AttachmentsHandler(config=config)
    )
```

Adding support for a new document type is completed.
