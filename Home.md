# 1	Suffix tree overview
This implementation of the Ukkonen suffix tree is a direct port of the schmidda Ukkonen suffix tree implantation in C.
* http://programmerspatch.blogspot.com/2013/02/ukkonens-suffix-tree-algorithm.html
* https://github.com/schmidda/ukkonen-suffixtree

# 2	Ukkonen suffix tree structure
Test string: banana

## 2.1	Conceptual
![](figures/schmidda-ukkonen-suffixtree-figure1.png)

_Figure 1_
## 2.2	Implementation
The schimidda implementation of the Ukkonen suffix tree constructs the tree in the style of a general tree with left child/right sibling.

http://www2.cs.uregina.ca/~beattieb/CS340/notes/09%20-%20Non-Binary%20Trees.pdf

### 2.2.1	Implementation without suffix links
![](figures/schmidda-ukkonen-suffixtree-figure2.png)

_Figure 2_
### 2.2.2	Implementation with suffix links
![](figures/schmidda-ukkonen-suffixtree-figure3.png)

_Figure 3_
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
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>Node&lt;T&gt;</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>Value</td>
    <td>T</td>
    <td></td>
    <td></td>
  </tr>
</table>

## 3.3	SuffixTreeNode
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>SuffixTreeNode</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td>Node&lt;string&gt;</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>MAX_LIST_CHILDREN</td>
    <td>int</td>
    <td>6</td>
    <td></td>
  </tr>
  <tr>
    <td>LEN_MASK</td>
    <td>int</td>
    <td>0x7FFFFFFF</td>
    <td></td>
  </tr>
  <tr>
    <td>KIND_MASK</td>
    <td>int</td>
    <td>0x80000000</td>
    <td></td>
  </tr>
  <tr>
    <td>BAR_VALUE</td>
    <td>int</td>
    <td>61708863</td>
    <td></td>
  </tr>
  <tr>
    <td>BAR_SPACE</td>
    <td>int</td>
    <td>536870912 (0x20000000)</td>
    <td></td>
  </tr>
  <tr>
    <td>DerivedValue</td>
    <td>string</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Start</td>
    <td>int</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Length</td>
    <td>int</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>SuffixLinkNode</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>NextNode</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ChildNode</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ChildNodeTable</td>
    <td>IDictionary&lt;char, LinkedList&lt;SuffixTreeNode&gt;&gt;</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>PARENT_HASH</td>
    <td>bool</td>
    <td>PARENT_HASH(SuffixTreeNode p)</td>
    <td></td>
  </tr>
  <tr>
    <td>PARENT_LIST</td>
    <td>bool</td>
    <td>PARENT_LIST(SuffixTreeNode p)</td>
    <td></td>
  </tr>
  <tr>
    <td>GetEnd</td>
    <td>int</td>
    <td>GetEnd(int max)</td>
    <td></td>
  </tr>
  <tr>
    <td>FindChild</td>
    <td>char</td>
    <td>FindChild(char c)</td>
    <td></td>
  </tr>
  <tr>
    <td>GetNumChildren</td>
    <td>int</td>
    <td>GetNumChildren()</td>
    <td></td>
  </tr>
  <tr>
    <td>GetChildren</td>
    <td>IEnumerable&lt;SuffixTreeNode&gt;</td>
    <td>GetChildren()</td>
    <td></td>
  </tr>
  <tr>
    <td>AddChildToChildNodeTable</td>
    <td>void</td>
    <td>AddChildToChildNodeTable(SuffixTreeNode node)</td>
    <td></td>
  </tr>
  <tr>
    <td>AppendSiblingNode</td>
    <td>void</td>
    <td>AppendSiblingNode(SuffixTreeNode node)</td>
    <td></td>
  </tr>
  <tr>
    <td>AddChildNode</td>
    <td>void</td>
    <td>AddChildNode(SuffixTreeNode node)</td>
    <td></td>
  </tr>
  <tr>
    <td>SplitNode</td>
    <td>SuffixTreeNode</td>
    <td>SplitNode(int loc)</td>
    <td></td>
  </tr>
  <tr>
    <td>PrintBars</td>
    <td>void</td>
    <td>PrintBars(int[] bars, bool skip_last)</td>
    <td></td>
  </tr>
  <tr>
    <td>PrintBarLine</td>
    <td>void</td>
    <td>PrintBarLine(int[] bars)</td>
    <td></td>
  </tr>
  <tr>
    <td>SetLastBar</td>
    <td>void</td>
    <td>SetLastBar(int[] bars, int mode)</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GenerateLabel</td>
    <td>string</td>
    <td>GenerateLabel(SuffixTreeNode v, int e)</td>
    <td></td>
  </tr>
  <tr>
    <td>PrintLabel</td>
    <td>void</td>
    <td>PrintLabel(SuffixTreeNode v, int e)</td>
    <td></td>
  </tr>
  <tr>
    <td>PrintNode</td>
    <td>void</td>
    <td>PrintNode(IEnumerable<SuffixTreeNode> iter, int[] bars, int e)</td>
    <td></td>
  </tr>
  <tr>
    <td>AddBar</td>
    <td>int[]</td>
    <td>AddBar(int[] bars, int bar)</td>
    <td></td>
  </tr>
  <tr>
    <td>PrintTree</td>
    <td>void</td>
    <td>PrintTree(int e)</td>
    <td></td>
  </tr>
