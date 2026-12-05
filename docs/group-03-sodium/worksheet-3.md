# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
|Students|The individuals being recorded.|It is needed because they are the people to be tracked, monitored and reported if ever|
|Teachers| The individuals that are able to record the information of attendance and make changes.|Because it represents the individuals who record attendance information and make changes to it.|
|Attendance_sheet|The class that fills out the required information for the attendance and inherits the data needed|It is needed to check, record, and manage each student's class attendance and status violations.|

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Teachers and Attendance_sheet (Association) | Teachers interact with and fill out the attendance sheet to record attendance and update statuses such as absent, tardy, cutting class, incomplete uniform, or excused. |
| Attendance_sheet and Students (Aggregation) | The attendance sheet tracks and groups student records and attendance statuses, while students exist independently as individuals in the class. |
| Teachers and Students (Association) | Teachers interact with and monitor students to observe their class participation, attendance, and violations. |

#### C. Overall Design Explanation
Explain briefly how your classes work together in your proposed system.
<img width="720" height="737" alt="image" src="https://github.com/user-attachments/assets/4f210306-d17a-4208-9f6a-9329ce66aade" />
