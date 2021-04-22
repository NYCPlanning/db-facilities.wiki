## Python
1. Ingest dataset using custom function
    + Filter dataset if filters are straightforward, an example of this is filtering state data by county.
    + Clean any fields as much as is necessary to use them as inputs in geocoding functions
2. Use decorators to geocode as much as possible
    + If BBL exists, use function BL
    + If BIN exists, use function BN
    + If house number, street name, borough and/or zipcode exist, pass into 1B directly
    + If address, borough and/or zipcode exist, pass into parse address then into 1B directly
    + If no address, bin, and bbl info exist, pass without geocoding

## SQL
1. Do source-specific manipulations in SQL to create the table _{dataset}
    + Map source data fields directly to facdb fields 
        * facname
        * factype
        * datasource
        * facsubgrp
        * opname
        * optype
        * overagency
        * capacity
        * captype
        * proptype
    + Include any filtering that is not straightforward in python
2. Combine records from  _{dataset} tables together into single table.
    + Standardize across datasets
        * opname
        * overagency
    + Assign values by taking from cleaned Geosupport inputs or from lookup tables
        * boro
        * addressnum
        * streetname
        * address
        * city
        * zipcode
        * bin
        * bbl
        * facgroup
        * facdomain
        * servarea
        * opabbrev - lookup with opname (opname should be standardized)
        * overabbrev - lookup with overagency (overagency should be standardized, need to decide if we should take Green Book standard)
        * overlevel
    + Assign geographic attributes and check that values are consistent across a record (need to decide logic about when we take from Geosupport versus source, and which Geosupport functions have priority)
        * addressnum
        * streetname
        * address
        * city
        * zipcode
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

