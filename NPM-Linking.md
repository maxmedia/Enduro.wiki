To setup [NPM links](https://docs.npmjs.com/cli/link) for both `Enduro` and `enduro_admin`, order is import because of dependency versioning especially when using the MaxMedia forks.  You must first setup the link for `Enduro` and link it in `enduro_admin`; then you can setup the link for the `enduro_admin` and link it in `Enduro`.

1. **Setup the link for `Enduro`.**  From your local `Enduro` checkout, run:

        npm link

2. **Link `Enduro`.**  From your local `enduro_admin` checkout, run:

        npm link enduro

    Then, setup the `eduro_admin` link by running:

        npm link

3. **Link `enduro_admin`.**  From your local `Enduro` checkout, run:

        npm link enduro_admin

4. **NPM install `Enduro`.**  From your local `Enduro` checkout, run:

        npm install

5. **NPM install `enduro_admin`.**  From your local `enduro_admin` checkout, run:

        npm install
