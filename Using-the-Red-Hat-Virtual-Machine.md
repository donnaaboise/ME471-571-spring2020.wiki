 
You should all have accounts on OITs "Virtual Machine".  This is basically a custom built bare-bones Red Hat installation.   We all have access to this machine, but there is no scheduling.  

### Logging into the virtual machine. 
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

