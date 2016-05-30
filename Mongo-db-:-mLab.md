###Database-as-a-Service for MongoDB
Detail : https://mlab.com/

- 500mb free를 제공.
- nosql db 연습용으로 사용하기 좋다.

-사용방법
1) Create a database : Provision MongoDB on-demand on AWS, Azure, or Google
  - add collection
  - add document : json 형식으로 입력한다 
e.g. {"title":"영화보기", "end":false}
    (별도의 스키마 필요없이 해당 형식으로 넣으면 생성된다.}
 
    입력한 document를 조회하면 아래와 같이 보여진다. 
e.g. {
    "_id": {
        "$oid": "57494ceee206416060eb4d4f"
    },
    "title": "영화보기",
    "end": false
}

2) Paste its connection URI : Copy and paste the connection string into your code.
 - 데이터를 접근할 수 있는 api를 활성화 한다. user > API Key > click "Enable Data API access" 
 - API Reference 보고 적용한다. . (http://docs.mlab.com/data-api/)

3) Build the future : Focus on your product instead of operations.

 **) sing in 의 경우 username이 login id가 된다.. (user: "agnes")
