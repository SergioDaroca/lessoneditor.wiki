react-hotkeys-hook ---> **enableOnTags** has been renamed to **enableOnFormTags**
```
-    { enableOnTags: ["TEXTAREA"], keydown: true }
+    { enableOnFormTags: ["TEXTAREA"], keydown: true }
```

https://github.com/JohannesKlauss/react-hotkeys-hook/discussions/788

There were several scripts affected:

  * apps/frontend/src/app/components/editor/buttonpanel/Explorer.tsx
  * apps/frontend/src/app/components/editor/buttonpanel/Hyperlink.tsx
  * apps/frontend/src/app/components/editor/buttonpanel/Image.tsx
  * apps/frontend/src/app/components/editor/buttonpanel/Preview.tsx
  * apps/frontend/src/app/components/editor/buttonpanel/Video.tsx
  * apps/frontend/src/app/components/editor/buttonpanel/buttoncontroller/ButtonController.tsx
