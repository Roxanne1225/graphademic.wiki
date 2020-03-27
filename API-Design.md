## ER Design
https://wiki.illinois.edu/wiki/display/CS411AASP20/DB+Mismanagement+System+-+ER+Design?preview=/717338961/719063636/Untitled%20Diagram%20(4).png

<img src="https://wiki.illinois.edu/wiki/download/attachments/717338961/Untitled%20Diagram%20(4).png?version=1&modificationDate=1584777248000"/>

## Endpoints
### Articles

***

`GET /articles?<query string>`

Response: `Article Object`

***

`POST /articles`

Request Body: partial `Article Object`

Response: `Article Object` 

***

`GET /articles/<articleId>`

Response: `Article Object`

***

`PUT /articles/<articleId>`

Request Body: partial `Article Object`

Response: `Article Object`

***

`DELETE /articles/<articleId>`

Response: `Article Object`

***

### Researchrs

***

`GET /researchers?<query string>`

Response: `Researcher Object` 

***

`POST /researchers`

Request Body: partial `Researcher Object`

Response: `Researcher Object`

***

`GET /researchers/<researcherId>`

Response: `Researcher Object`

***

`PUT /researchers/<researcherId>`

Request Object: partial `Researcher Object`

Response: `Researcher Object`

***

`DELETE /researchers/<researcherId>`

Response: `Researcher Object`

***

## Objects

### Article Object
```
{
   articleId: String unique,
   title: String,
   citations: [String],
   url: String,
   publishYear: int
}
````

### Researcher Object
```
{
   researcherId: String unique,
   name: String,
   institute: String
}
```
