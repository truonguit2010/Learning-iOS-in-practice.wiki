# What is a Delegate? 

* An object that acts on events 
* Generally named “ClassXYZDelegate” 
* Allows objects to manipulate one-another without the need for inheritance 
* Used by most Cocoa Touch classes 
* Should be implemented using formal protocols 
* Think of them as “callbacks”, most of which are optional.

**Delegate Use:**

* A delegate is called after tapping a line in a UITableView, or tapping a button in a UIAlertView. 
* Telling the application to switch to a different tab view. 
* Responding to an application interruption. 
* Running an operation that may block the application until complete (with a “Please wait” box)

**Delegate Pros:**

* Function declarations must be strictly deﬁned, or they will not be performed 
* Delegate functions are almost always guaranteed to ﬁre when the selector is called 
* Delegates can be reused as often as the programmer sees ﬁt, from several classes 
* Often used in conjunction with modal operations, so they’re easier to debug 
* Can be called asynchronously. 

**Delegate Cons:**

* If a delegate method is not deﬁned properly, it will not be performed, or it may crash the app if called blindly.
* If a delegate method signature changes, it has to be changed in all classes that call it. 
* Because most functions are called synchronously, they can tie up the app if expensive operations are performed.

**How I’ve used Delegates?**

* Controlled application ﬂow by switching tab views at the application top-level. 
* Swapped views when the application changes from portrait to landscape mode. 
* Initialized the application by copying a read- only database into a read/write directory. 
* Preloaded data from a remote web call on application first load. 
* The list goes on.

# What is a Notiﬁcation? 

* A queued message with a payload 
* Sent application-wide, not to a speciﬁc class 
* Posted “Immediately”, asynchronously, or when convenient to the OS 
* A single queued message can be received and processed by multiple observers 
* Can be sent with no registered observers, and your application won’t crash!

**Notes:** Don’t forget to deregister! If you don’t de-register the observer, the class will receive multiple copies of the notiﬁcation.
```
- (void)dealloc { 
[super dealloc]; 
[[NSNotificationCenter defaultCenter] removeObserver:self name:@”MY_SELECTOR_1” object:nil]; 
} 
```

**Example Notiﬁcations:**

* Sending an application-wide status change or refresh message 
* Notifying the application when a network change occurs 
* When network data or a packet is received and needs to be processed asynchronously 
* Sending a message to more than one listener at a time

**Notiﬁcation Pros:**

* “Fire and Forget” 
* A single notiﬁcation can be processed by multiple listeners 
* Notiﬁcations can be posted to the queue with different “posting styles” or priorities 
* Notiﬁcations can be coalesced so they can be sent in pairs or alphabetically 
* Almost always used asynchronously.

**Notiﬁcation Cons:**

* If you don’t de-register a handler, you could process a notiﬁcation message multiple times. (Typically, de-registration is done in the dealloc member function.) 
* Sending asynchronous notiﬁcations can be hard to debug, like threads. 
* The order in which notiﬁcations are received by registered listeners is not guaranteed.

**Reference links:**

1. [nsnotificationcenter-vs-appdelegate - Kenji Hollis]http://www.slideshare.net/360conferences/nsnotificationcenter-vs-appdelegate