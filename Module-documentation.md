This page documents only the functions returned by the library, not the internal functions.

`fs` is a mounted File System.
`module` is the table returned by the library file.

* `partition, [string:err] = module:mount(disk:disk)`
Return a mounted partition object, or `nil` and an error in case of failure.

* `file, [string:err] = fs:open(string:path, [string:mode])`
Return a file handler, fully compatible with the default Lua file handler, with all methods. Return `nil` in case of error, like the normal `io.open()` function.

* `table:list, [string:err] = fs:list(string:path, [boolean:details])`
Return a list of file (as a table of entries) in the directory "path", or `nil` and an error. If "details" is set, it will return a more detailed list, with all entry fields.

* `string:newName, [string:err] = fs:rename(string:pathFrom, string:pathTo)`
Rename the file/directory "pathFrom" to "pathTo", and return the new name, or `nil` and an error.

* `boolean:ok, [string:err] = fs:remove(string:path)`
Delete the file/directory "path", and return `true`, or `nil` and an error.

* `string:name = fs:tmpname()`
Return a name for a temporary file. Actually based on `os.clock()`.

* `boolean;ok, [string:err] = fs:umount()`
Un-mount a mounted partition. Return `true`, or `nil` and an error.

--TODO make a full documentation