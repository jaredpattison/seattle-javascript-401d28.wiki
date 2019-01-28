### Hash - Result of an algorithm that converts a string into a value -> index
### Buckets - What is contained at each index 
### Collision - More than one key is hashed to the same location
- Every bucket holds a key-value pair
- The key is a string which gets hashed into an integer
- Create an array, 1024 is a good size
- Add or Multiply ASCII values
- Multiply by a large number (599)
- Divide by total size of the array
- Insert into the array at that index
- Each bucket is initialized as a LinkedList, and can store multiple key/value pairs
### Load Factor
- To dense means many collisions
- To sparse means a waste of space
- By calculating a load factor a table can know when to grow
### Methods
- Add() => send key to GetHash method, check that index, add the new key/value pair
- Find() => send key to GetHash, iterate through appropriate bucket looking for key
- GetHash() => accepts a key as a string, conduct hash, return index 












