

### 1. For the iOS error related to modules not being found
![截圖 2024-03-04 下午3 56 45](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/44d4a865-9a63-4aaa-8a7c-ce8b6e395e5a)


#### Solution 1: Resolving Conflict Between Static Frameworks and Flipper

To resolve the conflict between static frameworks and Flipper in your Podfile, you can add the following line:

```swift
use_frameworks! :linkage => :static
```

Then, comment out the following line to avoid the conflict with Flipper configuration:

```swift
❌ :flipper_configuration => flipper_config,
```
#### Solution 2: Specifying Static Frameworks Without Affecting Flipper

If you want to specify static frameworks without affecting Flipper, there's no need to add:

```swift
❌ use_frameworks! :linkage => :static 
```

Instead, add the following to your Podfile:

```swift
static_frameworks = ['Alamofire', 'OmniSegmentKit']
pre_install do |installer|
  installer.pod_targets.each do |pod|
    if static_frameworks.include?(pod.name)
      puts "Overriding the static_frameworks? method for #{pod.name}"
      def pod.build_type;
        Pod::BuildType.new(:linkage => :static, :packaging => :framework)
      end
    end
  end
end

```

Keep the following line without commenting it out:
> [!NOTE]
> This line is not needed if you're using the new architecture in react native


```swift
:flipper_configuration => flipper_config,
```
Reference:：[Status of use_frameworks support? #4405](https://github.com/facebook/flipper/issues/4405#issuecomment-1630312861)

### 2. For the issue of encountering use of undeclared identifier 'OmniSegment' in AppDelegate.m during iOS archiving


#### Solution: Adding to AppDelegate.h

In AppDelegate.h, you need to add the following import statement:

```swift
#import <OmniSegmentKit/OmniSegmentKit-Swift.h>
```

### 3. Resolving Deployment Target Compatibility Issues

<img width="1251" alt="截圖 2025-01-07 中午12 34 23" src="https://github.com/user-attachments/assets/3fa4c3ff-40f0-4139-8cda-5a02f2f5fd2f" />

#### Solution: Setting Correct Deployment Target for Specific Pods

Add the following post_install block to your Podfile to ensure correct deployment target settings:

```swift
post_install do |installer|
  react_native_post_install(
    installer,
    config[:reactNativePath],
    :mac_catalyst_enabled => false,
    :ccache_enabled => podfile_properties['apple.ccacheEnabled'] == 'true',
  )

  # 🛑 Set deployment target for specific pods
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if ['Alamofire', 'OmniSegmentKit'].include?(target.name)
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '12.0'
      end
    end
  end

  # Disable code signing for resource bundles (necessary for Xcode 14)
  installer.target_installation_results.pod_target_installation_results
    .each do |pod_name, target_installation_result|
    target_installation_result.resource_bundle_targets.each do |resource_bundle_target|
      resource_bundle_target.build_configurations.each do |config|
        config.build_settings['CODE_SIGNING_ALLOWED'] = 'NO'
      end
    end
  end
end
```

### 4. WKWebViewConfiguration Interface Declaration Issue

> [!NOTE]
> This issue will be resolved in the [1.1.3](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/releases/tag/1.1.3)


<img width="1143" alt="截圖 2025-01-10 上午11 20 22" src="https://github.com/user-attachments/assets/2a788930-ed0a-4644-8601-e2bf2166e69e" />

#### Current workaround: Add the following import to both AppDelegate.h and AppDelegate.mm

```swift
#import <WebKit/WebKit.h>
```


