GE Global Research is working on Augmented Bayesian Networks Integrating Semantics With Extraction and Readability (ANSWER) in DARPA AIE ASKE program. The objective is to develop and demonstrate: 1) knowledge-driven extraction of scientific models from code and texts, 2) a novel and powerful representation of the accumulated models and contextual knowledge, and 3) a controlled-English interface to the knowledge repository facilitating exploration, understanding, execution of models, inference, and explanation of execution/inference results.

This Milestone 1 report is organized around the 5 ANSWER Project Phase 1 tasks. Initial work on each of these tasks is reported below.
# Task 1: Establish base domain ontology
Our work on this task during the first month of the project focused on two needs. The first was to identify the basic approach to representing scientific knowledge. What can be represented in OWL, and using what principled approach? How should knowledge not easily captured in OWL be represented and how should the two representations be connected? The second focus was to do a preliminary search for reusable ontologies and start to examine the approach taken by any that appear promising.

Note that the experimental ontologies were developed using [SADL](https://github.com/crapo/sadlos2/wiki/SADL-Version-3), which automatically generates the corresponding OWL. For M1 the experimental ontology is in the Eclipse SADL project [M1-Experimental](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/ModelsFromCode/Ontologies/M1-Experimental). This project can be viewed interactively by installing [SADL for Eclipse](https://github.com/crapo/sadlos2/releases) or [Web SADL](http://sadl.sourceforge.net/sadl3/WebSadlBackend.html) and getting the SADL project from GitHub. Most of the .sadl files have also been saved as PDF file with the same base file name to make viewing with syntactic and semantic coloring possible.

To help us think more concretely about the challenges of representing scientific knowledge in an OWL ontology, we selected as a first step the representation of Newtons Second Law (see [this NASA Hypersonics Page](https://www.grc.nasa.gov/www/BGH/newton2.html)). This example includes differential equations, which any representation must be able to capture. We explored several different approaches to representing derivatives in an effort to assess how well they worked and how easily understandable they might be to a knowledge graph user. 

One approach is to use SADL's equation syntax. SADL supports two kinds of function definition. An _Equation_ includes both a signature and a body which captures the transformation from inputs to outputs. An _External_ [Equation] includes a signature but no body and has a URI meant to be the external unique identifier of an external computable resource capable of taking the inputs and returning the outputs. Optionally, an _External_ can also have a URL identifying where the external resource is actually located. Specifically, we defined _derivative_ as a _External_ taking the concept to be differentiated as first argument, an identification of with respect to what differentiation occurs as second argument, and the order of differentiation as the third argument. The function returns two values, a decimal and a string, the value and unit of the derivative. 

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/DerivativeEq.PNG)

Using an equation-based approach, one might capture knowledge around Newtons Second Law as follows. Note that _unitResolver_ is defined to be an _External_ that takes an operation and the units of all of the operands inputs and returns the correct unit of the output. Experimentally, the second argument is the property of the first argument that has value _time_ rather than just the concept _Time_. Note that the caret in front of _time_ is necessary because "time" is a reserved word in the language which is being used in this context as an ontology concept.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/SecondLawEquations.PNG)

Note that the last equation is an _External_ which could represent a Bayesian sub-graph for relating mass, acceleration, and force when the physics in not well understood but observational data exists from which a probabilistic model has been derived.

One problem that is obvious in looking at the [Newtons Second Law text](https://www.grc.nasa.gov/www/BGH/newton2.html) is the implicit nature of essential context when constructing a formal model. For example, in the three forms of equation for Newtons Second Law and in the accompanying text of the referenced page, the only place that there is an explicit indication that the velocity or the acceleration are of the same physical object which has the mass is in the definition of momentum: “The momentum is defined to be the mass of an object m times its velocity v.” Yet this understanding is essential to the correct understanding and application of Newtons Second Law. The equations above capture this crucial fact explicitly. Thus the input to each equation is the _PhysicalObject_ and the output is the _PhysicalObject_, with the appropriate property, e.g., _force_, updated. The equations are made complex because they explicitly capture that the position, the velocity, the acceleration, etc., are all properties of the physical object, and that all of these quantities have both a value and a unit. 

One could hardly claim that the equations above are easy to read. Another approach is to capture the computational relationships in rules. Retaining the functional expression of derivation, such a representation might look like this.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/SecondLawRules.PNG)

This representation seems much easier to read than the equation-based approach. It has the disadvantage that there is redundancy between the rules. A mixed approach would allow common computations to be represented as equations and let the connection of the various quantities to the mass be captured in the rules. Such an approach might look like this.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/SecondLawMixed.PNG)

