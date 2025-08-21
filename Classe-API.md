# 📘 Classes API (`api/schools`)

These endpoints allow for **creating, updating, deleting**, and **retrieving** class (`classe`) data within a specific school context. You can also manage relationships with professors, students, parents, subjects (matières), and disciplines.

## Base URL
api/schools


---

## ✳️ Command Routes (Mutations)

### ➕ Create a Classe

**POST** `/api/schools/:schoolId/classes`  
Creates a new class within the specified school.

- **Params:**  
  - `schoolId` (string)
- **Body:**  
  - Classe data (e.g. name, level, etc.)

---

### 🔄 Update a Classe

**PUT** `/api/schools/:schoolId/classes/:classeId`  
Updates an existing class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)
- **Body:**  
  - Fields to update (e.g. name, level)

---

### ❌ Delete a Classe

**DELETE** `/api/schools/:schoolId/classes/:classeId`  
Deletes the specified class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---

### 👨‍🏫 Assign a Professor to a Classe

**PUT** `/api/schools/:schoolId/classes/:classeId/professors`  
Assigns one or more professors to a class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)
- **Body:**  
  - Array of professor IDs

---

### 📚 Assign a Subject (Matière) to a Classe

**PUT** `/api/schools/:schoolId/classes/:classeId/matieres`  
Assigns one or more subjects to a class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)
- **Body:**  
  - Array of subject (matière) IDs

---

## 🔍 Query Routes (Reads)

### 📄 Get All Classes

**GET** `/api/schools/:schoolId/classes`  
Returns a list of all classes in the school.

- **Params:**  
  - `schoolId` (string)

---

### 🔍 Get a Classe by ID

**GET** `/api/schools/:schoolId/classes/:classeId`  
Returns details of a specific class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---

### 👨‍🎓 Get All Students in a Classe

**GET** `/api/schools/:schoolId/classes/:classeId/students`  
Lists all students enrolled in the class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---

### 👩‍🏫 Get All Professors in a Classe

**GET** `/api/schools/:schoolId/classes/:classeId/professors`  
Lists all professors assigned to the class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---

### 👪 Get All Parents of Students in a Classe

**GET** `/api/schools/:schoolId/classes/:classeId/parents`  
Returns the parents of all students in the class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---

### 📖 Get All Disciplines in a Classe

**GET** `/api/schools/:schoolId/classes/:classeId/disciplines`  
Returns a list of disciplines associated with the class.

- **Params:**  
  - `schoolId` (string)  
  - `classeId` (string)

---


