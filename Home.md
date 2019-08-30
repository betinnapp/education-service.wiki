Welcome to the education-service wiki!



GET /module/list

```JSON
[
    {
        "id": "id",
        "name": "name",
        "description": "description",
        "image": "image url",
        "status": ["unlocked", "locked", "completed"],
        "submodule": [
            {
                "id": "id",
                "name": "name",
                "image": "image url",
                "status": ["unlocked", "locked", "completed"]
            }
        ]
    }
]
```

GET /module/{idModule}/submodule/{idSubmodule}

```JSON
{
    "id": "id",
    "name": "name",
    "content": "content",
    "image": "image url",
    "quiz": "id"
}
```


GET /quiz/{id}

```JSON
{
    "id": "id", 
    "questions": [
        {
            "id": "id",
            "description": "description",
            "options": [
                {
                    "description": "description",
                }
            ]
        }
    ]
}
```