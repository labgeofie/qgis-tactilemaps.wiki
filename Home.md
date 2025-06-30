# Tactile Maps
Tactile Maps is a QGIS plugin with plugin with useful processing tools for
creating maps for the blind.

Currently, it includes 5 algorithms:
- Compute scale.
- Scale vector layer.
- Extract edges.
- Write Braille.
- Rasterize.

It was created for the *Laboratorio de Geociencias* of the *Facultad de
Ingeniería del Ejército, Universidad de la Defensa*, Argentina, under the
*Proyecto de Desarrollo Tecnológico Y Social (PDTS–FIE): Mapas táctiles
geográficos (3D) con fines educativos para personas con discapacidad visual*
project.

## Compute scale
Compute the scale denominator for a map, from an extent.

The extent input must have a projected CRS.

The width and height of the map are assumed in tenths of millimeters.

The extent input can be extended by a margin percentage.

The scale denominator can be rounded to a multiple.

This algorithm returns a vector layer with the extent adjusted for the computed scale.

The scale denominator number is also an output of the algorithm, and will be in
a field of the computed extent layer.

## Scale vector layer
Scale a vector layer, from an extent layer, by a scale denominator number.

The extent layer and the scale are typically the outputs of the Compute scale algorithm.

Output layer will be scaled to the origin of coordinates of the EPSG:3857 Coordinates Reference System (CRS), and will measure the size of the map to
print, in tenths of milimeter.

EPSG:3857 CRS will be assigned to the output layer, without reprojecting it.

## Extract edges
Extract the edges of polygon layer geometries and create new polygons with the
edges buffered to fill a width.

The width of the output polygon must be expressed in tenths of milimiter.

A new "h" attribute will be filled with the standard height (as per Documentos
técnicos de la Comisión Braille Española - Documento técnico B 1: Parámetros dimensionales del braille) to be rasterized.

## Write Braille
Write a text in Braille.

The text will be written with the origin point at X=0, Y=0, in the EPSG:3857 coordinate system, using tenths of milimeters as units of standard dimensions.

The output will have a single feature with a multipolygon geometry.

If the text contains unimplemented characters, a warning is issued and the
cells containing those characters are left empty.

An "h" attribute is filled with the standard height to be rasterized.

## Rasterize map
Rasterize polygon layers by a field value.

All layers must have the same CRS and a field with the value to be rasterized.

All units are assumed in tenths of milimeter.

Raster output will be burned with zero values where no polygon is present.

Elevation borders will be smoothed with a Gaussian filter.
