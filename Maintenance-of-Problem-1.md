# 1. Introduction

This diagnostic report presents the results of a static analysis performed on the project using Maven Site reports. The objective is to identify potential maintenance issues, analyze their impact, define priorities, evaluate feasibility, and establish a structured maintenance plan.

# 2. Exploratory Analysis of Changes
## 2.1 FindBugs Analysis

FindBugs reports that the program has 0 bugs

<img width="1097" height="165" alt="Screenshot 2025-12-18 220810" src="https://github.com/user-attachments/assets/ef7139c8-55bf-47fe-bbcf-49a38a8ca48b" />

## 2.2 PMD Analysis

In the PMD analysis we can observe the following violations in the class MyDate.java

<img width="1561" height="737" alt="Screenshot 2025-12-18 221124" src="https://github.com/user-attachments/assets/1aab0d4e-c292-4b0a-877e-8346b4978575" />

## 2.3 Checkstyle Analysis

<img width="1533" height="803" alt="Screenshot 2025-12-18 221323" src="https://github.com/user-attachments/assets/12d97bb7-eed2-4690-b61f-c30e81f8eae2" />

The checkstyle report states these kinds of issues in the MyDate.java

**Packaging / structure**
 - Class is in the default package instead of a named package.

**Immutability / final usage**
 -  Fields and parameters that never change could be declared final.

**Code style / readability**
 - if statements without curly braces.
 - Very short variable names (like y) that aren’t descriptive.
 - Unnecessary parentheses in boolean expressions.

**Method design**
- Methods with multiple return statements instead of a single exit point.

**Object design / coupling**
- A potential Law of Demeter violation (chained method calls that make the class too dependent on others).

# 3. Priority criterion
The priority of maintenance actions is determined using the following criteria:

Impact on program correctness
Risk of runtime errors
Effect on maintainability
Effort required to apply the change
Priority levels:

* **1 (High):** Correctness bugs affecting execution
* **2 (Medium):** Structural and maintainability issues
* **3 (Low):** Cosmetic and style improvements
* **- (Not executed ): Not taken into account for maintenance plan
# 4. Feasibility Analysis

| change                                | Type | Priority | Reason |
|---------------------------------------|:----:|:--------:|--------|
| PackageDeclaration (no package)      |  Perfective   |    2     | Class is in the default package. Using a named package improves structure.|
| DesignForExtension                   |  Preventive   |    1     | Variables, methods and classes not declared final or protected for future extension |
| HiddenField                          |  Preventive   |    1     | Can cause confusion and subtle bugs; worth cleaning for maintainability. |
| NeedBraces / LeftCurly               |  Preventive   |    2     | Fixing this improves readability and prevents errors when adding new statements. |
| LawOfDemeter (method chaining)       |  Perfective   |    2     | Refactoring reduces dependencies and eases future changes. |
| MagicNumber                          |  Perfective  |    3     | Many hard-coded numeric literals (e.g. 28, 29, 30, 31). Replacing them with named constants improves understanding and avoids duplicated logic. |
| Javadocs (package/variable/method)   |  Perfective   |    3     | Missing Javadoc for package, fields and methods. Adding documentation helps future maintenance but is not critical for correctness. |
| Whitespace / Tabs / Trailing spaces  |  Perfective   |    3     | Violations of `WhitespaceAfter`, `WhitespaceAround`, `FileTabCharacter`, `RegexpSingleline`, `NewlineAtEndOfFile`. Pure formatting issues; affect style and readability only. |
| LineLength                           |  Perfective   |    3     | Some lines exceed the recommended length. Breaking them improves readability in reviews and on smaller screens. |
| ShortVariableName                    |  Perfective   |    3     | Variables like `y` are not descriptive. Renaming them improves code clarity but has no functional impact. |

# 5. Task assignment to developers

| **Developper** | **Task** |
|-----------------|----------|
|Hiba El Farissi| PMD changes|
|Abdelmouiz kobry| checkstyle changes|

<h2>6. Maintenance plan</h2>

<p>Based on priority and feasibility analysis, the following maintenance plan is defined:</p>


<h3>Phase 1 – Preventive maintenance</h3>
- Add curly braces and standardize brace style in all conditionals.
- Mark fields and parameters as `final` when they are not reassigned.
- Remove hidden fields (parameters/locals that shadow attributes).
<h3>Phase 2 – Perfective maintenance</h3>
- Move classes to a proper named package structure.
- Replace magic numbers with named constants.
- Improve variable names and add basic Javadoc to key classes and methods.
- Fix style issues (trailing spaces, tabs vs spaces, long lines).

<p><strong>Possible conflicts:</strong></p>
<ul>
  <li>Package restructuring may conflict with parallel code changes and should be executed before other refactoring tasks.</li>
</ul>

<hr/>

<h2>7. Approval and schedule</h2>

<p>The proposed maintenance plan has been reviewed and approved.</p>
<p><strong>Approval date:</strong> DD/MM/YYYY</p>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse; width:100%;">
  <thead>
    <tr>
      <th>Phase</th>
      <th>Start date</th>
      <th>End date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Phase 1</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
    <tr>
      <td>Phase 2</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
    <tr>
      <td>Phase 3</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>8. Conclusion</h2>

<p>
  This diagnostic report identifies critical correctness and maintainability issues within the project.
  By applying the proposed maintenance plan, the overall software quality, reliability, and maintainability are expected to improve.
</p>

<p>
  A follow-up analysis will be performed after implementing the approved changes to compare the initial and final system states.
</p>


