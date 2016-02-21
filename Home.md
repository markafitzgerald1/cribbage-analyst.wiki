Welcome to the cribbage-analyst wiki!

The short-term goal of this project is to create a [single page application (SPA)](https://en.wikipedia.org/wiki/Single-page_application) via which a two-player [cribbage](https://en.wikipedia.org/wiki/Cribbage) game participant can analyze basic discard and possible play situations.  This would functionally resemble [my similar 2004 SPA](http://www.oocities.org/mark_gamez/cribCalc.html), but would have a more up to date [user interface (UI)](https://en.wikipedia.org/wiki/User_interface), more modern JavaScript code, and a modern automated code quality and test suite. Support for older browsers, including IE8 (yes, still) is preferred as many Cribbage players are older, and may not run on very up to date computers.

At present the user interface allows user card indices to be inputted and parsed to corresponding card base-1 ordinals.  Next tasks to get basic end-to-end project workflow established are:
* present the calculated analysis in a user-friendly manner (e.g. card index labels, not ordinals; show kept and discarded cards; sort discard options in decreasing points order)
* have the user interface calculate something meaningful in a cribbage sense with its input on 'Calculate' click, then place calculation results somewhere in the UI (exact format and style not a priority at this stage),
* have the user interface calculate something useful (e.g. expected post-discard hand points for each possible way of discarding) to a cribbage player with its input on 'Calculate' click, then place calculation results somewhere in the UI, then
* find a web home for that page - probably [GitHub Pages](https://pages.github.com/) - and manually publish the site.

Once this workflow has been established we can work on:
* better hand input [UX](https://en.wikipedia.org/wiki/User_experience) with [e2e test](https://www.techopedia.com/definition/7035/end-to-end-test) coverage,
* deeper calculations with full [unit test](https://en.wikipedia.org/wiki/Unit_testing) coverage,
* better calculation result presentation and UX (sortable table?) with e2e test coverage, and
* full test suite gated site publication automation (e.g. publish to [GitHub Pages](https://pages.github.com/) via [gulp-gh-pages](https://github.com/shinnn/gulp-gh-pages)).