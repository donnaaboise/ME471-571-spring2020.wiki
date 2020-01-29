 
You should all have accounts on OITs "Virtual Machine".  This is basically a custom built bare-bones Red Hat installation.   We all have access to this machine, but there is no scheduling.  

## Logging into the virtual machine. 
If you are on  campus, you can log in to the VM through a terminal window using your BSU username and password.
For example, you can log in as 

    $ ssh yourusername@ME471    ## e.g. donnacalhoun@ME471

If you have problems with the domain name, you can also try:

    @ME471.boisestate.edu
    @me471-lxt-01.boisestate.edu

If you are off-campus, you can log in using a [VPN](https://oit.boisestate.edu/network/vpn-services/). 

Once you are logged in, you will want to set up (or add to) a `.bash_profile` file that contains the following : 

    # file : .bash_profile
    # ......   
    # Add these lines. 
    export ANACONDA=/usr/local/anaconda3
    PATH=$ANACONDA/bin:./:$PATH
    export PATH

You can create or edit this file using `vi` or `nano`, or you can create it locally, and copy it to your account on the virtual machine using `scp` (see below).  This file should be stored in your home directory on the virtual machine.

After you have edited this file, run it at the command line, and check that you have set up your path correctly : 

    $ source .bash_profile
    $ which python

If the result is `/usr/local/anaconda3/bin/python`, you are good to go.  Next time you log in, this file will be run automatically, so will always access the correct Python executable.

## Instructions on compiling on the Virtual Machine : 

The version of MPI installed on the virtual machine is MPICH. 

1.  Write your C program using Nano or some other editor.  You may be able to use your local editor to edit remotely stored files.   For example, [Sublime Text](https://www.sublimetext.com) allows remote editing.

2.  Compile using the `mpicc` command 

        $ mpicc -o mpi_demo1 demo1.c array_util.c

3.  To run the executable, use `mpirun` : 

        $ mpirun -n 4 mpi_demo1

That's it!  

If you'd like to time the results, you can use

    $ time mpirun -n 4 mpi_demo1


