# **MicroMator Project** 

#### In this repository you will find:
- MicroMator, an open and flexible software for reactive microscopy. More information and tutorials in the software's [README](../MicroMator/README.md)).
- AnalysisTools, a set of function we created to help analysing the data generated with MicroMator, as well as jupyter notebooks containing analysis of some experiments from our paper.
- ExampleExperiments contains the Event creators (see Event module of MicroMator) of some experiments we did. Those event creators use custom events we created you can find in inbio_events.
- libonix contains a microfluidic module for MicroMator that is set to control a cellasic ONIX2 microfluidic machine. More information in this folder's [README](../libonix/README.md)).
- Segmator contains an image analysis software for segmentation and tracking of yeast ([more information here](../segmator/README.md)). This software can be used by the Analysis module of MicroMator for real-time segmentation and tracking.
- Stoched contains the Model module for MicroMator we used to make model predictive control of yeast fluoresent protein expression in our paper.