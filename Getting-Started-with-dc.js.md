`

<div id="pie-chart-value" class="chart">
    <span>Value DonutChart</span>
    <a class="reset" href="javascript:pieChartValue.filterAll();dc.redrawAll();" style="display: none;">reset</a>
    <br/><span class="reset" style="display: none;">Current filter: <span class="filter"></span></span>
    <div class="clear"></div>
</div>

<script type="text/javascript">
    var pieChartValue = dc.pieChart("#pie-chart-value")
            .width(250)
            .height(250)
            .radius(100)
            .innerRadius(40)
            .dimension(valueDimension)
            .group(valueGroup)
            .title(function(d) {
                return d.data.key + ": " + d.data.value;
            })
            .renderTitle(true);

    dc.renderAll();
</script>

<div class="clear"></div>

<div>
    <a href="javascript:dc.renderAll();">Render All</a>
    <a href="javascript:dc.filterAll(); dc.renderAll();">Filter All</a>
</div> `