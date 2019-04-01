The M5 report is focused on demonstration of the capabilities extensively described in the [M3 Report](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/DARPA-ASKE-ANSWER-M3-Report.pdf) and on a few selective concepts that are new in M5. Our work continues to use the [NASA's Guide to Hypersonics Web site](https://www.grc.nasa.gov/www/BGH/index.html) as the source of code and text on which to do extraction.

## Demonstrations
The following scripted demonstrations are available and alternative inputs can be substituted as desired. Common instructions for accessing the demonstration environment in the Amazon Cloud or on a local machine are [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Accessing-the-GE-ASKE-Demonstration-Environment-on-AWS).
1. [Standalone demonstration of extraction of scientific concepts and equations from text.](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-from-Text-Demo-Instructions)
2. [Standalone demonstration of building and evaluation physics-based and data-driven models in the K-CHAIN computational graph](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Demonstration-of-K%E2%80%90CHAIN).
3. [Integrated demonstration of extraction of concepts and equations from code and text in the context of the ANSWER Knowledge Extraction platform](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/ExtractionUsingASNWER.pdf). 
4. [Exploration of semantic models of the basic scientific concepts, of the hypersonics domain, and of the code from which extraction occurs](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/SemanticExplorations.pdf).

## Documentation
In addition to the exhaustive documentation contained in the [M3 Report](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Milestone-M3,-February-1,-2019), the following documentation is provided.
1. [Overall architecture and components of the ANSWER Knowledge Extraction platform](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/ANSWER-System-Architecture).
2. [Extraction of scientific knowledge from code](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-of-Scientific-Knowledge-from-Code).
3. Text extraction documentation.
4. [K-CHAIN code documentation](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/kchain/doc/build/latex/K-CHAIN.pdf) (see [Demo](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Demonstration-of-K%E2%80%90CHAIN) for other details).
5. [Ontological challenge: using knowledge graph patterns to capture constraints and assumptions about equations and data and to relate the two](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/Ontology/UsingGraphPatternToAugmentIntegrationOfModelsIntoSemanticFrameworkV2.pdf).

## Next Steps
The ANSWER Knowledge Extraction platform is a proof-of-concept. With respect to ideal vision of the DARPA ASKE program, the current solution is incomplete in a number of ways. Important next steps to move towards the vision include the following:
1. We have designed a mechanism to capture essential information about the semantic types and relationships of the inputs and outputs to a scientific model, and to allow collaborative interaction with the user to supply missing information and to receive user corrections. However, we have not completed the integration of text extraction, code extraction, and mixed-initiative interactions necessary for a smooth development of a complete semantic representation of a model's inputs and constraints/assumptions.
2. More reasoning over extracted code models is needed to identify exactly what code is potentially interesting from a scientific knowledge perspective. The mixed initiative will also be expanded to allow the user to select code snippets to be converted to computational graph models.
3. Integration of the external sources, e.g., DBPedia, Wikidata, etc., with the locally extracted information is not complete. The concept of locality in extraction from text has been identified and validated to some extent but not completely implemented.