## for the this effect

![navigation gesture back](https://github.com/wujungao/Tools/blob/master/%E6%89%8B%E5%8A%BF%E8%BF%94%E5%9B%9E%E9%A1%B6%E9%83%A8navigationBar%E6%95%88%E6%9E%9C.gif)

in pushing viewController,do as follow:
    
    //in pushing controller,the below method is not necessary.
    -(void)viewWillAppear:(BOOL)animated{

        [super viewWillAppear:animated];
        [self.navigationController setNavigationBarHidden:YES animated:YES];
    }

in pushed viewcontroller,do as follow:
    
     -(void)viewWillAppear:(BOOL)animated{

        [super viewWillAppear:animated];
        [self.navigationController setNavigationBarHidden:NO animated:YES];
    }


## How to remove backBarbuttonItem title.

    when we push some viewcontroller which have not config navigationbackitem.The default backItem will be displayed.
    some time,the default backItem is enough for us when we change its title and imageColor.

    here is how to change backItem title and backImage arrow color.
    1. background：viewControllerA push viewControllerB.
    2. befor push B,we must in A config the B,like as follow:
       [self.navigationItem setBackBarButtonItem:[[UIBarButtonItem alloc] initWithTitle:@"" style:self.navigationItem.backBarButtonItem.style target:nil action:nil]];
       now,after B pushed,the default backBarButtonItem.title is empty.
    3. in B,we must config like as follow:
       self.navigationController.navigationBar.tintColor=[UIColor whiteColor];

       //the below code is config bar backgroud later ios 7.0
       self.navigationController.navigationBar.barTintColor=[UIColor blackColor];

## about viewcontroller hidden BottomBar when pushed.
    
    archive good effect，we should do as follow：
    1. befor push the would ViewController,we must config the viewcontroller.hidesBottomBarWhenPushed=YES.
    2. and then,push the viewcontroller.

## how to modify(change) navigationBar background color and bar(item) text color

#### to do as follows:

    1. chang the background color:
       set: navigationBar.barTintColor property
       this property descript in apple document"The tint color to apply to the navigation bar background.
       This color is made translucent by default unless you set the translucent property to NO."

    2. chang the text color:
       set: navigationBar.tintColor
       below content is coming from apple document.
       "The behavior of tintColor for bars has changed on iOS 7.0. 
        It no longer affects the bar's background and behaves as described for the tintColor property added to UIView.
       To tint the bar's background, please use -barTintColor."

## how to hidden some page back button item

#### code below:

    self.navigationItem.leftBarButtonItem=nil;
    self.navigationItem.leftBarButtonItems=nil;
    [self.navigationItem setHidesBackButton:YES];

    1. we must set leftBarButtonItem=nil and leftBarButtonItems=nil

## how to enable navigationController.interactivePopGestureRecongnizer 

#### code below:
    
     Protocol：UIGestureRecognizerDelegate
     self.navigationController.interactivePopGestureRecognizer.delegate=self;

     - (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer      shouldRecognizeSimultaneouslyWithGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer
     {
         return YES;
     }

     - (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldBeRequiredToFailByGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer
     {
         return [gestureRecognizer isKindOfClass:UIScreenEdgePanGestureRecognizer.class];
     }