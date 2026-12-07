# AI-311 – Introduction to Logic Project

## Project Overview

This project applies propositional logic to solve logical puzzles using Boolean variables, logical representations, Conjunctive Normal Form (CNF), and a Python-based brute-force solver.

The project is divided between two team members, with each member responsible for implementing and solving one puzzle.

---

# Team Members and Contributions

## Puzzle 1: The Cake Thief
### made by Bassant Tarek - 20231037

**Completed Work:**

1. **Defining Boolean Variables**
   - Created Boolean variables to represent whether each inhabitant is a Knight or a Knave.
   - Created Boolean variables to represent whether each inhabitant ate the cake.

2. **Logical Representation**
   - Translated the original statements of Omar, Salma, Youssef, Laila, and Nour into logical expressions.
   - Connected each person's identity to the truth value of their statement using biconditional equivalence (`<->`).

3. **CNF Conversion**
   - Converted all puzzle conditions into Conjunctive Normal Form (CNF).
   - Represented the exactly-one-eater condition.
   - Added constraints ensuring that the cake thief must be a Knave.
   - Converted all five inhabitants' statements into CNF clauses.
   - Generated a total of 29 CNF clauses.

4. **Knowledge Base File**
   - Saved the generated clauses into `prop.txt`.
   - Stored each clause on a separate line.

5. **Brute-Force Solver**
   - Implemented a Python solver using `itertools.product`.
   - Generated and tested all 1,024 possible Boolean assignments.
   - Implemented functions to evaluate individual clauses and check whether an assignment satisfies the complete knowledge base.

6. **Solution and Results**
   - Found exactly one valid solution.
   - Generated the answers to the puzzle questions dynamically from the solver's output.

**Final Results:**

- Cake thief: Youssef.
- Knaves: Omar and Youssef.
- Knights: Salma, Laila, and Nour.
- Omar is not telling the truth.
- Laila is a Knight.
- Number of valid solutions: 1.

---

## Puzzle 2: [Puzzle Name]
### made by Rawda Rafaat - 20231067

**Work Description:**

1. Define the Boolean variables required for the puzzle.
2. Translate the original statements into logical expressions.
3. Construct the knowledge base using the puzzle conditions.
4. Convert the logical expressions into CNF clauses.
5. Save the generated clauses in the required proposition file.
6. Implement a solver to find valid Boolean assignments.
7. Test the solver and identify the valid solution(s).
8. Generate the answers to the puzzle questions based on the solver's output.

**Final Results:**

- [Add the answer to Puzzle 2 questions.]
- [Add the number of valid solutions.]

---
