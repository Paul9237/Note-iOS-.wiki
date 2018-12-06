用于iOS集成第三方项目的工具

# 使用方式

### 核心步骤：

1. ```sudo gem install cocoapods```
2. ```pod setup```
3. Terminal cd 进入项目的根目录
4. ```pod init``` 该步骤完成后根目录会生成一个Podfile文件，该文件是引用的配置文件(类似gradle中的build.gradle)
5. ```pod search Masonry``` 查找第三方库，Masonry 是一个第三方的库的名字，用于约束布局，在结果列表中找到自己想要的库，然后复制 “pod 'Masonry', '~> 1.1.0'”类似字样的引用文本。
6. 编辑 Podfile 文件(vim 或者 其他文本编辑工具皆可)，将步骤5中的引用文本添入 target do 中
7. ```pod install``` 集成三方库等待完成
8. install 之后，关闭Xcode、AppCode等一切占用项目文件的工程，然后进入项目根目录，从新生成的.xcodeworkspace文件打开项目。
最后能在项目里面看到多一个Pods项目，并且在 /Pods/Pods/ 下存在之前选择的第三方库 就算成功了

### 其他：
<font color=red>切记！！步骤8的重启一定要做，否则项目容易乱</font>

```pod update``` 更新/移除配置，可以在修改完 Podfile 之后使用

如果遇到 gem 相关的问题，可以查找其他有关 gem 的文章，这里不做说明