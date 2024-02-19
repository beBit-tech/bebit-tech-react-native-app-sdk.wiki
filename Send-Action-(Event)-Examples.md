
### Prerequisites
- Import OmniSegment SDK in your React Native project.
- Ensure that the OmniSegment is properly initialized and configured.

## Complete Registration
### Syntax and Usage

- Tracking with Email:
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGRecommendRequest,
  OSGRecommendType,
  OSGProduct,
} from "bebit-tech-react-native-app-sdk";

const handleLogin = () => {
    
    OmniSegment.login("omnisegment20240101"); // OmniSegment.login should be called with the unique user identifier (uid) of the member

    OmniSegment.setFCMToken("Test FCM Token from RN");
    OmniSegment.setCurrentPage("Login");

    OmniSegment.setAppId("TestAppId");
    OmniSegment.setAppName("TestAppName");
    OmniSegment.setDeviceId("TestDeviceId");

  
    OmniSegment.trackEvent(event);

    navigation.navigate("Tab", { screen: "Home" });
  };
```