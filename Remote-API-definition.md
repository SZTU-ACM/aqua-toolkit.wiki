# Introduction

Aqua Toolkit is a **single page application (SPA)**, so it need to fetch data from online judges in order to fully function.

We defined the APIs below you need to implement for your online judge, **don't forget to allow CORS for these APIs**.

Don't be painic to implement them, there are tons of frameworks fit for you. We recommand **[Express](https://expressjs.com/)** for Node.js and **[FastAPI](https://fastapi.tiangolo.com/)** for Python.

# Set your API base url

In the index page of Aqua Toolkit, you can modify your remote setting, including change API base url, selecting wether authorizing or not, etc.

# Authorization

Aqua Toolkit provided authorize features for you, which means that you can protect your OJ from unexpected data leaking.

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