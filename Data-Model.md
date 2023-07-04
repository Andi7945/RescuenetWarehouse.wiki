# Data Model
## Tables
### Item
* id
* name
* rescue net id
* image path
* description
* weight
* []expiring dates
* operational status
* manufacturer
* brand
* type
* supplier
* website
* sku
* value
* notes
* totalAmount
* []signs
  * UN Number
  * image path
  * instructions
  * remarks
  * sds path
  * []other documents

### Container
* id
* name
* type
* image path
* sequential build
* module destination
* current location

### Assignments
* item id
* container id
* count