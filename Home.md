# dc.js
JavaScript Library for Multi-Dimensional Charting

dc.js is a multi-dimensional charting library built to work natively with crossfilter and rendered using d3.js. 

* [Example Site](http://dc-js.github.com/dc.js/)
* [Changelog](https://github.com/dc-js/dc.js/blob/develop/Changelog.md)
* [Frequently Asked Questions](https://github.com/dc-js/dc.js/wiki/FAQ)
* [v2.0 API Reference](http://dc-js.github.io/dc.js/docs/html/) <sup>([markdown](https://github.com/dc-js/dc.js/blob/master/web/docs/api-latest.md))</sup> <sup>([next - v2.1](https://github.com/dc-js/dc.js/blob/develop/web/docs/api-latest.md))</sup> <sup>([last - v1.7](https://github.com/dc-js/dc.js/blob/master/web/docs/api-1.7.0.md))</sup>
* [dc.js on StackOverflow](http://stackoverflow.com/questions/tagged/dc.js) - ask questions and get help
* [User Group](https://groups.google.com/forum/?fromgroups#!forum/dc-js-user-group) ("mailing list") - for discussion and longer topics
* [GitHub Issues](https://github.com/dc-js/dc.js/issues) - for bug reports and feature requests. 

*Please direct questions and support requests to Stack Overflow or the user group. When posting to Stack Overflow, use the* `[dc.js]` *and/or* `[crossfilter]` *tags - other tags are likely to draw unwanted attention.*

Get help faster with a working example! Fork these to get started:<br>
[example jsFiddle](https://jsfiddle.net/gordonwoodhull/1hbjwxzy/) - [blank jsFiddle](https://jsfiddle.net/gordonwoodhull/kk4j0bzn/) - [example bl.ock](http://blockbuilder.org/gordonwoodhull/ecce8e32d64c662cffd5) - [blank bl.ock](http://blockbuilder.org/gordonwoodhull/9ab997c9a8d7d3380364)

## Dependencies

dc.js depends on the following javascript libraries to function properly.
* [d3.js](https://github.com/mbostock/d3)
* [crossfilter.js](https://github.com/square/crossfilter)

## Where to get dc.js
* [Latest dc.js from master branch](https://github.com/dc-js/dc.js)
* [Tagged stable version](https://github.com/dc-js/dc.js/tags)

## Versioning
Although 1.7.5 is the last stable version, current development is on the 2.0 branch - please try one of the betas, because dc.js 2.0 will be released soon.

## CDN location
Navigate on CDNJS to get the latest 2.0 betas.
```
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.5/dc.js
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.5/dc.min.js
http://cdnjs.cloudflare.com/ajax/libs/dc/1.7.5/dc.css
```
Please do not use github.io as a CDN unless you need the bleeding-edge features, as it is not stable (and GitHub doesn't like you doing that).  In particular, we are sorry to report that `nickqizhu.github.io/dc.js/*` went away when we transferred the project to dc-js.github.io.

If you really must use github.io as a CDN, the URLs are:
```
http://dc-js.github.io/dc.js/js/dc.js
http://dc-js.github.io/dc.js/css/dc.css
```


## Community Examples
* **Applications**
    * [Who will quit the company next?](http://www.demos.donneesbrutes.com/who-will-quit-next), by Mathieu Anderhalt from [Données Brutes](http://www.donneesbrutes.com)
    * [Paleo Climate Proxies Finder](http://climateproxiesfinder.ipsl.fr/), by Patrick Brockmann, Cathy Nangini
    * [Scoring the European Parliament](http://www.score-ep.org/), by Xavier Dutoit
    * [Epistat - Belgian Infectious Diseases](https://epistat.wiv-isp.be/), by Mathias Leroy
    * [Nashville Building Permit Mashup](http://cmvee.github.io/Nashville-Building-Permits/), by Chris Vincent
    * [Morocco's 2016 Budget analysis](http://labs.bolddata.net/#detailed-tab), by Anass Bensrhir
    * [Dive into the Lending Club Data](http://100mdeep.com/), by Clement Miglietti
    * [Stock Market Selection Strategy](http://www.acrodatics.com), by Lon Riesberg
    * [Microbial Pan-genome Analysis and Visualization](http://pangenome.tuebingen.mpg.de/), by Wei Ding
    * [Top Causes of Death by State](https://www.infino.me/usa-mortality), by Cosmo
    * [Startup Founder Demographics](http://dataviz.pitchbook.com/founders/)
    * [Top Products on Reddit](http://vizpro.top/redditproducts.html)
    * [Motorcycle riders' performance comparison](https://marioalberich.com/motoviz/), by Mario Alberich
    * [Presidential Assassination Attempts](http://robertjliguori.blogspot.com/2016/12/crossfilter-example-piechart-rowchart.html), by Robert James Liguori
* **Vida.io**
    * [Sales Opportunities Dashboard](https://vida.io/documents/AS7wSdfQWAdzPbZYN)
    * [Twitter Analytics Dashboard](https://vida.io/documents/qcNqZk8oRMPCdFHg9)
* **Bl.ocks.org**
    * [Emergency cases in Rwanda](http://bl.ocks.org/ewheeler/5354775), by Evan Wheeler
    * [Earthquake Data Discovery](http://bl.ocks.org/d3noob/6077996), by d3noob
* **Github.io**
    * [UC System Campuses : Revenue & Expense Trends] (http://saraquigley.github.io/uc-trends/), by Sara Quigley
    * [IMDb Ratings Chart](http://diegostrubolini.github.io/infovis/imdb-reviews), by Diego Strubolini
    * [Signal Analysis on S&P 500](http://timelyportfolio.github.io/rCharts_crossfilter_dcjs/signal_slidify_withcumul.html), by @timelyportfolio
    * [Public Accounts of Canada](http://tedstrauss.github.io/expenditures/), by Ted Strauss
    * [Ireland's Property Price Register] (http://colmmcdonnell.github.io/ppr/), by Colm McDonnell
    * [Snack Dashboard](http://jeroenooms.github.io/dashboard/snack/), by Jeroen Ooms



## Books and Tutorials
* Data Visualization with D3.js Cookbook, by Nick Qi Zhu - [Amazon](http://www.amazon.com/dp/178216216X/), [Safari](http://my.safaribooksonline.com/9781782162162?cid=packt-cat-readnow-9781782162162), [Barnes & Noble](http://www.barnesandnoble.com/s/?keyword=Data+Visualization+with+D3.js+Cookbook), [O'Reilly](http://shop.oreilly.com/product/9781782162162.do)
* [D3 Tips and Tricks (Free-$0.99)](https://leanpub.com/D3-Tips-and-Tricks)
* codeproject.com dc.js Tutorial [Part 1](http://www.codeproject.com/Articles/693841/Making-Dashboards-with-Dc-js-Part-1-Using-Crossfil), [Part 2](http://www.codeproject.com/Articles/697043/Making-Dashboards-with-Dc-js-Part-2-Graphing), [Part 3](http://www.codeproject.com/Articles/703261/Making-Dashboards-with-Dc-js-Part-3-Tips-and-Trick), [Part 4](http://www.codeproject.com/Articles/709735/Making-Dashboards-with-Dc-js-Part-4-Style), by The Myth
* [dc.js and Leaflet Untappd Tutorial](https://github.com/austinlyons/dcjs-leaflet-untappd), by Austin Lyons
* [Simple Tag Based Filtering](http://jsfiddle.net/jackstouffer/13gecj9s/), by Jack Stouffer
* [dc.js in IPython Notebooks](https://bitbucket.org/hrojas/dc.js-in-ipython-notebooks) by David Rojas

## Optimizing & Performance Tuning
* [Read about ](https://github.com/dc-js/dc.js/wiki/Optimization-and-Performance-Tuning) tips on how to increase number of records, decrease latency and general optimization tricks.