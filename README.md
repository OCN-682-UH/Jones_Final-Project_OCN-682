# Nearshore Fishes and the Search for Coastal Nutrient Data
## _Or, Ellie's Final Project for OCN 682_

### Quarto Link to Posit Connect Cloud  
* [Final Project](https://01a25575-2ad8-f049-b4dc-c18a1ef146fb.share.connect.posit.cloud/)

### Project Abstract

This project details an investigative journey to identify potential coastal water quality data to utilize in my Masters research within the Sustainable Fisheries Graduate Program. Outside of being a graduate student, I work for the Division of Aquatic Resources (DAR). From 2024-2025, I developed He Wai e Ola, a water quality strategy for DAR.  

This water quality strategy identified key research needs, including research on the effects of water quality on culturally and commercially important reef fishes. The primary water quality parameters of interest to DAR besides basic chemical and physical parameters are nutrients and sediment. Based on this, my (current predominate idea for) research in graduate school is to *investigate existing data to determine relationships or in/direct effects that can be drawn between nutrient concentrations and herbivorous reef fish assemblages*. I am early in the stages of developing this research question, but have recently been considering utilizing structural equation modeling to separate direct physiological or behavioral responses from indirect habitat-mediated pathways while controlling for underlying site characteristics. SEM would allow a mechanistic exploration of relationships and characterizing the nearshore system in response to degraded water quality. But, before getting into modeling, you need data!  

So, in this final project I investigated datasets that could be of use for my Masters research. After quite some digging, I was able to identify a dataset with some nutrient data from mostly 2021. My main takeaway is how sparse continuous nutrient monitoring data is around Oʻahu, and how important it is to have the tools to investigate and ask questions of your data before using it to inform any research or management.

### Project Layout

In this repository, you will find the following folders:  

**Data**  
* _Raw:_ Do not overwrite these! This folder contains raw data from the EPA Water Quality Portal and the DOH Clean Water Branch.  
* _Processed:_ This folder contains the processed and cleaned data created through this project's main Quarto file. This is the dataset that should be used to reproduce this work or for any further analysis.
* _Metadata:_ This folder contains the metadata and data dictionary for the processed dataset.
* _Spatial:_ This folder contains the spatial data necessary to create the maps in this Quarto. Code was written in such a way that rasters will be created and saved only once for faster processing.  

**Scripts**  
* This folder contains the main Quarto file for this repository. The code is written with file paths connected to the repository for reproducibility.  

**Outputs**  
* This folder contains the three outputs created through running the Quarto file.  

**Images**  
* This folder contains the images utilized in the Quarto .html.

### Data Availability
The raw data file _raw-data_DOH-MASTER.csv_ was formatted for use by Tova Callender and Kim Falinski and offered to me for use in this project. Out of respect for their time, this should not be copied outside of this project.  

Requests for raw data can be made directly to DOH by completing a [record request form](https://eha-cloud.doh.hawaii.gov/epermit/Home/e6e98324-cb06-4f20-b484-5a09dbf5ae9e) and emailing it to *cleanwaterbranch@doh.hawaii.gov*