Eureka!
![login page screenshot!](https://github.com/SergioDaroca/lessoneditor/blob/libraryUpdates/docs/screenshot-authorize-page-in-github-redirected-from-localhost-4200.jpg)

After last revision i had some missing modules, so I installed them:

```
NX   Cannot find module 'react-refresh/babel'
NX   Cannot find module '@pmmmwh/react-refresh-webpack-plugin'

npm i --save react-refresh
npm i --save @pmmmwh/react-refresh-webpack-plugin
```

See:
https://github.com/nrwl/nx/issues/14531#issuecomment-1431791928

And it works! (The development server and thumbnailer app run without errors)

The only thing is I couldn't get in, don't know which password I should use...



https://github.com/nrwl/nx/discussions/8600