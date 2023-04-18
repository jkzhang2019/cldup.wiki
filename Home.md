Welcome to the cldup wiki!
# cldup
CLean up DUPlicated files: A bash CML script that finds out/cleans up duplicated files. It creates a database of all the files, and identifies duplicated files base on the pre-scanned database.


Using Steps
1. Download the file cldup and make it executable:

          chmod +x cldup
   You'd better put cldup in personal bin dir, and add it into PATH:
<img width="426" alt="Put cldup into bin dir" src="https://user-images.githubusercontent.com/51317982/232660767-bded012f-4926-4c5c-b03a-f719875b49cf.png">

2. Edit the the configurations at the top of cldup
    ```shell
    #1.DIR(s) to be covered
    BASEDIR='/volume1'  #The base of the dir tree be scanned for duplicated files. Change it to your dir. The default is for synology NAS volume1.
    
    #2.PATH NAME of the database file
    FILE_LIST_DB=~/.allfiles.n.db  #specify the name of database file. The default name is OK for most of users. 
    ```     
3. Run with -u option to create the database. It will take a few minutes to hours, depends on the volume of your files.

          cldup -u

<img width="466" alt="run cldup -u command" src="https://user-images.githubusercontent.com/51317982/232661392-574f83a5-09d8-4742-a0b7-62e3c0adec7f.png">



4. Once the database was created, you can :
  >> use -l options to check if a file is a duplicated one.

         cldup -l IMG_3456.JPG
         cldup -l *

    
<img width="699" alt="cldup -l to list" src="https://user-images.githubusercontent.com/51317982/232661835-622b4fcf-270e-492a-b455-9050efeb5038.png">


  >> use curl to clean up (delete with prompt) duplicate files.
  
          cldup IMG_3456.JPG
          cldup *

  
<img width="512" alt="cldup FILENAMES to clean up the files" src="https://user-images.githubusercontent.com/51317982/232662046-57067929-0340-4702-a3f4-03343f92ef6c.png">


  >> use curl -f * to clean up files quickly(delete duplicated files with out prompt).

          cldup -f *.JPG
    
<img width="512" alt="cldup -f FILENAMES to clean up the files quietly" src="https://user-images.githubusercontent.com/51317982/232662173-8b64f1a0-0142-437c-b3b7-24a4266f95b6.png">


