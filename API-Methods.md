## API Methods

**`initSdk(options): void`**
Initialize the SDK.

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `options`   | `List`                      | |

**`setCurrencyCode(currencyId): void`**

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `currencyId`   | `String`                      | |

**`setAppUserId(customerUserId): void`**
Set your Customer User ID.

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `customerUserId`   | `String`                      | |

**`setGCMProjectID(GCMProjectID): void`**
Set the GCM API key. AppsFlyer requires a Google Project Number and GCM API Key to enable uninstall tracking.

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `GCMProjectID`   | `String`                      | |

**`registerUninstall(token): void`**
Enables tracking app. uninstalls.

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `token`   | `String`                      | |

**`getAppsFlyerUID(successCB): void`**

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `successCB` | `() => void`                | Success callback |

**`trackEvent(eventName, eventValue): void`**
Tracking in-app events helps you measure and analyze how loyal users discover your app, and attribute them to specific campaigns/media sources. It is recommended to take the time and define the events you want to measure to allow you to track ROI (Return on Investment) and LTV (Lifetime Value).

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `eventName` | `String`                    |  |
| `eventValue` | `Object`                    |  |

**`onInstallConversionDataLoaded(conversionData): void`**

| parameter   | type                        | description |
| ----------- |-----------------------------|--------------|
| `conversionData` | `Object`                    |  |
