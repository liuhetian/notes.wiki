# Python 分布式锁

分布式锁主要用于在分布式系统中保证多个进程或多个节点在同一时间内只有一个能够访问某个资源或执行某个任务，从而避免数据的不一致性和资源的冲突。其作用在于实现跨进程、跨系统的同步机制。

需求由来其实非常简单，就是我有一个fastapi接口服务，会启动多个进程，每隔一个小时同步一次配置表到本地sqlite数据库，这时我需要一个分布式锁避免每个进程都进行更新操作，所以需要分布式锁。

## 方法1 redis

#### 实现原理

redis设置key的时候，可以设置下面几个参数

- ex - 过期时间（秒）
- nx - 如果设置为True，则只有name不存在时，当前set操作才执行

自己来基本无法实现这种功能或者成本特别高，难以保证操作原子性。

核心代码就是利用这两个参数参数，其中nx参数使得其他想获取锁的进程或者线程返回False，ex参数使得一定时间后自动释放锁

```python
r.set('key', 'value', ex=5, nx=True)
```

```python
import redis
pool = redis.ConnectionPool(host='localhost', port=6379, decode_responses=True)
r = redis.Redis(host='localhost', port=6379, decode_responses=True)  

def main():
    if not r.set('key', 'value', ex=5, nx=True):  # 尝试获取锁
        # 代表已经存在key，所以直接结束任务
        return
    # do_some_thing
    # 业务代码
```

## 方法2 本地假redis

如果项目很小，不希望引入redis，可以用一些本地的假redis

#### [diskcache](https://github.com/grantjenks/python-diskcache)(2k stars)

Diskcache 是一个Python库，它提供了一个简单的磁盘和文件缓存。它的速度非常接近内存缓存，比如memcached，但它提供的是持久化存储。

```python
from diskcache import Cache
cache = Cache()  # 线程安全、进程安全的客户端
cache.close()

# 也可以用with
with Cache(cache.directory) as reference:
    reference.set('key', 'value')
```

分布式锁的方式

这个库有点怪，一样有set方法，其他功能也和redis看起来很兼容，但是这个setnx却不一样，不叫set，而是叫add

``` python
cache.add('test', 123, expire=5)
```

测试安全性，手动运行两个脚本，看两个进程是否可能一起获得锁

```python
from diskcache import Cache
import time
cache = Cache('lock')  # 连接同一个文件
res = 0
```

```python
# a.py
%%time
for _ in range(100000):
    if cache.add('test', 123):
        cache.add('a在里面', 1)
        res += 1
        t = cache.get('b在里面')
        if t:
            print('b也在里面？！')
        cache.delete('a在里面')   
        cache.delete('test')    
    else:
        time.sleep(0.05)
        
# b.py
%%time
for _ in range(100000):
    if cache.add('test', 123):
        cache.add('b在里面', 1)
        res += 1
        t = cache.get('a在里面')
        if t:
            print('a也在里面？！')
        cache.delete('b在里面')   
        cache.delete('test')    
    else:
        time.sleep(0.05)
```

测试下来确实没有print过，证明官网没有骗人，这个库确实做到了进程安全

#### 其他假redis
测试下来其他类似的假redis只有储存key-value的功能，并不能作为分布式锁

##### ~~[sqlitedict](https://github.com/piskvorky/sqlitedict)(1.1k stars)~~

和diskcache一样，也是以sqlite为基础实现，但似乎实现不了分布式锁 

```python
from sqlitedict import SqliteDict
db = SqliteDict("example.sqlite", autocommit=True)  # 性能低一点
db["1"] = {"name": "first item"}
db.commit()  # 如果不自动保存就手动保存
db["4"] = {"name": "yet another item"}
db.close()
```

##### ~~[fakeredis](https://github.com/cunla/fakeredis-py)(1k stars)~~

只是测试开发的玩具，对于分布式锁场景没啥用



## 方法3 文件锁

但是这些文件锁的方式对于定时自动解除可能还是有点欠缺

#### 原生使用方法

```python
import fcntl

file = open('file.txt', 'w')
fcntl.flock(file, fcntl.LOCK_EX | fcntl.LOCK_NB)
```

#### [filelock](https://github.com/tox-dev/filelock)(600 stars)

```python
from filelock import Timeout, FileLock

lock = FileLock("high_ground.txt.lock")
with lock:
    with open("high_ground.txt", "a") as f:
        f.write("You were the chosen one.")
```

#### 其他文件锁

效果和filelock库差不多

[fasteners](https://github.com/harlowja/fasteners)(200 stars)

[Portalocker](https://github.com/wolph/portalocker)(200 stars)



