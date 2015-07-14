##Introduction

###Background
This project is initially determined to run a Bioinformatics experiment in large scale systems for efficiency. It involves multiple stages of image processing followed by a machine learning process. As a result, some image processing application is integrated into system, e.g. _Fiji_ and _EBImage_ (in R). Then the attention turns to the flexibility and expandability of the system so that more programming languages are supported. ...

###Related Works
There are researches around computational biology systems that making progress this year. <a href="http://thunder-project.org", style="margin:0 auto">
      <img src="http://thunder-project.org/thunder/docs/_static/thunder_logo.png">
  </a> is a library for analysing large-scale neural data build on Spark distributed computing system by [_Freeman Lab_](www.janelia.org/lab/freeman-lab).
###Purpose
In this project, we introduce an integrated solution to the management and analysis of data mining and machine learning experiments in Bioinformatics and other fields. The purpose of the system is to manage experiment (information of the experiment), metadata (experiment results, etc.) and data sets in a more organised and logical way, with the help of multiple open source projects: a version control system to handle experiment/code logic (e.g. Gitlab) and a NoSQL database with designed data structure to handle metadata and data sets (e.g. MongoDB). Such logics include but not limited to experiment code versioning, data set lineage and joint view. Further more, the system has a strong expandability for experiments with different environment demands. Various languages are supported and large scale distributed computing system (e.g. Hadoop & Spark) are also available for faster processing speed on big datas.