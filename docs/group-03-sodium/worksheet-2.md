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

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

### Class No. 2

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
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
