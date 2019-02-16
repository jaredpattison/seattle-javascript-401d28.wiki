## Terminology
- Linked List - A data structure that contains nodes that links/points to the next node in the list
- Singly - Singly refers to the number of references the node has. A Singly linked list means that there is only one -reference, and the reference points to the Next node in a linked list
- Doubly - Doubly refers to there being two (double) references within the node - a Doubly linked list means that there is a reference to both the Next and Previous node
- Node - Nodes are the individual items/links that live in a linked list. Each node contains the data for each link
- Next - Each node contains a property called Next. This property contains the reference to the next node
- Head - The Head is a reference type of type Node to the first node in a linked list
- Current - The Current reference is a reference type of type Node that is currently being looked at - this node is traditionally used when traversing through a full linked list - when traversing, you typically reset the current to the head to guarantee you are starting from the beginning of the linked list
## Traversal
- When traversing a linked list, you are not able to use a foreach or for loop
- We depend on the Next value in each node to guide us where the next reference is pointing
- The Next property is exceptionally important because it will lead us where the next node is and allow us to extract the data appropriately
- The best way to approach a traversal is through the use of a while() loop
- This allows us to continually check that the Next node in the list is not null
- If we accidentally end up trying to traverse on a node that is null, a NullReferenceException gets thrown and our program will crash/end
- When traversing through a linked list, the Current node is the most helpful
- The Current will tell us where exactly in the linked list we are and will allow us to move/traverse forward until we hit the end
- The Big O of time for a Find would be O(n)
- The Big O of space for a ‘Find’ would be a O(1)
