# BUG SEVERITY GUIDE

## Bug Severity
**Blocker**

The defect blocks subsequent testing and development work. The Bug is of highest priority and needs to be fixed in order to continue work. Framework based bugs is usually considered Blocker

**Critical**

The defect results in the failure of the complete software system, of a subsystem, or of a software unit (program or module) within the system, e.g. when the application causes the server to become not responding, web server/web application server must be restarted (for web application), or the application quit/not responding (for desktop application).

**Major**

When the use case of the application does not run based on the specified design e.g. use case Delete Account; when it doesn't success, it is classified to Major

**Normal**

Normal severity level more concern with the data validation that are not properly handled by the application, e.g. for the normal data input the use cases runs properly, but when use a extreme number of data input the use cases not run properly. 

**Minor** 

Minor bugs are bugs that have an easy workaround to bypass it. These bugs are usually cosmetic bugs that prevents navigation within the application, values not appearing on the screen, and a more exotic bugs where it is nice to have but not essential.

**Trivial**

It more concerns with the user interface, user friendly, spelling/grammar, etc. or it is more concern with cosmetic error. E.g. for a web applications that display a form for input data, the font size and type, alignment, color etc must be uniform or the alert should be user friendly with not grammatical or spelling error (it also depends on the UI design)

**Enhancement**

This is not a bug. Rather, this everything in this category is a list of improvement of an existing feature(s) but was unplanned at the start of the project and can be considered to be implemented in the next release. Things that falls into this category usually are those that increases user experience; like adding a loading screen between a long waiting time, etc

**Wishlist**

Everything under this category are not considered a bug, but instead, it’s a feature or add ons that wasn’t planned at the start of a project
