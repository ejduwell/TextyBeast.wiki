# Useful Info for MCW Users:

This page contains information which may be useful for users at The Medical College of Wisconsin

## Installing TextyBeast on MCW's RCC Cluster:

If you are an MCW user wishing to run an instance of TextyBeast on the Research Computing Cluster:

  * Install instructions to run jobs on the cluster only are [here](https://github.com/ejduwell/TextyBeast#for-running-jobs-on-remote-slurm-cluster-only).

  * Install instructions to run jobs on the cluster and locally are [here](https://github.com/ejduwell/TextyBeast#to-be-able-to-run-jobs-locally-and-on-remote-slurm-cluster).

  * When you reach the install step where you run [setup.sh](https://github.com/ejduwell/TextyBeast/blob/main/textyBeastLocal/setup.sh) you will be asked to enter a username and hostname for the cluster

  * The username should be your MCW username 

  * The hostname for the primary SLURM cluster at MCW is: `login-hpc.rcc.mcw.edu`

  * I recommend setting the the remote installation directory to somewhere within your scratch directory on the cluster.

  * That will be at `/scratch/g/<enterYourAccountName>`

## Checking Job Status of Jobs on Cluster:

  * If for some reason you are concerned about the status of a job on the cluster (taking a long time.. suspect something crashed? .. stuck in queue? .. etc.), you can check on the status of your job in a number of different ways:
       1) you can ssh into the cluster and check the queue list
          open a new terminal window and run:
          ```
          ssh yourUsername@login-hpc.rcc.mcw.edu
          squeue
          ```
          This should list the status of jobs either running or in the queue.

          You can find your job on the list either by the job number (textyBeast announces these in the command line output)
          or by looking for jobs listed under your username.

## RCC Cluster Page:

The research computing team at MCW has an internal webpage which has a lot of generally useful info if you are new to using the high performance computing resources at MCW. A link to their page is listed below:

* [MCW Cluster Quickstart Page](https://docs.rcc.mcw.edu/user-guide/quickstart/) (Note: you may need to be on MCW's network or have a VPN to view...)
