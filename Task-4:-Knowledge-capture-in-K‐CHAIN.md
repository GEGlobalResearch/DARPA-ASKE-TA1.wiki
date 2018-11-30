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

    See example 1 and 3

2. _Given an extracted inexact relationship in semantic model, create a computational instantiation of the relation_

    See example 4

3. _Adding derivatives and Jacobians to K-CHAIN_

    See example 2, 3, and 4

4. _Identify appropriate structure of the TensorFlow representation for an inexact relation_
     
    In the above examples, the network structure used to capture an inexact or incomplete knowledge was hard-coded. However, we need to identify the appropriate model structure to capture the (potentially complex) relationship between input and output. We will explore the following approaches in this project for learning the model structure:  
    
     * Grid search  
     * Bayesian optimization over hyper-parameters including structure  
     * Reinforcement learning to obtain optimal network structure in a given environment (i.e. data set during inference)  
 
5. _Given an identified module of unparseable code, using dynamic simulation, create surrogate models to represent the relationship_
    * Treat a parseable module as unparseable.
    * Assume range of each input is available
    * Use Bayesian optimization with Gaussian process for surrogate model and exploration acquisition function to efficiently explore the response surface.  

6. _Identifying the range of inputs for unparseable code module_
    * From semantics of the input to constrain the feasible values
    * By probing the code to see if it fails outside of some feasible range
    * Assume and expand range if needed in TA2 queries

7. _Given K-CHAIN representation show one step of guided curation_
    * Feedback from frequent TA2 query
    * Model uncertainty for captured relations
    * Reducible vs irreducible uncertainty to guide further curation needs
