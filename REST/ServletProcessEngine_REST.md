# REST methods for nl.adaptivity.process.engine.servlet.ServletProcessEngine


| Method                                            | HTTP   | Path                                    | Description                                 |
|---------------------------------------------------|--------|-----------------------------------------|---------------------------------------------|
| [getProcesModelRefs](#getProcesModelRefs)         | GET    | /processModels?                         |                                             |
| [getProcessModel](#getProcessModel)               | GET    | /processModels/${handle}?               |                                             |
| [updateProcessModel](#updateProcessModel)         | POST   | /processModels/${handle}?               |                                             |
| [postProcessModel](#postProcessModel)             | POST   | /processModels?                         |                                             |
| [renameProcess](#renameProcess)                   | POST   | /processModels/${handle}?               |                                             |
| [deleteProcess](#deleteProcess)                   | DELETE | /processModels/${handle}?               |                                             |
| [startProcess](#startProcess)                     | POST   | /processModels/${handle}?op=newInstance | Create a new process instance and start it. |
| [getProcesInstanceRefs](#getProcesInstanceRefs)   | GET    | /processInstances?                      |                                             |
| [getProcessInstance](#getProcessInstance)         | GET    | /processInstances/${handle}?            |                                             |
| [tickleProcessInstance](#tickleProcessInstance)   | GET    | /processInstances/${handle}?op=tickle   |                                             |
| [cancelProcessInstance](#cancelProcessInstance)   | DELETE | /processInstances/${handle}?            |                                             |
| [getProcessNodeInstance](#getProcessNodeInstance) | GET    | /tasks/${handle}?                       |                                             |
| [updateTaskState](#updateTaskState)               | POST   | /tasks/${handle}?state                  |                                             |
| [finishTask](#finishTask)                         | POST   | /tasks/${handle}?state=Complete         |                                             |


## <a name="getProcesModelRefs">getProcesModelRefs</a>

**Path**: /processModels

### Actual parameters

| Parameter | Param type | Data Type        | Description |
|-----------|------------|------------------|-------------|
| return    |            | ProcessModelRefs |             |

## <a name="getProcessModel">getProcessModel</a>

**Path**: /processModels/${handle}

### Actual parameters

| Parameter | Param type | Data Type        | Description |
|-----------|------------|------------------|-------------|
| handle    | VAR        | long             |             |
| user      | PRINCIPAL  | Principal        |             |
| return    |            | ProcessModelImpl |             |

## <a name="updateProcessModel">updateProcessModel</a>

**Path**: /processModels/${handle}

### Actual parameters

| Parameter     | Param type | Data Type       | Description |
|---------------|------------|-----------------|-------------|
| handle        | VAR        | long            |             |
| processUpload | ATTACHMENT | DataHandler     |             |
| user          | PRINCIPAL  | Principal       |             |
| return        |            | ProcessModelRef |             |

## <a name="postProcessModel">postProcessModel</a>

**Path**: /processModels

### Actual parameters

| Parameter     | Param type | Data Type       | Description |
|---------------|------------|-----------------|-------------|
| processUpload | ATTACHMENT | DataHandler     |             |
| owner         | PRINCIPAL  | Principal       |             |
| return        |            | ProcessModelRef |             |

## <a name="renameProcess">renameProcess</a>

**Path**: /processModels/${handle}

### Actual parameters

| Parameter | Param type | Data Type | Description |
|-----------|------------|-----------|-------------|
| handle    | VAR        | long      |             |
| name      | QUERY      | String    |             |
| user      | PRINCIPAL  | Principal |             |
| return    |            | void      |             |

## <a name="deleteProcess">deleteProcess</a>

**Path**: /processModels/${handle}

### Actual parameters

| Parameter | Param type | Data Type | Description |
|-----------|------------|-----------|-------------|
| handle    | VAR        | long      |             |
| user      | PRINCIPAL  | Principal |             |
| return    |            | void      |             |

## <a name="startProcess">startProcess</a>

**Path**: /processModels/${handle}

### Mandatory parameters
These will determine the actual method invoked, more specific over less specific.

| Kind  | content        | Explanation                             |
|-------|----------------|-----------------------------------------|
| query | op=newInstance | Must be set on the GET url or POST body |

### Actual parameters

| Parameter | Param type | Data Type | Description                                                                                                                                  |
|-----------|------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------|
| handle    | VAR        | long      | The handle of the process to start.                                                                                                          |
| name      | QUERY      | String    | The name that will allow the user to remember the instance. If <code>null</code> a name will be assigned. This name has no semantic meaning. |
| uuid      | QUERY      | String    |                                                                                                                                              |
| owner     | PRINCIPAL  | Principal | The owner of the process instance. (Who started it).                                                                                         |
| return    |            | XmlHandle | A handle to the process                                                                                                                      |

## <a name="getProcesInstanceRefs">getProcesInstanceRefs</a>

**Path**: /processInstances

### Actual parameters

| Parameter | Param type | Data Type  | Description |
|-----------|------------|------------|-------------|
| owner     | PRINCIPAL  | Principal  |             |
| return    |            | Collection |             |

## <a name="getProcessInstance">getProcessInstance</a>

**Path**: /processInstances/${handle}

### Actual parameters

| Parameter | Param type | Data Type       | Description |
|-----------|------------|-----------------|-------------|
| handle    | VAR        | long            |             |
| user      | PRINCIPAL  | Principal       |             |
| return    |            | ProcessInstance |             |

## <a name="tickleProcessInstance">tickleProcessInstance</a>

**Path**: /processInstances/${handle}

### Mandatory parameters
These will determine the actual method invoked, more specific over less specific.

| Kind  | content   | Explanation                             |
|-------|-----------|-----------------------------------------|
| query | op=tickle | Must be set on the GET url or POST body |

### Actual parameters

| Parameter | Param type | Data Type | Description |
|-----------|------------|-----------|-------------|
| handle    | VAR        | long      |             |
| user      | PRINCIPAL  | Principal |             |
| return    |            | String    |             |

## <a name="cancelProcessInstance">cancelProcessInstance</a>

**Path**: /processInstances/${handle}

### Actual parameters

| Parameter | Param type | Data Type       | Description |
|-----------|------------|-----------------|-------------|
| handle    | VAR        | long            |             |
| user      | PRINCIPAL  | Principal       |             |
| return    |            | ProcessInstance |             |

## <a name="getProcessNodeInstance">getProcessNodeInstance</a>

**Path**: /tasks/${handle}

### Actual parameters

| Parameter | Param type | Data Type              | Description |
|-----------|------------|------------------------|-------------|
| handle    | VAR        | long                   |             |
| user      | PRINCIPAL  | Principal              |             |
| return    |            | XmlProcessNodeInstance |             |

## <a name="updateTaskState">updateTaskState</a>

**Path**: /tasks/${handle}

### Mandatory parameters
These will determine the actual method invoked, more specific over less specific.

| Kind  | content | Explanation                             |
|-------|---------|-----------------------------------------|
| query | state   | Must be set on the GET url or POST body |

### Actual parameters

| Parameter | Param type | Data Type                              | Description |
|-----------|------------|----------------------------------------|-------------|
| handle    | VAR        | long                                   |             |
| state     | QUERY      | IProcessNodeInstance.NodeInstanceState |             |
| user      | PRINCIPAL  | Principal                              |             |
| return    |            | IProcessNodeInstance.NodeInstanceState |             |

## <a name="finishTask">finishTask</a>

**Path**: /tasks/${handle}

### Mandatory parameters
These will determine the actual method invoked, more specific over less specific.

| Kind  | content        | Explanation                             |
|-------|----------------|-----------------------------------------|
| query | state=Complete | Must be set on the GET url or POST body |

### Actual parameters

| Parameter | Param type | Data Type                              | Description |
|-----------|------------|----------------------------------------|-------------|
| handle    | VAR        | long                                   |             |
| payload   | QUERY      | Node                                   |             |
| user      | PRINCIPAL  | Principal                              |             |
| return    |            | IProcessNodeInstance.NodeInstanceState |             |

## Legend
There are various parameter types available RestParam.ParamType:

| Type       | Description                                                                                                                                     |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| QUERY      | This will use both POST and GET parameters, where GET overrides POST.                                                                           |
| POST       | The parameter will be resolved through a post body only. The body should be multipart/form-data or application/x-www-form-urlencoded.           |
| GET        | The parameter will be resolved through the request query only.                                                                                  |
| XPATH      | The request body is an xml document and the parameter is the result of evaluating the xpath expression on it. Requires setting {@link #xpath()} |
| VAR        | The parameter is resolved through a variable defined in the {@link RestMethod} annotation on the method.                                        |
| BODY       | The parameter is the entire request body. This will be processed using the regular unmarshalling algorithms.                                    |
| ATTACHMENT | The parameter is the request body, but the method will handle it itself.                                                                        |
| PRINCIPAL  | The parameter is fulfilled by the server by providing the logged in user.                                                                       |
