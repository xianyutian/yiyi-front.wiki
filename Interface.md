Welcome to the yiyi-front wiki!

## 说明

1. 为了统一,GET方法我也写了requestBody,前端直接把参数拼在url后面,如/search?keyword=xxx
2. 没有requestHead的方法说明该功能不需要登陆也能使用
3. 所有的response都必须有一个status状态码,200代表请求成功,请求失败的状态码从201开始,具体哪个代表什么后端怎么方便怎么来,目前已经确定的状态:
```
200: 请求成功
999: 后端错误，操作失败
1000: 密码错误
1001: 用户名不存在
1002: 请求参数错误
1003: 未携带token，没有权限
1004: token校验失败
1005: 用户名重复
202: 添加重复的物品到收藏夹
203：归还商品失败，归还逾期，需要交费
204：插入异常（一般不会出现）
205：用户订单为空
206：删除异常（比如要删除的东西不存在，一般不会出现）
```


***
## 登陆

**/auth/token**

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
  "code": 200,
  "msg": 请求成功,
  "data":{
       "uid": "12345678",
       "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  }
}
uid建议前端存起来，比如使用vuex或者原生sessionStorge等，后面一些请求需要使用uid而不是username
```

***
## 注册

**/users/register**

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
  "code": 200,
  "msg": 请求成功
}
```

***
## 搜索商品

**/items/search**

> requestBody:
```
{
  "keyword": "西装"
}
```

> response:
```
{
  "code": 200,
  "msg": 请求成功,
  "data": [
    {
      "itemId": "礼服A-01",
      "itemName": "礼服夏季2022新款",
      "classify": "A-1",
      "price": 150,
      "url": "../assert/img/xxx.png",
      "description": "男款均码,适合较为庄重的场合",
      "inventory": 6
    },
    {
      "itemId": "汉服A-01",
      "itemName": "中国风汉服",
      "classify": "A-1",  // 所属的类别
      "price": 125,
      "description": "中国风白菜春夏新款日常，齐胸襦裙套装",
      "url": "../assert/img/xxx.png",
      "inventory": 1000 
    }
  ]
}
```

***
## 检查用户名是否存在

**/users/check/{username}**

> method:get

> response:

> success:
```
{
  "code": 200,
  "msg": 请求成功(指用户名不重复)
}
```
> fail
```
{
  "code": 1005,
  "msg": 用户名已存在
}
```

***

## 查看个人中心

**/users/{uid}**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> response:
```
{
  "code":200,
  "msg": 请求成功,
  "data": {
       "uid": xxx,
       "username": xxx,
       "password": xxx,
       "address": xxx,
       "status": xxx,
       "favoritesId": xxx
   }
}
```
***
## 修改个人信息

**/users/update**

> method: put

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "uid": "",
  "username": "xxx",
  "password": "",
  "address": "xxx",
  "status": "",
  "favoritesId":"xxx"
}
```
> response:

> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code": 999,
  "msg": 后端错误，操作失败
}
```

***

## 点击收藏夹(显示已经收藏的商品)

**/users/favourite/{uid}**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> response:
```
{
  "code":200,
  "msg": 请求成功,
  "data": [
    {
      "itemId": "汉服A-01",
      "itemName": "中国风汉服",
      "classify": "A-1",  // 所属的类别
      "price": 125,
      "description": "中国风白菜春夏新款日常，齐胸襦裙套装",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 256
    },
    {
      "itemId": "礼服A-01",
      "itemName": "伴娘礼服夏季2022新款",
      "classify": "A-1",  // 所属的类别
      "price": "250",
      "description": "2022最新款，超仙，高级小众",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 256 
    }
  ]
}
```
***

## 获得所有商品大类

**/items/categories**

> method: get

