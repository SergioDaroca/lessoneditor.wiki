* All builds and runs without errors -must perhaps document that **docker desktop must be running** for the **docker-compose up --build** to work, also, document how to stop/restart all dev servers/docker etc...

* but **http://localhost:4200** redirects to:



First time:
-->**http://localhost:4200/api/auth/callback?code=ce4d89191c28b311de0a**
----> **Error occurred while trying to proxy: localhost:4200/api/auth/callback?code=ce4d89191c28b311de0a**
After that:
-->**http://localhost:4200/api/auth/login/** ---> 
----> **Error occurred while trying to proxy: localhost:4200/api/auth/login/**

and the terminal shows this error:

<e> [webpack-dev-server] [HPM] Error occurred while proxying request localhost:4200/api/auth/callback?code=e51dd588d79d54861126 to http://localhost:8080/ [ECONNRESET] (https://nodejs.org/api/errors.html#errors_common_system_errors)

* Might have to do with the change to logOut() in **apps/nestbackend/src/auth/auth.controller.ts** ???

> lessoneditor@0.0.0 start-nestbackend thhrows ERROR:
node_modules/typeorm/query-builder/SoftDeleteQueryBuilder.js:287
            throw new MissingDeleteDateColumnError_1.MissingDeleteDateColumnError(metadata);
