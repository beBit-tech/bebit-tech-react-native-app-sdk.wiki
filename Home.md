
##  React Native SDK Integration Guide



> ℹ️ **iOS**.  
> Minimum supported version: iOS 12 (won’t crash).Required for full functionality: iOS 13+ (event tracking & popup).

> ℹ️ **Android**.  
> Minimum supported version: Android 7. Required for popups: Android 10+.


This guide explains where and when each method should be used, along with a sequence diagram that visualizes the overall flow.

### 1. SDK Initialization

- **[Initialize SDK](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Installation#step-1---adding-the-wrapper)**  

  - **When:** At the start of your app, typically in your root component  
  - **Purpose:** Sets up the SDK with your API key and TID.
  ```typescript
  import OmniSegment from 'bebit-tech-react-native-app-sdk';
  
  OmniSegment.initialize("YOUR_API_KEY", "YOUR_PLATFORM_TID");
  ```

### 2. Override Default App and Device Information

- **[setAppId, setAppVersion, setAppName, setDeviceId](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Track-events)**  
  - **When:** After initialization and before any `trackEvent` calls  
  - **Purpose:** Override the default values (such as Bundle Identifier, Version, App Name, and Device ID) with your own values.
  ```typescript
  OmniSegment.setAppId("your.bundle.id");
  OmniSegment.setAppVersion("1.0.0");
  OmniSegment.setAppName("YourAppName");
  OmniSegment.setDeviceId("your-device-id");
  ```

- **[Set Firebase Cloud Messaging (FCM) Token](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#set-firebase-cloud-messaging-token)**  
  - **When:** After SDK initialization, when you receive the FCM token  
  - **Purpose:** Provides the FCM token to the SDK for push notifications.
  ```typescript
  OmniSegment.setFCMToken("your-fcm-token");
  ```

### 3. User Identity Management

- **[login and logout](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#set-user)**  
  - **When:** On user interaction (e.g., when the login/logout button is tapped)  
  - **Purpose:**  
    - **login:** Call when the user logs in to track the login event and set the user ID.
    ```typescript
    OmniSegment.login("user_uid");
    ```
    - **logout:** Call when the user logs out to track the logout event and clear the user ID.
    ```typescript
    OmniSegment.logout();
    ```

- **[setUid and clearUid](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#set-user)**  
  - **When:** Before tracking events, depending on the user's login state  
  - **Purpose:**  
    - **setUid:** Ensures that events include the user ID when the user is logged in.
    ```typescript
    OmniSegment.setUid("user_uid");
    ```
    - **clearUid:** Ensures that events do not include the user ID when the user is logged out.
    ```typescript
    OmniSegment.clearUid();
    ```

### 4. WebView Management

If your app includes a WebView and you need to track events within it:

- **[Managing WebView Document Location](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#managing-webview-document-location)**  
  - **When:** In apps that contain a WebView  
  - **Purpose:** Allows you to override the default document location in WebView events or reset it back to default.
  ```typescript
  // Set custom WebView location
  OmniSegment.setWebViewLocation("custom_location");
  
  // Reset WebView location to default
  OmniSegment.resetWebViewLocation();
  ```

- **[Integrate OmniSegment SDK with WebView Pages](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#integrate-omnisegment-sdk-with-webview-pages)**  
  - **When:** When configuring your WebView  
  - **Purpose:** To enable proper event tracking in WebView content.
  ```typescript
  // In your WebView component
  const handleMessage = (event) => {
    OmniSegment.handleWebViewMessage(event.nativeEvent.data);
  };
  
  // In your render method
  <WebView
    source={{ uri: 'https://example.com' }}
    onMessage={handleMessage}
    // Other WebView props
  />
  ```

### 5. Popup and Current Page Management

- **[Set Popup Redirect Callback](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#set-popup-redirect-callback)**  
  - **When:** When your popup requires a custom URL redirection  
  - **Purpose:** Allows you to define a callback function to handle the redirection behavior.
  ```typescript
  OmniSegment.setPopupRedirectCallback((url) => {
    // Custom handling of URL redirection
    // For example, navigate to a screen or open a browser
    Linking.openURL(url);
  });
  ```

- **[Set Current Page](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Usage#set-current-page)**  
  - **When:** Every time a user navigates to a new screen  
  - **Purpose:** Updates the current page context so that popups know the current page name.
  ```typescript
  // Call when navigating to a new screen
  OmniSegment.setCurrentPage("HomePage");
  ```

### 6. [Event Tracking](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/wiki/Track-events#track-event)

- **When:** After all the above configurations are completed  
- **Purpose:** To send tracked events (using built-in or custom events) to the OmniSegment server.
- **Methods:** Use `trackEvent` with event objects from `OSGEventBuilder` helpers:
  ```typescript
  import OmniSegment, { OSGEventBuilder, OSGProduct } from 'bebit-tech-react-native-app-sdk';
  
  // Track app open
  OmniSegment.trackEvent(OSGEventBuilder.appOpen());
  
  // Track search
  OmniSegment.trackEvent(OSGEventBuilder.search({ query: "search term" }));
  
  // Track product view
  const product: OSGProduct = {
    id: "product123",
    name: "Product Name",
    price: 19.99,
    category: "Category",
    brand: "Brand"
  };
  OmniSegment.trackEvent(OSGEventBuilder.productImpression([product]));
  
  // Track add to cart
  OmniSegment.trackEvent(OSGEventBuilder.addToCart([product]));
  
  // Track purchase
  OmniSegment.trackEvent(
    OSGEventBuilder.purchase("transaction123", 19.99, [product])
  );
  
  // Track custom event
  OmniSegment.trackEvent(
    OSGEventBuilder.custom("custom_action", "value")
  );
  ```

### Sequence Diagram

Below is a sequence diagram that visualizes the overall flow:

```mermaid
sequenceDiagram
    participant App as React Native App
    participant SDK as OmniSegment SDK
    participant Web as WebView

    %% Step 1: Initialization
    App->>SDK: initialize("YOUR_API_KEY", "YOUR_PLATFORM_TID")
    
    %% Step 2: Set App/Device Info & FCM Token
    App->>SDK: setAppId("your.bundle.id")
    App->>SDK: setAppVersion("1.0.0")
    App->>SDK: setAppName("YourAppName")
    App->>SDK: setDeviceId("your-device-id")
    App->>SDK: setFCMToken("your-fcm-token")
    Note right of SDK: Track app open
    App->>SDK: trackEvent(OSGEventBuilder.appOpen())
    
    %% Step 3: User Identity Management
    alt User logs in
        App->>SDK: login("user_uid")
        App->>SDK: setUid("user_uid")
        Note right of SDK: User ID set for tracking
    else User logs out
        App->>SDK: logout()
        App->>SDK: clearUid()
        Note right of SDK: User ID cleared
    end
    
    %% Step 4: Popup and Page Management
    App->>SDK: setCurrentPage("HomePage")
    App->>SDK: setPopupRedirectCallback(callback)
    
    %% Step 5: WebView Management
    App->>Web: Render WebView
    Web->>App: onMessage event
    App->>SDK: handleWebViewMessage(message)
    App->>SDK: setWebViewLocation("custom_location")
    App->>SDK: resetWebViewLocation()
    
    %% Step 6: Event Tracking
    App->>SDK: trackEvent(OSGEventBuilder.search({query: "term"}))
    App->>SDK: trackEvent(OSGEventBuilder.productImpression([product]))
    App->>SDK: trackEvent(OSGEventBuilder.addToCart([product]))
    App->>SDK: trackEvent(OSGEventBuilder.purchase("id", 19.99, [product]))
```
