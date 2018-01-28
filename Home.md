# Project Overview: Skylax

## Project Name:
The Project Name: “Skylax” is chosen with reference to the german name of Scylax of Caryanda (Greek: Σκύλαξ ο Καρυανδεύς) who was a renowned Greek explorer and writer of the late 6th and early 5th centuries BCE. (source: Wikipedia).

## Use cases:
1. Land change detection 

 Skylax can be used to detect land changes, as e.g. deforestation or building of new structures. Therefore you need to load in satellite images of different date and compare them by the use of fading images' opacity for example. This function supports the mapping of: 
 * Land cover development
 * Classification and change maps
 * Environmental analysis
 * Irrigated landscape mapping
 * Carbon Storage and Avoidance
 * Yield determination 
 * Soils and Fertility Analysis
 * And other accurate assessment of geophysical parameters
2. Insurance Industry
 
Skylax can be used to detect and prove damages in the aftermath of natural phenomena. For example agriculture damages after flooding can be analyzed by calculating differences in vegetation indices of satellite images. 

## System Architecture:
![system_architecture](https://user-images.githubusercontent.com/13851077/31639008-db859b68-b2d6-11e7-9c7d-cb7d173c572b.png)

### Actual components:
 - Clients: any Browser
 - Load Balancer: nginx Server (as reverse proxy)
 - CDN: nodejs Server (static content (HTML + Javascript))
 - Processing: golang Server (API for Maps + Search + Processing)
 - External Datasource: provided Datasource or AWS S3 Bucket.

### Advantages of the Architecture: 
 - Load balancing
 - Processing scalable
 - CDN scaling independent from Processing

## Translation of Functional Requirements:
see Appendix A.


## UI Mockups / UI Diagram:
![mainmockup](https://user-images.githubusercontent.com/13851077/31866807-6378788a-b785-11e7-9477-8cec1989539d.jpeg)

![ui-diagram](https://user-images.githubusercontent.com/13851077/31866811-7c10cca8-b785-11e7-8d42-97b43b9f7bab.jpeg)


## Technologies:
### Development:
 - [yarn](https://yarnpkg.com/lang/en/)
 - Github

### client-side:
 - jquery + AJAX
 - (Vue.js)
 - Bootstrap
 - Leaflet

### server-side:
 - [nginx Proxy Server](https://nginx.org/)
 - [Nodejs Server](https://nodejs.org/)
   - [Express Middleware](http://expressjs.com/)
   - [Pug HTML Parser]()
   - (...)
 - [golang Server](https://golang.org/)
   - general framework: [gorilla](http://www.gorillatoolkit.org/)
   - data format conversion + map cropping: [go-gdal](https://github.com/ksshannon/go-gdal)
   - caching: [go-cache](https://github.com/patrickmn/go-cache) and/or [groupcache](https://github.com/golang/groupcache)
   - (...)
 - (...)

## Risks:
- Performance of GDAL conversion from jpeg to Map Tiles is unknown
- Using golang for WMS even possible?
- Performance of Leaflet? Using Map Tiles removes any control on loading the Data.
- How performant is search directly on fs? Database with Metadata needed to have needed response time?
- Implementation of **F01080** still TBD

## Appendix A:
[product_specification_skylax.pdf](https://github.com/ling-js/skylax/files/1671402/product_specification_skylax.pdf)

[Manual_Skylax.pdf](https://github.com/ling-js/skylax/files/1671254/Manual_Skylax.pdf)