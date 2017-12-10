# FAQ

**1. What is a module loader?**

_Module Loader is a helper of Express framework, it can help to auto load modules and render routes and middleware by it self. We need modules while dealing with large projects, and to reuse work from others. Every programming language offers a way to partition code in reusable chunks. Some of them, such as C and Ruby, provide explicit mechanisms for this. JavaScript, on the other hand, leaves the modularization to the programmer, and the Asynchronous Module Definition (amd) api is one way to achieve this. So basically, Loaders are additional node modules that help ‘load’ or ‘import’ files of various types into browser acceptable formats like JS, Stylesheets and so on. Further loaders also allow importing such files into JS via “require” or “import” in ES6._

**2. What is webpack ?**

_Webpack is a module bundler. It is a tool that can analyze your project's structure. It is also helpful to find JavaScript modules and other assets to bundle and then pack them for the browser. Webpack is necessary to bundle together and transform the files(which are being created by dividing the program into bundles and these bundles into files) into something that the browser can understand. Webpack analyzes the project as a whole. Given a starting main file, Webpack looks through all of your project's dependencies (by following require and import statements in JavaScript), processes them using loaders and generates a bundled JavaScript file. Webpack takes modules with dependencies and generates static assets representing those modules. It is faster compared to other build tools._

_Main JS -> Module A + Module B + Module C + Module D -> passing through webpack module bundler -> Bundled JavaScript_

_References: http://www.pro-react.com/materials/appendixA/ , https://webpack.js.org/_


**3. How to use webpack in a react project?**


**4. What is bundle ?**

_A bundle is when all the assets or the static files (such as .js , .png , .css files) are compressed together into a single file. Usually to bundle means to create a single concatenated file. Bundling is done to group and compress files of the same type to increase performance. A bundle file is made to limit the number and the amount the data to be downloaded by the browser._

_To read more, refer, http://vswebessentials.com/features/bundling_

**5. What is `webpack.config.js` how to configure it ?**


**6. What are various sources or documentation which we can refer to study webpack?**

_Here is the documentation and tutorials for [Docs](https://webpack.github.io/docs/motivation.html) and [Complete 3.0](https://webpack.js.org/loaders/css-loader/)_


**7. What are various keys or entities are required in webpack and what does they signify?**


**8. How to configure various modules in webpack?**

**9. How does webpack affect any UI and what are the possible approaches to make it efficient?**

**10. What are the other module loader we can use and what are their impact on efficiency?**

## Implementation

This a basic implementation webpack.

