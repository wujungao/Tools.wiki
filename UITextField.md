## how to perfct limit UITextField input text length

### code below
    -(void)limitLength{
        //add noti
        [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(textFieldDidChange:) name:UITextFieldTextDidChangeNotification object:nil];
    }

    -(void)removeLimitLength{
        //remove noti
        [[NSNotificationCenter defaultCenter] removeObserver:self name:UITextFieldTextDidChangeNotification object:nil];
    }

    -(void)textFieldDidChange:(NSNotification *)noti{
    
        NSLog(@"textFieldDidChange...");
        UITextField *tf=noti.object;
        if(tf &&
           [tf isKindOfClass:[UITextField class]]){
            
            UITextRange *tr=sender.markedTextRange;
    
           if(!tr || tr==nil ||
              (tr && [tr isKindOfClass:[UITextRange class]] &&
              [tr isEmpty])){
            
                 //the NSString+CateString.h method
                 NSString *text=[NSString stringByTrimmingBothEndWhiteSpace:tf.text];
                 if(text.length>10){
                    tf.text=[tf.text substringToIndex:10];
                 }
            }
        }
    }

### solution 2

#### code below
    
     [textfield addTarget:self action:@selector(inputTextChanged:) forControlEvents:UIControlEventEditingChanged];

    #pragma mark -
     -(void)inputTextChanged:(UITextField *)sender{
    
         UITextRange *tr=sender.markedTextRange;
    
         if(!tr || tr==nil ||
            (tr && [tr isKindOfClass:[UITextRange class]] &&
            [tr isEmpty])){
             //do something...
         }
     }