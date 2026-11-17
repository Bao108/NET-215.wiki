# HTTP Messages

## Start lines
The beginning of every HTTP Message

| For requests | For responses |
|:---|:---|
| Tells the server what to do. | Tells the client what happened. |

## Headers
Metadata about the message
- Sent in the format of `"name:value"`

## Content
The content being returned to the client

---

# GET vs POST

> **POST messages are slightly more secure:**

| | GET | POST |
|:---|:---|:---|
| **Data** | Sends Data within the message URL | Sends data within the body of the message |
| **Caching** | GET can be cached | POST messages are not cached |
| **History** | GET remains in the browser history | POST does not remain in the browser history |
| **Length** | GET has length restrictions | POST has no length restrictions |

### GET
ex.
```http
GET /test/demo_form.asp?first_name=ethan&last_name=walker HTTP/1.1
Host:demo-site.com
```

### POST
ex.
```http
POST /test/demo_form.asp HTTP/1.1
Host: demo-site.com

first_name=ethan&last_name=walker
```

---

# Status code

| Code | Meaning |
|:---:|:---|
| `1XX` | Informational |
| `2XX` | Sucessful |
| `3XX` | Redirect |
| `4XX` | Client Server |
| `5XX` | Server Error |

---

# Request Headers

| Header | Description | Details |
|:---|:---|:---|
| **Host** | The domain name the browser is searching for | • Servers may host multiple sites under the same IP |
| **User-Agent** | Information about the requester | • Browser data, OS data, system language<br>• Used by servers to tailor their response based on the client |
| **Referer** | What page are you coming from? | |
| **If-Modified-Since** | If the page has not changed since this date, we can use the cached version on the client. | |

---

# Response Headers

| Header | Description | Details |
|:---|:---|:---|
| **Cache-Control** | How long to cache the page on the client | |
| **Content-Type** | The type of content being returned | • Used by clients to decide what program to use to display the data. |
| **Last-Modified** | When the page was last modified | • If before the date from "If-Modified-Since", use the cached page instead |

---
# http wireshark

## Viewing the full conversation

right click -> **follow** -> http stream 

- $\color{red}{\text{The red is the START LINE and  REQUEST (Client Request)}}$

- $\color{blue}{\text{The blue is the SERVER RESPONSE and the html body (Server Response)}}$
