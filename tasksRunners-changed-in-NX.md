NX introduced changes in the taskRunner options:

nx.json

```
  "tasksRunnerOptions": {
    "default": {
-      "runner": "@nrwl/workspace/tasks-runners/default",
+      "runner": "nx/tasks-runners/default",
```
