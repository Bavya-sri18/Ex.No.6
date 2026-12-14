# Ex.No.6 – AI-Assisted Programming and Debugging

**Name:** BAVYA SRI B  
**Register No.:** 212224230034

## Aim

To design effective prompts using multiple AI tools for generating Python, C, and Java programs, identify and debug errors, optimise code, analyse time and space complexity, generate unit tests, and compare manual coding with AI-assisted programming.

---

## AI Tools Required

- ChatGPT – Code generation, debugging, optimisation, and explanation.
- Google Gemini – Independent code generation and output comparison.
- Python 3 – Program execution and testing.
- GCC Compiler – C program compilation.
- Java JDK – Java program compilation and execution.
- Visual Studio Code – Development environment.

---

## Explanation

This experiment uses the Persona Prompting Pattern by assigning AI tools the role of an experienced software developer.

The selected application is a Student Performance Analysis System that accepts student marks, calculates the average, determines the grade, and identifies pass or fail status.

The same problem is implemented in Python, C, and Java using AI-generated code. The programs are analysed for correctness, efficiency, readability, and maintainability.

### 1. Prompt Design

The following prompt is given to multiple AI tools.

**Prompt:**

```text
Act as an experienced software developer.

Develop a Student Performance Analysis System.

Requirements:
1. Accept five subject marks.
2. Validate that marks are between 0 and 100.
3. Calculate the average.
4. Determine the grade.
5. Display pass or fail status.
6. Handle invalid inputs.

Generate the program in Python, C, and Java.
Explain the algorithm and complexity.
Identify possible bugs.
Optimise the code.
Generate unit tests.
Compare the implementation with manual coding.
```

### 2. Python Implementation

**File: `student_performance.py`**

```python
def analyse_marks(marks):
    if len(marks) != 5:
        raise ValueError("Enter exactly five marks")

    if any(mark < 0 or mark > 100 for mark in marks):
        raise ValueError("Marks must be between 0 and 100")

    average = sum(marks) / len(marks)

    if average >= 90:
        grade = "A"
    elif average >= 75:
        grade = "B"
    elif average >= 60:
        grade = "C"
    elif average >= 50:
        grade = "D"
    else:
        grade = "F"

    status = "Pass" if all(
        mark >= 35 for mark in marks
    ) else "Fail"

    return average, grade, status


if __name__ == "__main__":
    marks = list(map(
        int, input("Enter five subject marks: ").split()
    ))

    average, grade, status = analyse_marks(marks)

    print("Average:", average)
    print("Grade:", grade)
    print("Result:", status)
```

### 3. C Implementation

**File: `student_performance.c`**

```c
#include <stdio.h>

int main() {
    int marks[5];
    int sum = 0;
    int pass = 1;

    for (int i = 0; i < 5; i++) {
        printf("Enter mark %d: ", i + 1);

        if (scanf("%d", &marks[i]) != 1 ||
            marks[i] < 0 || marks[i] > 100) {
            printf("Invalid mark\n");
            return 1;
        }

        sum += marks[i];

        if (marks[i] < 35)
            pass = 0;
    }

    float average = sum / 5.0;
    char grade;

    if (average >= 90)
        grade = 'A';
    else if (average >= 75)
        grade = 'B';
    else if (average >= 60)
        grade = 'C';
    else if (average >= 50)
        grade = 'D';
    else
        grade = 'F';

    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", grade);
    printf("Result: %s\n", pass ? "Pass" : "Fail");

    return 0;
}
```

### 4. Java Implementation

**File: `StudentPerformance.java`**

```java
import java.util.Scanner;

public class StudentPerformance {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int sum = 0;
        boolean pass = true;

        for (int i = 0; i < 5; i++) {

            System.out.print("Enter mark: ");
            int mark = sc.nextInt();

            if (mark < 0 || mark > 100) {
                System.out.println("Invalid mark");
                sc.close();
                return;
            }

            sum += mark;

            if (mark < 35)
                pass = false;
        }

        double average = sum / 5.0;
        String grade;

        if (average >= 90)
            grade = "A";
        else if (average >= 75)
            grade = "B";
        else if (average >= 60)
            grade = "C";
        else if (average >= 50)
            grade = "D";
        else
            grade = "F";

        System.out.println("Average: " + average);
        System.out.println("Grade: " + grade);
        System.out.println("Result: " +
            (pass ? "Pass" : "Fail"));

        sc.close();
    }
}
```

---

## 5. Bug Identification and Debugging

AI-generated programs are analysed for possible errors.

| Bug | Description | Correction |
|---|---|---|
| Invalid marks | Marks above 100 or below 0 accepted | Add range validation |
| Incorrect average | Integer division truncates decimals | Use floating-point division |
| Pass condition error | Student passes despite a subject below 35 | Check every subject |
| Incorrect grade boundary | Wrong comparison operator | Verify grade ranges |
| Missing input | Fewer than five marks processed | Validate input count |

### Example of Buggy Code

```python
def average(marks):
    return sum(marks) // len(marks)
```

The `//` operator performs integer division and removes the fractional part.

### Optimised and Corrected Code

```python
def average(marks):
    if not marks:
        raise ValueError("Marks cannot be empty")

    return sum(marks) / len(marks)
```

The corrected implementation validates empty input and calculates an accurate floating-point average.

---

## 6. Code Optimisation

Optimisation is performed by:

