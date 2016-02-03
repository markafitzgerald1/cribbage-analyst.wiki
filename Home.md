Welcome to the cribbage-analyst wiki!

The short-term goal of this project is to create an in-browser, backend-free single page application via which a cribbage player can analyze basic discard and possible play situations in two-player cribbage.

At present the user interface accepts user card indices and calculate request input, but does nothing with either.  Next tasks to get basic end-to-end project workflow established are:
* have the user interface do something with its input on 'Calculate' click:
    * create some calc.js source file,
    * select a unit testing framework (Jasmine, probably, but consider Mocha one more time),
    * select a unit tests task runner (Gulp more likely than not, but maybe good old Grunt - evaluate some more), and
    * create test/calcSpec.js unit tests source file,
    * remaining sub-tasks to complete parent task, including documenting the installer and developer workflows in README.md,
* have the user interface calculate meaningful in a cribbage sense with its input on 'Calculate' click,
* place calculation results somewhere in the UI - <textarea> probably OK for an initial draft, then
* find a web home for that page - probably [GitHub Pages](https://pages.github.com/) - and manually publish the site.

Once this workflow has been established we can work on:
* better hand input UX with e2e test coverage,
* deeper calculations with full unit test coverage,
* better calculation result presentation and UX (sortable table?) with e2e test coverage, and
* full test suite gated site publication automation ([grunt-deploy-site](https://www.npmjs.com/package/grunt-deploy-site)).