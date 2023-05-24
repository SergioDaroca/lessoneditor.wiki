* **NX has been updated** from 16.1.4 **to 16.2.2**
* I tweaked a few things running **migrations** again and doing some manually: [apps/thumbnailer/project.json](https://github.com/kodeklubben/lessoneditor/commit/107d4bd94a62663e8dbbd98bea054629f965895e#diff-8f0ac65c1b0567f4921f032880172b576eeb32e4660161611003f607b9977b74)


```
apps/thumbnailer/project.json

 "build-app": {
      "executor": "@nx/webpack:webpack",


      "options": {
+       "target": "node",
+       "compiler": "tsc",
```


Adding these two options eliminated all 96 remaining errors on building thumbnailer app.

It's very possible the fallbacks in [webpack.config.js](https://github.com/kodeklubben/lessoneditor/commit/107d4bd94a62663e8dbbd98bea054629f965895e#diff-1fb26bc12ac780c7ad7325730ed09fc4c2c3d757c276c3dacc44bfe20faf166f) to fix the webpack 5 and polyfills issues, which did fix 4 errors, were not that much necessary and things were corrected upstream.


```
                config.targets.build.executor = '@nx/webpack:webpack';
                config.targets.build.options.target = 'node';
                config.targets.build.options.compiler = 'tsc';

```


These lines in lessoneditor/node_modules/@nx/node/src/migrations/update-16-0-0/update-webpack-executor.js were the clue to add the node target and the tsc compiler to the build-app executor's options.


I wonder if running migrations one at a time is necessary for the migrate command to use these migrations files?