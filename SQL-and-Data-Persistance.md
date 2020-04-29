## Common User fields

### Address

Fields needed for address to scale

* street_line_1 varchar(100)
* street_line_2 varchar(100)
* street_line_3 varchar(100)
* city varchar(100)
* state/provenance (FK)
* country (FK)
* postal_code varchar(10)

I am having the the states and countries as their own tables because I can use it to create drop-down lists easier on the front end. It also creates a safety net around users passing in invalid data in those fields.