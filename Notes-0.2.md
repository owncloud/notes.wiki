## Get all notes

* **Status**: Implemented
* **Method**: GET
* **Route**: /notes
* **Parameters**: none
* **Returns**:
```js
[
    {
        id: 76,
        modified: 1376753464,
        title: "New note"
        content: "New note\n and something more",
    }, // etc
]
```

## Get a notes

* **Status**: Implemented
* **Method**: GET
* **Route**: /notes/{noteId}
* **Parameters**: none
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**:
```js
{
    id: 76,
    modified: 1376753464,
    title: "New note"
    content: "New note\n and something more",
}
```


## Create a note
Creates a new note and returns the note

* **Status**: Implemented
* **Method**: POST
* **Route**: /notes
* **Parameters**: None
* **Returns**:
```js
{
    id: 76,
    content: "",
    modified: 1376753464,
    title: ""
}
```

## Update a note
Deletes a note with the id noteId

* **Status**: Implemented
* **Method**: PUT
* **Route**: /notes/{noteId}
* **Parameters**: 
```js
{
    content: "New content",
    title: "New title"
}
```
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**: 
```js
{
    id: 76,
    content: "",
    modified: 1376753464,
    title: ""
}
```



## Delete a note
Deletes a note with the id noteId

* **Status**: Implemented
* **Method**: DELETE
* **Route**: /notes/{noteId}
* **Parameters**: none
* **Return codes**:
 * **HTTP 404**: If the note does not exist
* **Returns**: nothing
