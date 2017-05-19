Welcome to the TheaterChainAggregation wiki!

# API Design

> * Version: 1
> * Status: **Unfinished**

## Common Rules

本API遵循RESTful的原则，有以下基本规则：

* 使用`GET`，`POST`，`PUT`和`DELETE`四种HTTP动词
* 使用HTTP标准状态码表达请求结果
* 使用JSON格式作为数据交换格式

## Common Settings

* Host: `localhost:5000/api/`(有待更新)

## Content

* [dddd](#ddd)

## Movie

### 获取今日上映电影列表

#### API

* URI: `/movie`

* Method: GET

* Response:

  ````json
  {
    "results": [
      {
        "movieId": 208054, 
        "movieName": "\u84dd\u7cbe\u7075\uff1a\u5931\u843d\u7684\u6751\u5e84", 
        "pic_url": "http://img5.mtime.cn/mt/2017/03/09/092409.50105858.jpg"
      }, 
      {
        "movieId": 215833, 
        "movieName": "\u8d85\u51e1\u6218\u961f", 
        "pic_url": "http://img5.mtime.cn/mt/2017/04/25/111538.60897966.jpg"
      }, 
      {
        "movieId": 241480, 
        "movieName": "\u6bd2\u3002\u8beb", 
        "pic_url": "http://img5.mtime.cn/mt/2017/04/24/133049.69960821.jpg"
      }
    ]
  }
  ````

  注：

  > \u6bd2这类均为utf-8编码的字符，对应于电影的中文名字信息等。

### 获取指定movie信息

#### API

* URI: `/movie/movie_id`

* Method: GET

* Response:

  ````json
  {
    "result": {
      "actors": "\u66fc\u8fea\u00b7\u5e15\u5ef7\u91d1 Mandy Patinkin,\u96f7\u6069\u00b7\u5a01\u5c14\u68ee Rainn Wilson,\u9edb\u7c73\u00b7\u6d1b\u74e6\u6258 Demi Lovato,\u4e39\u5c3c\u00b7\u666e\u8fea Danny Pudi", 
      "also_known_as": "\u84dd\u7cbe\u70753", 
      "country": "\u7f8e\u56fd", 
      "directors": "\u51ef\u5229\u00b7\u963f\u65af\u535a\u745e", 
      "film_locations": "\u7f8e\u56fd", 
      "genres": "\u52a8\u753b", 
      "language": "\u82f1\u8bed", 
      "movieId": 208054, 
      "plot_simple": "\u806a\u806a\u3001\u7b28\u7b28\u548c\u5065\u5065\u5c06\u548c\u84dd\u59b9\u59b9\u4e00\u8d77\uff0c\u51fa\u53d1\u524d\u53bb\u5bfb\u627e\u4f20\u8bf4\u4e2d\u201c\u5931\u843d\u7684\u84dd\u7cbe\u7075\u6751\u5e84\u201d\uff0c\u800c\u683c\u683c\u5deb\u4e5f\u5728\u5bfb\u627e\u8fd9\u5ea7\u6751\u5e84\u3002\u53e6\u5916\uff0c\u5065\u5065\u8fd8\u5c06\u4f1a\u548c\u84dd\u59b9\u59b9\u6709\u4e00\u6bb5\u7f57\u66fc\u53f2\u3002", 
      "poster": "http://img5.mtime.cn/mt/2017/03/09/092409.50105858.jpg", 
      "rating": "-1", 
      "rating_count": "4", 
      "release_date": "20170407", 
      "runtime": null, 
      "title": "\u84dd\u7cbe\u7075\uff1a\u5931\u843d\u7684\u6751\u5e84", 
      "type": null, 
      "writers": "\u51ef\u5229\u00b7\u67ef\u514b\u5e15\u7279\u91cc\u514b,\u514b\u91cc\u65af\u00b7\u4f2f\u5947,...", 
      "year": "2017"
    }
  }
  ````

### 获取指定电影的上映电影院信息

#### API

- URI: `/movie/movie_id/cinema`

- Method: GET

- Response:

  ````json
  {
    "result": [
      {
        "address": "\u5317\u4eac\u8def312\u53f7\u9752\u5e74\u6587\u5316\u5bab\u4e8c\u697c\uff08\u665a\u4e0a22\u70b9\u540e\u8bf7\u7531\u9752\u5bab\u5357\u95e8\u5165\uff09", 
        "cinemaId": 465, 
        "cinemaName": "\u534e\u5f71\u9752\u5bab\u7535\u5f71\u57ce", 
        "latitude": 23.13047, 
        "longitude": 113.2754
      }, 
      {
        "address": "\u5e7f\u5dde\u5e02\u767d\u4e91\u65b0\u57ce\u673a\u573a\u8def\u4e91\u9704\u8def\u4e94\u53f7\u505c\u673a\u576a\u8d2d\u7269\u5e7f\u573a3\u697c", 
        "cinemaId": 466, 
        "cinemaName": "\u6a59\u5929\u5609\u79be\u5f71\u57ce\u5e7f\u5dde\u767d\u4e91\u5e97", 
        "latitude": 23.18819, 
        "longitude": 113.2718
      }, 
      {
        "address": "\u5e7f\u5dde\u5e02\u5929\u6cb3\u533a\u73e0\u6c5f\u65b0\u57ce\u82b1\u57ce\u5e7f\u573a\u82b1\u57ce\u6c47\u8d1f\u4e00\u5c421130\u94fa\uff08\u82b1\u57ce\u5e7f\u573a\u5165\u53e3\u9760\u8fd1\u9ec4\u57d4\u5927\u9053\uff09", 
        "cinemaId": 467, 
        "cinemaName": "\u5e7f\u5ddeUA\u82b1\u57ce\u6c47\u5f71\u57ce", 
        "latitude": 23.12729, 
        "longitude": 113.3312
      }, 
      {
        "address": "\u5e7f\u5dde\u5e02\u767d\u4e91\u533a\u897f\u69ce\u8def99\u53f7\u9a90\u5229\u5e7f\u573a\u4e94\u697c", 
        "cinemaId": 468, 
        "cinemaName": "\u5e7f\u5dde\u4fdd\u5229\u56fd\u9645\u5f71\u57ce\uff08\u540c\u5fb7\u5e97\uff09", 
        "latitude": 23.16151, 
        "longitude": 113.2414
      }, 
      {
        "address": "\u5e7f\u5dde\u5e02\u589e\u57ce\u5e02\u8354\u57ce\u8857\u5e9c\u4f51\u8def98\u53f7\u4e1c\u6c47\u57ce4\u697c", 
        "cinemaId": 469, 
        "cinemaName": "\u5927\u5730\u6570\u5b57\u5f71\u9662--\u5e7f\u5dde\u589e\u57ce\u4e1c\u6c47\u57ce", 
        "latitude": 23.28988, 
        "longitude": 113.8249
      }
    ]
  }
  ````

## Cinema

### 获取所有支持影院的信息

#### API

- URI: `/cinema`

- Method: GET

- Response:

  ````json
  {
    "results": [
      {
        "address": "\u5317\u4eac\u8def312\u53f7\u9752\u5e74\u6587\u5316\u5bab\u4e8c\u697c\uff08\u665a\u4e0a22\u70b9\u540e\u8bf7\u7531\u9752\u5bab\u5357\u95e8\u5165\uff09", 
        "cinemaName": "\u534e\u5f71\u9752\u5bab\u7535\u5f71\u57ce", 
        "cityName": "\u5e7f\u5dde", 
        "id": 465, 
        "latitude": 23.13047, 
        "longitude": 113.2754, 
        "telephone": "020-83322688", 
        "trafficRoutes": "\u516c\u4ea4\u8def\u7ebf\uff1a\u4e58\u575024 182 42 7 59 180 183 190 1 219 227 236 3 541 544 59 66\u8def\u516c\u4ea4\u8f66\uff0c\n          \u5230\u4e2d\u5c715\u8def/\u5317\u4eac\u8def\u7ad9\u4e0b\u8f66\u6b65\u884c\u81f3\u9752\u5bab\u7535\u5f71\u57ce\u3002\n\u5730\u94c1\u7ebf\u8def\uff1a\u4e00\u53f7\u7ebf\u516c\u56ed\u524d\u7ad9\u6240\u6709\u6b65\u884c\u81f3\u4e2d\u5c71\u4e94\u8def/\u5317\u4eac\u8def\u51fa\u53e3,\u6b65\u884c\u81f3\u9752\u5bab\u7535\u5f71\u57ce\u3002"
      }, 
      {
        "address": "\u5e7f\u5dde\u5e02\u767d\u4e91\u65b0\u57ce\u673a\u573a\u8def\u4e91\u9704\u8def\u4e94\u53f7\u505c\u673a\u576a\u8d2d\u7269\u5e7f\u573a3\u697c", 
        "cinemaName": "\u6a59\u5929\u5609\u79be\u5f71\u57ce\u5e7f\u5dde\u767d\u4e91\u5e97", 
        "cityName": "\u5e7f\u5dde", 
        "id": 466, 
        "latitude": 23.18819, 
        "longitude": 113.2718, 
        "telephone": "020-36077789", 
        "trafficRoutes": "\u516c\u4ea4\u8f66\uff1a424\u8def\u4e91\u9704\u8857\u7ad9\n        199\u8def\u3001742\u8def\u4e91\u57ce\u897f\u8def\uff08\u4e91\u57ce\u5357\u56db\u8def\u53e3\uff09\u7ad9\n\u5730\u94c1\uff1a\u767d\u4e91\u516c\u56ed\u7ad9A\u51fa\u53e3"
      }
    ]
  }
  ````

### 获取指定影院的所有电影排期

#### API

- URI: `/cinema/:cinema_id`

- Method: GET

- Response:

  ````json
  {
    "result": {
      "cinema_info": {
        "address": "\u5317\u4eac\u8def312\u53f7\u9752\u5e74\u6587\u5316\u5bab\u4e8c\u697c\uff08\u665a\u4e0a22\u70b9\u540e\u8bf7\u7531\u9752\u5bab\u5357\u95e8\u5165\uff09", 
        "city": "\u5e7f\u5dde", 
        "id": 465, 
        "name": "\u534e\u5f71\u9752\u5bab\u7535\u5f71\u57ce", 
        "telephone": "020-83322688"
      }, 
      "lists": [
        {
          "broadcast": [
            {
              "broadcastId": 1, 
              "hall": "1\u53f7\u53854K\u5168\u666f\u58f0", 
              "price": "48", 
              "time": "09:40"
            }, 
            {
              "broadcastId": 2, 
              "hall": "9\u53f7\u5385", 
              "price": "43", 
              "time": "11:20"
            }
          ], 
          "movieId": 208054, 
          "movieName": "\u84dd\u7cbe\u7075\uff1a\u5931\u843d\u7684\u6751\u5e84", 
          "pic_url": "http://img5.mtime.cn/mt/2017/03/09/092409.50105858.jpg"
        }, 
        {
          "broadcast": [
            {
              "broadcastId": 3, 
              "hall": "1\u53f7\u53854K\u5168\u666f\u58f0", 
              "price": "48", 
              "time": "11:30"
            }, 
            {
              "broadcastId": 4, 
              "hall": "7\u53f7\u5385", 
              "price": "43", 
              "time": "13:40"
            }, 
            {
              "broadcastId": 5, 
              "hall": "7\u53f7\u5385", 
              "price": "43", 
              "time": "23:30"
            }
          ], 
          "movieId": 215833, 
          "movieName": "\u8d85\u51e1\u6218\u961f", 
          "pic_url": "http://img5.mtime.cn/mt/2017/04/25/111538.60897966.jpg"
        }
      ]
    }
  }
  ````

## Broadcast

### 获取指定场次的座位信息

#### API

- URI: `/broadcast/:broadcast_id`

- Method: GET

- Response:

  ````json
  {
    "result": [
      {
        "broadcastId": 1, 
        "col": 1, 
        "row": 1
      }, 
      {
        "broadcastId": 1, 
        "col": 1, 
        "row": 2
      }
    ]
  }
  ````

  注：

  > 仅返回已被锁座的座位信息。


### 锁定指定场次的指定座位

#### API

* URI: `/broadcast/:broadcast_id`

* Method: POST

* Request body:

  ````json
  {
    "row": 2,
    "col": 3
  }
  ````

* Response body:

  * 如果没有传入json或json为空

    ````json
    {
      "result": "no seat info"
    }
    ````

  * 如果座位已经被锁了

    ````json
    {
      "result": "seat has been lock"
    }
    ````

  * 成功

    ````json
    {
      "result": "success"
    }
    ````

### 删除指定场次的座位

#### API

* URI: `/broadcast/:broadcast_id`

* Method: DELETE

* Request body:

  ````json
  {
    "row": 2,
    "col": 3
  }
  ````

* Response body:

  * 如果没有传入json或json为空

    ````json
    {
      "result": "no seat info"
    }
    ````

  * 如果座位并没有被锁

    返回404

  - 成功

    ````json
    {
      "result": "success"
    }
    ````

    ​

