# 📚 ITDS122 — Data Structures & Algorithms (Python)

> แบบฝึกหัด แลป และสรุปเนื้อหาวิชา **ITDS122 Data Structure and Algorithms** (DST, Mahidol University) — รวบรวมโค้ดตัวอย่างด้วย Python พร้อมโน้ตสรุปสำหรับทบทวนและเตรียมสอบ

![Python](https://img.shields.io/badge/Language-Python%203-3776AB?style=flat-square&logo=python&logoColor=white)
![Course](https://img.shields.io/badge/Course-ITDS122%20Data%20Structure%20%26%20Algorithms-blue?style=flat-square)

---

## 🎯 ภาพรวมเนื้อหา (Overview)

Repository นี้แบ่งออกเป็น **8 หมวดหลัก** โดยแต่ละหมวดมีทั้ง **โค้ดตัวอย่าง (`.py`)** และ **ไฟล์สรุปแนวคิด (`.md`)** ครอบคลุมตั้งแต่โครงสร้างข้อมูลเชิงเส้น การเรียกซ้ำ ต้นไม้ แฮช การเรียงลำดับ ไปจนถึงกราฟและอัลกอริทึมหาเส้นทางสั้นสุด/MST

---

## 📂 โครงสร้างโปรเจกต์ (Repository Structure)

| # | หัวข้อ / โฟลเดอร์ | ไฟล์โค้ด (`.py`) | ไฟล์สรุป (`.md`) | เนื้อหาหลัก |
| :-: | :--- | :--- | :--- | :--- |
| 1 | [Array-Based-Sequences/](./Array-Based-Sequences/) | `arraybasesequences.py` | `# 📚 สรุป Array-Based Sequence.md` | Dynamic Array (`add`, `insert`, `remove`, `get`, auto-resize `_ensure_capacity`) |
| 2 | [Recursion/](./Recursion/) | `recursion.py` | `# 📚 Recursion Summary.md` | Base/Recursive case, Factorial, Fibonacci, Sum of List, Recursive Binary Search |
| 3 | [Stacks, Queues, Deques/](./Stacks,%20Queues,%20Deques/) | `stack.py`, `queue.py`, `deque_ds.py` | `#stack_queue_deque_summary.md` | Stack (LIFO), Queue (FIFO), Double-Ended Queue (`add_front`/`rear`, `remove_front`/`rear`) |
| 4 | [Trees & Search Trees/](./Trees%20%26%20Search%20Trees/) | `trees.py`, `SearchTrees.py` | `# 🌳 COMPLETE TREE SUMMARY.md` | General Tree (DFS/remove/leaf), Binary Search Tree (Insert, DFS/BFS, Recursive & Loop Search) |
| 5 | [Hashing/](./Hashing/) | `hash.py`, `hash2.py`, `hash3.py`, `hashlab1.py` | `summary.md` | Modulo Hash, Separate Chaining, ASCII String Hash, Digit Folding, Mid-Square, Load Factor |
| 6 | [Sort/](./Sort/) | `Bubblesort.py`, `selectionsort.py`, `insertionsort.py`, `mergesort.py`, `quicksort.py` | — | Bubble Sort (optimized), Selection Sort, Insertion Sort, Merge Sort, Quick Sort |
| 7 | [Graph/](./Graph/) | `basicGraph.py`, `bfs.py` | `graph summary.md` | Graph Representation, Adjacency List → Adjacency Matrix (`list_to_matrix`), BFS, DFS |
| 8 | [Graph Part 2/](./Graph%20Part%202/) | — | `# 📘 Shortest Path & Minimum Spanning Tree (MST) Summary.md` | Dijkstra’s Algorithm, MST Concepts (Greedy & Cut Property), Prim-Jarnik, Kruskal’s Algorithm |

---

## 🧠 รายละเอียดแต่ละบทเรียน

### 🔹 1. Array-Based Sequences
- โครงสร้าง `ArrayBasedSequence` ที่จำลอง Dynamic Array ด้วย fixed-capacity list
- การจัดการ `size` และขยายความจุอัตโนมัติเป็น 2 เท่า (`_ensure_capacity`) เมื่อข้อมูลเต็ม
- การแทรก/ลบข้อมูลตาม index พร้อมเลื่อน element

### 🔹 2. Recursion
- แนวคิด **Base Case** และ **Recursive Case**
- ตัวอย่างคลาสสิก: `factorial`, `fibonacci`, `sum_list`, และ `binary_search` แบบ recursive

### 🔹 3. Stacks, Queues & Deques
- **Stack (`LIFO`)**: `push`, `pop`, `peek`, `is_empty`, `size`
- **Queue (`FIFO`)**: `enqueue`, `dequeue`, `front`, `is_empty`, `size`
- **Deque**: เพิ่ม/ลบข้อมูลได้ทั้งด้านหน้าและด้านหลัง (`add_front`, `add_rear`, `remove_front`, `remove_rear`)

### 🔹 4. Trees & Search Trees
- **General Tree (`trees.py`)**: สร้าง Node เชื่อม parent–children, แสดงผลแบบ DFS (`print_tree`), ค้นหาและลบ subtree
- **Binary Search Tree (`SearchTrees.py`)**: การ `insert` ตามกฎ BST และเปรียบเทียบการค้นหา 4 แบบ (`search_dfs`, `search_bfs`, `search_bst` แบบ recursive และ `search_bst_loop`)

### 🔹 5. Hashing & Hash Table
- Hash Table แบบ **Separate Chaining** (`insert`, `search`, `delete`, `get_loadfactor`, `display`)
- เทคนิค Hash Function: Division/Modulo, ASCII String Sum (`name_to_number`), **Digit Folding**, และ **Mid-Square**
- สรุปเรื่อง Collision, Open Addressing, Clustering และ Rehashing

### 🔹 6. Sorting Algorithms
เปรียบเทียบอัลกอริทึมการเรียงลำดับทั้ง 5 ตัวที่มีในโฟลเดอร์ `Sort/`:

| Algorithm | ไฟล์ | Best | Average | Worst | แนวคิดหลัก |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Bubble Sort** *(with `swapped` flag)* | `Bubblesort.py` | `O(n)` | `O(n²)` | `O(n²)` | สลับคู่ติดกัน หยุดเร็วเมื่อไม่มีการสลับ |
| **Selection Sort** | `selectionsort.py` | `O(n²)` | `O(n²)` | `O(n²)` | หาค่าน้อยสุดในส่วนที่เหลือมาวางด้านหน้า |
| **Insertion Sort** | `insertionsort.py` | `O(n)` | `O(n²)` | `O(n²)` | แทรก element ลงในตำแหน่งที่ถูกต้อง |
| **Merge Sort** | `mergesort.py` | `O(n log n)` | `O(n log n)` | `O(n log n)` | Divide & Conquer แบ่งครึ่งแล้ว merge |
| **Quick Sort** *(first-element pivot)* | `quicksort.py` | `O(n log n)` | `O(n log n)` | `O(n²)` | แบ่งฝั่งซ้าย/ขวาเทียบกับ pivot |

### 🔹 7. Graph (Traversal & Representation)
- **BFS (`bfs`)** ด้วย `collections.deque` และ **DFS (`depthft`)** แบบ recursive
- แปลงกราฟจาก **Adjacency List → Adjacency Matrix** (`list_to_matrix`)

### 🔹 8. Graph Part 2 (Shortest Path & MST)
- **Dijkstra’s Algorithm** สำหรับกราฟถ่วงน้ำหนักที่ไม่มีค่าติดลบ
- **Minimum Spanning Tree (MST)**: Greedy & Cut Property, **Prim-Jarnik**, และ **Kruskal’s Algorithm**

---

## 🚀 วิธีใช้งาน (Getting Started)

ต้องติดตั้ง **Python 3** (ใช้แค่ Python Standard Library เช่น `collections.deque` ไม่ต้องลงแพ็กเกจเสริม)

```bash
git clone https://github.com/AoojunHappyman/DATA-STRUCTURE.git
cd DATA-STRUCTURE
```

ตัวอย่างการรันไฟล์ในแต่ละหมวด:

```bash
python Array-Based-Sequences/arraybasesequences.py
python Sort/mergesort.py
python Graph/basicGraph.py
python "Trees & Search Trees/SearchTrees.py"
python "Stacks, Queues, Deques/stack.py"
```

---

## 👤 Author

**Pattanachai Sawetbunchoed (Aoojun)**  
Digital Science & Technology · Mahidol University  
GitHub: [@AoojunHappyman](https://github.com/AoojunHappyman)
