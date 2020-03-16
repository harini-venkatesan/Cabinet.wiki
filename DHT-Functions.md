The DHT functions can be perceived as a black box for FUSE. This DHT black box offers three overall capabilities: `put`, `get`, and `delete` in a hash table manner. This page describes these DHT functions in more detail. There are three types of DHT functions, categorized by 
* [dht_functions.h](https://github.com/harini-venkatesan/Cabinet/blob/test-opendht/dht_functions.h) - These are the FUSE counterpart functions. These should be used in FUSE functions.
* [auxiliary_dht_functions.h](https://github.com/harini-venkatesan/Cabinet/blob/test-opendht/auxiliary_dht_functions.h) - These are mostly larger helper functions. A few of these functions can be used in FUSE functions.
* [functions.h](https://github.com/harini-venkatesan/Cabinet/blob/test-opendht/functions.h) - These are mostly small helper functions. These functions should never be used in FUSE functions.

## dht_functions.h
* **`init_root()`** initializes a root directory `/` with `ID: 1` (this ID is reserved for the root).
* **`dht_create(path_name)`** creates a file with `path_name`
* **`dht_mkdir(path_name)`** creates a directory with `path_name`
* **`dht_remove(path_name)`** removes file or directory at `path_name`
* **`dht_rename(path_from, path_to)`** rename `path_from` to `path_to` (Currently only works on files, not directories)
* **`dht_read(path_name)`** returns the content of file `path_name`
* **`dht_write(path_name. content)`** Append `content` to file `path_name`
* **`dht_readdir(path_name)`** returns all files and directories in `path_name`

## auxiliary_dht_functions.h
* **`parseOutgoingDHT(file)`** converts a `file` data structure to a string with format `id##isExists##isDirectory##content`
* **`parseIncomingDHT(string)`** converts a string with format `id##isExists##isDirectory##content` to a `file`
* **`existing_uuid_key(path_name)`** finds all values at `path_name`, returns the existing (non-deleted) value
* **`file_exists(path_name)`** checks if `path_name` exists
* **`is_directory(path_name)`** checks if `path_name` is a directory
* **`dht_exclusive_put(key, value, isDirectory, verbatim)`** checks if `value` exists at `key`. If it does not, `put` `value` at `key`. If `verbatim`, `put` `value` as is at `key`, otherwise `put` `parseOutgoingDHT(value)` at key

## functions.h
* **`idGenerator()`** generates random 64-bit integer
* **`parent_path(path_name)`** returns parent path of `path_name`
* **`file_name(path_name)`** returns only the file name of `path_name`
* **`asciify(vector<auto>)`** strips and returns the ascii value formed by `vector<auto>`
* **`is_root(path_name)`** checks if `path_name` is root