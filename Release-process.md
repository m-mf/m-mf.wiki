In order to create a new m&mf release, do the following:

1. Check if any outstanding [pull requests](https://help.github.com/articles/using-pull-requests/) can be merged.
1. Pull down the latest code in m&mf. 
1. Increment the version number in [generate.lua](https://github.com/m-mf/m-mf/blob/master/generate.lua#L41).
1. Run ``generate.lua -r`` to build all m&mf versions.
1. Commit and push the incremented ``generate.lua`` file to [m-mf/m-mf](https://github.com/m-mf/m-mf).
1. Create a [new release](https://github.com/m-mf/m-mf/releases) with the same version number that you've incremented in ``generate.lua``.
1. Upload all of the generated m&mf systems to the release.
1. Write a changelog describing all of the changes.
1. When documentation for m&mf is hosted somewhere, upload new documentation.
1. Publish m&mf release in Github.
1. Copy same release announcement to Lusternia forums and m&mf clan.