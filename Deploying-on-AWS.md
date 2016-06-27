This page is a note to self and anyone interested about setting up our JupyterHub server with Matlab and isetbio, on an AWS cloud instance.

# Repositories
This GitHub repository ([isetbio/jupyter-hub-oauth-isetbio](https://github.com/isetbio/jupyter-hub-oauth-isetbio/)) contains the Dockerfile and related config files for launching our Dockerized version of JupyterHub, plus Matlab, plus [isetbio](https://github.com/isetbio/isetbio) and [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox).

We have another [notebooks](https://github.com/isetbio/notebooks) repository which holds our Jupyter Notebook files.  These are the "official" or "front porch" notebooks that we want to share with others to demonstrate isetbio. 

When we commit to master on this repository, we trigger an automated build of our Docker image at [DockerHub](https://hub.docker.com/r/ninjaben/jupyter-hub-oauth-isetbio/).  That's the image we use when we get to AWS.

# The JupyterHub server



WIP...