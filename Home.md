# Software Requirements Specification (SRS)
Function Calculator (Variant № 13): A standalone C++ Windows console application that computes values of a piecewise mathematical function $y = f(x, n)$ across a user-defined interval $[a, b]$ with step $h$, supports keyboard and file input, validates parameters, and exports results to results.txt.

---

## 1. Project Overview & Scope

### 1.1 Product Description
The application provides an interactive, menu-driven command-line interface (Menu, MainMenu, CalculationsMenu, DataMenu, HelpMenu, ExitMenu) built in C++ using standard I/O streams (<iostream>, <fstream>, <cmath>) and ANSI terminal colors (termcolor.hpp). Users can calculate function values via manual keyboard input (runCalculations) or file import (runFileCalculations), inspect or clear stored session results (clearData), and save output tables (askToSaveFile).

### 1.2 References & Design Artifacts
* Books & Guidelines:
  1. Wiegers K., Beatty J., *Software Requirements*, 3rd Edition, Microsoft Press, 2013.
  2. Melnyk K.V., *Methodical Recommendation to Software Engineering Laboratory Practice*, Department of Software Engineering and Management Information Technologies, NTU "KhPI", Kharkiv, 2026.
* System Models:
  * Use Case Diagram & Scenarios (UC-01 – UC-10): PR #21
  * UML Activity Diagram: PR #22
  * Console Wireframes & Screen Flowchart: PR #24, PR #25

---

## 2. Functional Requirements Branch

### 2.1 Business Requirements (BR)
* BR-01: Automate accurate tabular calculation of complex piecewise mathematical functions (Variant № 13) to eliminate manual computation errors for students and instructors.

### 2.2 User Requirements (UR) & Use Case Mapping
* **UR-01 (UC-06, UC-10):** Navigate through structured console menus (Menu, MainMenu), view built-in instructions (HelpMenu), return to the main menu via '3', and safely exit with confirmation (ExitMenu).
* **UR-02 (UC-01 – UC-03):** Run calculations by entering parameters manually via keyboard (runCalculations) or loading them from an external file (runFileCalculations), with the option to step back via 'q'.
* **UR-03 (UC-04, UC-05, UC-07 – UC-09):** View calculated $(x, y)$ results immediately or later (DataMenu), export them to results.txt (askToSaveFile), and permanently delete stored session data after confirmation (clearData).

### 2.3 Functional Requirements (FR)
| ID | Function / Module | Requirement Description | Trace |
| :--- | :--- | :--- | :--- |
| FR-01 | Menu() | Display the welcome screen and require pressing '1' to proceed to MainMenu. | UR-01 |
| FR-02 | MainMenu() | Route the user between 1. Run calculations, 2. Management of data, 3. Help, and 4. Exit the program. | UR-01 |
| FR-03 | CalculationsMenu() | Allow selecting between file input (1), keyboard input (2), or returning to MainMenu (3). | UR-02, UC-01 |
| FR-04 | runFileCalculations() | Open a user-specified file, parse $n, h, a, b$, and compute $y(x)$ across $[a, b]$. | UR-02, UC-03 |
| FR-05 | runCalculations() | Prompt the user via keyboard for $n, h, a, b$ (supporting 'q' to go back and '3' for MainMenu) and compute $y(x)$. | UR-02, UC-02 |
| FR-06 | askToSaveFile() | After displaying results, ask the user to save previous_results into results.txt (1. Yes, 2. No, 3. Main menu). | UR-03, UC-04, UC-05 |
| FR-07 | DataMenu() | Allow viewing stored previous_results (or notifying if none exist) and invoking data deletion. | UR-03, UC-07, UC-08 |
| FR-08 | clearData() | Request confirmation (1. Yes, 2. No) before resetting previous_results and has_data. | UR-03, UC-09 |
| FR-09 | HelpMenu() | Display the program purpose, input/management instructions, and Variant № 13 formulas. | UR-01, UC-06 |
| FR-10 | ExitMenu() | Request exit confirmation (1. Yes, 2. No) before terminating the application. | UR-01, UC-10 |

### 2.4 System Requirements (SR)
* SR-01 (Precision & Overflow Protection): Evaluate nested loops using double precision (std::pow) and check std::isfinite() at every iteration to detect and report numeric overflow (Error: Overflow (Value too large)).
* SR-02 (Stream Validation): Validate input stream states (std::cin, std::ifstream, peek()) to reject non-numeric symbols, decimal values for integer $n$, and missing/unreadable files without crashing.