The use of a functional notation for derivatives is not necessary and is arguably not the best approach because it models the mathematical representation of the relationships of the domain rather than capturing the foundational concepts of the domain directly. Derivation might be modeled declaratively in the manner shown below.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/DeclarativeDerivative.PNG)

This representation eliminates the need for an equation-based representation of derivative, but captures all information necessary to create the necessary derivatives in the computational sub-graphs. It is unclear if order of the derivative is necessary. OWL only supports binary relationships, and the model above assumes that _derivativeOf_ and _withRespectTo_ are functional properties in order to give an unambiguous pairing of the property values. It is assumed that we only need to explicitly represent at most one derivative relationship between a concept and some other concept. To allow representation of more, e.g., _Position_ has derivative _Velocity_ and _Position_ has derivative _Acceleration_, a mediating additional concept would need to be added, making the model more complex. Such a model is shown below.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.1Ontology/MediatingDerivative.PNG)

# Task 2: Extraction from text

Our work in this task focused on two key aspects in the first month: (1) extracting scientific equations from text and (2) extracting scientific concepts from text and the relationships between them. 

1. Extracting equations from text: We identified two possible approaches to extract the raw equation from text. The first approach will use a  BiLSTM-CRF based sequence tagging architecture to tag equations in a given sentence. The approach will be akin to tagging named entities in a sentence, with the "entity" type in question being an equation. We have identified the state-of-the-art named entity recognition system to be used for task [1]. This approach will be heavily dependent on the ability to acquire or generate a large, good quality training dataset. Our second approach is a risk averse heuristic rules-based algorithm to identify the start and end of an equation in a sentence or a paragraph. This algorithm will consist of several heuristic rules such as length of each token, presence of mathematical symbols or special characters, sequence of short length tokens etc. We are in the process of constructing a suitable training dataset for BiLSTM-CRF approach and will pivot to the heuristic rules-based algorithm if we fail to acquire/construct an appropriate training dataset.

