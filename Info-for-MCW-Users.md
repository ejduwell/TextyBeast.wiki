# Useful Info for MCW Users:

This page contains information which may be useful for users at The Medical College of Wisconsin

## Installing TextyBeast on MCW's RCC Cluster:

If you are an MCW user wishing to run an instance of TextyBeast on the Research Computing Cluster:

  * Install instructions to run jobs on the cluster only are [here](https://github.com/ejduwell/TextyBeast#for-running-jobs-on-remote-slurm-cluster-only).

  * Install instructions to run jobs on the cluster and locally are [here](https://github.com/ejduwell/TextyBeast#to-be-able-to-run-jobs-locally-and-on-remote-slurm-cluster).

  * When you reach the install step where you run [setup.sh](https://github.com/ejduwell/TextyBeast/blob/main/textyBeastLocal/setup.sh) you will be asked to enter a username and hostname for the cluster

      - The username should be your MCW username 

      - The hostname for the primary SLURM cluster at MCW is: `login-hpc.rcc.mcw.edu`

      - It will also have you specify the full path to where you want to install TextyBeast on the cluster

      - I recommend setting the the remote installation directory to somewhere within your scratch directory on the cluster.

      - That will be at `/scratch/g/<enterYourAccountName>`

## Checking the Status of Jobs on Cluster:

  * If for some reason you are concerned about the status of a job on the cluster (taking a long time.. suspect something crashed? .. stuck in queue? .. etc.), you can check on the status of your job in a number of different ways:

       1) You can ssh into the cluster and check the queue list
          open a new terminal window and run:
          ```
          ssh yourUsername@login-hpc.rcc.mcw.edu
          squeue
          ```
          This should list the status of jobs either running or in the queue.

          You can find your job on the list either by the job number (textyBeast announces these in the command line output)
          or by looking for jobs listed under your username.

       2) Alternatively: you can also access the cluster via a web-based-gui at https://ondemand.rcc.mcw.edu/ when you are on or vpn-ed into 
          MCW's network.
          - there is a 'Jobs' tab at the top of the OnDemand dashboard where you can check the status of your jobs
          - from the OnDemand dashboard page you can also use the 'Files' tab to navigate to your installation.
          - within the 'Files' navigator, there is a handy button near the top that says '>_Open in Terminal'
          - clicking that button will open a web-based terminal emulator 
          - there you can run `squeue` to get the status of your job like above.

       3) You can also have the SLURM cluster send you email notifications when your job starts and finishes.
          (You probably already did this in the installation process)

          - To configure this, you must edit the files [textyBeast_v1_slurm.sh](https://github.com/ejduwell/TextyBeast/blob/main/textyBeast_v1_slurm.sh) and [pyAnWhsp_v1_slurm.sh](https://github.com/ejduwell/TextyBeast/blob/main/pyAnWhsp_v1_slurm.sh) located in the main TextyBeast directory wherever you installed it on the cluster.

          - At the very top of this file under a commented header that reads `SLURM JOB INFO PARAMETERS` you should see a list of options all listed after `#SBATCH`:
            ```
            # SLURM JOB INFO PARAMETERS
            # ====================================================
            #SBATCH --job-name=dtaScrape
            #SBATCH --ntasks=1
            #SBATCH --mem-per-cpu=10gb
            #SBATCH --time=01:25:00
            #SBATCH --account=tark
            ##SBATCH --qos=dev
            #SBATCH --partition=gpu
            #SBATCH --gres=gpu:1
            #SBATCH --mail-type=ALL
            #SBATCH --mail-user=eduwell@mcw.edu
            ```
          - set the `--mail-type` option equal to ALL and the `--mail-user` option equal to your MCW email address. This will tell the
            cluster to send you an email when your job starts and finishes.
   
   * If you need to cancel a job, you can do so by ssh-ing in and running `scancel yourJob#`

   * Can also cancel via the terminal emulator or Jobs tab in the OnDemand gui linked above

## RCC Cluster Page:

The research computing team at MCW has an internal webpage that has a lot of generally useful info if you are new to using the high performance computing resources at MCW. Links to their page are listed below:

(Note: you may need to be on MCW's network or have a VPN to view...)

* [RCC Home Page](https://docs.rcc.mcw.edu/)
* [MCW Cluster Quickstart Page](https://docs.rcc.mcw.edu/user-guide/quickstart/) 
