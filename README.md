<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Java Fundamentals: a terminal prints a Floyd triangle.">
  </picture>
</p>

Beginner Java practice written while learning with AI help: day-by-day class exercises and a loops set that grows from level 1 to level 4. Every file has its own `main` method.

![Java](https://img.shields.io/badge/Java-262335?logo=openjdk&logoColor=FF8FAB)
![Files](https://img.shields.io/badge/exercises-44_files-262335?labelColor=262335&color=A0E7E5)

## What is here

| Folder | Files | Exercises |
|---|---|---|
| `dailyclass` | 10 | Primitives, arithmetic and operators, reading input with `Scanner`, student score, product price with and without membership (`if` and `switch`), employee salary from CTC, a clothing shop |
| `loops/level1` | 10 | Print 1 to N and N to 1, odd and even numbers, sums, multiplication table, count and print digits |
| `loops/level2` | 10 | Armstrong number, palindrome, prime checks, reverse a number, digit sums and products, largest and smallest digit |
| `loops/level3` | 10 | Factors, factorial, Fibonacci, GCD and LCM, Harshad, spy, strong and perfect numbers |
| `loops/level4` | 3 | Digit-sum puzzles, including repeating until one digit remains |
| `loops/patterns` | 1 | Floyd's triangle |

## Run an exercise

You need JDK 21 or newer. Everything compiles together:

```bash
git clone https://github.com/Nayeemshaik29/java-fundamentals.git
cd java-fundamentals
javac -d out $(find src -name '*.java')
java -cp out com.java.loops.patterns.FloydsTriangle     # asks for the number of rows
java -cp out com.java.dailyclass.Primitives
```

Most exercises read input with `Scanner`, so run them in a terminal.

## Roadmap

The plan for this repository, in order. The first three are in the code now.

| Topic | Status |
|---|---|
| Java basics: variables, input and output, operators | In the repo |
| Conditional statements: `if`, `else if`, `switch` | In the repo |
| Loops, level by level, and patterns | In the repo |
| OOP | Started in [object-oriented-programming](https://github.com/Nayeemshaik29/object-oriented-programming) and [Demo](https://github.com/Nayeemshaik29/Demo) |
| Core and advanced Java, JDBC, Hibernate | Planned |
| Spring and Spring Boot | See [SpringBootLearn](https://github.com/Nayeemshaik29/SpringBootLearn) |
| MySQL | Planned |
| Data structures and algorithms | See [Interview-DSA-Playbook](https://github.com/Nayeemshaik29/Interview-DSA-Playbook) and [DSA_BLIND_75](https://github.com/Nayeemshaik29/DSA_BLIND_75) |

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
