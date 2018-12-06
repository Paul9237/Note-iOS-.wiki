内容超出屏幕时，做滑动，作用和用法 与android中的ScrollView 大致一直，有的人说在AutoLayout的状态下不能滑动，经测试，这个说法应该是不正确的。

### 用法：
1. scrollView 可以和正常UIView一样包很多控件。
2. 确保contentSize是想要的大小，该参数直接关系到是否能进行滑动。

```
 [self.mScrollView setContentSize:CGSizeMake(375.0f, 1000.0f)];
    for (int i = 0; i < 10; ++i) {
        int pointX = i * 100;
        CGRect frame = CGRectMake(100, pointX, 175.0f, 20.0f);
        UILabel *label = [[UILabel alloc] initWithFrame:frame];
        [label.font fontWithSize:20];
        label.text = [NSString stringWithFormat:@"Point x = %d", pointX];
        [self.contentView addSubview:label];
    }
// width: 内容的宽度(一般屏幕宽度即可)
// height: 内容的高度
```
