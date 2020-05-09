When customizing dc.js charts to add new behaviors or decorations, it can be useful to know the right selectors for the chart content. Here is an incomplete list; please feel free to edit this page to add other selectors!

For example, if you want to add a click handler to a pie chart slice, you might do:

```js
pieChart.selectAll(`g.pie-slice`).on('click.my-click-event', function(d) {
    console.log('clicked on slice with datum', d);
});
```

Often there's a group element `<g>` which wraps the visual element and other stuff; in those cases, you'll usually want to select the group element using the Selector column for events or annotations, or use the Visual Element selector for stylistic changes.

| Chart | Item | Selector | Visual Element |
| ----- | ---- | -------- | -------------- |
| [dc.barChart](http://dc-js.github.io/dc.js/docs/html/dc.barChart.html) | bar | `rect.bar` |
| [dc.boxPlot](http://dc-js.github.io/dc.js/docs/html/dc.boxPlot.html) | dot | `circle.data` |
|  | dot| `circle.outlierBold` |
|  | dot | `circle.outlier` |
|  | box | `rect.box` |
| [dc.bubbleChart](http://dc-js.github.io/dc.js/docs/html/dc.bubbleChart.html)<br>[dc.bubbleOverlay](http://dc-js.github.io/dc.js/docs/html/dc.bubbleOverlay.html) | bubble | `g.node` | `circle.bubble` |
| [dc.dataTable](https://dc-js.github.io/dc.js/docs/html/dc.dataTable.html) | row | `tr.dc-table-row` |
|  | section header | `tr.dc-table-section` or `tr.dc-table-group` |
|  | cell | `td.dc-table-column` |
|  | column header | `th.dc-table-head` || [dc.heatMap](http://dc-js.github.io/dc.js/docs/html/dc.heatMap.html) | cell/rect | `g.box-group` |`rect.heat-box` |
| [dc.lineChart](http://dc-js.github.io/dc.js/docs/html/dc.lineChart.html) | line | `path.line` |
|  | area fill | `path.area` |
|  | dot | `circle.dot` |
| [dc.pieChart](http://dc-js.github.io/dc.js/docs/html/dc.pieChart.html) | slice | `g.pie-slice` | `g.pie-slice path` |
|  | label | `text.pie-label` |
| [dc.rowChart](http://dc-js.github.io/dc.js/docs/html/dc.rowChart.html) | row | `g.row` | `g.row rect` |
| [dc.scatterPlot](https://dc-js.github.io/dc.js/docs/html/dc.scatterPlot.html) | dot/symbol | `path.symbol` |
