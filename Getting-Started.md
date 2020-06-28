_This page is intended for contributors_

# Requirements
* [Visual Studio 2019 Community](https://visualstudio.microsoft.com/downloads/)
* Unity 2017.4.40 Personal Edition (Latest Unity 2017 version)
* Basic knowledge of Version Control. If you are not familiar with this, please check out the Github help pages, or https://guides.github.com/introduction/flow/ is a nice read. Ask in #staff_chat for additional questions.
* Git Tool which supports Large File Transfer (LFS)

### Development Team only:
* [.NET Framework 4.6 SDK](https://dotnet.microsoft.com/download/visual-studio-sdks) (Select "Developer Pack")

# How Issues Work
As a contributor, you are within a team. For Issues, this can be either development, art or mapping team. The testing team only creates bug reports, and management only maintains issues.

Each issue is labeled with a team. You can filter these issues based on your team.

# Working on an issue & Branch naming conventions
In order to work on an issue, you must first **assign** it to yourself. Not assigning an issue to yourself, but still working on it, can lead into two people developing the same solution. If you are getting stuck on an issue, or need help, then assign the "Help wanted!" label.

An issue will have a description, and if applicable, also a task list. This task list is sequential (top to bottom), and is advised to be completed in that specific order.

Within this repository, you cannot directly modify the master or the development branch. You also cannot do a pull request into master, only your issue branch to development is permitted.

To create an issue branch, first apply the following format:
#IssueNumber_IssueName
Example: #3_AddNewTitanModels

You can create a branch by clicking on branches. Then simply type the correct name of your branch, and click on create. **Ensure that your branch is created from development. Master is not up to date!**

# Cloning a branch & Working on your issue
Navigate to the branch that you have just created, and click on: **Open in Visual Studio**
This will automatically clone your branch and open it within Visual Studio. You can also use your own git tool, everyone has their flavors.
Depending on your Issue, you can now start working on it.

Once you are done, see the next step.

# Pushing changes to your branch & pull requests
Now, commit and push your changes to the Github. Only include changes that are related to the issue, as otherwise your pull request will get denied. You can check your branch or the #github channel to check that the changes actually occurred.

Create a pull request at: https://github.com/AoTTG-2/AoTTG-2/pulls, where you pull your branch into the development branch