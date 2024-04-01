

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