Once the project and the repository have been created, the project needs to be linked to the repository.
 
This is done by cloning the repository to the local machine through ssh protocol, adding the Api project to the 
cloned project, and then pushing the cloned project to Git.

This is done with the following steps.

1) Open Git Bash on Windows and use the following syntax to generate the SSH keys:

          `ssh-keygen -t ed25519`


   The command prompts you for a location in which to save the files and for a passphrase. Leave everything blank for defaults and press Enter. The 
   command creates a pair of keys whose default file names are id_ed25519 and id_ed25519.pub and saves them in the user/.ssh folder.  The file with .pub 
   extension is the public key and the one without is the private key.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/dd738b0f-aa86-4472-bb63-ed55291b2e13" width="60%"> 

2) Log into Git and in user settings, select SSH and GPG keys from the menu. Select New SSH Key.

   Add a title and leave key type as Authentication Key.

   Copy value in the id_ed25519.pub file and paste into the key field, the press Add SSH Key button.
    
   <img src="https://github.com/HammerheadShark666/ci-cd-demo/assets/103519731/ff2a74ab-5071-4b67-b59b-2c04c5969640" width="40%">  
   
   The saved SSH key will then show on the main page.
   
   <img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/b0654bb1-ac84-46f5-ae19-f64755bcec84" width="60%">   

   You can test the connection by running the command: 

         `ssh -T git@github.com`

   You should now be able to communicate with git from git bash.