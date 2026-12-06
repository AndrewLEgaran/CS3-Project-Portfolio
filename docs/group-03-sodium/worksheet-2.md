# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Subject_Teachers | Specific teacher in a specific subject |
| 2 | Substitute_Teachers | The substitute for subject teachers when they're absent |
| 3 | Advisers | The homeroom adviser of a class, manages attendance, chooses the class monitor |
| 4 | Attendance_Sheet| Check the attendance of each student in a class |
| 5 | Students | The students of a class |
| 6 | Class_Monitor | Manages the class attendance|


### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |Advisers|Chooses|Class_Monitor|
| 2 |Advisers|manages|Attendance_Sheet|
| 3 |Class_Monitor|records attendance in|Attendance_Sheet|
| 4 |Subject_Teacher|checks|Attendance_Sheet|
| 5 |Substitute_Teacher|temporarily covers for|Subject_Teacher|
| 6 |Substitute_Teacher|updates|Attendance_Sheet|
| 7 |Students|has a record in|Attendance_Sheet|
| 8 |Students|assigned to|Advisers|

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Teachers         |Teachers are able to record the information of attendance and make changes.|
| 2 |Students         |Students are able to inherit a class monitor status, absent status, and other statuses needed for attendance.|
| 3 |Attendance_Sheet |Fills out the required information for the attendance and inherits the data needed.|

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Students

**Purpose:**  
The individuals being recorded. Their purpose is to be tracked, monitored and reported if ever. 

#### Attributes
| Attribute | Description |
|---|---|
|Student Name|The full name of the student|
|Grade & section|Grade level and Section assigned to student. Ex. 9-Sodium|
|Student_id_number|The assigned number found on each student’s id.|
|Student_status|The current status of the student ( Absent, Tardy, Incomplete Uniform, Cutting Class, etc.)|
|Monitor|This is the role as|

#### Methods
| Method Name | What does it do? |
|---|---|
|get_info|This collects the input of the class monitor.|
|set_status|This assigns the collected info and puts it to its proper group.|
|display_info|Displays the student’s information.|

---

### Class No. 2

**Class Name:** Teachers

**Purpose:**  
The individuals that are able to record the information of attendance and make changes.

#### Attributes

| Attribute | Description |
|---|---|
|teacher_name|The full name of the teacher.|
|teacher_subject|The subject/period the teacher is teaching.|

#### Methods

| Method Name | What does it do? |
|---|---|
|get_info()|Gets the info of the teacher|
|display_info()|Displays the info of the teacher|

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

### Class No. 3

**Class Name:** Attendance_sheet

**Purpose:**  
The class that fills out the required information for the attendance and inherits the data needed.

#### Attributes

| Attribute | Description |
|---|---|
|absentee|The students who are absent|
|tardee_student|The students who are tardee/late to class.|
|student_cutting|The students who cut classes.|
|incomplete_uniform|The students without a complete uniform.|
|excused|The students who are excused for their absence/tardiness/cutting/incomplete uniform|

#### Methods

| Method Name | What does it do? |
|---|---|
|set_info()|Sets the info of whatever class.|
|mark_absent()|Marks a specific student as absent.|
|mark_tardy()|Marks a specific student as tardy.|
|mark_cutting()|Marks a specific student as cutting classes.|
|mark_incomp-uni()|Marks a specific student as having an incomplete uniform|
|mark_excused()|Marks a specific student as excused for their violation|
|display_info()|Displays the sheet’s data.|

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Teachers |Association |Attendance_sheet | The teachers are the ones who record and make changes

|
| 2 |Attendance _ sheet | Aggregation|Students | Students inherit the status of the attendance sheet

|
| 3 |Teachers | Association|Students |Teachers interact with the students

 |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
