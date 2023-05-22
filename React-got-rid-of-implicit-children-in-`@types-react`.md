React got rid of implicit children in `@types/react`

See https://solverfox.dev/writing/no-implicit-children/

Affected script:

  * apps/frontend/src/app/components/navbar/Navbar.tsx



```
+    interface InputProps {
+    	children?: React.ReactElement;
+    }

-    const Navbar: FC = (props) => {
+    const Navbar: FC<InputProps> = ({ children }) => {

-      <div className="navbar_children_container">{props.children}</div>
+      <div className="navbar_children_container">{children}</div>
```
