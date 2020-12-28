# Develop & Deploy

Here are the steps to develop the app locally and deploy once done with development:

1. If `/node_modules` not present, run `npm install`
2. Run `gatsby clean` to clean the `/public` and `/.cache` directories
3. Run `gatsby develop` to create the development build locally and test at localhost:8000
4. Once done developing and testing, run `gatsby build` to create a production build of the app
5. Run `gatsby serve` and test the app at localhost:9000
6. Once done testing the production build, run `gatsby clean` and `npm run deploy` to deploy the build to the gh-pages branch of this repo
7. Check in code to main branch