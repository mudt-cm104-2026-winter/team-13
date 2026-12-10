# Why our app runs in a container

## Why does the app run in a container at all?

Our app only works if the right Python version and the right libraries are installed.
On our own laptops these differ: different operating systems, different Python
versions, different packages left over from other courses. That leads to the classic
problem "it works on my machine", but not on a teammate's.

A container packs the app together with everything it needs to run. The image is
built once from the Dockerfile, and it then runs the same way on every laptop and
later on a server. A new team member does not have to set up Python or install
libraries by hand. They only need Docker. The container is also isolated from the
rest of the computer, so the app cannot break other projects and other projects
cannot break the app.

## Which base image, and why that one?

We use `python:3.12-slim`. It is the official Python image, maintained by the
Docker and Python communities, so we can trust it and it receives security updates.

We chose version 3.12 so that every container uses the same Python version and we
avoid surprises from version differences. We chose the `slim` variant because it
contains only what is needed to run Python. The full image includes many build tools
that our app never uses. A smaller image downloads and builds faster, and every
program we leave out is one less program that could contain a security
vulnerability.

## What does each step in our Dockerfile achieve?

`FROM` sets the starting point: a small Linux system with Python 3.12 already
installed, so we do not install Python ourselves.

`WORKDIR /srv` sets the folder inside the container where the app lives. All
following steps run in this folder, so files end up in a predictable place.

`COPY requirements.txt .` copies only the list of libraries, not the code yet.

`RUN pip install --no-cache-dir -r requirements.txt` installs those libraries into
the image. The option `--no-cache-dir` stops pip from keeping its download cache,
which keeps the image smaller.

We copy the requirements and install them before copying the code on purpose. Docker
saves each step as a layer and reuses it if nothing changed. Our code changes often,
but our list of libraries rarely does. With this order, a code change only repeats the
last steps, and the slow installation is taken from the cache. This makes rebuilding
much faster.

`COPY app/ app/` copies our application code into the image. The folder must stay a
folder, because the app is started as the module `app.main`.

`EXPOSE 8000` documents that the app listens on port 8000. It does not open the port
by itself. That happens with `-p` when the container is started.

`CMD` says which program runs when the container starts: the web server uvicorn with
our app. The option `--host 0.0.0.0` matters. Inside a container, `127.0.0.1` means
"only this container", so requests forwarded from the laptop would never reach the
app. `0.0.0.0` makes the app listen on all network interfaces, so it can be reached
from outside the container.
