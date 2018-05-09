Welcome to the ZYPageControll wiki!
//数组里面是图片的名称

    NSArray *imageNames = @[@"1",@"2",@"3",@"4"];

    ZYScrollView *scrollView = [[ZYScrollView alloc] initWithFrame:self.view.bounds];

    [scrollView createImageViewWithImages:imageNames];

    //下面是偏好设置 

   // scrollView.preferenceSetting.bacgrudColor = [UIColor redColor];

   // scrollView.preferenceSetting.selectBacgrudColor = [UIColor orangeColor];

    scrollView.myBlock = ^(BOOL goMainController) {

        //跳转主页

        NSLog(@"点击了");

    };

    [self.view addSubview:scrollView];




@interface ZYPreferenceSetting : NSObject

/**
 小白点大小 默认是15.0
 */

@property (nonatomic,assign) CGFloat size;

/**
 小白点是否显示数字,默认显示数字  设置数字颜色只有在YES情况下才有效果
 */

@property (nonatomic,assign) BOOL displayNumber;

/**
 小白点外观颜色 默认为黑色
 */

@property (nonatomic,strong) UIColor *bacgrudColor;

/**
 小白点数字颜色 默认为白色
 */

@property (nonatomic,strong) UIColor *numberColor;

/**
 小白点选中的颜色 默认为灰色
 */

@property (nonatomic,strong) UIColor *selectBacgrudColor;

/**
 小白点选中的数字颜色 默认为黑色
 */

@property (nonatomic,strong) UIColor *selectNumberBacgrudColor;

/**
 小白点数字文字大小,默认为10.0
 */

@property (nonatomic,assign) CGFloat numberFont;

/**
 小白点是否圆形 默认是圆的
 */

@property (nonatomic,assign) BOOL isCircular;
