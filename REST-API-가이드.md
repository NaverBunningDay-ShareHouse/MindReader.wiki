## domain url 상위 length 갯수 가져오는 api
- url : 49.50.166.165:8000/list
- method : GET
- parameter : length(int) -default 30
- return : 
```
[ 
   { 
      "views":12,
      "_id":"5e460a9a022474fb3a580de4",
      "domainURL":"https://naver.com",
      "__v":0
   },
   { 
      "views":6,
      "_id":"5e46208d1568a912671d3c32",
      "domainURL":"https://github.com",
      "__v":0
   },
   { 
      "views":3,
      "_id":"5e46208d1568a912671d3c33",
      "domainURL":"https://facebook.com",
      "__v":0
   },
   { 
      "views":2,
      "_id":"5e46208d1568a912671d3c30",
      "domainURL":"https://daum.net",
      "__v":0
   },
   { 
      "views":0,
      "_id":"5e46208d1568a912671d3c31",
      "domainURL":"https://google.co.kr",
      "__v":0
   }
]
```

## domain url 추가하거나 update 하는 api
- url : 49.50.166.165:8000/domain
- method : POST
- body : domainUrl : String 

```
(ex:{
	"domainUrl" : "https://www.instagram.com/"
    })
```

- return : 

```
{
    "n": 1,
    "nModified": 1,
    "ok": 1
}
```