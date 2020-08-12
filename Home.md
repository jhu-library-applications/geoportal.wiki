Welcome to the geoportal wiki!


## Workflow: Convert MARC files to Geoportal files

This is a preliminary workflow to convert MARC metadata for historic and print maps into JSON metadata according to the [GeoBlacklight 1.0 Metadata Schema](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.md). At this time, this workflow is intended for single maps without parent-child relationships or layer ids. This workflow also does not have an explicit step to convert URLs from MARC metadata into references, since the location of digital images will vary according to local needs. UUID identifiers can be generated for items through this workflow if needed. 

Manual review and work will still be needed to create complete metadata under this process, but hopefully this workflow will be useful in three aspects:
* The ability to verify names of creators, publishers, and contributors from MARC metadata.
* The ability to convert geographic subject headings into hierarchical GeoNames.
* A conversion process that automates tasks when possible, but still allows for manual review and editing in a basic spreadsheet. 

There are seven steps to this conversion process:
1. Batch edit coordinates using MarcEditor
2. Validate names in the 100 and 700s fields against the Library of Congress Name Authority File using MarcEditor
3. Convert .mrc batch file to .csv format using Python
4. Clean up CSV with cleanUpExtractedMarc.py
5. Preliminarily convert LCNAF headings to GeoNames
6. Manually complete and review records
7. Convert completed CSV to JSON