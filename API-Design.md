## ER Design
https://wiki.illinois.edu/wiki/display/CS411AASP20/DB+Mismanagement+System+-+ER+Design?preview=/717338961/719063636/Untitled%20Diagram%20(4).png

<img src="https://wiki.illinois.edu/wiki/download/attachments/717338961/Untitled%20Diagram%20(4).png?version=1&modificationDate=1584777248000"/>

## Endpoints
### Articles

***

`GET /articles/?<query string>`//I want to limit the search field to be 'articleName' only.(only support precise searching since our project is not a search engine. Its main functionality is to explore the relationship between articles and researchers)

Response: `Article Query Object`

***

`POST /articles`

Request Body: partial `Article Object`//no id, because id is auto increasing in the database

Response: String//'OK' if successfully added; otherwise, 'Fail, Try later'

***

`GET /articles/<articleName>`//replace researcherId with articleName. I think in practice, people tend to search by name

Response: `Article Object`

***

`PUT /articles/<articleId>`

Request Body: partial `Article Object`//no authors,if you want to update authors, must delete and add. and no id in this object.

Response: String//'OK' if successfully added; otherwise, 'Fail, Try later'


***

`DELETE /articles/<articleId>`

Response: String//'OK' if successfully added; otherwise, 'Fail, Try later'

***

### Researchrs

***

`GET /researchers/?<query string>`//researcher searching. I want to limit the search field to be 'name' only.

Response: `Researcher Query Object` 

***

`POST /researchers`

Request Body: partial `Researcher Object`//no id, because it's auto-increasing in database

Response: `Researcher Object`

***

`GET /researchers/<researcherName>`//replace researcherId with researcherName. I think in practice, people tend to search by name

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
//update Article Object according to database schema
### Article Object
```
{articleId: String unique,
title: String,
authors:[string],
publishYear: int,
url: String,
citations: int,//number of articles that cite this article
fieldID: String//FID,users can choose a id in frontend.(like scroll-down list)
}
````

### Researcher Object
```
{researcherId: String unique,
name: String,
picture_url: String,//url refering to their photo
institute: String
}
```
### Article Query Object
```
{authorInfo: [{name:string,otherHighlyCitedArticles:[string]}],
fieldInfo:[string] //list of highly cited articles in the same subject
}
```
### Researcher Query Object
```
{basicInfo: Researcher Object,
paperInfo:[string],//list of highly cited articles of this researcher
partnerInfo:[string]//list of name of highly related researchers
}
```