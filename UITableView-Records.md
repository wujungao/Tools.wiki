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

    2. now,
   