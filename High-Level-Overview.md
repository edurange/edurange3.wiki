## EDURange - How it works

This is a reference guide for new developers who want to understand how the project works.

![](https://i.imgur.com/EevzlUk.png)

### High level 

Edurange is a self-contained cybersecurity learning platform. Instructors can use the web portal to assign work (scenarios) to groups of students. Each of the scenarios are designed to teach students cyber-security related topics.

Edurange is made from several components: Node.js, Webpack, Python, Python-flask, Postgresql, Redis, Celery, Flower, Docker, Terraform, and shell scripts.

### Web Portal

#### Node.js

Node is used in two places. First, we use Node to start the entire framework. When you run npm start, you're actually running the start argument from the package.json file located in the Edurange root directory.

`"start": "concurrently -n \"WEBPACK,FLASK,CELERY,FLOWER,WEBSSH\" -c \"bgBlue.bold,bgMagenta.bold,bgGreen.bold,bgRed.bold,bgCyan.bold\" \"npm run webpack-watch\" \"npm run flask-server\" \"celery worker -B -E -f celery.log -l DEBUG -A edurange_refactored.tasks\" \"flower -A edurange_refactored.tasks --port=5555 --broker=redis://localhost:6379/0\" \"node webssh2/app/index.js\"",`

This command also starts the WebSSH2 server, which is located on port 5050. The WebSSH2 server provides students with the ability to access a terminal in their web browser which connects to the Scenario they are currently running.

#### Python and Python-flask

Python is a scripting language which powers several components of the Edurange project. The website which instructors and students use is powered by Python-flask, which is a web template and request routing framework. 

Routing is handled by Blueprint. You can find the different routes available in the file `edurange-flask/edurange_refactored/public/views.py` . 

Request routing is for handling different webpage related tasks. For example, the route for the homepage ( '/' ) is listed in the `views.py` file. Browsers are able to 'GET' content, which the server will respond to by sending the 203 response along with the page's content if the page is found. If the page is not found, the server will respond with error 404, and the site's 404 page will be displayed. Browsers are also able to PUT, or POST content. Typically this is sending the contents of a form to the server for processing. This includes things like logging in, logging out, resetting passwords, or submitting answers. 

Routing may also be done dynamically. For example, in the `views.py` file, we see this route: 

`@blueprint.route("/restore/<tk>", methods=["GET", "POST"])` 

Note here that the `<tk>` is then used below here to specify the token provided via the web URL. 

The code which handles what priviledges each user type has is stored here: 
`edurange-flask/edurange_refactored/utils.py`. 

#### Postgresql

Postgresql is used to store user accounts, group information, scenario status, and more. See https://github.com/edurange/edurange-flask-docs/blob/master/docs/dev/dev_database_guide.md for more information. 


#### Scoring

The Python-Flask code for scoring is located in `edurange-flask/edurange_refactored/utils.py`. There are several question types which may be passed to the helper functions located in that file. Once the scoring has been done, the user is shown their scores on the same page where they submit their answers. 

#### Scenarios

Scenarios are defined in the `edurange-flask/scenarios/prod/` folder. There are currently 9 scenarios present. Each scenario has several components which consist of:

1. Install (Optional, allows usage of flags during scenario deployment, may be deprecated in the future) - A bash script install file which details how the Docker container(s) will be configured. 
2. Milestones.txt (May be moved to a .yaml file in the future)  - a list of commands which are searched for. See the logging section for more details.
3. .yaml file - Includes metadata about the scenario which is passed to the front end. 
4. scenario_name.json file -  Outlines the Docker containers to be used, and how each container should be orchestrated. 
5. motd - The message of the day displayed when a user logs into the container. 
6. .tf.json - Terraform template file for orchestrating how the Docker containers should be configured. See the Terraform section for more details. 
7. Questions.yml - File which lists each question, options for the question if appropriate, and the answer to the question. These questions are diplayed to students via the web portal. 
8. Other setup files - some scenarios require more files to be placed around the container's file system. These files are stored here.

#### WebSSH2

WebSSH2 is a component of the front end which allows students to connect the scenario Docker container via a SSH console in their web browser. Students are required to enter their username and password which are presented on the scenario page.

#### Webpack

Webpack is a bundling system for deploying assets to the front end. See https://webpack.js.org/concepts/ for more information. 

### Backend 

#### Docker and containers

Containers are a way of packaging applications, files, and system environmental variables. This packaging allows the consistent recreation of a virtual environment. You may run multiple containers on a single host. Edurange leverages the ability to run multiple containers to produce several scenarios which may be run concurrently. For example, the SSH Inception scenario runs multiple containers which students may SSH to at the same time. For a deeper dive into what containers are, read this: https://cloud.google.com/containers

Edurange utilizes Docker, a container engine, to run the multiple containers required to compose the many available scenarios. As noted above, Edurange uses Terraform to compose the containers. Once the containers are composed, the Docker engine runs those containers. Edurange uses Python to communicate with the Docker engine. To learn more about how to utilize Docker via Python, please read this: https://docker-py.readthedocs.io/en/stable/index.html .

#### Terraform

Terraform is used to compose container images. To do this, we leverage the os.system calls via Python in `edurange-flask/edurange_refactored/tasks.py` . The function `find_and_copy_template(s_type, c_name):` in tasks.py iterates through each scenario and passes the .tf.json file to Terraform via the os.system call. Once the images have been composed, they are available to be deployed via the Instructor web interface. 

#### Celery

Celery is a task scheduling and task queue system. Several tasks in `edurange-flask/edurange_refactored/tasks.py` depend on Celery running. Those tasks include: sending email, creating scenarios, stopping and destroying scenarios, and collecting logs. 

#### Flower

Flower is a web front end for managing Celery. 

#### Redis 

Redis is a key-value storage system which Flower and Celery rely on. 