The GE ASKE System architecture evolved over the course of the project. At the end of Phase 1, the architecture was that shown in the figure below.
![ANSWER Architecture](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/ArchitectureM5.png)

This figure shows the elements of the GE ASKE Knowledge Extraction system. The Phase 2 proof-of-concept uses Eclipse for the user-interface but the architecture and implementation separate the UI from the backend so that the UI can more easily be migrated to a browser-based implementation. SADL, which many parts of this system extend, has been ported to a browser-based UI.

The architecture is simplified by the use of REST services for text extraction, conversion of text equations to Python, conversion of Java to Python, and for building and evaluation K-CHAIN computational graphs. Those interactions on the far right of the diagram using Java API interfaces are so constrained by legacy implementations and could be upgraded to a more service-oriented architecture in Phase 2.

By the end of Phase 2, the implemented architecture had evolved to that shown in this figure.

###           GE ASKE System Final Architecture
![GE ASKE System Architecture](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/SupportingFiles/ArchitectureM18.png)

There are additional visualiation capabilties in the UI to support insights and additional REST services on the backend to render those visualizations and to better orchestrate on-demand composed models.

Please see the [GE ASKE Final Report](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/StatusReports/Phase2/GE_ASKE_Final_Report.pdf) for more details.