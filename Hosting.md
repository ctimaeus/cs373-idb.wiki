## [Docker](https://www.docker.com/)/[Carina](https://getcarina.com/)
Docker is an open-source tool for deployment of applications in container infrastructure. Containers are virtualized environments that run on Linux without the need for a virtual machine hypervisor. Carina is one such container infrastructure currently in beta at Rackspace. Tutorials for creating applications of varying types in various environments differ significantly. [This tutorial](https://getcarina.com/docs/tutorials/develop-a-python-web-application/) by Rackspace was helpful, but insufficient. Throughout the process of discovering what actually works, we found the following process and commands so very useful, that we would like to provide them here.

We developed in OSX, for which one can easily start by installing [Docker Toolbox] (https://docs.docker.com/mac/step_one/). Open a docker QuickStart shell. Create and activate a virtual environment for the project.

This is the one and only point for which a developer must interact with Carina directly. Create a cluster, download it's access files, and unzip them into a directory in your project directory, and load the cluster environment variables with the following:
```bash
source <cluster_directory>/docker.env
```

You may optionally view Docker's environment variables with:
```bash
env | grep DOCKER
```
This is a convenient way to orient oneself when working with multiple clusters or virtual machines.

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

We also collected the following commands as a quick reference after repeatedly searching for their functionality. To list machines, containers, and images that currently exist, use the following:
```bash
docker-machine ls   # list machines
docker ps -a        # list containers
docker images       # list images
```

To remove a specific listed machine, container, or image, copy the name or id from the output of the above commands and use these as appropriate:
```bash
docker-machine rm <machine_name>   # remove virtual machine
docker rm <container_id>           # remove container
docker rmi <image_name>            # remove image
```

With a little bash magic, we can batch removal of old or exited images or containers:
```bash
# remove dangling images
docker rmi $(docker images -qf "dangling=true")
# remove exited containers
docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs docker rm   
```

Full documentation of the Docker command line interface is also currently available [here](https://docs.docker.com/engine/reference/commandline/cli/).