# Running Jupyter notebooks remotely

In what follows, the *remote machine* refers to the virtual machine. The *local machine* is your desktop or laptop machine.

Jupyter notebooks can be created, and edited on a local machine,  but stored and run on a remote machine.  To connect your local browser (where a remote notebook will be edited), use the following commands: 

1.  Log into the **remote machine** and issue the following command at the bash command prompt:

        (remote) $ jupyter notebook --no-browser --port=8100

where the port number 8100 is replaced by your number.   Please use a port number ending in the number you were assigned in class.  

2.  On the **local machine**, you will issue the command : 

        (local) $ ssh -N -f -L 127.0.0.1:8100:127.0.0.1:8100 donnacalhoun@me471.boisestate.edu

where you will replace 8100 with your port number, and replace the username/domain above with your user name/domain.

3.  In **local browser**, navigate to the URL

        (local) $ http://127.0.0.1:8100/

again, replacing the port number with your port value.

You can now create, edit, and run  Jupyter notebooks that are stored on the remote machine.  

## More information

For more information on how to run Jupyter notebooks remotely, see 

* [Running a Jupyter notebook from a remote server](https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/)
* [Running Jupyter notebooks remotely with slurm](https://alexanderlabwhoi.github.io/post/2019-03-08_jpn-slurm/)


### Copy local notebooks to remote machine

To copy locally stored notebooks to the remote machine, do the following

    (remote) $ cd
    (remote) $ mkdir notebooks       # Or use another directory name
    
Then on the local machine

    (local) $ # cd to location of local notebooks
    (local) $ scp my_notebook.ipynb yourusername@me471.boisestate.edu:notebooks

**Note** : Be sure to use the `:` in specifying the copy location. 