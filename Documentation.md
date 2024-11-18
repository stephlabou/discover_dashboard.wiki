[Documentation for Discover](https://anngo-1.github.io/discover/) is a work in progress. Using this wiki to supplement.

Get started instructions in [readme](https://github.com/stephlabou/discover_dashboard/tree/main) could use some work. Need to install Docker (include instructions); running app.py stalls use of terminal; `npm install` gets "npm not found", need to include instructions or link to install Node.js

Assuming running locally:

* components return html
* using mantine for tags
* prop = properties
* component folder outside routes is all reusable component stuff; component stuff within routes sub folder is what is used for those routes (not reusable)
* tsx is the actual page
* wrapper specifies layout and doing API call to retrieve data
* filter wrapper = top of dashboard of filter presets
* pagination wrapper is works at the bottom
* wrappers have components that make API calls
* all components in app are just for display purposes, will be use GBQ to do calcs