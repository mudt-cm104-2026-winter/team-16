# Container

This page explains why our car ratings app runs in a container and why the
Dockerfile is written the way it is. The commands themselves are in the
`Dockerfile`; here we describe the reasons behind them.

## Why does the app run in a container at all?

Without a container, everybody who wants to run the app has to install the
right Python version, create a virtual environment and install the exact
dependencies first. Small differences between laptops (another Python version,
another operating system, a missing package) can break the app on one machine
while it works on another.

A container image packs everything the app needs into one unit: the Python
runtime, the pinned dependencies from `requirements.txt` and our code. The
image runs the same way on every laptop and every server that has Docker, so
"it works on my machine" is no longer a problem. Starting the app becomes a
single `docker run` command.

The image is also the base for the next step: with Docker Compose the app
will run next to a Postgres database, and the whole stack will start with one
command.

## Which base image, and why that one?

We use `python:3.12-slim`.

- It is an official Python image, maintained by the Docker and Python
  community, so we can trust it and it gets security updates.
- The version is pinned to `3.12`. With `:latest` the image could silently
  switch to a newer Python version on the next build and break the app. A
  pinned tag makes every build reproducible.
- `slim` is a reduced Debian image. It contains what is needed to run Python
  but leaves out compilers, documentation and many tools we do not need. The
  image is much smaller, it downloads faster, and with fewer installed programs
  there are fewer possible security problems. Our dependencies (FastAPI,
  Uvicorn, Jinja2, python-multipart) are pure Python wheels, so we do not need
  the build tools of the full image.

## What does each step in our Dockerfile achieve?

`FROM python:3.12-slim` sets the starting point: a small Linux system with
Python 3.12 already installed.

`WORKDIR /code` creates the folder `/code` inside the image and makes it the
current directory for all following steps and for the running app. This way
our files do not end up scattered in the root of the file system.

`COPY requirements.txt .` copies only the list of dependencies into the image
first, not the whole project.

`RUN pip install --no-cache-dir -r requirements.txt` installs the dependencies.
`--no-cache-dir` tells pip not to keep its download cache, which would only
make the image bigger and is never used again inside the image.

These two steps come before the code on purpose. Docker builds the image in
layers and reuses a layer from its cache as long as nothing it depends on has
changed. Our code changes often, `requirements.txt` changes rarely. Because the
dependencies are installed before the code is copied, a change in the code
only rebuilds the last layers, and the slow `pip install` step comes from the
cache. Rebuilding takes seconds instead of minutes.

`COPY app/ ./app/` copies our application code into `/code/app`. Only the
`app` folder is copied, so files like the virtual environment or the Git
history do not end up in the image. The `.dockerignore` file adds a second
safety net: it excludes `.git`, `.venv`, `.env` and caches from the build
context. This matters because our image is public on Docker Hub, and a
password in `.env` must never be inside it.

`EXPOSE 8000` documents that the app listens on port 8000 inside the
container. It does not publish the port by itself; that happens with
`-p 8080:8000` when the container is started.

`CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]` is the
command that runs when the container starts: Uvicorn serves the FastAPI app
from `app/main.py`. `--host 0.0.0.0` is important. Inside a container,
`127.0.0.1` (localhost) means the container itself, so an app that listens
only there cannot be reached from outside. `0.0.0.0` makes Uvicorn listen on
all network interfaces of the container, so the published port can reach it.
The command is written in the JSON (exec) form, so Uvicorn runs as the main
process of the container and receives the stop signal directly when we run
`docker stop`.
