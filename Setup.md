To get an experiment running on GCP follow the next steps:
1. Create the following directory node-manager/run
2. Copy the contents of the folder node-manager/run-gpc to the run directory just created
3. Update the gcp configuration in the infrastructure file with your project name, region, zone, etc.

***

Execute the following tasks before starting the experiment:

`cd node-manager; npm install`

`cd node-manager; pip3 install -r requirements.txt`

`cd node-agent; npm install`

The do_run.sh script should run all the stages of an experiment. However, there is a synchronization problem between the python script that is collection the MAC addresses of the deployed VMs and the installation of the node agent stage. Thus, run these two commands first and the proceed with running the script.

`node app.js boostrap`

`python get_macs.py`

`./add_ssh_key.sh ubuntu`

`./do_run.sh`

**IMPORTANT:**

You need to upload a public ssh key to the VMs before trying to install the node-agent on the VMs.
The way to upload the key is by running the _add_ssh_key.sh_ script in the node-manager directory having the username you want to be associated with that key as an argument. After performing this step, go to line 45 in the file _02_agent.js_ and change the value for the ansible-playbook argument _--public-key_ to the name of your key (TODO: make this a configuration option or environment variable in the future).

The _ansible_user_ inventory variable needs to have the same value as the user specified for the comment option (-C) when generation the ssh key before running the agent playbook. Use the name _ubuntu_ for now.