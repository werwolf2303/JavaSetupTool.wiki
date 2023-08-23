# CustomComponent
<h4>Display any Swing component inside the setup</h4>
<hr>

### Example

```java
CustomComponent custom = new CustomComponent(); //Create customcomponent instance
custom.addComponent(new JButton());
```

## Available methods

<code>Public</code>
- getName() -> Returns "CustomComponent"
- addComponent(java.awt.Component: component) -> Adds a component to display
- addComponent(java.awt.Component: component, Object: layout) -> Adds a component to display

<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class
