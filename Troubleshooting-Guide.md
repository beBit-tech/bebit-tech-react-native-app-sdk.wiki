

### 1. iOS 找不到 module 的錯誤
![截圖 2024-03-04 下午3 56 45](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/44d4a865-9a63-4aaa-8a7c-ce8b6e395e5a)

請參考以下兩種解決方案：

#### 解決方案 1：解決靜態框架與 Flipper 的衝突
在 Podfile 中新增：
```swift
use_frameworks! :linkage => :static
```

註解下方：
```swift
❌ :flipper_configuration => flipper_config,
```
#### 解決方案 2：指定靜態框架而不影響 Flipper

不需要新增
```swift
❌ use_frameworks! :linkage => :static 
```

改為在 Podfile 中新增:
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
保留，不需註解：
```swift
:flipper_configuration => flipper_config,
```
參考資料：[Status of use_frameworks support? #4405](https://github.com/facebook/flipper/issues/4405#issuecomment-1630312861)

### 2. iOS archive 遇到 `use of undeclared identifier 'OmniSegment'` in `AppDelegate.m` 的問題

請參考以下解決方案：

#### 解決方案 1：在 AppDelegate.h 中新增：

```swift
#import <OmniSegmentKit/OmniSegmentKit-Swift.h>
```