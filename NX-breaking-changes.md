NX had a massive refactoring and breaking changes.

  * **@nrwl** is now **@nx** or **nx**.
  * The **workspace** configuration has changed
  * Every project has its own **project.json** file.
  * Most **executors** have changed. And since i wasn't familiar with their purpose and function, i had to investigate similar github nx issues.

The updates didn't produce migration files mostly, so i refactored by hand quite a bit of those.