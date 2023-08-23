# FeatureSelectionComponent
<h4>Displays a selection of features to install</h4>

<h5>Use this with the InstallProgressComponent</h5>
<hr>

### Example

```java
FeatureSelectionComponent feature = new FeatureSelectionComponent(); //Create instance of FeatureSelectionComponent
Feature feature1 = new Feature(); //Create instance of a feature class
feature1.name = "Test Feature"; //Sets the name of the feature
feature.add(feature1); //Adds the feature
```

## Available methods

<code>Public</code>
- getName() -> Returns "FeatureSelectionComponent"
- getFeatures() -> Returns all features added
- addFeature(Feature: feature)

<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class
