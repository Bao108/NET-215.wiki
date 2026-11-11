# HTTP Messages

**Start lines**: The beginning of every HTTP Message
- For requests: Tells the server what to do.
- For responses: Tells the client what happened.

**Headers**: Metadata about the message
- Sent in the format of "name:value"

**Content**: The content being returned to the client


# GET

```text
Sends Data within the message URL
```

ex. GET /test/demo_form.asp?first_name=ethan&last_name=walker HTTP/1.1 

    Host:demo-site.com


- GET can be cached
- GET remains in the browser history
- GET has length restrictions

# POST

```text
Sends data within the body of the message
```

ex. POST /test/demo_form.asp HTTP/1.1

    Host: demo-site.com

    first_name=ethan&last_name=walker


POST messages are slightly more secure:
 - POST messages are not cached
 - POST does not remain in the browser history
 - POST has no length restrictions

---
## Status code

1XX = Informational 
2XX = Sucessful
3XX = Redirect
4XX = Client Server
5XX = Server Error

---
## Request Headers

**Host**: The domain name the browser is searching for
- Servers may host multiple sites under the same IP

**User-Agent**: Information about the requester
- Browser data, OS data, system language
- Used by servers to tailor their response based on the client

**Referer**: What page are you coming from?

**If-Modified-Since**: If the page has not changed since this date, we can use the cached version on the client.

---

## Response Headers

Cache-Control: How long to cache the page on the client

Content-Type: The type of content being returned
- Used by clients to decide what program to use to display the data.

Last-Modified: When the page was last modified
 - If before the date from "If-Modified-Since", use the cached page instead

---


