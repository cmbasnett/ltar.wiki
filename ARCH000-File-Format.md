This page describes the format for game archive files (`*.ARCH000`) files found in F.E.A.R. and other games running on the [Lithtech Jupiter Engine](https://en.wikipedia.org/wiki/LithTech#LithTech_Jupiter).

All binary numeric values are in big-endian bye-order.

# Header
| Name | Type | Notes |
|-|-|-|
| Magic | `char[4]` | Always `LTAR`.
| Version | `uint32` | Always `3`
| StringTableLength | `uint32`
| DirectoryCount | `uint32`
| FileCount | `uint32`
| StringTable | `char[StringTableLength]`
| Files | `File[FileCount]`
| Directories | `Directory[DirectoryCount]`

# File
| Name | Type | Notes |
|-|-|-|
| NameOffset | `uint32` | Relative byte offset to a [null-terminated string](https://en.wikipedia.org/wiki/Null-terminated_string) in the `StringTable`.
| DataOffset | `uint64` | Absolute(?) byte offset to the file data.
| Size | `uint64` | Size of the file in bytes.
| CompressedSize[†]() | `uint64` | Compressed file size in bytes.
| Flags | `uint32` | Always `0`.

† This is speculative, as other archive files are known to store a file-size and a "size-on-disk" (compressed size). However, it seems as though this is perhaps a vestige of an unused feature of the archive system, as the `Size` and `CompressedSize` are always identical.

# Directory
| Name | Type | Notes |
|-|-|-|
| NameOffset | `uint32` | Relative byte offset to a [null-terminated string](https://en.wikipedia.org/wiki/Null-terminated_string) in the `StringTable`.
| ChildIndex | `int32` | 
| SiblingIndex | `int32` | 
| FileCount | `uint32` | Number of files in the directory.