1. Extracting concepts and relations: To identify relations such as dependence, causality etc. between different scientific concepts mentioned in text, the first step would be identifying relevant concepts in a given sentence. Tagging scientific concepts is also similar to tagging named entities in text. We are developing a custom named entity recognition (NER) system using the same state-of-the-art system mentioned in (1). We have identified an approach and have started work on (semi)-automatically generating a training dataset for this NER. Training data will be generated automatically by tagging sentences using a pre-defined dictionary of scientific concepts. This dictionary will be manually constructed by extracting a list of scientific concepts from sources such as Wikipedia, [Wikidata](http://tinyurl.com/ya9w4v6v) (click the "Play" button to execute the query and see example physical quantities on this page) and [NASA’s Hypersonic Aerodynamics Index](https://www.grc.nasa.gov/WWW/BGH/shorth.html). Apache’s UIMA ConceptMapper will be configured to tag the sentences with this dictionary of scientific concepts. Sentences extracted from pages on NASA's Hypersonic Aerodynamics Index and Wikipedia will be tagged and used as part of the training data. 


[1]  Akbik, A., Blythe, D., & Vollgraf, R. (2018). Contextual string embeddings for sequence labeling. In Proceedings of the 27th International Conference on Computational Linguistics (pp. 1638-1649) [http://www.aclweb.org/anthology/C18-1139](http://www.aclweb.org/anthology/C18-1139).

# Task 3: Extraction from code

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

# Task 4: Knowledge capture in K-CHAIN

## Introduction

In this work, K-CHAIN stands for Knowledge-Consistent Hybrid Artificial Intelligence Networks. K-CHAIN is a Bayesian framework that can represent disparate scientific knowledge to provide a physics-aware and causality-consistent model of complex systems. 

The proposed approach to create the K-CHAIN computational model from semantic models is shown in the following figure:
![K-CHAIN construction overview](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/KG-KCHAIN.png)

The list of high-level steps in K-CHAIN model construction are:
1. Translation: Translate (structured) semantic model from SADL to (structured) Python TensorFlow code for the computational graph
2. Graph creation: Execute the code and use inherent TensorFlow capability to create and then save a language-neutral Graph model
3. Graph orchestration: Use the Graph model in TensorFlow session to demonstrate code execution using internal TensorFlow compiler

Note that the Step 1 (Translation) and Step 3 (Graph Orchestration) are new capability that will be created by the team and we will leverage existing open-source capability from Python and TensorFlow to enable the end-to-end functionality.

## Key Challenges, Demonstrable Capabilities, Current Status, and Execution Plan

1. _Given an extracted exact relationship in semantic model, create a computational instantiation of the relation_

    A computational instantiation as a computational graph is to be created for any available exact relationship in the semantic model. Currently the code has been manually created to demonstrate the principle, however, we will create translators to obtain these codes automatically from semantic models. In "constructing computational graph in a TensorFlow session" of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb), we show how a computational graph is created and visualized (see example 1 and example 3). Figure from example 1 is shown here:

![Computational Graph](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/example_1.png)

2. _Given an extracted inexact relationship in semantic model, create a computational instantiation of the relation_

    Inexact relationships are possible to be encountered in documentation and in literature in many different ways. For example: _The amount of thrust produced by the rocket **depends** on the mass flow rate through the engine_, _position is time-**varying**_, _nozzle design parameters **affect** exit velocity of the exhaust gas_, etc. In the absence of any structure of relationship, we assume that the relationship can be captured by a neural network (universal approximator) or by a Gaussian process (nonparametric approximator) with suitable priors on the hyper-parameters and parameters. As data becomes available either during curation or in inference, we can update the priors to obtain posterior distributions over those parameters. Same approach is applicable when structure is known but parameters are not.
    
    See example 4 in "constructing computational graph in a TensorFlow session" of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb). Here an inexact relationship is captured by a neural network. This code was manually created to demonstrate the principle, however, we will create translators to obtain these codes automatically from semantic models. Moreover, we will also demonstrate that any refinement of knowledge graph as more knowledge becomes available will seamlessly update the modular computational graph. An example of knowledge refinement is when graph in example 4 is changed to that in example 3. 

3. _Adding derivatives and Jacobians to K-CHAIN_

    Derivatives are commonly encountered in scientific domain knowledge. In the base ontology, the ScientificConcept of Derivative can be captured as shown in [Task 1](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Task-1:-Establish-base-domain-ontology). We plan to leverage recent advances in automatic differentiation over computational graphs to encode derivatives in graph models. In "constructing computational graph with symbolic derivative in a TensorFlow session" part of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb), we show a few examples (see example 2, 3, and 4). We also provide an approach to translate the Derivative ScientificConcept from SADL to our TensorFlow code.

4. _Identify appropriate structure of the TensorFlow representation for an inexact relation_
     
    In the above examples, the network structure used to capture an inexact or incomplete knowledge was hard-coded. However, we need to identify the appropriate model structure to capture the (potentially complex) relationship between input and output. We will explore the following approaches in this project for learning the model structure:  
    
     * Grid search over hyper-parameters including structure  
     * Bayesian optimization over hyper-parameters including structure  
     * Reinforcement learning to obtain optimal network structure in a given environment (i.e. data set during inference)  
 
5. _Given an identified module of unparseable code, using dynamic simulation, create surrogate models to represent the relationship_
    
    We have not implemented this functionality yet. However, our approach to address this challenge is as follows:

    * Treat a parseable module as unparseable to enable validation.
    * Assume range of each input is available (see 6 for details)
    * Use Bayesian optimization with Gaussian process as surrogate model and exploration-based acquisition function to efficiently explore and learn the response surface.
    * Maintain reference to code as well as surrogate model during inference. If uncertainty in response surface of surrogate model is high, then add more dynamic simulations of code in those regions of input space.    

