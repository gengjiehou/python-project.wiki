# 1.协程
协程不是计算机提供，程序员人为创造。
协程(Coroutine)，也可以被称为微线程，是一种用户态内的上下文切换技术。简而言之，其实就是通过一个线程实现代码块相互切换执行。例如:



asyncio 在python3.4之后
async & await关键字（python3.5之后）

```
import asyncio

async def fun1():
    print(1)
    await asyncio.sleep(1)
    print(2)

async def fun2():
    print(3)
    await asyncio.sleep(1)
    print(4)

tasks = [
    asyncio.ensure_future(fun1()),
    asyncio.ensure_future(fun2())
]

loop = asyncio.get_event_loop()
loop.run_until_complete(asyncio.wait(tasks))
```