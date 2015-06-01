To make the library able to read your disk, you must provide the following functions in your disk handler:

`string:data = disk:read(number:address, number:size)`: `address` is a number between 0 and n-1. If `address+size > sizeOfTheDisk`, size is reduced to match the end of the disk.

`disk:write(number:address, string:data)`: if `address + #data > sizeOfTheDisk`, data is trimmed to match the end of the disk.

`disk:flush()`: force the write of the cache on the disk.