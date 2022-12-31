# OpenType Format

OpenType is basically TrueType, but more featureful.

Some data might be stored in legacy font properties, but it's recommended to use the OpenType tables

# Important Tables

## cmap

Converts character codes to glyph index.

## GSUB

Provides substitution for certain glyphs.

## GPOS

Provides position data for the glyphs

## OS/2

This is onw of the most important tables for the project, as it provides exact metrics for most of what we want, or at least when fonts bother to include the info.