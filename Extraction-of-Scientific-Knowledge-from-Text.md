Scientific knowledge extracted from code **can be augmented** with the **knowledge extracted from associated text**. This text can be in the form of _comments in codes_, _documentation_, _papers_, [_web-pages describing concepts present in code_](https://www.grc.nasa.gov/www/BGH/sound.html) etc.

In Phase 1 of the program, as part of the ANSWER system, we have developed a generic [_text2triples_](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/tree/master/ModelsFromText) module to augment knowledge extracted from code with the knowledge in text. The text2triples module currently supports the following capabilities:

* Extraction of scientific concepts from text
* Extraction of scientific equations from text
* Extraction of arguments and return types for equations
* Extraction of context associated with equations
* Conversion of equations to executable python code
* Aligning extracted concepts and equation variables with entities in [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)


### Extraction of scientific concepts and equations from text
The text2triples module treats the problem of identifying scientific concepts and equations in text 
as a sequence tagging task. Sequence tagging, in natural language processing (NLP), involves tasks 
such as assigning a grammatical tag to each word (part of speech tagging), grouping words into 
phrases (chunking) and assigning an entity type to a group of words (named entity recognition). The details of the training and development of a custom sequence tagging model for concept and equation extraction can be found in section 3.4 of the [Milestone M3 report](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/DARPA-ASKE-ANSWER-M3-Report.pdf).

### Extracting context associated with the equation
The text2triples module extracts the equation context in the form of equation arguments, return variable and mapping the arguments and variables to existing concepts in text and external sources such as Wikidata. The current implementation includes heuristic rules to associate equation arguments (_T_) and variables (_a^2_) with concepts (_temperature_, _speed of sound_). 

### Generating Triples

### Next Steps
Relationship extraction.