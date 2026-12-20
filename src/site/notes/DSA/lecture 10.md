---
{"dg-publish":true,"permalink":"/dsa/lecture-10/","tags":["DSA"],"dg-note-properties":{"professor":"BALASU","date":"20-12-2026","subjet":"DSA","tags":["DSA"]}}
---

## TREES 

- Non linear data structure
- consisting of a finite collection of nodes connected by edges, organized in a hierarchical relationship.
- A tree containing n nodes has exactly n − 1 edges.

### vocabulary :
- node : 
- edge : connects two nodes
- root : only node in the tree that has  no incoming edges
- path : ordered list of nodes that are connected by edges
- children : 
- parent : 

- sibling nodes  : children of the same parent
- subtree : 

- leaf node : node that has no children

- **level :** The level of a node n is the number of edges on the path from the root node to n.
- **height :** The height of a tree is equal to the maximum level of any node in the tree.



## binary tree

- A binary tree is a tree in which each node has at most two children, designated as the left child and the right child.
- max num of nodes at a level : 2^level
- max num of nodes at height h : 2^(h+1) - 1


### applications of binary tree

- expression evaluation : (A + B)*C

![Pasted image 20261220185704.png](/img/user/Pasted%20image%2020261220185704.png)

- BINARY HEAP : binary-tree-based structures used to implement priority queues.
- SERACHING STRUCTURES : Binary Search Trees use binary tree structures to organize data and support efficient searching.
- HIERARCHICAL DECISION MAKING : Binary trees can represent yes/no decisions.


### BINARY TREE IMPLEMANTATION

| Function            | Purpose                   |
| ------------------- | ------------------------- |
| `BinaryTree()`      | Creates a new binary tree |
| `get_left_child()`  | Returns the left subtree  |
| `get_right_child()` | Returns the right subtree |
| `set_root_val(val)` | Sets the root value       |
| `get_root_val()`    | Returns the root value    |
| `insert_left(val)`  | Inserts a left child      |
| `insert_right(val)` | Inserts a right child     |