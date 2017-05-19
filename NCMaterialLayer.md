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