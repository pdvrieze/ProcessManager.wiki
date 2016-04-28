# SOAP methods for nl.adaptivity.process.engine.servlet.ServletProcessEngine

| Method                                            | Description                                     |
|---------------------------------------------------|-------------------------------------------------|
| [updateProcessModel](#updateProcessModel)         | Update the process model with the given handle. |
| [postProcessModel](#postProcessModel)             | Add a process model to the system.              |
| [startProcess](#startProcess)                     | Create a new process instance and start it.     |
| [getProcessNodeInstance](#getProcessNodeInstance) | Get the data for a specific task.               |
| [updateTaskState](#updateTaskState)               | Update the state of a task.                     |
| [finishTask](#finishTask)                         | finish a task.                                  |


## <a name="updateProcessModel">updateProcessModel</a>
Update the process model with the given handle.

| Parameter    | Type             | Description                                                                            |
|--------------|------------------|----------------------------------------------------------------------------------------|
| handle       | long             | The model handle                                                                       |
| processModel | ProcessModelBase | The actual new model                                                                   |
| user         | Principal        | The user performing the update. This will be verified against ownership and            |
|              |                  | permissions                                                                            |
| return       | ProcessModelRef  | A reference to the model. This may include a newly generated uuid if not was provided. |

## <a name="postProcessModel">postProcessModel</a>
Add a process model to the system.

| Parameter    | Type             | Description                                                               |
|--------------|------------------|---------------------------------------------------------------------------|
| processModel | ProcessModelBase |                                                                           |
| owner        | Principal        |                                                                           |
| return       | ProcessModelRef  | A reference to the model with handle and a new uuid if none was provided. |

## <a name="startProcess">startProcess</a>
Create a new process instance and start it.

| Parameter | Type      | Description                             |
|-----------|-----------|-----------------------------------------|
| handle    | long      |                                         |
| name      | String    | The name that will allow the user to    |
|           |           | remember the instance. If               |
|           |           | <code>null</code> a name will be        |
|           |           | assigned. This name has no semantic     |
| uUID      | String    |                                         |
| owner     | Principal | The owner of the process instance. (Who |
| return    | XmlHandle | A handle to the process                 |

## <a name="getProcessNodeInstance">getProcessNodeInstance</a>
Get the data for a specific task.

| Parameter | Type                   | Description                     |
|-----------|------------------------|---------------------------------|
| handle    | long                   | The handle                      |
| user      | Principal              | A user with appropriate         |
|           |                        | permissions                     |
| return    | XmlProcessNodeInstance | The node instance.              |

## <a name="updateTaskState">updateTaskState</a>
Update the state of a task.

| Parameter | Type                                   | Description                                                                                                                                 |
|-----------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| handle    | long                                   | Handle of the task to update                                                                                                                |
| newState  | IProcessNodeInstance.NodeInstanceState | The new state                                                                                                                               |
| user      | Principal                              | A user with appropriate permissions                                                                                                         |
| return    | IProcessNodeInstance.NodeInstanceState | the new state of the task. This may be different than requested, for example due to engine semantics. (either further, or no change at all) |

## <a name="finishTask">finishTask</a>
finish a task. Process aware services will need to call this to signal completion.

| Parameter | Type                                   | Description                                                                                                                                 |
|-----------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| handle    | long                                   | Handle of the task to update                                                                                                                |
| payload   | Node                                   |                                                                                                                                             |
| user      | Principal                              | A user with appropriate permissions                                                                                                         |
| return    | IProcessNodeInstance.NodeInstanceState | the new state of the task. This may be different than requested, for example due to engine semantics. (either further, or no change at all) |
