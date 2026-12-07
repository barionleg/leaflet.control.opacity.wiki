[Welcome to the RemoveWindowsAI wiki!](https://github.com/barionleg/RemoveWindowsAI/wiki/Home/)

why? look on quality of maded job and they want to say they are mygen when they say "Schengen". I never had even sex with lokal wemens, and with robots att all! :)

_ I not say nothing, about that verk of LeoHardo, where he compare robobrain SER_VO with Humanbrain (PÄR_I$_TWINDEX_HJÄRNVÄG_Servo) indexation at listerning of Classic Music from my family, and it's means yours too, if you arn't oogl'e (ugly) made bot! bit saat ira cli dabai! :)

_ I hope a few of my "46" Chromesomes will arrive to support IngeniEuroppE ... if not, that are those choise, if they are category who stop listerning music after they knew composer are junkey ...

<img width="600" height="600" alt="I0=AI_created_after_yestarday_my_comments" src="https://github.com/user-attachments/assets/bb0bd69a-d3f6-4d9d-8615-c583a4dfa362" />



https://web.archive.org/web/20260918132526/https://github.com/zoicware/RemoveWindowsAI/tree/main

https://web.archive.org/web/20260917153337/https://github.com/zoicware/RemoveWindowsAI/forks

https://web.archive.org/web/20260918132730/https://github.com/zoicware


# Remove Windows Ai
## Why?
The current 25H2 build of Windows 11 and future builds will include increasingly more AI features and components. This script aims to remove ALL of these features to improve user experience, privacy and security. 

<!--<img width="150" alt="AI-Explorer-icon" src="https://github.com/barionleg/RemoveWindowsAI/assets/118035521/33efb033-c935-416c-977d-777bb69a3737">-->
<img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/49ed75ff-c0b4-4799-9377-f7f69909bdb7" />



----------------------



### Script Features
 - **Disable Registry Keys** 
   - Disable Copilot
   - Disable Recall
   - Disable Input Insights and typing data harvesting 
   - Copilot in Edge
   - Disable AI Experiments Program in Paint
   - Remove AI Fabric Service
   - Disable AI Actions
   - Disable Voice Access
   - Disable AI Voice Effects
   - Disable AI in Settings Search
   - Disable Gaming Copilot
   - Disable Copilot in All Office Apps
   - Disable AI Features in Photos App
   - Disable Click to Do in Snipping Tool
 - **Prevent Reinstall of AI Packages**
   - Installs custom Windows Update package to prevent reinstall of AI packages in the CBS (Component-Based Servicing) store 
 - **Disable Copilot policies** 
   - Disables policies related to Copilot and Recall in IntegratedServicesRegionPolicySet.json
 - **Remove AI Appx Packages**
   - Removes all AI appx packages including `Nonremovable` packages and WindowsWorkload 
 - **Remove Recall Optional Feature**
 - **Remove AI Packages in CBS**
   - This will remove hidden and locked AI packages in the CBS (Component-Based Servicing) store 
 - **Remove AI Files**
   - This will do a full system cleanup removing all remaining AI installers, registry keys, and package files 
 - **Hide AI Components**
   - This will hide the settings page `AI Components` 
 - **Disable Rewrite AI Feature in Notepad**
 - **Remove Recall Tasks**
   - Forcibly removes all instances of Recall's scheduled tasks
  - **Update Cleanup Check**
     - Creates scheduled task to check if Windows has been updated and if it has, newly installed AI features will be removed

 - #### Install Classic Apps
   - These options will allow you to replace the modern AI infested apps with their classic version
   - **Options:** Replace Notepad, Paint, Snipping Tool, Photo Viewer, and Install Photos Legacy 
 
