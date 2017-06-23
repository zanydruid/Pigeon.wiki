# Initial Design June 21 2017#
## Division Design ##
There are four major divisions in Pigeon.
* Inventory
* Customer
* Sales
* Logistics

#### Inventory ####
1. CRUD (batch create, return...)
2. Statistic (storage, ratio, value...)

#### Customer ####
1. CRUD
2. Statistic (active number, total consumption...)

#### Sales ####
1. CRUD (create orders from item...)
2. Payment track

#### Logistics ####
1. CRUD (sort by criteria before create...)
2. Track

## Architecture ##
Implement micro-services to separate each division.

### reference doc ###
http://microservices.io/patterns/microservices.html