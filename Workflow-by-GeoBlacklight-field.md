
|Field name       |URI                  |CSV column name|[Step 1](https://github.com/mjanowiecki/geoportal/wiki/1.-Batch-edit-coordinates)   |[Step 2](https://github.com/mjanowiecki/geoportal/wiki/2.-Validate-names-in-MARC)   |[Step 3](https://github.com/mjanowiecki/geoportal/wiki/3.-Convert-MARC-files-to-a-CSV)   |[Step 4](https://github.com/mjanowiecki/geoportal/wiki/4.-Clean-up-CSV-metadata)   |[Step 5](https://github.com/mjanowiecki/geoportal/wiki/5.-Convert-LCSH-headings-to-GeoNames)   |[Step 6](https://github.com/mjanowiecki/geoportal/wiki/6.-Manually-complete-and-review-records)   |Step 7   |
|-----------------|---------------------|---------------|---------|---------|---------|---------|---------|---------|---------|
|Bounding Box     |solr_geom            |bounding_box   |         |         |         |         |         |         |         |
|Description      |dc_description_s     |description    |         |         |         |         |         |         |         |
|Format           |dc_format_s          |format         |         |         |         |         |         |         |         |
|Geometry Type    |layer_geom_type_s    |geom_type      |         |         |         |         |         |         |         |
|Identifier       |dc_identifier_s      |N/A.           |         |         |         |         |         |         |         |
|Provenance       |dct_provenance_s     |N/A            |         |         |         |         |         |         |         |
|Rights           |dc_rights_s          |rights         |         |         |         |         |         |         |         |
|Schema Version   |geoblacklight_version|N/A            |         |         |         |         |         |         |         |
|Slug             |layer_slug_s         |layer_slug     |         |         |         |         |         |         |         |
|Spatial Coverage |dct_spatial_sm       |spatial        |         |         |         |         |         |         |         |
|Subject          |dc_subject_sm        |subject        |         |         |         |         |         |         |         |  
|Title            |dc_title_s           |title          |         |         |         |         |         |         |         |
|Type             |dc_type_s            |type           |         |         |         |         |         |         |         |
|Creator          |dc_creator_sm        |creators       |         |         |         |         |         |         |         |
|Date Issued      |dct_issued_s         |date_issued    |         |         |         |         |         |         |         |
|Is Part Of       |dct_isPartOf_sm      |isPartOf       |         |         |         |         |         |         |         |
|Language         |dc_language_sm       |language       |         |         |         |         |         |         |         |
|Layer ID*        |layer_id_s           |layer_id       |         |         |         |         |         |         |         |
|Publisher        |dc_publisher_sm      |publisher      |         |         |         |         |         |         |         |
|References       |dct_references_s     |references     |         |         |         |         |         |         |         |
|Solr Year        |solr_year_i          |solr_year      |         |         |         |         |         |         |         |
|Source*          |dc_source_sm         |source         |         |         |         |         |         |         |         |
|Suppressed       |suppressed_b         |suppressed     |         |         |         |         |         |         |         |
|Temporal Coverage|dct_temporal_sm     |temporal       |         |         |         |         |         |         |         |


*This workflow assumes that there are no parent/child relationships

*This workflow assumes that these are scanned maps and will not have layer ids

*Since references to the digital images will vary across institutions, this step will not be covered in this workflow
