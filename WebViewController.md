# <center> WebViewController </center>

## navigationController interactive pop gesture with WebViewController go back

#### how and when use the pop gesture with WebViewController

    //if anyone h5 use a webViewController presenting,we should custom the gesture.delegate
    //else we should not do this.because the effect is very bad.
    //so blow code just placehold.
    
    //discussion: if we custom the gesture.delegate,when anyone webviewcontroller disappeared
    //               we must set the gesture.delegate=nil.if so others can use pop gesture recognizer.
    //    if(self.navigationController){
    //
    //        self.navigationController.interactivePopGestureRecognizer.delegate=self;
    //    }