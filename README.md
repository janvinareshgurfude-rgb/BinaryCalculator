\# Binary Calculator



SOFE 3980U — Lab 1: Extending the Binary Class with OR, AND, and Multiply Operations



A small Java/Maven project that represents unsigned binary numbers and performs arithmetic and logical operations on them: \*\*Add\*\* (pre-existing), and \*\*OR\*\*, \*\*AND\*\*, and \*\*Multiply\*\* (added for this assignment).



\---



\## Overview



The project is built around a `Binary` class that stores a binary number as a string of `'0'`/`'1'` characters. It started with a constructor and an `add()` method for binary addition. For this lab, three new static methods were added:



| Method | Description |

|---|---|

| `Binary.or(a, b)` | Bitwise logical OR of two binary numbers |

| `Binary.and(a, b)` | Bitwise logical AND of two binary numbers |

| `Binary.multiply(a, b)` | Multiplies two binary numbers using the shift-and-add technique (reuses `add()`) |



`App.java` was updated to construct sample binary numbers and demonstrate all four operations (Add, OR, AND, Multiply), and a JUnit test suite (`BinaryTest.java`, `AppTest.java`) verifies each new method with at least three dedicated test cases.



\---



\## Project Structure



```

BinaryCalculator/

├── pom.xml                (Maven config; Java 17, JUnit 4.11, joda-time 2.9.2)

├── .gitignore

└── src/

&#x20;   ├── main/java/com/ontariotechu/sofe3980U/

&#x20;   │   ├── App.java        # entry point / demonstration

&#x20;   │   └── Binary.java     # binary number representation + operations

&#x20;   └── test/java/com/ontariotechu/sofe3980U/

&#x20;       ├── AppTest.java

&#x20;       └── BinaryTest.java

```



\---



\## Requirements



\- Java 17 (JDK)

\- Maven 3.6+



\---



\## Building the Project



```bash

mvn compile

```



\## Running the Demo



```bash

mvn exec:java -Dexec.mainClass="com.ontariotechu.sofe3980U.App"

```



\*\*Example output:\*\*

```

First binary number is 10001000

Second binary number is 111000

Their summation is 11000000

Their bitwise OR is 10111000

Their bitwise AND is 1000

Their multiplication is 1110111000000

```



\## Running the Tests



```bash

mvn test

```



\*\*Expected result:\*\*

```

Tests run: 21, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS

```



This includes 6 constructor tests, 5 `add()` tests (pre-existing), and 3 dedicated tests each for `or()`, `and()`, and `multiply()`.



\## Generating Documentation



```bash

mvn javadoc:javadoc

```



Open the generated docs at:

```

target/site/apidocs/index.html

```



\---



\## Design Notes



\- \*\*Immutability\*\*: none of the new methods modify their input `Binary` objects — each returns a brand-new `Binary` instance, matching the existing `add()` method's behavior.

\- \*\*Bit alignment\*\*: `or()` and `and()` don't pre-pad operands. Instead, they walk both operand strings from the least significant bit using two independent indices, treating an exhausted index as an implicit `0` bit — achieving the same effect as zero-padding without a separate pass.

\- \*\*Multiply via shift-and-add\*\*: for every `1` bit in the multiplier, the multiplicand shifted left by that bit's position is added to a running total using the existing `add()` method. This avoids re-implementing carry propagation and keeps `multiply()` short and reliable.

\- \*\*Constructor guarantees\*\*: a `null`/empty string, or any character outside `{'0','1'}` (including `-`), defaults the value to `"0"`. Leading zeros are stripped automatically.



See the full project report for a detailed walkthrough of the design, algorithm traces, and test coverage.



\---



\## Testing Strategy



Each new method has at least 3 dedicated JUnit tests covering:

\- General-case correctness (equal-length operands)

\- Edge cases (zero operand, identical operands, different-length operands)



| Method | Tests |

|---|---|

| OR | `or1`, `or2`, `or3` |

| AND | `and1`, `and2`, `and3` |

| Multiply | `multiply1`, `multiply2`, `multiply3` |



\---



\## Deliverables



\- \*\*Source code \& tests\*\*: this repository

\- \*\*Report\*\*: discusses source code and testing in detail (see submitted report)

\- \*\*Demonstration video\*\*: \~3 minute walkthrough of build, run, passing tests, and generated documentation (link in report)



\---



\## Author



Janvi Nareshgurfude — SOFE 3980U

