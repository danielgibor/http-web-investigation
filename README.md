# Final Project — HTTP Investigation Report

## Part 1 - Choose a target

**Target:** HTTPBin

**URL:** `https://httpbin.org//`

**What it appears to do:** It is an excellent test bed for exploring HTTP requests, responses and message formats.

**Why I chose it:** Because It is a simple HTTP request and response service.

## Part 2 - Analyze a GET request

**Method:** GET

**URL:** `https://httpbin.org/anything`

**Status:** 200 Anything passed in request

**Request headers:** 'accept: application/json'

**Response headers:**

access-control-allow-credentials: true 
access-control-allow-origin: * 
access-control-expose-headers: Retry-After,RateLimit,RateLimit-Policy,WWW-Authenticate 
content-length: 811 
content-type: application/json 
date: Sun,20 Dec 2026 07:42:22 GMT 
x-content-type-options: nosniff 

**Response content type:** application/json

**Response body:**

{

  "args": {},

  "headers": {

    "Accept": "application/json",

    "Accept-Encoding": "gzip, deflate, br, zstd",

    "Accept-Language": "en-US,en;q=0.9,he;q=0.8",

    "Host": "httpbin.org",

    "Priority": "u=1, i",
    
    "Referer": "https://httpbin.org//",

    "Sec-Ch-Ua": "\"Google Chrome\";v=\"159\", \"Not/A)Brand\";v=\"8\", \"Chromium\";
    v=\"159\"",

    "Sec-Ch-Ua-Mobile": "?0",

    "Sec-Ch-Ua-Platform": "\"Windows\"",

    "Sec-Fetch-Dest": "empty",

    "Sec-Fetch-Mode": "cors",

    "Sec-Fetch-Site": "same-origin",

    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"

  },

  "method": "GET",

  "origin": "80.246.130.180",

  "url": "https://httpbin.org/anything",

  "data": "",

  "files": {},

  "form": {},

  "json": null

}

**What the request is doing:**

The request sends a GET request to the server and returns information about the request in JSON format.

## Part 3 - Analyze a POST request

**Method:** POST

**URL:** `https://httpbin.org/anything`

**Request headers:** 'accept: application/json'

**Request body:** ''

**Response status:** 200

**Response body:**

{

  "args": {},

  "headers": {

    "Accept": "application/json",

    "Accept-Encoding": "gzip, deflate, br, zstd",

    "Accept-Language": "en-US,en;q=0.9,he;q=0.8",

    "Content-Length": "0",

    "Host": "httpbin.org",

    "Origin": "https://httpbin.org",

    "Priority": "u=1, i",

    "Referer": "https://httpbin.org//",

    "Sec-Ch-Ua": "\"Google Chrome\";v=\"159\", \"Not/A)Brand\";v=\"8\", \"Chromium\";v=\"159\"",

    "Sec-Ch-Ua-Mobile": "?0",

    "Sec-Ch-Ua-Platform": "\"Windows\"",

    "Sec-Fetch-Dest": "empty",

    "Sec-Fetch-Mode": "cors",

    "Sec-Fetch-Site": "same-origin",
    
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"

  },

  "method": "POST",

  "origin": "80.246.130.180",

  "url": "https://httpbin.org/anything",

  "data": "",

  "files": {},

  "form": {},

  "json": null

}

**Explain why the request needs a body:**

The request needs a body because we are trying to post/ to append a new issue.






