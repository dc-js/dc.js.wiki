# dc.js Frequently Asked Questions
## How do I...?
### **Reuse custom reduce functions?**
dc.js uses [Crossfilter's generic group reduce](https://github.com/square/crossfilter/wiki/API-Reference#group_reduce) to let you specify initialize, add, and remove functions for custom aggregation of groups. Typically, these are anonymous inline functions with field names hardcoded, but you can instead  [use a closure to return such a function with custom parameters](https://github.com/dc-js/dc.js/issues/563#issuecomment-39503927).

### **Tell whether my groups are functioning correctly / whether my input data is good?**
Set a breakpoint on the chart initialization, after the groups are created. Run `group.all()` in the debug console and see whether the keys and values make sense.

### **Filter the data before it's charted?** 
(E.g. to completely remove empty groups, or create a cumulative line chart or bar chart.)
There are two ways to do this.  
 1. The more elegant way is to use the [`.data()` function](https://github.com/dc-js/dc.js/blob/master/web/docs/api-latest.md#datacallback).  However, this currently won't work with charts that use `.data()` internally, which is most of them; see [#584](https://github.com/dc-js/dc.js/issues/584).
 2. The less elegant way is to create a "fake group".  E.g. you can create a cumulative group based on another group like this: 

```
var group = {
   all:function () {
    var cumulate = 0;
    var g = [];
    _group.all().forEach(function(d,i) {
      cumulate += d.value;
      g.push({key:d.key,value:cumulate})
    });
    return g;
   }
 };
```
(thanks Xavier Dutoit!)

## Why...?
### **Is the data returned from `d3.csv` or `d3.json` undefined?**
Make sure you are using the data within the callback from the function. These functions return immediately and the data will not be defined outside of the callback. Once the data fetch and parsing has been done, the callback will be called.

### **Are my bars one pixel wide?**
Check that you have set `.xUnits` on your chart. The parameter should be [one of the `dc.units`](https://github.com/dc-js/dc.js/blob/master/web/docs/api-latest.md#dcunitsintegers) helpers.

### **Does everything break after a call to `.xAxis`??**
`xAxis` returns an axis object which is not the chart. 

