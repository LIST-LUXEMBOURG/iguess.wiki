So, after some long and hard path...

By referencing GeoServer WFS of Ghent and Aberdeen (ESRI) we discovered that we were relying on non-standardised protocol answers of MapServer. All other servers treat the standards the standardised way and we should stick to this. However, this involves a re-coding of significant parts of iGUESS (Harvester, mass import, WPS check, WPS request-URL builder, ...)

We will shift from using WFS 1.0.0 to using WFS 1.1.0. This enabled iGUESS to read any GeoServer and ESRI WFS as well as MapServer, of course.
In general, harvesting of information needs to be changed.

    # Extract of a GetCapabilities of WFS 1.1.0
    <wfs:FeatureTypeList>
    <wfs:FeatureType>
    <wfs:Name>iGuess_WCS:Building_Polygons</wfs:Name>
    <wfs:Title>Building_Polygons</wfs:Title>
    <wfs:DefaultSRS>urn:ogc:def:crs:EPSG:6.9:4326</wfs:DefaultSRS>
    <wfs:OtherSRS>EPSG:27700</wfs:OtherSRS>
    <wfs:OtherSRS>EPSG:3857</wfs:OtherSRS>
    <wfs:OutputFormats>
    <wfs:Format>text/xml; subType=gml/3.1.1/profiles/gmlsf/1.0.0/0</wfs:Format>
    </wfs:OutputFormats>
    <ows:WGS84BoundingBox>
    <ows:LowerCorner>-9.4963867543478173 49.76618581067838</ows:LowerCorner>
    <ows:UpperCorner>3.6347442348280357 61.581679300871677</ows:UpperCorner>
    </ows:WGS84BoundingBox>
    </wfs:FeatureType>

Prerequisites:
- At least local EPSG and EPSG:4326 needs to be announced by the server.
- Identification of the local EPSG must not come from GetCapabilities. This could dependent on the default SRS set in the server and this might be different or even wrong for each layer (see example above).

WGS84BoundingBox tag needs to be parsed and stored for each layer as xmin, ymin, xmax, ymax.
For data requests send to the WPS the following example should be used to build up the URL. Mind that for BBOX x and y parameters are switched.

    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=iGuess_WCS:Scottish_Government_Data_Zone_Boundaries_2011&
    &BBOX=49,-9,62,4,urn:x-ogc:def:crs:EPSG:4326
    &SRSNAME=EPSG:27700

In fact this means that for a request a BBOX is always given in Lat/Lon with its corresponding URN definition in EPSG:4326. Requested data will be retrieved in local SRS by SRSNAME
(more examples for the different cities at the end of the page)


    ### GENT MapServer
    http://mapservices-gent.tudor.lu/gent_ows?&SERVICE=WFS&
    VERSION=1.0.0&REQUEST=GetCapabilities
    http://mapservices-gent.tudor.lu/gent_ows?&SERVICE=WFS&
    VERSION=1.1.0&REQUEST=GetCapabilities

    # working with BBOX as y,x
    http://mapservices-gent.tudor.lu/gent_ows?&SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=GE_building_footprints&
    MAXFEATURES=10&
    &BBOX=49,3,52,5,EPSG:4326
    &SRSNAME=EPSG:31370
    
    # working with BBOX as y,x AND extended EPSG definition
    http://mapservices-gent.tudor.lu/gent_ows?&SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=GE_building_footprints&
    MAXFEATURES=10&
    &BBOX=49,3,52,5,urn:x-ogc:def:crs:EPSG:4326
    &SRSNAME=EPSG:31370
    
    
    ### GENT GeoServer
    http://extragisqa.gent.be/geoserver/Gent/ows?SERVICE=WFS&
    VERSION=1.0.0&REQUEST=GetCapabilities
    http://extragisqa.gent.be/geoserver/Gent/ows?SERVICE=WFS&
    VERSION=1.1.0&REQUEST=GetCapabilities
    
    # !!! working with BBOX as x,y
    http://extragisqa.gent.be/geoserver/Gent/ows?SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=Gent:GH_BuildingInformation2&
    MAXFEATURES=10
    &BBOX=3,49,5,52,EPSG:4326
    &SRSNAME=EPSG:31370

    # !!! NOT working with BBOX as y,x AND traditional EPSG:4326 setting
    http://extragisqa.gent.be/geoserver/Gent/ows?SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=Gent:GH_BuildingInformation2&
    MAXFEATURES=10
    &BBOX=49,3,52,5,EPSG:4326
    &SRSNAME=EPSG:31370

    # !!! working with BBOX as y,x AND extended EPSG definition
    http://extragisqa.gent.be/geoserver/Gent/ows?SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=Gent:GH_BuildingInformation2&
    MAXFEATURES=10
    &BBOX=49,3,52,5,urn:x-ogc:def:crs:EPSG:4326
    &SRSNAME=EPSG:31370
    
    
    ### ABERDEEN MapServer
    http://mapservices-aberdeen.tudor.lu/aberdeen_ows?&SERVICE=WFS&
    VERSION=1.0.0&REQUEST=GetCapabilities
    http://mapservices-aberdeen.tudor.lu/aberdeen_ows?&SERVICE=WFS&
    VERSION=1.1.0&REQUEST=GetCapabilities
    
    # not working with BBOX as y,x
    http://mapservices-aberdeen.tudor.lu/aberdeen_ows?&SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=AB_building_footprints&
    MAXFEATURES=10&
    &BBOX=-9,49,4,62,EPSG:4326
    &SRSNAME=EPSG:27700

    # working with BBOX as y,x
    http://mapservices-aberdeen.tudor.lu/aberdeen_ows?&SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=AB_building_footprints&
    MAXFEATURES=10&
    &BBOX=49,-9,62,4,EPSG:4326
    &SRSNAME=EPSG:27700

    # working with BBOX as y,x AND extended EPSG definition
    http://mapservices-aberdeen.tudor.lu/aberdeen_ows?&SERVICE=WFS&
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=AB_building_footprints&
    MAXFEATURES=10&
    &BBOX=49,-9,62,4,urn:x-ogc:def:crs:EPSG:4326
    &SRSNAME=EPSG:27700
    
    
    ### ABERDEEN ESRI
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetCapabilities&VERSION=1.0.0
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetCapabilities&VERSION=1.1.0
    
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=iGuess_WCS:Scottish_Government_Data_Zone_Boundaries_2011
    &MAXFEATURES=10
    
    # not working with BBOX as x,y
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=iGuess_WCS:Scottish_Government_Data_Zone_Boundaries_2011&
    MAXFEATURES=10&
    &BBOX=-9,49,4,62,EPSG:4326
    &SRSNAME=EPSG:27700

    # working with BBOX as y,x
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=iGuess_WCS:Scottish_Government_Data_Zone_Boundaries_2011&
    MAXFEATURES=10&
    &BBOX=49,-9,62,4,EPSG:4326
    &SRSNAME=EPSG:27700

    # working with BBOX as y,x AND extended EPSG definition
    http://maps.aberdeencity.gov.uk/arcgis/services/iGuess_WCS/MapServer/WFSServer?
    REQUEST=GetFeature&VERSION=1.1.0&TYPENAME=iGuess_WCS:Scottish_Government_Data_Zone_Boundaries_2011&
    MAXFEATURES=10&
    &BBOX=49,-9,62,4,urn:x-ogc:def:crs:EPSG:4326
    &SRSNAME=EPSG:27700