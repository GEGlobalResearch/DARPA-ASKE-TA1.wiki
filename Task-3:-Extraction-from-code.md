Our proposed approach to extracting scientific knowledge from source code is to gain access to the parse tree of an existing parser for the language and walk the parse tree to capture the knowledge. As a first example, we implemented an interface to the Eclipse Java Development Tools (JDT) that exposes the parse tree and allows a visitor architecture to walk the parse tree and capture representative information about the classes, methods, and JavaDoc comments. This code is encapsulated in the _com.ge.research.darpa.answer.imports.JavaModelExtractor_ class. The source code is passed into the _parse_ method of this class, which uses the JDT's _ASTParser_ to create an abstract syntax tree (AST) and uses an ASTVisitor instance to extract desired information. The extracted information is captured in a language-neutral form (_LanguageNeutralExtract_ in the diagram below) in the form of inner classes in the _com.ge.research.darpa.answer.imports.SadlModelGenerator_. This class in turn generates a SADL model of the knowledge extracted from the Java code. The ontology graph below shows the relationships between these parts.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.3ExtractionFromCode/ModelFromJavaCode.PNG)

As an example, consider this simple Java class that converts temperatures between Fahrenheit and Celsius. 

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.3ExtractionFromCode/JavaTemperatureConversion.PNG)

Currently extraction is only a skeleton, and produces the following SADL model. Extraction will, of course, be made richer to capture more information and will be integrated with NLP capabilities to extract semantic content from the code comments.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.3ExtractionFromCode/JavaTemperatureConversionExtraction.PNG)

Note that these capabilities have been encapsulated in the AnswerJavaCodeModelExtractor Eclipse plug-in and when installed in the same instance of Eclipse as the SADL plug-ins allow importing directly into a SADL ontology project. Here's the first dialog of the import process.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.3ExtractionFromCode/JavaImportWizard.PNG)

As a second example, we downloaded the Java applet Isentrop.java from the NASA Hypersonics Web site. It consists of a little over 1,300 lines of code with few comments. Using our skeletal extraction architecture, importing it resulted in the SADL model below. 

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.3ExtractionFromCode/Isentop.PNG)

Note that the import on line 3 is not meaningful and the result of a hard-coded import in SadlModelGenerator. This will of course be replaced with meaningful imports based on the domain. The error on line 6 results from extraction from a method in the class that returns _Insets_, which is not a known concept. _Insets_ is actually a class in the _java.awt_ user-interface package. One of the challenges will be to identify code which contains scientific knowledge as distinct from such user-interface code. Note also that the _None_ returned on line 5 is a SADL grammar keyword indicating that something doesn't exist, and is the translation of the Java _void_ method return type.