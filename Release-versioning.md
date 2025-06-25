# Guide to release versioning

Version X.Y.Z => MAJOR.MINOR.PATCH

The three numbers are very important.

0.0.1 = > 
* First Number - Major version - For Big Updates
* Second Number - Minor version - For regular updates between 2 versions,
* Third Number - Patch version - Just fixing the bugs


## # Three parts to a semantic version number:

The major number
The minor number
The path number

When each one of these increments, it means a different degree of changes has gone into your codebase.

Let’s first look at the patch number. When you have a patch release, like going from version **`1.0.1`** to version **`1.0.2`**, this indicates that there have been bug fixes or trivial updates. These are not major alterations to your application’s functionality.

A minor release, like going from version `1.0.2` to `1.1.0`, indicates that there’s been a change to functionality. This can be a functionality change, adding completely new functionality, or removing existing functionality. 

A major release, like going from version `1.1.0` to version `2.0.0`, indicates changes that might break backward compatibility or significantly alter functionality. This could be everything from removing deprecated code to introducing a complete re-architecture of your application. Major version numbers tell people that there have been major changes and some things may no longer work as they did on the old version, or that there are new steps that need to be followed to get the same functionality. 

![image](https://github.com/user-attachments/assets/86ea8241-4734-46d6-a220-66985e7eba5d)

## Changing version numbers

* A semantic version, once set, should be considered set in stone. Once released, that version of the code cannot be changed. Once you’ve marked a version of your codebase with a semantic version, you are not supposed to change which state of your code that version points to. 

* If you’ve released version 1.3.0, a minor release, and you realize you missed something, you can’t just arbitrarily add it to your [Git repository](https://www.gitkraken.com/learn/git/tutorials/what-is-a-git-repository) and then re-tag that commit. If you’ve released a version that needs to be updated, you will have to create a new release, complete with a new semantic version number.

* In the worst-case scenario, if you release version 2.0.0 of your application and then realize you forgot to add a bunch of files to your repo, you would have to create a new major release, going immediately from version 2.0.0 to 3.0.0. That is not fun for anybody.

* Using semantic versioning in your project means being responsible for double-checking your version number before you release your code. As soon as your code is released into a production environment, you have to assume that somebody is using the code, and you should not change the version number. This is especially true for publicly released code, such as npm packages.



### Reference: 
[Read more about Semantic versioning and git tags here](https://www.gitkraken.com/gitkon/semantic-versioning-git-tags)
