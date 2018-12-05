1. TableView 默认距离顶部有预留一定距离，该距离是状态栏的高度，一般是64个单位。

解决方式： 在viewDidLoad中添加以下语句： self.automaticallyAdjustsScrollViewInsets = NO;