> response:
```
{
    "code": 200,
    "msg": "请求成功, 后端已处理",
    "data": [
        {
            "classify": "1-1",
            "description": "T-shirt"
        },
        {
            "classify": "2-1",
            "description": "裙子"
        },
        {
            "classify": "2-2",
            "description": "女士衬衫"
        },
        {
            "classify": "2-3",
            "description": "女士长裤"
        },
        {
            "classify": "2-4",
            "description": "女士短裤"
        },
        {
            "classify": "3-1",
            "description": "男士长裤"
        },
        {
            "classify": "3-2",
            "description": "男士短裤"
        },
        {
            "classify": "3-3",
            "description": "男士衬衫"
        },
        {
            "classify": "A-1",
            "description": "礼服"
        },
        {
            "classify": "A-2",
            "description": "西装"
        },
        {
            "classify": "C-1",
            "description": "外套"
        },
        {
            "classify": "C-2",
            "description": "卫衣"
        },
        {
            "classify": "C-3",
            "description": "套装"
        },
        {
            "classify": "D-1",
            "description": "羽绒服"
        },
        {
            "classify": "D-2",
            "description": "毛衣"
        },
        {
            "classify": "D-3",
            "description": "针织衫"
        },
        {
            "classify": "Q-1",
            "description": "风衣"
        },
        {
            "classify": "Q-2",
            "description": "毛呢大衣"
        },
        {
            "classify": "Q-3",
            "description": "夹克"
        },
        {
            "classify": "X-1",
            "description": "防晒衣"
        },
        {
            "classify": "X-2",
            "description": "短袖"
        },
        {
            "classify": "X-3",
            "description": "短裤"
        }
    ]
}
```

***


## 分类索引(一个大类下面有很多商品)

**/items/{classify}**

> method: get

> response:
```
{
  "code":200,
  "msg": 请求成功,
  "data": [
    {
      "itemId": "礼服A-01",
      "itemName": "伴娘礼服夏季2022新款",
      "classify": "A-1",  // 所属的类别
      "price": 250,
      "description": "2022最新款，超仙，高级小众",
      "url": "../assert/img/xxx.png",
      "inventory": 1000  
    },
    {
      "itemId": "汉服A-01",
      "itemName": "中国风汉服",
      "classify": "A-1",  // 所属的类别
      "price": 125,
      "description": "中国风白菜春夏新款日常，齐胸襦裙套装",
      "url": "../assert/img/xxx.png",
      "inventory": 1000 
    },
    {
      "itemId": "汉服B-02",
      "itemName": "花神记汉元素齐胸汉服",
      "price": 80,
      "url": "../assert/img/xxx.png",
      "description": "原创汉元素飘逸仙女群",
      "inventory": 6
    }
  ]
}
```
***

## 获得单个商品的信息

**/items/item/{itemId}**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
  ps: 这个token可以不带，依然可以请求商品信息；携带了token说明已经登录，后端会记录用户浏览行为信息；若没有携带则不会记录浏览行为信息
}
```
> response:
```
{
  "code": 200,
  "msg": 请求成功,
  "data": {
        "itemId": xxx,
        "classify": xxx,
        "itemName": xxx,
        "price": xxx,
        "description": xxx,
        "url": xxx,
        "inventory": xxx,
        "sales": xxx
   }
}
```
***

## 获取销量排行前十的热销商品

**/items/hotItems**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> response:
```
{
  "code":200,
  "msg": 请求成功,
  "data": [
    {
      "itemId": "汉服A-01",
      "itemName": "中国风汉服",
      "classify": "A-1",  // 所属的类别
      "price": 125,
      "description": "中国风白菜春夏新款日常，齐胸襦裙套装",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 256   
    },
    {
      "itemId": "礼服A-01",
      "itemName": "伴娘礼服夏季2022新款",
      "classify": "A-1",  // 所属的类别
      "price": "250",
      "description": "2022最新款，超仙，高级小众",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 250 
    },
    ......
  ]
}
```

***

## 获得推荐给用户的商品

**/items/user/{uid}**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

> response:
```
{
    "code": 200,
    "msg": "请求成功, 后端已处理",
    "data": [
        {
            "itemId": "2-17",
            "classify": "2-4",
            "itemName": "牛仔短裤女士",
            "price": 52.0,
            "url": "https://gd1.alicdn.com/imgextra/i4/1043923750/O1CN01L00kIf1dZXzw830IR_!!1043923750.jpg_400x400.jpg",
            "inventory": 1000,
            "sales": 109
        },
        {
            "itemId": "3-4",
            "classify": "3-2",
            "itemName": "篮球短裤男士",
            "price": 88.0,
            "url": "https://img.alicdn.com/imgextra/https://img.alicdn.com/imgextra/i1/3293576715/O1CN01WvqTSN1zTWLPpgF9i_!!3293576715.jpg_430x430q90.jpg",
            "inventory": 1000,
            "sales": 146
        },
        {
            "itemId": "3-1",
            "classify": "3-1",
            "itemName": "花花公子冰丝裤",
            "price": 100.0,
            "url": "https://img.alicdn.com/imgextra/https://img.alicdn.com/imgextra/i4/2057500938/O1CN01pJKr3m1IneGdbesg4_!!2057500938.jpg_430x430q90.jpg",
            "inventory": 1000,
            "sales": 152
        },
        {
            "itemId": "4-2",
            "classify": "C-2",
            "itemName": "春季美式卫衣",
            "price": 148.0,
            "url": "https://gd3.alicdn.com/imgextra/i3/550707339/O1CN01bGIlFg245JURzP3FS_!!550707339.jpg_400x400.jpg",
            "inventory": 1000,
            "sales": 15
        },
        {
            "itemId": "2-18",
            "classify": "2-4",
            "itemName": "休闲短裤女士",
            "price": 55.0,
            "url": "https://gd4.alicdn.com/imgextra/i4/793128737/O1CN01HCSvFw2EPbBDu9xNn_!!793128737.jpg_400x400.jpg",
            "inventory": 1000,
            "sales": 151
        },
        {
            "itemId": "4-11",
            "classify": "D-2",
            "itemName": "冬季毛衣",
            "price": 216.0,
            "url": "https://gd4.alicdn.com/imgextra/i1/2211915704732/O1CN01pS0i8B1kpIt2S3PqR_!!2211915704732.jpg_400x400.jpg",
            "inventory": 1000,
            "sales": 166
        },
        {
            "itemId": "3-6",
            "classify": "3-2",
            "itemName": "华夫格七分裤男士",
            "price": 68.0,
            "url": "https://img.alicdn.com/imgextra/i2/2206683941668/O1CN01ugqTD91OBzNy3KqYF_!!2206683941668.jpg_430x430q90.jpg",
            "inventory": 1000,
            "sales": 225
        }
    ]
}
```

***

## 点击收藏(将某商品加入到收藏夹)

**/users/favourite**

> method: post

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody

```
{
  "uid": "12345678",
  "itemId": "汉服A-01"
}
```
> response:
>
> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```

