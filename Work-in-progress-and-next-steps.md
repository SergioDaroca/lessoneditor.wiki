So the result for now is no show off, projects **contracts** and **frontend** do **build without failure**.

Project **thumbnailer fails on build**.

```
sergio@mongbwalu:~/Projects/LKK/LessonEditor/lessoneditor$ npm run build-nestbackend

says...

Found 11 errors in 3 files.
```

**npm run build-nestbackend** fails, but i didn't merge the new nestbackend version yet.

Nothing else goes alright. **frontend fails on serve and test**.

``` 
sergio@mongbwalu:~/Projects/LKK/LessonEditor/lessoneditor$  npm run build-all 
> lessoneditor@0.0.0 build-all
> nx run-many --target=build --all

    ✔  nx run contracts:build (2s)

    ✖  nx run thumbnailer:build

[...]

webpack compiled with 100 errors and 128 warnings (82f32cf8b62fbfb0)
       
        >  NX   Running target build-app for project thumbnailer failed   
          Failed tasks:  
          - thumbnailer:build-app

 ✔  nx run frontend:build (13s)

  NX   Ran target build for 3 projects (14s)
 
    ✔    2/3 succeeded [0 read from cache]
 
    ✖    1/3 targets failed, including the following:
         - nx run thumbnailer:build
```


thumbnailer errors seem to be related to NX and webpack integration and lack of polyfills, but it needs thorough investigation.

Next on line is taking frontend for a serve and test spin.
