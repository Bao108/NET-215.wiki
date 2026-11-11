# HTTP Messages

**Start lines**: The beginning of every HTTP Message
- For requests: Tells the server what to do.
- For responses: Tells the client what happened.

**Headers**: Metadata about the message
- Sent in the format of "name:value"

**Content**: The content being returned to the client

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


