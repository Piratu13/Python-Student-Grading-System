# Software-Development

# Student Grading System

**University Coursework**

A Python-based Student Grading System developed in Jupyter Notebook. The application validates student information, calculates weighted university assessment marks, assigns grading categories and generates formatted reports.

The project includes standard grading, advanced file-based grading and a configurable module management system with persistent student records.

## Features

### 1. Standard Student Grading

The `main()` function supports:

- Registration of up to three students.
- Validation of student IDs, names and dates of birth.
- Automatic student age calculation.
- Four assessment components with fixed weights of 10%, 20%, 30% and 40%.
- Calculation of weighted overall marks.
- Rounding to the nearest permitted university mark, with halfway values rounded upwards.
- Assignment of grading categories.
- Results displayed in a table sorted by student ID.
- Export of results to `students.txt`.

### 2. Advanced File-Based Grading

The `advanced(filename)` function:

- Reads student records from `StudentData.txt`.
- Supports three-field and seven-field records.
- Validates student information and assessment scores.
- Requests missing assessment scores for three-field records.
- Detects duplicate student IDs.
- Reports invalid records without stopping processing of the remaining records.
- Calculates grades and exports results to `students.txt`.

### 3. Custom Module Management

The application allows users to:

- Create university modules.
- Define assessment names and percentage weights.
- Validate that assessment weights total 100%.
- Save and reload module configurations.
- Select existing modules.
- Register multiple students in different modules.
- Prevent duplicate student IDs within a module.
- Verify student identity across modules using name and date of birth.
- Calculate weighted grades using module-specific configurations.
- View previously saved student results.
- Generate separate text reports for individual modules.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic and validation |
| Jupyter Notebook | Interactive execution |
| datetime | Date validation and age calculations |
| math | Numerical validation |
| tabulate | Formatted results tables |
| JSON | Persistent module and student storage |
| pathlib | File and directory handling |
| hashlib | Report filename identifiers |
| re | Regular expressions for safe filenames |
| IPython.display | Interactive notebook output management |

## Project Structure

```text
Software-Development/
│
├── student_category.ipynb
├── StudentData.txt
├── StudentData_3fields.txt
├── students.txt
├── modules.json
├── module_students.json
├── module_reports/
│   ├── python_programming_*.txt
│   ├── database_systems_*.txt
│   └── computer_networks_*.txt
├── StructureNote
├── README.md
└── .gitignore
```

**Main files:**

- `student_category.ipynb` — Main Python application and grading functions.
- `StudentData.txt` — Input data for advanced file-based grading.
- `students.txt` — Standard and advanced grading output.
- `modules.json` — Saved module configurations.
- `module_students.json` — Persistent student records grouped by module.
- `module_reports/` — Individual module grading reports.
- `StructureNote` — Overview of application functions and structure.

## How to Run

### Requirements

- Python 3
- Jupyter Notebook or VS Code with Jupyter support
- `tabulate`
- `IPython`

Install the required packages if they are not already available:

```bash
python -m pip install jupyter tabulate ipython
```

### Running the application

1. Clone the repository:

   ```bash
   git clone https://github.com/Piratu13/Software-Development.git
   ```

2. Open the repository folder in VS Code or Jupyter.

3. Open `student_category.ipynb`.

4. Select a Python kernel with the required packages installed.

5. Run all notebook cells in order.

6. Use the final execution cell to start the application:

   ```python
   grade_selected_module()
   ```

7. Follow the interactive menu instructions.

### Main Menu

```text
========== STUDENT GRADING SYSTEM ==========
1. Select an existing module
2. Create a new module
3. Standard coursework assessment
4. View saved student records
5. Advanced file-based assessment
6. Exit
```

For standard or advanced grading, use the corresponding menu option. For custom grading, select an existing module or create a new one.

## Example Weighted Grade Calculation

A module has three assessments:

| Assessment | Score | Weight | Contribution |
|---|---:|---:|---:|
| Practical Assignment | 80 | 30% | 24 |
| Database Project | 70 | 40% | 28 |
| Final Exam | 90 | 30% | 27 |
| **Overall** | | **100%** | **79** |

The calculation is:

```text
(80 × 0.30) + (70 × 0.40) + (90 × 0.30) = 79
```

The overall mark is then converted to the nearest permitted university mark and assigned its corresponding category.

In this example, 79 rounds to 78, which belongs to the **First** category.

## Data Validation

The application validates:

- Two-digit student IDs.
- Full names containing at least two alphabetic words.
- Dates of birth in `YYYY-MM-DD` format.
- Student ages between 16 and 100.
- Assessment marks between 0 and 100.
- Valid assessment weights and their combined total.
- Duplicate student IDs within the same module.
- Student identity consistency across different modules.

Invalid interactive input is rejected, and the user can try again.

## Persistent Storage

Module configurations and student records are stored in JSON files.

This allows saved student information to remain available after restarting the Jupyter kernel or reopening the application, provided the JSON files are retained.

The application also creates individual module reports inside `module_reports/`.

## Learning Outcomes

This project demonstrates practical use of:

- Variables and Python data types.
- Conditional statements and loops.
- Functions, parameters and return values.
- Input validation and exception handling.
- Lists, dictionaries, sets and tuples.
- List comprehensions and generator expressions.
- File reading and writing.
- JSON serialisation and persistent storage.
- Modular programming and reusable functions.
- Weighted calculations and data reporting.

## Author

**Piratu13**  
Software Development Coursework  
University of Roehampton  
2026