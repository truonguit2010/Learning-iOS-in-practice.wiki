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

**Performance of Notifications**

At first notifications seems like a cost free way of avoiding dependencies between classes. You do not even need to add a delegate instance variable to your class. However before getting carried away with notifications it is worth being aware of the downsides. When you post a notification the notification center will deliver the message to each registered observer synchronously. Control is not returned to your code until all of the observers have had their registered method called.

This means that you need to be careful if you need to deliver the notification to many observers of if the code posting the notification is waiting to complete some action. Control is not returned to the posting code until all of the observer methods have been called and completed (the observer methods are called one after the other in some unspecified order).

One way around this is to have additional notification centers on different threads and use asynchronous notifications (NSNotificationQueue) that allow the calling code to return immediately. That is a lot of extra complexity in most cases. A simpler workaround is to delay processing of the notification using the performSelector:withObject:afterDelay: method:
```
- (void)downloadFinished:(NSNotification *)notification {
  [self performSelector:@selector(doTheRealWork:) 
             withObject:notification
             afterDelay:0.0f];
}
```
This allows the method that posted the notification to get control back faster. Note however that the observer methods are still executed on the same thread.

# Delegation or Notification?

As often seems to be the case this has turned into a longer post than I expected but I think we can finally consider when to use delegation and when to use notification. One obvious difference is that delegation is for sending a one-to-one message (to which the receiver can return a value) whereas notification is a one-to-many message (where the receivers cannot return anything to the sender). This leads to some clear recommendations:

use delegates when you want the receiving object to influence an action that will happen to the sending object.
use notifications when you need to inform multiple objects of an event.
(There is one other situation that I should briefly mention where notifications might not be the best choice. If you want to be informed of a change to a property of an object you might be better off using the Key Value Observing protocol provided by Cocoa.)

In situations where either of these guidelines could apply there may not be a clear choice between delegation or notification. For example in situations where you just want to inform a delegate that something has happened you could also choose to use notification. Likewise if you are only sending a notification to a single object you could also choose to use delegation. One extra consideration is whether it is likely that you could have more than one observer in the future in which notification would be the best choice.

**Reference links:**

1. [nsnotificationcenter-vs-appdelegate - Kenji Hollis]http://www.slideshare.net/360conferences/nsnotificationcenter-vs-appdelegate

2. [Keith Harrison](http://useyourloaf.com/blog/2010/06/06/delegation-or-notification.html)