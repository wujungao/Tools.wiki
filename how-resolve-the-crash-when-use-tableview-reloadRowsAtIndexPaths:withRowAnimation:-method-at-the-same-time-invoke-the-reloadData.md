## the error info

    UITableView _endCellAnimationsWithContext: 
    attempt to delete row 3 from section 0 which only contains 3 rows before the update

## the solution

    1. we must know that refresh data theory.it crash becausese the two refresh method have conflict in datasource.
       the reloadRowsAtIndexPaths:withRowAnimation: and reloadData method exute is concurrent.
       so the datasource becomes different before and after.

    2. so, we can use a serial queue for all similar refresh method invoking.
       code like below:
       
       `serialQueue=dispatch_queue_create(RefreshTableViewQueueName.UTF8String , NULL);`
       `dispatch_async(self.serialQueue, ^{

              dispatch_async(dispatch_get_main_queue(), ^{
                  
                   //tableview refresh mothod invoking...
              });
        });`