```
@interface SLComposeServiceViewController : NSViewController <NSTextViewDelegate>

@property (readonly) NSTextView *textView;
@property (readonly, NS_NONATOMIC_IOSONLY) NSString *contentText;
@property (copy, NS_NONATOMIC_IOSONLY) NSString *placeholder;
@property (strong, NS_NONATOMIC_IOSONLY) NSNumber *charactersRemaining;

- (void)presentationAnimationDidFinish;

- (void)didSelectPost;
- (void)didSelectCancel;
- (void)cancel;

- (BOOL)isContentValid;
- (void)validateContent;

@end

@interface SLComposeServiceViewController (Private)

+ (id)keyPathsForValuesAffectingImage;

@property NSUInteger mainItemIndex;
@property BOOL timedOutComputingThumbnail;
@property(readonly, retain) id selectedAccount;
@property(readonly) SLXShareLocationController *locationController;
@property(readonly) NSPopUpButton *audiencePopUpButton;
@property(readonly) NSPopUpButton *accountsPopUpButton;
@property(readonly) NSTextView *messageTextView;
@property(readonly) NSButton *sendButton;
@property(readonly) NSButton *cancelButton;
@property BOOL showsCompletionPopUpInMessage;
@property(readonly) CGRect imageContentFrame;
@property(readonly) CGRect imageFrame;
@property(readonly) NSImage *decoratedImage;
@property(readonly) NSImage *image;
@property(readonly) NSImageView *imageView;
@property BOOL showsAudiencePopUp;
@property BOOL showsAccountsPopUp;
@property BOOL showsProgressIndicator;
@property BOOL showsLocationPin;
@property BOOL showsRemainingCharactersCounter;
@property(retain) NSString *message;
@property NSInteger textureStyle;
@property(readonly) NSString *contentText;
@property(getter=isPreviewImageVisible) BOOL previewImageVisible;
@property NSImage *previewImage;
@property CALayer *previewImageLayer;
@property NSString *placeholderText;

- (id)displayNameForLocation:(id)arg1;
- (id)locationController:(id)arg1 displayNameForLocation:(id)arg2;
- (void)stopUpdatingLocation;
- (void)startUpdatingLocation;
- (BOOL)supportsLocation;

- (void)contentDidChange;
- (void)_send:(id)arg1;
- (void)_cancel:(id)arg1;

- (CGRect)imageContentFrameForItemProvider:(id)arg1;
- (CGRect)imageFrameForItemProvider:(id)arg1;
- (id)imageForItemProvider:(id)arg1;

- (void)audiencePopUpChanged:(id)arg1;
- (void)accountsPopUpChanged:(id)arg1;
- (void)adjustAudiencePopUpFrame;
- (void)adjustAccountsPopUpFrame;
- (void)adjustTextFrame;
- (void)_updateSpaceBetweenImageAndPopUp;
- (void)displayErrorString:(NSString *)errorString;
- (void)_makeUIBusy:(BOOL)busy showsProgressIndicator:(BOOL)showIndicator;

- (id)mainItem;
- (BOOL)wantsPaperclip;
- (void)_validateUI;
- (void)_updateCharactersCountField;
- (unsigned long long)_alertCharacterThreshold;
- (BOOL)_canSendMediaWithNoText;
- (void)_validateSendButton;
- (void)_setupUIWithInputItems;
- (void)_messageTextViewDidScroll:(id)arg1;
- (void)activateFirstResponder;
- (BOOL)_areAttachmentsReady;

@end

///

@interface SLXShareLocationController : NSViewController

+ (id)keyPathsForValuesAffectingCurrentLocationDisplayName;
+ (id)keyPathsForValuesAffectingCurrentLocation;

@property(retain) id <SLXShareLocationControllerDelegate> delegate;
@property(copy) CDUnknownBlockType updateLocationsBlock;
@property NSInteger currentLocationIndex;
@property(readonly) id currentLocation;
@property(copy) NSArray *locations;
@property NSInteger status;
@property BOOL enabled;

- (void)locationPopupChanged:(id)arg1;
- (void)locationClicked:(id)arg1;
- (id)currentLocationDisplayName;
- (void)updateFailedAndIsUnavailable:(BOOL)arg1;
- (void)_showRemoveImage;
- (void)_showAndUpdateArrowImage;
- (void)_removeTrackingAreaForButton;
- (void)_addTrackingAreaForButton;
- (void)_updateLocationsPopupWidth;
- (void)_updateLocationsPopup;
- (id)_titleForLocation:(id)arg1;
- (void)invalidate;
- (id)initWithParentView:(id)arg1;
- (BOOL)isTextDirectionRTL;

@end
```