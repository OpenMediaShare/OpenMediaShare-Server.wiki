# RestAPI Docs

# Auth 
> [!NOTE]  
> You only need to handle auth if your uploading data you don't need any session token for getting data.
### Upload
<details>
  <summary>POST /api/auth/openSession</summary>

Creates a valid session from a uuid provided.

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | uuid that will turn into a vaild session ID |
> | `service`         | required  | string         | service data is from                        |
> | `name`            | required  | string         | user friendly name                          |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |
> | `400` | | |

</details>

<details>
  <summary>DELETE /api/auth/closeSession</summary>

Ends a open session cleanly.

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | uuid that denotes session ID |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>
<details>
  <summary>POST /api/auth/closeSession</summary>

Ends a open session cleanly.

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | uuid that denotes session ID |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>

<details>
  <summary>POST /api/auth/main</summary>

Makes the provided session the main active session.

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | uuid that denotes session ID |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>

### Get

<details>
  <summary>GET /api/auth/main</summary>

Gets list of clients

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{active: client, all: client[]}``` |

</details>

# Media 
### Upload Data
<details>
  <summary>POST /api/media/all</summary>
Updates Info
##### Parameters
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec
[index.d.ts](./src/index.d.ts)

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |
> | `400` | | |

</details>

### Get
<details>
  <summaryGET /api/media/all</summary>
Gets all media info.
##### Parameters
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec
#### VideoMetadata
[index.d.ts](./src/index.d.ts)

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>

<details>
  <summaryGET /api/media/video</summary>
Returns basic media data
##### Parameters
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec
#### VideoMetadata[video]
[index.d.ts](./src/index.d.ts)

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>

<details>
  <summaryGET /api/media/video</summary>
Returns time data
##### Parameters
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec
#### VideoMetadata[time]
[index.d.ts](./src/index.d.ts)

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |

</details>