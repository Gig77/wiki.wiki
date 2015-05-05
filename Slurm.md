# Installation

First make sure that all users submitting to SLURM have the same user and group id on all nodes!

    sudo apt-get install slurm-llnl

Open /usr/share/doc/slurm-llnl/slurm-llnl-configurator.html in a web browser, fill it out, press submit button, and save resulting configuration in file /etc/slurm-llnl/slurm.conf.

Copy /etc/slurm-llnl/slurm.conf on each node

Create a munge key

    sudo /usr/sbin/create-munge-key

Copy /etc/munge/munge.key on each node

Start slurm service

    sudo /etc/init.d/slurm-llnl start

Start munge

    sudo /etc/init.d/munge start

Test it

    srun --ntasks=12 --partition=global --label /bin/hostname
