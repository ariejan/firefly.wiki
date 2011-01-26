Firefly sports a very simple and easy to use API. You can create new short URLs and that's all. 

## Create a new shortened URL

Firefly allows short URLs to be created by doing a `GET` or `POST` request to `/api/add`. The `url` parameter is required and should contain the target URL.

If `short` is specified, it will be used as the short code (if not already in use), otherwise one will be generated for you. This allows you to create short URLs like `http://aj.gs/twitter`

### URL
    GET /api/add
    POST /api/add

### Parameters
* `api_key` _String_ with your API key [required]
* `url` _String_ a valid long URL [required]
* `short` _String_ the requested short code [optional]

### Return value (HTTP Status 200)
* _Text_ The full short URL

### Errors

* HTTP Status 401 - The supplied API key is invalid
* HTTP Status 422 - If the supplied URL is invalid or the `short` code is not available


