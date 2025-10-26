# 🧮 NumPy Mathematical Calculator  

### **📘 Objective**
This project demonstrates the use of the **NumPy** library to perform mathematical, statistical, and array manipulation operations using Python.  
It helps students and beginners understand how NumPy is applied in real-world numerical computing and data analysis.

---

## 🚀 Features

### **1️⃣ Basic Arithmetic Operations**
Perform arithmetic between two arrays:
- ➕ Addition  
- ➖ Subtraction  
- ✖️ Multiplication  
- ➗ Division  
- ⚡ Power (Element-wise exponentiation)

### **2️⃣ Statistical Operations**
Analyze a numeric dataset with:
- Mean  
- Median  
- Standard Deviation  
- Variance  
- Minimum & Maximum  
- Sum & Product  
- Shape, Size, and Data Type

### **3️⃣ Array Manipulation**
Perform advanced NumPy array handling:
- 🔁 Reshaping arrays (2D and 3D – when possible)  
- 🔢 Sorting and Reverse Sorting  
- 🧩 Extracting Unique Values  
- 🎯 Accessing First and Last Elements  
- 📊 Filtering values greater than the mean  

---

## 🧑‍💻 Technologies Used
- **Python 3.x**  
- **NumPy**

---

## 🧰 Requirements

Make sure you have:
```bash
Python >= 3.8
NumPy >= 1.23
```

Install NumPy (if not already installed):
```bash
pip install numpy
```

---

## ▶️ How to Run the Program

1. **Download or clone this repository**  
   ```bash
   git clone https://github.com/yourusername/numpy-math-calculator.git
   cd numpy-math-calculator
   ```

2. **Run the Python file**
   ```bash
   python numpy_calc.py
   ```

3. **Choose from the options displayed in the menu:**
   ```
   🏠 THIS IS THE HOME 🏠
   ☰ PLEASE ENTER YOUR OPTION ☰
   ✔ 1. BASIC ARITHMETIC OPERATIONS
   ✔ 2. STATISTICAL ANALYSIS
   ✔ 3. ARRAY MANIPULATION
   ✔ 4. EXIT
   ```

4. **Follow on-screen instructions** to input array values (space-separated numbers).

---

## 💡 Example Usage

### Example 1 – Arithmetic Operations
```
Enter array elements separated by space: 2 4 6
Enter array elements separated by space: 1 2 3
```
**Output:**
```
Addition: [3. 6. 9.]
Subtraction: [1. 2. 3.]
Multiplication: [ 2.  8. 18.]
Division: [2. 2. 2.]
Power: [  2.  16. 216.]
```

### Example 2 – Statistical Analysis
```
Enter array elements separated by space: 5 10 15 20
```
**Output:**
```
Mean: 12.5
Median: 12.5
Standard Deviation: 5.59
Variance: 31.25
Minimum: 5.0
Maximum: 20.0
Sum: 50.0
Product: 15000.0
Shape: (4,)
Size: 4
Data Type: float64
```

### Example 3 – Array Manipulation
```
Enter array elements separated by space: 1 2 3 4 5 6
```
**Output:**
```
Total Elements: 6
Possible 2D Reshapes:
Shape (1, 6)
Shape (2, 3)
Shape (3, 2)
Shape (6, 1)

Possible 3D Reshapes:
Shape (1, 2, 3)
Shape (2, 1, 3)
Shape (3, 1, 2)
Shape (1, 3, 2)
...

Sorted Array: [1. 2. 3. 4. 5. 6.]
Reverse Sorted Array: [6. 5. 4. 3. 2. 1.]
Unique Values: [1. 2. 3. 4. 5. 6.]
First Element: 1.0
Last Element: 6.0
Mean Value: 3.5
Values greater than mean: [4. 5. 6.]
```

---

## 📚 Learning Outcomes
By completing this project, you will learn:
- How to use **NumPy arrays** for mathematical and statistical computations.  
- How to perform **array reshaping and manipulation** efficiently.  
- How to implement **menu-driven programs** in Python.  
- How NumPy simplifies numerical operations compared to standard Python lists.

---

## 📄 File Structure
```
numpy-math-calculator/
│
├── numpy_calc.py       # Main program file
├── README.md           # Project documentation
└── requirements.txt    # (Optional) dependencies list
```

---

## 👨‍🏫 Author
**Kumar Devagolla**  
📧 Kumardevagolla@gmail.com 
💻 Python | Data Analysis | NumPy | Power BI | Excel  

---

## 🏁 Conclusion
This **NumPy Mathematical Calculator** is a simple yet powerful educational project that blends Python programming with mathematical logic and data analysis, giving students a strong foundation in **numerical computing using NumPy**.
