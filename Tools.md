These are the tools that we have used throughout this project. Some are languages, some are frameworks, and some are simply applications that made working easier. Everything we have used is free (gratis, not libre), and available to all.

# General
## [Sublime](https://www.sublimetext.com/3)
Sublime is a closed-source text editor built with the C++ programing language, and is primarily used by developers to edit code. Sublime Text has many extensions that can be used by developers to help with the developing process. A trial version is available in perpetuity for free, but every once in a while it will ask you to buy a license. A full license is $70, and lasts for life.

## [Atom](https://atom.io/)
Atom is a text editor created by GitHub to be similar to Sublime. The main differences between Atom and Sublime are that Atom is written primarily in Javascript, and it is open source. Atom also has a package manager built in to the editor, as apposed to Sublime, which does not have the package manager built in (but can be added manually). One of the more useful packages is an automatic FTP/SFTP transfer mechanism.

## [Terminal](https://en.wikipedia.org/wiki/Terminal_(OS_X))
The Terminal, included by Apple in the OS X operating system, is a unix-based terminal emulator that provides a developer access to the operating system with a command line interface. For example, the terminal can be used to execute a script that runs a local server, which is helpful when developing. The terminal can also be used to control the git repository. 

## [iTerm2](https://www.iterm2.com/)
iTerm2, an alternative to OS X's built in Terminal application, provides a developer with another option for interacting with the operating system.

## [Travis CI](https://travis-ci.org/)
Travis CI is a continuous integration tool that builds and tests the project with each commit. It helps to make sure that when changes are made the code does not break. It's integrated with GitHub, so every commit gets run by the Travis local branch against the tests supplied. Additionally, it can be used alongside coverage tools to ensure your code is being tested to the fullest extent.

## [GitHub](https://github.com/)
GitHub is a remote source code repository. It holds the source code for our application, Mixopedia. Github also houses the issue tracker and the Wiki that you are currently reading. It's used alongside Travis CI to rigorously test our code against unit tests whenever a commit is made. 

## [Slack](https://slack.com/)
Slack is a cross platform communication tool. It allows the team to communicate easily regardless of location. Slack integrates with GitHub and Travis CI so team members are notified when new commits are made, and the build status of those commits.

## [Rackspace](https://www.rackspace.com/en-us)
Rackspace is a hosting platform on which our application, Mixopedia, lives.

