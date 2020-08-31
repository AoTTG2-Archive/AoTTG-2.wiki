## Textures aren't working / appear white
For AoTTG2, we are using Git Large File Transfer (Git LFS). This significantly reduces the repository size. When this issue occurs you either:
* Directly downloaded AoTTG2 from Github via the "Download" button
* You cloned the repository without having Git LFS installed.

In order to solve this issue, install Git LFS here: https://git-lfs.github.com/

Once you have installed Git LFS, clone the repository again as described [here](https://github.com/AoTTG-2/AoTTG-2/wiki/Github-Issues,-Branches-and-Version-Control#cloning-the-repository)

## Visual Studio returns a lot of exceptions upon opening the solution for the first time
This is caused when your solution projects aren't correctly configured. Unity automatically generates these for you. To resolve the issue, open the project in Unity. The solution will no longer throw exceptions.