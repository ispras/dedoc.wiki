## Добавление поддержки нового типа документов в Dedoc

Предположим, необходимо добавить поддержку нового типа newtype.
Существует несколько способов обработки документов:
* **Converter** - можно написать конвертер из одного формата в другой;
* **Reader** - можно написать специальный обработчик конкретного формата;
* **AttachmentExtractor** - если документ данного типа содержит вложения, 
извлекатор вложений позволит их извлечь.

### Общая схема добавления Converter

В том случае, когда есть возможность разбора документа в формате, к которому хорошо приводится другой формат, удобно сделать конвертер. Например, если мы умеем разбирать документы в формате docx, а необходимо уметь обрабатывать документы в формате doc, можно написать соответствующий конвертер из doc в docx.

1. Внутри `dedoc/converters/concrete_converters` создать файл `newtype_converter.py`, 
в котором реализовать класс `NewtypeConverter` (не обязательно создавать класс в данной конкретной директории, можно использовать другое месторасположение). Данный класс должен быть наследником абстрактного класса `AbstractConverter`, код которого можно посмотреть в `dedoc/converters/concrete_converters/abstract_converter.py`.
В конструкторе класса необходимо вызвать конструктор базового класса.
    ```python
    from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter
   
    class NewtypeConverter(AbstractConverter):
       def __init__(self):
           super().__init__()
    ```
2. Реализовать методы `can_convert()` и `do_convert()` для конвертации других форматов в данный формат.

    ```python
    class NewtypeConverter(AbstractConverter):
   
       def __init__(self):
           super().__init__()

       def can_convert(self, 
                       extension: str, 
                       mime: str, 
                       parameters: Optional[dict] = None) -> bool:
           pass  # код метода
       def do_convert(self, 
                      tmp_dir: str, 
                      filename: str, 
                      extension: str) -> str:
            pass  # код метода
    ```
    * **Метод `can_convert()`** проверяет, может ли новый конвертер обработать файл, 
    например, можно возвращать True если расширение файла соответствует тому расширению,
    из которого производится конвертация.
    * **Метод `do_convert()`** выполняет необходимое преобразование файла. 
    Можно не опасаться того, что в имени файла встретятся пробелы или другие нежелательные символы,
    так как файл был переименован менеджером.
    
3. Добавить конвертер в `dedoc/manager_config.py`.

   В функции `get_manager_config` в возвращаемом словаре в поле `converter` наряду с другими конвертерами необходимо добавить `NewtypeConverter()`.
   
### Общая схема добавления Reader
1. Добавить в `dedoc/readers` новый пакет `newtype_reader`, где `newtype` - тип, поддержку которого требуется добавить.
2. Внутри `dedoc/readers/newtype_reader` создать файл `newtype_reader.py`, 
в котором реализовать класс `NewtypeReader`. Данный класс должен быть наследником 
абстрактного класса `BaseReader`, код которого можно посмотреть в `dedoc/readers/base_reader.py`.
    ```python
    from dedoc.readers.base_reader import BaseReader
   
    class NewtypeReader(BaseReader):
        pass
    ```
3. Реализовать методы `can_read()` и `read()` в соответствии с тем, как обрабатывается нужный формат.

    ```python
    class NewtypeReader(BaseReader):
    
        def can_read(self, 
                     path: str, 
                     mime: str, 
                     extension: str, 
                     document_type: Optional[str],
                     parameters: Optional[dict] = None) -> bool:
            pass  # код метода
   
        def read(self,
                 path: str,
                 document_type: Optional[str] = None,
                 parameters: Optional[dict] = None) -> UnstructuredDocument:
            pass  # код метода
    ```
    * **Метод `can_read()`** проверяет, можно ли обработать пришедший файл, 
    для этого может понадобиться путь до файла, информация о расширении файла, 
    mime и тип документа (передаётся пользователем в запросе, например можно обрабатывать
    только документы-научные статьи). Желательно сделать этот метод быстрым, 
    так как он будет вызываться часто, в том числе на документы других типов. 
    * **Метод `read()`** должен сформировать `UnstructuredDocument` (строки документа, таблицы и вложения).
    
4. Добавить обработчик типа в `dedoc/manager_config.py`.

   В функции `get_manager_config` в возвращаемом словаре в поле `reader` наряду с другими обработчиками необходимо добавить `NewtypeReader()`.
   
