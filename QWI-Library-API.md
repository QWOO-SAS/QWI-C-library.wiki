# Data structures
## QWI_FILE

Name | Type | Description
-------------------------
size | uint64_t | File size
-------------------------
version | int32_t | Stream format version
-------------------------
type | uint8_t | Type of the content
-------------------------
split | uint8_t | File is part of a bunch
-------------------------
base | uint8_t | Lowest layer in the file (when split)
-------------------------
top | uint8_t | Top most layer in the file (when split)
-------------------------
elements | uint16_t | Number of elements in the file
-------------------------
optionals uint32_t Size in bytes of file optional sections
