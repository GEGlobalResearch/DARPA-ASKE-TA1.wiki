_Demo Instructions_

1. Log in to the Amazon instance.

1. Navigate to `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/ModelsFromText/text-extraction-demo/` and open `index.html` in a Firefox browser.

1. The user can either enter text in the text-area box and click _Process Text in Box_ button or click on a button associated with one of the pre-populated example pages (e.g. _Speed of Sound_).

1. Text can also be copied from text files under `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/JavaCodeAndTextFiles/`.

1. Javascript client code sends the example page id or the entered text to the [_text2triples_ service](http://localhost:4200/darpa/aske/ui/) (link accessible in the AWS instance only). The backend service identifies scientific concepts and equations, links them to appropriate concepts in Wikidata, generates appropriate triples and returns the results to the client.

1. The client generates a simplified visual representation from the triples associated with the extracted equation. It also highlights all the extracted concepts and equations. Note, currently, a visualization is generated only for the extracted equations.

_Troubleshooting_
1. If the visualization is not showing up for identified equations, then please try refreshing the page and running it again.
