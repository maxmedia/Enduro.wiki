**Note: the following steps assume your git remotes & branches are setup as instructed on the [[Git Setup]] page**

1. Update master branch:

        git checkout master
        git pull --ff-only gottwik

2. Create the branch:

    Option 1 **(best option)**: Branch from a tag.

        git checkout -b v1.4.45.mxm 1.4.45

    Option 2: Branch from master

        git checkout -b v1.4.45

3. Push the branch to maxmedia:

        git push -u maxmedia v1.4.45.mxm

4. Install the proper MaxMedia `enduro_admin` fork:

        npm install 'github:maxmedia/enduro_admin#v1.0.73.mxm' --save

5. Follow the [[NPM Linking]] instructions.

6. Commit and push:

        git add package.json package-lock.json
        git commit -m 'Use maxmedia enduro_admin fork'
        git push

7. Apply needed [[Branch Additions]] and push.
