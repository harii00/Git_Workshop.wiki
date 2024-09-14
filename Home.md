1) install github 

2) create an account in github with your personal mail id

3) check the git version in your terminal using "**git --version**" command

![image](https://github.com/user-attachments/assets/e9bdf109-ba04-4625-8c98-af02b727d89c)

4) then go to the terminal and use 

    -> **git config --global user.name "harii00"**

    -> **git config --global user.email "hariharasudhann2005@gmail.com"**

    to configure the git in your system with your name and your email id

![image](https://github.com/user-attachments/assets/7f93639c-0636-45f0-af0a-fbbd056e2148)

5) to view the name and mail used in your github, use the below commands 
   
   -> **git config user.name**

   -> **git config user.email**

![image](https://github.com/user-attachments/assets/abb1d854-d118-477f-ab71-07a85ae68a66)

6) came to know about wiki in github repository -> "**wiki**" present in the github is used to makes notes kinda like notion, google notes and stuff

7) create a directory in your system (I've created the directory as  C:\Attended_Trainings\Git_workshop\7376232CB119_HARI )
8) open the created directory and open it in the terminal 
9) write the below command in the opened terminal

   -> **git init**


![image](https://github.com/user-attachments/assets/db556052-9891-4376-a4bb-5badf4f897cf)

10) create a todo list in your directory and write something in that file

11) use the below command in the terminal to add the file you have created to the **_git staging area_**

    staging area -> it is the temporary area where the files are stored before further proceeding

    -> **git add .\todo.txt**

12) to save your file from the staging area to the git you should use the below command

    -> **git commit -m "added todo"**

     **-m** in the above command is a flag that allows you to provide the# #  _commit message_ directly in the command.

![image](https://github.com/user-attachments/assets/1a7623cb-ff06-4e32-90c3-f33df6975220)

13) -> **git remote add origin https://github.com/harii00/Git_Workshop.git**

       This is used to link your local Git repository(repo in your system) to a remote repository hosted on GitHub.

       `git remote add`: This adds a new remote repository to your local Git repository. A remote is a version of your project that is hosted on the 
        internet or another network. Typically, it's used for collaboration with others.

       `origin`: This is the name you are giving to the remote repository. "origin" is a common convention for naming the primary remote repository, but 
        you can name it anything.

    -> **git branch -M main**

       
       the above command is used to change the branch from **master** to **main**

    -> **git branch**

       the above command shows the branch in which the repository is present

    -> **git push -u origin main**

       to push your local branch to a remote repository and set up tracking so future pushes and pulls are easier.


![image](https://github.com/user-attachments/assets/9eaac75e-2563-43e9-9aaf-5aaab4b13c65)


14) **git branch --help** command is used to direct us to the branch manual page where you can see the various options of the **branch**



15) how to collaborate with others in a project 

--> open a repository --> go to settings --> go to collaborators --> add people --> Search by username, full name, or email





git la erkanave irutha todo la 5th point add pannirukka


![image](https://github.com/user-attachments/assets/265441f8-f285-4205-8902-4424e47f9f20)


