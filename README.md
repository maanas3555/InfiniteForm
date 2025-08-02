<img width="3188" height="1202" alt="frame (3)" src="https://github.com/user-attachments/assets/517ad8e9-ad22-457d-9538-a9e62d137cd7" />


# [infinite form] 🎯


## it is just a normal form
### Team Name: [AIMLESS 2.0]


### Team Members
- Team Lead: Maanas - sree buddha college of enginering


### Project Description
it is just a form that you guys have to fill and see
### The Problem (that doesn't exist)
the difficulty you have while filling a form

### The Solution (that nobody asked for)
practice

## Technical Details
### Technologies/Components Used
For Software:
- HTML python


For Hardware:


### Implementation
For Software:
# Installation
[commands]

# Run


### Project Documentation
For Software:

# Screenshots (Add at least 3)
<img width="1900" height="917" alt="image" src="https://github.com/user-attachments/assets/d10e7aec-8da8-48d1-b5c7-cdf268c971b3" />
(forms you have to fill)

<img width="1862" height="810" alt="image" src="https://github.com/user-attachments/assets/8c545d5b-45d9-4300-8f46-a90171e4b55b" />
(more forms to fill)

<img width="1823" height="130" alt="image" src="https://github.com/user-attachments/assets/f242406b-a397-4ab2-8899-711a93f8e1f5" />
(submit button)
# Diagrams


-----

## Internship Registration Form Logic Flow

```
+--------------------------+
|      User Clicks         |
|      "Submit" Button     |
+------------+-------------+
             |
             v
+--------------------------+
|  Prevent Default Form    |
|       Submission         |
+--------------------------+
             |
             v
+--------------------------+
|   Clear Previous         |
|   Messages/Comments      |
+--------------------------+
             |
             v
+--------------------------+
|  Validate All Required   |
|        Fields            |
+------------+-------------+
             |
             v
      +------+-------+
      |  All Fields  |
      |   Filled?    |
      +------+-------+
             |
       No    |    Yes
             |
             v
+------------+-------------+
| Display "Please fill all |
|  required fields" error  |
|          message         |
+--------------------------+
             |
             v
        (End Submission)
             |
             v
+--------------------------+
|  Is this the First       |
|    Submission?           |
+------------+-------------+
             |
       No    |    Yes
             |
             v
+--------------------------+
|  Show "Last Name" field  |
|  Mark as not first submit|
+--------------------------+
             |
             v
+--------------------------+
|   Generate Random Chance |
|      (0.0 to 1.0)        |
+--------------------------+
             |
             v
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|                                                                                         Conditional Logic Based on Random Chance                                                                        |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|                                                                                                                                                                                                   |
|  IF Random Chance < 0.30 (30% chance):                                                                                                                                                            |
|    +------------------------------------+                                                                                                                                                         |
|    |  Simulate Password Mismatch Error  |                                                                                                                                                         |
|    |  (Randomly change one password     |                                                                                                                                                         |
|    |  field's value)                    |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|    |  Display "The passwords do not    |                                                                                                                                                         |
|    |  match." error message             |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                                                                                                                                                                                                   |
|  ELSE IF Random Chance < 0.60 (30% chance, cumulative 60%):                                                                                                                                       |
|    +------------------------------------+                                                                                                                                                         |
|    |  Simulate Column Vanishing Error   |                                                                                                                                                         |
|    |  (Clear a random text input field) |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|    |  Display "Column 'X' not filled." |                                                                                                                                                         |
|    |  error message                     |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                                                                                                                                                                                                   |
|  ELSE IF Random Chance < 0.85 (25% chance, cumulative 85%):                                                                                                                                       |
|    +------------------------------------+                                                                                                                                                         |
|    |  Reset Gender and Status Dropdowns |                                                                                                                                                         |
|    |  (Set to default "Select..." state)|                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|    |  Display "The selected options    |                                                                                                                                                         |
|    |  have vanished!" error message     |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                                                                                                                                                                                                   |
|  ELSE IF Random Chance < 0.95 (10% chance, cumulative 95%):                                                                                                                                       |
|    +------------------------------------+                                                                                                                                                         |
|    |  Trigger "Running Button" Animation|                                                                                                                                                         |
|    |  (Button moves randomly for 5s)    |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                  |                                                                                                                                                                                  |
|                  v                                                                                                                                                                                  |
|    +------------------------------------+                                                                                                                                                         |
|    |  After 5s: Button Returns to       |                                                                                                                                                         |
|    |  Original Position                 |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                  |                                                                                                                                                                                  |
|                  v                                                                                                                                                                                  |
|    +------------------------------------+                                                                                                                                                         |
|    |  Trigger "Thanos Snap" Event       |                                                                                                                                                         |
|    |  (Randomly clear half of all       |                                                                                                                                                         |
|    |  text input fields)                |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|    |  Display "Thanos has snapped!!"    |                                                                                                                                                         |
|    |  full-screen comment               |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|                                                                                                                                                                                                   |
|  ELSE (Remaining 5% chance):                                                                                                                                                                      |
|    +------------------------------------+                                                                                                                                                         |
|    |  Trigger "Thanos Snap" Event       |                                                                                                                                                         |
|    |  (Randomly clear half of all       |                                                                                                                                                         |
|    |  text input fields)                |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
|    |  Display "Thanos has snapped!!"    |                                                                                                                                                         |
|    |  full-screen comment               |                                                                                                                                                         |
|    +------------------------------------+                                                                                                                                                         |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
             |
             v
        (End Submission)
```

-----



For Hardware:

# Schematic & Circuit
![Circuit](Add your circuit diagram here)
*Add caption explaining connections*

![Schematic](Add your schematic diagram here)
*Add caption explaining the schematic*

# Build Photos
![Components](Add photo of your components here)
*List out all components shown*

![Build](Add photos of build process here)
*Explain the build steps*

![Final](Add photo of final product here)
*Explain the final build*





### Project Demo
# Video
https://github.com/user-attachments/assets/14aa9624-233d-4cc0-8099-e4f3048ceed0

# Additional Demos
[Add any extra demo materials/links]

## Team Contributions
- [Maanas]: [team lead]


---
Made with ❤️ at TinkerHub Useless Projects 

![Static Badge](https://img.shields.io/badge/TinkerHub-24?color=%23000000&link=https%3A%2F%2Fwww.tinkerhub.org%2F)
![Static Badge](https://img.shields.io/badge/UselessProjects--25-25?link=https%3A%2F%2Fwww.tinkerhub.org%2Fevents%2FQ2Q1TQKX6Q%2FUseless%2520Projects)


