### uid

- **Longform Name**: `ID`
- **Description**: Unique ID of the record

### facname

- **Longform Name**: `Facility name`
- **Description**: Name of the facility in proper case as received from the source data

### factype

- **Longform Name**: `Type`
- **Description**: Value representing the specific type of facility, which the most granular category of facilities.  This value is often taken directly from the source data

### facsubgrp

- **Longform Name**: `Subgroup`
- **Description**: Value identifying the subgroup the facility belongs to based on the facility type.  Subgroup values are assigned by DCP

### facgroup

- **Longform Name**: `Group`
- **Description**: Value identifying the group the facility belongs to based on the subgroup

### facdomain

- **Longform Name**: `Domain`
- **Description**: Value identifying the domain the facility belongs to based on the group.  Domain is the broadest categorical grouping

### servarea

- **Longform Name**: `Service area`
- **Description**: Value identifying whether the extent of the area the facility serves is local or regional

### opname

- **Longform Name**: `Operator name`
- **Description**: Name of the operating entity

### opabbrev

- **Longform Name**: `Operator acronym`
- **Description**: Abbreviation for the operating entity

### optype

- **Longform Name**: `Operator type`
- **Description**: Indicates whether the operating entity is public or non-public

### overagency

- **Longform Name**: `Oversight agency name`
- **Description**: Value identifying the domain the facility belongs to based on the group.  Domain is the broadest categorical grouping

### overabbrev

- **Longform Name**: `Oversight agency acronym`
- **Description**: Abbreviation for the oversight agency

### overlevel

- **Longform Name**: `Oversight level`
- **Description**: The level of government of the oversight agency: City, State, City-State, Federal, or Non-public Oversight

### capacity

- **Longform Name**: `Capacity`
- **Description**: How many of capacity type/unit the facility is intended to hold.

### captype

- **Longform Name**: `Capacity type`
- **Description**: Value representing the unit type of capacity, such as beds, visitors, seats, etc.

### ~~proptype~~
- removed from dataset
- **Longform Name**: `Property type`
- **Description**: x

### addressnum

- **Longform Name**: `House number`
- **Description**: Address number of where the facility is located according to GeoSupport

### streetname

- **Longform Name**: `Street name`
- **Description**: Street name where the facility is located, according to GeoSupport

### address

- **Longform Name**: `Address`
- **Description**: Concatenated value of AddressNumber and StreetName of where the facility is located

### city

- **Longform Name**: `City`
- **Description**: City name where the facility is located according to GeoSupport

### zipcode

- **Longform Name**: `Zipcode`
- **Description**: Zip code of address from GeoSupport

### boro

- **Longform Name**: `Borough`
- **Description**: Full name of the borough the facility is within

### borocode

- **Longform Name**: `Borough Code`
- **Description**: The 1 digit of the borough the facility is within

### bin

- **Longform Name**: `BIN`
- **Description**: BIN value of the building the facility is located in.  If the facility spans multiple buildings only one BIN is reported

### bbl

- **Longform Name**: `BBL`
- **Description**: BBL values for the tax lots the facility is located on.  If the facility spans multiple lots only one BBL is reported

### latitude

- **Longform Name**: `Latitude`
- **Description**: Latitude of the location as returned by Geosupport, or calculated using the coordinates in or geometry from the source data

### longitude

- **Longform Name**: `Longitude`
- **Description**: Longitude of the location as returned by Geosupport, or calculated using the coordinates in or geometry from the source data

### xcoord

- **Longform Name**: `X coord`
- **Description**: X Coordinate of the location as returned by Geosupport, or calculated using the coordinates in or geometry from the source data

### ycoord

- **Longform Name**: `Y coord`
- **Description**: Concatenated value of House Number and Street Name of where the facility is located

### cd

- **Longform Name**: `Community district`
- **Description**: Community District the facility is within according to Geosupport

### nta

- **Longform Name**: `NTA code`
- **Description**: Code of the NTA the facility is within according to Geosupport

### council

- **Longform Name**: `Council district`
- **Description**: Council district the facility is within according to Geosupport

### schooldist

- **Longform Name**: `School district`
- **Description**: School district the facility is within according to Geosupport

### policeprect

- **Longform Name**: `Police precinct`
- **Description**: Police precinct the facility is within according to Geosupport

### censtract

- **Longform Name**: `Census tract`
- **Description**: Census tract of the NTA the facility is within according to Geosupport

### datasource

- **Longform Name**: `Source dataset`
- **Description**: Name of the dataset the record came from

### geom

- **Longform Name**: `Geometry`
- **Description**: Spatial data component