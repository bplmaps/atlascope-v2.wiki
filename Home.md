# Metadata Schema for Atlascope v2

An Atlascope **instance** represents the configuration necessary for a single Atlascope installation to initialize itself. The instance metadata is located in the required file `/src/config/instance.json`.

## Configuring `instance.json` metadata file

‼️ All of these keys are **required** components of the `instance.json` file except for `coverageDescriptiveList`.

| Key                                                                                       | Type         | Description                                                                              | Example value                                                                           |
| :---------------------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `name`                                                                                    | String       | Name of host city                                                                        | "Boston"                                                                                |
| `tagline`                                                                                 | String       | Tagline for instance                                                                     | "is a tool for exploring historic urban atlases in metro Boston"                        |
| `geographicCoverage`                                                                      | String       | Common language description of area covered                                              | "Boston and its inner suburbs"                                                          |
| `institutionalShortName`                                                                  | String       | Maintaining institution name                                                             | "Leventhal Map & Education Center"                                                      |
| `institutionalCredit`                                                                     | String       | Common language institutional credit                                                     | "A project of LMEC"                                                                     |
| [`defaultStartLocation`](#defaultstartlocation-object)                                    | Object       | Object that configure starting location                                                  | [See example](#defaultstartlocation-object)                                             |
| [`historicLayersFootprintsFile`](#required-properties-of-historic-layers-footprints-file) | String (URL) | Fully-qualified URL to a GeoJSON file with the extents of each historic layer            | "https://s3.us-east-2.wasabisys.com/urbanatlases/extents/boston-volume-extents.geojson" |
| [`referenceLayers`](#referencelayers)                                                     | Array        | Array defining base layers for initialization                                            | [See example](#referencelayers)                                                         |
| `baseURL`                                                                                 | String (URL) | Base URL of the deployed instance                                                        | "https://atlascope.org"                                                                 |
| `coverageDescriptiveList`                                                                 | Array        | Optional array for places of interest, stored as object with keys of `name` and `center` | [{"name": "Boston", "center": [-71.07733, 42.34962]}]                                   |

### `defaultStartLocation`

| Key              | Type    | Description                             | Example value                           |
| :--------------- | :------ | :-------------------------------------- | :-------------------------------------- |
| `name`           | String  | Common language start name              | "BPL"                                   |
| `center`         | Array   | Center of start location                | [-71.07733477136398, 42.34962571323688] |
| `zoom`           | Integer | Zoom level                              | 18                                      |
| `overlayLayerId` | String  | `id` of atlas overlay for intialization | "ark:/76611/al7rtfm98"                  |
| `baseLayerId`    | String  | `id` of base map for initialization     | "maptiler-streets"                      |

### `referenceLayers`

[See example array](https://github.com/bplmaps/atlascope-v2/blob/main/src/config/instance.json#L25).

## Required properties of historic layers footprints file

‼️ The key `historicLayersFootprintsFile` **must** have a value of a GeoJSON file endpoint consisting of `Polygon` or `MultiPolygon` objects, each of which should be the outer extent of a single atlas layer’s coverage. Each object should have the following `properties`:

| Key                  | Type              | Required | Description                                                                                    | Example Value                                                                                                                        |
| :------------------- | :---------------- | :------- | :--------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| `identifier`         | String            | Yes      | A unique, opaque identifier for the layer                                                      | "ark:/76611/als97ccxx"                                                                                                               |
| `publisherShort`     | String            | No       | A truncated version of the publisher                                                           | "Walker"                                                                                                                             |
| `year`               | Integer           | Yes      | Year which is primarily depicted by atlas layer                                                | 1896                                                                                                                                 |
| `bibliographicEntry` | String (Markdown) | No       | Full bibliographic entry in the preferred format, in Markdown                                  | "_Atlas, city of Everett, Middlesex County, Massachusetts_ (Geo. H. Walker & Co., 1896)"                                             |
| [`source`](#source)  | Object            | Yes      | Link to the map source as an object with keys `type` and `url`                                 | {"type": "xyz", "url": "https://tiles.arcgis.com/tiles/hGdibHYSPO59RG1h/arcgis/rest/services/orthos2021/MapServer/tile/{z}/{y}/{x}"} |
| `catalogPermalink`   | String (URL)      | No       | Permalink to the catalog record                                                                | "https://collections.leventhalmap.org/search/commonwealth:pz50kj991"                                                                 |
| `heldBy`             | Array             | No       | Array of text names of institution/s holding the map                                           | ["State Library of Massachusetts"]                                                                                                   |
| `plateGeometryFile`  | String (URL)      | No       | Link to a file containing information about  geometry and name for each plate within the atlas | "https://s3.us-east-2.wasabisys.com/urbanatlases/al7rtfm98/plates.geojson"                                                           |
| `fallbackTitle`      | String            | No       | Optional fallback title if not using `year` as the listing in the drop-down menu               | "Fallback title"                                                                                                                     |
| `fallbackSubtitle`   | String            | No       | Optional fallback subtitle if not using `publisherShort` as the subtitle in the drop-down menu | "Fallback subtitle"                                                                                                                  |
| `sponsors`           | Array             | No       | Array of sponsors for the map, stored as object with keys `name` and `url`                     | [{"name":"Dover Historical Society", "url": "http://doverhistoricalsociety.org"}]                                                    |

This file should be saved as `{name}-volume-extents.geojson`; e.g., in Atlascope Boston, the historic layers footprints file is saved as `boston-volume-extents.geojson`.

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

### `source`

‼️ The key `source` of `historicLayersFootprintsFile` **must** have a value of an object containing at least the `type` and `url` keys as described below:

| Key      | Type    | Required | Description              | Example Value                                                            |
| :------- | :------ | :------- | :----------------------- | :----------------------------------------------------------------------- |
| `type`   | String  | Yes      | One of "tilejson", "xyz" | "tilejson"                                                               |
| `url`    | String  | Yes      | URL endpoint             | "https://s3.us-east-2.wasabisys.com/urbanatlases/als97ccxx/tileset.json" |
| `hidden` | Boolean | No       | ???                      | No                                                                       |

### Protocol for updating historic layers footprint file

1. Clone the GitHub repository for 

[[GitHub - bplmaps/lmec-digital-library-metadata: Repository of record for metadata relating to the Leventhal Center's library of digital assets](https://github.com/bplmaps/lmec-digital-library-metadata/tree/main)](https://github.com/bplmaps/lmec-digital-library-metadata/tree/main)

1. Locally edit the `historicLayersFootprintsFile.geojson` adding a new layer object to the top of the file. It should contain three properties:
    1. `type`: `"Feature"`
    2. `properties`: this contains an object including all properties specified in Volume extents file metadata schema
    3. `geometry`: hand copy the geometry property directly from the `platesDissolved.geojson` file created during the `allmaps-transform` step of the [Atlascopify](https://github.com/bplmaps/atlascope-utilities/tree/master/modern-workflow) script
2. Push changes to GitHub
3. Run a local copy of Atlascope pointing the `historicLayersFootprintFile` to that raw blob on GitHub
4. Explore the new atlas on the local version of Atlascope and check for inconsistencies. Be sure to check for cartographic issues, performance issues, and metadata issues, including at the tilejson level.
5. if all looks good, copy the volume-extents.geojson that's on GH to Wasabi and the new layer will be fully ingested!

## Plate extents file

Each atlas should also have its *own* `plates.geojson` (typically saved somewhere in the same Wasabi directory, and linked to from the `plateGeometryFile` property in the footprints file) that describes the geometry of each plate, and information about the plate. Usually this can be the very same “topology” file which is used during the georeferencing process. It should contain Polygons or MultiPolygons, each of which describes the boundaries of a single plate, and with the following `properties`

`identifier` **required** string: Suffixed from the `identifier` key of the entire atlas. For instance, if the `identifier` **required** string: for the atlas was `ark:/50959/tt44pv907`, then plate 26 could be `ark:/50959/tt44pv907/26`

- For plates containing multiple maps, the suffix will follow a numbering convention in which individuals numbers are suffixed with, e.g., `../1a`, `../1b`
- Letters should be assigned alphabetically from left to right, according to the order in which maps appear on an atlas plate

`name` **required** string: human readable plate name, e.g. “Plate 26”

`imageUri` string: stable IIIF Image API identifier for this item (e.g., https://iiif.digitalcommonwealth.org/iiif/2/commonwealth:1r66mq13h)

`allmapsMapID` string: Allmaps map ID

`digitalCollectionsPermalinkPlate` string: if available at the plate level, URI to the plate in digital collections