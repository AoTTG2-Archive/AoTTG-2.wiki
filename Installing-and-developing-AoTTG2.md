## Installing and developing AoTTG2
_This page is only intended for developers_

Before continuing, assure that you have read:
* [Getting Started](https://github.com/AoTTG-2/AoTTG-2/wiki/Getting-Started)
* [Github Introduction](https://github.com/AoTTG-2/AoTTG-2/wiki/Github-Issues,-Branches-and-Version-Control)
* You are part of the AoTTG2 development team on Github

Once you have done above, then let's get started.

## Setting up your Visual Studio 2019
1. Open your Visual Studio Installer. If there is an update available, always update to the latest version.
2. Select "Modify" of your Visual Studio 2019
3. Select Individual components.

Assure that you have at least installed the following:
* .NET Framework 4.6 targeting pack
* Github Extension for Visual Studio
* Live Share
* Visual Studio Tools for Unity

4. Select "Modify", as this will install any of the missing components.

### Useful Extensions
This is purely optional, but some recommendations:
* [Discord RPC for Visual Studio](https://marketplace.visualstudio.com/items?itemName=VisualDevelopment.drpcvs2019)
* [ReSharper](https://www.jetbrains.com/resharper/). Although this one is not free, it does increase your productivity a lot

## Setting up Unity

1. Open Unity Hub
2. Click on Installs
3. Select your Unity 2017.4.40 installation, and select "Add Modules"
4. Assure that Mac Build Support is installed

## Cloning AoTTG2 to your Visual Studio

1. Open Visual Studio, and select "Clone a repository" under the "Get Started" category.
2. Under repository location, enter: https://github.com/AoTTG-2/AoTTG-2.git
3. Choose a location where you want to have the project installed
4. Select "Clone"

Your Visual Studio will now clone the entire project. Once this is done, you have installed the AoTTG2 development environments correctly.

## Creating and Switching to your issue branch in Visual Studio

By default, you are within the development branch. Because of various reasons, nobody has permissions to directly commit towards this branch, which is why we are using issue branches.

### Creating a new Issue Branch in Visual Studio
