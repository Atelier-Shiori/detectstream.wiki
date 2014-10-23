# Objective C
`NSTask *task;`

`task = [[NSTask alloc] init];`

`[task setLaunchPath: @"/usr/bin/streamdetection"];`
 
`NSPipe *pipe;`

`pipe = [NSPipe pipe];`

`[task setStandardOutput: pipe];`
 


`NSFileHandle *file;`

`file = [pipe fileHandleForReading];`

`[task launch];`

`NSData *data;`

`data = [file readDataToEndOfFile];` 

### To use the data

`NSError* error;`

`NSDictionary* json = [NSJSONSerialization `
        `JSONObjectWithData:data`
        `options:kNilOptions `
        `error:&error];`

`NSArray * a = [json objectForKey@"result"];`


`NSDictionary * d = [a objectAtIndex:0];`

`NSString * title = [d objectForKey@"title"];`

`NSNumber * episode = [d objectForKey@"episode"];`

`NSNumber * season = [d objectForKey@"season"];`

`NSString * site = [d objectForKey@"site"];`

`NSLog(@"%@ - %d - %d - %@, title, [episode intValue], [season intValue], site);`
 