### Общая схема добавления AttachmentExtractor
1. Внутри `dedoc/attachments_extractors` создать файл `newtype_attachment_extractor.py`, 
в котором реализовать класс `NewtypeAttachmentsExtractor`. Данный класс должен быть наследником 
абстрактного класса `AbstractAttachmentsExtractor`, код которого можно посмотреть в `dedoc/attachments_extractors/abstract_attachment_extractor.py`.
    ```python
    from dedoc.attachment_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor
   
    class NewtypeAttachmentsExtractor(AbstractAttachmentsExtractor):
        pass
    ```
2. Реализовать метод `get_attachments()` 
в соответствии с особенностями извлечения вложений для данного формата.

    ```python
    from typing import List
    from dedoc.data_structures.attached_file import AttachedFile
   
    class NewtypeAttachmentsExtractor(AbstractAttachmentsExtractor):
    
        def get_attachments(self, 
                            tmpdir: str, 
                            filename: str, 
                            parameters: dict) -> List[AttachedFile]:
            pass  # код метода
    ```
    * **Метод `get_attachments()`** должен вернуть список вложений, которые получилось 
    извлечь из документа: для каждого вложения возвращается `AttachedFile`, 
    код которого можно посмотреть в `dedoc/data_structures/attached_file.py`.
    
3. Добавить извлекатор вложений в код ридера `newtype_reader.py`.

   Добавить в конструктор класса `NewtypeReader` строку `self.attachment_extractor = NewtypeAttachmentsExtractor()`, 
   а в метод `read` добавить обработку вложений с помощью реализованного извлекатора вложений (конкретный пример будет ниже).
   
### Пример добавления обработчиков pdf/djvu

Предположим, что мы хотим добавить возможность обработки документов в формате pdf/djvu с текстовым слоем.
Мы не хотим разбираться с двумя форматами, тем более djvu хорошо конвертируется в pdf. 
Предлагается следующая последовательность действий:
1. Написание конвертера из djvu в pdf DjvuConverter.
2. Написание PdfAttachmentsExtractor.
3. Написание PdfReader.
4. Добавление реализованных обработчиков в конфиг менеджера.

Опишем каждый шаг более подробно.

#### Написание конвертера из djvu в pdf DjvuConverter

Внутри `dedoc/converters/concrete_converters` создаем файл `djvu_converter.py`,
в котором нам предстоит реализовать класс `DjvuConverter`

```python
from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter
   
class DjvuConverter(AbstractConverter):
    def __init__(self):
       super().__init__()
```

Реализовываем необходимые методы: 
* `can_convert()`: будем возвращать True если расширение файла `.djvu`.
Для более аккуратной работы с расширениями рекомендуется ознакомиться с файлом `dedoc/extensions.py`.
* `do_convert()`: будем использовать утилиту `ddjvu` и вызывать её через `os.system`.
Метод `_await_for_conversion()` гарантирует то, что сконвертированный файл сохранен.

```python
import os
from typing import Optional

from dedoc.converters.concrete_converters.abstract_converter import AbstractConverter


class DjvuConverter(AbstractConverter):

    def __init__(self):
        super().__init__()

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

#### Написание PdfAttachmentsExtractor

Внутри `dedoc/attachments_extractors` 
создаем файл `pdf_attachment_extractor.py`, 
в котором нам предстоит реализовать класс `PdfAttachmentsExtractor`.

```python
from dedoc.attachment_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor

class PdfAttachmentsExtractor(AbstractAttachmentsExtractor):
    pass
```

Реализовываем необходимый метод: 
* `get_attachments()`: используя информацию о расположении файла на диске и об имени файла,
можно извлечь вложения данного файла. 
Метод возвращает список `AttachedFile`, который получается с помощью метода `_content2attach_file`. 
Это унаследованный метод абстрактного класса преобразует список кортежей из имен файлов-вложений и бинарного содержимого файлов в список `AttachedFile`.

```python
import os
from typing import List, Union

import PyPDF2

from dedoc.attachment_extractors.abstract_attachment_extractor import AbstractAttachmentsExtractor


class PdfAttachmentsExtractor(AbstractAttachmentsExtractor):

    def get_attachments(self,
                        tmpdir: str,
                        filename: str,
                        parameters: dict) -> List[List[Union[str, bytes]]]:
        handler = open(os.path.join(tmpdir, filename), 'rb')
        reader = PyPDF2.PdfFileReader(handler)
        catalog = reader.trailer["/Root"]
        filenames = catalog['/Names']['/EmbeddedFiles']['/Names']
        attachments = []
        if '/EmbeddedFiles' not in catalog['/Names']:
            return attachments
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

