
|Field name       |CSV column   |[Step 1](https://github.com/mjanowiecki/geoportal/wiki/1.-Batch-edit-coordinates)   |[Step 2](https://github.com/mjanowiecki/geoportal/wiki/2.-Validate-names-in-MARC)   |[Step 3](https://github.com/mjanowiecki/geoportal/wiki/3.-Convert-MARC-files-to-a-CSV)   |[Step 4](https://github.com/mjanowiecki/geoportal/wiki/4.-Clean-up-CSV-metadata)   |[Step 5](https://github.com/mjanowiecki/geoportal/wiki/5.-Convert-LCSH-headings-to-GeoNames)   |[Step 6](https://github.com/mjanowiecki/geoportal/wiki/6.-Manually-complete-and-review-records)   |Step 7   |
|-----------------|---------------|---------|---------|---------|---------|---------|---------|---------|
|Bounding Box     |bounding_box   |Transform|         |Extract  |         |         |Complete |Reorder  |
|Description      |description    |         |         |Extract  |         |         |Review   |         |
|Format           |format         |         |         |         |         |         |         |         |
|Geometry Type    |geom_type      |         |         |Complete |         |         |         |         |
|Identifier       |N/A            |         |         |         |         |         |         |         |
|Provenance       |N/A            |         |         |         |         |         |         |         |
|Rights           |rights         |         |         |Complete |         |         |         |         |
|Schema Version   |N/A            |         |         |         |         |         |         |         |
|Slug             |layer_slug     |         |         |         |         |         |         |         |
|Spatial Coverage |spatial        |         |         |Extract  |         |Transform|Review   |         |
|Subject          |subject        |         |         |         |         |         |Complete |         |  
|Title            |title          |         |         |Extract  |Clean-up |         |Review   |         |
|Type             |type           |         |         |         |Complete |         |         |         |
|Creator          |creators       |         |Validate |Extract  |Clean-up |         |Complete |         |
|Date Issued      |date_issued    |         |         |         |         |         |         |         |
|Is Part Of       |isPartOf       |         |         |         |         |         |         |         |
|Language         |language       |         |         |Extract  |         |         |Review   |         |
|Layer ID*        |layer_id       |         |         |         |         |         |         |         |
|Publisher        |publisher      |         |Validate |Extract  |Clean-up |         |Complete |         |
|References       |references     |         |         |         |         |         |         |         |
|Solr Year        |solr_year      |         |         |         |         |         |         |         |
|Source*          |source         |         |         |         |         |         |         |         |
|Suppressed       |suppressed     |         |         |         |Complete |         |         |         |
|Temporal Coverage|temporal       |         |         |         |         |         |         |         |


*This workflow assumes that there are no parent/child relationships

*This workflow assumes that these are scanned maps and will not have layer ids

*Since references to the digital images will vary across institutions, this step will not be covered in this workflow
