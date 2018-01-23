# 1	Suffix tree overview
This implementation of the Ukkonen suffix tree is a direct port of the schmidda Ukkonen suffix tree implantation in C.
* http://programmerspatch.blogspot.com/2013/02/ukkonens-suffix-tree-algorithm.html
* https://github.com/schmidda/ukkonen-suffixtree

# 2	Ukkonen suffix tree structure
Test string: banana

## 2.1	Conceptual
## 2.2	Implementation
The schimidda implementation of the Ukkonen suffix tree constructs the tree in the style of a general tree with left child/right sibling.

http://www2.cs.uregina.ca/~beattieb/CS340/notes/09%20-%20Non-Binary%20Trees.pdf

### 2.2.1	Implementation without suffix links
### 2.2.2	Implementation with suffix links
# 3	Implementation details
## 3.1	Implementation description
The schmidda implementation of the Ukkonen suffix tree algorithm uses the following state variables while building the suffix tree:

| Variable      | Description      |
| :------------ | :--------------- |
| _root         | Root node of the suffix tree. Identified by SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = 0. |
| _f            | First node of the suffix tree. Represents the entire string of the suffix tree was built. Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue. |
| _current      | |
| _last         | Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue. |
| _oldBeta      | Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue. |
| _oldj         | Last value of j in the previous extension. _oldj = i, if j > i (current position in string being parsed). Otherwise j. |
| _e            | Global position of string being parsed. A side effect, all the leaf nodes of the suffix tree end with the _e-th character as it’s being built. In the example, where the test string is “banana”, when _e = 0, the character ‘b’ is the first ChildNode of the RootNode and the last character of the leaf nodes. When _e = 6, the length of the string and the ‘\0’ character of the string, the suffix tree terminal character ‘$’ is the last character of the leaf nodes. |

### 3.1.1	Global string variable
The global string variable, char *str, in the schmidda implementation was removed in the C# port in favor of keeping a reference to the string in each node, SuffixTreeNode.Value.

### 3.1.2	String terminal character ‘\0’
It is important to note that the schmidda implementation uses the ‘\0’ character (string terminal character) to distinguish suffixes from repeating characters in a string. For example, given the test string “banana”, the ‘$’ character is used to distinguish between suffixes “anana$” and “ana$”. Here, “ana” could be a prefix of “anana”.

### 3.1.3	ChildNode (left node) and ChildNodeTable (lookup table)
The schmidda implementation uses a left child, right sibling general tree structure (see Figure 2). This means that each depth of a ChildNode can be conceptualized as a singly linked list. However, the schmidda implementation switches to a hashtable (in this port, an IDictionary<char, LinkedList<SuffixTreeNode>>) when the length of ChildNode > MAX_LIST_CHILDREN (6).

For the C# port, I’ve left the ChildNodeTable in place, however, in my opinion the implementation should be simplified by always using a Dictionary and using the left child/right sibling linked list.

## 3.2	Node<T>
## 3.3	SuffixTreeNode
## 3.4	SuffixTree
## 3.5	SuffixTreeNodePosition
## 3.6	SuffixTreePath
## 3.7	SuffixTreeBuilder
# 4	Phases
Test string: banana

## 4.1	Phase 0
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 0               |  |
| _root        | 0, 0            | Initialized. |
| _f           | 0, int.MaxValue | Initialized. Assigned as ChildNode to _root. |
| _oldj        | 0               | |
| _e           | 0               | |

### 4.1.1	Phase 0 output
[R]-b*

### 4.1.2	Phase 0 diagram

## 4.2	Phase 1
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 1               |  |
| loop j       | 0..1            | 1 iterations. |
| _oldj        | 1               | |
| _e           | 1               | |

### 4.2.1	Phase 1, extension 1, iteration 2
#### 4.2.1.1	Phase 1, extension 1, iteration 2 output
[R]-ba*
-a*

#### 4.2.1.2	Phase 1, extension 1, iteration 2 diagram

