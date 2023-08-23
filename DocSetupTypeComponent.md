# SetupTypeComponent
<h4>Displays a setup type selection (Typical or and Custom or and Complete)</h4>
<hr>

### Example

```java
SetupTypeComponent type = new SetupTypeComponent(); //Create a SetupTypeComponent instance
type.showComplete(); //Shows the complete checkbox
```

## Available methods

<code>Public</code>
- getName() -> Returns "SetupTypeComponent"
- showComplete() -> Shows the complete checkbox
- showTypical() -> Shows the typical checkbox
- showCustom() -> Shows the custom checkbox
- buildCustom(Component...: component) -> Adds the components specified for the custom checkbox
- buildTypical(Component...: component) -> Adds the components specified for the typical checkbox
- buildComplete(Component...: component) ->  -> Adds the components specified for the complete checkbox

<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class
