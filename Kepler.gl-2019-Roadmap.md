
**Author: Shan He**

**Date: 01/28/2019**

### Table of Contents

-   [Background][1]
-   [Vision Statement][2]
-   [Milestones][3]
-   [Features][4]
    - [Milestone 1. Performance and Ubiquitous][5]
        - [Performance Improvement][6]
            - [GPU data filtering integration](#-gpu-data-filtering-integration)
            - [GPU aggregation layer integration](#-gpu-aggregation-layer-integration)
        - [Easy Sharing and Embedding][7]
            - [Better image export](#-better-image-export)
            - [Save / share map via URL](#-save--share-map-via-url)
            - [Load data directly from an URL](#-load-data-directly-from-an-url)
            - [Publish kepler.gl to cdn](#-publish-keplergl-to-cdn)
            - [kepler.gl for jupyter notebook](#-keplergl-for-jupyter-notebook)
            - [Embed an interactive map as HTML](#-embed-an-interactive-map-as-html)
            - [Share directly to social media](#-share-directly-to-social-media)
            - [Export map as a video](#-export-map-as-a-video)
            - [Export map as a gif](#-export-map-as-a-gif)
        - [Documentation][8]
            - [Contribution Guidelines for GitHub community](#-contribution-guidelines-for-github-community)
            - [Publish public roadmap](#-publish-public-roadmap)
            - [Add Q&A and best practices](#-add-qa-and-best-practices)
            - [Add API Documentations](#-add-api-documentations)
    - [Milestone 2. Advancing Geo-analytics][9]
        - [Geo Operations][10]
            - [Allow drawing on map to create paths and polygons](#-allow-drawing-on-map-to-create-paths-and-polygons)
            - [Allow filtering by geo boundaries](#-allow-filtering-by-geo-boundaries)
            - [Able to highlight an area](#-able-to-highlight-an-area)
            - [Allow connecting points based on sequence](#-allow-connecting-points-based-on-sequence)
            - [Aggregate points by geo-boundaries](#-aggregate-points-by-geo-boundaries)
        - [Advanced Layers][11]
            - [H3 aggregation in hexbin layer](#-h3-aggregation-in-hexbin-layer)
            - [Add edge bundling layer](#-add-edge-bundling-layer)
            - [Add Arrow layer](#-add-arrow-layer)
            - [Add traffic animation layer](#-add-traffic-animation-layer)
    - [Milestone 3. Improving Usability][12]
        - [Layer][13]
            - [Allow layer annotations](#-allow-layer-annotations)
            - [Customize color scale and palette](#-customize-color-scale-and-palette)
            - [Allow opacity by value](#-allow-opacity-by-value)
            - [Allow duplicating a layer](#-allow-duplicating-a-layer)
        - [Filter][14]
            - [Allow playback on other filter types](#-allow-playback-on-other-filter-types)
            - [Allow filter per layer](#-allow-filter-per-layer)
        - [Interaction][15]
            - [More tooltip settings](#-more-tooltip-settings)
            - [More Brushing settings](#-more-brushing-settings)
        - [Base Map][16]
            - [Allow loading base map tiles from a custom tile server](#-allow-loading-base-map-tiles-from-a-custom-tile-server)
        - [Framework][17]
            - [Export data util functions](#-export-data-util-functions)
            - [Allow UI customization](#-allow-ui-customization)
            - [Provide backend connector](#-provide-backend-connector)
    - [Milestone 4. Data Integration][18]
        - [File Upload][19]
            - [Increase upload dataset limit](#-increase-upload-dataset-limit)
            - [Support shapefile](#-support-shapefile)
            - [Support vector tile](#-support-vector-tile)
            - [Support KML](#-support-kml)
        - [Data Manipulation][20]
            - [Allow spatial joining](#-allow-spatial-joining)
            - [Allow editing data types](#-allow-editing-data-types)
        - [Location Data Integration][21]
            - [Load spatial data using 3rd party API](#-load-spatial-data-using-3rd-party-api)
            - [Read Movement data](#-read-movement-data)
-   [Backlogs][22]



# Background

Kepler.gl has attracted great interests following its launch 8 months ago. It has 100k unique users to this day and used by engineers from Airbnb, Google sidewalk lab, UNICEF etc.  People spent an average of 8 minutes on kepler.gl. The majority of our users are data scientist/analysts, software engineers, GIS specialist, and academic researchers. They are impressed by its ease of use, speed, and the beautiful visualizations. Many people also mentioned that the arc layer, 3d hexagon, and time animations are unique features that they love the most.

Among the potential areas that we can improve on, performance came as the top issue. Many mentioned UI lagging when handling large dataset. Another universal requested function is the ability to save and share maps or embed an interactive map on a web page. For usability, people often compare kepler.gl to Carto, ArcGIS, they requested many useful features on top of the existing layer, filter and interaction options. They also wish to integrate other data types into kepler.gl or it connects to different databases.

There are many opportunities ahead, and we want to plan our 2019 roadmap based on all the feedback we got from people using kepler.gl. This roadmap includes all the items we want to work on for 2019. We are excited to release it to the public so that everyone can contribute to kepler.gl and help us achieve our goals.

# Vision Statement

For the next 6 months, we want to move the development of kepler.gl along 4 main themes: Performance & Ubiquitous, Advancing geo-analytics, Improving Usability and Data Integration. We will utilize GPU to accelerate filtering and aggregation, make it easy to save/share/embed kepler.gl and create kepler.gl plugins for tableau and jypyter notebook. To further establish kepler.gl as an advanced geo-analytics tool, we will implement essential geo operations such as drawing,  filtering/aggregation by geo-boundaries, add new layers including edge bundling and trip animation layer for advanced visualization. We will also address many enhancements to the usability of layers, filters, and interactions. Finally, we plan to support data manipulation such as spatial joining and integrate location services for geocoding and routing.

To encourage external contribution,  we also plan to add contribution guidelines and publish our roadmap. We will add more documentation and framework API to help people use kepler.gl as a framework.

# Milestones

[Milestone 1. Performance and Ubiquitous][5]

Jan 1 2019 - Feb 28 2019

[Milestone 2.  Advancing geo-analytics][9]

Mar 1 2019 - Apr 30 2019

[Milestone 3. Improving Usability][12]

Mar 1 2019 - Jun 30 2019

[Milestone 4. Data Integration][18]

Jul 1 2019 - Aug 30 2019

![timeline](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/timeline.png)


# Features


| **Priority**   |      <img src="https://img.shields.io/badge/-P0-red.svg?style=flat-square&colorB=rgba(177,0,38,0.8)" alt="P0" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-P1-orange.svg?style=flat-square&colorB=rgb(253,141,60)" alt="P1" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-P2-yellow.svg?style=flat-square&colorB=rgb(254,217,118)" alt="P2" style="vertical-align: text-top;"/>      |
|------------|:-------------|
| **Scope**  |  <img src="https://img.shields.io/badge/-large-blue.svg?style=flat-square&colorB=rgba(1,102,94,0.9)" alt="large" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-medium-green.svg?style=flat-square&colorB=rgb(90,174,100)" alt="medium" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-small-yellowgreen.svg?style=flat-square&colorB=rgb(166,216,90)" alt="small" style="vertical-align: text-top;"/> |
| **Status** |    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> <img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/>   |

<img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>
<img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/>
<img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/>

## Milestone 1. Performance and Ubiquitous

### Performance Improvement

One of kepler.gl’s strong competitive edge is its ability to process and visualize a large amount of data, fast, inside the browser. That’s not to say we are doing everything right. We see complaints about the app crashing, lags during filtering, aggregation and domain calculation. Most of it is because we are still processing large array of data in CPU. In this milestone, we will focus on improving performance in two areas: dynamic filtering and grid aggregation.

To resolve rendering lags caused by expensive CPU computation during dynamic filtering, we will move some of the filtering logic to GPU, using deck.gl’s customized filtering shader module. To improve aggregation speed, we will also integrate with deck.gl’s GPU grid aggregation layer.

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-large" style="vertical-align: text-top"/> GPU data filtering integration
    <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/328)

    CPU filtering causes lagging on large datasets, especially during time playback. We will move dynamic data filtering logic into the GPU side, using customized shader modules by deck.gl ([data-filter-rfc](https://github.com/uber/deck.gl/blob/master/dev-docs/RFCs/v6.0/data-filter-rfc.md)). This will not apply to all filters, only the filters that require constant updates: time filter and range slider.

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> GPU aggregation layer integration

    <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/329)

    ![GPU Aggregation Grid](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/gpu_grid.gif)

    * Work with the deck.gl team to add [GPU accelerated aggregation](https://docs.google.com/document/d/1wqwZItMiQR14CuXVDKlc0akRDCYfxB8aALru9i_gEHY/edit#) [[rfc: GPU Aggregation enhancements](https://github.com/uber/deck.gl/blob/master/dev-docs/RFCs/v7.x/gpu-aggregation-enhancements.md)] in grid layer.

    * GPU Aggregation can only perform `MIN`, `MAX`, `SUM` and `MEAN` calculation. For other aggregation modes - `Median` and `Mode` we will fall back to CPU aggregation.

    * We also need to fall back to CPU aggregation for color domain calculation, because it is not possible to access GPU aggregation result from javascript.

    * We propose to use web worker to execute CPU aggregation in the background, avoid UI lagging, and notify the UI of its progress.

    * We also need a switch between GPU aggregation and CPU aggregation based on layer configuration.

### Easy Sharing and Embedding

The top category of requests from our users is around the ability to easy share and embed their map. People also want to export the animation as a gif or video. Most of our users are data scientist and analyst, they want to be able to user kepler.gl inside their most familiar set of toolings such as tableau and jupyter notebook.

For this milestone, we aim to add more functions around exporting and sharing through a range of channels. We will also branch out to other popular data science tools - tableau and juypter, and provide kepler.gl plugins.

* #### <img src="https://img.shields.io/badge/P0-small-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(166,216,90)" alt="P0-small" style="vertical-align: text-top;"/> Better image export
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/326)

    * Fix image export silently fail

    * Allow exporting bigger resolution images

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgba(1,102,94,0.9)" alt="P0-large" style="vertical-align: text-top;"/> Save / share map via URL
    <img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/263)

  One of the top requests from our users is the ability to share their maps with a simple URL. Sharing should a simple feature if we have a backend to store people’s data. However, kepler.gl is an open source project, and its demo app is a client-side only application where data stays in the browser. In fact, many users think it is crucial that kepler.gl doesn’t store any data for privacy reasons. In order to allow users to share their map / data with others, while at the same time staying away from using our own data storage,  we will use Dropbox as a 3rd-party data storage, and store map data / config on users private Dropbox account. Users who opt-in to share their maps with others will need a Dropbox account and manage who can access their maps by sharing the URL with others.

    * Load map and config from 3rd party data storage (dropbox)

    * Save config and data to a 3rd party data storage  (dropbox)

    * Save map to a URL with params of data / config location

    * Share map via URL

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Load data directly from an URL
    <img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/> | [RFC](https://github.com/uber/kepler.gl/pull/260/files)

  This feature will enable a user to add data to kepler.gl by entering a remote URL linking to raw data, bypassing the 250mb file upload limit. The URL can either contain data in json or csv format or contain the exported kepler.gl config json. A user can also add to kepler.gl/#/demo a`?mapUrl=` query string, kepler.gl will automatically load data upon loading. This will allow user to share their map with others by uploading a kepler.gl config json to gist or any other domain that CORS policy is defined.

    * Allow adding data from a provided URL in the UI.

    * Allow automatically load data with ?mapUrl= query string.

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Publish kepler.gl to cdn
    <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/332)

  Publish a kepler.gl bundle to cdn and automatically upgrade with every deploy. This will allow creating examples in codepen, exporting static map without inlining all source code.

    * Add build script to create a umd bundle

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> kepler.gl for jupyter notebook
    <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/pull/285)

  ![Kepler.gl for Jupyter Notebook](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/jupyter.gif)

    * Publish a kepler.gl for Jupyter python package to load kepler.gl inside Jupyter notebook.

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgba(1,102,94,0.9)" alt="P0-large" style="vertical-align: text-top;"/> Embed an interactive map as HTML
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/327)

    * In the demo app, we will allow export the current map as a single HTML with links to js in CDN. User has options to either hydrate data and config into the sample or export data/config as a separate JSON file.

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Share directly to social media

    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Save map as a URL

    * Create a snapshot of the map

    * Compose a tweet using twitter API

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Export map as a video
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * While time playback is enabled, allow exporting the animation as video sequences. They can be imported into AfterEffects or use FFmpeg to output videos.

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Export map as a gif
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * While time playback is enabled, allow exporting the animation as a gif

### Documentation

  We will publish our roadmap and contribution guidelines, add API documentation and a build system to automatically generate the documentation website.

* #### <img src="https://img.shields.io/badge/P0-small-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(166,216,90)" alt="P0-small" style="vertical-align: text-top;"/> Contribution Guidelines for GitHub community
    <img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/>

    * Publish contribution.md on Github

* #### <img src="https://img.shields.io/badge/P0-small-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(166,216,90)" alt="P0-small" style="vertical-align: text-top;"/> Publish public roadmap
    <img src="https://img.shields.io/badge/-delivered-green.svg?style=flat-square" alt="small" style="vertical-align: text-top;"/>

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Add Q&A and best practices
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Add API Documentations
    <img src="https://img.shields.io/badge/-in_progress-blue.svg?style=flat-square" alt="medium" style="vertical-align: text-top;"/> | [**RFC**](https://github.com/uber/kepler.gl/issues/325)

    * Write API Documentations on how to use the framework

    * Use Documentation.js to automatically generate

## Milestone 2. Advancing Geo-analytics

### Geo Operations

Many users compare kepler.gl to Carto or ArcGIS.  Both apps offer extensive geospatial data operations such as buffering, clipping, aggregating by Geo. For this milestone, we will start adding basic geo operations to kepler.gl including free draw, filter by geometry, connect points to create path and aggregation by geo polygon.

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgba(1,102,94,0.9)" alt="P0-large" style="vertical-align: text-top;"/> Allow drawing on map to create paths and polygons
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  ![Free Draw](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/free_draw.png)

    * Use [nebula.gl](https://neb.gl/#/) to allow a user to freely draw on the map and create polygons and paths. New geometries will be added to a geometry filter.

    * Add UI to guide drawing process (Need UI/UX design). Confirm closing polygon, and edit polygon waypoints.

    * In the drawing UI, allow a user to select layers to be filtered by the new geometry

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgba(1,102,94,0.9)" alt="P0-large" style="vertical-align: text-top;"/> Allow filtering by geo boundaries
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow an option to ‘filter points by polygon’ in point layer, select polygons inside a Geojson layer or a polygon drew by the user to filter by.

    * Use turf.js to filter points inside or outside of the selected polygon.

    * Allow an option to filter arcs/lines by whether it begins or end inside the polygon.

* #### <img src="https://img.shields.io/badge/P1-large-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgba(1,102,94,0.9)" alt="P1-large" style="vertical-align: text-top;"/> Able to highlight an area
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * After a user draws a polygon on the map, allow selection of layers to highlight features contained by that polygon.

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Allow connecting points based on sequence
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow selection of a unique identifier (uuid, name, etc.) and a sequence indicator (timestamp, index) to join points into a collection of paths.

    * Create a new layer with the created paths

* #### <img src="https://img.shields.io/badge/P0-large-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgba(1,102,94,0.9)" alt="P0-large" style="vertical-align: text-top;"/> Aggregate points by geo-boundaries
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  ![Aggregate points by Geo](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/geo_aggregate.png)

  Besides grid and hexbin, another most used aggregation style is by geo-boundaries such as country, state and county boundary. Adding to our existing aggregation layer, we will create a new polygon aggregation layer that aggregates points by polygon, it will provide a similar set of aggregation options the grid/hex layer provides.

    * Allow selection of point columns and polygon dataset to aggregating points by polygons.

    * The aggregation count will be appended to the polygon datasets

### Advanced Layers

Besides layers with basic primitives, we are invested in bringing more advanced geo-visualization layer types into kepler.gl including edge bundling, arrows, and traffic animation. Each of which is proven to be effective in visualizing origin-destination tuples, movement flows and usually takes days of coding by an expert visualization engineer.

* #### <img src="https://img.shields.io/badge/P0-small-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(166,216,90)" alt="P0-small" style="vertical-align: text-top;"/> H3 aggregation in hexbin layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    *  Allow h3 aggregation in hexbin layer

    * Add hex_id to each hexagon

    * Allow download aggregation results

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Add edge bundling layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  Arcs and lines are important visual primitives to encode origin-destination visualizations. However, when data gets too large, these visualizations can become unreadable, hiding away underlying patterns. Edge-bundling has been used to reduce visual clutter. To enhance the arc and line layer, we will use the [Multilevel Agglomerative Edge Bundling ](http://yifanhu.net/PUB/edge_bundling.pdf)method presented in [this paper](http://yifanhu.net/PUB/edge_bundling.pdf). Based on the javascript implementation in [mingle](https://github.com/philogb/mingle).

  ![Edge Bundling](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/edge_bundling.png)

    * Add an edge bundling layer to bundle lines together

    * Add curve and delta slider to control bundle results

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> Add Arrow layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  Add arrows to indicate directions. Arrow can be added to arc and line layer or as a separate layer type.

  ![Arrow Layer](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/arrow_layer.png)

    * Option to display arrow at the target of the arc and line, with a list of arrow shape for selection and slider to adjust arrow size.

    * Add a arow layer which takes origin lat, origin lng and azimuth as inputs for its primitives.

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Add traffic animation layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  Deck.gl trip layer is probably the most popular layer so far. To support trip animation in kepler.gl, we will add a trip layer into it and allow customize animation.

  ![Trip Layer](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/trip_layer.png)

    * Add [trip animation layer](http://deck.gl/#/examples/custom-layers/trip-routes) to animate paths from a sequence of points

    * Need to specify latitude, longitude, group by (id, uuid) and the timestamp column

    * Add a slider to adjust the tail length, add color by option

    * Automatically display a time playback slider when a trip layer is created

## Milestone 3. Improving Usability

We will improve the usability of layers, filters, and interactions based on frequently requested features by our user, such as customize color scale, filter per layer and more freedom in brushing interaction. We will also allow adding customize tile sources to the base map.

### Layer

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Allow layer annotations
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow adding annotations to polygon layer, at the centroid

    * Allow marking freely on a layer to add annotations

* #### <img src="https://img.shields.io/badge/P0-small-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(166,216,90)" alt="P0-small" style="vertical-align: text-top;"/> Customize color scale and palette
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

  ![Enter Custom Palatte](https://d1a3f4spazzrp4.cloudfront.net/kepler.gl/wiki/roadmap/custom_palatte.png)

    * Allow inputting value & range for each assigned color

    * Add log and Jenkins natural break scale

    * Allow inputting custom color palette

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> Allow opacity by value
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> Allow duplicating a layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

### Filter

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Allow playback on other filter types
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Add playback on range slider

* #### <img src="https://img.shields.io/badge/P1-large-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgba(1,102,94,0.9)" alt="P1-large" style="vertical-align: text-top;"/> Allow filter per layer
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow applying filters to all layers or selected layers

    * Allow applying filters to each split map panel

### Interaction

* #### <img src="https://img.shields.io/badge/P2-small-red.svg?style=flat-square&colorA=rgb(254,217,118)&colorB=rgb(166,216,90)" alt="P2-small" style="vertical-align: text-top;"/> More tooltip settings
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow customize tooltip order

    * Allow customize tooltip based on layer

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> More Brushing settings
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow select brush of origin or / target

    * Allow selection of layers for brushing

### Base Map

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Allow loading base map tiles from a custom tile server
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow a user to upload a Mapbox style J (with links to custom tile server)

    * Dynamically request tile-based data

### Framework

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> Export data util functions
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

* #### <img src="https://img.shields.io/badge/P1-small-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(166,216,90)" alt="P1-small" style="vertical-align: text-top;"/> Allow UI customization
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow config ui-state to customize the UI (e.g. hiding certain panels)

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Provide backend connector
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

## Milestone 4. Data Integration

Kepler.gl’s drag and drop CSV/JSON upload is easy and intuitive, however, users often have to struggle with the 250 MB upload limit while process and convert their data into the 2 supported format. A commonly performed data processing is to join a Geojson file containing geometry data with a CSV file containing metric data for each geometry. City planners and GIS specialists work with Shapefiles most of the time instead of Geojson. They often need to write scripts to run location services such as Google API or OSRM to perform geocoding or routing. As a result, in order to further eliminate data processing steps before uploading to kepler.gl, we will add functions to perform spatial joining, geocoding and routing. More file format - shapefile, KML, and vector tiles will be allowed to upload to kepler.gl, and a user can edit inferred data types after uploading data to kepler.gl.

### File Upload

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Increase upload dataset limit
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Upload file larger than 250 MB using the binary buffer

    * Re-construct string or JSON from the binary buffer

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Support shapefile
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow drag & drop shapefiles (multiple file types)

    * Config shapefile into kepler.gl data format

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Support vector tile
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow drag & drop vector tile

    * Config vector tile into kepler.gl data format

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Support KML
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Allow drag & drop KML

    * Config KML into kepler.gl data format

### Data Manipulation

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Allow spatial joining
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Add joining algorithm based on different joining types (left, right, inner, outer)

    * Add UI to select features and unique columns to be joined on

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Allow editing data types
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Add UI to the data table to allow re-assign data type

    * Process data based on the new type, display error when failed

### Location Data Integration

* #### <img src="https://img.shields.io/badge/P0-medium-red.svg?style=flat-square&colorA=rgba(177,0,38,0.8)&colorB=rgb(90,174,97)" alt="P0-medium" style="vertical-align: text-top;"/> Load spatial data using 3rd party API
    <img src="https://img.shields.io/badge/-not_started-lightgrey.svg?style=flat-square" alt="large" style="vertical-align: text-top;"/>

    * Geocoding with Google API

    * Routing with OSRM

* #### <img src="https://img.shields.io/badge/P1-medium-red.svg?style=flat-square&colorA=rgb(253,141,60)&colorB=rgb(90,174,97)" alt="P1-medium" style="vertical-align: text-top;"/> Read Movement data

# Backlogs

### File upload

* Upload a template then upload data

* Automatically assign visual channel field to reserved column names

### Advanced Layers

* H3 aggregation in hexbin layer

* Contour layer

### Filters

* Time filter playback based on the time span

[1]: #background
[2]: #vision-statement
[3]: #milestones
[4]: #features
[5]: #milestone-1-performance-and-ubiquitous
[6]: #performance-improvement
[7]: #easy-sharing-and-embedding
[8]: #documentation
[9]: #milestone-2-advancing-geo-analytics
[10]: #geo-operations
[11]: #advanced-layers
[12]: #milestone-3-improving-usability
[13]: #layer
[14]: #filter
[15]: #interaction
[16]: #base-map
[17]: #framework
[18]: #milestone-4-data-integration
[19]: #file-upload
[20]: #data-manipulation
[21]: #location-data-integration
[22]: #backlogs
