This page is a note to self and else anyone interested in setting up our JupyterHub server with Matlab and isetbio, on an AWS cloud instance.

# Repositories
This GitHub repository ([isetbio/jupyter-hub-oauth-isetbio](https://github.com/isetbio/jupyter-hub-oauth-isetbio/)) contains the Dockerfile and related config files for our Dockerized version of JupyterHub.  Our Docker image contains:
 - [JupyterHub](https://github.com/jupyterhub/jupyterhub) with Google OAuth
 - [isetbio](https://github.com/isetbio/isetbio) code
 - [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox) code

When we commit to master on this repository, we trigger an automated build of our Docker image at [DockerHub](https://hub.docker.com/r/ninjaben/jupyter-hub-oauth-isetbio/).  That's the image we use when we get to AWS.

# AWS Deployment
From AWS we can launch a machine instance and from there we can launch a Docker container based on our Docker image.

### Launch Instance
I launch the instance through the AWS web console.  I have been using `m4.large` instance types because they are the cheapest type with 8GB of memory.  We might want to consider other options with more memory, which might be necessary for multiple concurrent Matlab users.  The higher cost might be tolerable if we run the instances for just a short time.

The AMI for our instance must have:
 - Docker, which runs the container
 - Matlab, which runs our code

We have been using a special AMI built in-house at UPenn for the Brainard lab.  This AMI has Matlab installed and configured to use a Matlab license server which we administer in-house at Penn.

### Launch Server Container
Once the instance is launched from Amazon, I ssh to it and launch the sever from the command line.  An alternative would be to use Amazon ECS to launch the container automatically.  For simple deployments like this, my opinion is that ECS is too complicated and not worth the hassle of remembering how to use is.

I use [tmux](https://tmux.github.io/) so that I can close my ssh session without bringing down the server.  I direct all output from the server to a log file, `jupyter.log`.  From the ssh console:
```
tmux
./deploy-helper > jupyter.log 2>&1
# ctrl-b, d
```
The first line starts a tmux session.

The second line uses our `deploy-helper` script to handle fussy details, like remembering the command to mount Matlab from the host into the running Docker container.  This file also contains our secret credentials for using Google OAuth.

The last line is hot keys that let us exit the tmux session without stopping the server.  Now we can close the ssh session and the server will continue running and appending to `jupyter.log`.

We can see the tmux session still running with `tmux ls`:
``
>> tmux ls
0: 1 windows (created Mon Jun 27 17:44:33 2016) [117x28]
``

`0` is the name of our tmux session.  We can attach to this session later with `tmux attach-session -t 0'.  This would let us stop or restart the server.

We can view the server log without worrying about tmux.  Just `tail -f jupyter.log`.

# Log 

# Launch Individual JupyterHub Servers 

We have a separate [notebooks](https://github.com/isetbio/notebooks) repository which holds our Jupyter Notebook files.  These are the "official" or "front porch" notebooks that we want to share with others to demonstrate isetbio.

WIP...