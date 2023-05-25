* On migrating to typeOrm 0.3
  https://wanago.io/2022/07/11/api-with-nestjs-migrating-to-typeorm-0-3/
* Working with migrations using TypeORM
  https://wanago.io/2022/07/25/api-nestjs-database-migrations-typeorm/
* "is merged, we could create a NestJS application in our typeOrm.config.ts file and take advantage of the autoLoadEntities property."
  https://github.com/typeorm/typeorm/pull/8917

So, the main problem here is the entities change?, so the database must change. But the code to do that is generated...
I think i'm going to try to run the migrations...

"@nestjs/typeorm": "^8.0.3",    --->    "@nestjs/typeorm": "^9.0.1",

"connect-typeorm": "^1.1.4",    --->    "connect-typeorm": "^2.0.0",

"typeorm": "^0.2.34",           --->    "typeorm": "^0.3.16",

https://github.com/freshgiammi-lab/connect-typeorm

* v8.1.0 uses typeorm v0.3+ instead of v0.2+ <-- https://github.com/nestjs/typeorm/releases
See breaking changes here https://github.com/typeorm/typeorm/releases/tag/0.3.0




* might help:

https://hardik-sheth.medium.com/are-you-stuck-working-with-typeorm-0-3-0-167da8bb56cd


# querystring deprecated
https://www.linkedin.com/pulse/how-migrate-from-querystring-urlsearchparams-nodejs-vladim%C3%ADr-gorej/