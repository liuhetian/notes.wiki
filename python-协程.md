# python 协程

python 协程

## 并发
让两个任务并发：
``` python
import asyncio
from loguru import logger

async def say_after(a):
    foo = await asyncio.sleep(1, result='bar')
    logger.debug(a)
```


## 并发

### 重要-create_task
[create_task](https://docs.python.org/3/library/asyncio-task.html#asyncio.create_task)