#### Manual AI Disabling
- Unfortunately, not all features and settings can be disabled via a script. This guide will show additional AI features to disable.
> **[Disable Other AI Features](https://github.com/barionleg/RemoveWindowsAI/blob/main/OtherAIFeatures.md)**
  
### Read the Script Docs Here
  > **[Documentation](https://github.com/barionleg/RemoveWindowsAI/blob/main/Documentation.md)**

  > [!WARNING]
  > Some third party anti-viruses will falsely detect the script as malicious, obviously this is a false positive and the anti-virus will need to be temporarily disabled or set the script as an exclusion.
  >
  > Due to the nature of making advanced changes to the system many debloat tools/scripts will be falsely detected as malware... if you are unsure about the script I always recommend testing any software in a virtual machine first

---


 ### How to Use
 
 #### Run From Powershell Console as Administrator
 ---

 > [!WARNING]
 > Running the script with PowerShell 7 is no longer supported and it WILL cause issues, to avoid this ensure you are running Windows PowerShell (5.1)
 >

 ### Launch with UI
 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1")))
 ```
 ### Compact Command:
 ##### Link shortened using open source link shortener: https://kutt.to/
 ```PowerShell
 & ([scriptblock]::Create((irm 'https://kutt.to/RWAI')))
 ```



 <details>  
  <summary>Click to View UI</summary>
  <img width="586" height="693" alt="Capture2" src="https://github.com/user-attachments/assets/fa105ba5-c1dc-447c-ae2e-7ee373291042" />
  <img width="586" height="693" alt="Capture2" src="https://github.com/user-attachments/assets/8a446a23-7c47-468e-856b-1e783205c511" />
</details>  

&nbsp;

### Command Line Options

**Run in Non-Interactive Mode with All Options**
 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1"))) -nonInteractive -AllOptions
 ```

--- 

**Run with Specific Options Example**
 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1"))) -nonInteractive -Options DisableRegKeys,RemoveAppxPackages,DisableCopilotPolicies 
 ```

**All Possible Options:**
```
DisableRegKeys          
PreventAIPackageReinstall     
DisableCopilotPolicies       
RemoveAppxPackages        
RemoveRecallFeature 
RemoveCBSPackages         
RemoveAIFiles               
HideAIComponents            
DisableRewrite      
RemoveRecallTasks
UpdateCleanupCheck
```

**Run Install Classic Apps**
 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1"))) -nonInteractive -InstallClassicApps photoviewer,mspaint,snippingtool,notepad  
 ```

**All Possible Options:**
```
photoviewer          
mspaint     
snippingtool       
notepad        
photoslegacy 
```


**Run with Backup Mode Enabled**

> [!NOTE]
> Backup Mode needs to be enabled to be able to fully revert
> 
 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1"))) -nonInteractive -backupMode -AllOptions
 ```

---

**Revert Changes**

 ```PowerShell
 & ([scriptblock]::Create((irm "https://raw.githubusercontent.com/barionleg/RemoveWindowsAI/main/RemoveWindowsAi.ps1"))) -nonInteractive -revertMode -AllOptions
 ```

---

### Updates

Given that Microsoft are continually updating and adding new AI features this script will attempt to stay updated for the newest stable build.

You can view the newest updates to the script here:
https://github.com/barionleg/RemoveWindowsAI/commits/main/

 > [!NOTE]  
> Any feature added to an Insider build will not be added to this script till it's added to the latest stable release

 
> [!TIP]
> **Submitting an AI Feature**
>
> If you find an AI feature or registry key that is not currently removed or disabled by the script submit an issue with as much information as possible and I will add it to the script.


### Donation 

If you would like to support my work consider donating :)

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/cardiffeleo)

<img width="70" height="70" alt="bmc_qr" src="https://github.com/user-attachments/assets/da5dc60a-2c06-410a-a479-e62f60662bbd" />



### Join The Discord

## Here you meet  <img width="35" height="37" alt="image" src="https://github.com/user-attachments/assets/1b94e152-30f5-499f-8aac-e546457b6ef5" /> zoicware, where I get a fork of that repository

[![Discord](https://discordapp.com/api/guilds/1173717737017716777/widget.png?style=banner1)](https://discord.gg/V7DwKn8gD)


### YT Guide
#### [How to Remove ALL Windows AI Features](https://youtu.be/j5_eEBWGHFw)

<img width="634" height="390" alt="image" src="https://github.com/user-attachments/assets/c5b8ce38-aaba-4609-801e-42e3aa5eb610" />

Iraglი МÆРЗСКИй 
