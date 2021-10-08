# Vue.js
We are using the JavaScript framework [Vue.js](https://vuejs.org/) in this class. **Why do we use a JavaScript framework?** JavaScript frameworks help us structuring our code into components and provide ways for creating templates for our data. They manage the DOM and try to be more efficient by using a [virtual DOM](https://medium.com/js-dojo/whats-the-deal-with-vue-s-virtual-dom-3ed4fc0dbb20). They also provide tools for common problems in single-page-applications, such as routing. You don't need to use a JavaScript framework for every website you build, but for more complex websites and applications, they can be helpful.
**Why are we using Vue.js and not [insert your favourite framework here]?** Vue.js has the reputation that is it easier to learn than React or Angular. We have also made the experience that design students can handle it well because the code looks familiar (HTML and CSS). It is also, next to Angular and React, commonly used in Switzerland judging from job descriptions for frontend or fullstack positions. Most employers don't ask for experience with a specific framework, but will accept any of the big three.

# Your tasks
## Vue.js Introduction
* Work through the [official introduction](https://v3.vuejs.org/guide/introduction.html) to Vue.js.
## Vue.js Installation
* Install [Git](https://git-scm.com/).
* Install [Node.js](https://nodejs.org/en/).
* Install [the Vue CLI](https://cli.vuejs.org/guide/installation.html)
* Use Vue CLI to create a project. I recommend using the [GUI](https://cli.vuejs.org/guide/creating-a-project.html#using-the-gui). 
   Use the following choices in the first step:  
   ![Vue Setup](../wiki/assets/vue_setup.png) 

  Choose the _Vue 3_ option in the second step.

  ![Vue Templates](../wiki/assets/vue_options.png) 

  After the project has been created. Go the to Plugins tab and add the Vue router. You will most likely need in later on to create pages in your application.

  ![Vue Router](../wiki/assets/vue_router.png) 
  
  
* Open the project in an IDE. I recommend [Visual Studio Code](https://code.visualstudio.com/). You may want to install the Vetur Vue extension to VS Code.
* There is a build step involved in Vue that translates the .vue file to a format that the browsers understand (html, css and js). Open a terminal and run `npm run serve` to start a development server that handles this translation and directly serves our content. Alternatively, you can run `npm run build`. This will produce the html, js and css files and puts them into a _dist_ folder. From there, you could serve them with a webserver of your choice.
* Look at the project in browser

## Get to know Vue.js
* Create a component for showing a single commute. To make things simpler, you can start without Contentful and just show a String for the person, start and destination. 
* Add the component to the Home view and delete the HelloWorld component. 
* Use [props](https://v3.vuejs.org/guide/component-basics.html#passing-data-to-child-components-with-props) to set person, start and destination from the Home view. 
* Use [data properties](https://v3.vuejs.org/guide/data-methods.html#data-propertiess) on the Home view to pass person, start, and destination to the Commute component. Hardcode some sample data into the Home view.
* Create at least two different commutes and display them. Here's how to render [lists](https://v3.vuejs.org/guide/list.html).
* Push your project to Github.
* You can find a sample solution here [here](https://github.com/digitalideation/studio_webmobile1_2021/tree/master/vue-sample-solution).


## Integrate Contentful
* Install contentful in your project `npm install -s contentful`. 
* Create a [module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) for Contentful where you create and export a contentful client.
* Import the client into your Home view.
* In your Home view, create a [lifecycle hook](https://v3.vuejs.org/guide/instance.html#lifecycle-hooks) for `mounted` and get the data from Contentful to replace the harcoded data.
* Update your Commute component to work with the data from Contentful.
* Also display the photos.
* You can find a sample solution here [here](https://github.com/digitalideation/studio_webmobile1_2021/tree/master/vue-contentful-sample-solution).

# Environment Variable (optional)
If you don't want to publish your API keys on Github, you can look into using environemnt variables
* [Environment variables in Vue](https://cli.vuejs.org/guide/mode-and-env.html#environment-variables)
* [Environment variables in Netlify](https://docs.netlify.com/configure-builds/environment-variables/#declare-variables)
* [Keeping API Keys save](https://community.netlify.com/t/support-guide-how-do-i-keep-my-api-keys-tokens-safe-using-netlify-functions/293)


# Adding SASS
If your team wants to work with SASS, you can install it with `npm install -D sass-loader sass`

Read more about it here: https://cli.vuejs.org/guide/css.html#pre-processors