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