These are the tools that we have used throughout this project. Some are languages, some are frameworks, and some are simply applications that made working easier. Everything we have used is free (gratis, not libre), and available to all.

# General
## [Sublime](https://www.sublimetext.com/3)
Sublime, a text editor similar to Atom, is used by developers to edit code. Sublime Text has many extensions that can be used by developers to help with the developing process. 

## [Terminal](https://en.wikipedia.org/wiki/Terminal_(OS_X))
The Terminal, included by Apple in the OS X operating system, is a unix-based terminal emulator that provides a developer access to the operating system with a command line interface. For example, the terminal can be used to execute a script that runs a local server, which is helpful when developing. The terminal can also be used to control the git repository. 

## [iTerm2](https://www.iterm2.com/)
iTerm2, an alternative to OS X's built in Terminal application, provides a developer with another option for interacting with the operating system.

## [Travis CI](https://travis-ci.org/)
Travis CI is a continuous integration tool that builds and tests the project with each commit. It helps to make sure that when changes are made the code does not break.

## [GitHub](https://github.com/)
GitHub is a remote source code repository. It holds the source code for our application, Mixopedia. Github also houses the issue tracker and the Wiki that you are currently reading.

## [Slack](https://slack.com/)
Slack is a cross platform communication tool. It allows the team to communicate easily regardless of location. Slack integrates with GitHub and Travis CI so team members are notified when new commits are made, and the build status of those commits.

## [Rackspace](https://www.rackspace.com/en-us)
Rackspace is a hosting platform that our application, Mixopedia, lives on.
TODO: more

## [yUML](http://yuml.me/)
yUML is a simple to use UML diagram creation tool.

## [The Cocktail DB](http://www.thecocktaildb.com/)
The Cocktail Database where much of our data comes from

---

# Front End
## [JQuery](https://jquery.com/)
jQuery is a JavaScript library for DOM manipulation. It is used by developers to simplify JavaScript programming.

## [Bootstrap](http://getbootstrap.com/)
Bootstrap is the most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. Bootstrap makes front-end web development easier and faster.

Our application, Mixopedia, uses Bootstrap for styling and ensuring our design is responsive. Many of our pages were built from [Start Bootstrap](http://startbootstrap.com/) a free site that has templates and themes already designed. Using these templates allowed our developers to start with a basis, instead of trying to design from scratch. For phase 1, the splash page, cocktail details page, and ingredient details page were are based on templates from Start Bootstrap.

## [AngularJS](https://angularjs.org/)
AngularJS extends HTML to create a smarter client-side web application. It extends HTML's syntax to allow our application's components to be expressed clearly and succinctly. 

It uses MV*, Model-View-Whatever. Model is the data and the database. View is what the user sees. The Whatever allows the developer to create any kind of linking between the Model and the View. AngularJS takes care of connecting the components. 

The Controllers are the behavior behind the DOM elements. The controllers control the flow of the data in the application.

AngularJS uses two-way binding, meaning if something in the Model is changed, it is reflected in the View instantaneously, and vice versa. It uses "scopes" to glue together the Model and the View and make these updates in one available for the other. 

Overall, AngularJS allows HTML to be dynamic with just a few easy changes to the code. 

---

# Back End

## [Flask](http://flask.pocoo.org/)
Back end python framework. Has a web server for development. Handles routing of HTTP requests (both for browsers and API users). TODO: probably more here

## [SQLAlchemy](http://www.sqlalchemy.org/)
TODO (Chris)

## [PostgreSQL](http://www.postgresql.org/)
TODO (Chris)