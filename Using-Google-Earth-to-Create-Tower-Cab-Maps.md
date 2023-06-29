## Before You Begin
### Requirements
[Google Earth Pro](https://www.google.com/earth/about/versions/#earth-pro)  
[Python 3](https://www.python.org/downloads/)

### Setup
In the `Layers` tab uncheck `3D Buildings` and `Terrain`. These will distort the imagery. I recommend unchecking the other options as well to reduce clutter.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/818529a0-0792-4925-8d3c-1f804bd05921" width="200em" />

Open the `(template).kml` file in `/vNAS/Tower Cab Maps`. This file structure should appear in the `Places` tab:
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/55c9c251-31a6-4108-b537-16dfe1873793" width="125em" />


Rename the `(IATA code)` folder accordingly (right-click folder -> `Properties`). For example, if I'm working on the Seattle-Tacoma airport, I'd rename it `SEA`.

Use the search bar in the `Search` tab to go to your airport.


## Drawing a Map
### Handy Controls
To pan the camera use WASD. Pressing R will realign your camera with true north and the zenith. Ctrl+Mouse will rotate the camera in place, Shift+Mouse will rotate the camera relative to a point on the ground.

To edit or rename a polygon or path, right-click it either in the Places tab or on the main map window and click Properties.

### Runways
Click the `runways` folder in `Places` to select it, then click the Add Polygon button above the main map. It's the second button from left. You can also use Ctrl+Shift+G.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/0531a7b8-f6e6-4345-b6a1-4a518d030fa2" width="150em" />

Click to place points around the runway surface. If runways intersect you can outline both with one polygon.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/69d9d4c2-7f5c-4043-84de-4c5468e1587a" width="100em" />

The name of the polygons doesn't matter for runways, so you can leave the name as is. To make it easier to work with I recommend adjusting the color/opacity in the `Style, Color` tab of the New Polygon window. These settings won't affect the final map in CRC, so you can style it however works best for you. Here's an example of settings I like:
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/edca7550-2813-4141-9464-abbacd9bf298" width="400em" />

### Taxiways
The procedure for outlining taxiways is the same as for runways. While `make_map.py` recognizes an "apron" folder, I prefer to use "taxiway" for all non-runway airport surfaces. Features in a "taxiway" folder will automatically be given a lower zIndex than structures and runways, i.e. they're drawn under buildings and runways. Because of this make sure features in a "taxiway" folder overlap runways and structures slightly in order for there to be a clean transition between surfaces with no gaps.

Sometimes an airport surface has "holes" in it. Here's an example at KGEG:
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/a98773b6-d3ae-405f-9546-8e6a5fa8ee32" width="200em" />

When I outline the taxiway, the polygon ends up including this hole.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/282f2e3b-3cec-4397-8f31-1277bbf26476" width="200em" />

To cut out the hole, add another polygon outlining the hole. Name the main taxiway polygon "outer" and the polygon representing the hole "inner". When `make_map.py` sees a polygon named "outer" followed by polygons named "inner", it will treat all "inner"s as holes in the "outer".
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/6ec29c47-a344-4f89-aea7-9f4c56d8103f" width="200em" />
<img src="https://github.com/zseartcc/Facility-Files/assets/63885870/dd0a32ac-af2c-4d82-b675-8c4180da8ebf" width="75em" />

### Structures
Outline structures/buildings with polygons. In `/ZSE 6. Internal Facility Files/VRC Airport Diagrams` are the KML files used to create the old airport diagrams for VRC. Many of these have buildings drawn as polygons already, so you can copy the structures over from there, if able.

### Hold Short Lines
Next to the Add Polygon button is the Add Path button. Use paths to trace hold short bars and movement area boundaries. For movement area boundaries, place paths in the `yellowpaint` folder that *doesn't* have a description. This will give those lines the default thickness of 1. For hold short bars, place the paths in the `yellowpaint` folder that has "thickness: 2" in its description.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/6de918c0-10f8-4563-990d-952234b5fa49" width="100em" />

### Runway Markings
Outline runway markings with polygons, cutting out holes as needed (same as with taxiways). Place these polygons in the `whitepaint` folder. I typically only outline the runway numbers, piano keys, and the bar at the runway threshold (if there is one). If there is a displaced threshold I also outline the chevrons at the "top" of the displaced threshold, along the runway threshold. More runway marking could be outlined, but sometimes it ends up looking cluttered. Additionally, the satellite imagery is high enough quality that if you wanted a more realistic/accurate airport diagram you could just use the satellite imagery by itself. Here's an example from KPDX:
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/af6a0a20-160f-43ee-b5ce-58ac1b89ff87" width="200em" />

## Generating the Map
### Exporting
Once you're done drawing the map, right-click the main folder (with the IATA code as its title) and press Save Place As. You can also left-click the folder to select it then press Ctrl+S. *Make sure to save as a KML file, not a KMZ.*

### Generating
In `/vNAS/Tower Cab Maps` run `make_map.py`. It will ask you to select the KML file you exported. Unless an error occurred, it should process the KML file and respond with "Complete!".

### Adding to CRC
If the airport doesn't yet have a tower cab map, add the generated GeoJSON file as a video map on the data admin page. Title it `[IATA code]__Tower Cab Map` (e.g. `PDX__Tower Cab Map`). Note there are two underscores. Also tag it with the IATA code and `(cab)`. In the facility select the tower cab map as the Video Map in Tower Cab Configuration.

If the airport already has a tower cab map, just go to the existing video map and upload the new GeoJSON file.


## Additional Notes
### Folder Names
`make_map.py` recognizes the following folders names and will automatically give features in them a color and zIndex
- whitepaint: #ffffff, 6
- yellowpaint: #fff56e, 5
- structure": #808080, 4
- apron: #d1d1d1, 3
- runway: #545454, 2
- taxiway: #a6a6a6, 1

Any folders with names other than these will be given a default color of #ffffff and a zIndex of 100. Also, you can have multiple folders with the same name.

### Modifying Folder's Properties
You can modify a folder's properties by including the properties as well-formed JSON in a folder's description in Google Earth.
<br/><img src="https://github.com/zseartcc/Facility-Files/assets/63885870/9d66cb54-b8f1-49b7-a4da-f5a378cd664f" width="200em"/>

The properties are added after a color and zIndex are automatically given, so including a "color" or "zIndex" in the description will overwrite these values.

### Blank Names
Try to avoid leaving folders and features with blank names. I'm pretty sure I've accounted for this in `make_map.py`, but I'm sure I missed some exception.