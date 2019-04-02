Scientific knowledge extracted from code **can be augmented** with the **knowledge extracted from associated text**. This text can be in the form of _comments in codes_, _documentation_, _papers_, [_web-pages describing concepts present in code_](https://www.grc.nasa.gov/www/BGH/sound.html) etc.

In Phase 1 of the program, as part of the ANSWER system, we have developed a generic [_text2triples_](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/ModelsFromText) module to augment knowledge extracted from code with the knowledge in text. text2triples currently supports the following capabilites:

* Extraction of scientific concepts from text
* Extraction of scientific equations from text
* Extraction of arguments and return types for equations
* Extraction of context associated with equations
* Conversion of equations to executable python code
* Aligning extracted concepts and equation variables with entities in [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)


### Extraction of scientific concepts and equations from text
Hello another world.


What's missing: Relationship extraction.