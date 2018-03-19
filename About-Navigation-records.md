## for the this effect

![navigation gesture back](https://github.com/wujungao/Tools/blob/master/%E6%89%8B%E5%8A%BF%E8%BF%94%E5%9B%9E%E9%A1%B6%E9%83%A8navigationBar%E6%95%88%E6%9E%9C.gif)

in push viewController,do as follow:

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