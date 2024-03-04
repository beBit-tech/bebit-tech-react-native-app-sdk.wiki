

#### 1. iOS 找不到 module 的錯誤
![截圖 2024-03-04 下午3 56 45](https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/44d4a865-9a63-4aaa-8a7c-ce8b6e395e5a)
<details>
<summary> Solution </summary>

static framework 跟 flipper 互相衝突


調整 podfile，新增下方這一行
```swift
use_frameworks! :linkage => :static
```
註解下方這一行
```swift
# :flipper_configuration => flipper_config,
```
reference : https://github.com/facebook/flipper/issues/2414
</detail>





