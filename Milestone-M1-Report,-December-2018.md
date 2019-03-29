GE Global Research is working on Augmented Bayesian Networks Integrating Semantics With Extraction and Readability (ANSWER) in DARPA AIE ASKE program. The objective is to develop and demonstrate: 1) knowledge-driven extraction of scientific models from code and texts, 2) a novel and powerful representation of the accumulated models and contextual knowledge, and 3) a controlled-English interface to the knowledge repository facilitating exploration, understanding, execution of models, inference, and explanation of execution/inference results.

This Milestone 1 report is organized around the 5 ANSWER Project Phase 1 tasks. Initial work on each of these tasks is reported below.
## Task 1: Establish base domain ontology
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

## Task 2: Extraction from text
## Task 3: Extraction from code
## Task 4: Knowledge capture in K-CHAIN
## Task 5: Controlled-English bi-directional interface