# dc.js
JavaScript Library for Multi-Dimensional Charting

dc.js is a multi-dimensional charting library built to work natively with crossfilter and rendered using d3.js. 

* [Example Site](http://dc-js.github.com/dc.js/)
* [Changelog](https://github.com/dc-js/dc.js/blob/develop/Changelog.md)
* [Frequently Asked Questions](https://github.com/dc-js/dc.js/wiki/FAQ)
* [v4.0 API Reference](http://dc-js.github.io/dc.js/docs/html/) <sup>([markdown](https://github.com/dc-js/dc.js/blob/master/docs/api-latest.md))</sup> <sup>([last - v3.1.9](https://github.com/dc-js/dc.js/blob/master/docs/old-api-docs/api-3.1.9.md))</sup>
* [dc.js on StackOverflow](http://stackoverflow.com/questions/tagged/dc.js) - ask questions and get help
* [User Group](https://groups.google.com/forum/?fromgroups#!forum/dc-js-user-group) ("mailing list") - for discussion and longer topics
* [GitHub Issues](https://github.com/dc-js/dc.js/issues) - for bug reports and feature requests. 

*Please direct questions and support requests to Stack Overflow or the user group. When posting to Stack Overflow, use the* `[dc.js]` *and/or* `[crossfilter]` *tags - other tags are likely to draw unwanted attention.*

Get help faster with a working example! Fork these to get started:<br>
[blank jsFiddle](https://jsfiddle.net/gordonwoodhull/rL82bguk/1) - [example jsFiddle](https://jsfiddle.net/gordonwoodhull/5ztavmjy/2) - [blank bl.ock](https://blockbuilder.org/gordonwoodhull/f6bab3d2f5b34018548207014b4056bf) - [example bl.ock](https://blockbuilder.org/gordonwoodhull/bcf9eaa0bfc2c84373cffac06d5755e5)

## Dependencies

dc.js depends on the following javascript libraries to function properly.
* [d3.js](https://github.com/d3/d3)
* [crossfilter.js](https://github.com/square/crossfilter)

## Where to get dc.js
* [Latest dc.js from master branch](https://github.com/dc-js/dc.js)
* [Tagged stable version](https://github.com/dc-js/dc.js/tags)

## Versioning
Version 4.* is compatible with d3 versions 4 and 5. It is not compatible with IE. Use dc.js 3.* if you need IE support, or use dc.js 2.* if you need compatibility with d3 version 3.


## CDN location

```
https://unpkg.com/dc@4/dist/dc.js
https://unpkg.com/dc@4/dist/style/dc.css
```

or copy the latest links from [CDNJS](https://cdnjs.com/libraries/dc)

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
    * [Motorcycle riders' performance comparison](https://marioalberich.com/motoviz/), by Mario Alberich
    * [Buscador de plazas de la RPT de la Junta de Andalucía](https://davidfunci.neocities.org/rptja/), by David Reyes López
* **Vida.io**
    * [Sales Opportunities Dashboard](https://vida.io/documents/AS7wSdfQWAdzPbZYN)
    * [Twitter Analytics Dashboard](https://vida.io/documents/qcNqZk8oRMPCdFHg9)
* **Bl.ocks.org**
    * [Emergency cases in Rwanda](http://bl.ocks.org/ewheeler/5354775), by Evan Wheeler
    * [Earthquake Data Discovery](http://bl.ocks.org/d3noob/6077996), by d3noob
* **Github.io**
    * [UC System Campuses : Revenue & Expense Trends](http://saraquigley.github.io/uc-trends/), by Sara Quigley
    * [IMDb Ratings Chart](http://diegostrubolini.github.io/infovis/imdb-reviews), by Diego Strubolini
    * [Signal Analysis on S&P 500](http://timelyportfolio.github.io/rCharts_crossfilter_dcjs/signal_slidify_withcumul.html), by @timelyportfolio
    * [Public Accounts of Canada](http://tedstrauss.github.io/expenditures/), by Ted Strauss
    * [Ireland's Property Price Register](http://colmmcdonnell.github.io/ppr/), by Colm McDonnell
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