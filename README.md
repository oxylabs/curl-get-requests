[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

# How to Send GET Requests With cURL

[cURL](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877) is a command-line tool and a library that allows you to transfer data to and from servers using various protocols. Besides extracting public data, which can be HTML, text, JSON, images, etc., cURL can also handle sessions and cookies. Follow this guide to learn how to send and manage cURL GET requests.

For more details, check out the [full article](https://oxylabs.io/blog/curl-get-requests?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877) on our website.

- [Steps of sending GET requests with cURL](#steps-of-sending-get-requests-with-curl)
  * [Step 1 - Simple cURL GET requests](#step-1---simple-curl-get-requests)
  * [Step 2 - GET request with parameters](#step-2---get-request-with-parameters)
  * [Step 3 - GET HTTP Headers](#step-3---get-http-headers)
  * [Step 4 - Retrieve Data in JSON Format](#step-4---retrieve-data-in-json-format)
  * [Step 5 - Follow Redirects](#step-5---follow-redirects)
  * [Step 6 - Send Cookies with a GET Request](#step-6---send-cookies-with-a-get-request)
- [cURL GET Request Arguments](#curl-get-request-arguments)
- [What is a cURL GET request?](#what-is-a-curl-get-request)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is a cURL GET request?

A cURL GET request asks a server for a resource and prints the response to your terminal. `curl` uses
GET by default, so `curl https://example.com` is already one — everything after that is control over
the details: query parameters, headers, cookies, redirects and the output format.

That makes cURL the quickest way to find out what a server actually returns, before any of it is
wrapped in code. The steps below go from the simplest request to headers, JSON, redirects and
cookies, and the argument reference at the end collects the flags in one place.

## Steps of sending GET requests with cURL

### Step 1 - Simple cURL GET requests

If the default request method is GET, you can skip `--request` option and send a GET request as follows:

```shell
curl https://httpbin.org/get
```

---

### Step 2 - GET request with parameters
A GET request with parameters allows you to send additional data to the server within the URL of your request. cURL provides two powerful options, `-d` and `-G`, to facilitate this.

Note that if you use `-d` without `-G`, the request will be a POST request. Also, if you use the `-X` option with GET value, the data you want to send with `-d` will be ignored.

Therefore, you must use `-G` along with `-d` if you want to send parameters with a GET request.

```shell
curl -G -d "param1=value1" -d "param2=value2" https://httpbin.org/get
```

In the above command, `'param1'` and `'param2'` are the keys, and `'value1'` and `'value2'` are their respective values. The `-d` option can be used multiple times to send various parameters.
Alternatively, the GET parameters can be included as part of URL:

```shell
curl 'https://httpbin.org/get?param1=value1&param2=value2'
```

---

### Step 3 - GET HTTP Headers

HTTP headers allow for exchanging additional information between the client and server during an HTTP request. To get the HTTP headers along with the response body, use the `-i` or `--include` option in the curl GET command:

```shell
curl -i https://httpbin.org/headers
```

This command retrieves the HTTP response headers, such as the server, date, content type, and content length. They provide useful information about the nature and specifics of the response data.

Note that the long parameter for fetching response headers is `--head`:

```shell
curl --head https://httpbin.org/headers
```

---

### Step 4 - Retrieve Data in JSON Format

JSON has become a standard for data exchange in the modern web development ecosystem. When interacting with [APIs via cURL](https://oxylabs.io/blog/curl-with-api?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877), requesting data in JSON format is crucial. You can instruct cURL to accept the response in JSON format by using the `-H` option followed by `"Accept: application/json"`:

```shell
curl -H "Accept: application/json" https://httpbin.org/get
```

Note that sending `"Accept: application/json"` doesn't guarantee that the response will be returned in JSON format. **It highly depends on whether the website supports returning a JSON response.
**

---

### Step 5 - Follow Redirects

In certain scenarios, the URL you're requesting might redirect to another URL. By default, cURL doesn't follow such redirects, but you can explicitly instruct it to do so. You can achieve this by using the `-L` or `--location` option:


```shell
curl -L 'https://httpbin.org/redirect-to?url=https://httpbin.org/get'
```

---

### Step 6 - Send Cookies with a GET Request

Sometimes, you may need to send cookies with your GET request, especially when interacting with websites that require user sessions or tracking user activity. You can use the `-b` or `--cookie` option followed by the name and value of the cookie:


```shell
curl -b "username=John" https://httpbin.org/cookies
```

---

## cURL GET Request Arguments

To learn how to send GET requests with cURL, we've prepared a table that shows some key arguments, the short option, the long option, and the description. 

> [!IMPORTANT]  
> Note that you must use either the short or long option, not both.

| Argument              | Short Option | Long Option        | Description                                                                                          |
|-----------------------|--------------|--------------------|------------------------------------------------------------------------------------------------------|
| -Headers              | `-I`           | `--head`           | Retrieves HTTP headers only.                                                                         |
| Include Headers       | `-i`           | `--include`        | Includes the HTTP response headers in the output.                                                   |
| User Agent            | `-A`           | `--user-agent`     | Specifies the User-Agent string to send to the server.                                              |
| Request Type          | `-X`           | `--request`        | Specifies the request type to use (GET, POST, PUT, DELETE, etc.)                                    |
| Follow Redirects      | `-L`           | `--location`       | Follows redirects in the server's response.                                                         |
| Send Cookies          | `-b`           | `--cookie`         | Sends cookies from a string or file. Format of string should be NAME=VALUE; another=anotherval.     |
| Verbose Mode          | `-v`           | `--verbose`        | Provides more information (debug info).                                                             |
| Silent Mode           | `-s`           | `--silent`         | Silent mode. Don't output anything.                                                                 |
| Output to File        | `-o`           | `--output`         | Writes output to `<file>` instead of stdout.                                                        |
| Pass a Custom Header  | `-H`           | `--header`         | Passes a custom header to the server. To get JSON, use `-H "Accept: application/json"`.              |

## Practical use cases

| Use case | The flags involved |
| --- | --- |
| Checking an API response by hand | A plain GET, with the body printed to the terminal |
| Debugging what a server sends back | `-I` or `-i` for headers alongside the body |
| Reproducing a request from a browser | `-H` for headers, `-b` for cookies |
| Following a shortened or redirecting URL | `-L`, so redirects are followed to the end |
| Reading a JSON API | `-H "Accept: application/json"`, then piped into a formatter |
| Scripting a health check | A GET in a shell script, with the status code as the signal |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I need a flag to send a GET request?

No. GET is cURL's default, so a URL on its own is a GET. `-X GET` is only worth writing when another
option would otherwise change the method.

### How do I pass query parameters?

Append them to the URL, or use `-G` with `--data-urlencode` so cURL encodes them for you — useful
when a value contains spaces or symbols.

### Why does my request return nothing?

Often a redirect that was not followed. Add `-L`. If that does not change it, add `-i` to see the
status code and headers before guessing further.

### How do I see the response headers?

`-i` prints headers with the body; `-I` sends a HEAD request and prints headers only.

### Can cURL keep cookies between requests?

Yes — `-c` writes a cookie jar and `-b` reads one back, which is how a sequence of requests stays in
the same session.

## Learn more

- [What is cURL?](https://oxylabs.io/blog/what-is-curl?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877)
- [Proxy integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-get-requests&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
