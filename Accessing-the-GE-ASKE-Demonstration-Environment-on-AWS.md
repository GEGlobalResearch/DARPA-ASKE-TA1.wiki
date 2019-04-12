# Accessing ANSWER via AWS
**Note: Access to the AWS machine is only available to DARPA and their affiliated evaluators and only during Phase 1 evaluation.**
1. Download and install the X2Go client for your target machine from [https://wiki.x2go.org/doku.php](https://wiki.x2go.org/doku.php)
2. Create a new session with host **50.17.172.89**, Login **darpauser**, and Session type set to **XFCE**
3. In the resulting session box click the name or “New session” if you kept the default session name.

![X2Go New Session](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/X2Go1.png)

4. In dialog box that appears enter the password (provided separately by email to PM)

![X2Go Login Window](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/X2Go2.png) 

5. Choose the default configuration if asked
6. Note that the services are all on localhost with the following ports: the K-CHAIN services on port 12345, the Text-to-Triples services on port 4200, the Java-to-Python services on port 19092, and the Text-to-Python services on port 5002. These services should start automatically.
7. Run the various demonstrations as described in the [detailed scripts](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Milestone-M5,-April-1,-2019#demonstrations)
8. To close the connection and end the session, click on the shutdown icon in the lower right of X2Go client window (not the session window)  

![X2Go Shutdown](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/X2Go3.png)	

# Setting Up a Demonstration Environment on a Local Machine

1. Clone this repository on your local machine
2. If not already available, download Java Version 8 and install on the machine
3. Download Eclipse DSL Tools Version 2018-12 (4.10.0)
4. Download the SADL feature ZIP file from [https://github.com/crapo/sadlos2/releases/tag/Answer1](https://github.com/crapo/sadlos2/releases/tag/Answer1)
5. Install the feature
6. Download the Dialog feature ZIP file from [https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/releases/tag/TA1-2019-04-01](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/releases/tag/TA1-2019-04-01)
7. Install the feature
8. Run Eclipse and set the workspace to this repository, Ontology folder
9. In Eclipse, go to File -> Import... -> General -> Existing Projects into Workspace, Select root directory, Browse to the Ontology folder (which was set as workspace), and select M5 to import.
10. If not already available, download Anaconda for Python 3.6 (Development work has used Python 3.6.7)
11. Install or verify that these packages are present: tensorflow 1.13 (for modeling and inference), numpy (for computation), pandas (for data handling), matplotlib (for some debug plots), os (for file I/O), json (for serialization and data representation), importlib (for importing and reloading modules), connexion (for REST service setup), and requests (for interacting with REST service). Install dependencies of these packages as well.

K-CHAIN Demonstrations are available at _Notebooks/Demo for KCHAIN Services.ipynb_.

**Instructions for setting up Text Extraction services and demo locally:**
1. Install [Anaconda](https://www.anaconda.com/).
1. Create a new conda environment `conda env create -f path/to/environment.yml`
1. The environment file is located under `DARPA-ASKE-TA1/ModelsFromText/conda-env/aske-ta1-text-env.yml`.
1. Install [Virtuoso](http://vos.openlinksw.com/owiki/wiki/VOS) and import Speed of Sound triples located at `DARPA-ASKE-TA1/ModelsFromText/models-from-text-sadl-model/triples/triples_speed_of_sound.nt` in this named graph `http://kdl.ge.com/darpa/aske/speedofsound`.
1. Install Elasticsearch and import the data in `DARPA-ASKE-TA1/ModelsFromText/wikidata-for-elasticsearch/all-terms-wikidata.json` into index called `wikidata`.
1. Copy the resources folder from the AWS instance located at `/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/ModelsFromText/resources/`. The resources folder contains trained sequence tagging models which cannot be included in the git repo due size restrictions.
1. Activate the conda environment. `source activate aske-ta1` on linux or `conda activate aske-ta1` on windows.
1. To start the text2python service, navigate to `DARPA-ASKE-TA1/ModelsFromText/text-to-python-service/` and run `python app.py`.
1. To start the text2triples service, navigate to `DARPA-ASKE-TA1/ModelsFromText/text-to-triples-services/` and run `python app.py`.


