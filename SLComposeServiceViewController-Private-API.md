```
@interface SLComposeServiceViewController : NSViewController <NSTextViewDelegate>

+ (id)keyPathsForValuesAffectingImage;

@property unsigned long long mainItemIndex;
@property BOOL timedOutComputingThumbnail;
@property(readonly, retain) id selectedAccount;
@property(readonly) SLXShareLocationController *locationController;
@property(readonly) NSPopUpButton *audiencePopUpButton;
@property(readonly) NSPopUpButton *accountsPopUpButton;
@property(readonly) NSTextView *messageTextView;
@property(readonly) NSButton *sendButton;
@property(readonly) NSButton *cancelButton;
@property(copy) NSString *placeholder;
@property BOOL showsCompletionPopUpInMessage;
@property(retain) NSNumber *charactersRemaining;
@property(readonly) struct CGRect imageContentFrame;
@property(readonly) struct CGRect imageFrame;
@property(readonly) NSImage *decoratedImage;
@property(readonly) NSImage *image;
@property BOOL showsAudiencePopUp;
@property BOOL showsAccountsPopUp;
@property BOOL showsProgressIndicator;
@property BOOL showsLocationPin;
@property BOOL showsRemainingCharactersCounter;
@property(retain) NSString *message;
@property int textureStyle;
@property(readonly) NSString *contentText;
@property(readonly) NSTextView *textView;

- (id)displayNameForLocation:(id)arg1;
- (id)locationController:(id)arg1 displayNameForLocation:(id)arg2;
- (void)stopUpdatingLocation;
- (void)startUpdatingLocation;
- (BOOL)supportsLocation;
- (id)textView:(id)arg1 willShowSharingServicePicker:(id)arg2 forItems:(id)arg3;
- (void)textViewDidChangeSelection:(id)arg1;
- (void)contentDidChange;
- (void)didSelectPost;
- (void)_send:(id)arg1;
- (void)didSelectCancel;
- (void)cancel;
- (void)_cancel:(id)arg1;
- (id)previewImageLayer;
- (BOOL)isPreviewImageVisible;
- (void)setPreviewImageVisible:(BOOL)arg1;
- (struct CGRect)imageContentFrameForItemProvider:(id)arg1;
- (struct CGRect)imageFrameForItemProvider:(id)arg1;
- (id)imageForItemProvider:(id)arg1;
- (id)mainItem;
- (id)imageView;
- (BOOL)wantsPaperclip;
- (id)previewImage;
- (void)setPreviewImage:(id)arg1;
- (void)adjustAudiencePopUpFrame;
- (void)adjustAccountsPopUpFrame;
- (void)adjustTextFrame;
- (struct CGRect)_imageFrame;
- (void)_updateSpaceBetweenImageAndPopUp;
- (void)displayErrorString:(id)arg1;
- (void)_makeUIBusy:(BOOL)arg1 showsProgressIndicator:(BOOL)arg2;
- (void)audiencePopUpChanged:(id)arg1;
- (void)accountsPopUpChanged:(id)arg1;
- (void)_validateUI;
- (void)_updateCharactersCountField;
- (unsigned long long)_alertCharacterThreshold;
- (BOOL)_canSendMediaWithNoText;
- (void)_validateSendButton;
- (void)_setupUIWithInputItems;
- (void)_messageTextViewDidScroll:(id)arg1;
- (void)activateFirstResponder;
- (void)validateContent;
- (BOOL)_areAttachmentsReady;
- (BOOL)isContentValid;
- (id)placeholderText;
- (void)setPlaceholderText:(id)arg1;
- (void)presentationAnimationDidFinish;

@end

///

@interface SLXShareLocationController : NSViewController

+ (id)keyPathsForValuesAffectingCurrentLocationDisplayName;
+ (id)keyPathsForValuesAffectingCurrentLocation;

@property(retain) id <SLXShareLocationControllerDelegate> delegate;
@property(copy) CDUnknownBlockType updateLocationsBlock;
@property long long currentLocationIndex;
@property(readonly) id currentLocation;
@property(copy) NSArray *locations;
@property long long status;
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