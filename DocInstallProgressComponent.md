# InstallProgressComponent
<h4>Displays a progress bar and installs the Application</h4>
<hr>

### Example

With feature support
```java
InstallProgressComponent install = new InstallProgressComponent(FeatureSelectionComponent: component); //Create instance of InstallProgressComponent
install.addFileOperation(FileOperationBuilder: builder); //Adds a file operation
```

Without feature support
```java
InstallProgressComponent install = new InstallProgressComponent(); //Create instance of InstallProgressComponent
install.addFileOperation(FileOperationBuilder: builder); //Adds a file operation
``````

## Available methods

<code>Public</code>
- addFileOperation(FileOperation: operation) -> Adds a file operation
- addFileOperation(FileOperationBuilder: builder) -> Adds a file operation

<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class
