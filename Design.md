# Design Patterns 
## Facade
-
## Strategy
-
## Template
-

# SOLID

**1. Single Responsibility Principle (SRP):**

AbstractReport and its subclasses: They handle different aspects of generating and managing reports based on test results, adhering to the principle of a single responsibility for each class.

AutoGradeFacade: Manages different tasks related to grading, including unzipping submissions, compiling reports, and generating PDFs, maintaining a single responsibility for grading-related functionalities.

**2. Open/Closed Principle (OCP):**

AbstractReport and its subclasses: They are open for extension (by creating new report types) but closed for modification, as they extend the abstract class without altering its existing behavior.

Facade interface: It defines methods for different grading functionalities, allowing for implementations that conform to these methods without modifying the interface itself.

**3. Liskov Substitution Principle (LSP):**

AbstractReport and its subclasses: They follow the LSP by allowing instances of subclasses to be substituted for the base class Report without affecting the correctness of the program.

**4. Interface Segregation Principle (ISP):**

Facade interface: It segregates grading functionalities into distinct methods, ensuring that implementing classes only need to focus on the specific functionalities they require.

**5. Dependency Inversion Principle (DIP):**

Classes like AutoGradeFacade accept dependencies via constructor injection (e.g., OverallReport), adhering to DIP by relying on abstractions rather than concrete implementations.

# Class Diagram