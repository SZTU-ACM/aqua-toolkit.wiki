# Introduction

Aqua Toolkit is a **single page application (SPA)**, so it needs to fetch data from online judges in order to fully function.

We defined the APIs below, you need to implement for your online judge, **don't forget to allow CORS for these APIs**.

Don't be afraid of implementing them, there are tons of frameworks fit for you. We recommand **[Express](https://expressjs.com/)** for Node.js and **[FastAPI](https://fastapi.tiangolo.com/)** for Python.

# Set your API base url

At the index page of Aqua Toolkit, you can modify your remote setting, including changing API base url, selecting wether authorizing or not, inputing account and password, etc.

# Authorization

Aqua Toolkit provided authorization features for you, which means that you can protect your OJ from unexpected data leaking.

We stored authorization data in session storage, and JWT is recommanded.

## [POST] /api/token

Login and get authorized token.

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

You need to send the list of team data according to the contest ID list in MIME type of `application/json`.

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

## [GET] /api/solutions

Get solutions from contest ID list.

**If no query string given, fetch all solutions**.

### Request query string

#### cids

Contest ID list, each contest ID is an integer, and separated with a comma `,`.

Example: `/api/solutions?cids=1001,1002,1003`

#### sids (Optional)

Solution ID list, each solution ID is an integer, and separated with a comma `,`.

Fetch solutions in list, `sids` will ignore `after` and `before` query.

Example: `/api/solutions?cids=1001,1002&sids=114514,114515`

#### after (Optional)

A Unix timestamp, fetch solutions after this time.

Can be used with `before` query.

Example: `/api/solutions?cids=1001,1002&after=114514`

#### before (Optional)

A Unix timestamp, fetch solutions before this time.

Can be used with `after` query.

Example: `/api/solutions?cids=1001,1002&after=114514&before=1919810`

### Request header (Optional)

#### Authorization

If you need to authorize the request, Aqua Toolkit will fill the Authorization header with authorized token.

Example: `Authorization: Bearer <Your authorized token>`

### Responses

#### 200 OK

You need to send a `plain/text` with the format below:

For each row:

||0|1|2|3|4|
|:----:|:----:|:----:|:----:|:----:|:----:|
|**Name**|Contest ID|Team ID|Solution ID|Submission timestamp|Status|
|**Type**|integer|string without quotes|integer|integer|`AC` or `WA` or `CE` or `PD` or `FR` or `UN`|
|**Example**|`1001`|`Shimo-Kitazawa`|`114514`|`1919810`|`AC`|

Status is a length-2 string, denotes the status:

|Status|Definition|
|:----:|----|
|AC|Accepted|
|WA|Wrong answer, including TLE, OLE, MLE, RE, etc|
|CE|Compile error|
|PD|Pending or judging|
|FR|Submission after frozen|
|UN|Unknown, Aqua Toolkit will ignore this status|

Each column separated with tab character `\t`, each row separated with new line character `\n`.

All rows **MUST** be sorted in ascending order of submission timestamp.

Example:

```text
1001    team001    114514    1919810    AC
1003    team001    114514    1919811    CE
```

Before escaped, example looks like:
```text
1001\tteam001\t114514\t1919810\tAC\n1003\tteam001\t114514\t1919811\tCE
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