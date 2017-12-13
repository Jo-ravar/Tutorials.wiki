## Good practices
* **Linting** :-- A good linting help your editor to catch anything which can cause problem. The linter er can probably use is `eslint with react and airbnb`.
* **propTypes** :-- Always set a propType for your props before setting up new props.
Ex:-- 
```
//First define the type of your prop
static propTypes = {
userIsLoaded: PropTypes.bool,
}

//Then use it
static defaultProps = {
userIsLoaded: false,
}

```
* Differentiate between pure components, regular components and stateless functional components . Pure components are used to avoid deep check and unnecessary re-render. You can use module **why-did-you-update** to avoid unnecessary re-render.

* **React-dev-tools** :-- Use them to diagnose problems.
* Use of inline conditional statements helps to clean the code.
* **Snippets** :-- Setup `react.js snippets` to avoid writing all the initialize code each time and create a bug free start.
* Understand [working of react internally](http://www.mattgreer.org/articles/react-internals-part-one-basic-rendering/).  
## UI Frameworks
* MaterialUI
* Bootstrap (React version)
* Materialize
* Bulma
* Semantic
* [React Materialize](https://react-materialize.github.io/#/)
* [React Toolbox](http://react-toolbox.io/#/components)
* [MaterialUI Next](https://material-ui-next.com/)

### Gatsby
[Gatsby](https://www.gatsbyjs.org/) is a static website generator which can be used to generate and build very fast website on react.

### Webpack
[Webpack](http://www.pro-react.com/materials/appendixA/) is a module bundler: A tool that can analyze your project's structure, find JavaScript modules and other assets to bundle and pack them for the browser.

### Next.js
Next.js is a minimalistic framework for server-rendered React applications.It is used to build fast website over react without the requirement of configuring module bundle. Its features are : --
* Server-rendered by default
* Automatic code splitting for faster page loads
* Simple client-side routing (page based)
* Webpack-based dev environment which supports Hot Module Replacement (HMR)
* Able to implement with Express or any other Node.js HTTP server
* Customizable with your own Babel and Webpack configurations
[Nextjs Tutorials](https://learnnextjs.com/basics/getting-started) ,  [Github](https://github.com/zeit/next.js/),  [Scotch tutorial](https://scotch.io/tutorials/react-universal-with-next-js-server-side-react)

## CSS
* [FONTS](https://www.cssfontstack.com/)