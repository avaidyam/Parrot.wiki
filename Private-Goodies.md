# PrivateFrameworks
In researching random things for Parrot, here are some frameworks of note:
* AnnotationKit
* Assistant+Services
* Calendar*
* CharacterPicker
* Contacts*
* CoreDuet
* CoreEmoji
* CoreNameParser
* CoreUI*
* DataDetectors*
* DuetActivityScheduler
* EmojiFoundation
* FlightUtilities
* IMCore
* IMFoundation
* IMSharedUI
* Intents/Core
* InternetAccounts
* Lookup
* MarkupUI
* MessagesKit
* OAuth
* PersonaKit/UI
* PhoneNumbers
* PlugInKit
* ProKit
* SafariSafeBrowsing
* ShareKit/Sharing
* SpotlightIndex/Daemon
* ToneKit/Library
* ViewBridge

# WebCore SPI List
WebKit actually exposes some of the private API as SPI headers:
* [WebCore Mac SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WebCore/platform/spi/mac)
* [WebCore iOS SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WebCore/platform/spi/ios)
* [WebCore CoreFoundation SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WebCore/platform/spi/cf)
* [WebCore CoreGraphics SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WebCore/platform/spi/cg)
* [WebCore Cocoa SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WebCore/platform/spi/cocoa)
* [WTF Darwin SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WTF/wtf/spi/darwin)
* [WTF Cocoa SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WTF/wtf/spi/cocoa)
* [WTF CoreFoundation SPI](https://github.com/WebKit/webkit/tree/5277f6fb92b0c03958265d24a7692142f7bdeaf8/Source/WTF/wtf/spi/cf)

## IPC Pipeline

- *** custom data --> de/coder --> transports --> endpoint
- custom data: string, number, array, dict, etc.
- de/coders: pblite, protobuf, plist, xml, json, xpc, msgpack, etc
- transports: file, port, mach, xpc, tcp, udp, http/s, etc
- endpoints: com.example.mach_service, google.com/v1/chat/some_function, etc

## Frameworks Reverse Engineering

- XPCService (via NSProxy?)
- RemoteViews (via CARemoteLayer or IOSurface?)
- Extensions
- OAuth
- Calender
- Contacts
- ToneLibrary
- CoreSuggestions
- DataDetectors
- ActivityScheduling
- PhysicsKit
- PluginKit
- ProKit as NSAppearance
- IDS + IDSFoundation?
- IMFoundation+SharedUI+etc.
- Persona/UI

## API to Wrap in Swift

- SMLoginItem
- SMJobSubmit/SMJobBless
- SFAuthorization/SFAuthorizationView
- Keychain/UserDefaults
- MediaLibrary/FilePicker
- SecHostSetHostingPort et al

## Accessible Private API:

- NSPopoverColorWell
- NSPopoverToolbar
- NSPreferences+Module
- NSVibrantSplitDividerView
- NSTexturedComboBox
- NSSystemInfoPanel
- NSSecureTextView
- NS*GestureRecognizer
- NSLabelView
- NSKeyboardShortcut
- NSSpellChecker: showCorrectionBubbleOfType
- NSVisualEffectView: _currentSaturationMultiplier + _currentBlurRadius
- _NSWindowAnimator
- NSDrawerWindow
- NSWindowScaleAnimation
- NSCGSWindowBackdrop
- NSTitlebarFloatingWindow
- NSWindowFullScreenController
- _NSWindowTransformAnimation
- NSWindowController
- NSWindow
- NSStatusBarWindow
- NSWindowAuxiliary
- NSDocumentRevisionsWindowTransformAnimation
- NSDocumentRevisionsWindowTransformAnimationGroup
- NSFullScreenAnimation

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
void * -[NSViewTextAttachmentCellHelper initWithView:layoutManager:characterIndex:attachmentCell:](void * self, void * _cmd, void * arg2, void * arg3, unsigned long long arg4, void * arg5) {
    r15 = arg5;
    r14 = arg3;
    r12 = arg2;
    rbx = [[self super] init];
    if (rbx != 0x0) {
            rbx->_view = [r12 retain];
            rbx->_attachmentCell = [r15 retain];
            rbx->_layoutManager = r14;
    }
    rax = rbx;
    return rax;
}

void * -[NSViewTextAttachmentCellHelper view](void * self, void * _cmd) {
    rax = self->_view;
    return rax;
}

void -[NSViewTextAttachmentCellHelper setView:](void * self, void * _cmd, void * arg2) {
    rbx = arg2;
    r14 = self;
    rdi = r14->_view;
    if (rdi != rbx) {
            [rdi release];
            r14->_view = [rbx retain];
    }
    return;
}

void -[NSViewTextAttachmentCellHelper removeView](void * self, void * _cmd) {
    [self->_attachmentCell _helperDeallocatedForView:self->_view layoutManager:self->_layoutManager];
    [self->_view release];
    self->_view = 0x0;
    return;
}

void -[NSViewTextAttachmentCellHelper dealloc](void * self, void * _cmd) {
    rbx = self;
    if (rbx->_view != 0x0) {
            [rbx removeView];
    }
    [rbx->_attachmentCell release];
    [[rbx super] dealloc];
    return;
}

void * -[NSViewTextAttachmentCell helperForView:layoutManager:characterIndex:](void * self, void * _cmd, void * arg2, void * arg3, unsigned long long arg4) {
    rax = [[[NSViewTextAttachmentCellHelper alloc] initWithView:arg2 layoutManager:arg3 characterIndex:arg4 attachmentCell:self] autorelease];
    return rax;
}

void -[NSViewTextAttachmentCell _textAttachmentCellBaseDrawWithFrame:inView:characterIndex:layoutManager:](void * self, void * _cmd, struct CGRect arg2, void * arg3, unsigned long long arg4, void * arg5) {
    [[self super] drawWithFrame:arg2 inView:arg3 characterIndex:arg4 layoutManager:arg5];
    return;
}

void -[NSViewTextAttachmentCell drawWithFrame:inView:characterIndex:layoutManager:](void * self, void * _cmd, struct CGRect arg2, void * arg3, unsigned long long arg4, void * arg5) {
    r9 = arg5;
    r12 = arg4;
    var_-64 = arg3;
    r14 = arg2;
    r13 = self;
    rbx = arg_0;
    if ([r14 isKindOfClass:[NSTextView class]] != 0x0) {
            rbx = [r13 viewForCharacterIndex:var_-64 layoutManager:r12];
            r15 = r12;
            if (rbx != 0x0) {
                    r12 = r15;
                    r15 = [rbx superview];
                    if (r15 != r14) {
                            if ([r14 layoutManager] == r12) {
                                    var_-72 = r14;
                                    if (r15 != 0x0) {
                                            [r13 removeView:rbx fromView:r15 layoutManager:r12];
                                    }
                                    [r13 releaseView:0x0];
                                    r14 = arg_0;
                                    rax = *r14;
                                    stack[2048] = rax;
                                    r15 = var_-64;
                                    rax = [r13 viewWithFrame:var_-72 forView:r15 characterIndex:r12 layoutManager:r9];
                                    r8 = _objc_msgSend;
                                    rbx = 0x0;
                                    if (rax != 0x0) {
                                            rbx = rax;
                                            rax = (r8)(r12, @selector(temporaryAttributesAtCharacterIndex:effectiveRange:), r15, 0x0, r8);
                                            rax = (r8)(rax, @selector(objectForKey:), @"NSViewTextAttachmentCellHelper", 0x0, r8);
                                            (r8)(rax, @selector(setView:), rbx, 0x0, r8);
                                            stack[2051] = *(r14 + 0x18);
                                            stack[2050] = *(r14 + 0x10);
                                            stack[2048] = *r14;
                                            (r8)(r13, @selector(addView:frame:toView:characterIndex:layoutManager:), rbx, var_-72, r15, r12, stack[2048], *(r14 + 0x8), stack[2050], stack[2051]);
                                    }
                            }
                    }
                    else {
                            rax = *arg_0;
                            stack[2048] = rax;
                            [r13 adjustView:rbx frame:r14 forView:var_-64 characterIndex:r12 layoutManager:stack[2048]];
                    }
            }
            else {
                    rax = *arg_0;
                    stack[2048] = rax;
                    rax = [r13 viewWithFrame:r14 forView:var_-64 characterIndex:r15 layoutManager:r9];
                    rbx = 0x0;
                    r12 = r13;
                    if (rax != 0x0) {
                            r13 = rax;
                            rax = [NSDictionary dictionaryWithObjectsAndKeys:[r12 helperForView:r13 layoutManager:r15 characterIndex:var_-64]];
                            [r15 addTemporaryAttributes:rax forCharacterRange:var_-64];
                            rax = *arg_0;
                            stack[2048] = rax;
                            [r12 addView:r13 frame:r14 toView:var_-64 characterIndex:r15 layoutManager:stack[2048]];
                            rbx = r13;
                    }
            }
            [rbx displayIgnoringOpacity];
    }
    else {
            rax = *rbx;
            stack[2048] = rax;
            [[r13 super] drawWithFrame:r14 inView:var_-64 characterIndex:r12 layoutManager:r9];
    }
    return;
}

void * -[NSViewTextAttachmentCell viewForCharacterIndex:layoutManager:](void * self, void * _cmd, unsigned long long arg2, void * arg3) {
    rax = [arg3 temporaryAttributesAtCharacterIndex:arg2 effectiveRange:0x0];
    rax = [rax objectForKey:@"NSViewTextAttachmentCellHelper"];
    if (rax != 0x0) {
            rax = [rax view];
    }
    else {
            rax = 0x0;
    }
    return rax;
}

char -[NSViewTextAttachmentCell wantsToTrackMouse](void * self, void * _cmd) {
    return 0x1;
}

void * -[NSViewTextAttachmentCell viewWithFrame:forView:characterIndex:layoutManager:](void * self, void * _cmd, struct CGRect arg2, void * arg3, unsigned long long arg4, void * arg5) {
    rax = [NSViewTextAttachmentCell class];
    NSRequestConcreteImplementation(self, _cmd, rax);
    return 0x0;
}

void -[NSViewTextAttachmentCell addView:frame:toView:characterIndex:layoutManager:](void * self, void * _cmd, void * arg2, struct CGRect arg3, void * arg4, unsigned long long arg5, void * arg6) {
    [arg2 setFrame:rdx, rcx];
    [arg3 addSubview:arg2];
    return;
}

void -[NSViewTextAttachmentCell adjustView:frame:forView:characterIndex:layoutManager:](void * self, void * _cmd, void * arg2, struct CGRect arg3, void * arg4, unsigned long long arg5, void * arg6) {
    [arg2 setFrame:rdx, arg3];
    return;
}

void -[NSViewTextAttachmentCell _helperDeallocatedForView:layoutManager:](void * self, void * _cmd, void * arg2, void * arg3) {
    r15 = arg3;
    rbx = arg2;
    r14 = self;
    if (rbx != 0x0) {
            rax = [rbx superview];
            if (rax != 0x0) {
                    [r14 removeView:rbx fromView:rax layoutManager:r15];
            }
            rdi = r14;
            rdx = rbx;
            [rdi releaseView:rdx];
    }
    return;
}

void -[NSViewTextAttachmentCell removeView:fromView:layoutManager:](void * self, void * _cmd, void * arg2, void * arg3, void * arg4) {
    rbx = CFRunLoopGetMain();
    CFRunLoopPerformBlock(rbx, *_kCFRunLoopCommonModes, __NSConcreteStackBlock);
    CFRunLoopWakeUp(rbx);
    return;
}

function ___62-[NSViewTextAttachmentCell removeView:fromView:layoutManager:]_block_invoke {
    rax = [*(rdi + 0x20) removeFromSuperview];
    return rax;
}

function -[NSViewTextAttachmentCell releaseView:] {
    return rax;
}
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

# `NSWindow.cornerMask`
`NSWindow`'s `cornerMask` property is produced by the following code. In addition, `NSVisualEffectView` detects if it is the `contentView` of an `NSWindow` and applies its `maskImage` to this property.

```
void * -[NSWindow _cornerMaskOrNil](void * self, void * _cmd) {
    rax = [self _cornerMask];
    rcx = self->_auxiliaryStorage;
    if (rcx != 0x0) {
            rdi = rcx->_auxWFlags;
            rbx = 0xfff7ffff & *(int32_t *)(rcx + *_OBJC_IVAR_$_NSWindowAuxiliary._auxWFlags + 0x8);
            rcx->_auxWFlags = rdi;
            *(int32_t *)(rcx + *_OBJC_IVAR_$_NSWindowAuxiliary._auxWFlags + 0x8) = ((rax != 0x0 ? 0x1 : 0x0) & 0xff) << 0x13 | rbx;
    }
    return rax;
}

void * -[NSWindow _cornerMask](void * self, void * _cmd) {
    r14 = self;
    rbx = *_OBJC_IVAR_$_NSWindow._borderView;
    r15 = @selector(_cornerMask);
    rdx = r15;
    if ([*(r14 + rbx) respondsToSelector:rdx] != 0x0) {
            rbx = _objc_msgSend(*(r14 + rbx), r15);
            if (rbx == 0x0) {
                    rbx = 0x0;
                    if ([r14 _shouldGetCornerMaskFromVisualEffectView] != 0x0) {
                            rbx = [[r14 contentView] maskImage];
                            if (rbx == 0x0) {
                                    xmm0 = intrinsic_movsd(xmm0, *0xba64a0, ^ { /* block implemented at ___23-[NSWindow _cornerMask]_block_invoke */ });
                                    intrinsic_movapd(xmm1, xmm0);
                                    rbx = [NSImage imageWithSize:rdx drawHandler:rcx];
                                    xmm0 = intrinsic_movaps(xmm0, *(int128_t *)0xba67f0);
                                    var_-64 = intrinsic_movaps(var_-64, xmm0);
                                    intrinsic_movaps(var_-48, xmm0);
                                    stack[2048] = var_-64;
                                    [rbx setCapInsets:rdx, rcx];
                            }
                    }
            }
    }
    else {
            rbx = 0x0;
            if ([r14 _shouldGetCornerMaskFromVisualEffectView] != 0x0) {
                    rbx = [[r14 contentView] maskImage];
                    if (rbx == 0x0) {
                            xmm0 = intrinsic_movsd(xmm0, *0xba64a0, ^ { /* block implemented at ___23-[NSWindow _cornerMask]_block_invoke */ });
                            intrinsic_movapd(xmm1, xmm0);
                            rbx = [NSImage imageWithSize:rdx drawHandler:rcx];
                            xmm0 = intrinsic_movaps(xmm0, *(int128_t *)0xba67f0);
                            var_-64 = intrinsic_movaps(var_-64, xmm0);
                            intrinsic_movaps(var_-48, xmm0);
                            stack[2048] = var_-64;
                            [rbx setCapInsets:rdx, rcx];
                    }
            }
    }
    rax = rbx;
    return rax;
}

void * -[NSThemeFrame _cornerMask](void * self, void * _cmd) {
    rbx = self;
    if (([[self window] _inFullScreen] != 0x0) && ([rbx shouldRoundCornersInFullScreen] != 0x0)) {
            rdi = rbx;
            rax = [rdi _fullScreenCornerMaskImage];
    }
    else {
            if ([rbx->_window _hasBackgroundColor] != 0x0) {
                    rax = [rbx->_window backgroundColor];
                    [rax alphaComponent];
                    rax = 0x0;
                    xmm1 = intrinsic_xorpd(xmm1, xmm1);
                    xmm0 = intrinsic_ucomisd(xmm0, xmm1);
                    if ((xmm0 != 0x0) || (!CPU_FLAGS & NP)) {
                            rdx = var_-72;
                            r8 = var_-32;
                            rcx = [rbx _createWindowShapeMask:rdx centerRect:var_-64 scale:r8];
                            rax = 0x0;
                            if (rcx != 0x0) {
                                    xmm0 = intrinsic_punpckldq(zero_extend_64(CGImageGetWidth(var_-72)), *(int128_t *)0xba6420);
                                    xmm0 = intrinsic_subpd(xmm0, *(int128_t *)0xba6430);
                                    var_-112 = intrinsic_movsd(var_-112, intrinsic_roundsd(intrinsic_divsd(intrinsic_haddpd(xmm0, xmm0), var_-32), 0xa));
                                    xmm0 = intrinsic_punpckldq(zero_extend_64(CGImageGetHeight(var_-72)), *(int128_t *)0xba6420);
                                    xmm0 = intrinsic_subpd(xmm0, *(int128_t *)0xba6430);
                                    xmm0 = intrinsic_haddpd(xmm0, xmm0);
                                    xmm0 = intrinsic_divsd(xmm0, var_-32);
                                    xmm0 = intrinsic_roundsd(xmm0, 0xa);
                                    var_-120 = intrinsic_movsd(var_-120, xmm0);
                                    rax = [NSImage alloc];
                                    xmm0 = intrinsic_movsd(xmm0, var_-112, var_-72);
                                    xmm1 = intrinsic_movsd(xmm1, var_-120);
                                    rbx = [rax initWithCGImage:var_-72 size:rcx, r8];
                                    CGImageRelease(var_-72);
                                    xmm0 = intrinsic_movsd(xmm0, var_-64);
                                    xmm2 = intrinsic_movsd(xmm2, var_-112);
                                    xmm0 = intrinsic_mulsd(xmm0, xmm2);
                                    xmm1 = intrinsic_movsd(xmm1, var_-48);
                                    xmm1 = intrinsic_mulsd(xmm1, xmm2);
                                    xmm2 = intrinsic_subsd(xmm2, xmm1);
                                    xmm2 = intrinsic_subsd(xmm2, xmm0);
                                    xmm3 = intrinsic_movapd(xmm3, xmm2);
                                    xmm1 = intrinsic_movsd(xmm1, var_-56);
                                    xmm4 = intrinsic_movsd(xmm4, var_-120);
                                    xmm1 = intrinsic_mulsd(xmm1, xmm4);
                                    xmm4 = intrinsic_subsd(xmm4, intrinsic_mulsd(intrinsic_movsd(xmm2, var_-40), xmm4));
                                    xmm4 = intrinsic_subsd(xmm4, xmm1);
                                    var_-104 = intrinsic_movsd(var_-104, xmm1);
                                    var_-96 = intrinsic_movsd(var_-96, xmm0);
                                    var_-88 = intrinsic_movsd(var_-88, xmm4);
                                    intrinsic_movsd(var_-80, xmm3);
                                    stack[2048] = var_-104;
                                    [rbx setCapInsets:var_-72, var_-96, r8];
                                    [rbx setResizingMode:0x0, var_-96, r8];
                                    rax = [rbx autorelease];
                            }
                    }
            }
            else {
                    rdx = var_-72;
                    r8 = var_-32;
                    rcx = [rbx _createWindowShapeMask:rdx centerRect:var_-64 scale:r8];
                    rax = 0x0;
                    if (rcx != 0x0) {
                            xmm0 = intrinsic_punpckldq(zero_extend_64(CGImageGetWidth(var_-72)), *(int128_t *)0xba6420);
                            xmm0 = intrinsic_subpd(xmm0, *(int128_t *)0xba6430);
                            var_-112 = intrinsic_movsd(var_-112, intrinsic_roundsd(intrinsic_divsd(intrinsic_haddpd(xmm0, xmm0), var_-32), 0xa));
                            xmm0 = intrinsic_punpckldq(zero_extend_64(CGImageGetHeight(var_-72)), *(int128_t *)0xba6420);
                            xmm0 = intrinsic_subpd(xmm0, *(int128_t *)0xba6430);
                            xmm0 = intrinsic_haddpd(xmm0, xmm0);
                            xmm0 = intrinsic_divsd(xmm0, var_-32);
                            xmm0 = intrinsic_roundsd(xmm0, 0xa);
                            var_-120 = intrinsic_movsd(var_-120, xmm0);
                            rax = [NSImage alloc];
                            xmm0 = intrinsic_movsd(xmm0, var_-112, var_-72);
                            xmm1 = intrinsic_movsd(xmm1, var_-120);
                            rbx = [rax initWithCGImage:var_-72 size:rcx, r8];
                            CGImageRelease(var_-72);
                            xmm0 = intrinsic_movsd(xmm0, var_-64);
                            xmm2 = intrinsic_movsd(xmm2, var_-112);
                            xmm0 = intrinsic_mulsd(xmm0, xmm2);
                            xmm1 = intrinsic_movsd(xmm1, var_-48);
                            xmm1 = intrinsic_mulsd(xmm1, xmm2);
                            xmm2 = intrinsic_subsd(xmm2, xmm1);
                            xmm2 = intrinsic_subsd(xmm2, xmm0);
                            xmm3 = intrinsic_movapd(xmm3, xmm2);
                            xmm1 = intrinsic_movsd(xmm1, var_-56);
                            xmm4 = intrinsic_movsd(xmm4, var_-120);
                            xmm1 = intrinsic_mulsd(xmm1, xmm4);
                            xmm4 = intrinsic_subsd(xmm4, intrinsic_mulsd(intrinsic_movsd(xmm2, var_-40), xmm4));
                            xmm4 = intrinsic_subsd(xmm4, xmm1);
                            var_-104 = intrinsic_movsd(var_-104, xmm1);
                            var_-96 = intrinsic_movsd(var_-96, xmm0);
                            var_-88 = intrinsic_movsd(var_-88, xmm4);
                            intrinsic_movsd(var_-80, xmm3);
                            stack[2048] = var_-104;
                            [rbx setCapInsets:var_-72, var_-96, r8];
                            [rbx setResizingMode:0x0, var_-96, r8];
                            rax = [rbx autorelease];
                    }
            }
    }
    return rax;
}

void -[NSWindow _cornerMaskChanged](void * self, void * _cmd) {
    r14 = [self _cornerMaskOrNil];
    r15 = [self windowNumber];
    [self backingScaleFactor];
    rdi = r15;
    rsi = r14;
    __NSSetWindowCornerMask(rdi, rsi);
    return;
}

char ___23-[NSWindow _cornerMask]_block_invoke(void * _block, struct CGRect arg1) {
    rdi = [NSColor blackColor];
    [rdi set];
    _NSRectFill(rdi);
    return 0x1;
}

void __NSSetWindowCornerMask(int arg0, int arg1) {
    r13 = arg1;
    var_78 = intrinsic_movsd(var_78, xmm0);
    r14 = arg0;
    if ((r14 > 0x0) && (__NSGetBoolAppConfig(@"NSUseCornerMasks", 0x1, _sNSUseCornerMasksComputedValue, __NSTrueAppConfigPredicate) != 0x0)) {
            if (r13 != 0x0) {
                    if ([r13 resizingMode] != 0x0) {
                            r12 = @selector(stringWithUTF8String:);
                            rbx = _objc_msgSend;
                            rax = _objc_msgSend(@class(NSString), r12);
                            r15 = @"<Unknown Function>";
                            if (rax != 0x0) {
                                    r15 = rax;
                            }
                            rdx = "/Library/Caches/com.apple.xbs/Sources/AppKit/AppKit-1504.75/AppKit.subproj/packagesWraps.m";
                            rax = (rbx)(@class(NSString), r12, rdx);
                            r12 = rbx;
                            rbx = @"<Unknown File>";
                            if (rax != 0x0) {
                                    rbx = rax;
                            }
                            (r12)((r12)(@class(NSAssertionHandler), @selector(currentHandler), rdx), @selector(handleFailureInFunction:file:lineNumber:description:), r15, rbx, 0xa9, @"image returned from _cornerMask must have a resizing mode of NSImageResizingModeStretch");
                    }
                    rbx = [NSAffineTransform transform];
                    xmm0 = intrinsic_movsd(xmm0, var_78);
                    [rbx scaleBy:rdx];
                    r15 = [r13 CGImageForProposedRect:0x0 context:0x0 hints:[NSDictionary dictionaryWithObject:rbx forKey:@"NSImageHintCTM"]];
                    if (r15 != 0x0) {
                            rdx = @selector(capInsets);
                            objc_msgSend_stret(var_48, r13, rdx);
                            rcx = *_NSEdgeInsetsZero;
                            rcx = var_40;
                            if (NSEdgeInsetsEqual() != 0x0) {
                                    rcx = *_CGRectNull;
                                    CGSSetWindowCornerMask(r14, 0x0, 0x0, rcx);
                            }
                            else {
                                    [r13 size];
                                    var_90 = intrinsic_movapd(var_90, xmm0);
                                    [r13 size];
                                    xmm2 = intrinsic_movsd(xmm2, var_40);
                                    xmm0 = intrinsic_movsd(xmm0, var_30);
                                    xmm2 = intrinsic_movhpd(xmm2, var_48);
                                    xmm3 = intrinsic_movapd(xmm3, var_90);
                                    xmm3 = intrinsic_unpcklpd(xmm3, xmm1);
                                    xmm1 = intrinsic_movapd(xmm1, xmm3);
                                    xmm1 = intrinsic_subpd(xmm1, xmm2);
                                    var_90 = intrinsic_movapd(var_90, intrinsic_divpd(xmm2, xmm3));
                                    xmm0 = intrinsic_movhpd(xmm0, var_38);
                                    var_A0 = intrinsic_movapd(var_A0, intrinsic_divpd(intrinsic_subpd(xmm1, xmm0), xmm3));
                                    rbx = [[NSCGSMutableWindowCornerMask alloc] init];
                                    [rbx setImage:r15, rcx];
                                    xmm0 = intrinsic_movsd(xmm0, var_78);
                                    [rbx setImageScale:r15, rcx];
                                    xmm0 = intrinsic_movaps(xmm0, var_90);
                                    var_70 = intrinsic_movaps(var_70, xmm0);
                                    intrinsic_movapd(var_60, intrinsic_movapd(xmm0, var_A0));
                                    [rbx setCenter:r15, var_68];
                                    rax = [NSCGSWindow windowWithWindowID:r14, var_68];
                                    [rax setCornerMask:rbx, var_68];
                                    [rbx release];
                            }
                    }
            }
            else {
                    rcx = *_CGRectNull;
                    CGSSetWindowCornerMask(r14, 0x0, 0x0, rcx);
            }
    }
    return;
}
```

# Hidden `NSGestureRecognizer`s
It turns out there are a few hidden `NSGestureRecognizer`s in AppKit:
* `Accelerator`: force touch "accelerator" button-like recognition.
* `ImmediateAction`: three-finger or force-touch definition lookup.
* `PressureSensitivePan`: not sure?
* `Pulse`: code is shown below.

```
void * -[NSPulseGestureRecognizer initWithTarget:action:](void * self, void * _cmd, void * arg2, void * arg3) {
    rbx = [[self super] initWithTarget:arg2 action:arg3];
    if (rbx != 0x0) {
            rbx->_flags = rbx->_flags & 0xfffffffe;
            [rbx setDelaysPrimaryMouseButtonEvents:0x1];
    }
    rax = rbx;
    return rax;
}

void * -[NSPulseGestureRecognizer initWithCoder:](void * self, void * _cmd, void * arg2) {
    r14 = arg2;
    rbx = [[self super] initWithCoder:rdx];
    if (rbx != 0x0) {
            rbx->_flags = rbx->_flags & 0xfffffffe;
            if ([r14 containsValueForKey:@"NSPulseGestureRecognizer.recognizesOnMouseDown"] != 0x0) {
                    rbx->_flags = rbx->_flags & 0xfffffffe | [r14 decodeBoolForKey:@"NSPulseGestureRecognizer.recognizesOnMouseDown"] & 0xff & 0x1;
            }
    }
    rax = rbx;
    return rax;
}

void -[NSPulseGestureRecognizer encodeWithCoder:](void * self, void * _cmd, void * arg2) {
    [[self super] encodeWithCoder:rdx];
    [arg2 encodeBool:self->_flags & 0x1 forKey:@"NSPulseGestureRecognizer.recognizesOnMouseDown"];
    return;
}

void -[NSPulseGestureRecognizer setRecognizesOnMouseDown:](void * self, void * _cmd, char arg2) {
    self->_flags = self->_flags & 0xfffffffe | arg2 & 0x1;
    return;
}

char -[NSPulseGestureRecognizer recognizesOnMouseDown](void * self, void * _cmd) {
    rax = self->_flags;
    rax = rax & 0x1;
    return rax;
}

struct CGPoint -[NSPulseGestureRecognizer locationInView:](void * self, void * _cmd, void * arg2) {
    rax = arg2;
    intrinsic_movsd(xmm0, self->_location, arg2, *_OBJC_IVAR_$_NSPulseGestureRecognizer._location);
    intrinsic_movsd(xmm1, *(self + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8));
    if (rax != 0x0) {
            rax = [rax convertPoint:0x0 fromView:rcx];
    }
    return rax;
}


void -[NSPulseGestureRecognizer reset](void * self, void * _cmd) {
    rdx = *_NSZeroPoint;
    *(self + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8) = *_NSZeroRect;
    self->_location = rdx;
    self->_pressure = 0x0;
    self->_stage = 0x0;
    self->_stageTransition = 0x0;
    return;
}


void -[NSPulseGestureRecognizer mouseDown:](void * self, void * _cmd, void * arg2) {
    r14 = arg2;
    rbx = self;
    if ((!(BIT_TEST([r14 associatedEventsMask], 0x22))) && ((rbx->_flags & 0x1) == 0x0)) {
            [rbx setState:0x5];
    }
    else {
            if ([rbx state] == 0x0) {
                    [r14 locationInWindow];
                    rbx->_location = intrinsic_movsd(rbx->_location, xmm0);
                    *(rbx + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8) = intrinsic_movsd(*(rbx + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8), xmm1);
                    rbx->_stage = 0x1;
                    rbx->_pressure = 0x0;
                    rbx->_stageTransition = 0x0;
                    [rbx setState:0x1];
            }
    }
    [[rbx super] mouseDown:r14];
    return;
}

void -[NSPulseGestureRecognizer mouseDragged:](void * self, void * _cmd, void * arg2) {
    [arg2 locationInWindow];
    self->_location = intrinsic_movsd(self->_location, xmm0);
    *(self + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8) = intrinsic_movsd(*(self + *_OBJC_IVAR_$_NSPulseGestureRecognizer._location + 0x8), xmm1);
    [self setState:0x2];
    [[self super] mouseDragged:arg2];
    return;
}

void -[NSPulseGestureRecognizer mouseUp:](void * self, void * _cmd, void * arg2) {
    r14 = arg2;
    rbx = self;
    rsi = @selector(setState:);
    [self state] > 0x2;
    _objc_msgSend(rbx, rsi);
    [[rbx super] mouseUp:r14];
    return;
}

void -[NSPulseGestureRecognizer rightMouseDown:](void * self, void * _cmd, void * arg2) {
    [self setState:0x5];
    [[self super] rightMouseDown:arg2];
    return;
}

void -[NSPulseGestureRecognizer otherMouseDown:](void * self, void * _cmd, void * arg2) {
    [self setState:0x5];
    [[self super] otherMouseDown:arg2];
    return;
}
void -[NSPulseGestureRecognizer pressureChangeWithEvent:](void * self, void * _cmd, void * arg2) {
    r14 = arg2;
    rbx = self;
    r15 = [self state];
    [r14 pressure];
    xmm0 = intrinsic_cvtss2sd(xmm0, xmm0);
    xmm1 = intrinsic_movsd(xmm1, *0xba6058);
    xmm1 = intrinsic_minsd(xmm1, xmm0);
    xmm0 = intrinsic_xorpd(xmm0, xmm0);
    xmm1 = intrinsic_maxsd(xmm1, xmm0);
    rbx->_pressure = intrinsic_movsd(rbx->_pressure, xmm1);
    rbx->_stage = [r14 stage];
    [r14 stageTransition];
    rbx->_stageTransition = intrinsic_movsd(rbx->_stageTransition, intrinsic_maxsd(intrinsic_minsd(intrinsic_movsd(xmm1, *0xba6058), xmm0), *0xba6018));
    if ((r15 <= 0x2) && (rbx->_stage <= 0x2)) {
            [rbx setState:0x2];
    }
    [[rbx super] pressureChangeWithEvent:r14];
    return;
}
void * -[NSPulseGestureRecognizer _desiredPressureBehavior](void * self, void * _cmd) {
    rax = [[[NSPressureConfiguration alloc] initWithPressureBehavior:0x5] autorelease];
    return rax;
}
```

# Notification Center UX
In Sierra, the new Notification Center look is produced by the following code:
```
void -[NCMaterialLayer _buildLayerTree](void * self, void * _cmd) {
    var_30 = *___stack_chk_guard;
    [self setAllowsGroupBlending:0x0];
    [self setAllowsEdgeAntialiasing:0x0];
    [self setMasksToBounds:0x1];
    rax = __createBackdropLayer();
    rax = [rax retain];
    rdi = self->_backdropLayer;
    self->_backdropLayer = rax;
    [rdi release];
    rax = [CALayer new];
    rdi = self->_tintLayer;
    self->_tintLayer = rax;
    [rdi release];
    [self->_tintLayer setName:@"tint"];
    [self->_backdropLayer setEdgeAntialiasingMask:0x0];
    var_40 = self->_backdropLayer;
    r14 = [[NSArray arrayWithObjects:var_40 count:0x2] retain];
    [self setSublayers:r14];
    [r14 release];
    if (*___stack_chk_guard != var_30) {
            __stack_chk_fail();
    }
    return;
}

int __createBackdropLayer() {
    var_30 = *___stack_chk_guard;
    rbx = [rdi retain];
    r15 = [CABackdropLayer new];
    [r15 setGroupName:rbx];
    [rbx release];
    [r15 setIgnoresOffscreenGroups:0x1];
    [r15 setWindowServerAware:0x1];
    r14 = [[CAFilter filterWithName:*_kCAFilterGaussianBlur] retain];
    rbx = [@(YES) retain];
    [r14 setValue:rbx forKey:@"inputNormalizeEdges"];
    [rbx release];
    xmm0 = intrinsic_movsd(xmm0, *0xdd68);
    rbx = [[NSNumber numberWithDouble:rbx] retain];
    [r14 setValue:rbx forKey:@"inputRadius"];
    [rbx release];
    rdx = *_kCAFilterColorSaturate;
    r12 = [[CAFilter filterWithName:rdx] retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd70);
    rbx = [[NSNumber numberWithDouble:rdx] retain];
    [r12 setValue:rbx forKey:@"inputAmount"];
    [rbx release];
    rbx = [[NSArray arrayWithObjects:r14 count:0x2] retain];
    [r15 setFilters:rbx];
    rdi = rbx;
    [rdi release];
    [r15 setName:@"backdrop"];
    intrinsic_movsd(xmm0, *0xdc28);
    [r15 setScale:@"backdrop"];
    [r12 release];
    [r14 release];
    if (*___stack_chk_guard == var_30) {
            rdi = r15;
            rax = [rdi autorelease];
    }
    else {
            rax = __stack_chk_fail();
    }
    return rax;
}


void -[NCMaterialLayer setBlurRadius:](void * self, void * _cmd, float arg2) {
    r14 = self->_backdropLayer;
    rbx = [[NSNumber numberWithFloat:rdx] retain];
    [r14 setValue:rbx forKeyPath:@"filters.gaussianBlur.inputRadius"];
    rdi = rbx;
    [rdi release];
    return;
}

void -[NCMaterialLayer setReduceTransparency:](void * self, void * _cmd, bool arg2) {
    rdx = arg2;
    rbx = self;
    rcx = rbx->_reduceTransparency & 0xff;
    if (rcx != (rdx & 0xff)) {
            rbx->_reduceTransparency = rdx;
            if (rdx != 0x0) {
                    [rbx setSublayers:0x0];
                    [rbx setAllowsGroupBlending:0x1];
                    [rbx setAllowsEdgeAntialiasing:0x1];
                    [rbx setMasksToBounds:0x0];
                    rdi = rbx->_backdropLayer;
                    rbx->_backdropLayer = 0x0;
                    [rdi release];
                    rdi = rbx->_tintLayer;
                    rbx->_tintLayer = 0x0;
                    [rdi release];
            }
            else {
                    [rbx setBackgroundColor:0x0];
                    [rbx _buildLayerTree];
                    [var_30 bounds];
                    [rbx setBounds:0x0, rcx];
            }
            rdx = rbx->_material;
            rbx->_material = (rdx == 0x0 ? 0x1 : 0x0) & 0xff;
            [rbx setMaterial:rdx];
    }
    return;
}

void -[NCMaterialLayer _buildLayerTree](void * self, void * _cmd) {
    var_30 = *___stack_chk_guard;
    [self setAllowsGroupBlending:0x0];
    [self setAllowsEdgeAntialiasing:0x0];
    [self setMasksToBounds:0x1];
    rax = __createBackdropLayer();
    rax = [rax retain];
    rdi = self->_backdropLayer;
    self->_backdropLayer = rax;
    [rdi release];
    rax = [CALayer new];
    rdi = self->_tintLayer;
    self->_tintLayer = rax;
    [rdi release];
    [self->_tintLayer setName:@"tint"];
    [self->_backdropLayer setEdgeAntialiasingMask:0x0];
    var_40 = self->_backdropLayer;
    r14 = [[NSArray arrayWithObjects:var_40 count:0x2] retain];
    [self setSublayers:r14];
    [r14 release];
    if (*___stack_chk_guard != var_30) {
            __stack_chk_fail();
    }
    return;
}

void -[NCMaterialLayer setMaterial:](void * self, void * _cmd, unsigned long long arg2) {
    rbx = arg2;
    r14 = self;
    rax = *_OBJC_IVAR_$_NCMaterialLayer._material;
    if (*(r14 + rax) != rbx) goto loc_bc76;

.l1:
    return;

loc_bc76:
    *(r14 + rax) = rbx;
    if (r14->_reduceTransparency == 0x0) goto loc_bcc8;

loc_bc88:
    if (rbx <= 0x6) {
            intrinsic_movsd(xmm0, *(0xde20 + rbx * 0x8));
    }
    intrinsic_movsd(xmm1, *0xdc08);
    rax = __CGColorGenericSRGBGray();
    rdi = r14;
    [rdi setBackgroundColor:rax];
    return;

loc_bcc8:
    rax = 0x0;
    if (rbx > 0x6) goto loc_be09;

loc_bcd4:
    goto *0xbecc[sign_extend_64(*(int32_t *)(0xbecc + rbx * 0x4)) + 0xbecc];

loc_bce4:
    rax = [*_kCAFilterDarkenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd10);
    xmm1 = intrinsic_movsd(xmm1, *0xdd58);
    xmm2 = intrinsic_movsd(xmm2, *0xdc08);
    goto loc_be09;

loc_be09:
    var_48 = intrinsic_movsd(var_48, xmm2);
    var_40 = intrinsic_movsd(var_40, xmm1);
    var_38 = intrinsic_movsd(var_38, xmm0);
    var_30 = rax;
    r12 = *_OBJC_IVAR_$_NCMaterialLayer._backdropLayer;
    rdi = *(r14 + r12);
    if (rbx <= 0x6) {
            xmm0 = intrinsic_xorpd(xmm0, xmm0);
    }
    else {
            xmm0 = intrinsic_movsd(xmm0, *0xdd60);
    }
    [rdi setBleedAmount:rdx];
    rbx = *(r14 + r12);
    xmm0 = intrinsic_movsd(xmm0, var_48);
    xmm1 = intrinsic_movsd(xmm1, var_40);
    rax = __CGColorGenericSRGBGray();
    [rbx setBackgroundColor:rax];
    rbx = r14->_tintLayer;
    intrinsic_movsd(xmm1, *0xdc08);
    intrinsic_movsd(xmm0, var_38);
    rax = __CGColorGenericSRGBGray();
    [rbx setBackgroundColor:rax];
    [r14->_tintLayer setCompositingFilter:var_30];
    [var_30 release];
    return;

loc_bd11:
    rax = [*_kCAFilterDarkenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd10);
    xmm1 = intrinsic_movsd(xmm1, *0xdd48);
    xmm2 = intrinsic_movsd(xmm2, *0xdd50);
    goto loc_be09;

loc_bd3e:
    rax = [*_kCAFilterDarkenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd38);
    xmm1 = intrinsic_movsd(xmm1, *0xdd40);
    xmm2 = intrinsic_movsd(xmm2, *0xdc08);
    goto loc_be09;

loc_bd6b:
    rax = [*_kCAFilterDarkenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd10);
    xmm1 = intrinsic_movsd(xmm1, *0xdd28);
    xmm2 = intrinsic_movsd(xmm2, *0xdd30);
    goto loc_be09;

loc_bd95:
    rax = [*_kCAFilterDarkenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd10);
    xmm1 = intrinsic_movsd(xmm1, *0xdd18);
    xmm2 = intrinsic_movsd(xmm2, *0xdd20);
    goto loc_be09;

loc_bdbf:
    rax = [*_kCAFilterLightenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdd00);
    xmm1 = intrinsic_movsd(xmm1, *0xdd08);
    goto loc_be01;

loc_be01:
    xmm2 = intrinsic_movsd(xmm2, *0xdcf8);
    goto loc_be09;

loc_bde1:
    rax = [*_kCAFilterLightenBlendMode retain];
    xmm0 = intrinsic_movsd(xmm0, *0xdce8);
    xmm1 = intrinsic_movsd(xmm1, *0xdcf0);
    goto loc_be01;
}
```