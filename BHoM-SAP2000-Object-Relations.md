The following outlines what BHoM type that corresponds to each of the SAP2000 types supported

- [Elements](#elements)
- [Properties](#properties)
- [Section Properties](#section-properties)
- [Loading](#loading)
- [Results](#results)

## Elements

|BHoM type      | SAP type          | Notes    | Implementation |
|:-----------   |:----------        |:---------|:---|
| `Bar`         | Frame Object      |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>     | 
| `Node`        | Joint Object      |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li> [x] Delete </li></ul>    | 
| `FEMesh`      | _Not Implemented_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>     | 
| `RigidLink`   | Link  Object      |Does not process stiffness properties. Links with multiple secondary nodes are split into multiple links.  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| `Panel`       | Area  Object      |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 



## Properties

|BHoM type   | SAP type  | Notes    | Implementation |
|:-----------|:----------|:---------|:---|
| `Material` | Material | SAP does not support all types of material (Timber), materials of those types will be created as `NoDesign` and read as either `GenericIsotropicMaterial` or `GenericOrthotropicMaterial` |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `SteelSection` | Frame Property | see [Section Properties](#Section-Properties) for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `ConcreteSection` | Frame Property | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `AluminiumSection` | Frame Property | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `TimberSection` | Frame Property | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `GenericSection` | Frame Property | see [Section Properties](#Section-Properties) for more details |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `ExplicitSection` | General Frame Section Property | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `CableSection` | _Not Implemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `CompositeSection` | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `ConstantThickness` | Area Object | | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| `LoadingPanelProperty` | _Not Implemented_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `Waffle` | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `Ribbed` | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `LinkConstraint` | Link Property | Linear only | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 

### Section Properties

The following profiles are used for all `IGeometricalSection`s. When read out, the appropriate section type will be assigned, depending on material type.

If a matching Standard section can't be found the following parametric section will be created. Note that some properties such as:
- Corner, toe and fillet radii
- Weld size

will be lost when creating these parametric sections.

|BHoM Type | SAP Type | Notes | Implementation |
|:---|:---|:---|:---|
| `AngleProfile`     | <ul><li>Angle</li><li>Steel Angle</li><li>Concrete L</li></ul> |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `BoxProfile`       | Tube              |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `ChannelProfile`   | Channel           |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `CircleProfile`    | Circle            |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `FabricatedBoxProfile` | Tube          |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `FabricatedISectionProfile` | I-Section|   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul> |
| `FreeFormProfile`  | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `GeneralisedFabricatedBoxProfile` | _Not Implemented_ |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| `ISectionProfile`  | I-Section         |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `KiteProfile`      | _Not Supported_   |   |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `RectangleProfile` | Rectangle         |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| `TSectionProfile`  | <ul><li>Tee</li><li>Steel Tee</li><li>Concrete Tee</li></ul> |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[ ] Delete </li></ul>  | 
| `TubeProfile`      | Pipe              |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| `ZSectionProfile`  | Cold form Z       |   |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 


## Loading

|BHoM Type | SAP Type | Notes | Implementation |
|:---------|:------------|:------|:---------------|
| `Loadcase`           | <ul><li>Load Pattern</li><li>Load Case</li><lu> | `Loadcase` name must be unique. A load Pattern and corresponding Load Case will be created.                             | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| `LoadCombination`    | Load Combination | LoadCombination name must be unique.                             Can not share name with another LoadCombination.                             | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| `GravityLoad`        | Self Weight Multiplier | Self Weight Multiplier is applied to all objects per load case. Only one gravity load per load case should be used.                         | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `PointLoad`          | Joint Load      |   | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `PointDisplacement`  | Joint Displacement| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `PointAcceleration`  | Joint Acceleration| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `PointVelocity`      | Joint Velocity  |   | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarUniformlyDistributedLoad`   | Frame Load - Distributed                                                                                                                                   |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarVaryingDistributedLoad`     | Frame Load - Distributed                                                                                                                          |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarPointLoad`       | Frame Load - Point                                                                                                                                       |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarPrestressLoad`   | Frame Load - Target Force                                                                                                                                              |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarDifferentialTemperatureLoad` | Frame Load - Temperature                                                                                                     |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `BarUniformTemperatureLoad`      | Frame Load - Temperature                                                                                                     |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  |
| `AreaUniformlyDistributedLoad` | Shell Load - Uniform                                                                                                    |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `AreaUniformTemperatureLoad`| Shell Load - Temperature                                                                                                                  |                                            | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| `MassSource`       | _Not Implemented_ |   | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results

|BHoM Type           | SAP Type            | Default Axis |Notes  | Implementation               |
|:-----------        |:----------                |:-------|:---   |:---                          |
| `NodeReaction`     | Support/Spring Reactions  | Global |       | <ul><li>[x] Read </li></ul>  | 
| `NodeDisplacement` | Joint displacement        | Global |       | <ul><li>[x] Read </li></ul>  |
| `NodeVelocity`     | _Not Implemented_         | -      |       | <ul><li>[ ] Read </li></ul>  |
| `NodeAcceleration` | _Not Implemented_         | -      |       | <ul><li>[ ] Read </li></ul>  | 
| `BarForce`         | Frame force               | Local  |       | <ul><li>[x] Read </li></ul>  | 
| `BarDeformation`   | _Not Supported_           | -      |       | <ul><li>[ ] Read </li></ul>  | 
| `BarDisplacement`  | Joint displacement        | Global | Displacements extracted on all calculation nodes along the bar.                                       No control over number of points extracted during load read.      | <ul><li>[x] Read </li></ul>  | 
| `BarStress`        | _Not Implemented_         | -      |       | <ul><li>[ ] Read </li></ul>  | 
| `BarStrain`        | _Not Implemented_         | -      |       | <ul><li>[ ] Read </li></ul>  | 
| `MeshForce`        | Shell force               | Local  |       | <ul><li>[x] Read </li></ul>  | 
| `MeshDisplacement` | Joint displacement        | Global |       | <ul><li>[x] Read </li></ul>  | 
| `MeshStress`       | Shell stress              | Local  | Results in top and bottom layers always returned.                                                          No control over result layer is currently possible.               | <ul><li>[x] Read </li></ul>  | 
| `GlobalReactions`  | Base reactions            | Global |       | <ul><li>[x] Read </li></ul>  | 
| `ModalDynamics`    | Modal participating mass ratios | Global | | <ul><li>[x] Read </li></ul>  | 
