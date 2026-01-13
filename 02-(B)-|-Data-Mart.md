# 🧩 Data Mart – Easy Explanation (Hindi + Hinglish)

---

## 🔁 Concept Flow

**Source → ETL → Data Warehouse → Data Mart**

Ye chaar concepts hamesha aapas me connected hote hain.

---

## ❓ Data Mart kya hota hai?

**Data Mart** ek **access layer** hota hai jo:
- Data Warehouse ke upar banta hai
- End users ko data provide karta hai
- Kisi **specific business line ya team** ke liye design hota hai

📌 **Simple words me:**
> Data Warehouse ka chhota, focused hissa = **Data Mart**

---

## 🏢 Data Mart vs Source Data

### 🔹 Source Data
- Raw data hota hai
- Business requirement ke according aligned nahi hota
- Different formats me hota hai (Text, CSV, Excel, DB)

### 🔹 Data Mart
- Clean & transformed data
- Business requirement ke according bana hota hai
- Reporting aur analysis ke liye ready hota hai

---

## 🗂️ Diagram ko Words me Samjho

### Step 1: Data Sources

Data aa sakta hai:
- Text file
- CSV file
- Excel file
- Oracle table
- SQL Server table

👉 Ye sab alag-alag environments me hote hain

---

### Step 2: ETL Process

- Sources se data **extract** hota hai
- Business rules lagte hain
- Data **transform** hota hai
- Clean data **load** hota hai

👉 Ye data **Data Warehouse** me jata hai

---

### Step 3: Data Warehouse

- Company ka poora data yahan hota hai
- Employees, Departments, Products, Finance – sab kuch

---

### Step 4: Data Mart

- Data Warehouse se sirf required data nikala jata hai
- Business requirement ke hisaab se

📌 Example Data Marts:
- Employee Data Mart
- Sales Data Mart
- Finance Data Mart

---

## 🧪 XYZ Company Example

### 🔹 Source Systems

- **Employees (Text File)** → Emp ID, Name, Salary
- **Departments (Excel)** → Dept ID, Dept Name
- **Products (CSV)** → Product Code, Name, Annual Revenue
- **Finance (Database)** → Account ID, Account Name

---

## 🏗️ Data Warehouse Setup

- Oracle DB me schema banaya: **ORGANIZATION**
- Tables:
  - EMPLOYEES
  - DEPARTMENTS
  - PRODUCTS
  - FINANCE

👉 ETL use karke data load kiya

---

## 🔍 Employee Example

### 📥 Source (Text File)

| Emp ID | Name | Salary |
|------|------|--------|
| 1 | Suraj | 48,000 |

👉 Salary **text format** me hai

---

### 🔄 Transformation

- Salary ko text se number me convert kiya
- Format standardized kiya

---

### 📦 Data Warehouse (EMPLOYEES Table)

| Emp ID | Name | Salary |
|------|------|--------|
| 1 | Suraj | 48000 |

---

## 📊 Employee Data Mart

- Data Warehouse se sirf employee-related data
- Same data, better format

| Emp ID | Name | Salary |
|------|------|--------|
| 1 | Suraj | 48000 |

📌 Difference:
- Data same hai
- Representation & quality improved hai

---

## 🔗 ETL, Data Warehouse & Data Mart Relation

- **ETL** → Data extract, transform, load karta hai
- **Data Warehouse** → Central repository hota hai
- **Data Mart** → Data Warehouse ka subset hota hai

👉 Ek ke bina doosra possible nahi

---

## ✅ One-Line Conclusion

> **ETL se Data Warehouse banta hai, aur Data Warehouse se Data Mart**

---

📌 Jab ye concept clear ho jata hai:
- Informatica mappings
- Real-time ETL projects

sab easy ho jaate hain 👍
