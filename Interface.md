Welcome to the yiyi-front wiki!

## 说明

1. 为了统一,GET方法我也写了requestBody,前端直接把参数拼在url后面,如/search?keyword=xxx
2. 没有requestHead的方法说明该功能不需要登陆也能使用
3. 所有的response都必须有一个status状态码,200代表请求成功,请求失败的状态码从201开始,具体哪个代表什么后端怎么方便怎么来,目前已经确定的状态:
```
200: 请求成功
201: 用户名重复
202: 添加重复的物品到收藏夹
203：归还商品失败，归还逾期，需要交费
204：插入异常（一般不会出现）
205：用户订单为空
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
      " rice": 150,
      "url": "../assert/img/xxx.png",
      "description": "男款均码,适合较为庄重的场合",
      "inventory": 6
    },
    {
      "itemName": "礼服B-01",
      " price": 120,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,适合较为庄重的场合",
      "inventory": 10
    },
    {
      "itemName (copy)": "汉服B-02",
      "price": 80,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,丝绸材质",
      "inventory": 6
    }
  ],
  "status": 200
}
```

***
## 检查用户名是否存在

**/usre/check**

> method:get

> requestBody:
```
{
  "username": "tension"
}
```

> response:

> success:
```
{
  "status": 200
}
```
> fail
```
{
  "status": 201
}
```

***

## 查看个人中心

**/user**

> method: get

> requestHead:
```
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "uid": "1234567"
}
```
> response:
```
{
  "username": "tension",
  "password": "123456",
  "address": "xxx",
  "status:: 200
}
```

***

## 点击收藏夹(显示已经收藏的商品)

**/user/favourite**

> method: get

> requestHead:
```
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "uid": "12345678"
}
uid可能是null
```
> response:
```
{
  "itemList": [
    {
      "itemName": "礼服A-01",
      " rice": 150,
      "url": "../assert/img/xxx.png",
      "description": "男款均码,适合较为庄重的场合",
      "inventory": 6
    },
    {
      "itemName": "礼服B-01",
      " price": 120,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,适合较为庄重的场合",
      "inventory": 10
    },
    {
      "itemName (copy)": "汉服B-02",
      "price": 80,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,丝绸材质",
      "inventory": 6
    }
  ],
  "status": 200
}
```

***


## 分类索引(一个大类下面有很多商品)

**/classifies/classify**

> method: get

> requestBody:
```
{
  "classify": "西装"
}
```
> response:
```
{
  "itemList": [
    {
      "itemName": "礼服A-01",
      " rice": 150,
      "url": "../assert/img/xxx.png",
      "description": "男款均码,适合较为庄重的场合",
      "inventory": 6
    },
    {
      "itemName": "礼服B-01",
      " price": 120,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,适合较为庄重的场合",
      "inventory": 10
    },
    {
      "itemName (copy)": "汉服B-02",
      "price": 80,
      "url": "../assert/img/xxx.png",
      "description": "女款均码,丝绸材质",
      "inventory": 6
    }
  ],
  "status": 200
}
```

***

## 点击收藏(将某商品加入到收藏夹)

**/user/favourite**

> method: post

> requestHead:
```
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody

```
{
  "uid": "12345678",
  "itemId": "1234567890"
}
```
> response:
> success:
```
{
  "status": 200
}
```
> fail
```
{
  "status": 202
}
```

***

