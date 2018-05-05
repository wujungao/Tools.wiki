## relation codes

#### about built streamed http request body
    1. [self setReadStream:[NSMakeCollectable(CFReadStreamCreateForStreamedHTTPRequest(kCFAllocatorDefault, request,   (CFReadStreamRef)[self postBodyReadStream])) autorelease]];

    2. CFReadStreamCreateForStreamedHTTPRequest();

#### about stream property setting
    3. - (BOOL)setProperty:(id)property forKey:(NSStreamPropertyKey)key;
    4. NSStreamFileCurrentOffsetKey
       --Value is an NSNumber object containing the current absolute offset of the stream.

#### combine above method and class,we can implementation upload and breakpoint resume file function.