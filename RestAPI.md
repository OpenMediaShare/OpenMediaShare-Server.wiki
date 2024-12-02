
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
> | `409` | text/html; charset=utf-8 | Client with that uuid exists! |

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
  <summary>GET /api/media/all</summary>

Gets all media info.

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | [VideoMetadata](./src/index.d.ts) |
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec linked above.

</details>

<details>
  <summary>GET /api/media/video</summary>

Returns basic media data

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | [VideoMetadata](./src/index.d.ts) |
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec linked above.

</details>

<details>
  <summary>GET /api/media/video</summary>

Returns time data

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | [VideoMetadata](./src/index.d.ts) |
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec linked above.

</details>

# Controls
<details>
<summary>GET /api/controls/status</summary>
Gets the current playing state

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{paused: boolean}``` |
</details>

<details>
  <summary>POST /api/controls/status</summary>

Updates Playing State

##### Parameters
Because this is ever changing there is no real way for me to give a full list so please take a look at the current type spec
[index.d.ts](./src/index.d.ts)

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | | |
> | `400` | | |

</details>

<details>
<summary>POST /api/control/play</summary>
Plays media of the currently active session if supported.

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` |  |  |
</details>

<details>
<summary>POST /api/control/pause</summary>
Pauses media of the currently active session if supported.

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` |  |  |
</details>

<details>
<summary>POST /api/control/volume/{volume_level}</summary>
Sets volume of the currently active session if supported.

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `volume`          | required  | float          | volume in the form of a 1.0 to 0.0 float with 1.0 being 100 and 0.0 being 0|

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` |  |  |
> | `400` |  |  |
</details>

<details>
<summary>POST /api/control/rewind</summary>
Goes to last song if supported.*

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` |  |  |
</details>

<details>
<summary>POST /api/control/skip</summary>
Goes to next song if supported.*

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` |  |  |
</details>

### Polling 

<details>
<summary>GET /api/control/play/{uuid}</summary>
Polls to see if player needs to preform requested action

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | session ID to preform action on     |

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{action: boolean}``` |
</details>

<details>
<summary>GET /api/control/pause/{uuid}</summary>
Polls to see if player needs to preform requested action

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | session ID to preform action on     |

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{action: boolean}``` |
</details>

<details>
<summary>GET /api/control/volume/{uuid}</summary>
Polls to see if player needs to preform requested action

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | session ID to preform action on     |

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{action: boolean level: float}``` |
</details>

<details>
<summary>GET /api/control/rewind/{uuid}</summary>
Polls to see if player needs to preform requested action

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | session ID to preform action on     |

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{action: boolean}``` |
</details>

<details>
<summary>GET /api/control/skip/{uuid}</summary>
Polls to see if player needs to preform requested action

##### Parameters
> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `uuid`            | required  | string         | session ID to preform action on     |

##### Responses
> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200` | JSON | ```{action: boolean}``` |
</details>