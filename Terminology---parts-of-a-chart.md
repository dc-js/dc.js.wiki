This screenshot shows which accessors control which text in a chart.


![labels screenshot](dcjs-labels.png)

([fiddle](https://jsfiddle.net/gordonwoodhull/pbsg41zq/13/))

## Documentation

* [xAxisLabel](https://dc-js.github.io/dc.js/docs/html/CoordinateGridMixin.html#xAxisLabel__anchor)
* [yAxisLabel](https://dc-js.github.io/dc.js/docs/html/CoordinateGridMixin.html#yAxisLabel__anchor)
* [label](https://dc-js.github.io/dc.js/docs/html/BaseMixin.html#label__anchor)
* [title](https://dc-js.github.io/dc.js/docs/html/BaseMixin.html#title__anchor)

To change axis labels, first get the axis object using [.xAxis()](https://dc-js.github.io/dc.js/docs/html/CoordinateGridMixin.html#xAxis__anchor) or [.yAxis()](https://dc-js.github.io/dc.js/docs/html/CoordinateGridMixin.html#yAxis__anchor). Then use `.tickFormat()` or [other d3-axis methods](https://github.com/d3/d3/blob/master/API.md#axes-d3-axis) to change the text. [Be sure to do this in a separate statement](https://github.com/dc-js/dc.js/wiki/FAQ#why-does-everything-break-after-a-call-to-xaxis-or-yaxis) or confusion can result.