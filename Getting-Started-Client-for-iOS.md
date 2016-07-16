**Get started**

* Import the Switchboard source into your Xcode project.

![Import the SwitchBoard library](https://github.com/KeepSafe/Switchboard/raw/master/doc/images/ios-import-wiki.jpg)

* If you don't have the following open-source libraries included in your project, import them as well. They are included in the Switchboard sample app, or at the following GitHub repositories:

- OpenUDID: https://github.com/ylechelle/OpenUDID/

- JSON-Framework: https://github.com/stig/json-framework


**Initialize the code**

* First add the Switchboard header

```objc
#import "Switchboard.h"
```

* Add the following code to AppDelegate#application:didFinishLaunchingWithOptions:. Change the URLs to point to your server.
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{

    [Switchboard beginWithServerURL:@"http://switchboard.herokuapp.com/SwitchboardURLs.php" 
                         andMainURL:@"http://switchboard.herokuapp.com/SwitchboardDriver.php" 
                           andDebug:TRUE];
        
    [Switchboard updateServerURLs];
    
    [Switchboard downloadConfiguration];
    
    ... 

    [self.window makeKeyAndVisible];
    return YES;
}
```


**Add your tests (Example)**

* Make sure you include the Switchboard header everywhere you utilize the library.

```objc
#import "Switchboard.h"
```

* An example experiment:
```objc
if([Switchboard isInExperiment:@"homeScreenMessage"]) {
	
	NSLog(@"isInExperiment homeScreen");
	
	if([Switchboard hasExperimentValues:@"homeScreenMessage"]) {
		
		NSLog(@"has values");
		
		NSDictionary *values = [Switchboard getExperimentValueFromJSON:@"homeScreenMessage"];
		
		messageText.text = [values objectForKey:@"message"];
		messageTitle.text = [values objectForKey:@"messageTitle"];
		
		NSLog(@"Got values:");
		NSLog(@"Message: %@", messageText.text);
		NSLog(@"MessageTitle: %@", messageTitle.text);
		
	}
	
}
```
