I installed the last webpack and the webpack executor: https://nx.dev/packages/webpack/executors/webpack

`npm i --save webpack@latest`
`npm i @nx/webpack`

Webpack in NX is still somewhat troubled, but it looks like it is more or less fixed:

    Unable to resolve **@nx/webpack:webpack Error** on newly created NX repository, when invoking npm run start #16686 https://github.com/nrwl/nx/issues/16686
    fix(node): ensure that bundlers for node is webpack/esbuild #16702 https://github.com/nrwl/nx/pull/16702

There seems to be further problems with webpack 5 integration, so it remains to be studied.
