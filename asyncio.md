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

## 1.1协程意义
在一个线程中如果遇到IO等待时间，线程不会傻傻等，利用空闲的时候再去干点其他事。
<img width="848" height="768" alt="image" src="https://github.com/user-attachments/assets/f036f5a3-9c3b-40c4-99ae-fa16740efae6" />

<img width="796" height="884" alt="image" src="https://github.com/user-attachments/assets/7aa9c1f8-9e76-4e87-82f5-6f841deaba61" />

## 1.2异步编程
### 1.2.1 事件循环
理解为一个死循环，去检测并执行某些代码
<img width="797" height="486" alt="image" src="https://github.com/user-attachments/assets/62484330-c945-4c59-aae4-7523b0745626" />

### 1.2.2 快速上手
协程函数，定义函数时候，async def 函数名
协程对象，执行 协程函数() 得到的协程对象
```
import asyncio

# 定义一个协程函数
async def fun():
    print("hell0 world")


result = fun()  # 注意：协程函数创建的协程对象，函数内部代码不会执行。 当成一个任务


# 执行代码是在事件循环中执行
# 如果像哟啊运行协程函数内部代码，必须要将协程对象交给事件循环处理
# loop = asyncio.get_event_loop()
# loop.run_until_complete(result)

asyncio.run(result)  # python3.7后这样写，就是封装了loop = asyncio.get_event_loop()  loop.run_until_complete(result)
                    

```

### 1.2.2 await关键字
await + 可等待的对象（协程对象， Future， Task对象 -> io等待）
示例1：
```
import asyncio

async def func():
    print("hello world")
    response = await asyncio.sleep(1)
    print("结束", response)

asyncio.run(func())
```
示例2：
```
async def others():
    print("start")
    await asyncio.sleep(2)
    print("end")
    return "返回值"

async def func():
    print("执行协程函数内部代码")
    # 遇到I0操作挂起当前协程(任务)，等I0操作完成之后再继续往下执行。当前协程挂起时，事件循环可以去执行其他协程(任务)。
    response = await others()
    print("IO请求结束，结果为：", response)


asyncio.run(func())
```
示例3：
```
async def others():
    print("start")
    await asyncio.sleep(2)
    print("end")
    return "返回值"

async def func():
    print("执行协程函数内部代码")
    # 遇到I0操作挂起当前协程(任务)，等I0操作完成之后再继续往下执行。当前协程挂起时，事件循环可以去执行其他协程(任务)。
    response1 = await others()
    print("IO请求结束，结果为：", response1)

    response2 = await others()
    print("IO请求结束，结果为：", response2)


asyncio.run(func())
```



