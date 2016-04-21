# SOAP methods for nl.adaptivity.process.engine.servlet.ServletProcessEngine

| Method                                            | Description                                 |
|---------------------------------------------------|---------------------------------------------|
| [updateProcessModel](#updateProcessModel)         |                                             |
| [postProcessModel](#postProcessModel)             |                                             |
| [startProcess](#startProcess)                     | Create a new process instance and start it. |
| [getProcessNodeInstance](#getProcessNodeInstance) |                                             |
| [updateTaskState](#updateTaskState)               |                                             |
| [finishTask](#finishTask)                         |                                             |


## <a name="updateProcessModel">updateProcessModel</a>


| Parameter    | Type             | Description                  |
|--------------|------------------|------------------------------|
| handle       | long             |                              |
| processModel | ProcessModelBase |                              |
| user         | Principal        |                              |
| return       | ProcessModelRef  |                              |

## <a name="postProcessModel">postProcessModel</a>


| Parameter    | Type             | Description                  |
|--------------|------------------|------------------------------|
| processModel | ProcessModelBase |                              |
| owner        | Principal        |                              |
| return       | ProcessModelRef  |                              |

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


| Parameter | Type                   | Description                 |
|-----------|------------------------|-----------------------------|
| handle    | long                   |                             |
| user      | Principal              |                             |
| return    | XmlProcessNodeInstance |                             |

## <a name="updateTaskState">updateTaskState</a>


| Parameter | Type                                   | Description           |
|-----------|----------------------------------------|-----------------------|
| handle    | long                                   |                       |
| newState  | IProcessNodeInstance.NodeInstanceState |                       |
| user      | Principal                              |                       |
| return    | IProcessNodeInstance.NodeInstanceState |                       |

## <a name="finishTask">finishTask</a>


| Parameter | Type                                   | Description           |
|-----------|----------------------------------------|-----------------------|
| handle    | long                                   |                       |
| payload   | Node                                   |                       |
| user      | Principal                              |                       |
| return    | IProcessNodeInstance.NodeInstanceState |                       |
