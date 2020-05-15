_This page is intended for Development Team only_

# Requirements

Before creating a build, assure that you comply with the following:
* You have synced your branch with the **latest** version of development. You can check this by merging origin/development into your issue branch
* Changed FengGameManagerMKII.Version to your issue number. For instance you are working on Issue 123, so you will rename the variable to "Alpha-Issue123".
* Assure that you have installed the "Mac Build Support" module for your Unity. You can check this by opening Unity hub, go to installs, click on "Add Modules" and see if Mac Build Support is installed.

# Creating a build
1. Go to File > Build Settings (Ctrl + Shift + B)
2. Set the target platform to Windows x86_64, x86 or Mac OS X.
3. Assure that Development Build is enabled
4. Set compression method to LZ4HC
5. Select build and name it with the following syntax: "Issue{ISSUE NUMBER}_{TARGET PLATFORM}". For instance: "Issue123_Mac", "Issue123_Windows_32" or "Issue123_Windows_64".
6. Zip the build
7. Upload it at [Discord Build Channel](https://discordapp.com/channels/681641241125060652/709336672252461076): https://discordapp.com/channels/681641241125060652/709336672252461076

