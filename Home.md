Welcome to the education-service wiki!

Every request body needs an unique user token:
```JSON
{
	"token": "52bcc69b-602f-467a-95de-594cdd1d88bb"
}
```

GET /module/list

```JSON
[
    {
        "id": "3a63f50a-a8d9-4424-8b6b-1ba12a529dab",
        "name": "Module 1",
        "descrition": "Module 1",
        "image": "https://static01.nyt.com/images/2018/08/26/business/26VIEW.illo/26VIEW.illo-articleLarge.jpg?quality=75&auto=webp&disable=upscale",
        "submodule": [
            {
                "id": "199a4c83-f21d-4634-9645-923c0317090d",
                "name": "Submodule 1.1",
                "content": "Submodule 1.1",
                "image": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2019/04/15/11/money.jpg",
                "quizId": null,
                "submoduleOrder": 1,
                "status": "UNLOCKED"
            },
            {
                "id": "621c5aa3-bfc6-4df8-897b-148d53701cac",
                "name": "Submodule 1.2",
                "content": "Submodule 1.2",
                "image": "https://media3.s-nbcnews.com/j/newscms/2019_06/2746941/190208-stock-money-fanned-out-ew-317p_fa445b2f6f3e86a3ffa18707e6a8adcb.fit-760w.jpg",
                "quizId": null,
                "submoduleOrder": 2,
                "status": "LOCKED"
            }
        ],
        "moduleOrder": 1,
        "status": "UNLOCKED"
    }
]
```

GET /module/{idModule}/submodule/{idSubmodule}

```JSON
{
    "id": "621c5aa3-bfc6-4df8-897b-148d53701cac",
    "name": "Submodule 1.2",
    "content": "Submodule 1.2",
    "image": "https://media3.s-nbcnews.com/j/newscms/2019_06/2746941/190208-stock-money-fanned-out-ew-317p_fa445b2f6f3e86a3ffa18707e6a8adcb.fit-760w.jpg",
    "quizId": null,
    "submoduleOrder": 2,
    "status": "LOCKED"
}
```

POST /module/unlock/next
```
Unlock next module.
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