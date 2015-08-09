##What is Post Processing?

Post Processing is a name for action that are taken when a file is downloaded. You can think of moving the file, renaming or some other process you prefer.  

##Manual Post Processing

Normally SickRage does Auto Post Processing but it gives you also the possibility to Manual Post Process files. This can be handy if you have manually downloaded files and want to instantly process them in SickRage. Simply hit the button Post-Processing at the top-right corner and the following screen will appear.:  

![pp](https://cloud.githubusercontent.com/assets/7928052/9136755/57e2d1f2-3d19-11e5-8120-d99ea12083e7.png)

`Enter the folder containing the episode:`  
Browse to the folder you want to Post-Process.  
`Process Method to be used:`  
Lets you set the method for post-processing, you have the following options.  
 * `Copy`  
Copy's the file to your show folder. (And so leaves a copy in your `TV Download Dir` present)  
 * `Move`  
Moves the file to your show folder. (And so removes the file in your `TV Download Dir`) You cant use this if you are seeding the file.!  
 * `Hard link`   
Creates a hard link in your shows folder, and leaves the file also in your `TV Download Dir`. This is ideal if you want to seed your file. Once you are done seeding simply let the download client remove the file.  
 * `Symbolic link`  
Creates a link in your shows folder to the file inside your `TV Download Dir`. Note if you remove the file the link also doesn't work anymore.!  

`Force already Post Processed Dir/Files:`  
Forces already Post Processed Dir/Files, use only in case you have problems.  
`Mark Dir/Files as priority download:`  
?  
`Delete files and folders:`  
SickRage deletes the files and folders after completion of the manual Post-Processing.  
`Mark download as failed:`  
Lets you mark the downloaded episode as failed, and lets SickRage search/snatch an alternative file.  


##Extra Scripts:  

For Windows user running Python scripts please Use:  
<full_path_to_python_interpreter>\pythonw.exe <script_name>.py

Example:  
C:\Python27\pythonw.exe C:\Script\test.py

Use single back slashes, SickRage/Python will escape them and make them double.

Parameters that are passed:  


* sys.argv[0]: File-path to Script
* sys.argv[1]: Final full path to the episode file
* sys.argv[2]: Original full path of the episode file
* sys.argv[3]: Show indexer ID
* sys.argv[4]: Season number
* sys.argv[5]: Episode number
* sys.argv[6]: Episode Air Date
