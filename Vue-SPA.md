The `HTML` project type can be used to create static sites that consist of one `.html` page or several `.html` pages. The content of the sites is stored as `HTML` elements and Vue and CSS are used to support this content.

A `Vue` project uses Vue Router and Vuex to create a SPA (Single Page App). In this case, there is only one `.html` file that’s purpose is to load the `_source/_js/App.vue`. This file loads the files in the `_source/_js/views/` directory and each one represents a different "page" in your app.

Otherwise both `HTML` and `Vue` projects are the same in the build process and deployment.