## [Docker](https://www.docker.com/)/[Carina](https://getcarina.com/)
Docker is an open-source tool for deployment of applications in container infrastructure. Containers are virtualized environments that run on Linux without the need for a virtual machine hypervisor. Carina is one such container infrastructure currently in beta at Rackspace. Tutorials for creating applications of varying types in various environments differ significantly. [This tutorial](https://getcarina.com/docs/tutorials/develop-a-python-web-application/) by Rackspace was helpful, but insufficient. Throughout the process of discovering what actually works, we found the following process and commands so very useful, that we would like to provide them here.

We developed in OSX, for which one can easily start by installing [Docker Toolbox] (https://docs.docker.com/mac/step_one/). Open a docker QuickStart shell. Create and activate a virtual environment for the project.

This is the one and only point for which a developer needs to interact with Carina directly. Create a cluster, download it's access files, and unzip them into a directory in your project directory, and load the cluster environment variables with the following:
```bash
source <cluster_directory>/docker.env
```

You may optionally view Docker's environment variables with:
```bash
env | grep DOCKER
```
This is a convenient way to orient one's self when working with multiple clusters or virtual machines.

We copied and adapted yml files from the example python_web_app in the repo linked in Rackspace's tutorial, and created a makefile (credit due to Kristine Domingo) to build and push Docker images.

Our build command executes the following for each of a load balancer (web server), the application, and a database. A Docker Hub account is required for this step.
```bash
docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} <image_name>
docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}
```

We then start the containers with:
```bash
docker-compose --file docker-compose-prod.yml up -d
```

The makefile reduces this process to:
```bash
make docker-build && make docker-push
```

One can then check or monitor the status of the images with:
``` bash
docker-compose logs
```
Press ```cntl-c``` to exit or open another terminal and source your cluster's `docker.env` again.

We often used this as a shortcut to get fast feedback on the status of our containers:
```bash
make docker-build && make docker-push && docker-compose logs
```

At any time you may list containers, including container_id's, with the following command:
```bash
docker ps -a
```
...and check it's logs with:
```bash
docker logs <container_id>
```

We advise against 'attaching' to a container at the moment due to far too many resulting unresponsive terminals. Instead we used a Flask app Manager and ran management commands by decorating python functions with ```@manager.command```.

This allowed us to initialize our database tables, load pickled data, and drop the database efficiently with a command such as:
```bash
docker-compose -f docker-compose-prod.yml run -d --rm --no-deps app python3 database.py <command>
```

At any time you can check the external IP of your web server.
```bash
docker port idb_lb 80
```

When developing locally, it is sometimes advantageous to create a new vm to run a seperate instance of the application. This can be done with the folling command:
```bash
docker-machine create --driver virtualbox <machine_name>
```

Changing to the new vm (or switching to any vm at any time) is as easy as:
```bash
eval $(docker-machine env <machine_name>)
```

Once you reach a point in the development process that you are ready to go live with your application at the external IP, you need only repeat the following steps:
```bash
source <cluster_dir>/docker.env
make docker-build && make docker-push
docker port idb_lb 80
```

Without further detailed explanation, we also found the following commands helpful:
```bash
docker-machine ls   # list machines
docker ps -a        # list containers
docker images       # list images
```

```bash
docker-machine rm <machine_name>   # remove virtual machine
docker rm <container_id>           # remove container
docker rmi <image_name>            # remove image
```

```bash
# remove dangling images
docker rmi $(docker images -qf "dangling=true")
# remove exited containers
docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs docker rm   
```

## [yUML](http://yuml.me/)
yUML is a simple to use UML diagram creation tool. It lets a user model relations and relationships between classes in a program, allowing easier understanding for the abstract levels of the associations.

## [The Cocktail DB](http://www.thecocktaildb.com/)
The Cocktail Database where much of our data comes from.

The file `DBScraper.py` in the Mixopedia repository hits this API. It first gets a list of all of the cocktails available from The Cocktail Database, then requests the information for all available cocktails, and stores the results in a pickle file, `cocktails.pkl`. The scraper then retrieves images from the web for each cocktail and ingredient, and saves them to the corresponding `/static/images` directory. 

## [Pydoc](http://pydoc.org/)
Pydoc is a tool that automatically creates neat documentation by utilizing docstrings in the Python code. It makes the programmer's job easier by not having to deal with making expert-level documentation. It takes the docstrings, and produces an HTML page for the program.

## [Stack Overflow](http://stackoverflow.com/)
Stack Overflow is a community of programmers who help each other out by answering any questions one of them may have. It is frequently a boon for all projects, especially when the issues that arise are obscure.

## [W3Schools](http://www.w3schools.com/)
W3Schools is a site with tutorials and aid for HTML/CSS, Javascript, and any other website development tools. It was used in our project as a tutorial for Javascript, so that the front end could be made better than just a pretty static page.

## [Start Bootstrap](http://startbootstrap.com/)
Start Bootstrap has a plethora of bootstrap style templates for website programmers for free. Getting started from scratch is a tedious task, so finding free templates for attractive layouts online is helpful.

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

## [Twitter API](https://dev.twitter.com/overview/documentation)
The Twitter API gives websites the ability to embed a variety of Twitter-based functionality. It allows managers to have dynamically loaded Twitter feeds live on-site. 

On our site, we currently have an embedded timeline of the official Mixopedia Twitter site. Additionally, each cocktail will eventually have a full timeline for every use of the hashtag of its name. 

The API requires user authentication to use, and limits each user to 100 widgets they can create (each embedded timeline is its own widget). It utilizes a REST API.

For the embedded media, a widget was created that displays the results of the search "#drinkresponsibly" in the well set aside for it. Originally, there was going to be a timeline for the results of the search for the cocktail's name as a hashtag. For instance, the 'Mojito' cocktail page would have an embedded timeline for all Tweets that contain the hastag #Mojito. An 'issue' (it's really not a bug, but it's annoying) is the inability of a user to have dynamically made queries from the API. This is what prevented the timeline from being specifically for whatever cocktail you may be on at the time.

---

# Back End

## [Flask](http://flask.pocoo.org/)
Flask is a backend python micro framework. It abstracts HTTP code to make writing software for the web simple to use. Flask comes with a web server that is excellent for quick development purposes, but urges users to use a more robust web server, such as Apache or Nginx, for production purposes. The Flask app listens on a defined port (5000 for development, 80 for production), and allows developers to define routes for their site.

Example:
```
@app.route('/cocktails/<int:id>')
def cocktails(id):
    return render_template('index.html', cocktail_id=id)
```
This defines the route `http://mixopedia.me/cocktails/<id>`, and tells flask to render the `index.html` template and pass in the specified `id` for the variable `cocktail_id` in the template. The template is then returned to the requester.


## [SQLAlchemy](http://www.sqlalchemy.org/)
SQLAlchemy is a tool for Python users that allows them to obtain the power of SQL with the simplicity of Python. It provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language.

SQLAlchemy is most famous for its object-relational mapper (ORM), an optional component that provides the data mapper pattern, where classes can be mapped to the database in open ended, multiple ways - allowing the object model and database schema to develop in a cleanly decoupled way from the beginning.

At the moment, nothing is getting loaded or placed in the database, because that's a Phase 2 part.

## [PostgreSQL](http://www.postgresql.org/)
PostgreSQL is an open-source object relational database system. It strongly conforms to the ANSI-SQL 2008 standard, has full support for FROM queries, and allows read-only and serializable transactions. It also supports multiple schemata per database. It is very customizable, as it can run stored procedures in over a dozen programming languages.

The open-source license is very liberal; it "gives you the freedom to use, modify and distribute PostgreSQL in any form you like, open or closed source. Any modifications, enhancements, or changes you make are yours to do with as you please." (straight from their webpage).

We haven't used it yet, because data storage is a Phase 2 goal.