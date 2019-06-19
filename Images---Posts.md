# Images / Posts
These routes allow you to access and modify posts.

# Get image
Returns an [Image](https://github.com/MoptopX/Nekovault/wiki/Structures) matching the given ID.
```
GET /images/{id}
```
**Ratelimit:** 5/10s

**Possible responses:**
```
200 OK
Content-Type: application/json

{
	"image": Image
}
```
# Get random images
Returns the requested number of random [Images](https://github.com/MoptopX/Nekovault/wiki/Structures).

Query parameters:

|Name | Value | Default | Required| 
|--|--|--|--|
| Nsfw| Boolean | undefined | false |
| count|number 1-100 |1 | false|
```
GET /random/image
```
**Ratelimit:** 5/10s

**Possible responses:**
```
200 OK
Content-Type: application/json

{
	"images": [Image]
}
```
# Search images
Search for [Images](https://github.com/MoptopX/Nekovault/wiki/Structures).

Body fields:

| Name          | Value                 | Default  | Required |
|---------------|-----------------------|----------|----------|
| id            | String                |          | false    |
| nsfw          | Boolean               |          | false    |
| uploader      | String | Object       |          | false    |
| artist        | String                |          | false    |
| tags          | Array<String>         |          | false    |
| sort          | String*               | "newest" | false    |
| posted_before | Number (milliseconds) |          | false    |
| posted_after  | Number (milliseconds) |          | false    |
| skip          | Number 0-2500         | 0        | false    |
| limit         | Number 0-2500         | 20       | false    |

*Sort methods: newest, likes, oldest, relevance
```
POST /images/search
Content-Type: application/json

{ ... }
```
**Ratelimit:** 5/10s

**Possible responses:**
```
200 OK
Content-Type: application/json

{
	"images": [Image]
}
```
# Upload image
Creates a new Pending [Image](https://github.com/MoptopX/Nekovault/wiki/Structures).

Form fields:

| Name   | Value         | Required |
|--------|---------------|----------|
| image  | File          | true     |
| nsfw   | Boolean       | true     |
| artist | String        | true     |
| tags   | Array<String> | true     |

*Image can be up to 3 MB and must be a png or jpg/jpeg file 
*Artist can be up to 60 characters long 
*Tags can be up to 50 characters long and there can be up to 120 tags
```
POST /images
Authorization: <token>
Content-Type: multipart/form-data
```
**Ratelimit:** 2/10s

**Possible responses:**
```
200 OK
Content-Type: application/json

{
	"image": PendingImage,
	"image_url": "https://nekovault.moe/image/{image.id}.jpg",
	"post_url": "https://nekovault.moe/post/{image.id}"
}
```
```
400 Bad Request
Content-Type: application/json

{
	"message": "..." // Explanation for rejection
}
```
```
403 Forbidden
Content-Type: application/json

{
	"message": "You must have a verified account to post images"
}
```
```
409 Conflict
Content-Type: application/json

{
	"message": "Image already uploaded",
	"id": Image.id
}
```