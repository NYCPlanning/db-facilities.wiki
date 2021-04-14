1. Ingest dataset in python script
Filter dataset if filters are straightforward, an example of this is filtering state data by county.
2. Do source specific manipulations in SQL, such as assigning facility subgroups and filtering that is not straightforward in python.
3. Bring datasets together into single table.
- assign values that are standard across datasets
- normalize values
- assign geographic attributes and check that values are consistent across a record

Passed from source
* facname
* factype
* datasource

Assigned in source specific SQL scripts 
* facsubgrp
* opname
* optype
* overagency
* capacity
* captype
* proptype

Assigned when all sources are brought together in single table
* facgroup
* facdomain
* servarea
* opabbrev - lookup with opname (opname should be standardized)
* overabbrev - lookup with overagency (overagency should be standardized, need to decide if we should take Green Book standard)
* overlevel
* addressnum
* streetname
* address
* city
* zipcode
* boro
* bin
* bbl
* latitude
* longitude
* xcoord
* ycoord
* commboard
* nta
* council
* censtract
* geom