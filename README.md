# ViaLink iOS SDK

[![ViaLink — Deep links for 6 platforms. Start free.](docs/banner-en.png)](https://vialink.app/?utm_source=github&utm_medium=readme&utm_campaign=ios-sdk)

**English** | [한국어](README.ko.md)

iOS SDK for the ViaLink deep link infrastructure service.

One link routes automatically across iOS, Android, and Web. When the app is not
installed, the user is sent to the App Store and still lands on the intended screen on
first launch (deferred deep linking). Click, install, open, event, and payment all flow
through a single attribution pipeline.

Unlike most deep link and attribution tools, which require a sales call and an annual
contract, **ViaLink is free to start.** No credit card — all six platform SDKs are
available the moment you sign up.

**→ [vialink.app](https://vialink.app/?utm_source=github&utm_medium=readme&utm_campaign=ios-sdk)**

## Opens the app from in-app browsers, too

Links shared on KakaoTalk, Naver, LINE, Instagram, or Threads open in the app's built-in
browser, where Universal Links and App Links often don't fire. ViaLink's link server
detects the in-app browser and takes the route that works there:

- **KakaoTalk · Naver · LINE (iOS)** — hands the link off to Safari automatically, so the Universal Link fires
- **Android in-app browsers** — launches the app with an `intent://` URL, falling back to the store if it isn't installed
- **Instagram · Facebook · Threads and others** — tries your app's custom URL scheme (if registered) and shows an "Open in external browser" guide as a backup

This runs on the link server — no extra SDK code needed.

## Features

- **Deep link routing** — automatic handling of Universal Links / Custom URL Schemes
- **Deferred deep linking** — fingerprint-based matching on the first launch after install
- **Event tracking** — batched delivery of custom events
- **Payment attribution** — records payment attempts and automatically attaches `link_id`
- **Link creation** — generate deep links from within the app (static/dynamic)

## Requirements

- iOS 15.0+
- Swift 5.9+
- Xcode 15+

## Installation

### Swift Package Manager

```
Xcode > File > Add Package Dependencies
URL: https://github.com/aresjoydev/vialink-ios-sdk
```

## Usage

### 1. Initialization and receiving links

```swift
import ViaLinkCore

@main
struct iosApp: App {
    init() {
        ViaLinkSDK.shared.configure(apiKey: "YOUR_API_KEY")
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .onOpenURL { url in
                    // Receive a Custom URL Scheme
                    ViaLinkSDK.shared.handleURL(url)
                }
                .onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { userActivity in
                    // Receive a Universal Link
                    ViaLinkSDK.shared.handleUniversalLink(userActivity)
                }
        }
    }
}
```

### 2. Deep link callbacks

```swift
// Receive Universal Links / custom schemes
ViaLinkSDK.shared.onDeepLink { data in
    print("path: \(data.path)")
    print("params: \(data.params)")
}

// Deferred deep link (matched after the first install)
ViaLinkSDK.shared.onDeferredDeepLink { data, error in
    if let error = error {
        print("match failed: \(error.message)")
        return
    }
    if let data = data {
        print("deferred: \(data.path)")
    } else {
        print("no match (organic)")
    }
}
```

A link can also carry a value (up to two extra path segments) and a query string. Both callbacks
deliver them in `data.params`:

- **`_dynamic`** — the value: `https://vialink.app/{slug}/{code}/123` → `123`. Two segments (`…/{code}/A/B`) arrive joined as `A/B`, up to 200 characters in total. `data.dynamicValues` gives the same value split by segment: `["A", "B"]`.
- **`_query`** — the query as a JSON object string: `…/{code}?ref=kakao&x=2` → `{"ref":"kakao","x":"2"}`. `fp`, `chooser`, and `vl_ct` are reserved by ViaLink and left out.

The custom-scheme URLs the link server builds for in-app browsers
(`{scheme}://{slug}/{code}[/{value}]?…&fp=…`) go through `handleURL(_:)` the same way. Your
app's own deep links carry no `fp` (e.g. `myapp://profile/123`), so `handleURL(_:)` returns
`false` and leaves them to you.

### 3. Pull API

```swift
// Synchronous (returns the cached value immediately)
let deepLink = ViaLinkSDK.shared.getDeepLinkData()
let deferred = ViaLinkSDK.shared.getDeferredLinkData()

// Asynchronous (waits until the result arrives)
Task {
    let deepLinkAsync = try? await ViaLinkSDK.shared.awaitDeepLinkData()    // 3-second timeout
    let deferredAsync = try? await ViaLinkSDK.shared.awaitDeferredLinkData() // first launch: waits for the match result / later launches: returns nil immediately
}
```

### 4. Event tracking

```swift
ViaLinkSDK.shared.track("purchase", data: [
    "product_id": "12345",
    "revenue": "29900",
    "currency": "KRW"
])
```

### 5. Payment tracking

```swift
Task {
    do {
        let result = try await ViaLinkSDK.shared.payment.initiated(
            PaymentInitiatedArgs(
                orderId: "ORDER-1234",
                amount: 29900,
                currency: "KRW",
                paymentMethod: "apple_pay"
            )
        )
        print("Success: \(result.success), EventId: \(result.paymentEventId)")
    } catch {
        print("Payment Error: \(error.localizedDescription)")
    }
}
```

### 6. Link creation

```swift
Task {
    do {
        let url = try await ViaLinkSDK.shared.createLink(
            path: "/product/12345",
            data: ["promo_code": "FRIEND_SHARE"],
            campaign: "referral",
            linkType: "dynamic" // when click tracking is needed
        )
        print("created link: \(url)")
    } catch {
        print("creation failed: \(error.localizedDescription)")
    }
}
```

## Sample project

See the runnable Xcode sample project in the `sample/ViaLinkSample/` directory.

## Documentation

- [SDK Guide](https://docs.vialink.app/#sdk-ios-install)

## License

Proprietary — © 2026 Aresjoy Inc. All rights reserved.
Use is governed by the [ViaLink Terms of Service](https://vialink.app/terms). See [LICENSE](LICENSE).
