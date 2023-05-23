Solved the conflicts in package.json
"latest": "^0.2.0",
was throwing 31 errors on npm install so i took it out. Must check if it's important.

installed some of the polyfills thrown in errors and configured  webpack as per: https://blog.thirdweb.com/guides/how-to-use-polyfills-to-fix-web3-package-dependency-issues/

But i'm not sure that's it. Went down from 100 to 96 errors on building thumbnailer :)

npm install --save-dev url
npm install --save-dev stream-browserify
npm install --save-dev stream-http
npm install --save-dev browserify-zlib
npm install --save-dev os-browserify/browser
npm install --save-dev os-browserify
npm install --save-dev constants-browserify
npm install --save-dev process
npm install --save-dev path-browserify
