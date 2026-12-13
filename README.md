Assignment 3 – Hospital OPD Token System
Student Information
Name: Ayesha Atiq
Roll Number: F24-0680
Course: Data Structures and Algorithms
Assignment: 3
Project Description
This C++ program demonstrates different data structures and searching techniques through a Hospital OPD Token System. It manages patient records and shows how patients can be served in different ways.
Personalized Parameters
RR = 80
T = 8
U = 0
Number of records (N) = 8
VIP patient ID = 8099
Main Features
1. Queue Using Singly Linked List
Adds patient records at the rear using enqueue().
Removes patients from the front using dequeue().
Displays the front, rear, and current queue size.
Follows the FIFO (First In, First Out) rule.
2. Priority Queue Using Sorted Linked List
Inserts patient records according to their priority.
Priority 1 is served before priority 2 and priority 3.
Patients with the same priority keep their arrival order.
3. Deque Using Doubly Linked List
Supports insertion at both front and rear.
Supports deletion from both front and rear.
Demonstrates adding a VIP patient at the front.
4. Searching
Linear Search: Searches patient IDs one by one.
Binary Search: Searches a sorted copy of the records.
Tests an existing ID (8001) and a missing ID (8000).
Displays the number of comparisons.
Technologies Used
Programming Language: C++
Data Structures: Singly Linked List, Doubly Linked List, Queue, Priority Queue, Deque, Array
Searching Algorithms: Linear Search and Binary Search
Header Files: iostream, string, ctime
How to Compile and Run
Open the VS Code terminal in the folder containing assignment3.cpp.
Compile
g++ assignment3.cpp -o assignment3.exe
Run in Windows PowerShell
.\assignment3.exe
If your source file has a different name, replace assignment3.cpp in the compile command with that exact filename.
Expected Output
The program displays:
Student information and date/time.
Generated hospital patient records.
Queue operations and remaining patients.
Priority queue insertion and serving order.
Deque insertion and deletion operations.
Linear and binary search results with comparison counts.
A completion message.
Conclusion
This project demonstrates how queues, priority queues, deques, linked lists, and searching algorithms can be used to manage patient records in a hospital OPD system.
