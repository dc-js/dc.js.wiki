# dc.js Frequently Asked Questions
## How do I...?
* **Reuse custom reduce functions?**
dc.js uses [Crossfilter's generic group reduce](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce) to let you specify initialize, add, and remove functions for custom aggregation of groups. Typically, these are anonymous inline functions with field names hardcoded, but you can instead  [use a closure to return such a function with custom parameters](https://github.com/dc-js/dc.js/issues/563#issuecomment-39503927).