---

## 3. Non-Functional Requirements Branch

### 3.1 Business Rules / Domain Rules (BRULE)
Target piecewise mathematical function for Variant № 13:
$$y = \begin{cases} 13 - \prod_{i=4}^{n-3}(i + x), & x < 0 \\ \prod_{j=1}^{n}\sum_{i=1}^{n+3} i^2 \left(j + \frac{2 - x}{i + 4}\right), & x \ge 0 \end{cases}$$

* BRULE-01 (Parameter $n$ Bounds): Parameter $n$ must be an integer satisfying $7 \le n \le 140$ (ensuring valid upper product bound $n - 3 \ge 4$ when $x < 0$ and preventing excessive computation/overflow).
* BRULE-02 (Interval & Step Rules): Interval bounds must satisfy $a \le b$, step size must satisfy $h > 0$, and total iteration count must satisfy $(b - a)/h \le 100\,000$.
* BRULE-03 (Single-Point Warning): If $h > (b - a)$ and $(b - a) > 0$, warn the user and evaluate only the single boundary point $x = a$.
* BRULE-04 (Denominator Safety): Denominator $i + 4 \neq 0$ is inherently satisfied for all loop indices $i \ge 1$.

### 3.2 Quality Attributes (QA)
* QA-01 (Performance): Calculations within the allowed grid limit ($\le 100\,000$ steps, $n \le 140$) and export to results.txt shall complete in under 1.0 second.
* QA-02 (Reliability & Fault Tolerance): Invalid menu choices, malformed files, or numeric overflows shall trigger colored error notifications and recoverable prompts rather than unhandled exceptions or infinite loops.
* QA-03 (Modularity & Testability): Navigation, input validation, calculation loops, and file I/O are decomposed into discrete functions to support unit testing.
* QA-04 (Usability): Every screen shall follow consistent wireframe navigation ('3' to return to MainMenu, 'q' to step back) with color-coded feedback (green headers, cyan warnings/confirmations, red errors).

### 3.3 External Interfaces (EI)
* EI-01 (User Interface): Text-based Command-Line Interface (CLI) with framed screens, termcolor.hpp color highlights, and confirmation prompts matching the Figma wireframes (PR #24).
* EI-02 (File System Interface): Standard C++ <fstream> interface for reading input files (.txt, .csv, .xlsx text streams) and writing output logs to results.txt.
* EI-03 (Hardware Interface): Standard x86/x64 PC keyboard and display monitor.

### 3.4 Constraints (CON)
* CON-01 (Technology Stack): Implemented in standard C++ (C++11 or higher) in Microsoft Visual Studio as a Windows Console Application (<windows.h>, ENABLE_VIRTUAL_TERMINAL_PROCESSING).
* CON-02 (Deployment): Operates completely offline without external databases, network connections, or third-party GUI frameworks.

---

## 4. Requirements Traceability Matrix (RTM)
| Waterfall Milestone | GitHub Issues / PRs | Traced Requirements |
| :--- | :--- | :--- |
| 1. Requirement Gathering | #1–#3, #6, #17–#21 | BR-01, UR-01–UR-03, BRULE-01–BRULE-04 |
| 2. Design | #5, #8–#11, #22, #24, #25 | EI-01, QA-03, QA-04 |
| 3. Coding of Domain | #7, #29–#46 | FR-01–FR-10, SR-01, SR-02, EI-02, CON-01 |
| 4. Testing of code | #48–#58 | Verification of FR-04–FR-08, SR-01, SR-02, BRULE-01–BRULE-03, QA-01, QA-02 |
| 5. Release and Maintenance | #59–#63 | Final SRS/README sync, defect fixes, v1.0.0 release |

---

### Document Metadata & Project Documentation
* Author: Polina Kuzovlieva, Group KN-226e, Department of Software Engineering and Management Information Technologies, NTU “KhPI”
* Methodology: Wiegers Requirements Taxonomy | Waterfall (Version 1.0, November 2026)
* Source Code Repository: [lady0fthelak3/function-calculator](..)
* Laboratory Reports (Labs № 1–5): Located in the [docs/](../tree/main/docs) directory
* UML & UX Diagrams: Located in the [charts/](../tree/main/charts) directory