# Your tasks
## Integrate Mapbox into your Vue.js project
* Install [mapbox-gl](https://docs.mapbox.com/mapbox-gl-js/guides/install/) using the module bundler option.
* Create a new view in your project.
* Import mapbox-gl in your view and load the css in the style section of your view.
* Create a [lifecycle hook](https://v3.vuejs.org/guide/instance.html#lifecycle-hooks) for `mounted` and intialize a map.
* Make sure to update set your access token.
* Create a new style in Mapbox and load the new stylesheet into your project.

## Add a gpx-track to your map using Contentful
* Extend a content type with a reference for a file where can put the gpx file.
* Upload a gpx track file to your Contentful and link it in your content.
* Display the track on your map using following [this guide](https://docs.mapbox.com/mapbox-gl-js/example/geojson-line/). You can use [this utility module](https://github.com/digitalideation/studio_webmobile1_2021/blob/master/vue-mapbox-sample-solution/src/modules/gpx-utilities.js) to extract the coordinates for Mapbox.
* There is a [sample solution](https://github.com/digitalideation/studio_webmobile1_2021/tree/master/vue-mapbox-sample-solution).

## Optional: Create specific tokens for your local environment and the Netlify deployment.
* Create an [access token](https://blog.mapbox.com/url-restrictions-for-access-tokens-5f7f7eb90092) for your Netlify url and one for localhost.
* Use [environment variables](https://github.com/digitalideation/studio_webmobile1_2021/wiki/Vuejs#environment-variable-optional) to mange the tokens for the different environments. Don't commit your environment variable file to Git.
* Configure your environment variable for the Mapbox access key in Netlify in the _Build & Deploy_ settings.
