This page defines some jargon associated with using and maintaining Atlascope. Some of the terms are specific to LMEC's instance of Atlascope for Massachusetts. You can learn more about urban atlases from our library research guides for [Boston](https://guides.bpl.org/urban-atlases)= or [other Massachusetts cities and towns](https://guides.bpl.org/mass-urban-atlases).

### ARK identifiers

LMEC mints a unique [ARK identifier](https://arks.org/) for each atlas layer that we publish in Atlascope. ARK IDs designate each atlas layer as a unique digital resource. In Atlascope, ARK IDs also serve as a stable, unique identifier that specifies each layer's [XYZ tile endpoint](#xyz-tiles).

### Bibliocommons

[Bibliocommons](https://bpl.bibliocommons.com/), the BPL's public access catalog, contains most of the physical atlas volumes represented in Atlascope. Atlases held by the BPL have a [MARC record](https://www.loc.gov/marc/umb/um01to06.html) containing complete bibliographic information. Atlases that are represented in Atlascope but held by other institutions (such as the State Library of Massachusetts) are discoverable in [LMEC's Digital Collections portal](https://collections.leventhalmap.org/), but not in Bibliocommons.

### Coverage

Coverage refers to the geographical areas represented by historic urban atlases. When we say, for instance, that we've "increased coverage for Atlascope," it means we've added a new town or atlas. See also [volume extents](#volume-extents).

### Georeferencing

Georeferencing refers to the creation of the spatial data required to overlay digitized images of maps in geographic space. You can [read more about georeferencing at LMEC's website](https://www.leventhalmap.org/projects/digital-projects/georeferencing/).

### Geotransformation

LMEC uses the term "geotransformation" to describe the entire process of creating a layer for Atlascope, from turning the physical [volume](#volume) into a digital resource all the way to stitching together different plates via mosaiquing.

### IIIF

[IIIF](https://iiif.io/), short for the "International image interoperability protocol," is a standardized framework for transferring digital images. It's widely used by libraries and museums, including BPL and LMEC. All of the maps in Atlascope are IIIF-compliant, which means they have a corresponding digital resource in LMEC Digital Collections, viewable from the "Bibliographic information" tab in Atlascope.

### Mosaic

In Atlascope, a "mosaic" refers to a single geospatial file that has been created from multiple georeferenced maps. LMEC outputs maps in [XYZ format](#xyz-tiles), although we create individual `GeoTIFF` files for each map along the way. Currently, Atlascope does not allow downloading `GeoTIFFs`; instead, use the XYZ endpoint and export to GeoTIFF in a geographic information system software of your choice.

### Multiple Scale

Some single atlases include overlapping coverage of an area at multiple scales. Because of their overlapping extent, these are treated as distinct digital atlas objects and are assigned unique ARK IDs.

### Plate Boundaries

A GeoJSON file representing the coverage boundaries of each physical plate in an atlas as vector polygons is generated as part of the atlas layer production process. Currently, Atlascope does not support downloads for plate boundary files.

### Volumes

LMEC has derived all of this data from large books in our physical collections. We refer to these books as volumes. In these volumes, pages (or "plates") show different portions of an area. LMEC has [geotransformed](#geotransformation) the plates in each volume together to create an [XYZ tileset](#xyz-tiles) for each volume. You can page through an [example volume book](https://collections.leventhalmap.org/book_viewer/commonwealth:tt44pw76m#1/1) in our Digital Collections.

### Volume Extents

A single `GeoJSON` file is available containing polygons corresponding to each physical volume's coverage boundaries. You can [view and download it here](https://s3.us-east-2.wasabisys.com/urbanatlases/extents/boston-volume-extents.geojson). This `boston-volume-extents.geojson` file represents the current [coverage](#coverage) of Atlascope.

### XYZ Tiles

Atlascope serves atlas layers in "XYZ" format. Typically large in file size, XYZ tiles consist of pre-processed PNG files that have been subdivided into tiles of equal size (usually 256x256 pixels) and . XYZ files are served from a URL like `http://.../Z/X/Y.png`, where `Z` is the zoom level, and `X` and `Y` identify the tile. All Atlascope layers are served in XYZ format and their XYZ endpoint can be accessed from a layer's "Bibliographic information" tab.