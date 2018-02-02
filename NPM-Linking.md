To setup [NPM links](https://docs.npmjs.com/cli/link) for both `Enduro` and `enduro_admin`, order is import because of dependency versioning especially when using the MaxMedia forks.  You must first `npm install` and setup the NPM links for `Enduro` and `enduro_admin`; then you can setup the links from each project to the other.

1. **NPM install `Enduro` and `enduro_admin`.**  From your local `Enduro` and `enduro_admin` clones, run:

        npm install

2. **Setup the link for `Enduro` and `enduro_admin`.**  From your local `Enduro` and `enduro_admin` clones, run:

        npm link

3. **Link `Enduro` for `enduro_admin.**  From your local `enduro_admin` checkout, run:

        npm link enduro

4. **Link `enduro_admin` for `Enduro.**  From your local `Enduro` checkout, run:

        npm link enduro_admin

