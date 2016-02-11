#### :cactus: Known issues list
- [Build error for iOS platform. Check dependencies for environment](#build-error-check-dependencies)
- [Missing install conversion data after Non-organic installs for iOS](#missing-install-data-for-ios)

#### Build error. Check dependencies.
Integrated AppsFlyer SDK has restrictions for iOS archs (armv7, arm64, **not** _armv7s_)
- Won't fix
- :hammer: Workaround: fix xcode project for exclude _armv7s_ architecture from valid list or patch cordova for exclude it arch from generated xcode files.

#### Missing install data for iOS
Missing install conversion data after Non-organic installs for iOS.
- Fixed in the AppsFlyer iOS SDK v.4.3.7.
- :wrench: Resolution: update plugin version to v.3.3.2 with updated sdk.
- :hammer: Workaround: use pulic REST API from AppsFlyer.