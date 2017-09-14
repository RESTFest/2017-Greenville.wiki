# HackDay

During the hack day, we’ll focus on tools to help open data projects to improve deployments and hosting and to utilize hypermedia for discoverability and interoperability. Core technologies and standards we will use include [API-in-a-Box](https://github.com/switzersc/api-in-a-box), [Open API Specification](https://github.com/OAI/OpenAPI-Specification/), [Adopta.Agency](http://adopta.agency), [Jekyll](http://jekyllrb.com/), and [Docker](https://docker.com), along with hypermedia formats of your choice.

This year the HackDay is focused on Open Data, and the challenges and opportunities for making open data accessible, usable, and supported by robust (even RESTful) infrastructure. Drawing on open data sets from across the US and the world, as well as the work of the [Open Data Institute](https://theodi.org/), we'll form groups to work on projects that will have a real impact on how we, citizens, engage in our world.

For some background on a few of the challenges and areas ripe for innovation in the open data space, check out [We need to learn how to search the web of data](https://theodi.org/blog/we-need-to-learn-how-to-search-the-web-of-data) from the ODI.

## Project Ideas

### Generate Open API (Swagger) descriptions for data sets dynamically

When we have open data sets that we want to build APIs for, it would be incredibly valuable to generate an Open API description for the API we're creating. With an Open API description, we can immediately have the benefit of having a described and documented API and also begin to use Swagger tools like Swagger UI, code gen, testing, mock servers, etc.

Given that you have a data set in the form of a CSV, JSON file, or YAML file, build a way to dynamically generate an Open API description that describes the data set. Maybe the data set is hosted on Github (e.g. the CSVs at https://github.com/switzersc/atlanta-food-data or a YAML file like https://github.com/api-evangelist-tools/api-integration/blob/master/_data/integrations.yaml). An example of a dynamically created Swagger spec for that YAML file lives here (and may be some inspiration): https://github.com/api-evangelist-tools/api-integration/blob/master/apis/openapi.yaml . This tool could be a script or library that is used at will, or one that could be built into an existing open data pipeline like [API-in-a-Box](https://github.com/switzersc/api-in-a-box), [JKAN](https://jkan.io/), or [Adopta-Agency](http://adopta.agency/).

### Represent open data in more hypermedia formats easily

Open data is an great use case for hypermedia, because open data needs to be discoverable, self-documenting, and interoperable to be as useful as possible. However, open data is usually in CSV format or JSON data that was originally converted from a CSV with no metadata. How can we make open data sets available in multiple hypermedia formats either dynamically at run time or statically at deploy? For example, if we host data as JSON/CSV/YAML on a Jekyll site (e.g. in an [Adopta-Agency](http://adopta.agency/) project), can we build a way to either create multiple data files in various hypermedia formats when we are developing or building the Jekyll site that can live in the `data` directory? Can we build a way to dynamically generate the data as hypermedia when we make the request?

### Dive into Greenville Open Data

Greenville does not have an open data portal. Actually, I don't think there are any open data portals in SC. There is a lot of interesting data out there though that could be collected and used in useful APIs and applications. Code for Greenville is trying to improve the state of open data in this city and has compiled a [spreadsheet](https://docs.google.com/spreadsheets/d/1IWsFT1p0ZY-DInfMOFq_gmqpGuKyl5wyBb9VoyoEjRs/edit#gid=30878412) of existing and potential data sets. You can also check out their open data projects and progress [here](https://github.com/codeforgreenville/OpenData).

Take a look at the potential data sets and see what looks interesting and what you may be able to build an API with. For example, Greenville has business license data published as XLSX files [here](http://www.greenvillesc.gov/375/Business-License-Reports) that you could pipe into API-in-a-Box or Adopta.Agency and start browsing via an API or creating visualizations. Another example could be taking some of the data files available [here](http://www.greenvillesc.gov/documentcenter/) and trying to find an interesting story or use case, like creating an API or app for finding our salary information of different city departments or an API for searching city council agendas or working session notes. 

Take an inquisitive approach and try to find the stories that these datasets are hiding! What's interesting? How can you make this stuff useful? 

### Make a hypermedia client for Jekyll (or other static site generators or SPAs)

More and more open data projects are using static site generators like Jekyll to create the data portal or the API itself (e.g. [JKAN](https://jkan.io/) or [Adopta-Agency](http://adopta.agency/)), and likewise these sites are also increasingly being used for consuming and visualizing open data. If our open data is available as in a hypermedia format (e.g. Collection+JSON), we could use a Jekyll site as a hypermedia client or have a plugin to turn a Jekyll site into a hypermedia client.

### Got another idea? Post it here!


