# AcceptComponent
<h4>Displays an agreement</h4>
<p>HTML support same as HTMLComponent</p>
<hr>

### Example

```java
AcceptComponent accept = new AcceptComponent(); //Create instance of AcceptComponent
1. accept.load("Hello World"); //Set html to display
2. accept.load(new URL("http://some.site/license.txt")); //Load html of webpage
```

## Available methods

<code>Public</code>
- getName() -> Returns "AcceptComponent"
- load(String: html) -> Set html to display
- load(URL: url) -> Display website
- (Deprecated)setText(String: text) -> same as load(String: html) 
  
<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class