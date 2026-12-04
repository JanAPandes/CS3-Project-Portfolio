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

![image alt](https://github.com/JanAPandes/CS3-Project-Portfolio/blob/79ba5e487e4c4b563ce51f31cbe7f00a32a053c9/docs/group-01-calcium/Calcium_Group1_Worksheet3_ClassDiagramUML.png)

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Person | The generic individual in the system. | Parent class containing common information and methods inherited by dormers and dorm managers. |
| Dormer | A student residing in the dorm who can submit a leave pass form to be approved or rejected. | Stores the student's important information and allows the student to file a leave pass through a method. |
| DormManager | The dorm’s staff responsible for accessing, processing, and reviewing the student’s leave pass. | Stores the dorm manager's important information and allows the dorm manager to access submitted leave passes, review them, and approve or reject them. |
| LeavePass | A digitalized record to track a student dormer’s temporary leave request. | Keeps track of leave pass data and the current status if it is pending, approved, or rejected. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Person to Dormer (Inheritance) | Class Dormer inherits the information in class Person, which are the attributes name, age, and gender, and the methods. |
| Person to DormManager (Inheritance) | Class DormManager inherits the information in class Person, which are the attributes name, age, and gender, and the methods. |
| Dormer to LeavePass (Association) | A dormer may file and view multiple leave pass records, with each containing the corresponding leave request details. |
| DormManager to LeavePass (Association) | A dorm manager interacts with submitted leave passes by reviewing them, and approving or rejecting them. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

The system has four classes, which are Person, Dormer, DormManager, and LeavePass. Class Person is a parent class with two child classes, which are Dormer, and DormManager. Both child classes inherit the information from class Person, which are the attributes name, age, and gender. The Dormer class stores information regarding the student aside from the information from its parent class, which includes student ID, section, and year level. The Dormer class allows the current user who is selected as a dormer to file a leave pass through the file(lp_num, purp_of_leave, destination, date_of_departure, time_of_departure, time_of_file, date_of_file) method. The submitted request is represented by a leave pass object as the information is used to fill out the attributes in the LeavePass class, while the status begins as "Pending." The DormManager class stores information regarding the dorm manager aside from the information from its parent class, which includes personnel ID. The DormManager class allows the dorm manager to use the system selected as a "DormManager" to review the leave passes and approve or reject them through the review(lp_num, status) method. After approving or rejecting a leave pass, this should update the status attribute in class LeavePass. The LeavePass class contains multiple attributes each correlating with the important information meant to be filled out in an actual leave pass. The main purpose of having a LeavePass class is to track the inputted information for the leave pass and the status of it after review for the student to view after being checked by a dorm manager. Once the process is completely finished, the record should display and show the status of the leave pass. The process may begin again, the user may use the system as a dormer to file, or the user may use the system as a dorm manager to review leave passes.
