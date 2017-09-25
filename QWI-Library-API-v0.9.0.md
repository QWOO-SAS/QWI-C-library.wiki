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
|optionals | uint32_t | Size in bytes of file optional sections|

The QWI_FILE structure is updated along the encoding process to build the file header, and is used to manage the decoding process.
## 1.2 QWI_ELEMENT
|Name|Type|Description|
|-----|:---:|------------|
|file|QWI_FILE|The QWI_FILE structure the QWI_ELEMENT relates to|
|size|uint32_t|Size in bytes of the element|
|optionals|uint32_t|Size in bytes of element optional sections|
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
## 2.1 qwi_setOptionalSection

**Purpose**  
Writes a file or element optional section to the output buffer  
**Returns**  
Returns the total length in bytes of written data  
**parameters**  
QWI_ELEMENT ***element** : (inout) A pointer on a QWI_ELEMENT data structure  
char ***id** : (in) A pointer on a 3 characters string defining the section type  
uint8_t **isElement** : (in) 0 when writing a file optional section, 1 when element  
uint32_t **length** : (in) length of the data to be written  
uint8_t ***In** : (in) A pointer on the data to write  
uint8_t ***Out** : (out) A pointer on the buffer to write to  
uint32_t ***error** : (out) Address of an error code to be set  