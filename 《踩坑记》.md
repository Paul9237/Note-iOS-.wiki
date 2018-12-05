1. 从 UINavigationController 中的page页跳转到其他界面的时候，在顶部的右上角会有一个黑影闪过，该会在两个界面切换的过程中出现，据说iOS 7以上会出现。

解决方式：自己继承一个UINavigationController 并在viewDidLoad 方法中对 view 的 backgroundColor 设置为 任意颜色(主要目的是遮住黑影，不能是透明色(clearColor))