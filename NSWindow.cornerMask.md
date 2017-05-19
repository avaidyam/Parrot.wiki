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