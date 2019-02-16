## Tree Terms
- Node - a node is the individual item/data that make up the data structure
- Root - The root is the first/top Node in a tree
- Left Child - The node that is positioned to the left of the root
- Right Child - The node that is positioned to the right of the root
- Edge - The edge in a tree is the link between two nodes
- Leaf - A leaf is the node that does not contain either a left child or a right child node
- Height - The height of a tree is determined by the number of edges from the root to the bottom most node
## Traversals
### Depth First
- Depth first is a traversal that traverses the depth (height) of the tree
- Preorder 
  - Root, Left, Right
- Inorder
  - Left, Root, Right
- Postorder
  - Left, Right, Root
### Breadth First
- The breadth first traversal iterates through the tree by going through each level of the tree node by node
- Traditionally the breadth first traversal leverages a queue to traverse the width (or the breadth) of the tree
## Binary Trees
- Binary Trees are trees that only contain no more than 2 children
- There is not a specific sorting order for a binary tree
- Nodes can be added into a binary tree wherever space allows
- The Big O time of an insertion an searching in a Binary tree will always be O(n)
## Binary Search Trees
- A binary search tree is a type of tree that does have structure attached to it
- The tree is organized in a manner where all values that are smaller than the root are placed to the left, and all values that are larger than the root are placed to the right
- Searching a BST can be done quickly, because all you do is compare the node you are searching for against each root of the tree
- Dependent on the value being larger or smaller, will determine the direction on which you will traverse
- The Big O of a Binary Search Tree for insertion and search is O(log n
