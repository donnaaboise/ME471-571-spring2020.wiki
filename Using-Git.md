# Using Git version control

If you'd like to have the latest demonstration codes easily available, you can "clone" them from the Git repository.  

First, make sure you have the Git version control system.   To see if you have it, try

    $ which git

If nothing is returned (or `git` is not found), you will need to install it.  You can easily install it through  Mac Ports (OSX), HomeBrew (OSX), apt-get (Ubuntu Linux), yum (RedHat) or some  other package manager.  

You can check your version of git with this command : 

    $ git --version
    git version 2.24.0


## Cloning the Parallel Computing site

Once you have git installed, do the following. 

    $ cd
    $ mkdir Parallel_Computing    # or any name you'd like
    $ cd Parallel_Computing
    $ git clone https://github.com/donnaaboise/ME471-571-spring2020.git

This will 'clone' the repository into your newly created directory.   You should see something like this : 

    $ cd ME471-571-spring2020
    $ ls -lh Week_01/Wed
    total 240K
    -rw-r--r-- 1 calhoun staff 5.3K Jan 15 20:21 mean_demo0.ipynb
    -rw-r--r-- 1 calhoun staff  71K Jan 15 17:30 mean_demo1.ipynb
    -rw-r--r-- 1 calhoun staff  62K Jan 15 13:50 multiprocessing_demo0.ipynb
    -rw-r--r-- 1 calhoun staff 3.9K Jan 15 17:10 multiprocessing_demo1.ipynb
    -rw-r--r-- 1 calhoun staff 1.4K Jan 15 16:15 multiprocessing_demo2.ipynb
    -rw-r--r-- 1 calhoun staff 1.4K Jan 15 15:17 overview_01_15_2020.ipynb
    -rw-r--r-- 1 calhoun staff 1.2K Jan 16 21:09 pipe_demo0.ipynb
    -rw-r--r-- 1 calhoun staff  16K Jan 15 15:38 shell_demo0.ipynb
    -rw-r--r-- 1 calhoun staff  63K Jan 15 15:51 shell_demo1.ipynb


## Obtaining an account on GitHub

If you don't already have an account on Git, I suggest you get one.   The reason for this is that you will want to have your own version of the source code we use in class.  That way, you can made modifications, etc and save them to your "fork" of the repository.  Navigate to the main 
[GitHub](http://www.github.com) page now and create an account.  

Once you have an account, go to the [ME471](https://github.com/donnaaboise/ME471-571-spring2018) site and hit "Fork" in the upper right corner.  This will create a copy of the repository in your own account.  You will have permission to write to this copy of the repository, so this will be a good way for your to store any changes you might make.   Of course, everything you do here will be public, so you may not want to store your homework solutions here. 

### Add yourself as a "remote"

In order to be able to push changes to your fork of the main repo, you will need to add yourself as a "remote". 

    $ git remote add <<remote_name>> https://github.com/<your account name>/ME471-571-spring2020.git

For a <remote_name>, you might want to use your own name, for example.   

You can see that you successfully added yourself as a remote by issuing the command

    $ git remote -vv
    origin  git@github.com:donnaaboise/ME471-571-spring2020.git (fetch)
    origin  git@github.com:donnaaboise/ME471-571-spring2020.git (push)

You should see the above, plus to more lines showing links to your version of the repo. 


## Some basic Git commands : 

Suppose you have just made a change to your Jupyter notebook, or some other file, and want to save it to your git repo.  How to you push this change to your repository?  There is a three-step procedure.  For sake of example, let's suppose the file you want to change is "myfile.py", in the directory "Week_02/Wed".  

    $ cd Week_02/Wed
    $ ls
    myfile.py
    $ more myfile.py
    more myfile.py


Let's make a small change to this file using `cat` (enter Ctrl-C to exit) : 

    $ cat >> myfile.py
    $ cat >> myfile.py
    print("Goodbye!")
    ^C
    $ more myfile.py 
    print("Hello, World!")
    print("Goodbye!")

And run it to make sure it works before committing it : 

    $ python myfile.py
    Hello, World!
    Goodbye!   

So now, you want to update your changes : 

    $ git status
    On branch master
    Your branch is ahead of 'origin/master' by 1 commit.
    (use "git push" to publish your local commits)

    Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore <file>..." to discard changes in working directory)
        modified:   myfile.py

    no changes added to commit (use "git add" and/or "git commit -a")

You see that your file 'myfile.py' has been changed.  So now, you want to "add" your changes (or stage them) and then commit the changes. 

    $ git add myfile.py

and check its status

    $ git status .
    On branch master
    Your branch is ahead of 'origin/master' by 1 commit.
       (use "git push" to publish your local commits)

    Changes to be committed:
      (use "git restore --staged <file>..." to unstage)
            modified:   myfile.py

Commit the file (and add a message): 

    $ git commit -m "Updated with new message"
    [master 2d1dddb] Updated with new message
     1 file changed, 1 insertion(+)

and finally push your changes. 

    $ git push <remote_name>
    Enumerating objects: 14, done.
    Counting objects: 100% (14/14), done.
    Delta compression using up to 8 threads
    Compressing objects: 100% (4/4), done.
    Writing objects: 100% (10/10), 734 bytes | 734.00 KiB/s, done.
    Total 10 (delta 2), reused 0 (delta 0)
    remote: Resolving deltas: 100% (2/2), completed with 1 local object.
    To github.com:donnaaboise/ME471-571-spring2020.git
       dcdad58..2d1dddb  master -> master

Note that if you leave off the <remote_name>, you will get an error, since you do not have permission to push to 'origin'.   

That is it!  


