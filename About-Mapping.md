If you do not know how the game maps areas and location points, you may wish to read this section to gain a better understanding of what the game's API mapping functions do and how they interact with mapping library and support add-ons like LibGPS2, MapTables, ZoneTables, POITables, and QuestTables.

# Overview
Basically, ZOS has mapped the ESO game world into a layered hierarchy of areas and location points but this hierarchy is also one that has evolved and changed as the game has matured. Subzones, for example, that existed to support Alliance specific areas, locations, and quests, do not exist anymore. Subzones have been replaced in the mapping hierarchy by Parent and Child Zones. The three entity tables in the game's mapping hierarchy are:
* Maps
* Zones
* Points of Interest (POIs)

Maps are related to Zones by Map Indexes and Zone Identifiers. Remember, indexes can change but identifiers are static so they don't change (very often, if ever). POI tables are related to Zones by Zone Indexes and POI table entries are retrieved by using a POI Index.

Each entity table entry (Maps, Zones, and POIs) is identified by its type. While a Map is a Map and a Zone or POI is a Zone or POI, there is more than one Map-type, more than one Zone-type, and more than one POI-type. In addition, POIs are further defined by a POI "pin-type". POI-type and POI "pin-type" combinations define what a POI is and what a POI does. The game's mapping hierarchy is described in greater detail in the next sections:
# The Map Layer
Is the highest level in the hierarchy. LibGPS2 and MapTables are the library and support add-ons for this layer.

Map table entries are assigned unique Indexes or unique Identifiers. Both are used to access Maps. However, where Map Indexes are consecutive and range from 1 through n (See the "GetNumMaps()" API function), Map Identifiers are not consecutive. Map Identifier values are sparse indices because there are gaps among their numbers. The numeric gaps are there because Map Identifiers refer to fixed relationships between root and area maps, and to their resource Tiles. The only difference between a root (parent?) map and an area (child?) map is that multiple area maps can be nested within a root map.

When the game was first released, there was but one root map and its name was "Tamriel". The Tamriel map was, and remains, mapIndex #1 because it was the first World Map. Now, however, there are four root maps and these four root maps are all located on or within the current World Map that looks like a circular ring and whose name is "The Aurbis" (mapIndex #24). 

"The Aurbis" is the current World Map because its map contains every other Map, Zone, or POI nested within it. If you were to diagram the Map Layer today, it would look like this:
1. "The Aurbis" map (the World Map) which contains:
2. The four root (parent?) maps: the "Artaeum" map, the "Clockwork City" map, the "Cold Harbour" map, and the "Tamriel" map which contain:
3. The remaining (child?) Area maps.
## Map Characteristics
1. World Map: "The Aurbis", mapIndex #24, is the current World Map.
	* Does not have an equivalent Zone Identifier. 
	* Has no location coordinates: X = nil, Y = nil.
2. Root Maps:
	* The Artaeum, Clockwork City, and Cold Harbour root maps.
		* Have equivalent Zone Identifiers.
		* Have location coordinates: X = number, Y = number.
		* May contain Area Maps nested within them.
	* Tamriel root map: mapIndex #1, was the first World Map.
		* Does not have an equivalent Zone Identifier.
		* Has no location coordinates: X = nil, Y = nil.
		* Contains Area Maps nested within it because it was the first World Map.
3. Area Maps:
	* Are contained within one of the root maps. Most Area maps are nested within the "Tamriel" root map.
	* Have equivalent Zone Identifiers. This anomaly lets the game substitute Zone hierarchy for Map hierarchy.
	
Because the "Tamriel" root map used to be a World Map and because the "The Aurbis" map is the current World Map, the game treats these two Maps differently than it does the remaining maps in this layer. For example, top left corner location coordinates for both maps do not exist (e.g. X=nil, Y=nil) and neither of these two maps has an associated Zone Identifier.

As of Elsweyr (100027), there are no game API functions visible to the add-on developer to retrieve the Map Layer hierarchy.
# The Zone Layer
Is the bridge layer between Maps and POIs in the hierarchy. LibGPS2 and ZoneTables are the library and support add-ons for this layer.

Zone table entries are assigned unique Indexes or unique Identifiers. Both are used to access Zones. However, unlike Maps, neither Zone Indexes nor Zone Identifiers contain consecutive numbers; rather, both contain sparse indices with gaps among their numbers. The numeric gaps are there because not every Map has a corresponding Zone, because there are far more zones than there are Maps (e.g. 748 zones versus 36 maps in Elsweyr), and because Zone Identifiers refer to fixed relationships between parent and child zones, and to their resource Tiles.

