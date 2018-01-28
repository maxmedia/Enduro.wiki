1. Fork the **original** [Gottwik/Enduro](https://github.com/Gottwik/Enduro) repository (i.e. not the [MaxMedia/Enduro](https://github.com/maxmedia/Enduro) fork) to **your** GitHub account.

2. Clone **your** fork:

        git clone git@github.com:USERNAME/Enduro.git

3. From your local `Enduro` clone, add and fetch the `Gottwik` remote:

        git remote add gottwik git@github.com:Gottwik/Enduro.git
        git fetch gottwik

4. Set the upstream for the `master` branch to [Gottwik/master](https://github.com/Gottwik/Enduro/tree/master):

        git branch -u gottwik/master master

5. Add and fetch the `maxmedia` remote:

        git remote add maxmedia git@github.com:maxmedia/Enduro.git
        git fetch maxmedia

6. Checkout [maxmedia/develop-mxm](https://github.com/maxmedia/Enduro/tree/develop-mxm).

        git checkout -b develop-mxm --track maxmedia/develop-mxm