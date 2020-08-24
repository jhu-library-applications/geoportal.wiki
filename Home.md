
## Workflow: Convert MARC files to GeoBlacklight Metadata files

This is a preliminary workflow to convert MARC metadata for historic and print maps into JSON metadata according to the [GeoBlacklight 1.0 Metadata Schema](https://github.com/geoblacklight/geoblacklight/blob/master/schema/geoblacklight-schema.md). At this time, this workflow is intended for single maps without parent-child relationships or layer ids. This workflow also does not have an explicit step to convert URLs from MARC metadata into references, since the location of digital images will vary according to local needs. UUID identifiers can be generated for items through this workflow if needed. 

Manual review and work will still be needed to create complete metadata under this process, but hopefully this workflow will be useful in three aspects:
* The ability to verify names of creators, publishers, and contributors from MARC metadata against the [Library of Congress Name Authority File](https://id.loc.gov/authorities/names.html).
* The ability to convert geographic [Library of Congress Subject Headings](https://id.loc.gov/authorities/subjects.html) into hierarchical [GeoNames](https://www.geonames.org/).
* A conversion process that automates tasks when possible, but still allows for manual review and editing in a basic spreadsheet.

This workflow mainly relies on MarcEdit and Python scripts. The scripts can be found in this repository. This workflow takes a bundle of MARC files and converts the records to CSV for manual editing, while also incorporating steps to normalize data. Once editing to the CSV is completed, the CSV can be converted to JSON files. 

For details on the workflow for each field, see the workflow by [GeoBlacklight element chart](/mjanowiecki/geoportal/wiki/Workflow-by-GeoBlacklight-element).

There are seven steps to this conversion process:
1. [Batch edit coordinates](https://github.com/mjanowiecki/geoportal/wiki/1.-Batch-edit-coordinates)
2. [Validate names in MARC](https://github.com/mjanowiecki/geoportal/wiki/2.-Validate-names-in-MARC)
3. [Convert MARC fields to a CSV](https://github.com/mjanowiecki/geoportal/wiki/3.-Convert-MARC-files-to-a-CSV)
4. [Clean up CSV metadata](https://github.com/mjanowiecki/geoportal/wiki/4.-Clean-up-CSV-metadata)
5. [Convert LCSH headings to GeoNames](https://github.com/mjanowiecki/geoportal/wiki/5.-Convert-LCSH-headings-to-GeoNames)
6. [Manually complete and review records](https://github.com/mjanowiecki/geoportal/wiki/6.-Manually-complete-and-review-records)
7. [Convert completed CSV to JSON](/mjanowiecki/geoportal/wiki/7.-Convert-completed-CSV-to-JSON)

*** 
**[Go to next step (1. Batch edit coordinates)](/mjanowiecki/geoportal/wiki/1.-Batch-edit-coordinates)&#8594;**
***