# DevOps Learning Journal

## Day 1

Started the E-Commerce DevOps Project.

Tasks completed:
- Created GitHub repository
- Cloned repository
- Created project structure
- Created first feature branch


# DevOps Learning Journal

-----

## Day 1 - Git

### Topics Learned
- git clone 
- git branch
- git add
- git commit
- git push
- git pull

### Commands

 git clone (we clone the repository to our local machine)
 git add   (we add the files to the staging area)
 git commit (we commit the changes to the local repository)
 git push (we push the changes to the remote repository)

 ### Real-time Notes

 In our daily work, we use Git pull to get the latest changes from the remote repository. We can see the changes made by the team members. 
 If we can do any changes in the code by the end of the day, first we need to check the status of the repository using git status command. If there are any changes, we need to add and commit the changes before pushing them to the remote repository. By using git add . we stage all the changes and then we can commit them using git commit -m "Commit message". always need to write a proper commit massage to understad the changes made in the code. After committing the changes, we can push them to the remote repository using git push command. Before pushing the changes, we need to make sure that we are on the correct branch. we have created a feature branch for our work, so we need to switch to that branch using git checkout <feature-branch> command. After switching to the correct branch, we can push the changes to the remote repository.



 ---------------------------

 ### Day 2 - Linux

 ### Commands Learned

 - pwd (print working directory)
    - ls (list files and directories)
    - cd (change directory)
    - mkdir (make directory)
 - touch (create a new file)
    - rm (remove files or directories)
    - cp (copy files or directories)
    - mv (move or rename files or directories)
    - cat (concatenate and display file content)
    - echo (display a line of text)
    - man (display the manual for a command)
 - less (view file content one page at a time)
    - head (display the first few lines of a file)
    - tail (display the last few lines of a file)
    - find (search for files and directories)
    - grep (search for text in files)
    - chmod (change file permissions)
    - chown (change file ownership)
    - ps (display running processes)
    - kill (terminate a process)
 - ps aux (display detailed information about running processes)
    - top (display real-time system resource usage)
    - df (display disk space usage)
    - df -h (display disk space usage in human-readable format)
    - du -h (display directory space usage in human-readable format)
    - du -sh (display total size of a directory in human-readable format)
    - free -h (display memory usage in human-readable format)
    - free -m (display memory usage in megabytes)
    - du (display directory space usage)
    - ifconfig (display network interface configuration)
    - ping (test network connectivity)
    - ssh (secure shell for remote access)
    - scp (secure copy files between hosts)

-----

###### Linux Production Trobleshooting Checklist

1. Check CPU and Memory 
   top

2. Check application process
   ps -ef | grep java

3. Check memory usage
   free -m

4. Check disk usage
   df -h

5. Find  large files and directories
   du -sh /var/*

6. Check application logs
   tail -f /var/log/application.log

7. Search for specific errors in logs
   grep "ERROR" /var/log/application.log

   