# NODE.JS
_ref: nodejs.org_  
Node was conceived to accommodate asynch programming. As an asynchronous event driven JavaScript runtime, Node is designed to build scalable network applications.  
process.argv is and array of strings, [0] is the command "node", and [1] is the file </tmp.showargv.js>  
So the actual arguments start at index 2.  

### NPM
require('module') to import it.  
Install desired module with npm i <module name>. node_modules will be created.  
Run npm init to create package.json, dependencies will be listed there, npm install will add new dependencies to list.  
Running npm i without naming a package will install all the dependencies listed in package.json  

### File System Module  
readFile reads a file and calls a callback with the contents  
`let {readFile} = require("fs");   
readFile("file.txt", "utf8", (error, text) => {  
if (error) throw error;  
console.log("The file contains:", text);  
});`  
Use "utf8" unless you know otherwise, if you leave it blank you get a buffer obj.  
writeFile writes a file to disk:  
`const {writeFile} = require("fs");
writeFile("graffiti.txt", "Node was here", err => {
if (err) console.log(`Failed to write file: ${err}`);
else console.log("File written.");
});
`  
Strings will default to UTF-8.  
readdir -> returns files in a dir as an array of strings, 
stat -> retrieve info about a file,  
rename -> will rename a file,  
unlink -> will remove one,  
Most take a callback function as the last param, which they call either with an error (the first arg) or a result (the second).  
readfile can me async:  
`const {readFile} = require("fs").promises;
readFile("file.txt", "utf8")
.then(text => console.log("The file contains:", text));`  
or sync:  
`const {readFileSync} = require("fs");
console.log("The file contains:",  
readFileSync("file.txt", "utf8"));`
### HTTP Module
You can make a simple server on your local machine, localhost at the port you define.  
### Streams
You can write and read in streams rather than one shot.  
Reading from a stream is done using event handlers rather than methods. 
Streams have "data" and "end" events.  
createWriteStream and createReadStream are fs functions.  
You must write to process.stdout rather than console.log as console.log adds newline characters  

