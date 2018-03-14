# Intro

`SkyLight` is the "new" or renamed `CoreGraphicsServices` framework. Not sure why it was repackaged, but it contains several packages within it:
* Windows
* Connection
* Event
* Packages
* Cursor
* PortStreams
* Utilities

---

# Incomplete List of Binaries that use `CGS`:
```
/System/Library/CoreServices/Dock.app/Contents/MacOS/Dock
/System/Library/CoreServices/OSDUIHelper.app/Contents/MacOS/OSDUIHelper
/System/Library/CoreServices/Install in Progress.app/Contents/MacOS/Install in Progress
/System/Library/CoreServices/PIPAgent.app/Contents/MacOS/PIPAgent
/System/Library/CoreServices/ScreenSaverEngine.app/Contents/MacOS/ScreenSaverEngine
/System/Library/CoreServices/ODSAgent.app/Contents/MacOS/ODSAgent
/System/Library/CoreServices/SystemUIServer.app/Contents/MacOS/SystemUIServer
/System/Library/CoreServices/Software Update.app/Contents/Resources/softwareupdate_notify_agent
/System/Library/CoreServices/talagent
/System/Library/CoreServices/Language Chooser.app/Contents/MacOS/Language Chooser
/System/Library/CoreServices/Menu Extras/AirPort.menu/Contents/MacOS/AirPort
/System/Library/CoreServices/Menu Extras/User.menu/Contents/MacOS/User
/System/Library/CoreServices/NotificationCenter.app/Contents/MacOS/NotificationCenter
/System/Library/CoreServices/NetAuthAgent.app/Contents/MacOS/NetAuthAgent
/System/Library/CoreServices/SecurityAgentPlugins/HomeDirMechanism.bundle/Contents/MacOS/HomeDirMechanism
/System/Library/CoreServices/SecurityAgentPlugins/loginwindow.bundle/Contents/MacOS/loginwindow
/System/Library/CoreServices/SecurityAgentPlugins/CryptoTokenKit.bundle/Contents/MacOS/CryptoTokenKit
/System/Library/CoreServices/Setup Assistant.app/Contents/Resources/mbsystemadministration
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/MacOS/ARDAgent
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Support/Shared Screen Viewer.app/Contents/MacOS/Shared Screen Viewer
/System/Library/CoreServices/RemoteManagement/AppleVNCServer.bundle/Contents/MacOS/AppleVNCServer
/System/Library/CoreServices/RemoteManagement/AppleVNCServer.bundle/Contents/Support/LockScreen.app/Contents/MacOS/LockScreen
/System/Library/CoreServices/RemoteManagement/ScreensharingAgent.bundle/Contents/MacOS/ScreensharingAgent
/System/Library/CoreServices/loginwindow.app/Contents/MacOS/loginwindow
/System/Library/CoreServices/Installer Progress.app/Contents/MacOS/Installer Progress
/System/Library/CoreServices/ManagedClient.app/Contents/MacOS/ManagedClient
/System/Library/CoreServices/ManagedClient.app/Contents/PlugIns/MCXToolsInterface.bundle/Contents/MacOS/MCXToolsInterface
/System/Library/CoreServices/diagnostics_agent
/System/Library/CoreServices/UserNotificationCenter.app/Contents/MacOS/UserNotificationCenter
/System/Library/CoreServices/Photo Library Migration Utility.app/Contents/MacOS/Photo Library Migration Utility
/System/Library/PrivateFrameworks/ApplePushService.framework/Versions/A/ApplePushService
/System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
/System/Library/PrivateFrameworks/UniversalAccess.framework/Versions/A/Frameworks/Zoom.framework/Versions/A/Zoom
/System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
/System/Library/PrivateFrameworks/SkyLight.framework/Versions/A/SkyLight
/System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
/System/Library/PrivateFrameworks/FamilyControls.framework/Versions/A/FamilyControls
/System/Library/PrivateFrameworks/FamilyControls.framework/Versions/A/Resources/logoutHelper
/System/Library/PrivateFrameworks/FamilyControls.framework/Versions/A/Resources/parentalcontrolsd
/System/Library/PrivateFrameworks/GraphicsAppSupport.framework/Versions/A/Frameworks/ImageIO.framework/Versions/A/ImageIO
/System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
/System/Library/PrivateFrameworks/CoreMediaIOServicesPrivate.framework/Versions/A/CoreMediaIOServicesPrivate
/System/Library/PrivateFrameworks/Mangrove.framework/Versions/A/Mangrove
/System/Library/PrivateFrameworks/Mangrove.framework/Versions/A/XPCServices/com.apple.CGXPCServicesAgent.xpc/Contents/MacOS/com.apple.CGXPCServicesAgent
/System/Library/PrivateFrameworks/IASUtilities.framework/Versions/A/IASUtilities
/System/Library/PrivateFrameworks/PASampling.framework/Versions/A/PASampling
/System/Library/PrivateFrameworks/Backup.framework/Versions/A/Backup
/System/Library/PrivateFrameworks/SoftwareUpdate.framework/Versions/A/SoftwareUpdate
/System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities
/System/Library/PrivateFrameworks/ScreenReader.framework/Versions/A/Frameworks/ScreenReaderCore.framework/Versions/A/ScreenReaderCore
/System/Library/PrivateFrameworks/PerformanceAnalysis.framework/Versions/A/PerformanceAnalysis
/System/Library/PrivateFrameworks/PerformanceAnalysis.framework/Versions/A/XPCServices/com.apple.PerformanceAnalysis.animationperfd.xpc/Contents/MacOS/com.apple.PerformanceAnalysis.animationperfd
/System/Library/PrivateFrameworks/HelpData.framework/Versions/A/Resources/helpd
/System/Library/PrivateFrameworks/CommerceKit.framework/Versions/A/CommerceKit
/System/Library/PrivateFrameworks/CommerceKit.framework/Versions/A/Resources/storeassetd
/System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/Resources/activateSettings
/System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/SystemAdministration
/System/Library/PrivateFrameworks/GameCenterUI.framework/Versions/A/GameCenterUI
/System/Library/PrivateFrameworks/FinderKit.framework/Versions/A/FinderKit
/System/Library/Frameworks/SecurityInterface.framework/Versions/A/SecurityInterface
/System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
/System/Library/Frameworks/CoreMediaIO.framework/Versions/A/Resources/VDC.plugin/Contents/Resources/VDCAssistant
/System/Library/Frameworks/CoreMediaIO.framework/Versions/A/CoreMediaIO
/System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
/System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Resources/libFontRegistryServer.dylib
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Resources/libATSServer.dylib
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Support/fontworker
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ImageIO.framework/Versions/A/ImageIO
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/HIServices.framework/Versions/A/HIServices
/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/QD.framework/Versions/A/QD
/System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Ink.framework/Versions/A/Ink
/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/HIToolbox.framework/Versions/A/HIToolbox
/System/Library/Frameworks/Security.framework/Versions/A/MachServices/SecurityAgent.bundle/Contents/MacOS/SecurityAgent
/System/Library/Frameworks/Security.framework/Versions/A/MachServices/authorizationhost.bundle/Contents/MacOS/authorizationhost
/System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
/System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay
/System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
/System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
/System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
/System/Library/Frameworks/DrawSprocket.framework/Versions/A/DrawSprocket
```