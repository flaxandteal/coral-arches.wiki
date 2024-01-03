You'll want to have yarn on your local system at this version:

```shell
$ yarn -v
1.22.19
```

Next change directory to:

```shell
$ cd coral-arches/coral/coral
```

Run this command:

```shell
$ NODE_OPTIONS=--max_old_space_size=8192 NODE_PATH=./media/node_modules yarn add -D babel-loader html-loader clean-webpack-plugin webpack-cli mini-css-extract-plugin stylelint-webpack-plugin eslint-webpack-plugin css-loader postcss-loader sass-loader raw-loader ttf-loader file-loader url-loader
```

This adds a couple extra dev dependencies needed to get coral up and running. You can find this command used in the `Dockerfile.static` file.

Run the install command for yarn:

```shell
$ NODE_OPTIONS=--max_old_space_size=8192 NODE_PATH=./media/node_modules yarn install -D
```

Note this command will fail but it will create certain folders and files with your hosts permissions attached. This allows webpack when it is run from the container to access those folders without encountering permissions issues.

Notable files:

```pgsql
webpack-stats.json
```

This file contains all the lookups/shorthands for finding files that have been compiled by webpack and stored in the static folder for the webpages to find.

After these steps your ready to build the database:

```shell
$ cd coral-arches
$ bash scripts/reset_db.sh
```

Once that has complete source the CLI util file to make it easier to start the project:

```shell
$ cd coral-arches
$ {"." or "source"} cli_util.sh
```

You'll now have access to the commands within that file and should be able to run:

```shell
coralup
```

If all goes well you should be able to visit:

```shell
http://localhost:8000
```