* **Usage**

        PUT /projects/{project-id}/{project-name}/config/states/transitions


* **Request Body**  

    An array of `transition` objects. A `transition` object has the following fields:

    | Name | Type | Description |
    | - | - | - |
    | fromStateId| int | **Required**. Represents the id of the origin state in the transition|
    | toStateId | int | **Required** Represents the id of the destination state in the transition|

* **Request Body Example**
  ```js
  [
    {
        "fromStateId": 1,
        "toStateId ": 2
    },
    {
        "fromStateId": 2,
        "toStateId ": 3
    }
  ]
    ```

* **Success Response Example:**  

The response to this endpoint is the same as Get all states....

    Content-type: application/vnd.collection+json
    Status code: 200 Ok:heavy_check_mark:

    ```js
    {
        "collection": {
            "version": "1.0",
            "href": "/projects/7/Daw/config/states/transitions",
            "links": [
                {
                    "rel": "http://localhost:8080/rels/createState",
                    "href": "/projects/7/Daw/config/states/transitions"
                }
            ],
            "items": [
                {
                    "href": "/projects/4/PI_board"
                },
                {
                    "href": "/projects/5/Daw"
                }
            ]
        }
    }
    ```

* **Error response:**  

    Content-type: application/json
    Status code: 404 Not Found:x:
    