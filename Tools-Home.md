# Welcome to the Tools wiki!

## NetworkInterfaceManager
* NetworkInterfaceManager class for get ethernet interface ip and other info
* getEn0InterfaceIpV4IpAddress method,get the interface ethernet 0 ipaddress of ipv4.

## ConvertDataTool
1. +(NSData *)formatTCPData:(NSData *)rawData
    
    format data for tcp transfer

2. +(uint16_t)readFormattedDataHead:(NSData *)formattedData
    
    read formatted data head,which is the whole formated data length.