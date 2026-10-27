---
{"dg-publish":true,"permalink":"/dsa/untitled/","tags":["DSA"],"dg-note-properties":{"professor":"BALASU","date":"26-10-2026","subjet":"DSA","tags":["DSA"]}}
---

### INTERNAL 2
## linear ds : 
- data collections whose items are ordered depending on how they are added or
removed.
- Once an item is added, it stays in that position relative to the other
elements that came before and came after it.
- eg : stack, queue, deque, list

## unOrdered list
- abstract ds
- linked list


### - linear

#### 1) stack 
- (sometimes called a “push-down stack”)
- is an ordered collection of items where the addition of new items and the removal of existing items always takes place at the same end.
- end - top
  end opposite top - base
- LIFO - LAST IN FIRST OUT
- is an ordered collection of items where the addition of new items and the removal of existing items always takes place at the same end.
##### STACK OPERATIONS
- stack()
- push(item)
- pop(item)
- peek()
- is_empty()
- size()
#### Implementing A Stack in Python
- the implementation of choice for an abstract data type such as a stack is the creation of a new class. The stack operations are implemented as methods.
- use list to implement stack in python
```
class Stack:
	def __init__(self):
		self.items = []
	
	def is_empty(self):
		return self.items == []
	
	def push(self, item):
		self.items.append(item)
		
	def pop(self) :
		self.pop(item)
		
	def peek(self) :
		return self.items[len(self.items) - 1]
		
	def size(self) :
		return len(self.items)
		
s = Stack()
 print(s.is_empty())
 s.push(4)
 s.push("dog")
 
 print(s.peek())
 s.push(True)
 print(s.size())
 print(s.is_empty())
 
```


# continue -------




# LISTS
- A list is a collection of items where each item holds a relative position with respect to the others. 
- More specifically, we will refer to this type of list as an Unordered list.
### unordered list operations

- list()
- add(item)
- remove(item)
- search(item)
- search(item)
- is_empty()
- size()
- append(item)
- index(item) : returns the position of item in the list.
- insert(pos,item) : adds a new item to the list at position pos.
- pop()
- pop(pos)

### IMPLEMENTATION OF AN UNORDERED LIST
- we use linked list to implement lists 
#### NODE class
- The basic building block for the linked list implementation is the **Node**.
	



