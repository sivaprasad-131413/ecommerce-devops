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

- git clone – Clone the remote repository to the local machine.
- git add – Stage changes before committing.
- git commit -m "message" – Save changes to the local repository.
- git push – Push commits to the remote repository.
- git pull – Fetch and merge the latest changes from the remote repository.

 ### Real-Time Git Workflow

1. Pull the latest code

git pull

2. Check repository status

git status

3. Stage changes

git add .

4. Commit changes

git commit -m "Added Linux learning journal"

5. Push to feature branch

git push origin feature/day2-linux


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


| Command | Purpose |
|---------|----------|
| pwd | Print current working directory |
| ls | List files and folders |
| cd | Change directory |
| mkdir | Create directory |
| touch | Create file |
| cp | Copy files |
| mv | Move or rename files |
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

   