# Introduction

Aqua Toolkit is a **single page application (SPA)**, so it need to fetch data from online judges in order to fully function.

We defined the APIs below you need to implement for your online judge, **don't forget to allow CORS for these APIs**.

Don't be painic to implement them, there are tons of frameworks fit for you. We recommand **[Express](https://expressjs.com/)** for Node.js and **[FastAPI](https://fastapi.tiangolo.com/)** for Python.

# Set your API base url

In the index page of Aqua Toolkit, you can modify your remote setting, including change API base url, selecting wether authorizing or not, etc.

# Authorization

Aqua Toolkit provided authorize features for you, which means that you can protect your OJ from unexpected data leaking.

JWT is recommanded.

## [POST] /api/token

Get authorized token.

### Request body

You'll receive a POST request in MIME type of `application/json`.

```json
{
    "account": "<Your account>",
    "password": "<Your password>"
}
```

### Responses

#### 200 OK

You need to send your authorized token in MIME type of `application/json`.

```json
{
    "token": "<Your authorized token>"
}
```

#### 401 Unauthorized

If account not exists or password wrong, you need to send a 401 response.

#### 500 Internal Server Error

If other server error occurred, send a 500 response with error code and message in MIME type of `application/json`.

```json
{
    "code": 114514,
    "message": "<Your error message>"
}
```

# Fetch contests info

## [GET] /api/contests

Get contests meta data from contest ID list.

### Request query string

#### cids

Contest ID list, each contest ID is an integer, and separated with a comma `,`.

Example: `/api/contests?cids=1001,1002,1003`

### Request header (Optional)

#### Authorization

If you need to authorize the request, Aqua Toolkit will fill the Authorization header with authorized token.

Example: `Authorization: Bearer <Your authorized token>`

### Responses

#### 200 OK

You need to send the list of contests meta data according to the contest ID list in MIME type of `application/json`.

```json
[
    {
        "cid": 1001,
        "name": "<Name of contest>",
        "startAt": 114514,
        "frozenAt": 1919810,
        "endAt": 1145141919810,
        "problems": [1001, 1002, 1003, 1004, 1005]
    },
    ...
]
```

|Item|Type|Description|
|----|:----:|----|
|cid|integer|Contest ID|
|name|string|Contest name|
|startAt|integer|Contest start time in Unix timestamp|
|frozenAt|integer|Contest frozen time in Unix timestamp|
|endAt|integer|Contest end time in Unix timestamp|
|problems|array of integer|Problem ID list of the contest|

⚠️ **If any of the contest in contest ID list cannot be accessed or fetch failed, you need to send a 500 Internal Server Error, instead of partial return in 200 OK**

#### 401 Unauthorized

If authorization is needed or failed, you need to send a 401 response.

#### 500 Internal Server Error

If other server error occurred, send a 500 response with error code and message in MIME type of `application/json`.

```json
{
    "code": 114514,
    "message": "<Your error message>"
}
```

## [GET] /api/teams

Get teams data from contest ID list.

### Request query string

#### cids

Contest ID list, each contest ID is an integer, and separated with a comma `,`.

Example: `/api/teams?cids=1001,1002,1003`

### Request header (Optional)

#### Authorization

If you need to authorize the request, Aqua Toolkit will fill the Authorization header with authorized token.

Example: `Authorization: Bearer <Your authorized token>`

### Responses

#### 200 OK

You need to send the list of contests meta data according to the contest ID list in MIME type of `application/json`.

```json
[
    {
        "cid": 1001,
        "tid": "<Team ID>",
        "name": "<Team name>",
        "school": "<School name>",
        "members": "<Member names>",
        "coach": "<Coach name>"
    },
    ...
]
```

⚠️ **If any of the contest in contest ID list cannot be accessed or fetch failed, you need to send a 500 Internal Server Error, instead of partial return in 200 OK**

#### 401 Unauthorized

If authorization is needed or failed, you need to send a 401 response.

#### 500 Internal Server Error

If other server error occurred, send a 500 response with error code and message in MIME type of `application/json`.

```json
{
    "code": 114514,
    "message": "<Your error message>"
}
```