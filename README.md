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

# Part 6 - Explain the journey

```text
Browser
   |
   | DNS
   ▼
IP address
   |
   | HTTPS
   ▼
Server
   |
   | application
   ▼
Response
   |
   |
   ▼
Browser
```

### What happens from the moment a user enters a URL until the browser receives the response:


**Browser:** When you type an URL into the browser, the browser needs to find out where that website lives on the internet.

**DNS:** Computers locate each other using numerical IP addresses rather than human-readable domain name, then אhe browser sends a request to a DNS server—which acts like the internet's phonebook—to translate the domain name into the website's IP address.

**HTTPS:** Once the browser has the IP address, it establishes a connection with the destination server using HTTPS and sends an HTTP request asking for the webpage.

**Server:** The web server receives the request and passes it to the pplication. The application processes the request.

**Response:** The server sends an HTTP response back across the network to your the browser, which then renders and displays the page on your screen.





