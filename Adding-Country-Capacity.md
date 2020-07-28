# HXL Dash
## Adding Country Options
HXLDash is a dashboard and online mapping tool designed for humanitarians and humanitarian contexts. HXLDash's aim is to make creating dashboards possible in less than 2 minutes by leveraging the power of the Humanitarian Exchange Language and linking to the common operational datasets.

Not all countries and their respective administration levels are currently available in HXLDash. You can find a list of current available countries on the HXLDash website, here: https://hxldash.com/info/mapping. 

If you do not find your country listed and have some basic programming and data skills, adding country capacity is easy. 

Adding country capacity in HXLDash involves inserting new spatial data files with corresponding p-codes into the Github repository and directing HXLDash to the file structure of the new country.

What you’ll need:

* A .TopoJSON file of a country with corresponding p-codes. Each administration level requires its own .TopoJSON file. This is reviewed in Step 1. 
* The HXL Dash repository which can be found here: https://github.com/SimonbJohnson/quickX3

It is recommended you have some basic knowledge of GitHub, as this requires initiating a pull request to integrate your changes into the repository.

## What are P-codes?
HXLDash spatial datasets should have corresponding p-codes. This is because humanitarian datasets use p-codes (or place codes).

P-codes are unique geographic (geo) identification codes, represented by combinations of letters and/or numbers to identify a specific location or feature on a map or within a database. For specific place, point, or positional locations, the geo-codes have come into common usages as P-codes (abbreviated for Place-code). These terms can be essentially interchange as long as one recognizes the focus on “position or place” for P-codes.  

They are also used to provide unique reference codes to refer to settlements or administrative boundaries in other datasets.

Many countries already have P-codes. Before creating P-codes for administrative levels yourself, it is important to make sure they haven’t already been created. 

COD datasets with P-codes can be found on the Humanitarian Data Exchange: https://data.humdata.org/

You can find more information and guidance on using them here: https://www.humanitarianresponse.info/sites/www.humanitarianresponse.info/files/documents/files/FieldGuideForTheUseOfGeo-Codes.pdf

# Step 1: Review your data

HXLDash spatial data is in .TopoJSON format, an extension of .GeoJSON. The main reason for this is because .TopoJSON format is up to 80% smaller and has more accessibility for users in low latency environments. TopoJSON is ideal for tidy features that "snap" to each other, like administrative regions

Depending on your situation, the spatial data you have may not be in .TopoJSON format. There are many services to help you convert your data to .TopoJSON format, such as MapShaper: https://mapshaper.org/

Your spatial data file should be as small as possible and only contain relevant data.

An an example below, we see the attribute table for the Brazil admin level 1 TopoJSON file in QGIS:

![](https://i.imgur.com/zSm3S7V.png)


When looking at the same dataset as a .JSON file in an application such as Atom, we see that is it a collection of features (each administrative area) with corresponding spatial points: 


![](https://i.imgur.com/l8icOoC.png)

The dataset only has three columns: ID, admin1Name, admin1Pcode. Other columns would only make the file larger and are not needed.

**Very important: your admin name and admin p-code must be properly named.**

The column with administration area names must be named “admin[admin level]Name.” For example:

* admin1Name
* admin2Name
* admin3Name

The same must be followed for the Pcode column. For example:

* admin1Pcode
* admin2Pcode
* admin3Pcode

## Step 2: Add spatial data to GitHub repository

The next step is adding your spatial data to the GitHub repository. Make sure your file is exported as a .TopoJSON file. Rename the file geom.json (make sure .json is the file extension).

Next, find out where your .json file should be stored. The file path will go as follows:

_[Github Repository Location]\quickX3\hxldash\static\geoms\topojson\[Country ISO3 code]\[Admin level]_

For instance, for the Brazil admin 1 level, the file path is follows:

_[Github Repository Location]\quickX3\hxldash\static\geoms\topojson\BRA\1_

You will most likely need to create the country ISO3 folder and admin level folder yourself unless you are adding to a country or fixing an admin level. For instance if you were adding country capacity for Canada’s 3 admin levels, you’d insert the follow folders in the \static\geoms\ folder:

* \CAN\1\
* \CAN\2\
* \CAN\3\

Then insert the corresponding admin level geom.json file in each admin level folder.

## Step 3: Edit your geom.json objects title

This is a small but important step. 

Open your geom.json file using Atom or another programme that allows editing of .json files. In the file, normally the first line, should read something like this:

`{"type":"Topology","objects":{"geometry":{"type":"GeometryCollection","geometries":[{"id":"0","type":"Polygon","properties":{"admin1Name":"Acre","admin1Pcode":"BR12"}`

After “objects” change “geometry” to “geom” where it reads as follows:

`{"type":"Topology","objects":{"geom":{"type":"GeometryCollection","geometries":[{"id":"0","type":"Polygon","properties":{"admin1Name":"Acre","admin1Pcode":"BR12"}`

The reason why will become clear in the next steps, as we direct HXLDash to your data.

## Step 4: Direct HXLDash to your data

Once you have inserted your geom.json file, the next step is to direct HXLDash to your spatial data so it can be visualised. 

All of the following sub-steps take place in the hxlBitesMap.js file which can be found here:

_\GitHub\quickX3\hxldash\static\libs\hxlbites_

### Step 4.1: Adding ISO3 and ISO2 values to worldgeom.

First check, you want to check your country can be visualised at the world level. If you look for:

`hxlBites._mapValues = {'world':[`
		`{'name':'world_iso3','level':0,'url':'/static/geoms/world.json','codes':[`

![](https://i.imgur.com/4v8ZAM2.png)








