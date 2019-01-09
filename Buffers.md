####  "… mechanism for reading or manipulating streams of binary data. The Buffer class was introduced as part of the Node.js API to make it possible to interact with octet streams in the context of things like TCP streams and file system operations." Node.js docs
- Buffer is a class in Node.js API to let you manipulate streams of binary data
- Buffers use character codes to store chars, using ascii or unicode
- use unicode if you want to support other languages
- Node buffers read as hex, but accepts decimal
- UTF-8 encodes chars in bytes
- Stream in Node lets you move data in chunks, a text file can be read line by line
- The buffer is the temporary storage (usually RAM) of data while it waits for processing, it is also the layer between binary and characters
- Node has built in methods that allow you to manipulate buffers, but a buffers length cannot be changed, so use concat