***

## 取消收藏商品

**/users/favourite**

> method: delete
>
> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:

```
{
    "uid": "12345678",
    "itemId": "汉服A-01"
}
```
> response:

> success:

```
{
    "code": 200,
    "msg": 请求成功
}
```
> fail:

```
{
    "code":999,
    "msg": 后端错误，操作失败
}
```
***
## 查看历史浏览足迹

**/users/history/{uid}**

>method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> response:
```
{
  "code":200,
  "msg": 请求成功,
  "data": [
    {
      "itemId": "汉服A-01",
      "itemName": "中国风汉服",
      "classify": "A-1",  // 所属的类别
      "price": 125,
      "description": "中国风白菜春夏新款日常，齐胸襦裙套装",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 256,
      "timestamp": "2022-07-05 02:55:02"   
    },
    {
      "itemId": "礼服A-01",
      "itemName": "伴娘礼服夏季2022新款",
      "classify": "A-1",  // 所属的类别
      "price": "250",
      "description": "2022最新款，超仙，高级小众",
      "url": "../assert/img/xxx.png",
      "inventory": 1000,
      "sales": 256,
      "timestamp": "2022-07-05 02:55:00" 
    }
  ]
}
```

***
## 租赁商品(直接下单)

**/business/order**

> method: post
>
> requestHead:
```
{
  "Authorization: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

> requestBody:
```
{
        "uid": "12345678",
        "order":{
            "timestamp": "2022-06-30 14:17",
            "address": "湖南省长沙市岳麓区中南大学南五舍",
            "itemList": [
              {
                "itemId": "礼服B-01",
                "days": 28,       // 租赁了多少天
                "num": 1          // 租了多少件
              },
              {
                "itemId": "汉服B-02",
                "days": 7,
                "num": 1
              }
            ]
        }
     }
   ]
}
```

> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功
}
```

> fail:

```
{
    "code":999,
    "msg": 后端错误，操作失败
}
```

## 归还商品 (需要后台管理手动确认收到归还商品)

**/business/order/return**

> method: post
>
> requestHead:

```
{
    "Authorization":
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

> requestBody:

```
{
        "uid": "123456",
        "itemId": "礼服B-01"
}
```

> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功
}
```

