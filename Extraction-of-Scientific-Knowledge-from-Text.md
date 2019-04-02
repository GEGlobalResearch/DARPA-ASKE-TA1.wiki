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

Scientific concepts extracted by the sequence tagging model - speed of sound and temperature are followed by tokens a^2 and T. These tokens appear in the equation that follows the sentence, thus allowing the rule to infer that a^2 is speed of sound and T is temperature. The mapping between variables and concepts provides the necessary context for the equation. This context is not only useful in interpreting the equation, but is also useful in augmenting additional knowledge to the scientific model extracted from code. As demonstrated in **[locality search](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-of-Scientific-Knowledge-from-Text/_edit#locality-search)**, the code model can use this information to inquire and get additional context about variables that appear in code, with little or no information. 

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
Knowledge extracted from text is represented using the appropriate concepts and properties from [SADL implicit model](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/Ontology/M5/ImplicitModel/SadlImplicitModel.sadl). Extracted equations are represented as instances of the **`ExternalEquation`** class. The extracted textual equation is converted into executable python code with the help of a text to python service. Instances of the **`Script`** class are used to link the equation instance with both the textual and python expressions of the extracted equation. Instances of the **`DataDescriptor`** class are used to link the equations with its associated variables. Example of some of the triples in N-triples serialization can be seen below.

***

_:eq_140562140531784 &lt; http://www.w3.org/1999/02/22-rdf-syntax-ns#type > &lt;http://sadl.org/sadlimplicitmodel#ExternalEquation > .  

***

_:eq_140562140531784 &lt; http://sadl.org/sadlimplicitmodel#expression > _:script_text_140562140531784 .  
_:script_text_140562140531784 &lt; http://www.w3.org/1999/02/22-rdf-syntax-ns#type > &lt; http://sadl.org/sadlimplicitmodel#Script > .  
_:script_text_140562140531784 &lt; http://sadl.org/sadlimplicitmodel#language > &lt; http://sadl.org/sadlimplicitmodel#Text > .  
_:script_text_140562140531784 &lt; http://sadl.org/sadlimplicitmodel#script > "a^2 = R * T * gamma" .  

***

_:eq_140562140531784 <http://sadl.org/sadlimplicitmodel#expression> _:script_python_140562140531784 .  
_:script_python_140562140531784 &lt; http://sadl.org/sadlimplicitmodel#language > &lt; http://sadl.org/sadlimplicitmodel#Python > .  
_:script_python_140562140531784 &lt; http://sadl.org/sadlimplicitmodel#script > "a = tf.math.pow( R * T * gamma, 1/2)" .  

***


The triples for the extracted concepts are enriched once its alignment with Wikidata is established. The Wikidata URI is used to pull in additional triples. Namely, the Wikidata entity's label, it's type, parent class and Wikidata property is included in the generated triples. Example triples generated by the text2triples service for the Speed of Sound webpage can be found [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/ModelsFromText/models-from-text-sadl-model/triples/triples_speed_of_sound.nt). 

### Locality Search
Certain information is valid only in the correct context. This is especially true in the context of scientific knowledge represented in code and text. The variable _T_ might mean temperature in one context whereas it could represent Torque in a completely different context. Hence the knowledge extracted from text is represented in it's own contextual sub-graph instead of merging it in one global graph. For instance, all knowledge extracted from the Speed of Sound webpage is stored under a _local graph_ `http://kdl.ge.com/darpa/aske/speedofsound`. This allows the Speed of Sound code model to make contextual queries against this graph. Example of such queries include information about certain variables that may appear in code with little or no context.

The equationVariableContext under the text2triples service provides this functionality. As shown below, the code model can query for a variable context by providing the local sub-graph URI and the variable string it wishes to learn more about.

![Equation Variable Context Request](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/equationVariableContextRequest.PNG)

The equationVariableContext service provides context in the form of all matching variables and whenever possible, their associated concepts with Wikidata alignment and the equations in which the variables appear. The Mixed Initiative mode will allow the code model to work collaboratively with the human to select the right context.

![Equation Variable Context Response](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/equationVariableContextResponse.PNG)

Unfortunately due to version issues between the Virtuoso triple store on the AWS instance and GE infrastructure, results on the demo instance are partial and do not include equationString as part of the response.

### Understanding the Equation Visualizations
The text extraction demo webpage generates a simplified visualization from the triples generated for the extracted equation. The following figure shows the visualization generated from the sample text provided in the text extraction demo instructions.
![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/EquationViz1.PNG)

The blue square node represents the equation instance. It is connected to all its arguments via the **`hasArgument`** edge. The return variable (_a^2_) is connected to the equation via the **`hasReturnVar`** edge, whereas the **`expression`** edge provides the actual expression. Wherever possible, the arguments and variables are linked to their Wikidata entities via the **`hasType`** edge. (_Qxxxxx represents the id for a Wikidata entity and can be used to lookup the entity on Wikidata_).

### Model Comparisons

![](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/EquationViz2.PNG)

Multiple equations are visualized whenever present, like in the case of the Speed of Sound webpage. The visualization is able to quickly convey the **similarity between the equations** (i.e. the scientific model) in terms of shared arguments and return variables. Similarity can be observed not only at the string level (e.g. T, gamma) but also at the semantic level (Q124003). For example, while in this case, the shared argument T is linked to the same Wikidata entity for both equations, whenever the context would be different, two outgoing **`hasType`** edges would be present to indicate the difference at the semantic level.

### Next Steps
Phase 2 would include both making the existing functionalities robust as well as introducing new ones. In terms of new functionalities, our focus would be learning to extract relations between different scientific concepts such as depends and causes. We would also focus on improving the performance of the sequence tagging model, alignment with Wikidata and a comprehensive implementation of locality search.