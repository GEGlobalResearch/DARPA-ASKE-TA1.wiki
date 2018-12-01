## Introduction

In this work, K-CHAIN stands for Knowledge-Consistent Hybrid Artificial Intelligence Networks. K-CHAIN is a Bayesian framework that can represent disparate scientific knowledge to provide a physics-aware and causality-consistent model of complex systems. 

The proposed approach to create the K-CHAIN computational model from semantic models is shown in the following figure:
![K-CHAIN construction overview](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/KG-KCHAIN.png)

The list of high-level steps in K-CHAIN model construction are:
1. Translation: Translate (structured) semantic model from SADL to (structured) Python TensorFlow code for the computational graph
2. Graph creation: Execute the code and use inherent TensorFlow capability to create and then save a language-neutral Graph model
3. Graph orchestration: Use the Graph model in TensorFlow session to demonstrate code execution using internal TensorFlow compiler

Note that the Step 1 (Translation) and Step 3 (Graph Orchestration) are new capability that will be created by the team and we will leverage existing open-source capability from Python and TensorFlow to enable the end-to-end functionality.

## Key Challenges, Demonstrable Capabilities, Current Status, and Execution Plan

1. _Given an extracted exact relationship in semantic model, create a computational instantiation of the relation_

    A computational instantiation as a computational graph is to be created for any available exact relationship in the semantic model. Currently the code has been manually created to demonstrate the principle, however, we will create translators to obtain these codes automatically from semantic models. In "constructing computational graph in a TensorFlow session" of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb), we show how a computational graph is created and visualized (see example 1 and example 3). Figure from example 1 is shown here:

![Computational Graph](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/example_1.png)

2. _Given an extracted inexact relationship in semantic model, create a computational instantiation of the relation_

    Inexact relationships are possible to be encountered in documentation and in literature in many different ways. For example: _The amount of thrust produced by the rocket **depends** on the mass flow rate through the engine_, _position is time-**varying**_, _nozzle design parameters **affect** exit velocity of the exhaust gas_, etc. In the absence of any structure of relationship, we assume that the relationship can be captured by a neural network (universal approximator) or by a Gaussian process (nonparametric approximator) with suitable priors on the hyper-parameters and parameters. As data becomes available either during curation or in inference, we can update the priors to obtain posterior distributions over those parameters. Same approach is applicable when structure is known but parameters are not.
    
    See example 4 in "constructing computational graph in a TensorFlow session" of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb). Here an inexact relationship is captured by a neural network. This code was manually created to demonstrate the principle, however, we will create translators to obtain these codes automatically from semantic models. Moreover, we will also demonstrate that any refinement of knowledge graph as more knowledge becomes available will seamlessly update the modular computational graph. An example of knowledge refinement is when graph in example 4 is changed to that in example 3. 

3. _Adding derivatives and Jacobians to K-CHAIN_

    Derivatives are commonly encountered in scientific domain knowledge. In the base ontology, the ScientificConcept of Derivative can be captured as shown in [Task 1](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Task-1:-Establish-base-domain-ontology). We plan to leverage recent advances in automatic differentiation over computational graphs to encode derivatives in graph models. In "constructing computational graph with symbolic derivative in a TensorFlow session" part of [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb), we show a few examples (see example 2, 3, and 4). We also provide an approach to translate the Derivative ScientificConcept from SADL to our TensorFlow code.

4. _Identify appropriate structure of the TensorFlow representation for an inexact relation_
     
    In the above examples, the network structure used to capture an inexact or incomplete knowledge was hard-coded. However, we need to identify the appropriate model structure to capture the (potentially complex) relationship between input and output. We will explore the following approaches in this project for learning the model structure:  
    
     * Grid search over hyper-parameters including structure  
     * Bayesian optimization over hyper-parameters including structure  
     * Reinforcement learning to obtain optimal network structure in a given environment (i.e. data set during inference)  
 
5. _Given an identified module of unparseable code, using dynamic simulation, create surrogate models to represent the relationship_
    
    We have not implemented this functionality yet. However, our approach to address this challenge is as follows:

    * Treat a parseable module as unparseable to enable validation.
    * Assume range of each input is available (see 6 for details)
    * Use Bayesian optimization with Gaussian process as surrogate model and exploration-based acquisition function to efficiently explore and learn the response surface.
    * Maintain reference to code as well as surrogate model during inference. If uncertainty in response surface of surrogate model is high, then add more dynamic simulations of code in those regions of input space.    

6. _Identifying the range of inputs for unparseable code module_
    
    It can be difficult to identify useful and practical range of inputs for code modules, which will be relevant in inference stage. We propose to address this challenge in one or all of the following ways:
    * From semantics of the input to constrain the feasible values (e.g. mass of PhysicalObject is positive)
    * By probing the code to see if it fails outside of some feasible range
    * Assume some range initially and expand the range if needed in TA2 queries

7. _Given K-CHAIN representation show one step of guided curation_
    
    We postulate that the generative model enables hypothesis generation and curiosity in the AI to actively seek information and human interaction, which further reduces its uncertainty in the curated knowledge. In order to demonstrate guided-curation of knowledge, any inexact or incomplete knowledge is to be converted to model uncertainty in this Bayesian formulation. Here, model uncertainty for captured relations will be low for exact equations and will be higher for data-driven models, which are accommodating incomplete knowledge. For e.g., in Example 4 in [Creating Knowledge-Consistent Graph Models Jupyter Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase1/Task1.4KnowledgeCapture/Creating%20Knowledge-Consistent%20Graph%20Models.ipynb) the incomplete knowledge _"position is time-varying"_ is captured via a neural network with random parameters, hence the outcome will have higher uncertainty compared to a model in Example 3 with known structure and parameters.This uncertainty over model sub-graphs will be leveraged to guide curation. It will be interesting and challenging to identify reducible v/s irreducible uncertainty in order to guide further curation needs. When our ANSWER (TA1) and other TA2 systems will interact, the need for knowledge curation can also be governed by frequency of TA2 queries that are not successfully or satisfactorily answered by ANSWER framework.