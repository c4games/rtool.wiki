## 如何使用MLogger输出log

+ [如何使用MLogger输出log](#如何使用MLogger输出log)
    + [使用MLogger的目的](#使用MLogger的目的)
    + [使用MLogger](#使用MLogger)

**文档负责人：李旭**

**版本记录**

|    日期    |  版本 |     说明     | 作者 |
|:----------:|:-----:|:------------:|:----:|
| 2020-02-12 | 0.1 | 文档初始版本 | 李旭 |

#### 使用MLogger的目的
* rtool是命令行工具，因此运行时的log信息对于使用者来说很重要，使用彩色log输出可以让使用者对于运行过程更加一目了然，不必进行搜索即可发现运行错误
* 一般来说rtool中的工具都有多种使用情景，例如本地dev，线上无增量，线上增量三种情景。同时资源处理需要保证能够在Mac，windows和ubuntu上正确运行且行为一致。因此需要log输出满足所有使用情景，输出内容一致
* MLogger提供了进度条功能，在一些耗时的循环操作上可以使用进度条提示使用者以增强体验
* **为什么不应使用print** 项目中混用print和logging会造成log输出的顺序混乱。上位程序在调用rtool执行某些操作的时候往往会通过rtool的输出来判断命令执行情况，在开发阶段使用的print往往难以完全清除，可能会造成上位程序对于命令执行状态的误判。另外使用print输出的信息是没有log等级管理的，对于复杂系统来说会造成混乱
* **为什么不应单独使用logging** MLogger本身使用logging实现的。logging将log的实际行为交给使用者控制，如果rtool内不同工具的开发者使用各自的logging配置，造成rtool内各种工具的log输出格式不相同，会使得rtool整体的维护成本上升。
* **目前MLogger仅支持python3**

#### 使用MLogger
+ 获取MLogger对象

```python
import rtool.utils as utils

# logger = utils.getLogger(__name__)
logger = utils.getLogger("ModuleName")

```

其中ModuleName是默认加在每条log输出前的信息，可以使用__name__来输出当前模块信息，然而有的时候__name__并不是执行的代码所属的模块，因此建议这里填写一些对于功能更有意义的信息    
logger对象不是单例对象，如果需要单例，可以在模块内使用全局对象或使用base/Singleton创建单例对象

+ 设置全局的log输出等级

```python
import rtool.utils as utils
utils.setLoggerLevel('DEBUG')

```

log的等级与logging库一致，从低到高依次是DEBUG，INFO，WARNING，ERROR，CRITICAL，对应下表

|Log等级|解释|
|:--:|:--:|
|DEBUG|在开发阶段的调试信息，上线后可不输出的信息，蓝色|
|INFO |默认的log等级，一般性的输出信息，与终端默认颜色一致|
|WARNING|需要警告使用者的信息，一般用于处理异常信息，黄色|
|ERROR|报错信息，一般在输出该信息后需终止程序运行并进行错误处理，红色|
|CRITICAL|极其严重的错误或需要强烈提示使用者的信息，红底白字|

设置全局log输出等级后所有使用MLogger的log都会受到影响，一般用于线上系统稳定后关闭DEBUG信息输出使用

+ 设置单一logger的log输出等级

```python
logger.setLevel("DEBUG")
```

+ 输出log信息

```python
logger.debug("The only good bug is a dead bug")
logger.info("It's in the wind")
logger.warning("Huston we have a problem")
logger.error("You shall not pass")
logger.critical("意大利炮")
```

+ 使用进度条功能

```python

import time
import rtool.utils as utils
logger = utils.getLogger("TestProgressBar")
test = range(42)
# logger.bar.max = len(test)
logger.setMax(len(test))
for t in test:
    time.sleep(.05) # 模拟一些操作
    logger.next()
logger.finish()

# 如果之后需要用相同的logger执行其他循环输出进度条
# 需要调用logger.reset()将进度归零
# 然后重新设置logger.bar.max

```

注意在结束处需要调用logger.finish()以处理换行

+ 其他功能
关于MLogger的详细用法可以参考utils/MLogger.py中的main 方法中的使用示例