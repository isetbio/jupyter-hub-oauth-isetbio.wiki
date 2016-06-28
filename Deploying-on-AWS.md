This page is a note to self or anyone interested in setting up our JupyterHub server with Matlab and isetbio, on an AWS cloud instance.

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

We have been using a special AMI built in-house at UPenn for the Brainard lab.  This AMI has Matlab installed and configured to use a Matlab license server which we administer in-house at Penn.  The name of this AMI is "Matlab 2015b - ami-96f81ba5".

In fact, we have another AMI built on top of this one which contains all of the config outlined here for launching our JupyterHub isetbio server.  This one is called "Matlab 2015b...coming soon".

### Launch Server Container
Once the instance is launched from Amazon, I ssh to it and launch the sever from the command line.  An alternative would be to use Amazon ECS to launch the container automatically.  For simple deployments like this, my opinion is that ECS is too complicated and not worth the hassle of remembering how to use is.

I clone this repository in order to obtain our launcher script, called `deploy-helper`.  We must edit this file with a few bits of config, such as our secret credentials for using Google OAuth.

I use [tmux](https://tmux.github.io/) so that I can close my ssh session without bringing down the server.  I direct all output from the server to a log file, `jupyter.log`.  From the ssh console:
```
tmux
./deploy-helper > jupyter.log 2>&1
# ctrl-b, d
```
The first line starts a tmux session.

The second line uses our `deploy-helper` script to handle fussy details, like remembering the command to mount Matlab from the host into the running Docker container.

The last line is hot keys that let us exit the tmux session without stopping the server.  Now we can close the ssh session and the server will continue running and appending to `jupyter.log`.

We can see the tmux session still running with `tmux ls`:
```
>> tmux ls
0: 1 windows (created Mon Jun 27 17:44:33 2016) [117x28]
```

`0` is the name of our tmux session.  We can attach to this session later with `tmux attach-session -t 0`.  This would let us stop or restart the server.

We can view the server log without worrying about tmux.  Just do `tail -f jupyter.log`.

# Logging In
We can access the running server at the IP address or dns name of the Amazon instance.  We have to get this from the AWS console.

For now, we are using a self-signed SSH certificate for our server.  This means that our web browsers will complain when we first try to log in.  We will have to do some clicking and "proceed anyway".

Users will be asked to sign in with Google.  At first, nobody will be allowed to access the server.  An administrator (like benjamin.heasly@gmail.com) will have to add each user to the JupyterHub "whitelist" of authorized users.  Each user name will be the email address of the user's Google account.

# Individual JupyterHub Servers and Notebooks 
Once a user logs in, they will be able to "Start My Server".  This will cause JupyterHub to spawn a server environment for use by that user.

We have configured our JupyterHub to do some setup just before this happens:
 - We clone or update our repository of Jupyter [notebooks](https://github.com/isetbio/notebooks) into the user's home folder at `~/toolboxes/notebooks`.
 - Before updating, we `git reset --hard`.  That way users will see the latest "official" versions of our shared notebooks.  This is somewhat like giving users read-only access to our shared notebooks.  But it leaves the option letting each user play in his or her own sandbox.  It also leaves us the option of making changes and pushing them back to the repo.
