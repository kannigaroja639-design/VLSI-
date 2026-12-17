SWYNEX VLSI Design Internship

Task 1 – Digital Controller Logic Specification

1. Project Overview

This project is part of the SWYNEX VLSI Design Internship. The main purpose of this task is to understand and define the logical behavior of a digital controller using the provided practice data.

2. Project Goals

- Study the given input datasets.
- Identify the input and output signals.
- Understand the controller's operating conditions.
- Formulate the Boolean logic expression.
- Construct a complete truth table.
- Record validation scenarios and assumptions.

3. Software and Tools

The following tools are used:

- Microsoft Excel
- CSV data files
- GitHub
- Text editor

4. Signal Description

Signal| Function
Reset| Controls the reset condition
Enable| Enables controller operation
Input A| First data input
Input B| Second data input
Output Y| Controller output

5. Logic Design

The Boolean equation for the digital controller is:

Y = NOT(Reset) AND Enable AND A AND B

The output is HIGH when Reset is LOW and all three remaining inputs are HIGH.

For every other valid binary input combination, the output remains LOW.

6. Truth Table

A truth table containing all 16 possible combinations of the four input signals is prepared.

The output is HIGH for only one combination:

- Reset = 0
- Enable = 1
- Input A = 1
- Input B = 1

All other combinations produce an output of 0.

7. Implementation Procedure

The following activities were completed:

1. Collected and reviewed the supplied CSV files.
2. Examined the data dictionary.
3. Identified the controller signals.
4. Defined the Boolean expression.
5. Created the truth table in Excel.
6. Prepared validation scenarios.
7. Recorded design assumptions.
8. Arranged the project files into appropriate folders.

8. Validation and Testing

Three test scenarios were considered:

- Normal operating condition.
- Missing input condition.
- Invalid input condition.

Expected and observed outputs are documented for validation.

9. Design Assumptions

- Reset is considered active HIGH.
- The controller is treated as combinational logic.
- The output follows the defined Boolean expression.
- Clock-based behavior is not specified in the supplied data.
- The supplied practice data is used for educational purposes.

10. Project Limitations

- This task covers logic specification only.
- No physical hardware testing is included.
- Sequential circuit behavior is not covered.
- Results depend on the supplied practice data and defined assumptions.

11. Folder Organization

The project is organized into four main directories:

- Input – Original CSV datasets.
- Working – Truth table and validation files.
- Evidence – Screenshots of completed work.
- Documentation – README and assumption documents.

12. Final Outcome

The digital controller logic specification has been documented successfully. The input signals were identified, the Boolean equation was established, and the truth table was prepared.

Validation scenarios, assumptions, limitations, and supporting project documents were also organized.