_Note: the information bellow are Joff's notes while trying to have the [full-stack-fastapi-postgresql](https://github.com/tiangolo/full-stack-fastapi-postgresql) working._

2023-07-14 21:16 #project #active #fastapi #datascience 

## 🎯 Objective
- Install the template provided by FastAPI to start with a decent boilerplate.

## 🏆 Definition of success
- Project up and running using the template.

## 🔗 Ressources
- [Link to the template](https://github.com/tiangolo/full-stack-fastapi-postgresql)
- [Author answer regarding the state of the project](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/469#issuecomment-1307173588)

## 📒 Tasks
- [ ] Figure out if we should start a new project from scratch without template, and use this template as an example to discover new technologies we could implement.

## 📔Journal

### 2023-07-16
- Facing many more issues that were solved
- Current issue I am facing is related to a Python lib not compatible with Python > 3.8. Since Conda only support Python > 3.8, I'm starting to question wether or not we should use the template...

### 2023-07-15
- Generated project doesn't work
- Attempted to fix some issues

### 2023-07-14
- Creation of this projet's note
- Generation of a new project using this template

## 📝 Notes

### Where to find all the parameters defined during setup
All the provided parameters are in the file `cookiecutter-config-file.yml`

### State of the project
It's not dead and will be updated in a distant future. However, it seems to be not up to date and hard to make it work currently.
[See the author's answer](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/469#issuecomment-1307173588)

### Requirements
- All the requirements are displayed in **Readme.md**, as well as the instructions.
- The project requires Docker, Docker Compose and Poetry.
- Poetry is a Python package manager. It replaces **requirements.txt**.
- To install Poetry: 
```python
curl -sSL https://install.python-poetry.org | python3 -
```

### Summary of the project issues and how to fix them
When running `docker-compose up -d`, I encountered the errors bellow.

#### Poetry, node and Celery errors
There are some issues with the project due to the non-maintenance of it. [Here is a post giving some solutions](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/469#issuecomment-1234374192)
Note : [[#Error when executing docker-compose]] is included in the post.

#### Error when executing docker-compose
(Included in [[#Poetry, node and Celery errors]])
- URL to install Poetry on Docker images returns a 404. Poetry changed their install script.
- There is a PR to fix this : https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/485/files
- Search for `https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py` in the project and replace it by `https://install.python-poetry.org`.
- There is no more issues with Poetry.

#### Apple Silicon issues with backend image
Then, Apple Silicon user might still run into the error `The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested`.
To solve it, open **Docker Desktop** > **Settings** > **Features in development** > **Use Rosetta**...
Warning: the first time you run `docker-compose up -d`, you might still have the error message. Run it a second time to have it working as expected.

#### Error when running backend
[Solution found in the post](https://github.com/tiangolo/full-stack-fastapi-postgresql/issues/509)
The backend image was crashing seconds after starting and showing the error message bellow while inspected on Docker Desktop : 
```
AttributeError: module 'h11' has no attribute 'Event'
```
To fix it, open the file **backend/app/pyproject.toml** and add the line `httpcore = "0.11.1"` underneath the line 7 `[tool.poetry.dependencies]`.
Then, delete the container and the image from Docker, and run docker `docker-compose up -d`.

#### Backend started, but displays the message `Bad request` when URL is called
When reading the README.md, I saw they explained how to work with the backend.
We must open the terminal, go into the folder **backend/app** and run `poetry install`.
There is an error regarding the package **typed_ast**. After investigation, it appears this package is supported only for the Python version inferior than 3.8.