- Removing redundant computations.
- Using built-in functions.
- Avoiding unnecessary loops.
- Improving readability.
- Adding input validation.
- Using appropriate data structures.

The Python implementation uses `sum()` and `all()` to simplify average calculation and pass-status verification.

The C and Java implementations calculate the sum and pass status during a single input loop, avoiding an additional traversal.

---

## 7. Complexity Analysis

Let N represent the number of subject marks.

| Operation | Time Complexity | Space Complexity |
|---|---|---|
| Input processing | O(N) | O(1) |
| Sum calculation | O(N) | O(1) |
| Average calculation | O(1) | O(1) |
| Grade determination | O(1) | O(1) |
| Overall C implementation | O(N) | O(1) |
| Overall Java implementation | O(N) | O(1) |
| Python implementation | O(N) | O(N) |

The Python implementation stores the list of marks, requiring O(N) space. The C and Java implementations process each mark immediately and maintain a running sum, requiring O(1) auxiliary space.

---

## 8. Unit Test Generation

**File: `test_student_performance.py`**

```python
import unittest
from student_performance import analyse_marks


class TestStudentPerformance(unittest.TestCase):

    def test_grade_a(self):
        result = analyse_marks([95, 92, 90, 96, 91])
        self.assertEqual(result[1], "A")

    def test_grade_b(self):
        result = analyse_marks([75, 75, 75, 75, 75])
        self.assertEqual(result[1], "B")

    def test_pass_status(self):
        result = analyse_marks([80, 70, 60, 50, 40])
        self.assertEqual(result[2], "Pass")

    def test_fail_status(self):
        result = analyse_marks([80, 70, 60, 50, 20])
        self.assertEqual(result[2], "Fail")

    def test_invalid_marks(self):
        with self.assertRaises(ValueError):
            analyse_marks([80, 70, 60, 50, 120])

    def test_wrong_count(self):
        with self.assertRaises(ValueError):
            analyse_marks([80, 70, 60])


if __name__ == "__main__":
    unittest.main()
```

### Execute Unit Tests

```bash
python -m unittest test_student_performance.py
```

Expected result:

```text
......
----------------------------------------------------------------------
Ran 6 tests

OK
```

---

## 9. Program Execution

### Python

```bash
python student_performance.py
```

### C

```bash
gcc student_performance.c -o student_performance
./student_performance
```

### Java

```bash
javac StudentPerformance.java
java StudentPerformance
```

### Sample Input

```text
95 85 90 80 90
```

### Sample Output

```text
Average: 88.0
Grade: B
Result: Pass
```

---

## 10. Manual Coding vs AI-Assisted Coding

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Development Time | Relatively higher | Reduced |
| Code Generation | Written independently | Generated using prompts |
| Debugging | Programmer identifies errors | AI suggests possible corrections |
| Optimisation | Requires manual analysis | AI recommends improvements |
| Complexity Analysis | Calculated independently | AI provides explanations |
| Unit Testing | Tests designed manually | AI generates test cases |
| Learning | Develops independent coding skills | Supports learning and understanding |
| Reliability | Depends on programmer and testing | Requires verification and testing |

AI-assisted programming improves development productivity, but the programmer must validate the generated code before accepting it.

---

## 11. Comparison of Multiple AI Tools

The same prompt is supplied to ChatGPT and Google Gemini.

| Metric | ChatGPT | Gemini |
|---|---|---|
| Code Correctness | Evaluated using test cases | Evaluated using test cases |
| Readability | Analysed | Analysed |
| Bug Identification | Compared | Compared |
| Optimisation Suggestions | Compared | Compared |
| Complexity Explanation | Compared | Compared |
| Unit Test Coverage | Compared | Compared |

The outputs are evaluated against identical requirements and test cases. The comparison identifies differences in correctness, code structure, debugging suggestions, and optimisation.

Actual observations should be recorded after executing and reviewing both AI-generated implementations.

---

## 12. Code Quality Analysis

The generated programs are assessed using the following quality criteria:

| Quality Attribute | Description |
|---|---|
| Correctness | Produces expected results |
| Readability | Easy to understand |
| Efficiency | Uses suitable time and space complexity |
| Maintainability | Easy to modify and extend |
| Robustness | Handles invalid inputs |
| Testability | Supports effective unit testing |
| Portability | Executes in the appropriate language environment |

The Python implementation provides readable and concise code. C offers efficient execution with explicit input handling. Java provides structured and portable implementation.

AI-generated code can reduce development effort, but its correctness, reliability, and quality depend on prompt clarity, validation, and testing.

---

## 13. Project Structure

```text
AI-Assisted-Programming/
│
├── README.md
├── student_performance.py
├── student_performance.c
├── StudentPerformance.java
├── test_student_performance.py
└── outputs/
    ├── python_output.txt
    ├── c_output.txt
    └── java_output.txt
```

---

## Conclusion

This experiment demonstrates the application of AI-assisted programming and debugging using multiple AI tools. Python, C, and Java programs were generated for Student Performance Analysis. The implementations were examined for bugs, optimised, analysed for complexity, and tested using unit test cases.

The comparison between manual coding and AI-assisted coding highlights the benefits of AI in improving development speed, debugging, code optimisation, and testing while emphasising the importance of human verification.

---

## Result

The AI-assisted programming workflow was demonstrated through code generation, debugging, optimisation, complexity analysis, unit test generation, and code quality evaluation. The experiment illustrates how effective prompt engineering and multiple AI tools can support reliable software development when combined with manual verification and testing.

