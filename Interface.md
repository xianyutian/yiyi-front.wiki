Welcome to the yiyi-front wiki!

**说明**
```
1. 为了统一,GET方法我也写了requestBody,前端直接把参数拼在url后面
2. 所有的response都必须有一个status状态码,200代表请求成功,请求失败的状态码从201开始,具体哪个代表什么后端怎么方便怎么来
```

***
## 登陆

**/user/login**

> method:post

> requestBody:

```
{
  "username": "tension",
  "password": "123456"
}
```

> response:
```
{
  "uid": "12345678",
  "status": "200",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

***
## 注册

**/user/register**

> requestBody:
```
{
  "username": "tension",
  "password": "123456"
}
```

> response:
```
{
  "uid": "12345678",
  "status": "200",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

***
## 搜索商品

**/search**

> requestBody:
```
{
  "keyword": "西装"
}
```

> response:
```
{
  "itemList": [
    {
      "itemName": "礼服A-01",
      " price": 150,
      "url": "../assert/img/xxx.png",
      "description": "男款均码,适合较为庄重的场合",
      "inventory": 6
    },
    {
      "itemName (copy)": "礼服B-01",
      " price (copy)": 120,
      "url (copy)": "../assert/img/xxx.png",
      "description (copy)": "女款均码,适合较为庄重的场合",
      "inventory (copy)": 10
    },
    {
      "itemName (copy)": "汉服B-02",
      " price (copy)": 80,
      "url (copy)": "../assert/img/xxx.png",
      "description (copy)": "女款均码,丝绸材质",
      "inventory (copy)": 6
    }
  ],
  "status": 200
}
```

***
