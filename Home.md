Welcome to the cldup wiki!
# cldup

CLean up DUPlicated files
* **Efficient:**  Using database maintained increasingly.
* **Reliable:**  MD5 compared before reporting/removing duplicated file.

cldup is a bash CML script that finds out/cleans up duplicated files. It creates a database of all the files, and identifies duplicated files base on the pre-scanned database.


Using Steps
1. Download the file cldup and make it executable:

          chmod +x cldup
   You'd better put cldup in personal bin dir, and add it into PATH:
<img width="562" alt="Put cldup in ~/bin" src="https://user-images.githubusercontent.com/51317982/232678027-562aa414-8a4f-4bd9-919f-d3a28c3f8903.png">

2. Edit the the configurations at the top of cldup
    ```shell
    #1.DIR(s) to be covered
    BASEDIR=('/volume1')  #The base of the dir tree be scanned for duplicated files. Change it to your dir. The default is for synology NAS volume1. More than one dir can be added as ('/volume1' '/volumen2')
    
    #2.PATH NAME of the database file
    FILE_LIST_DB=~/.allfiles.n.db  #specify the name of database file. The default name is OK for most of users. 
    ```     
3. Run with -u option to create the database. It will take a few minutes to hours, depends on the volume of your files.

          cldup -u

<img width="567" alt="run cldup -u command" src="https://user-images.githubusercontent.com/51317982/232678127-a515b5a1-78b3-4d1e-a88d-297529ea0bc5.png">



4. Once the database was created, you can :
  >> use -l options to check if a file is a duplicated one.

         cldup -l IMG_3456.JPG
         cldup -l *

<img width="824" alt="cldup -l to list" src="https://user-images.githubusercontent.com/51317982/232678187-efb9c9c0-4b3c-43c6-bb66-8912b65579f4.png">

  >> use cldup to clean up (delete with prompt) duplicate files.
  
          cldup IMG_3456.JPG
          cldup *


<img width="824" alt="cldup FILENAMES to clean up the files" src="https://user-images.githubusercontent.com/51317982/232678258-fced1221-a85d-4fdf-b745-365f41c9fb3f.png">

  >> use cldup -f * to clean up files quickly(delete duplicated files without prompt).

          cldup -f *.JPG
    

<img width="453" alt="cldup -f FILENAMES to clean up the files quietly" src="https://user-images.githubusercontent.com/51317982/232678325-2b0dd79e-974b-47bc-bc4e-a2ed53dfe536.png">


