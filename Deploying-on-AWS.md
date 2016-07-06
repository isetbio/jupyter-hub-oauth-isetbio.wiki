This page is a note to self (benjamin.heasly@gmail.com) or anyone else interested in setting up our JupyterHub server with Matlab and isetbio, on an AWS cloud instance.

My goal is to make it easy for us to set up and tear down server instances at will.  This will allow us to do cool and useful things.  For example, we could launch a big server with lots of CPU and RAM to support many concurrent users in a classroom setting, then shut it down before it becomes expensive. 

Docker helps a lot with making the setup easy.  It also helps that we are keeping our Jupyter notebooks in a separate [notebooks](https://github.com/isetbio/notebooks) repository.

But there will still be some steps to follow and instance-specific config to manage, like Google OAuth setup and creating user accounts.  This page outlines what we need to do each time.

# Repositories
This GitHub repository ([isetbio/jupyter-hub-oauth-isetbio](https://github.com/isetbio/jupyter-hub-oauth-isetbio/)) contains the Dockerfile and related config files for our Dockerized version of JupyterHub.  Our Docker image contains:
 - [JupyterHub](https://github.com/jupyterhub/jupyterhub) with Google OAuth
 - [isetbio](https://github.com/isetbio/isetbio) code
 - [RemoteDataToolbox](https://github.com/isetbio/RemoteDataToolbox) code

When we commit to master on this repository, we trigger an automated build of our Docker image at [DockerHub](https://hub.docker.com/r/ninjaben/jupyter-hub-oauth-isetbio/).  That's the image we use when we get to AWS.


# AWS Deployment
From AWS we can launch a machine instance and from there we can launch a Docker container based on our Docker image.

### Launch Instance
I launch the instance through the AWS web console.  I have been using `m4.large` instance types because they are the cheapest type with 8GB of memory.  We could explore other instance types.

The AMI for our instance must have:
 - Docker, which runs our server container
 - Matlab, which runs our code

We have been using a special AMI built in-house at UPenn for the Brainard lab.  This AMI has Matlab installed and configured to use a Matlab license server which we administer in-house at Penn.  The name of this AMI is **Matlab 2015b**.

I created another AMI built on top of this one which contains additional config for launching our JupyterHub isetbio server.  This one is called **Jupyter Hub OAuth isetbio**.  This is the best image to launch from.

The instance needs to access our Matlab license server through our AWS VPN.  It also needs to allow admin ssh access and general web access.  For our Brainard lab AWS account, this means we should select two security groups: `default` and `web`.

### Launch Server Container
Once the instance is launched from Amazon, I ssh to it and launch the sever from the command line.  An alternative would be to use Amazon ECS to launch the container automatically.  For simple deployments like this, I think ECS is too complicated and not worth the hassle of remembering how to use it.

It is good to update the Docker image first.
```
sudo docker pull ninjaben/jupyter-hub-oauth-isetbio
```

I use [tmux](https://tmux.github.io/) so that I can close my ssh session without bringing down the server.  I direct all output from the server to a log file, `jupyter.log`.  From the ssh console:
```
tmux
./deploy-jupyter > jupyter.log 2>&1
# ctrl-o, d
```
The first line starts a tmux session.

The second line uses our `deploy-jupyter` script to handle fussy details, including:
 - remembering the command to mount Matlab from the host into the running Docker container
 - specifying our Google OAuth client credentials
 - creating and setting up our self-sighed SSL certificate
 - specifying who is the default admin user (me)

The last line says to press the key combo `ctrl-o, d` which detaches from the tmux session and leaves it running.  So when we close the ssh session and go away, the server will continue running and appending to `jupyter.log`.

Note: usually tmux uses `ctrl-b` for key combos.  But for some reason on AWS it came bound as `ctrl-o`.

We can see the tmux session still running with `tmux ls`:
```
>> tmux ls
0: 1 windows (created Mon Jun 27 17:44:33 2016) [117x28]
```

`0` is the name of our tmux session.  We can attach to this session later with `tmux attach-session -t 0`.  This would let us do things like stop or restart the server.

We can view the server log without tmux: `tail -f jupyter.log`.

# Allow Google OAuth
We need to tell Google that the new instance is allowed to use OAuth.  This amounts to registering the DNS name of the new instance with our Google OAuth application:
 - Go to Google Developer Console (my account)
 - Credentials
 - Choose the AWS client id
 - Add an Authorized JavaScript origin like `https://ec2-52-38-19-56.us-west-2.compute.amazonaws.com`
 - Add an Authorized Redirect URI like `https://ec2-52-38-19-56.us-west-2.compute.amazonaws.com/hub/oauth_callback`
 - Save

# Logging In
We can access the running server at the DNS name of the Amazon instance, for example `https://ec2-52-38-19-56.us-west-2.compute.amazonaws.com`.  We get this value from the AWS console.

For now, we are using a self-signed SSH certificate for our server.  This means that our web browsers will complain when we first try to log in.  We will have to do some clicking around so that the browser will allow us to "proceed anyway".

Users will be asked to sign in with Google.  At first, nobody will be allowed to access the server.  An administrator (me) will have to add each user to the JupyterHub "whitelist" of authorized users.  Each user name will be the email address of the user's Google account:
 - Admin
 - Add Users
 - Paste in user names (Google account emails)

# When Users Log In
Once a user logs in, they will be able to "Start My Server".  This will cause JupyterHub to spawn a server environment for use by that single user.

We have configured our JupyterHub to do some setup just before this happens:
 - We clone or update our repository of Jupyter [notebooks](https://github.com/isetbio/notebooks) into the user's home folder at `~/toolboxes/notebooks`.
 - Before updating, we `git reset --hard`.

That way users will see the latest "official" versions of our shared notebooks.  This is somewhat like giving users read-only access to our shared notebooks.  But it leaves the option letting each user play in his or her own sandbox.  It also leaves us the option of making changes and pushing them back to the repo.

The extra step will add a few seconds to the "Start My Server" time.  It might even time out and give an error page (argh).  Refreshing after a few seconds should fix it.  The user should see some notebooks and/or folders that they can browse.  These should correspond to the root of our notebooks repository. 

# Updating Toolboxes
WIP...

# Notebook Folders
It is awkward but possible to arrange notebooks in folders using the Jupyter Hub web interface:
 - on the right, choose New -> Folder
 - make a folder with a name like `subfolder`
 - select a single notebook with a check box
 - choose Rename
 - type in a name that includes the folder name like `subfolder/my-notebook`
 - save
 - (optional) delete the original notebook

