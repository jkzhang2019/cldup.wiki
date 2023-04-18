Welcome to the cldup wiki!
# cldup
CLean up DUPlicated files: A bash CML script that finds out/cleans up duplicated files. It creates a database of all the files, and identifies duplicated files base on the pre-scanned database.


Using Steps
1. Download the file cldup and make it executable:

          chmod +x cldup
   You'd better put cldup in personal bin dir, and add it into PATH:
<img width="505" alt="Put cldup into bin dir" src="https://user-images.githubusercontent.com/51317982/232663018-9ad0e4ea-e7ae-4fb4-ba66-08b51c029edd.png">

2. Edit the the configurations at the top of cldup
    ```shell
    #1.DIR(s) to be covered
    BASEDIR='/volume1'  #The base of the dir tree be scanned for duplicated files. Change it to your dir. The default is for synology NAS volume1.
    
    #2.PATH NAME of the database file
    FILE_LIST_DB=~/.allfiles.n.db  #specify the name of database file. The default name is OK for most of users. 
    ```     
3. Run with -u option to create the database. It will take a few minutes to hours, depends on the volume of your files.

          cldup -u

<img width="505" alt="run cldup -u command" src="https://user-images.githubusercontent.com/51317982/232663199-1b4375f0-8167-4343-831f-24c16d280135.png">


4. Once the database was created, you can :
  >> use -l options to check if a file is a duplicated one.

         cldup -l IMG_3456.JPG
         cldup -l *

<img width="694" alt="cldup -l to list" src="https://user-images.githubusercontent.com/51317982/232663322-a0bb2c02-f95b-441b-b7fc-1b87820f48f7.png">

  >> use curl to clean up (delete with prompt) duplicate files.
  
          cldup IMG_3456.JPG
          cldup *

  
<img width="512" alt="cldup FILENAMES to clean up the files" src="https://user-images.githubusercontent.com/51317982/232662046-57067929-0340-4702-a3f4-03343f92ef6c.png">


  >> use curl -f * to clean up files quickly(delete duplicated files with out prompt).

          cldup -f *.JPG
    
<img width="512" alt="cldup -f FILENAMES to clean up the files quietly" src="https://user-images.githubusercontent.com/51317982/232662173-8b64f1a0-0142-437c-b3b7-24a4266f95b6.png">


