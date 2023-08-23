# HTMLComponent
<h4>Displays html inside the setup</h4>
<p>Only basic html support! No JavaScript</p>

<hr>

### Example

```java
HTMLComponent html = new HTMLComponent(); //Create instance of HTMLComponent
1. html.load("Hello World"); //Display hello world
2. html.load(new URL("https://www.google.de")); //Display google.de
```

## Available methods

<code>Public</code>
- getName() -> Returns "HTMLComponent"
- load(String: html) -> Set html to display
- load(URL: url) -> Display website
  
<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class
