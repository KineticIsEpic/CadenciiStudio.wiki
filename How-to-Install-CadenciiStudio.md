## Introduction
As of build 1, CadenciiStudio does not have a simple, self-extracting installer. You will need to install CadenciiStudio's configuration data and program files by yourself.

**Follow these instructions VERY CAREFULLY, as it is extremely easy to mess up CadenciiStudio.**
### 1. Getting Ready
Before you begin, make sure that:
* You have no previous installation attempt of CadenciiStudio. If you do, you will need to remove it (see below) before you continue. 
* You have a functional UTAU installation, and one or more properly configured voicebanks.

Also note that CadenciiStudio and regular Cadencii do NOT work together. You have to remove one to use the other.
### 2. Setting Up Configuration Data
In order for CadenciiStudio to operate properly, it needs special configuration data installed **before** you launch it for the first time! This is necessary even if you are compiling from source.  

To install this data, run the file csinst.exe. If all goes well, you should see a message box that says "Installed". Click OK, then close the small black window that appears afterwards and continue to step 3. If things turn for the worse, you might see Windows come up with a message saying "csinst.exe has stopped working". If this happens, see below "Remove failed CadenciiStudio Install" and "Manually Copy Configuration Data".
### 3. Moving CadenciiStudio Where You Want
This step is simple. Just copy the "Application" folder from the download to wherever you want it. Now would be a good time to set a desktop shortcut, if you want to do that. If you are compiling from source, skip this step.
### 4. Running CadenciiStudio For the First Time
Run cadencii.exe. It should show the CadenciiStudio splash screen, then show a dialog asking to configure your voicebanks. Click "Add", navigate to your voicebank directory (usually your UTAU installation directory + 
"/voice"), select a voicebank, click OK. Repeat if you have multiple voicebanks.

When you are done, click OK on the dialog box. CadenciiStudio will restart and should show its main UI. If you get a dialog asking about "key-board sounds", the configuration data was not installed properly. To fix this, follow the steps in "Remove failed CadenciiStudio Install" and "Manually Copy Configuration Data".
### 5. Setup Resamplers
Now that CadenciiStudio is installed, we need to setup the resampler. To do this click the Menu icon (top left) and click "Settings...", and go to the Platform tab. Here, click "Browse..." next to the wavtool location textbox, and find your Utau's wavtool.exe. 
