# MyGet

[MyGet](http://www.myget.org) is an on-line service that hosts [NuGet](NuGet) packages. Library developers make their packages available by uploading them to MyGet. Then extension developers (as well as other library developers) can use these library packages in their projects by downloading them from MyGet.

## landis-ii Feed
One feature that MyGet provides is the ability to group related packages together into feeds. All the LANDIS-II packages are available on the MyGet ["landis-ii"](https://www.myget.org/gallery/landis-ii) feed.

## Using Packages from the landis-ii Feed

You do not need a MyGet.org account to download packages from the landis-ii feed. But you do need to add the feed as a [NuGet](NuGet) package source to your IDE. The steps for adding the feed as the same as [adding a local folder as a package source](LocalPackageSource) -- just the name and source are different:

    | Name    | LANDIS-II feed - MyGet.org         |
    | Source  | https://www.myget.org/F/landis-ii/ |
