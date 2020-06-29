This repository contains code, models, data, documentation, and reports related to the GE ASKE System, which was developed in support of DARPA ASKE TA1. It includes the following.
# Code
Code may be found in the following locations.
1. The source code for the Eclipse plugins implementing the Dialog grammar and IDE as extensions to SADL are found in and under [com.ge.research.sadl.darpa.aske.dialog.parent](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/com.ge.research.sadl.darpa.aske.dialog.parent). This is an Eclipse and a Maven parent project with a number of plugin projects underneath it. It can be built using Maven (mvn clean install) to build jars, run tests, and create an Eclipse update site for Dialog.
2. The source code for the K-CHAIN computation graph service is found in and under [kchain](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/kchain)
3. The source code for text extraction service is found in and under [ModelsFromText](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/ModelsFromText)
4. The source code for the Java2Python service comes from the github.com project [java2python](https://github.com/natural/java2python).  

# Models
Ontologies developed and/or used in ANSWER are found in [Ontology](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/Ontology). These models are best seen in the SADL IDE or the GE ASKE System. They include:
1. The M5 domain models in folder [M5](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/Ontology/M5) including 
  - M5/ScientificConcepts2.sadl
  - M5/SpeedOfSound.sadl
2. The code extraction meta-model in M5/ExtractredModels/CodeExtractionModel.sadl
3. The SADL implicit model that is included implicitly in all .sadl files, M5/ImplicitModel/SadlImplicitModel.sadl
4. The Wind Turbine Design domain model in folder [WindTurbineSim](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/Ontology/WindTurbineSim).

# Data
1. Java source code and text documents taken from the NASA Hypersonics Web site can be found in [JavaCodeAndTextFiles](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/JavaCodeAndTextFiles).
2. Java source code for Wind Turbine Design, the generalization use case, can be found in the github.com project [Wind-Turbin-Sim](https://github.com/Cvarier/Wind-Turbine-Sim). The slightly modified code used for the code extraction may be found in folder [WindTurbineSim/ExtractedModels/Sources](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/Ontology/WindTurbineSim/ExtractedModels/Sources).

# Documentation
The point of entry into the ANSWER documentation is the repository [Wiki](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki). Links from this Wiki provide easy access to other documentation that is contained in Wiki pages, PDF files, and images stored in the repository.