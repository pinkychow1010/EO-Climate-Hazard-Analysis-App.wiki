
![](https://github.com/pinkychow1010/pinkychow1010.github.io/blob/master/assets/images/wb_logo.jpg)

1. [What Is Climate Hazard Toolbox?](#what-is-climate-hazard-toolbox?)

2. [What Is the Toolbox For?](#what-is-the-toolbox-for?)

3. [What Problem Does It Solve?](#what-problem-does-it-solve?)

4. [What Can I Do With The Toolbox?](#what-can-i-do-with-the-toolbox?)

5. [How Does The Toolbox Accomplish Its Goals?](#how-does-the-toolbox-accomplish-its-goals?)

<br>

# What Is Climate Hazard Toolbox?

Using earth observation data, inevitably many have to cope with the complex processing steps and the expensive computational demands to derive necessary information. The climate hazard toolbox is a set of geospatial tools providing users insights about global climate risk without the programming needs. The toolbox does this by predefining the data processing steps using [data hosted in the clouds](https://developers.google.com/earth-engine/datasets). Meanwhile, it preserves the flexibility for data analysts by enabling downloads of analysis-ready data layers, in both raster and tabular formats, which empower your statistical analysis. Climate Hazard Toolbox helps scholars integrate geo-intelligence into their analysis to help build more resilient communities and ecosystems. This toolbox started from the Poverty Reduction and Equity Group of [the World Bank Group](https://www.worldbank.org/en/home).

The following links provide more context around this toolbox and the challenges that it attempts to address:

* [Understanding risk with Earth observation](https://www.esa.int/Applications/Observing_the_Earth/Understanding_risk_with_Earth_observation)

* [Introducing Earth Engine for governments and businesses](https://blog.google/products/earth/introducing-earth-engine-for-governments-and-businesses/)

<br>

# What Is the Toolbox For?

Climate Hazard Toolbox is designated to do the following:

* Facilitate access to analysis-ready data layers derived from earth observation and big geospatial datasets

* Generate timely insights on climate risk (urban heat, air pollution, land use dynamics, etc.) without national boundaries

* Enable remote monitoring of climate hazards

<br>

# What Problem Does It Solve?

Processing of satellite imagery has dozens of technicalities, each of which requires specific knowledge and know-how. If the users are not from the field, it risks the data being unused and isolated for knowledge generation.

To analyse the time series of vegetation changes from scratch using space-borne data, here is what you can expect:

* Write a script to download daily imagery for the last 10 years for a tile covering an area much larger than your area of interest

* Clip all imageries to your area of interest

* Clean all missing data such as defeat pixels

* Calculate vegetation proxy for each scene

* Summarize the pixels values for your single area of interest

* Visualize the time series using the data points

Even when all steps go smoothly, it will take you a long time and huge disc space, if not get stuck as the computational demands go beyond the capacity of your local machine.

<br>

# What Can I Do With The Toolbox?

Using Climate Hazard Toolbox you do not need to worry about searching for datasets from multiple web portals, nor do you need knowledge on different satellite sensors and geospatial libraries. You can download the data layer for what and where you want without the need for a powerful machine. Without programming needs, you can still gain the advantages of having highly granular datasets for your GIS analysis.

* Download analysis-ready raster layers for an individual admin level 2 region

* Download analysis results for each admin level 2 region in CSV format

* Explore analysis results with interactive maps and charts

<br>

# How Does The Toolbox Accomplish Its Goals?

<br>

<img src="https://github.com/pinkychow1010/pinkychow1010.github.io/blob/master/assets/images/dashboard_workflow.jpg"  width="600" height="320">

<br>

The Climate Hazard Toolbox does this by:

* Predefining data processing workflow before user downloads

* Leveraging datasets hosted in the cloud by Google Earth Engine

* Providing a flexible GUI, such as a widget to define export resolution, which allows tuning from users