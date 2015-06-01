This page documents only the functions returned by the library, not the internal functions.

`fs` is a mounted File System.
`module` is the table returned by the library file.

* `file, [string:err] = fs:open(string:path, [string:mode])`
Return a file handler, fully compatible with the default Lua file handler, with all methods. Return `nil` in case of error, like the normal `io.open()` function.

* `partition, [string:err] = module:mount(disk:disk)`
Return a mounted partition object, or `nil` and an error in case of failure.

--TODO make a full documentation