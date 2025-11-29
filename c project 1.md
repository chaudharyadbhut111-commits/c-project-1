# End Semester Project on Dynamic Student Seating Allocator with File-Based History (DSA-FH)

| Detail | Value |
|--------|-------|
| Course | BCSG0002: COMPUTER PROGRAMMING |
| Duration | 4 Weeks (1 Month) |
| Weightage | Mini Project |
| Tools Allowed | Open Book, AI Tools (Consultation Only), R&D/Discussion |
| Target COs | CO2 (Apply basic principles), CO3 (Arrays/Strings), CO6 (Pointers), CO7 (File Handling) |
| Project Deadline | 30th November, 2025 |
| Project Marks | 10 Marks |

## 1. Problem Statement

You are required to develop a robust command-line application in C that simulates the management of seat allocation for students in a variable-sized examination hall. The system must efficiently handle a dynamic list of students, persist this data across program sessions, and maintain an unalterable, time-stamped log of every seating action. The complexity is driven by the need to integrate dynamic memory management, structures, pointers, and two different file I/O modes within a single application.

## 2. Technical Requirements & Concepts

Students must demonstrate mastery of the following core concepts from the syllabus by implementing them as specified:

| Concept | Implementation Requirement | Focus/Why it's Mandatory |
|---------|---------------------------|--------------------------|
| Structures (struct) | Define two custom structures: struct Student (for data) and struct Seat (for hall mapping). | Forces logical grouping of related data. |
| Pointers (* and &) | 1. Use a Double Pointer (struct Student **) to hold the dynamic list of students. 2. Use Pointers to link a student's record to its exact memory location and manage the dynamic array. | Requires advanced understanding of memory addressing and array resizing. |
| Dynamic Memory | Use malloc / calloc to initialize the hall map and the initial student list. Use realloc to grow the student list when a new student is added and to safely shrink the list when a student is removed. | Prevents using fixed-size arrays and tests memory efficiency. |
| File Handling | Dual-Mode I/O must be used: a Binary File (fread/fwrite) for the primary student data, and a separate Text File (fprintf) for the log/history. | Requires students to understand and switch between file modes for different purposes (CO7). |
| String/Time Ops | Use string functions (e.g., strcpy, sprintf) and time functions (e.g., time(), localtime()) to format the timestamp for the audit log. | Essential for creating a professional, auditable text log. |

## 3. Core Functional Modules

The final application must be menu-driven and implement the following features:

### A. Initialization and Loading

1. **Hall Setup**: At startup, prompt the user for the hall dimensions (e.g., Rows and Columns) and use these values to dynamically allocate the seating map (2D array of struct Seat).

2. **Load Data**: Attempt to load the existing student records from the students.dat binary file. If the file exists, populate the dynamic student list and update the seating map.

### B. Seat Management

1. **Allocate Seat**:
   - Prompt for student details (Roll No., Name).
   - Find the next available seat.
   - Grow the dynamic student array using realloc to accommodate the new record.
   - Update the seating map (struct Seat) with the student's Roll No.
   - Write the new student record to the binary file and record the action in the log file.

2. **Deallocate Seat (Complex Logic Test)**:
   - Prompt for the student's Roll No.
   - Find the record in the dynamic array.
   - Log the deallocation action to the text file.
   - Shift all subsequent records in the dynamic array to overwrite the deleted record.
   - Shrink the dynamic student array using realloc and free the unused memory.
   - Update the binary file and clear the seat on the map.

### C. Reporting and Persistence

1. **Display Hall Status**: Print a visual grid of the hall (e.g., A01(X), B02(O)).
2. **Search Student**: Search by Roll No. and display all associated data and their assigned seat.
3. **View Audit Log**: Display the contents of the allocation_log.txt file (append-only log).

## 4. Deliverables and Evaluation

Students must submit the following items for final evaluation:

1. **Source Code**: A complete, well-commented C program (.c files) where the logic is clearly implemented across multiple functions (modular design).

2. **Documentation**: A project report including:
   - Project flowcharts and algorithm design.
   - Explanation of the defined structs and pointer usage.
   - Explanation of how realloc was used for both growing and shrinking the array.

3. **Output Files**: The final students.dat (binary) and allocation_log.txt (text) files generated during testing.