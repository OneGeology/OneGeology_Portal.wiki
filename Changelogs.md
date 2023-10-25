# Version 2023.1.0 changelog
* Fix for spaces in service URL (example https://github.com/OneGeology/TechnicalDiscussion/issues/78)
* Fix for creating WMC (https://github.com/OneGeology/TechnicalDiscussion/issues/88)
* Fix for KML creation following OpenLayers upgrade (https://github.com/OneGeology/TechnicalDiscussion/issues/86)
* Fix for wrong URL in KML (https://github.com/OneGeology/TechnicalDiscussion/issues/27)

# Version 2022.1.0 changelog
## General
* Adding WMTS support
* Adding WMS-T support
* Adding 24 hours catalog cache on server side

# Version 2022.0.0 changelog
## General
* Geographic area managed with UN M49 codes
* Bug fixing on catalog call
* Fixing WMC import
* Adding auto import from param url and import by url
* Adding a generate url feature
* Adding information on metadata : "Download feature available"

# Version 2021.0.0 changelog

## General
* Migration to OpenLayer 6
* WFS support from search bar
* WFS queries available when WFS service is added to the map
* Fixing issues with portrayal feature
* Fixing issues with KML file generation
* Adding OpenTopoMap as a basemap
* New quick access url parameters are available
* * autolayer : disable autolayer on start of the portal
* * * example : http://onegeology.brgm.fr/OnegeologyGlobal//?autolayer=false
* * serviceUrl : display available layers of a service on start of the portal
* * * example : http://onegeology.brgm.fr/OnegeologyGlobal//?serviceUrl=http://geoserver.cprm.gov.br:80/geoserver/ows&autolayer=false
* * layername : used with serviceUrl parameter - add this specific layer on start of the portal (default WMS)
* * * example : http://onegeology.brgm.fr/OnegeologyGlobal//?serviceUrl=http://geoserver.cprm.gov.br:80/geoserver/ows&layername=CPRM_EN_Bedrock_and_Age:BRA_CPRM_1M_Bedrock&autolayer=false
* * serviceType : used with serviceUrl and layername parameter - add this specific layer on start of the portal using WMS or WFS
* * * example : http://onegeology.brgm.fr/OnegeologyGlobal//?serviceUrl=http://ogc.bgs.ac.uk:80/digmap625k_gsml_insp_gs/ows&autolayer=false&layername=gsmlp%3AGBR_BGS_625k_BA_INSP&serviceType=WFS

# Version 2020.0.1 changelog

## General
* Fixing Bing base map issue
* Adding credit to Bing and OSM base map
* Updating documentation link


# Version 2020.0 changelog

## Map behavior
* The GFI (GetFeatureInfo) popin has been replaced by a bigger resizable panel
* Openstreetmap background has been updated to an up to date version
* Search engine ; ability to look for  : 
  * Locations 
  * Layers from catalog (and add them to the map by a simple click)
  * Pasting a wms service url displays available layers on this service (and add them to the map by a simple click) 
  *  Shortcut to the catalog
  * GeoSciML and ERML-Lite vocabulary to filter layers on your map 
  * Zoom on your own position

## Save view panel
* Export map as a pdf

## Datasets panel
* Displayed dataset tab
  * Interactions and informations about filtered layers
* Layer’s information panel – Analysis tab :
  * Download generated SLD 
