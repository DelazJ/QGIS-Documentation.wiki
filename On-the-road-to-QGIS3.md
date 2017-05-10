Ideas to structure the next QGIS documentation generation

## Structure the Supported format chapter

* Place this chapter out of the Vector chapter and make it as first level chapter (near Vector, raster... chapters)
* Would be nice to merge all the sections related to opening data (see https://github.com/qgis/QGIS-Documentation/issues/1088)

## Relation between QGIS Docs and Desktop

* QGIS Desktop relies on full hyperlink to doc page. Because new features are continuously added, current title of sections/chapters can become inappropriate (too restrictive e.g), hence changed --> Risk of a #404 page. Also, due to docs restructuring, sections can move and break links. So, Is that possible to use the internal link of sections (which has actually no reason to get changed)?
* Maintain a list of correspondence between Desktop help buttons and doc webpage (seems that should be done at doc level - https://github.com/qgis/QGIS/pull/4023#discussion_r96844564)
* Given that 2.18 doc will be translatable while 3.x doc will only be released and translated for 3.2 (9-12 months later), it'd be nice to have 2.18 doc follow the 3.x doc structure. Why? To ensure that link will fall back from 

## Update PyQGIS Cookbook and Training manuals

Priority to PyQGIS Cookbook

## Separate release-related documentation from "static" one
See http://osgeo-org.1560.x6.nabble.com/Qgis-community-team-Management-of-release-independent-documents-td5318107.html

## Other improvements (if not done meanwhile)

* New identity of QGIS Website and Documentation
* Add translated rate to QGIS webpage
* Figures numbering
* Fix PDF documentation
* Improve search bar
* Reduce top margin of some section title (level 2 & 3?) and increase font size of some section title (level 4)
* In translated doc, text size and margin, especially in lists, are not the same than english one
* Structure something that ensures QGIS Documentation uses its budget: find missing beats, needs...
