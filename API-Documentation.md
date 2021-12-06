Documentation for public APIs on this server.

Deployed base URL: https://cmput404f21t17.herokuapp.com/service/, all APIs need http basic auth.

*Note: author below can be foreign.*

## 1. Posts

### 1.1 Get Recent Posts

URL: `connect/public/`

Method: GET

Sample Reponse:

```json
{
    "type": "posts",
    "items": [
        {
            "id": "f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "author": {
                "id": "4e9deafd-29bf-4f18-92d7-954c3322bd53",
                "url": "https://cmput404f21t17.herokuapp.com/service/author/4e9deafd-29bf-4f18-92d7-954c3322bd53",
                "host": "https://cmput404f21t17.herokuapp.com/",
                "displayName": "wstix2",
                "github": "https://github.com"
            },
            "title": "It's working...",
            "source": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "origin": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "description": "",
            "content": "# IT'S WORKING!!!! :fireworks::fireworks::fireworks:",
            "contentType": "text/markdown",
            "categories": "",
            "commentCount": 0,
            "likeCount": 0,
            "comments": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140/comments/",
            "published": "2021-12-02T23:30:02.472289+00:00",
            "type": "post"
        }
    ]
}
```

### 1.2 Get Posts List of an Author

URL: `author/{AUTHOR_ID}/posts/`

Method: GET

Path Parameters:

* AUTHOR_ID: uuid of an author

Sample Response:

```json
{
    "type": "posts",
    "items": [
        {
            "id": "f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "remoteId": "",
            "author": {
                "id": "4e9deafd-29bf-4f18-92d7-954c3322bd53",
                "url": "https://cmput404f21t17.herokuapp.com/service/author/4e9deafd-29bf-4f18-92d7-954c3322bd53",
                "host": "https://cmput404f21t17.herokuapp.com/",
                "displayName": "wstix2",
                "github": "https://github.com",
                "profilePic": ""
            },
            "title": "It's working...",
            "source": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "origin": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
            "description": "",
            "content": "# IT'S WORKING!!!! :fireworks::fireworks::fireworks:",
            "contentType": "text/markdown",
            "categories": "",
            "commentCount": 1,
            "likeCount": 1,
            "comments": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140/comments/",
            "visibility": "public",
            "published": "2021-12-02T23:30:02.472289+00:00",
            "foreignNodeId": null,
            "foreignNodeHost": null
        }
    ]
}
```

### 1.3 Get a specific Post

URL: `author/{AUTHOR_ID}/posts/{POST_ID}`

Method: GET

Path Parameters:

* AUTHOR_ID: uuid of an author

* POST_ID: uuid of a post

Sample Response:

```json
{
    "type": "post",
    "postId": "f6261ba6-ef90-40ef-a4a0-b731cd353140",
    "author": {
        "id": "4e9deafd-29bf-4f18-92d7-954c3322bd53",
        "url": "https://cmput404f21t17.herokuapp.com/service/author/4e9deafd-29bf-4f18-92d7-954c3322bd53",
        "host": "https://cmput404f21t17.herokuapp.com/",
        "displayName": "wstix2",
        "github": "https://github.com",
        "profilePic": "",
        "if_foreign": false,
        "user": 2
    },
    "remoteId": "",
    "title": "It's working...",
    "source": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
    "origin": "https://cmput404f21t17.herokuapp.com/service/post/f6261ba6-ef90-40ef-a4a0-b731cd353140",
    "description": "",
    "content": "# IT'S WORKING!!!! :fireworks::fireworks::fireworks:",
    "contentType": "text/markdown",
    "categories": "",
    "commentCount": 1,
    "likeCount": 1,
    "comments": null,
    "publishedOn": "2021-12-02T23:30:02.472289Z",
    "visibility": "public",
    "unlisted": false
}
```

## 2. Authors

### 2.1 Get list of all Authors

URL: `connect/public/author/` or `authors/`

Method: GET

Sample Response:

```json
{
    "type": "authors",
    "items": [
        {
            "id": "da7c6766-da04-4830-8574-32e04afe0961",
            "url": "https://cmput404f21t17.herokuapp.com/service/author/da7c6766-da04-4830-8574-32e04afe0961",
            "host": "https://cmput404f21t17.herokuapp.com/",
            "displayName": "ywu",
            "github": "https://github.com/wuyifanevana",
            "type": "author"
        }
    ]
}
```

## 3.  Comments

URL: `post/{POST_ID}/comments/`

Path Parameters:

* POST_ID: Id of a post (e.g. `f6261ba6-ef90-40ef-a4a0-b731cd353140`)

### 3.1 Get Comments of a Post

Method: GET

Sample Response:

```json
[
    {
        "commentId": "957e5c61-4c76-4132-85ad-f53bda1cf80f",
        "authorId": {
            "id": "0fbc1b88-2d7c-44a4-83b9-ef5b1198f692",
            "url": "https://cmput404f21t17.herokuapp.com/service/author/0fbc1b88-2d7c-44a4-83b9-ef5b1198f692",
            "host": "https://cmput404f21t17.herokuapp.com/",
            "displayName": "hxj",
            "github": "https://github.com/xingjiehe",
            "profilePic": null,
            "if_foreign": false,
            "user": 4
        },
        "publishedOn": "2021-12-03T21:33:45.686888Z",
        "contentType": "text/plain",
        "text": "test",
        "postId": "b7e8333a-c47e-4777-aaef-0b6333f3d471"
    }
]
```

Response Status Code:

* 404: No comment for this post
* 200: Comments

### 3.2 Add a Comment to a Post

Method: POST

Sample Request Body:

```json
{
    "author": {
        "type": "Author",
        "id": "https://project-api-404.herokuapp.com/api/author/20d63709-f5c",
        "displayName": "Helensss",
        "host": "https://project-api-404.herokuapp.com/api/",
        "url": "https://project-api-404.herokuapp.com/api/author/20d63709-f5c",
        "github": "",
        "profileImage": ""
    },
    "text": "Comment from project!"
}
```

Sample Response:

```text
b3c1b12f-58f4-4dd2-9cb4-467cbf03cd7f
```

This is id of the new comment.

## 4. Likes

### 4.1 Add a Like to a Post

URL: `post/{POST_ID}/like/`

Method: POST

Path Parameters:

* POST_ID:  Id of a post (e.g. `f6261ba6-ef90-40ef-a4a0-b731cd353140`)

Sample Request Body:

```json
{
    "author": {
        "type": "Author",
        "id": "https://project-api-404.herokuapp.com/api/author/20d63709-f5ce-43c7-87c1-c3c39ebd3910",
        "displayName": "Helen",
        "host": "https://project-api-404.herokuapp.com/api/",
        "url": "https://project-api-404.herokuapp.com/api/author/20d63709-f5ce-43c7-87c1-c3c39ebd3910",
        "github": "",
        "profileImage": ""
    }
}
```

Sample Response:

1. Success

```json
{
    "succ": true,  // succeed or not
    "count": 4  // current count of likes
}
```

2. Already liked

```json
{
    "succ": false
}
```

## 5. Followers

### 5.1 Get Follower list of an Author

URL: `author/{AUTHOR_ID}/followers`

Method: GET

Path Parameters:

* AUTHOR_ID: uuid of an author

Sample Response:

```json
{
    "type": "followers",
    "data": []
}
```
