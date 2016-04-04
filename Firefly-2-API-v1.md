# Firefly 2 - API v1 Spec

This page describes the Firefly 2 public API.

## Terminology

 * `token` is a secure, randomized string which is specified in Firefly through the environment variable `FIREFLY_API_TOKEN`. 
 * `base url` refers to the location of the API v1 on your Firefly instance. 

## Base URL

The base URL refers to the location of the API v1 on your Firefly instance. If you are running firefly on the top-level domain `test.host`, the base url for you is: `http://test.host/api/v1` or `https://test.host/api/v1` if you have SSL enabled.

Throughout this document `test.host` is used.

## Authentication

Your requests are authenticated by supplying your `token` as an URL parameter. The token is specified by setting the `FIREFLY_API_TOKEN` environment variable on your server. 

Example:

```
curl -i http://test.host/api/v1/shorten?token=TOKEN
```

Not specifying or specifying an incorrect token will result in an HTTP 401 Unauthorized response.

## GET /api/v1/shorten - Shortening an URL

 * `token` your authentication token (required)
 * `url` a valid URL, including http:// or https:// (required)

A HTTP 200 response means your URL has been stored successfully. The body of the response is in `text/plain` and contains the full short URL generated. 

An invalid or missing `token` will result in an HTTP 401 Unauthorized. An invalid or missing `url` will result in a HTTP 400  Bad Request.

Example:

```
curl -i http://test.host/api/v1/shorten\?token\=TOKEN\&url\=URL
```