Zone Indexes are used to access Zones and their nested POI locations. Zone Identifiers are used to identify Parent Zones and to nest Child Zones within their respective Parent. The only difference between a parent and a child zone is that multiple child zones can be nested within a parent zone just as multiple area maps can be nested within a root map.

The wrinkle in the Zone Layer is that both Parent and Child Zones may, or may not, have several Point Of Interest (POI) locations attached to them. The game provides API functions to retrieve POI information from the game's Zone tables by using a Zone Index along with a POI Index.

Unfortunately, the Parent/Child Zone relationships are retrieved from the game's tables by using Zone Identifiers (zoneIds) for both categories; however, the game does provide API functions to convert Zone Indexes to Identifiers and Zone Identifiers to Indexes. This structural conflict causes ZoneTables to use two hierarchy tables for the Zone layer.

The first is for rapid access to POI Layer information and since each POI layer resides solely within a single Zone, this table cares nothing about Maps or any relationships between Zones and Maps. If you were to diagram the Zone/POI Hierarchy today, the diagram would look like this:
1. Zone information which contains:
2. Optional POI information
## Zone Characteristics
1. Zone information:
	* Zone Names.
	* Zone Identifier conversions to link this zone to its corresponding entry in the Zone Hierarchy table.
	* Location coordinates for the top left corner of this Zone.
	* The number of POI locations in this zone. This number can be zero (0).
2. Optional POI information:
	* POI Names.
	* POI levels.
	* POI Starting Text.
	* POI Ending Text.
	* POI pin types define a POI's type and function.
	* POI icon names of graphical files (icon.dds) for display in zones or on maps.
	* Local POI location coordinates as specified by the game
	* Local POI location coordinates as calculated by LibGPS2
	* POI state/status booleans

The second is to define the hierarchical relationships between Maps, Parent Zones and their Child Zones. Because it deals with Map Indexes and Zone Identifiers, this table cares everything about Maps and all relationships between Parent Zones, Child Zones, and Maps. If you were to diagram the Parent/Child Zone Hierarchy today, the diagram would look like this:


* World Map: "The Aurbis", mapIndex #24, the current World Map.
	Does not have an equivalent Parent Zone.
	** Root Maps:
		Currently, there are four root maps. They are: Artaeum, Clockwork City, Cold Harbour, and Tamriel.
		*** Tamriel root map: mapIndex #1, the first World Map.
			Does not have an equivalent Parent Zone.
			Contains (Child) Maps nested within it because it was the first World Map.
			As of Elsweyr, there are no game API functions to retrieve this hierarchy visible to the add-on developer.
	** Parent Zones: are retrieved by zoneIdentifiers; not zoneIndexes. May contain a list of POI entries.
		The Artaeum, Clockwork City, and Cold Harbour root maps have equivalent Parent Zones; Tamriel does not.
		The Maps nested within the Tamriel root map have equivalent Parent Zones. This anomaly substitutes Zone hierarchy for the Map hierarchy of the Tamriel root map.
		*** Child Zones: are retrieved by zoneIdentifiers; not zoneIndexes. May contain a list of POI entries. 
			Groups Child Zones beneath their Parent Zone.
	** Points Of Interest (POIs): may exist for Parent or Child Zones; POIs do not exist for Maps.
		Categorized by POI-type and pin-type.

As of Elsweyr (100027), there are no game API functions to retrieve this hierarchy visible to the add-on developer.
	
## The POI Layer
The POI Layer is where all the fun stuff like dungeons, towns, castles, keeps, farms, and mines are located. POI layer locations are also where the game's quest givers are sited. QuestTables is the support add-on for this layer.

The distinguishing features of a POI table entry are: local (i.e. normalized) location (XY) coordinates; POI typing so you can tell a dungeon from an achievement, a house or a wayshrine; and POI pin typing to further clarify the content of a POI entry.

1. Zone information:
	* Zone Names.
	* Zone Identifier conversions to link this zone to its corresponding entry in the Zone Hierarchy table.
	* Location coordinates for the top left corner of this Zone.
	* The number of POI locations in this zone. This number can be zero (0).
2. Optional POI information:
	* POI Names.
	* POI levels.
	* POI Starting Text.
	* POI Ending Text.
	* POI pin types define a POI's type and function.
	* POI icon names of graphical files (icon.dds) for display in zones or on maps.
	* Local POI location coordinates as specified by the game
	* Local POI location coordinates as calculated by LibGPS2
	* POI state/status booleans

