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
| 1 |dormer|Represents the student user who interacts with the digital form to input personal data such as the name, section and purpose of leave. |
| 2 |dorm_manager |Represents the administrative personnel responsible for evaluating, approving, or denying student leave pass requests.  |
| 3 | leave_pass | Represents the digital record or form containing information such as date and time of leave, date and time of file, purpose, and destination. |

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
| 1 |dormer |files |leave_pass |
| 2 |dorm_manager |approves/declines |leave_pass |
| 3 |dormer |views |leave_pass |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Person | The generic individual in the system. |
| 2 | Dormer | A student residing in the dorm who can submit a leave pass form to be accepted or declined. |
| 3 | DormManager | The dorm’s staff responsible for accessing, processing, and reviewing the student’s leave pass. |
| 4 | LeavePass | A digitalized form to track and permit or decline a student dormer’s temporary leave request. |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Person

**Purpose:**  
The base of its subclasses, Dormer and DormManager.

#### Attributes

| Attribute | Description |
|---|---|
| name | The name of the person. |
| gender | The gender of the person. |
| age | The age of the person. |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_details() | Returns or displays the person's name, gender, and age. |
| set_details() | Sets or updates the person's name, gender, and age. |

---

### Class No. 2

**Class Name:** Dormer

**Purpose:**  
Stores the dormer's student information and connects the dormer to their Leave Pass records

#### Attributes

| Attribute | Description |
|---|---|
| name | The name of the person (Inherited). |
| gender | The gender of the person (Inherited). |
| age | The age of the person (Inherited). |
| section | The current section of the dormer. |
| year_level | The current year level of the dormer. |
| student_id | The student ID of the dormer. |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_details() | Returns or displays the dormer's name, gender, age, section, year level, and student ID. |
| set_details() | Sets or updates the dormer's name, gender, age, section, year level, and student ID. |
| file(lp_num, purp_of_leave, destination, date_of_departure, time_of_departure, time_of_file, date_of_file) | Stores the dormer's input of all necessary information for the leave pass and submits for reviewing and approval. |

---
### Class No. 3

**Class Name:** DormManager

**Purpose:**  
Accepts or Declines the leave pass of the dormer.

#### Attributes

| Attribute | Description |
|---|---|
| name | The name of the person (Inherited). |
| gender | The gender of the person (Inherited). |
| age | The age of the person (Inherited). |
| personnel_id | The ID of the dorm manager. |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_details() | Returns or displays the dorm manager's name, gender, age, and personnel ID. |
| set_details() | Sets or updates the person's name, gender, age, and personnel ID. |
| review(lp_num, status) | Allows the dorm manager to select a specific leave pass, and approve or reject it. |

---
### Class No. 4

**Class Name:** LeavePass

**Purpose:**  
Stores the details of a dormer's leave pass request. 

#### Attributes

| Attribute | Description |
|---|---|
| lp_num | The identification number of the leave pass request. |
| purp_of_leave | The reason or purpose for needing to leave the dorms. |
| destination | The location where the dormer intends to go. |
| date_of_departure | The date the dormer intends to leave. |
| time_of_departure | The time the dormer intends to leave. |
| time_of_file | The time the leave pass request was filed. |
| date_of_file | The date the leave pass request was filed (must be at least a day before the intended date of departure). |
| status | The status of the leave pass to be filled out by the dorm manager, initially "Pending" and can be changed to "Approved" or "Rejected." |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_details() | Returns or displays the leave pass' details. |
| set_details() | Sets or updates the leave pass' details. |
| display_status() | Publicly shows the leave pass of the dormer and the status. |
| update_status(status) | Update the current status of a leave pass if changed. |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | Person | Inheritance | Dormer |The Dormer inherits the Persons attributes |
| 2 | Person | Inheritance | DormManager | The DormManager inherits the Persons attributes |
| 3 | Dormer | Association | LeavePass | The Dormer can be associated with the LeavePass, which stores the details of the Dormer |
| 4 | DormManager | Association | LeavePass | The DormManager interacts with the LeavePass by approving or declining the request |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
