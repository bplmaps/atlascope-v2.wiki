# Metadata Schema for Atlascope v2

An Atlascope **instance** represents the configuration necessary for a single Atlascope installation to initialize itself. The instance metadata is located in the required file `/src/config/instance.json`.

## Parameters for `instance.json` file

| Field name | Type   | Required | Description | Example value                                                                                                                       |
| :--------- | ------ | -------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | String | Yes      | Name of     | "Boston"                                                                                                                            |
| `tagline`  | String | Yes      |             | "is a tool for exploring historic urban atlases in metropolitan Boston and telling stories about how places have changed over time" |
|            |        |          |             |                                                                                                                                     |

`name` **required:** e.g. "Boston", "Portland", "Massachusetts"

`tagline` **required**

`geographicCoverage` **required**: common language description of area covered, e.g. “Boston and its inner suburbs”

`institutionalSponsor` e.g. “Leventhal Map & Education Center”

`defaultStartLocation` **required**: object containing the following:

- `name` **required** e.g. “BPL” for “Start at BPL”
- `center` **required** coordinate array
- `zoom` **required** zoom integer
- `overlayLayerId` **required** the `id` of a layer where the initial view should start

`historicLayersFootprintFile` **required** fully-qualified URL to a GeoJSON file with the extents of each historic layer

`referenceLayers` **required** array of additional layers to show, such as Modern Streets or Aerial

`baseURL` **required** the base URL of the deployed instance

## Historic layers footprints file

The `historicLayersFootprintFile` should point to a GeoJSON file consisting of Polygon or MultiPolygon objects, each of which should be the outer extent of a single atlas layer’s coverage. Each object should have the following `properties`

`identifier` **required:** a unique, opaque identifier for the layer

`publisherShort` string: a truncated version of the publisher- e.g., “Sanborn”, “Hopkins”

`year` **required** integer**:** Year which is primarily depicted by the atlas layer

`bibliographicEntry`: text, with markdown, for the full bibliographic entry in whatever format is preferred, e.g. `_Atlas of Middlesex County_, vol. 2., (O. H. Richards, 1861).` 

`source` **required:** Link to the map source as an object with the following keys:

- `type`: one of `tilejson`, `xyz`
- `url`: URL endpoint in Wasabi

`catalogPermalink` Permanent link to the catalog record 

`heldBy` : Array of text names for institutional holder(s), e.g. “State Library of Massachusetts”

`plateGeometryFile` : Link to a file, usually called `plates.geojson`, which contains information about the geometry and plate name for each plate within the atlas

`fallbackTitle` string: If you do not want to use `year` as the listing in the drop-down menu, provide an optional fallback title

`fallbackSubtitle` string: If you do not want to use `publisherShort` as the subtitle in the drop-down menu, an optional fallback

`digitalCollectionsPermalink` Permanent link to the original digital collections object, preferably a record for the entire atlas rather than a single plate

`sponsor`: array of objects, each with a required `name` and optional `url` 

Example: `[{"name":"Dover Historical Society", "url": "http://doverhistoricalsociety.org"}, {"name": "Friends of Dover Public Library"}]`

## Protocol for updating Volume extents file

1. Clone the GitHub repository

[[GitHub - bplmaps/lmec-digital-library-metadata: Repository of record for metadata relating to the Leventhal Center's library of digital assets](https://github.com/bplmaps/lmec-digital-library-metadata/tree/main)](https://github.com/bplmaps/lmec-digital-library-metadata/tree/main)

1. Locally edit the `volume-extents.geojson` adding a new layer object to the top of the file. It should contain three properties:
    1. `type`: `"Feature"`
    2. `properties`: this contains an object including all properties specified in Volume extents file metadata schema
    3. `geometry`: hand copy the geometry property directly from the `platesDissolved.geojson` file created during the `allmaps-transform` step of the atlascopify script
2. Push changes to GitHub
3. Run a local copy of Atlascope pointing the `historicLayersFootprintFile` to that raw blob on GitHub
4. Explore the new atlas on the local version of Atlascope and check for inconsistencies. Be sure to check for cartographic issues, performance issues, and metadata issues, including at the tilejson level.
5. if all looks good, copy the volume-extents.geojson that's on GH to Wasabi and the new layer will be fully ingested!

## `tileset.json` file values

- `tilejson`: "2.2.0",
- `name`: e.g., "marblehead 1881",
- `description`: `string` value of " `short name of atlas` ( `author`, `year` )", e.g., “Atlas of Boston Proper (G.M. Hopkins, 1897)”
- `version`: "1.0.0",
- `attribution`: is always "<a href=\"[https://leventhalmap.org/](https://leventhalmap.org/)\">Leventhal Map & Education Center</a> at the <a href=\"[https://bpl.org/](https://bpl.org/)\">Boston Public Library</a>"
- `scheme`: `string` value of "xyz"
- `tiles`: an array containing the XYZ tile endpoint of this layer in Wasabi
- `data`: [[a](https://s3.us-east-2.wasabisys.com/urbanatlases/alk01c0rt/plates.geojson)](https://s3.us-east-2.wasabisys.com/urbanatlases/alk01c0rt/plates.geojson)rray containing `plates.geojson` file endpoint in Wasabi
- `minzoom`: `int` value of 13
- `maxzoom`: `int` value of 20
- `bounds`: array containing bounding box lat/long derived from `plates.geojson` file

## Plate extents file

Each atlas should also have its *own* `plates.geojson` (typically saved somewhere in the same Wasabi directory, and linked to from the `plateGeometryFile` property in the footprints file) that describes the geometry of each plate, and information about the plate. Usually this can be the very same “topology” file which is used during the georeferencing process. It should contain Polygons or MultiPolygons, each of which describes the boundaries of a single plate, and with the following `properties`

`identifier` **required** string: Suffixed from the `identifier` key of the entire atlas. For instance, if the `identifier` **required** string: for the atlas was `ark:/50959/tt44pv907`, then plate 26 could be `ark:/50959/tt44pv907/26`

- For plates containing multiple maps, the suffix will follow a numbering convention in which individuals numbers are suffixed with, e.g., `../1a`, `../1b`
- Letters should be assigned alphabetically from left to right, according to the order in which maps appear on an atlas plate

`name` **required** string: human readable plate name, e.g. “Plate 26”

`imageUri` string: stable IIIF Image API identifier for this item (e.g., https://iiif.digitalcommonwealth.org/iiif/2/commonwealth:1r66mq13h)

`allmapsMapID` string: Allmaps map ID

`digitalCollectionsPermalinkPlate` string: if available at the plate level, URI to the plate in digital collections