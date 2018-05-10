When you create a fork of a repository, you only have the versions of the files that are in the repository at that time. So if someone did changes in the main repository after that, it will not get update to your forked repository. Now your forked repository is out of date. This can lead to problems when you try to create a pull request. 😥 

It is required to sync your forked repository with the main repository before you send a Pull Request(PR). Which means your forked repository should have all the changes and files of main repository till time and also your changes for the repository before you send a Pull Request.


* Open your forked repository

* Click the ``compare`` button

![](https://i.stack.imgur.com/kMCvM.png)

You will get the notification like,

![](https://i.stack.imgur.com/YQd2Y.png)

This means your in a regular pull request upstream mode. Pushing ``yourusername/Blogs``---->``SOHW/Blogs``. But here we are going to sync the main repository changes to your forked one ``SOHW/Blogs``---->``yourusername/Blogs`` and then with your changes sending a Pull Request. You have to reverse the process to sync the changes before you send a PR.
    
* Click on the link on the line "try ``switching the base`` of your comparison"

You will see a list of commits. These are the changes that have happened in the repository since you forked your version.

* Click on ``Create pull request``

Note that this pull request is from original to forked repository. Awesome now your repository is up to date with all the changes of SOHW/Blogs. Everytime when you send a Pull Request, make sure that everything is synced. Now you are all set to send a PR!! 🏅 💯   

Huge thanks to [Stack Overflow](https://stackoverflow.com/questions/20984802/how-can-i-keep-my-fork-in-sync-without-adding-a-separate-remote/21131381#21131381) for images!!