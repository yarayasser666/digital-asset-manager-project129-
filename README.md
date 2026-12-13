# CS 212 – Data Structures | Project #129: Digital Asset Version Manager

## Overview
**Digital Asset Version Manager** is a menu-driven C++ console application developed for **CS 212 – Data Structures (Fall 2026–2027)** at Misr University for Science and Technology (MUST). All four required data structures and the sorting algorithm are implemented manually using raw pointers and arrays without STL containers.

### Repository Contents
- `ConsoleApplication4.cpp` — the complete C++ source file. All four data structures (Singly Linked List, FIFO Queue, LIFO Stack, Binary Search Tree) and the Bubble Sort algorithm are implemented manually with raw pointers and arrays, without STL containers.
- `CS212_DigitalAssetVersionManager_Documentation.pdf` — the full 18-section project documentation. Section 15 contains the console screenshots of the running application and Section 16 contains the test cases with inputs, expected results, actual results and outcomes.
- `README.md` — this file.

## Team Members
1. **Omar Wael** (`200067673`)
2. **Yara Yasser** (`200059888`)
3. **Yousef Kenawi** (`200067171`)
4. **Omar Hossam** (`200077816`)
5. **Mohamed Samir** (`200082078`)

## Setup, Compilation & Execution

### Option A: Microsoft Visual Studio (Recommended for Lab Evaluation)
1. Open **Visual Studio** and create a new **Empty Project (C++)**.
2. Copy `ConsoleApplication4.cpp` into the Visual Studio project folder.
3. In **Solution Explorer**, add `ConsoleApplication4.cpp` under **Source Files**.
4. Press **Ctrl + F5** to compile and run the application.

### Option B: Command-Line (`g++`)
```bash
g++ -Wall -Wextra ConsoleApplication4.cpp -o DigitalAssetVersionManager
./DigitalAssetVersionManager
```

## Menu Options Guide
1. **Display All Digital Asset Records** — Traverses `AssetList` (Linked List).
2. **Register New Digital Asset** — Validates unique ID in `AssetBST`, then inserts into `AssetList` and `AssetBST`.
3. **Update Asset Name & Category** — Synchronizes metadata across `AssetList`, `AssetBST`, and `UpdateRequestQueue`.
4. **Delete Digital Asset** — Removes asset from `AssetList` and `AssetBST`, and purges pending requests in `UpdateRequestQueue`.
5. **Sort Asset Records by File Size** — Runs manual Bubble Sort (`sortByFileSize()`) on `AssetList`.
6. **Submit Asset Update Request** — Verifies target asset in `AssetBST` and enqueues request into `UpdateRequestQueue`.
7. **View Pending Asset Update Requests** — Displays the FIFO queue from front to rear.
8. **Approve & Apply Next Update** — Dequeues oldest request, pushes current asset state onto `VersionRollbackStack`, and updates `AssetList` and `AssetBST`.
9. **Rollback Asset to Previous Version** — Pops the latest snapshot from `VersionRollbackStack` and restores the asset in `AssetList` and `AssetBST`.
10. **View Previous Asset Versions History** — Peeks at the top snapshot and displays the full LIFO rollback stack.
11. **Fast Asset Lookup by ID** — Searches `AssetBST` by `assetId`.
12. **Display Assets by ID (Inorder & Preorder)** — Prints sorted Inorder and structural Preorder traversals of `AssetBST`.
13. **Reject / Discard Next Pending Update Request** — Dequeues and discards the front request without applying changes.
14. **System Status Summary** — Displays live element counts across all four data structures.
0. **Exit** — Terminates the program cleanly and invokes destructors to free all heap memory.
