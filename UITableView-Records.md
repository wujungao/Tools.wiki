## how to set uitableviewcell width == full screen width when we custom cell using xib

#### to do as follows:

    1. sub uitableviewcell.
    2. overwrite the method:
       -(void)setFrame:(CGRect)frame{
            frame.size.width=MainScreenWidth;
            [super setFrame:frame];
       }
       
       the MainScreenWidth is a macro: #define MainScreenWidth ([UIScreen mainScreen].bounds.size.width)

## how to set uitableviewcell separatorview width == full screen width

#### to do as follows:

    1. in table's datasource or delegate methods,config cell.separatorInset property
    2. cell.separatorInset=UIEdgeInsetsZero

## how to display last cell separatorview when show a footerview in last

#### to do as follows:

    1. assume here two section in designer's map.
       the two section show some cell.
       the last cell below is a view which show some message.

    2. oh,now.we can increase another section which let it be the last section.
       and then,others footer height==0,the last section footer height == some CGFloat value.

    3. code as follow:

       tableView.tableFooterView= "the bottom view which show some message".
       
       -(CGFloat)tableView:(UITableView *)tableView heightForFooterInSection:(NSInteger)section{
            CGFloat h=0;
            if(section=="the last section number"){
                 h=BottomViewH;
             }
             return h;
         }

    4. now,the last cell separator view will be display like others.

## how to remove empty uitableview separator view when tableview style is plain.

#### to do as follow:

    1. set tableview.tableFooterView=[UIView new];
    2. then,the all separator view will disappeared.

## how to remove speciall cell separator view.

#### to do as follow:

    1. set cell property:cell.separatorInset=UIEdgeInsetsMake(0,0,0,10000.0);
    2. 10000.0,means the separator view will be out of screen.

#### further reading

    1. as show on top,the UIEdgeInsets is a struct.
       {top,left,bottom,right}
    2. the top value, means the content distance from top.the others is equal to top.
       but, in this example,the apple document introduction:
       "Only the left and right inset values are respected; the top and bottom inset values are ignored."
       it means the top and bottom values are ignored.so, we can set left or right to get the effect.

    3. but,in fact.when we set letf value,the all content include label will be remove to more left instance.
       and if we set right value,just effects the separator view.....
       so,if we want to get the effect,just set the right value.
   