6. _Identifying the range of inputs for unparseable code module_
    
    It can be difficult to identify useful and practical range of inputs for code modules, which will be relevant in inference stage. We propose to address this challenge in one or all of the following ways:
    * From semantics of the input to constrain the feasible values (e.g. mass of PhysicalObject is positive)
    * By probing the code to see if it fails outside of some feasible range
    * Assume some range initially and expand the range if needed in TA2 queries

7. _Given K-CHAIN representation show one step of guided curation_
    
    We postulate that the generative model enables hypothesis generation and curiosity in the AI to actively seek information and human interaction, which further reduces its uncertainty in the curated knowledge. In order to demonstrate guided-curation of knowledge, any inexact or incomplete knowledge is to be converted to model uncertainty in this Bayesian formulation. Here, model uncertainty for captured relations will be low for exact equations and will be higher for data-driven models, which are accommodating incomplete knowledge. For e.g., in Example 4 in [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb) the incomplete knowledge _"position is time-varying"_ is captured via a neural network with random parameters, hence the outcome will have higher uncertainty compared to a model in Example 3 with known structure and parameters.This uncertainty over model sub-graphs will be leveraged to guide curation. It will be interesting and challenging to identify reducible v/s irreducible uncertainty in order to guide further curation needs. When our ANSWER (TA1) and other TA2 systems will interact, the need for knowledge curation can also be governed by frequency of TA2 queries that are not successfully or satisfactorily answered by ANSWER framework.

# Task 5: Controlled-English bi-directional interface
The Semantic Application Design Language (SADL) is both a controlled-English grammar for expressing semantic models plus rules, queries, equations, and test and debug information, and an Integrated Development Environment (IDE) for authoring, exercising, and maintaining such models. The ANSWER program will require expanded expressivity in SADL. During our exploration of representational needs (under Task 1), we encountered the need to for equations and external equations to return multiple values and for equations to have a more expressive body with an explicit return statement and a where clause. The former is needed to represent probabilistic model sub-graphs which may return multiple values. This capability has been implemented in SADL with a small grammar extension. This notional _External_ equation to take the derivative is an example of multiple return values, where both a value and a unit are returned.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.5EnglishBi-directionalInterface/Derivative.PNG)

Another SADL language extension deemed highly relevant to the task at hand is the introduction of a _return_ and _where_ clause into the equation body grammar. The _return_ clause is necessary to explicitly identify what to return. The _where_ clause is useful in two ways. First, it allows readability of a representation through modularity. A basic equation can capture, in as simple form as possible, the underlying physics while intermediate variables can be used and defined in the _where_ clause. For example, the equation below represents Newtons Second Law with the fact that the mass and velocity constituting the momentum must be of the same physical object.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.5EnglishBi-directionalInterface/ExpandedEquationBody.PNG)

The other use of “where” in an equation is to capture assumptions. For example, Newtons Second Law for constant mass may be expressed as follows, where the assumption is made explicit in line 39.

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.5EnglishBi-directionalInterface/ConstantMassAssumption.PNG)

Looking forward, two additional useful SADL enhancements have been identified. First, while SADL has included an initial prototype of an OWL to SADL import capability, it is not sufficiently robust to support the complexities of the OWL ontologies likely to be relevant to ANSWER. Therefore, this import capability will need some enhancement. It is also possible that some tools for extraction of scientific knowledge may generate OWL directly, and it would may be useful to express the extracted knowledge in controlled English for ease in understanding and to assist curation.

Perhaps a more pressing need for SADL language extension, which has been identified as important for some time, is a query language for OWL axioms--property restrictions, equivalent classes, enumerations, etc. SADL makes the declarative expression of such axioms fairly simple, but the way that these expressions are represented in graph patterns in OWL can make their retrieval using SPARQL quite complex and nearly impossible for the naive user. Therefore the extension of the SADL query language, which currently covers a subset of SPARQL, to allow easy querying of class axioms is considered important for knowledge graph transparency. These SADL query language extensions would, like the current query language, translate to SPARQL for execution by any SPARQL query engine.
