We use [Netlify](https://www.netlify.com/) to make our website public on the internet. We can connect our Github project to Netlify so that each time we commit the project, Netlify will get the newest version, build it and run it. This process is called continous deployment.

![Deployment](../wiki/assets/deployment.png)

# Your task
## Push your project to Github
* Create a new project on Github.
* Follow the instruction on Github to push your project to Github.


## Setup your project for continuous deployment with Netlify
* Create an account on Netlify. 
* Create a new site from Git.
* Connect your Github project and configure the build steps. So far, we have run the project with a development server (`npm run serve`). To build the project for production you can run `npm run build`. This will produce optimized files (html, js) and place them in a new folder called _dist_. We need to run this command on Netlify and tell it where the files will be located, but you can also run it locally to test the process.

 ![Netlify Configuration](../wiki/assets/netlify_config.png)

* Look at your new website online.