> fail:

```
{
    "code": 203
    "msg":归还商品失败，归还逾期，需要交费
}
```

## 商品添加购物车
**/business/cart/{itemId}**

> method: post

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:

```
{
  "num": "1",
  "days": "10"
}
```
> response:
>
> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```
*****

## 修改购物车信息
**/business/cart/**

> method: put

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "itemId": "1-1",
  "num":1
  "days":10
}
```
> response:
>
> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```
*****

## 取消购物车商品
**/business/cart/{itemId}**

> method: delete

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> response:
>
> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```
*****

## 获取用户购物车
**/business/cart/**

> method: get

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> responseBody:
>
> success:
```
{
  "code": 200,
  "msg": 请求成功
  "data":[
    { 
      "uid":123456
      "itemId":1-1
      "timestamp":2022-07-01 20:00:00
      "price":1
      "num":1
      "days":10
    }
  ]
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```
*****

## 购物车下单
**/business/cart/order**

> method: post

> requestHead:
```
{
  "Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
        "uid":123456
        "timestamp": "2022-06-30 14:17",
        "address": "湖南省长沙市岳麓区中南大学南五舍",
        "itemList": [
          {
             "itemId": "礼服B-01",
             "days": 28,       // 租赁了多少天
             "num": 1          // 租了多少件
          },
          {
             "itemId": "汉服B-02",
             "days": 7,
             "num": 1
          }
        ]
}
```
> responseBody:
> success:
```
{
  "code": 200,
  "msg": 请求成功
}
```
> fail
```
{
  "code":999,
  "msg": 后端错误,操作失败
}
```
*****


## 租赁支付
**/business/order/{orderId}/pay**
> method: post
>
> requestHead:
```
{
  "Authorization: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

> requestBody:
```
{
  "uid": "12345678",
  "orderId":123456
}
```

> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功
}
```

> fail:

```
{
    "code":999,
    "msg": 后端错误，操作失败
}
```


## 支付前更新订单信息

**/order/{orderId}**

> method: put
>
> requestHead:

```
{
    "Authorization":
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "uid": "12345678",
  "itemId":1-1,
  "address":湖南省,
  "num":1,
  "days":10
}
```
> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功,
}
```
> fail:
```
{
    "code":999,
    "msg": 后端错误,操作失败
}
```

## 取消订单

**/order/{orderId}**

> method: delete
>
> requestHead:

```
{
    "Authorization":
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
> requestBody:
```
{
  "uid": "12345678",
  "orderId":123
}
```
> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功,
}
```
> fail:
```
{
    "code":999,
    "msg": 后端错误,操作失败
}
```

## 查看用户所有订单

**/order**

> method: get
>
> requestHead:

```
{
    "Authorization":
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```

> responseBody:
>
> success:

```
{
    "code": 200,
    "msg": 请求成功,
    "data": [
        {
          "orderId": "1001",    // varchar类型，不是int
          "status": "done",     // 表示订单各商品全部都完成，这里status的取值和含义由后端自己定
          "uid": "12345678",   // 这一项可有可无，如果是把order对象直接丢进来的话会有这项
          "address": "湖南省长沙市岳麓区中南大学南五舍",
          "timestamp": "2022-06-30 15:01",   // 下单时间
          "itemList":[
            {
               "item":[
                {
                   "itemId": "礼服A-01",
                   "itemName": "伴娘礼服夏季2022新款",
                   "classify": "A-1",  // 所属的类别
                   "price": 250,
                   "description": "2022最新款，超仙，高级小众",
                   "url": "../assert/img/xxx.png",
                   "inventory": 1000   //可有可无
                 },
                 "status": "done",
                 "days": 28,
                 "num": 1
                },    // 一个租赁商品相关信息
                {
                   "itemId": "礼服A-01",
                   "itemName": "伴娘礼服夏季2022新款",
                   "classify": "A-1",  // 所属的类别
                   "price": 250,
                   "description": "2022最新款，超仙，高级小众",
                   "url": "../assert/img/xxx.png",
                   "inventory": 1000   //可有可无
                 },
                 "status": "done",
                 "days": 28,
                 "num": 1
                },    // 一个租赁商品相关信息
                {...}
              ]
            ]
        }
    ]
}
```
> fail:
```
{
    "code":205,
    "msg": 用户订单为空
}
```



