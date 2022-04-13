![ArcGIS Pro Sesssion](https://github.com/UGA-ITOSHumanitarianGIS/CODV2API/blob/main/Doc/Images/ArcProSess.png)**ArcGIS Pro, Python, ArcPy, Pandas, and COD Services API a GIS How To Mashup**

Provided in partnership UN OCHA, University of Georgia CVIOG ITOS, and USAID

Geographic Information Systems (GIS) tools, datasets and delivery mechanisms are continually evolving to make information flow and support users in decision making and generating new useful products. The ArcGIS Pro environment accommodates current technologist trends where both data science and GIS practitioners work may be enhanced to support each of these user groups very well where locations are a part of the equation. Data scientists regularly working with Anaconda, Pandas and Jupyter Notebooks may now find them available in a platform well suited to working with GIS data and GIS developers may now leverage the versatility of working in the Notebook platform.  Providing a dynamic map visualization that highlights conditions is a common use and the example of humanitarian Common Operational Dataset (COD) availability is a good specific case where the ArcGIS Pro Notebook can be used. The adaptation of Humanitarian Data Exchange (HDX) for specific COD elements with the COD Services API features allows for a concise list of countries and themes available without the need for extra coding and queries on the HDX API to retrieve the appropriate results.



| Results                                                           |  Documentation


| <https://apps.itos.uga.edu/CODV2API/api/v1/themes>                |  https://apps.itos.uga.edu/CODV2API/Help/Api/GET-api-v1-Themes

 

The following exercise results in a map showing which country locations have COD or Common Operational Dataset representation in an ArcGIS Pro session. The process is highlighted in the exercise, to emphasize how to work with the Jupyter Notebook environment in ArcGIS Pro and the COD Services API themes results.

(![UN GeoHubBoundary source COD Services COD Coverage](https://github.com/UGA-ITOSHumanitarianGIS/CODV2API/blob/main/Doc/Images/GeoHubCODCoverage.png))

Figure 1. Exercise map results using UN Geospatial Hub Global Boundaries, COD Services API (HDX Companion) sources. March 2022

Exercise Summary

The exercise demonstrates a process of organizing the data sources, reviewing the ArcGIS Pro environment, and generating the outputs through working in the session. Some basic knowledge of working in ArcGIS and scripting in Python is helpful but not required.

Steps:

1. Start ArcGIS Pro:

[ArcGIS Pro Session](https://github.com/UGA-ITOSHumanitarianGIS/CODV2API/blob/main/Doc/Images/ArcProSess.png)

2. Boundary geometry is needed. Several sources are available, one includes the Fieldmaps.io global dataset. Credits to Max Malynowsky and Fieldmaps.io for the work bringing disparate sources together to create a global boundaries layer that may be used for these and similar purposes. Download (<https://data.fieldmaps.io/edge-matched/humanitarian/intl/adm1_polygons.shp.zip>) the Global Edge-Matched Layer. Note that the UN Geospatial Hub is the reference for an UN source that is used for other processes including global edge-matched datasets.

3. Unzip the shapefile and copy the files to your local machine for instance, at C:\WorkSpace.