</table>

## 3.4	SuffixTree
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>SuffixTree</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td>Node&lt;string&gt;</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>RootNode</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>PrintTree</td>
    <td>void</td>
    <td>PrintTree()</td>
    <td></td>
  </tr>
</table>

## 3.5	SuffixTreeNodePosition
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>SuffixTreeNodePosition</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>RootNode</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>AtEdgeEnd</td>
    <td>bool</td>
    <td>AtEdgeEnd(int e)</td>
    <td></td>
  </tr>
  <tr>
    <td>Continues</td>
    <td>bool</td>
    <td>Continues(char c, int e)</td>
    <td></td>
  </tr>
</table>

## 3.6	SuffixTreePath
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>SuffixTreePath</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>Start</td>
    <td>int</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Location</td>
    <td>int</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Prepend</td>
    <td>void</td>
    <td>Prepend(int len)</td>
    <td></td>
  </tr>
</table>

## 3.7	SuffixTreeBuilder
<table>
  <tr>
    <td><strong>Class name</strong></td>
    <td>SuffixTreeBuilder</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td><strong>Parent class name</strong></td>
    <td></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td colspan="4"><strong>Methods</strong></td>
  </tr>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Return type</strong></td>
    <td><strong>Signature</strong></td>
    <td><strong>Description</strong></td>
  </tr>
  <tr>
    <td>_root</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td>Root node of the suffix tree. Identified by SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = 0.</td>
  </tr>
  <tr>
    <td>_f</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td>First node of the suffix tree. Represents the entire string of the suffix tree was built. Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue.</td>
  </tr>
  <tr>
    <td>_current</td>
    <td>SuffixTreeNode</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>_last</td>
    <td>SuffixTreeNodePosition</td>
    <td></td>
    <td>Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue.</td>
  </tr>
  <tr>
    <td>_oldBeta</td>
    <td>SuffixTreeNodePosition</td>
    <td></td>
    <td>Initialized to SuffixTreeNode.Start = 0 and SuffixTreeNode.Length = int.MaxValue.</td>
  </tr>
  <tr>
    <td>_oldj</td>
    <td>int</td>
    <td></td>
    <td>Last value of j in the previous extension. _oldj = i, if j &gt; i (current position in string being parsed). Otherwise j.</td>
  </tr>
  <tr>
    <td>_e</td>
    <td>int</td>
    <td></td>
    <td>Global position of string being parsed.</td>
  </tr>
  <tr>
    <td>WalkDown</td>
    <td>SuffixTreeNodePosition</td>
    <td>WalkDown(SuffixTreeNode v, SuffixTreeNode p)</td>
    <td></td>
  </tr>
  <tr>
    <td>FindBeta</td>
    <td>SuffixTreeNodePosition</td>
    <td>FindBeta(string str, int j, int i)</td>
    <td></td>
  </tr>
  <tr>
    <td>UpdateCurrentSuffixLinkNode</td>
    <td>void</td>
    <td>UpdateCurrentSuffixLinkNode(SuffixTreeNode v)</td>
    <td></td>
  </tr>
  <tr>
    <td>UpdateOldBeta</td>
    <td>void</td>
    <td>UpdateOldBeta(SuffixTreeNodePosition p, int i)</td>
    <td></td>
  </tr>
  <tr>
    <td>Extension</td>
    <td>bool</td>
    <td>Extension(string str, int i)</td>
    <td></td>
  </tr>
  <tr>
    <td>Phase</td>
    <td>void</td>
    <td>Phase(string str, int i)</td>
    <td></td>
  </tr>
  <tr>
    <td>SetE</td>
    <td>void</td>
    <td>SetE(SuffixTreeNode v)</td>
    <td>Walks tree starting at v. If v is a leaf node, set v.Length = _e – v.Start + 1. In otherwords, if Length == int.MaxValue, update to Length to remaining string length + 1.</td>
  </tr>
  <tr>
    <td>BuildSuffixTree</td>
    <td>SuffixTree</td>
    <td>BuildSuffixTree(string str)</td>
    <td></td>
  </tr>
