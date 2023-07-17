_Note: the information bellow are Joff's notes while trying to have the [full-stack-fastapi-postgresql](https://github.com/tiangolo/full-stack-fastapi-postgresql) working. Since it's a copy/paste from my note app (Obsidian), formatting might have some issues since the Markdown editors are different._


Started: 2023-07-14 21:16
MOC: [[MLOPS Project Rakuten]]
Tags: #project #dropped  #fastapi #datascience 

## 🔴 Current state: dropped
Regarding the requirements of the project and the definition of done, I doubt it would be useful to use this stack. We would most probably spend more time learning technologies and libraries to understand the stack and build something around it instead to build something new from scratch and add extra technologies only when needed.
As discussed with the team on the 2023-07-17, we are gonna start a need project from scratch and add only the tools we need. However, we will ise this template as a reference if needed!

## 🎯 Objective
- Install the template provided by FastAPI to start with a decent boilerplate.

## 🏆 Definition of success
- Project up and running using the template.

## 🔗 Ressources
- [Link to the template](https://github.com/pyb4430/full-stack-fastapi-postgresql)

## 📒 Tasks
- [x] Ensure everything is working. ✅ 2023-07-16
- [x] Check how to frontend is built ✅ 2023-07-16
- [x] Look for information regarding the libraries used in the stack. ✅ 2023-07-16

## ❓List of questions that should be answered soon!
- ❔How are the rights managed in the backend?
  They are managed via a custom class to check the user access rights. So far, we have only **admin** and **super admin**.
- ❔How are the rights managed in the frontend?
  When the login is successful, the user access rights are stored into a store.
- ❔Who can access the frontend?
  Only users that logged in. Then, each view will control the user access right to display the information they can access.

## 📔 Journal

### 2023-07-16
- Facing many more issues that were solved
- Current issue I am facing is related to a Python lib not compatible with Python > 3.8. Since Conda only support Python > 3.8, I'm starting to question wether or not we should use the template...
- I [found a fork](https://github.com/pyb4430/full-stack-fastapi-postgresql) where the author updated packages up to Python 3.10. Going to try it to see if I can make it work.
- It works! Now, I can play with to ensure it fits our needs.
- So far, I was able to login on all the web application and have them display information regarding the project.
- The stack is advanced and provides many features to be useful in production scenario.
  However, isn't it too advanced for a team with beginners?

### 2023-07-15
- Generated project doesn't work
- Attempted to fix some issues

### 2023-07-14
- Creation of this projet's note
- Generation of a new project using this template

## 📝 Notes

### Important
Since I am using a fork of `tiangolo/full-stack-fastapi-postgresql`, I can find most of the information its repository.
**When running into an issue, search in [the official repository issues](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues) first.** 

### List of the different libraries
#### Traefik
Open Source edge routeur. Discover machines and services on the network automatically and allow serves as an entry point for incoming connection. It then redirect them to the correct service.
[Traefik documentation](https://doc.traefik.io/traefik/)

#### FastAPI
Python library to create API in Python. By default, it uses the Python library **Uvicorn** as a web server. Used by the **backend**.
[FastAPI documentation](https://fastapi.tiangolo.com)

#### PostgreSQL
Open source relational database system. Used for our **database**.
[PostgreSQL documentation](https://www.postgresql.org)

#### pgAdmin
Open source administration and development platform for [[#PostgreSQL]]. Used to manage our **database**.
[pgAdmin documentation](https://www.pgadmin.org)

#### SQLAlchemy
Python ORM to handle database requests (without writing SQL). Used by the **backend** to request our **database**.
[SQLAlchemy documentation](https://docs.sqlalchemy.org/en/20/)

#### Celery
Task queue with focus on real-time processing. It distributes work accros threads or machines.
[Celery documentation](https://docs.celeryq.dev/)

#### Flower
Open source web application to manage [[#Celery]] workers.
[Flower documentation](https://flower.readthedocs.io/en/latest/)

### Where to find all the parameters defined during setup
All the provided parameters are in the file `cookiecutter-config-file.yml`, which means some of the information in this file must be deleted before the first commit (like user information.)

### Requirements
- All the requirements are displayed in **Readme.md**, as well as the instructions.
- The project requires Docker, Docker Compose and Poetry.
- Poetry is a Python package manager. It replaces **requirements.txt**.
- To install Poetry: 
```python
curl -sSL https://install.python-poetry.org | python3 -
```

### Connect pgAdmin to database
Once  `docker-compose up -d` finished, **pgadmin** is available on `localhost:5050`. 
- Login with the super user
- Click on **Add new server**
- Fill the field **Name**
- Click on **Connection**
- Fill the information bellow:
	- host: db 
	- port: 5432
	- username: postgres  
	- password: *super admin password*
- Click on save
[Solution found in this post](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/458)

### Can't login on Flower
When I open the page http://localhost:5555, I can't login with the user defined in configuration.
To solve the issue, I opened `cookiecutter-config-file.yml` and realised that only the first part of the user was kept. For example, if you set the first user as `admin@test.com` during the project generation, Flower user will be `admin`.

You can find the login in the file `cookiecutter-config-file.yml`.

### Permission error when running tests
After deployment, I got an error when running `docker-compose exec backend /app/tests-start.sh` to start the tests :
```shell
OCI runtime exec failed: exec failed: unable to start container process: exec: "/app/tests-start.sh": permission denied: unknown
```

To fix it, I had to add the **execution** right to the file `/app/tests-start.sh` using the command:
```shell
chmod +x /app/tests-start.sh
```

### Issues and information regarding the original project
When trying to use [the official project by tiangolo](https://github.com/tiangolo/full-stack-fastapi-postgresql), I faced all the issues bellow.

#### State of the project
It's not dead and will be updated in a distant future. However, it seems to be not up to date and hard to make it work currently.
[See the author's answer](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/469#issuecomment-1307173588)

#### Summary of the project issues and how to fix them
When running `docker-compose up -d`, I encountered the errors bellow.

##### Poetry, node and Celery errors
There are some issues with the project due to the non-maintenance of it. [Here is a post giving some solutions](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/469#issuecomment-1234374192)
Note : [[#Error when executing docker-compose]] is included in the post.

##### Error when executing docker-compose
(Included in [[#Poetry, node and Celery errors]])
- URL to install Poetry on Docker images returns a 404. Poetry changed their install script.
- There is a PR to fix this : https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/485/files
- Search for `https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py` in the project and replace it by `https://install.python-poetry.org`.
- There is no more issues with Poetry.

##### Apple Silicon issues with backend image
Then, Apple Silicon user might still run into the error `The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested`.
To solve it, open **Docker Desktop** > **Settings** > **Features in development** > **Use Rosetta**...
Warning: the first time you run `docker-compose up -d`, you might still have the error message. Run it a second time to have it working as expected.

##### Error when running backend
[Solution found in the post](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/509)
The backend image was crashing seconds after starting and showing the error message bellow while inspected on Docker Desktop : 
```
AttributeError: module 'h11' has no attribute 'Event'
```
To fix it, open the file **backend/app/pyproject.toml** and add the line `httpcore = "0.11.1"` underneath the line 7 `[tool.poetry.dependencies]`.
Then, delete the container and the image from Docker, and run docker `docker-compose up -d`.

##### Backend started, but displays the message `Bad request` when URL is called
When reading the README.md, I saw they explained how to work with the backend.
We must open the terminal, go into the folder **backend/app** and run `poetry install`.
There is an error regarding the package **typed_ast**. After investigation, it appears this package is supported only for the Python version inferior than 3.8.