# Objective C
```objective-c
NSTask *task;

task = [[NSTask alloc] init];

[task setLaunchPath: @"/usr/bin/detectstream"];
 
NSPipe *pipe;

pipe = [NSPipe pipe];

[task setStandardOutput: pipe];
 


NSFileHandle *file;

file = [pipe fileHandleForReading];

[task launch];

NSData *data;

data = [file readDataToEndOfFile]; 
```
### To use the data
```objective-c
NSError* error;

NSDictionary* json = [NSJSONSerialization 
        JSONObjectWithData:data
        options:kNilOptions 
        error:&error];
if ([jsonobjectForKey:@"result"]  == [NSNull null]){ 
        // Do nothing
}
else{
NSArray * a = [json objectForKey@"result"];


NSDictionary * d = [a objectAtIndex:0];

NSString * title = [d objectForKey@"title"];

NSNumber * episode = [d objectForKey@"episode"];

NSNumber * season = [d objectForKey@"season"];

NSString * site = [d objectForKey@"site"];

NSLog(@"%@ - %d - %d - %@", title, [episode intValue], [season intValue], site);
}
```
# Swift
```swift
// Launching detectstream
let task = NSTask()
task.launchPath = "/usr/bin/detectstream"

let pipe = NSPipe()
task.standardOutput = pipe
task.launch()

let data = pipe.fileHandleForReading.readDataToEndOfFile()
let jsonString: String = NSString(data: data, encoding: NSUTF8StringEncoding)!

//Reading the Data
var error: NSError? = nil;
var json : NSDictionary! = NSJSONSerialization.JSONObjectWithData(data, options:NSJSONReadingOptions.MutableContainers, error:&error) as? NSDictionary
if ((json.objectForKey("result")) is NSArray)  {
    var a : NSArray! = json.objectForKey("result") as NSArray
    var d : NSDictionary! = a.objectAtIndex(0) as NSDictionary
    var title : String = d.objectForKey("title") as NSString
    var episode : NSNumber = d.objectForKey("episode") as NSNumber
    var season : NSNumber = d.objectForKey("season") as NSNumber
    var site : String = d.objectForKey("site") as NSString
    
    
    var printstring : String = "title:" + title + " episode:" + episode.stringValue
    printstring = printstring + " season:" + season.stringValue + " site:" + site
    
    print(printstring)
}
else{
    // Do nothing
}
```