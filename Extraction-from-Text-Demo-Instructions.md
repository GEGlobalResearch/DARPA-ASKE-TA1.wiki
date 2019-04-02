
***
_Useful Links_  
  
A technical overview of the approach behind the functionalities in demo can be found [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-of-Scientific-Knowledge-from-Text). An understanding of the code/services powering the demo can be found [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Text-to-Triples-Service).

***

_Demo Instructions_

1. Log in to the Amazon instance.

1. Navigate to `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/ModelsFromText/text-extraction-demo/` and open `index.html` in a Firefox browser.

1. The user can either enter text in the text-area box and click _Process Text in Box_ button or click on a button associated with one of the pre-populated example pages (e.g. _Speed of Sound_).

1. Text can also be copied from text files under `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/JavaCodeAndTextFiles/`.

1. We recommend the user to begin by copying the following text in the text-area to get a better understanding of the capabilities: 
`An analysis based on conservation of mass and momentum shows that the square of the speed of sound a^2 is equal to the the gas constant R times the temperature T times the ratio of. specific heats gamma. The definition is a^2 = R * T * gamma.`

1. Javascript client code sends the example page id or the entered text to the [_text2triples_ service](http://localhost:4200/darpa/aske/ui/) (link accessible in the AWS instance only). The backend service identifies scientific concepts and equations, links them to appropriate concepts in Wikidata, generates appropriate triples and returns the results to the client.

1. The client generates a simplified visual representation from the triples associated with the extracted equation. It also highlights all the extracted concepts and equations. Note, currently, a visualization is generated only for the extracted equations.

1. An explanation of the generated visualization is provided [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-of-Scientific-Knowledge-from-Text#understanding-the-equation-visualizations). If you click the "Speed of Sound" button after running the sample text through the demo, you can read about how the two equations are visually compared at the string and semantic level [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Extraction-of-Scientific-Knowledge-from-Text#model-comparisons).  


***

_Troubleshooting_

* Please ensure the `Viz (show/hide)` div is expanded while submitting a new query.

* If the visualization is not showing up for identified equations, then please try refreshing the page and running it again.

* Firefox browser not opening: If multiple DARPA users have logged in at the same time, only one user can access the browser process at a time. Ensure no other user is accessing the browser.

* The demo instructions assumes the text-to-triple service is running. This can be verified by accessing its API documentation page: http://localhost:4200/darpa/aske/ui/. If the page does not load, the services can be started by following instructions:
1. Navigate to `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/ModelsFromText/text-to-triples-services/`
1. Run command `source activate aske-ta1`
1. Run command `python app.py`