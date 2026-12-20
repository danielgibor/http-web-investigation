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

# Part 7 - Investigate one unknown

## Reverse Proxy

**Concept:** A reverse proxy is a server that sits in front of web servers and forwards client requests to those web servers on behalf of those clients, like a middleman.

**What problem does it solve?**

- To avoid state or institutional browsing restrictions: Some governments, schools, and other organizations use firewalls to give their users access to a limited version.
Typically, when you open a website, your computer communicates directly with it, which is detected and blocked by the firewall. A direct proxy acts as an intermediary. Instead of accessing the blocked site directly, you connect to the proxy server, which is not blocked, which then accesses the desired site on your behalf and forwards the page content to you.

- To block access to certain content: reverse proxies can also be set up to block a group of users from accessing certain sites. An organization network might be configured to connect to the web through a proxy which enables content filtering rools.

- To protect users identity online: in some cases, regular Internet users simply desire increased anonymity online, but in other cases, Internet users live in places where the government can impose serious consequences to political dissidents. Criticizing the government in a web forum or on social media can lead to fines or imprisonment for these users. If one of these dissidents uses a forward proxy to connect to a website where they post politically sensitive comments, the IP address used to post the comments will be harder to trace back to the dissident. Only the IP address of the proxy server will be visible.

**How does it work?**

First, the proxy terminates the inbound connection. TLS is decrypted at the edge so the proxy can inspect the request. The proxy has full visibility into headers, paths, and methods. Second, the proxy authenticates the identity. Third, the proxy evaluates authorization per route. Each path, and each HTTP method on that path, can carry its own access rule. A request might be allowed for one user and denied for another.
Fourth, the proxy forwards the request to the appropriate backend, often attaching verified identity claims as headers. Applications can act on identity without re-implementing authentication. Finally, the proxy logs the outcome: who made the request, what they tried to reach, whether they were allowed, and why. Because every request passes through this layer, the access log becomes a canonical audit trail, independent of any individual application's logging. A reverse proxy ensures that policy changes are made in one place and take effect for every route behind the proxy.

**Where might a developer encounter it?**

A developer might encounter it in developing websites with institutional browsing restrictions, to block access to certain content or to protect users identity online.

**What did I not understand at first?**

TLS, HTTP/2, HTTP/3, JWT







