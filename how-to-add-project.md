## 如何新建一个处理项目

#### 全局配置

+ config.yaml 配置project_name项，指定项目的目录名称  
+ config.personal.yaml 或 config.xxx.yaml(xxx为project_name) 需要配置几个与框架相关的路径
	```
	input_root: 原始资源根目录
	rtool_root: rtool源代码所在目录
	output_root: 处理完成后资源存放的根目录
	cache_dir: 中间工作目录及缓存目录的根目录
	```

#### 添加项目目录

+ 在projects目录下，可以看到有一个demos目录，这是示例项目的项目目录，目录结构如下

```
.
├── __init__.py
├── cmd_extend.py  项目相关的命令行入口
├── extraCfg 在rtool的配置信息之外，想要在运行过程中添加的配置信息在这里添加，这种情况很罕见，一般不需要关心
│   ├── __init__.py
│   ├── extraCfg.py
│   ├── genDemoExtraCfg.py
│   └── genExtraConfigs.py
├── task.py 项目资源处理的任务抽象，负责实现资源处理前要做什么，资源处理过程中要做什么，资源处理结束后要做什么
└── taskplugin 资源处理工具插件的地址，插件由settings.yaml配置，可以阅读该配置文件的注释了解配置方法
    ├── CustomPluginDemo.py
    └── settings.yaml
```

+ 将这个目录复制一份到projects目录中，然后将新增目录的名字改成config.yaml中配置的project_name
+ 恭喜，你已经在rtool增添了新的项目目录，可以使用rtool的公共插件进行资源处理操作，如果需要定制项目的处理插件，请阅读[这篇文档]()