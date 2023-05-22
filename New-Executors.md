The frontend app did have its own **project.json** file, but all other projects relied on the general and now removed **workspace.json** file.

the new and renewed files are:

  * apps/frontend/project.json
  * apps/thumbnailer/project.json
  * libs/api-interfaces/project.json
  * libs/contracts/project.json
  * ??? where is the config for nestbackend

These are the new executors:

```console
apps/frontend/project.json:

"targets": {
      "build": {
-       "executor": "@nrwl/web:webpack",
+       "executor": "@nx/webpack:webpack",

      "serve": {
-       "executor": "@nrwl/web:dev-server",
+       "executor": "@nx/webpack:dev-server",

      "lint": {
-       "executor": "@nrwl/linter:eslint",
+       "executor": "@nx/linter:eslint",

      "test": {
-       "executor": "@nrwl/jest:jest",
+       "executor": "@nx/jest:jest",
```

And then:

```console
apps/thumbnailer/project.json

"targets": {

    "build": {
-     "executor": "@nrwl/workspace:run-commands",
 +     "executor": "nx:run-commands",

   "build-app": {
-     "executor": "@nrwl/node:build",
+      "executor": "@nx/webpack:webpack",

   "serve": {
-     "executor": "@nrwl/workspace:run-commands",
 +     "executor": "nx:run-commands",

    "lint": {
-     "executor": "@nrwl/linter:eslint",
+      "executor": "@nx/linter:eslint",

   "test": {
-     "executor": "@nrwl/jest:jest",
+      "executor": "@nx/jest:jest",
```

and

```console
libs/api-interfaces/project.json

 "projectType": "library",
  "targets": {
    "lint": {
-      "executor": "@nrwl/linter:eslint",
+      "executor": "@nx/linter:eslint",
```

and

```console
libs/contracts/project.json

 "projectType": "library",
  "targets": {
    "lint": {
-     "executor": "@nrwl/linter:eslint",
+      "executor": "@nx/linter:eslint",

   "test": {
-     "executor": "@nrwl/jest:jest",
+      "executor": "@nx/jest:jest",

   "build": {
-     "executor": "@nrwl/node:package",
+      "executor": "@nx/js:tsc",
```

Old executors are placed next to the new ones here for simplicity, but were before in the removed workspace.json file, except for the frontend app that already had its own project.json file.