# Code base update work-in-progress by Sergio Daroca 5.23

**All your base are belong to us**All your base are belong to us

This documentation refers to this pull request: [https://github.com/kodeklubben/lessoneditor/compare/main...SergioDaroca:lessoneditor:libraryUpdates](https://github.com/kodeklubben/lessoneditor/compare/main...SergioDaroca:lessoneditor:libraryUpdates)

I tried installing the lessoneditor and running it trying to solve a problem at a time. The list was long and i closed the terminal often so i don't have it complete, but mainly I did a lot of blind tinkering and reverted using git when i kind of broke everything even more.:

```console
npm install
npm audit
npm run build-all
nx g @nx/workspace:fix-configuration
npm run build-fix-nx
npm run build-all
npm run build-all --verbose
```


and googled every error and got... nowhere. Things like multer depends on a version of dicer that is vulnerable and so on.

I did however install the database and the development environment as per instructions without much trouble.

After a while I decided to upgrade all libraries to their latest versions using first ncu: https://www.npmjs.com/package/npm-check-updates


```console
ncu -u﻿
```


Then i noticed **package.json** had already an

```console
"update": "nx migrate latest",
```

that did more or less the same via:

```console
npm update
```


Did some little cleaning like



```console
npm uninstall stable﻿
```


and then at **apps/frontend/src/polyfills.ts**


```console
-    import "core-js/stable";
+    /*import "core-js/stable";*/﻿
```


to get rid of deprecated stuff the terminal feedback deemed unimportant.
