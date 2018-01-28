**Note: the following steps assume your git remotes & branches are setup as instructed on the [[Git Setup]] page**

1. Update master branch:

        git checkout master
        git pull --ff-only

2. Create the branch:

    Option 1 **(best option)**: Branch from a tag.

        git checkout -b v1.4.45.mxm 1.4.45

    Option 2: Branch from master

        git checkout -b v1.4.45

3. Push the branch to maxmedia:

        git push -u maxmedia v1.4.45.mxm
