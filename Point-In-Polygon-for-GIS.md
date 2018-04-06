Infrastructure is notoriously difficult to manage. Finding the plansets for a particular main can be daunting if the feature class in ArcMap doesn't have a PDF attached to it. Cities might use a serial number of some type to link the PDF with a particular feature, but when you have over 30,000 features and only a handful are linked in this way, what then?

ESRI has a tool in arcpy called [Spatial Join](https://pro.arcgis.com/en/pro-app/tool-reference/analysis/spatial-join.htm). With it, all features inside the input feature will be joined to the polygon.

1. Find the midpoint of the main.
2. Use spatial join to determine if point is inside polygon
3. If yes, update the project serial number equivalent to subdivision code.
