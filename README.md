<<<<<<< HEAD
# TKH Milestones – Student Grade Management System

## 1. Project Description

The Student Grade Management System is a Python-based application designed to help teachers manage student records and academic grades efficiently.

The system allows teachers to add students, enter grades, calculate average grades, display student information, sort students according to their academic performance, and save or retrieve student records using text files.

The project applies important software development concepts, including Object-Oriented Programming (OOP), inheritance, encapsulation, file handling, software testing, version control, and deployment.

## 2. System Features

- Create and manage student records.
- Store student names, IDs, and grades.
- Add grades while ensuring they are between 0 and 100.
- Calculate individual grades and average grades.
- Display student information.
- Support undergraduate and graduate students.
- Sort students according to their average grades.
- Save student information to a text file.
- Read previously saved student records.
- Handle missing files and invalid grades safely.

## 3. Code Breakdown

The system consists of the following main classes and methods:

### A. Student Class

The base class represents a general student.

**Attributes:**
- `name`: Student's name.
- `student_id`: Student's unique identification number.
- `__grades`: Private list containing student grades.

**Methods:**
- `get_grades()`: Returns the student's grades.
- `add_grade()`: Adds a new grade after validation.
- `calculate_grade()`: Calculates the student's academic grade.
- `calculate_average()`: Calculates the average of all grades.
- `display_info()`: Displays the student's information.

### B. UndergraduateStudent Class

Inherits from the Student class.

**Additional Attribute:**
- `major`: Represents the student's academic major.

**Method:**
- `display_info()`: Overrides the parent method to display undergraduate student information.

### C. GraduateStudent Class

Inherits from the Student class.

**Additional Attribute:**
- `program_title`: Represents the graduate student's academic program.

**Method:**
- `display_info()`: Overrides the parent method to display graduate student information.

### D. Grades Sorting

The `Grades_sort()` method sorts students in ascending order according to their average grades.

### E. File Handling

The system uses two main methods:

- `save_students()`: Saves student records into a text file.
- `read_students()`: Retrieves student records from the file and handles cases where the file does not exist.

## 4. How to Use the Application

1. Run the Python application.
2. Create undergraduate and graduate student objects.
3. Enter the student's name and ID.
4. Add three grades for each student.
5. Display student information and grades.
6. Calculate and display average grades.
7. Sort students according to their average grades.
8. Save student records to a text file.
9. Read the saved records whenever needed.

## 5. Testing

The system was tested to verify that its main functionalities work correctly.

The following test cases were considered:

| Test Case | Expected Result |
|---|---|
| Valid grades | Correct average is calculated. |
| Invalid grades | Grades outside 0–100 are rejected. |
| Student without grades | Handled without errors. |
| Existing student file | Student information is retrieved correctly. |
| Missing student file | Application handles the error safely. |

Unit testing was implemented using Python's `unittest` framework to verify the correctness of the system.

## 6. Version Control – GitHub

Git and GitHub were used to manage the project and track development progress.

The development process included:

- Creating a GitHub repository.
- Initializing Git in the project directory.
- Adding project files.
- Committing changes after each milestone.
- Pushing updates to the GitHub repository.

## 7. Deployment Instructions – Raspberry Pi

The application can be deployed on a Raspberry Pi using the following steps:

1. Connect the Raspberry Pi to a monitor, keyboard, and power supply.
2. Ensure that Python 3 is installed.
3. Transfer or clone the project repository onto the Raspberry Pi.
4. Open the project directory using the terminal.
5. Execute the Python application using:

```bash
python3 main.py
```

6. Test the application by adding students, entering grades, saving records, and retrieving previously saved information.

**Deployment Verification:**

The application should be checked on the Raspberry Pi to ensure that student management, grade calculations, file handling, and data retrieval work correctly.

## 8. Technologies Used

- **Programming Language:** Python
- **Programming Concepts:** Object-Oriented Programming, Encapsulation, Inheritance, and Polymorphism.
- **File Handling:** Text Files
- **Testing:** Python unittest
- **Version Control:** Git and GitHub
- **Deployment Platform:** Raspberry Pi

## 9. Conclusion

The Student Grade Management System demonstrates the practical application of Python programming and software development principles.

Throughout the project, different milestones were completed to develop a system that manages student information, processes academic grades, stores data, and retrieves records.

The project also provides practical experience in testing, documentation, version control, and deployment on a Raspberry Pi.

---

**Project Name:** TKH Milestones  
**Project Type:** Student Grade Management System  
**Programming Language:** Python
=======
# TKH_Milestones
>>>>>>> 3370a67dc85b40568d39e55dedf1905346f1c13d
