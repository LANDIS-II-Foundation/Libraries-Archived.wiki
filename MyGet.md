# MyGet

[MyGet](http://www.myget.org) is an on-line service that hosts [NuGet](NuGet) packages. Library developers make their packages available by uploading them to MyGet. Then extension developers (as well as other library developers) can use these library packages in their projects by downloading them from MyGet.

## landis-ii Feed
One feature that MyGet provides is the ability to group related packages together into feeds. All the LANDIS-II packages are available on the MyGet ["landis-ii"](https://www.myget.org/gallery/landis-ii) feed.

## Using Packages from the landis-ii Feed

You do not need a MyGet.org account to download packages from the landis-ii feed. But you do need to add the feed as a [NuGet](NuGet) package source to your IDE. The steps for adding the feed as the same as [adding a local folder as a package source](LocalPackageSource) -- just the name and source are different:

    | Name    | LANDIS-II feed - MyGet.org         |
    | Source  | https://www.myget.org/F/landis-ii/ |

## Uploading Packages

You need a MyGet.org account to upload packages. There is a link to register for an account (it's free) on the [MyGet Sign in page](https://www.myget.org/Account/Login).

Your account needs to be granted permission to upload packages to the "landis-ii" feed. After creating your account, post a message to the [LANDIS-II Developers group](https://groups.google.com/forum/#!forum/landis-ii-developers) to request this permission.

When you are ready to upload your library package:

* Sign into your account.
* Navigate to the [landis-ii feed](https://www.myget.org/feed/Packages/landis-ii):
* Click the "**+ Add a package…**" button.
* In the “Add package” pop up dialog, select the “FROM AN UPLOADED PACKAGE” tab.
* Under **Upload a Package**, browse to the folder with your package (usually the project’s deploy folder), and select the package.
* Under **Upload Options**, uncheck these options:
    * [ ] Include dependencies?
    * [ ] Mirror dependencies?
* Click the **Add** button.

## Possible Alternative
We are not currently using the [official NuGet Gallery](http://www.nuget.org/) but we may decide to migrate there in the future. One benefit of that migration is that it would eliminate the need for developers to add the MyGet "landis-ii" feed as a package source to their IDEs. They would no longer need to do that because the IDEs come pre-configured with the official NuGet Gallery as a package source.

One benefit of the MyGet service is its feed feature. We can configure who has access to upload packages to the "landis-ii" feed. For now, we'll continue using the MyGet service until we gain experience distributing packages as a community. We may decide that the feed functionality is worth keeping.