# Design Patterns 
## Facade
-The AutoGradeFacade class acts as a facade that provides a simplified interface to a more complex system of classes like UnzipUtility, GetUnzippedPaths, Copier, Compiler, and RunTest. It abstracts the complexity of interacting with these classes behind a single interface for grading 
purposes.

### Benefits- 

### Simplifies Complex Operations: 
The Facade (AutoGradeFacade) abstracts the complexity of processing submissions (getSubmissionFolders), evaluating Java files (getReport), generating reports (generatePDf), and managing state (delete, resetState, emptyGarbage). This simplification aids in managing various tasks associated with grading and reporting.

### Unified Interface: 
Provides a single entry point for all operations required by the project's essential features. It hides the complexities of interaction with multiple subsystems and presents a simpler interface for the user to interact with.

## Strategy
- The ReportGeneratorTemplate acts as a template class with various methods that are overridden in subclasses like PDFGenerator and FailedReportPDFGenerator. These subclasses implement different strategies for generating reports.

### Benefits- 

### Flexible Evaluation Strategies: 
The use of the Strategy pattern (ReportGeneratorTemplate, PDFGenerator, FailedReportPDFGenerator) allows the system to generate different types of reports (PDFGenerator, FailedReportPDFGenerator). This flexibility supports the requirement of producing detailed reports, including passed and failed tests with corrective feedback. Different report types can be accommodated and generated dynamically based on requirements.

## Template
- The ReportGeneratorTemplate provides a template method (generatePDF) with a predefined structure for generating reports. Subclasses (PDFGenerator and FailedReportPDFGenerator) implement specific steps of this algorithm but reuse the overall structure defined in the template.

### Benefits- 

### Standardized Reporting Structure: 
The Template pattern (ReportGeneratorTemplate) ensures a consistent structure for generating reports while allowing subclasses to override specific steps. This uniformity helps in creating neatly formatted reports with various sections (createTable, createFailedTable, addRecommendationsTable) as specified by the project requirements.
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