</table>

# 4	Phases
Test string: banana

## 4.1	Phase 0
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 0               | |
| _root        | 0, 0            | Initialized. |
| _f           | 0, int.MaxValue | Initialized. Assigned as ChildNode to _root. |
| _oldj        | 0               | |
| _e           | 0               | |

### 4.1.1	Phase 0 output
```
[R]-b*
```
### 4.1.2	Phase 0 diagram
![](figures/schmidda-ukkonen-suffixtree-figure4.png)

_Figure 4_
## 4.2	Phase 1
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 1               | |
| loop j       | 0..1            | 1 iterations. |
| _oldj        | 1               | |
| _e           | 1               | |

### 4.2.1	Phase 1, extension 1, iteration 2
![](figures/schmidda-ukkonen-suffixtree-figure5.png)

_Figure 5_
#### 4.2.1.1	Phase 1, extension 1, iteration 2 output
```
[R]-ba*
-a*
```
#### 4.2.1.2	Phase 1, extension 1, iteration 2 diagram
## 4.3	Phase 2
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 2               | |
| loop j       | 1..2            | 2 iterations. |
| _oldj        | 2               | |
| _e           | 2               | |

### 4.3.1	Phase 2, extension 2, iteration 2
#### 4.3.1.1	Phase 2, extension 2, iteration 2 output
```
[R]-ban*
-an*
-n*
```
#### 4.3.1.2	Phase 2, extension 2, iteration 2 diagram
![](figures/schmidda-ukkonen-suffixtree-figure6.png)

_Figure 6_
## 4.4	Phase 3
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 3               | |
| loop j       | 2..3            | 2 iterations. Break. |
| _oldj        | 3               | |
| _e           | 3               | |

### 4.4.1	Phase 3, extension 2, iteration 2
#### 4.4.1.1	Phase 3, extension 2, iteration 2 output
```
[R]-bana*
-ana*
-na*
```
#### 4.4.1.2	Phase 3, extension 2, iteration 2 diagram
![](figures/schmidda-ukkonen-suffixtree-figure7.png)

_Figure 7_
## 4.5	Phase 4
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 4               | |
| loop j       | 3..4            | 1 iterations. Break. |
| _oldj        | 3               | |
| _e           | 4               | |

### 4.5.1	Phase 4, extension 3, iteration 1
##### 4.5.1.1	Phase 4, extension 3, iteration 1 output
```
[R]-banan*
-anan*
-nan*
```
#### 4.5.1.2	Phase 4, extension 3, iteration 1 diagram
![](figures/schmidda-ukkonen-suffixtree-figure8.png)

_Figure 8_
## 4.6	Phase 5
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 5               | |
| loop j       | 3..5            | 1 iterations. Break. |
| _oldj        | 3               | |
| _e           | 5               | |

### 4.6.1	Phase 5, extension 3, iteration 1
#### 4.6.1.1	Phase 5, extension 3, iteration 1 output
```
[R]-banana*
-anana*
-nana*
```
#### 4.6.1.2	Phase 5, extension 3, iteration 1 diagram
![](figures/schmidda-ukkonen-suffixtree-figure9.png)

_Figure 9_
## 4.7	Phase 6
| Variable     | Value           | Comments     |
| :----------- | :-------------- | :----------- |
| i            | 6               | |
| loop j       | 3..6            | 4 iterations. |
| _oldj        | 6               | |
| _e           | 6               | |

### 4.7.1	Phase 6, extension 3, iteration 1
![](figures/schmidda-ukkonen-suffixtree-figure10.png)

_Figure 10_
### 4.7.2	Phase 6, extension 4, iteration 2
![](figures/schmidda-ukkonen-suffixtree-figure11.png)

_Figure 11_
### 4.7.3	Phase 6, extension 5, iteration 3
![](figures/schmidda-ukkonen-suffixtree-figure12.png)

_Figure 12_
### 4.7.4	Phase 6, extension 6, iteration 4
#### 4.7.4.1	Phase 6, extension 6, iteration 4 output
```
[R]-banana$
-a-na-na$
-$
-$
-na-na$
-$
-$
```
#### 4.7.4.2	Phase 6, extension 6, iteration 4 diagram
![](figures/schmidda-ukkonen-suffixtree-figure13.png)

_Figure 13_
## 4.8	Final, post set_e
### 4.8.1	Final, post set_e output
```
[R]-banana$
-a-na-na$
-$
-$
-na-na$
-$
-$
```
### 4.8.2	Final, post set_e diagram
![](figures/schmidda-ukkonen-suffixtree-figure14.png)

_Figure 14_

