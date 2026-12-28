# Data Structures and Algorithms

A curated collection of C, C++ and Java implementations from my Logic Building (LB) coursework and programming practice at Marvellous Infosystems. The examples explore fundamental data structures, algorithm design and problem solving.

## Contents

| Language | Topics |
| --- | --- |
| C | Arrays, strings, recursion, singly/doubly and circular linked lists, stacks, queues, binary search trees, middle-element and cycle detection |
| C++ | Linked lists, stacks, queues and bit manipulation |
| Java | Linked lists, stacks, queues, linear and binary search, bubble/selection/insertion sort, matrix operations |

Each example is stored separately to prevent collisions between entry points and helper classes. See [SOURCE-INDEX.md](SOURCE-INDEX.md) for original filenames and provenance.

## Running examples

Install GCC or Clang, a C++17 compiler, and a JDK. From the repository root:

```bash
gcc -std=c11 C/Linked-Lists/singly-linked-list/program318.c -o /tmp/list-demo
/tmp/list-demo

g++ -std=c++17 CPP/Linked-Lists/SinglyLL/SinglyLL.cpp -o /tmp/cpp-list-demo
/tmp/cpp-list-demo

cd Java/Sorting/insertion-sort
javac program534.java
java program534
```

Compile Java examples separately because some define helper classes with identical names. Follow the prompts for input; binary search requires ascending sorted data.

## Algorithm complexity reference

| Algorithm | Time | Auxiliary space |
| --- | --- | --- |
| Linear search | O(n) | O(1) |
| Iterative binary search | O(log n) | O(1) |
| Bubble sort (included fixed-pass version) | O(n²) | O(1) |
| Selection sort | O(n²) | O(1) |
| Insertion sort | O(n²) worst case | O(1) |
| Linked-list traversal | O(n) | O(1) |
| Slow/fast pointer cycle detection | O(n) | O(1) |
| Unbalanced BST search | O(h), where h is height | Depends on implementation |

Complexities describe the core algorithms, not console output or test setup.

## Verification and limitations

All selected source files were individually compiled during preparation. This is not a comprehensive correctness or memory-safety audit. These educational implementations may have limitations around empty inputs, bounds, allocation failures, memory cleanup, underflow sentinels and repeated calls (including static counters in tree examples). They are not production libraries. One incorrect method call in the bidirectional search demonstration was corrected; see the source index.

## Acknowledgements

These examples originate from LB training at Marvellous Infosystems. This repository is a curated educational portfolio, not a claim of original algorithm invention or independent authorship of all training material. Publish only material for which sharing is permitted.

## Author

Sejal Rode — M.Sc. Computer Science

[GitHub profile](https://github.com/sejalrode)