#### Написание PdfReader

Добавляем в `dedoc/readers` новый пакет `pdf_reader`.
Внутри `dedoc/readers/pdf_reader` создаем файл `pdf_reader.py`, 
в котором нам предстоит реализовать класс `PdfReader`

```python
from dedoc.readers.base_reader import BaseReader

class PdfReader(BaseReader):
    pass
```

Реализовываем необходимые методы: 
* `can_read()`: для проверки можно использовать расширение файла или mime. 
Подробнее о расширениях и mime можно посмотреть в `dedoc/extensions.py`.
* `read()`: В качестве содержимого документа возвращается `UnstructuredDocument`,
состоящий из списка строк докумета `LineWithMeta`, таблиц `Table` и вложений `AttachedFile`.
Для каждой строки необходимо добавить её текст, метаданные, уровень иерархии (если есть) и аннотации (если есть).
Для таблиц - список строк (каждая строка - список ячеек строки таблицы) и метаданные. 
Для ознакомления со всеми структурами можно использовать `dedoc/data_structures`.
Для извлечения текста используется библиотека PyPDF2, 
для извлечения таблиц - библиотека tabula. Их следует добавить в `requirements.txt` проекта.
Для извлечения вложений используется реализованный ранее класс `PdfAttachmentsExtractor`,
его нужно добавить в конструктор класса и использовать в методе `read`.
                
```python
import os
from typing import Optional, List

import tabula
from PyPDF2 import PdfFileReader

from dedoc.attachment_extractors.pdf_attachment_extractor import PdfAttachmentsExtractor
from dedoc.data_structures.line_with_meta import LineWithMeta
from dedoc.data_structures.paragraph_metadata import ParagraphMetadata
from dedoc.data_structures.table import Table
from dedoc.data_structures.table_metadata import TableMetadata
from dedoc.data_structures.unstructured_document import UnstructuredDocument
from dedoc.extensions import recognized_extensions, recognized_mimes
from dedoc.readers.base_reader import BaseReader
from dedoc.readers.utils.hierarch_level_extractor import HierarchyLevelExtractor


class PdfReader(BaseReader):

    def __init__(self):
        self.hierarchy_level_extractor = HierarchyLevelExtractor()
        self.attachment_extractor = PdfAttachmentsExtractor()

    def can_read(self, 
                 path: str, 
                 mime: str, 
                 extension: str, 
                 document_type: Optional[str],
                 parameters: Optional[dict] = None) -> bool:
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

#### Добавление реализованных обработчиков в конфиг менеджера

Пусть часть содержимого файла `dedoc/manager_config.py` выглядит следующим образом:

```python
# some code above
def get_manager_config(config: dict):
    return dict(
        converter=FileConverterComposition(converters=[DocxConverter(), ExcelConverter()]),

        reader=ReaderComposition(readers=[DocxReader(),
                                          ExcelReader()
                                          ]),

        structure_constructor=StructureConstructorComposition(
            extractors={"linear": LinearConstructor(), "tree": TreeConstructor()},
            default_extractor=LinearConstructor()
        ),

        document_metadata_extractor=MetadataExtractorComposition(extractors=[
            DocxMetadataExtractor(),
            BaseMetadataExtractor()
        ]),

        attachments_extractor=AttachmentsHandler(config=config)
    )
```

В начало файла следует добавить импорты описанных выше классов:

```python
from dedoc.converters.concrete_converters.djvu_converter import DjvuConverter
from dedoc.readers.pdf_reader.pdf_reader import PdfReader
```

Затем необходимо дополнить словарь в функции `get_manager_config` следующим образом:

```python
# some code above
def get_manager_config(config: dict):
    return dict(
        converter=FileConverterComposition(converters=[DocxConverter(), ExcelConverter(), DjvuConverter()]),

        reader=ReaderComposition(readers=[DocxReader(),
                                          ExcelReader(),
                                          PdfReader()
                                          ]),

        structure_constructor=StructureConstructorComposition(
            extractors={"linear": LinearConstructor(), "tree": TreeConstructor()},
            default_extractor=LinearConstructor()
        ),

        document_metadata_extractor=MetadataExtractorComposition(extractors=[
            DocxMetadataExtractor(),
            BaseMetadataExtractor()
        ]),

        attachments_extractor=AttachmentsHandler(config=config)
    )
```

Добавление обработки нового типа документов завершено.
