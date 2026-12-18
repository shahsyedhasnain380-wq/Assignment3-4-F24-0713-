# DSA Assignment 3 — Syed Hasnain Shah (F24-0713)

**University:** University of Haripur  
**Department:** Information Technology  
**Program / Section:** Software Engineering / A

## Project
Food Delivery Order Management System (U = 3). The C++ program uses manually implemented data structures and algorithms; it does not use STL containers for the required structures.

## Personalized values
RR = 13, T = 1, U = 3, N = 8 + (13 mod 5) = 11. Order IDs: 1301–1311. VIP ID: 1399. Existing search ID: 1303. Missing ID: 1300. Priority(k) = ((5k + 1) mod 3) + 1.

## Implemented
- Singly linked-list FIFO queue: enqueue, dequeue, front/rear, size, empty-state handling.
- Stable sorted linked-list priority queue.
- Doubly linked-list deque: insertion and deletion at both ends.
- Linear search with comparison count; manual insertion sort; binary search with low/mid/high trace.

## Compile and run
```bash
g++ -std=c++17 -Wall -Wextra Source_Code/Assignment3.cpp -o assignment3
./assignment3
```
Choose option `5` to run all parts.

## Evidence still required from the student's computer
The `Screenshots/` folder intentionally contains an evidence checklist, not fabricated screenshots. Capture original full-desktop images showing the editor with filename, running terminal, banner, taskbar and system clock. Add the hand-drawn priority-queue diagram after the first four insertions. See `Report/Assignment3_Report.pdf` for captions and checklist.
