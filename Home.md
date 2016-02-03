Welcome to the cribbage-analyst wiki!

The short-term goal of this project is to create an in-browser, backend-free single page application via which a cribbage player can analyze basic discard and possible play situations in two-player cribbage.

At present just a dummy user interface exists. Next tasks to get basic end-to-end project workflow established are:
* create a 'Calculate' button,
* have the user interface calculate something with its input on 'Calculate' click,
* place calculation results somewhere in the UI - <textarea> probably OK for an initial draft, then
* find a web home for that page - probably [GitHub Pages](https://pages.github.com/) - and manually publish the site.

Once this workflow has been established we can work on:
* better hand input UX with e2e test coverage,
* deeper calculations with full unit test coverage,
* better calculation result presentation and UX (sortable table?) with e2e test coverage, and
* full test suite gated site publication automation ([grunt-deploy-site](https://www.npmjs.com/package/grunt-deploy-site)).