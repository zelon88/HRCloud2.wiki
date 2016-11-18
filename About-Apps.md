## HRCloud2 Apps
Apps, just like on any platform, are the bread-and-butter of what you do on a specific device. With HRCloud2 Apps for your server, you can serve content to your users with simply crafted PHP, JScript, and HTML. HRCloud2 can install, uninstall, display, and manage your Apps, as well as scan them for viruses to keep your server safe.


## What makes an App... An app?
Apps can be any language, but there are some special requirements that HRCloud2 scans for when looking for installed Apps. These requirements are both to procect you, your server, your users, and the trust between end-users and developers. 


## The App Format


1. An "App" must have a .php file with the SAME EXACT name as the directory for the App. (Ex: Notes/Notes.php or Calculator/Calculator.php)


2. The "App.php" file must contain the following lines of code, adjusted for your App....
> /*//
> 
> HRCLOUD2-PLUGIN-START
> 
> App Name: text
> 
> App Version: text
> 
> App License: text
> 
> App Author: text
> 
> App Description: text
> 
> App Integration: 0 or 1
> 
> HRCLOUD2-PLUGIN-END
> 
> //*/


3. Your App MUST be open-source, with publicly available source code, a link to the official HRCloud2 Github repo, and a license that satisfies GPLv3. (if you want to distribute it or monetize it in any way)


4. If you choose to distribute your file to others, it MUST be distributed in an archive file containing ONLY ONE FOLDER named WITH ONLY the name of the included App. (HRCloud2 will NOT launch an App with a mis-matched Directory/Naming structure)


5. Any App documentation or Readme files MUST be included INSIDE the app folder, NOT ALONGSIDE IT in the distribution archive. This ensures the Apps directory stays clean. (as extra files add time to HRCloud2's scans)


6. If one or more of these conditions are not met, HRCloud2 will not detect or properly install your App.