# Titlebar Anatomy
Here's the anatomy of the `NSWindow` titlebar views in some kind of pseudo-visual-code. It can be replicated pretty easily using `NSTitlebarAccessoryViewController`.

```
[self.file ? self.file.icon : nil] [self.title] [self.edited ? " - Edited" : ""] [self.editable ? ▽_button : nil]
button.press = popover(V:[Name][Tags][Where+Locked])
```

# Left Edge Swipe
Here's how Notification Center captures the left edge swipe. And yes, I've tried it -- it works.

```
void -[NCNotificationCenterWindowAnimator _setupDockGestureEvents](void * self, void * _cmd) {
    rbx = self;
    if (rbx->_dockEventTapPort == 0x0) {
            r12 = *objc_ivar_offset_NCNotificationCenterWindowAnimator__dockEventTapPort;
            rax = CGEventTapCreate(0x2, 0x0, 0x1, 0x40000000, sub_100057c32, rbx);
            *(rbx + r12) = rax;
            if (rax != 0x0) {
                    r14 = CFMachPortCreateRunLoopSource(*_kCFAllocatorDefault, rax, 0x0);
                    if (r14 != 0x0) {
                            r15 = CFRunLoopGetCurrent();
                            CFRunLoopAddSource(r15, r14, *_kCFRunLoopDefaultMode);
                            CFRunLoopAddSource(r15, r14, @"NSEventTrackingRunLoopMode");
                            CFRelease(r14);
                            rdi = *(rbx + r12);
                            CGEventTapEnable(rdi, 0x1);
                    }
            }
    }
    return;
}
```

# Inserting a view into an `NSTextView`
There's an internal `NSTextAttachmentCell` for this purpose. It might be useful.

```
@interface NSViewTextAttachmentCell : NSTextAttachmentCell
- (void)releaseView:(id)arg1;
- (void)removeView:(id)arg1 fromView:(id)arg2 layoutManager:(id)arg3;
- (void)_helperDeallocatedForView:(id)arg1 layoutManager:(id)arg2;
- (void)adjustView:(id)arg1 frame:(struct CGRect)arg2 forView:(id)arg3 characterIndex:(unsigned long long)arg4 layoutManager:(id)arg5;
- (void)addView:(id)arg1 frame:(struct CGRect)arg2 toView:(id)arg3 characterIndex:(unsigned long long)arg4 layoutManager:(id)arg5;
- (id)viewWithFrame:(struct CGRect)arg1 forView:(id)arg2 characterIndex:(unsigned long long)arg3 layoutManager:(id)arg4;
- (BOOL)wantsToTrackMouse;
- (id)viewForCharacterIndex:(unsigned long long)arg1 layoutManager:(id)arg2;
- (void)drawWithFrame:(struct CGRect)arg1 inView:(id)arg2 characterIndex:(unsigned long long)arg3 layoutManager:(id)arg4;
- (void)_textAttachmentCellBaseDrawWithFrame:(struct CGRect)arg1 inView:(id)arg2 characterIndex:(unsigned long long)arg3 layoutManager:(id)arg4;
- (id)helperForView:(id)arg1 layoutManager:(id)arg2 characterIndex:(unsigned long long)arg3;
@end
```

# `NSMachBootstrapServer`
In case you don't like XPC activities, there's an interface to the bootstrap server.

```
@interface NSPortNameServer : NSObject
+ (id)defaultPortNameServer;
+ (id)systemDefaultPortNameServer;
- (id)portForName:(id)arg1 onHost:(id)arg2;
- (BOOL)registerPort:(id)arg1 forName:(id)arg2;
- (BOOL)removePortForName:(id)arg1;
- (BOOL)registerPort:(id)arg1 name:(id)arg2;
- (id)portForName:(id)arg1 host:(id)arg2;
- (id)portForName:(id)arg1;
@end
@interface NSMachBootstrapServer : NSPortNameServer
+ (id)sharedInstance;
- (BOOL)removePortForName:(id)arg1;
- (id)portForName:(id)arg1 host:(id)arg2;
- (id)servicePortWithName:(id)arg1;
- (BOOL)registerPort:(id)arg1 name:(id)arg2;
- (id)portForName:(id)arg1;
- (id)portForName:(id)arg1 options:(unsigned long long)arg2;
@end
```

# Adding a Today/Tomorrow Notification Center Summary
Here's the internal interface to add a summary (the `informativeText` of the notification is used) to the Notification Center. Again, it works.

```
@interface NSUserNotificationCenter (Summary)
- (void)set_tomorrowSummaryNotifications:(NSArray <NSUserNotification *>*)notifications;
- (NSArray <NSUserNotification *>*)_tomorrowSummaryNotifications;
- (void)set_todaySummaryNotifications:(NSArray <NSUserNotification *>*)notifications;
- (NSArray <NSUserNotification *>*)_todaySummaryNotifications;
@end
```

# Hidden `NSViewControllerPresentationAnimator`s
Here are some of the transition animators used by Storyboard Segues:

```
@interface NSViewControllerPresentationAnimatorObject : NSObject <NSViewControllerPresentationAnimator>
@property(copy) CDUnknownBlockType completionHandler;
@property(retain) NSViewController *toViewController;
@property(retain) NSViewController *fromViewController;
@end

@interface NSViewControllerWindowTransition : NSViewControllerPresentationAnimatorObject
@property(readonly, retain) NSWindow *window;
@end

@interface NSViewControllerModalWindowTransition : NSViewControllerWindowTransition
@end

@interface NSViewControllerUtilityWindowTransition : NSViewControllerWindowTransition
@end

@interface NSViewControllerSheetTransition : NSViewControllerPresentationAnimatorObject
@end

@interface NSViewControllerPopoverTransition : NSViewControllerPresentationAnimatorObject
- (id)initWithPositioningRect:(CGRect)arg1 ofView:(id)arg2 preferredEdge:(unsigned long long)arg3 behavior:(long long)arg4;
@end
```