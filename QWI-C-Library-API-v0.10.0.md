# 1 Data structures
## 1.1 QWI_FILE
|Name | Type | Description|
|-----|:----:|------------|
|size | uint64_t | File size|
|version | int32_t | Stream format version|
|type | uint8_t | Type of the content|
|split | uint8_t | File is part of a bunch|
|base | uint8_t | Lowest layer in the file (when split)|
|top | uint8_t | Top most layer in the file (when split)|
|elements | uint16_t | Number of elements in the file|
|metadata | uint32_t | Size in bytes of file metadata sections|

The QWI_FILE structure is updated along the encoding process to build the file header, and is used to manage the decoding process.
## 1.2 QWI_ELEMENT
|Name|Type|Description|
|-----|:---:|------------|
|file|QWI_FILE|The QWI_FILE structure the QWI_ELEMENT relates to|
|size|uint32_t|Size in bytes of the element|
|metadata|uint32_t|Size in bytes of element metadata sections|
|idx|uint16_t|Element index in file|
|width|uint16_t|Element width in pixels|
|height|uint16_t|Element height in pixels|
|x|uint16_t|Element horizontal positioning offset in pixels|
|y|uint16_t|Element vertical positioning offset in pixels|
|planes|uint8_t|Number of element planes|
|subsampling|uint8_t|Element chroma sub-sampling|
|colorspace|uint8_t|Element color-space|
|convert|uint8_t|Color conversion needed|
|toplayer|uint8_t|Element top layer|
|depth|uint8_t|Element bit depth|
|predmode|uint8_t|Element pixels prediction mode|
|indexed|uint8_t|Element indexed colors flag|
|duration|uint16_t|Duration when element is a frame of an animation|
|autolayers|uint8_t|Auto choose number of layers flag|
|deadzone|uint8_t|Dead-zoning flag|
|classify|uint8_t|Coefficients classification flag|
|blocksize|uint32_t|Bitstream blocks max size when resiliency is set to 2|
|dQ|uint16_t[10][4]|Dequantizers for LH, HL, HH, COR of each layer|
|dQc|uint16_t[10][4]|Dequantizers for LH, HL, HH, COR of each layer of the alpha plane|
|colors|uint16_t|Number of colors when indexed|
|palette|uint32_t[1024]|Conversion palette when indexed|

QWI_ELEMENT structure is used and updated along the element encoding/decoding process. 
The instance used to encode or decode shall be initialized with zeros before the process starts.
# 2 Encoder functions
## 2.1 qwi_setMetadataSection

**Purpose**  
Writes a file or element metadata section to the output buffer  
  
**Returns**  
Returns the total length in bytes of written data  
  
**Usage**  
This function may be called before the beginning of the encoding process to write one or several File Metadata section(s), and one or several times before each element encoding. No Metadata section is mandatory to extract the image data. However, they may give important information on how to render the file. This is especially true for scripted animations (type 2) or documents (type 4).  
  
**parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
char ***id** : (in) A pointer on a 3 characters string defining the section type  
uint8_t **isElement** : (in) 0 when writing a file metadata section, 1 when element  
uint32_t **length** : (in) length of the data to be written  
uint8_t ***In** : (in) A pointer on the data to write  
uint8_t ***Out** : (out) A pointer on the buffer to write to  
uint32_t ***error** : (out) Address of an error code to be set
## 2.2 qwi_setElement
**Purpose**   
Sets a QWI_ELEMENT data structure, so it can be used to encode an element.  
  
**Returns**  
Nothing.  
  
**Usage**  
This function shall be called once before each element encoding.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint16_t **width** : (in) Element width in pixels  
uint16_t **height** : (in) Element height in pixels  
uint16_t **x** : (in) Element horizontal positioning offset in pixels  
uint16_t **y** : (in) Element vertical positioning offset in pixels  
uint8_t **planes** : (in) Element number of planes or channels (1 to 4)  
uint8_t **subsampling** : (in) Element chroma sub-sampling once processed  
uint8_t **colorspace** : (in) Element color space  
uint8_t **depth** : (in) Element bit depth (8,10,12 or 14)  
uint8_t **Q** : (in) Encoding quality parameter (from 100=lossless to 0)  
uint8_t **Qalpha** : (in) Quality parameter for the alpha channel encoding  
uint8_t **maxlayer** : (in) Requested top layer (-1 for auto, or 0 to 9)  
uint8_t **predmode** : (in) Prediction mode  
uint8_t **resiliency** : (in) Stream resiliency level to packet loss (0=none, to 2)  
uint16_t **duration** : (in) Duration when element is a frame of an animation
## 2.3 qwi_encode
**Purpose**  
Encodes an element and writes it to a buffer  
  
**Returns**  
Returns the total number of bytes written into the buffer  
  
