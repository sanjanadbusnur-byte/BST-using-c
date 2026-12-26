# Binary Search Tree (BST) Implementation Using C

## 1. Project Information

- **Project Title:** Implementation of Binary Search Tree Using C
- **Subject:** Data Structures and Applications
- **Subject Code:** BCSPCC313
- **Department:** Information Science and Engineering
- **Semester:** III Semester
- **College:** Bapuji Institute of Engineering and Technology, Davangere
- **Programming Language:** C

## 2. Introduction

A Binary Search Tree (BST) is a non-linear data structure in which each node contains data and has at most two children: left and right.

The BST follows these properties:

- Elements smaller than the root are stored in the left subtree.
- Elements greater than the root are stored in the right subtree.
- Both subtrees follow the same BST property.

BST supports efficient insertion, deletion and searching operations.

## 3. Problem Statement

Develop a menu-driven C program to implement a Binary Search Tree and perform insertion, searching, deletion and tree traversal operations.

## 4. Objectives

1. To understand Binary Search Tree concepts.
2. To implement BST using C programming.
3. To perform insertion and deletion operations.
4. To search for a particular element.
5. To perform different tree traversals.
6. To analyse time and space complexity.

## 5. Operations Implemented

| Operation | Description |
|---|---|
| Insertion | Adds a new node to the BST. |
| Searching | Searches for a given element. |
| Deletion | Removes a node from the BST. |
| Inorder | Displays Left → Root → Right. |
| Preorder | Displays Root → Left → Right. |
| Postorder | Displays Left → Right → Root. |

## 6. Example BST

Elements inserted:

`50, 30, 70, 20, 40, 60, 80`

```text
          50
        /    \
       30     70
      / \    / \
     20  40 60  80
```

## 7. Sample Output

```text
Inorder:
20 30 40 50 60 70 80

Preorder:
50 30 20 40 70 60 80

Postorder:
20 40 30 60 80 70 50

Search 40:
Element found

Delete 30:
Node deleted

Inorder after deletion:
20 40 50 60 70 80
```

## 8. Time Complexity Analysis

Let n represent the number of nodes.

| Operation | Average Case | Worst Case |
|---|---|---|
| Insertion | O(log n) | O(n) |
| Searching | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

### Space Complexity

- Storage: O(n)
- Recursive operations: O(h), where h is the height of the tree.

## 9. Applications

1. Searching and sorting data.
2. Maintaining sorted data.
3. Implementing dictionaries.
4. Finding minimum and maximum elements.
5. Database indexing concepts.

## 10. How to Compile and Run

Using GCC:

```bash
gcc bst.c -o bst
```

Run the program:

```bash
./bst
```

On Windows:

```bash
bst.exe
```

## 11. Learning Outcomes

- Understood the structure and properties of BST.
- Implemented BST using dynamic memory allocation.
- Learned insertion, searching and deletion.
- Performed different tree traversals.
- Analysed time and space complexity.

## 12. Conclusion

The Binary Search Tree was successfully implemented using C programming. The project demonstrates insertion, deletion, searching and traversal operations. BST provides efficient data management when the tree is balanced.

## 13. References

1. Data Structures and Applications course materials.
2. Fundamentals of Data Structures in C.
3. https://www.geeksforgeeks.org/introduction-to-binary-search-tree-data-structure-and-algorithm-tutorials/
4. https://www.programiz.com/dsa/binary-search-tree

---
**Project:** BST Implementation Using C  
**Subject:** BCSPCC313  
**College:** BIET, Davangere
