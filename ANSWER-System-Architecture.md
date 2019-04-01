![ANSWER Architecture](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/ArchitectureM5.png)

This figure shows the elements of the ANSWER Knowledge Extraction system. The Phase 2 proof-of-concept uses Eclipse for the user-interface but the architecture and implementation separate the UI from the backend so that the UI can more easily be migrated to a browser-based implementation. SADL, which many parts of this system extend, has been ported to a browser-based UI.

The architecture is simplified by the use of REST services for text extraction, conversion of text equations to Python, conversion of Java to Python, and for building and evaluation K-CHAIN computational graphs. Those interactions on the far right of the diagram using Java API interfaces are so constrained by legacy implementations and could be upgraded to a more service-oriented architecture in Phase 2.