**Usage**  
This function shall be called once per element. It may be called several times in the case when an element is requested to be split across several files.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t **downsample** : (in) Downsampling request  
uint8_t **baselayer** : (in) Lowest layer to encode  
uint8_t **toplayer** : (in) Top layer to encode  
int16_t ****data** : (in) Address of a set of pointers on element planes data  
uint8_t ***Out** : (out) A pointer on a buffer to write to  
## 2.4 qwi_setFileHeader
**Purpose**  
Writes the QWI file header to a buffer.  
  
**Returns**  
Returns the total number of bytes written into the buffer.  
  
**Usage**  
This function must be used once at the end of the encoding process to write the header. It cannot be used before because some needed information is not available. For this reason, before encoding, it is necessary to reserve some bytes in the buffer or file to be delivered.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t ***Out** : (out) A pointer on a buffer to write to  
# 3 Decode functions
## 3.1 qwi_getFileHeader
**Purpose**  
Reads a QWI file header from a buffer.  
  
**Returns**  
Returns the total number of bytes read.  
  
**Usage**  
This function shall be called once at the beginning of the decoding process to get the header information.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t ***In** : (in) A pointer on a buffer to read from  
uint32_t ***error** : (out) Address of an error code to be set  
##3.2 qwi_findMetadataSection
**Purpose**  
Looks in a buffer for a particular file or element metadata section.  
  
**Returns**  
If found, returns the offset of the section in the buffer (invalid if not found, but length is set to 0).  
  
**Usage**  
This function may be used when processing File Metadata / Element Metadata sections to find a particular id, and in particular one of those managed by the program.  
  
**Parameters**  
QWI_ELEMENT ***element** : (in) A pointer on a QWI_ELEMENT data structure  
char ***id** : (in) The 3 characters identifier of requested section  
uint8_t **isElement** : (in) 0 when looking for a file metadata section, 1 when element  
uint32_t **offset** : (in) Offset of a search start point in buffer  
uint8_t ***In** : (in) Pointer on the buffer to look in  
uint32_t ***size** : (out) Address of the full metadata section size in the buffer  
uint32_t ***length** : (out) Address of the section extractable data length  
## 3.3 qwi_getMetadataSection
**Purpose**  
Reads (and decompresses if necessary) the first (file or element) metadata section from a buffer.  
  
**Returns**  
Returns the data payload length.  
**buffer Out needs to be freed (with free()) by user once processed.**  
  
**Usage**  
This function shall be used to extract the data from a File or Element Metadata section.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t **nulTerminated** : (in) Request for a nul terminated string  
uint8_t ***In** : (in) A pointer on a buffer to read from  
uint8_t ****Out** : (out) Address of a pointer on a buffer to be allocated  
uint32_t **length** : (out) Address of the extracted data length  
uint32_t ***error** : (out) Address of an error code to be set  
## 3.4 qwi_getElementHeader
**Purpose**  
Reads Element header from a buffer.  
  
**Returns**  
Returns the total number of bytes read from the buffer.  
  
**Usage**  
This function shall be used before each element decoding.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t ***In** : (in) A pointer on a buffer to read from  
## 3.5 qwi_decode
**Purpose**  
Decodes an element data. _mt version decodes it using multiple threads.  
  
**Returns**  
Returns the number of bytes read from the buffer.  
  
**Usage**  
This function shall be used once per element, or several if this element is split across several files.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t **maxthreads** : (in) Maximum number of threads allowed (from 0 for no limit, to 4) 
uint8_t **upscale** : (in) Upscale chroma request  
uint8_t **baselayer** : (in) Lowest layer to decode  
uint8_t **toplayer** : (in) Top layer to decode  
uint8_t ***In** : (in) A pointer on a buffer to read from  
uint16_t ****data** : (out) Address of a set of pointers on element planes data  
void ***bitmap** : (out) Address of a bitmap output buffer (may be set to NULL)  
uint32_t ***error** : (out) Address of an error code to be set
## 3.6 qwi_upscale
**Purpose**  
Chroma upscaling function.  
  
**Returns**  
Nothing.  
  
**Usage**  
This function is not needed in the normal decoding process. However, it may be called to upscale the chroma, if sub-sampled, on an element which color-space is one of YUV, HSV or HSL.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t **upscale** : (in) Upscale chroma request  
uint16_t ****data** : (out) Address of a set of pointers on element planes data  
uint32_t ***error** : (out) Address of an error code to be set
##  3.7 qwi_iColorConversion
**Purpose**  
Color space inverse conversion & clipping function.  
  
**Returns**  
Nothing.  
  
**Usage**  
This function is not needed in the normal decoding process. However it may be called to create a preview of an element whom color-space is RGB, after the decoding of a given layer.  
  
**Parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
uint8_t **toplayer** : (in) Top layer decoded  
uint16_t ****data** : (out) Address of a set of pointers on element planes data  
void ***bitmap** : (out) Address of a bitmap output buffer

