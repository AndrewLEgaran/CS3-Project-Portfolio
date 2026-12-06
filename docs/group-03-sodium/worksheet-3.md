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

In this system, Teachers act as the main operators who check attendance, edit records, and choose a class monitor, whether they are serving as a subject teacher, substitute, or adviser. Students represent the individuals being tracked, holding their basic details, current attendance status, and monitor role. The Attendance_sheet groups and manages student attendance and violation statuses such as absences, tardiness, cutting class, incomplete uniforms, and excused cases so teachers can record and review class status cleanly.

<img width="1920" height="1080" alt="Sodium_Group 3" src="https://github.com/user-attachments/assets/21ba952b-4e6f-40be-b51d-7ce6277a28aa" />
UML Diagram Credits:
Andrew Lester L. Egaran, John Nathaniel A. Andres
