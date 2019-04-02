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
The text2triples module extracts the equation context in the form of equation arguments and return variables. It also maps the arguments and variables to existing concepts in text and external sources such as Wikidata. The current implementation includes heuristic rules to associate equation arguments (_T_) and variables (_a^2_) with concepts (_temperature_, _speed of sound_). Heuristics includes rules such as the token that appears right after a scientific concept in the neighborhood of a equation (+/- _k_ lines around the equation) is likely to represent the concept in a equation. This can be confirmed by the token's presence in the equation.

Consider the following sentence from the Speed of Sound webpage on NASA's hypersonic index: 
> An analysis based on conservation of mass and momentum shows that the square of the `speed of sound` a^2 is equal to the the gas constant R times the `temperature` T times the ratio of specific heats gamma
> a^2 = R * T * gamma
> Notice that the temperature must be specified on an absolute scale (Kelvin or Rankine).

Scientific concepts extracted by the sequence tagging model - speed of sound and temperature are followed by tokens a^2 and T. These tokens appear in the equation that follows the sentence, thus allowing the rule to infer that a^2 is speed of sound and T is temperature. The mapping between variables and concepts provides the necessary context for the equation. This context is not only useful in interpreting the equation, but is also useful in augmenting additional knowledge to the scientific model extracted from code. As demonstrated in **locality search**, the code model can use this information to inquire and get additional context about variables that appear in code, with little or no information. 

### Wikidata Alignment
The text2triples module aligns the extracted scientific concepts with existing entities in Wikidata, thus providing additional context to the extracted knowledge. Wikidata currently consists of about [55,705,228 items](https://www.wikidata.org/wiki/Wikidata:Statistics). Since our current focus is in the scientific domain, we narrow our initial search space by considering only those entities (or items) that are a subclass of or instance of the Wikidata [Physical Quantity](https://www.wikidata.org/wiki/Q107715). The following SPARQL query was used to generate our search space.  

***
`select distinct ?x ?label where {  
?subclass <http://www.wikidata.org/prop/direct/P279>* <http://www.wikidata.org/entity/Q107715> .   
?x <http://www.wikidata.org/prop/direct/P31> ?subclass .  
?x rdfs:label ?label .  
FILTER (lang(?label) = 'en') .  
}` 
***

We loaded Wikidata URIs (e.g. https://www.wikidata.org/entity/Q11423) along with their respective English labels (e.g. mass) for all entities under Physical Quantity in [Elasticsearch](https://www.elastic.co/). Elasticsearch is a fast text search engine built on top of Lucene and provides REST APIs to execute search queries. Entity disambiguation in the narrower scientific domain is less of a challenge, thus allowing us to directly leverage Elasticsearch's text matching algorithms over more robust and complicated named entity disambiguation and linking approaches. Elasticsearch's [match query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query.html#query-dsl-match-query) provides promising initial results for a Phase 1 demonstration. The alignment between the extracted scientific concepts and Wikidata can be viewed in the text extraction demo by clicking on the highlighted concept.

![Alignment between extracted concept and Wikidata entity](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/mass-wikidata-mapping.PNG)

Current incorrect links are a result of either due to the absence of the entity in the search space, absence from Wikidata or lack of context. Phase 2 approach will focus on overcoming these challenges.

### Generating Triples

### Locality Search

### Viz on the demo page


### Next Steps
Relationship extraction.