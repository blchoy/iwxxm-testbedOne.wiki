# WAFCs' SIGWX forecasts in XML/GML form (Part I)

## I. Introduction

At the 4th meeting of the METP Working Group on Meteorological Information Exchange (WG-MIE) in May 2018, the planned improvements to the World Area Forecast System (WAFS) reviewed at the 7th meeting of the METP Working Group for Meteorological Operations (WG-MOG) in April 2018 reviewed was brought up:

* By November 2021 with Amendment 79 to ICAO Annex 3, the WAFS SIGWX forecasts will be made available in IWXXM form, in addition to the current BUFR code and PNG chart forms.
* By November 2022 with Amendment 80 to ICAO Annex 3, the World Area Forecast Centres (WAFCs) will increase the SIGWX time-steps from the current T+24 hours to fifteen time steps from T+6 hours to T+48 hours, at 3-hourly intervals.  Complete details regarding the planned improvements are available [here](https://www.icao.int/airnavigation/METP/Pages/MOG.aspx) under documents for the Seventh Meeting of the WG-MOG.
* By November 2024 with Amendment 81, the WAFCs plan to retire the use of the BUFR code for SIGWX forecasts.

Further elaboration of the improvements was discussed at the 5th meeting of the WG-MIE in May 2019.

## II. Requirement analysis

### Existing coding practice

The document [_Representing WAFS Significant Weather (SIGWX) Data in BUFR_](https://www.icao.int/safety/meteorology/WAFSOPSG/Guidance%20Material/Representing%20WAFS%20SIGWX%20Data%20in%20BUFR%20-%20V4%203%20Final.pdf) prepared by the WAFCs contains relevant information on how weather objects are encoded in BUFR and how they should be visualized.  UK Met Office has provided an annotated version (not shown here) which has incorporated the proposed changes mentioned in Amendment 79 to ICAO Annex 3.

Some observations include:
* SIGWX BUFR files created by both WAFCs are based upon [BUFR Edition 3](http://www.wmo.int/pages/prog/www/WMOCodes/WMO306_vI2/PrevEDITIONS/BUFR3CREX1/BUFR3CREX1.html) even though being formally superseded by [BUFR Edition 4](http://www.wmo.int/pages/prog/www/WMOCodes/WMO306_vI2/VolumeI.2.html).
* The sequences used in each of the BUFR files are not registered in WMO No.306 Vol. I.2, the closest match are those listed in Category 16 of [BUFR Table D](http://www.wmo.int/pages/prog/www/WMOCodes/WMO306_vI2/LatestVERSION/WMO306_vI2_BUFR_TableD_en.pdf)
* An analysis of the content model of individual SIGWX feature based on the annotated document is available [here](https://github.com/blchoy/iwxxm-testbedOne/files/3306695/SIGWX.features-draft0.docx).

![image](https://user-images.githubusercontent.com/30064374/59779086-34f53b00-92ea-11e9-80ab-446627bbeedb.png)

### Another implementation

[WXXM](http://wxxm.aero) is governed by FAA and Eurocontrol for international products outside of those represented by ICAO or WMO.  The latest version available is version 2.1 and it has an "ICAO Significant Weather Depiction" package which gives us some clue on what SIGWX features should look like in UML and XML back in 2014:

![Context Diagram SignificantWeatherDepiction](https://user-images.githubusercontent.com/30064374/59777991-37ef2c00-92e8-11e9-96dc-7fd52f57df3a.png)
![Context Diagram SignificantWeatherRecord](https://user-images.githubusercontent.com/30064374/59777951-2a39a680-92e8-11e9-9784-934a1fd9934a.png)

## III. Consolidated requirements

### High priority requirements

* The resulting XML/GML file is a collective of SIGWX features with the following XML elements/attributes as metadata:
  * Originating centre
  * Data time
  * Forecast time
  * 2.5D Geospatial bounding box for all features in the XML/GML file
  * Indication of whether this is a correction or amendment and the previous collective it is replacing
* Individual SIGWX features has the following XML elements/attributes:
  * Type of feature
  * Geospatial description of the feature in 2.5D
  * Attributes to the feature (Note: For most of the features the attributes describe the characteristic of the feature as a whole, but for jet streams the attributes may only refer to certain parts of the geospatial feature (e.g. core wind speed and direction, height of 80 knot isotach above and below the jet at certain points)

### Preferable requirements
* Soft typing is preferred over hard typing in describing SIGWX features and code lists in the form of URI will be used as far as possible

### Low priority requirements
* Provide better support to Web Feature Service:
  * Include optional metadata entities (Originating centre, Data time and Forecast time) in a SIGWX feature to allow it to be used as a standalone feature.  
  * When present within a collective their contents are expected to be inherited from metadata of the collective
* Provide better support to rendering:
  * For objects with geospatial coverage intersecting the dateline
  * Specify how points in a 2D/2.5D geospatial object are joining together with reference to the projection indicated (see http://www.datypic.com/sc/niem21/s-geometryPrimitives.xsd.html).
  * For contours references can be made to Inspire which has defined an element ContourLine (see http://inspire.ec.europa.eu/schemas/el-vec/4.0/ElevationVectorElements.xsd) that has an element geometry of type [gml:CurvePropertyType](http://www.datypic.com/sc/niem21/t-gml32_CurvePropertyType.html).
* Association with other SIGWX features (may be out of scope for WAFCs' requirements)
* ~~Indication of the SIGWX features in the previous collective that have been corrected/amended in the current collective~~

## IV. Typical instances

### A collective
```
<SIGWXCollective gml:id="...">
  <OriginatingCentre>...</OriginatingCentre>
  <DateTime>...</DateTime>
  <ForecastTime>...</ForecastTime>
  <BoundingBox>...</BoundingBox>
  <FeatureCollection>
    <SIGWXFeature gml:id="...">
      <FeatureType xlink:href="http://codes.wmo.int/..."/>
      <Geometry>...</Geometry>
      <Attribute>...</Attribute>
      <Attribute>...</Attribute>
    </SIGWXFeature>
    <SIGWXFeature gml:id="...">
      ...
    </SIGWXFeature>
  </FeatureCollection>
</SIGWXCollective>
```

### A standalone feature
```
<SIGWXFeature gml:id="...">
  <OriginatingCentre>...</OriginatingCentre>
  <DateTime>...</DateTime>
  <ForecastTime>...</ForecastTime>
  <FeatureType xlink:href="http://codes.wmo.int/..."/>
  <Geometry>...</Geometry>
  <Attribute>...</Attribute>
  <Attribute>...</Attribute>
</SIGWXFeature>
```

## V. Weather objects in detail

### 1. Jet stream
In the existing representation, a jet object:
* Is made up of a series of core points, wind symbols (fleche marks) and change bars
* Core points
  * Core points are encoded with a designated latitude and longitude, but no speed or flight level
  * All of these core points should be used to plot the location of jet-streams
  * An appropriate smoothing technique such as a cubic spline should be used to smooth the jet-stream curve plotted between these core points.  It is not recommended that any other points are included within the cubic spline routine for smoothing.  Care should be taken when applying smoothing techniques not to over-smooth, causing significant deviations from the depicted lines on the equivalent PNG SIGWX charts
* Wind symbols
  * The wind symbol at the location of maximum jet speed/speeds also contain vertical depth information in the format JL/JU, where JL = the flight level of the 80kt isotach below the maximum wind speed level, and JU = the flight level of the 80kt isotach above the maximum wind speed level
  * Only jet streams with a speed of 120 knots or more will contain vertical jet depth information
  * Latitude and longitude points assigned to wind symbols should not be included in the process used to draw the axis of the jet-stream; the wind symbols should be plotted separately along the length of the jet displaying the speed and flight level information assigned to them
* Change bars
  * change bars are not explicitly encoded.  The scale of the chart being drawn and the area it covers will determine the proportion of wind symbols to change bars.  This will need to be worked out by the graphics program that constructs the chart

To simulate the existing representation, the XML instance could be:
#### Core points
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../JetStream/corePoints"/>
  <Geometry>
    <gml:Curve gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
      <gml:segments>
        <gml:GeodesicString>
          <gml:posList>...</gml:posList>
        </gml:GeodesicString>
      </gml:segments>
    </gml:Curve>
  </Geometry>
</SIGWXFeature>
```
This representation, however, deviates from the recommendation that the line connecting the points should be smoothed by the cubic spline routine.  To achieve that, gml:GeodesicString (see [this page](http://www.datypic.com/sc/niem21/e-gml32_segments.html) for more choices) should be replaced by gml:CublicSpline (Interestingly, Page 59 of the OGC document [Use of GML for Aviation Data](https://portal.opengeospatial.org/files/?artifact_id=62061) indicated that there is currently no use case for the use of gml:CublicSpline and other curve types) as below:
```
      <gml:segments>
        <gml:CubicSpline>
          <gml:posList>...</gml:posList>
          <gml:vectorAtStart>...</gml:vectorAtStart>
          <gml:vectorAtEnd>...</gml:vectorAtEnd>
        </gml:CubicSpline>
      </gml:segments>
```
Note that the number of control points shall be at least three with the inclusion of the unit tangent vector at the start and end points of the spline.
Furthermore, individual core points of the existing representation does not come with elevation information.  So effectively, this is a projection of the jet core on the earth's surface.  To improve the representation, one may want to include elevation information for individual core point similar to wind symbols, or for the sake of retrieval from WFS to include upper and lower bounds of the core points as attributions as below: 
```
      <Attribute xlink:href="http://codes.wmo.int/.../upperBound">FL350</Attribute>
      <Attribute xlink:href="http://codes.wmo.int/.../lowerBound">FL300</Attribute>
```

#### Wind symbols
Each wind symbol is a feature of its own.  So the resulting feature should be a collection of wind symbols features as below:
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../JetStream/windSymbols"/>
  <FeatureCollection>
    <SIGWXFeature gml:id"...">
      <!-- FeatureType omitted -->
      <Geometry>
        <gml:Point gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
           <gml:pos>...</gml:pos>
        </gml:Point>
      </Geometry>
      <Attribute xlink:href="http://codes.wmo.int/.../elevation">FL350</Attribute>
      <Attribute xlink:href="http://codes.wmo.int/.../elevation/LowerBound">FL330</Attribute>
      <Attribute xlink:href="http://codes.wmo.int/.../elevation/UpperBound">FL370</Attribute>
      <Attribute xlink:href="http://codes.wmo.int/.../JetStream/coreSpeed">100</Attribute>
    </SIGWXFeature>
    <SIGWXFeature gml:id"...">
      ...
    </SIGWXFeature>
    ...
  </FeatureCollection>
</SIGWXFeature>
```
To make sure that one knows the relationship between the wind symbols and the core points, it is further suggested to include another attribute in the wind symbol collection to reference the core points:
```
    ...
  </FeatureCollection>
  <Attribute xlink:href="http://codes.wmo.int/.../corePointsReference">...gml:id of the core points feature...</Attribute>
</SIGWXFeature>
```

### 2. Turbulence
In the current representation, turbulence is represented:
* By a dashed area and a number related to the base, top and type information held in the legend box, with the number being depicted by the rendering software
* A cublic spline technique is recommended to be employed to ensure that a smooth continuous line is plotted between vertices.  Care should be taken not to over-smooth, causing significant deviations from the depicted lines on the equivalent PNG charts
* Open and closed boundaries are used for encoding turbulence information

To simulate the existing representation, the XML instance could be:
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../Turbulence"/>
  <Geometry>
    <gml:Surface gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
      <gml:patches>
        <gml:PolygonPatch>
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="...">
                  <gml:segments>
                    <gml:CubicSpline>
                      <gml:posList>...</gml:posList>
                      <gml:vectorAtStart>...</gml:vectorAtStart>
                      <gml:vectorAtEnd>...</gml:vectorAtEnd>
                    </gml:CubicSpline>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
      </gml:patches>
    </gml:Surface>
  </Geometry>
  <Attribute xlink:href="http://codes.wmo.int/.../elevation/UpperBound">FL450</Attribute>
  <Attribute xlink:href="http://codes.wmo.int/.../elevation/LowerBould">FL100</Attribute>
  <Attribute xlink:href="http://codes.wmo.int/.../Turbulence/degreeOfTurbulence">6</Attribute>
</SIGWXFeature>
```
Note that as the areas are global there should no longer be open boundaries (which is supposed to intersect with the edges of the bounding box.

### 3. Cloud
In the current representation, cloud (mainly Cumulonimbus) is represented:
* As a scalloped area and an information-box, sometimes shown with an arrow if the box is not inside the area
* A cublic spline technique is employed to ensure that a continuous scalloped line is plotted between vertices
* Cloud areas are encoded with an orientation of the cloud area being to the left of the boundary when drawn in the order of points given

To simulate the existing representation, the XML instance could be:
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../Cloud"/>
  <Geometry>
    <gml:Surface gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
      <gml:patches>
        <gml:PolygonPatch>
          <gml:exterior>
            <gml:Ring>
              <gml:curveMember>
                <gml:Curve gml:id="...">
                  <gml:segments>
                    <gml:CubicSpline>
                      <gml:posList>...</gml:posList>
                      <gml:vectorAtStart>...</gml:vectorAtStart>
                      <gml:vectorAtEnd>...</gml:vectorAtEnd>
                    </gml:CubicSpline>
                  </gml:segments>
                </gml:Curve>
              </gml:curveMember>
            </gml:Ring>
          </gml:exterior>
        </gml:PolygonPatch>
      </gml:patches>
    </gml:Surface>
  </Geometry>
  <Attribute xlink:href="http://codes.wmo.int/.../Cloud/Top">FL450</Attribute>
  <Attribute xlink:href="http://codes.wmo.int/.../Cloud/Base">FL100</Attribute>
  <Attribute xlink:href="http://codes.wmo.int/.../Cloud/Distribution">1</Attribute>
  <Attribute xlink:href="http://codes.wmo.int/.../Cloud/Type">1</Attribute>
</SIGWXFeature>
```
Note that the direction of a curve inside a gml:Ring which represents an exterior boundary must be encoded counter clockwise, and this is consistent with the existing representation.

### 4. Tropopause
In the current representation, tropopause is represented by points with indication of highs/lows and spot values.  In future it will be depicted as contours of height.

The XML instance could be:
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../Tropopause"/>
  <Geometry>
    <gml:Polygon gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
      <gml:exterior>
        <gml:Ring>
          <gml:curveMember>
            <gml:Curve gml:id="...">
              <gml:segments>
                <gml:CubicSpline>
                  <gml:posList>...</gml:posList>
                  <gml:vectorAtStart>...</gml:vectorAtStart>
                  <gml:vectorAtEnd>...</gml:vectorAtEnd>
                </gml:CubicSpline>
              </gml:segments>
            </gml:Curve>
          </gml:curveMember>
        </gml:Ring>
      </gml:exterior>
    </gml:Polygon>
  </Geometry>
  <Attribute xlink:href="http://codes.wmo.int/.../Tropopause/Height">14020</Attribute>
</SIGWXFeature>
```

### 5. Volcanoes, sandstorms, tropical cyclones and radiation
In the current representation, these phenomena are represented by points with indication of information specific to the phenomena.

Taking sandstorm as an example, the XML instance could be:
```
<SIGWXFeature gml:id="...">
  <FeatureType xlink:href="http://codes.wmo.int/.../Sandstorm"/>
  <Geometry>
    <gml:Point gml:id="..." srsDimension="2" axisLabels="Lat Long" srsName="http://www.opengis.net/def/ers/EPSG/0/4326">
       <gml:pos>...</gml:pos>
    </gml:Point>
  </Geometry>
  <Attribute xlink:href="http://codes.wmo.int/.../Sandstorm/Type">2</Attribute>
</SIGWXFeature>
```