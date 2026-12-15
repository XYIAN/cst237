# cst237

Student coursework for **CST 237, Computer Architecture**, CSUMB, **Fall 2020**. It is MIPS assembly labs and homework, a final-exam part, and a nand2tetris lab, much of it done with classmates in groups.

**Status: frozen, not maintained.** Commits run from 2020-08-24 to 2021-02-02. The files are kept as they were; this README and `.gitattributes` are the only later additions.

## Contents

| Path | What it is |
| --- | --- |
| `mips/` | MIPS assembly (`.asm`): in-class notes (`functions.asm`), labs (`lab4.asm`, `lab6.asm`, `arrays_*_lab5.asm`), homework (`hw7ex1.asm`, `hw7ex2.asm`, `hw8`, `hw9*`, `factorialTest`), `practiceProblems/`, and group-project programs (`groupProject.asm` and the final group program). Some files have no `.asm` extension. |
| `FinalPart2/` | Final-exam part 2, problems 1 to 3 (even/odd check, a 10-number array program, and triangle/square perimeter and area). `mips1.asm` is a copy of problem 1, and `problem2_dilbeck_final` (no extension) is an empty file. |
| `lab6_tempConverter.asm` | A Fahrenheit-to-Celsius converter at the repo root (a variant of `mips/lab6.asm`). |
| `labzips/` | A zip of the nand2tetris project 1 logic-gate files (`.hdl`), submitted as a group lab. Course lab files; marked vendored. |
| `nand2tetris/` | Recorded in git as a submodule entry (a commit pointer) but with no `.gitmodules` file, so it checks out as an empty directory. No nand2tetris files are in this repo. |
| `Mars4_5.jar` | The MARS 4.5 MIPS simulator, a third-party tool (not my code), included for convenience. Marked vendored. |
| `exprpep.PNG` | A screenshot; its content is not described anywhere in the repo. |

## Running the assembly

The programs were written for the MARS 4.5 simulator. You need Java installed.

```sh
# GUI: open a file with File > Open, then Run > Assemble and Run > Go
java -jar Mars4_5.jar

# or run one program in the terminal (nc = no copyright banner)
java -jar Mars4_5.jar nc mips/hw7ex1.asm
```

I checked that the command-line form assembles and runs `mips/hw7ex1.asm` on a current JDK. I have not run every file; some are partial or in-class scratch work.

## Notes

- Group labs and projects were done with classmates; they are not named here.
- Original source files are unmodified.
