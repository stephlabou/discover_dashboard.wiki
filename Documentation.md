[Documentation for Discover](https://anngo-1.github.io/discover/) is a work in progress. Using this wiki to supplement.

Get started instructions in [readme](https://github.com/stephlabou/discover_dashboard/tree/main) could use some work. Need to install Docker (include instructions); running app.py stalls use of terminal; `npm install` gets "npm not found", need to include instructions or link to install Node.js

Assuming running locally:

* components return html
* using mantine for tags
* prop = properties
* component folder outside routes is all reusable component stuff; component stuff within routes sub folder is what is used for those routes (not reusable)
* .tsx is the actual page
* wrapper specifies layout and doing API call to retrieve data
* filter wrapper = top of dashboard of filter presets
* pagination wrapper is works at the bottom
* wrappers have components that make API calls
* all components in app are just for display purposes, will be use GBQ to do calcs

Example
Let's say we want to move the top part of the research metrics section of the dashboard (total results, total citations, average citations) to below the 'works' scrollable table at the bottom.
Starting from [frontend/app/works](https://github.com/stephlabou/discover_dashboard/tree/main/frontend/app/works), we can see in https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/components/QuickMetricsSection.tsx that this is where the layout of that section is. 
Then the wrapper https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/wrappers/ResearchMetricsWrapper.tsx imports that card desk as specified in https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/components/QuickMetricsSection.tsx on line 3. Then in https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/wrappers/ResearchMetricsWrapper.tsx on line 60-63 can see where this is called; could move elsewhere in this grid layout of research metrics. On line 21 is function that does API call that is where we're getting metrics from.

Function is in https://github.com/stephlabou/discover_dashboard/blob/main/frontend/hooks/getWorksMetricsData.tsx. Other functions would be in wrappers. For pagination, wrapper https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/wrappers/PaginationWrapper.tsx tsx does the API call on line 34.

The charts and such are made with React - https://github.com/stephlabou/discover_dashboard/blob/main/frontend/components/charts/DoubleBarChart.tsx. mantine is a library in React. The chart is a component with a property of data (line 30). See https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/wrappers/ResearchMetricsWrapper.tsx#L74 line 74, `metrics` is the name of our data object. The calculations in https://github.com/stephlabou/discover_dashboard/blob/main/backend/works/works_metrics.py returns `metrics` object. The file https://github.com/stephlabou/discover_dashboard/blob/main/frontend/hooks/getWorksMetricsData.tsx takes that json version `metrics` object and formats it. The file https://github.com/stephlabou/discover_dashboard/blob/main/frontend/app/works/wrappers/ResearchMetricsWrapper.tsx calls it on line 21. 