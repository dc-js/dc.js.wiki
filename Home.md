# dc.js
JavaScript Library for Multi-Dimensional Charting

dc.js is a multi-dimensional charting library built to work natively with crossfilter and rendered using d3.js. 

* [Release Notes](http://github.com/dc-js/dc.js/releases/)
* [Roadmap](wiki/Roadmap)
* [Example Site](http://dc-js.github.com/dc.js/)
* [API Reference - Stable](https://github.com/dc-js/dc.js/blob/master/web/docs/api-1.6.0.md)
* [API Reference - Master](https://github.com/dc-js/dc.js/blob/master/web/docs/api-latest.md)
* [Frequently Asked Questions](https://github.com/dc-js/dc.js/wiki/FAQ)
* [User Group](https://groups.google.com/forum/?fromgroups#!forum/dc-js-user-group) (a.k.a. "mailing list") - the best place to post your questions :) _Group contributions wanted!_
* [dc.js on StackOverflow](http://stackoverflow.com/questions/tagged/dc.js) - we've got a good little crowd of helpful people there, too.

## Dependencies

dc.js depends on the following javascript libraries to function properly.
* [d3.js](https://github.com/mbostock/d3)
* [crossfilter.js](https://github.com/square/crossfilter)

## Where to get dc.js
* [Latest dc.js from master branch](https://github.com/dc-js/dc.js)
* [Tagged stable version](https://github.com/dc-js/dc.js/tags)

## CDN location
```
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.0/dc.js
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.0/dc.min.js
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.0/dc.css
```
Please do not use github.io as a CDN unless you need the bleeding-edge features, as it is not
stable (and GitHub doesn't like you doing that).  In particular, we are sorry to report that `nickqizhu.github.io/dc.js/*` went away when we transfered the project to dc-js.github.io.

If you really must use github.io as a CDN, be aware that they intentionally set the MIME type to text, so it isn't going to work in a lot of places.  Those URLs are:
```
http://dc-js.github.io/dc.js/js/dc.js
http://dc-js.github.io/dc.js/css/dc.css
```


## Examples contributed by community
* [Morocco's 2016 Budget analysis by Anass Bensrhir ](http://labs.bolddata.net/#detailed-tab)
* [Nashville Building Permit Mashup by Chris Vincent](http://cmvee.github.io/Nashville-Building-Permits/)
* [Sales Opportunities Dashboard](https://vida.io/documents/AS7wSdfQWAdzPbZYN)
* [Twitter Analytics Dashboard](https://vida.io/documents/qcNqZk8oRMPCdFHg9)
* [Snack Dashboard by Jeroen Ooms](http://jeroenooms.github.io/dashboard/snack/)
* [Example by Eamonn O'Loughlin](http://arcane-coast-3553.herokuapp.com/sna/visual)
* [2nd Example by Eamonn O'Loughlin](http://frozen-hollows-5121.herokuapp.com/)
* [Example by Evan Wheeler](http://bl.ocks.org/ewheeler/5354775)
* [Public Accounts of Canada 2009-2012 by Ted Strauss](http://tedstrauss.github.io/expenditures/)
* [Stock Market Selection Strategy by Lon Riesberg](http://www.acrodatics.com)
* [Earthquake Data Discovery by d3noob](http://bl.ocks.org/d3noob/6077996)
* [Signal Analysis on S&P 500 using dc.js & crossfilter by @timelyportfolio](http://timelyportfolio.github.io/rCharts_crossfilter_dcjs/signal_slidify_withcumul.html)
* [Explore New Zealand Youth Court Data by Blair Nilsson](http://nzyouthcourt.meteor.com/)
* [Texas Death Row visualization by Joe Nudell](http://joenoodles.com/2013/7/texecutions)
* [UC System Campuses : Revenue & Expense Trends by Sara Quigley] (http://saraquigley.github.io/uc-trends/)
* [Ireland's Property Price Register by Colm McDonnell] (http://colmmcdonnell.github.io/ppr/)
* [World Innovation Forum Kuala Lumpur (WIF-KL 2013) Social Media Analytics by Cawcah] (http://s.cawcah.com/wifkl2013)
* [Dancing Data Business Dashboard by David Foster](http://www.dancingdata.co.uk)
* [World GeoJSON Example by Thomas Whitaker](http://tw22.host.cs.st-andrews.ac.uk/meeting/coalcanada.html)
* [Scoring the European Parliament by Xavier Dutoit](http://www.score-ep.org/)
* [Members of the Lower House of the Parliament of India by Rajesh Verma](http://www.datafootprints.com/loksabha/)
* [dc.js in IPython Notebooks](https://bitbucket.org/hrojas/dc.js-in-ipython-notebooks) by David Rojas
* [Startup Founder Demographics](http://dataviz.pitchbook.com/founders/)
* [Simple Tag Based Filtering](http://jsfiddle.net/jackstouffer/13gecj9s/)
* [Epistat - Belgian Infectious Diseases](https://epistat.wiv-isp.be/)
* [USA Mortality Data - Top Causes of Death by State](https://www.infino.me/usa-mortality)
* [Dive into the Lending Club Data](http://100mdeep.com/), by Clement Miglietti

## Books and Tutorials
* [D3 Tips and Tricks (Free-$0.99)](https://leanpub.com/D3-Tips-and-Tricks)
* Data Visualization with D3.js Cookbook - [Amazon](http://www.amazon.com/dp/178216216X/), [Safari](http://my.safaribooksonline.com/9781782162162?cid=packt-cat-readnow-9781782162162), [Barnes & Noble](http://www.barnesandnoble.com/s/?keyword=Data+Visualization+with+D3.js+Cookbook), [O'Reilly](http://shop.oreilly.com/product/9781782162162.do)
* [Tutorial Part 1](http://www.codeproject.com/Articles/693841/Making-Dashboards-with-Dc-js-Part-1-Using-Crossfil), [Tutorial Part 2](http://www.codeproject.com/Articles/697043/Making-Dashboards-with-Dc-js-Part-2-Graphing), [Tutorial Part 3](http://www.codeproject.com/Articles/703261/Making-Dashboards-with-Dc-js-Part-3-Tips-and-Trick), [Tutorial Part 4](http://www.codeproject.com/Articles/709735/Making-Dashboards-with-Dc-js-Part-4-Style)
* [dc.js and Leaflet Untappd Tutorial](https://github.com/austinlyons/dcjs-leaflet-untappd), by Austin Lyons

## Optimizing & Performance Tuning
* [Read about ](https://github.com/dc-js/dc.js/wiki/Optimization-and-Performance-Tuning) tips on how to increase number of records, decrease latency and general optimization tricks.