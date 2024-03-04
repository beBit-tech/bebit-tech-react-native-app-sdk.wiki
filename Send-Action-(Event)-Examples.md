
### Prerequisites
- Import OmniSegment SDK in your React Native project.
- Ensure that the OmniSegment is properly initialized and configured.


## App Open
### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
} from "@bebit-tech/omnisegment";

const App = () => {
  useEffect(() => {
    
    OmniSegment.setFCMToken("Test FCM Token from RN");
    OmniSegment.setAppId("TestAppId");
    OmniSegment.setAppName("TestAppName");
    OmniSegment.setDeviceId("TestDeviceId");
    const event = OSGEventBuilder.appOpen()
    event.location = 'app://LaunchApp' // you can set your deeplink here, if you have
    event.locationTitle = 'RN Test App @OpenApp'
    OmniSegment.trackEvent(event);
  }, []);
  return (
    <NavigationContainer>
      <Stack.Navigator screenOptions={{ headerShown: false }}>
        <Stack.Screen name='Login' component={LoginScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
};

export default App;

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="893" alt="截圖 2024-02-19 下午1 03 22" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/a2e21145-57b7-4fa1-8f22-686ca2b8327b">

## App Unsubscribe / Logout
### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
} from "@bebit-tech/omnisegment";


const Logout = ({navigation}: any) => {
  return (
    <View style={styles.ImageContainer}>
      <TouchableOpacity
            onPress={() => {
              OmniSegment.logout();
              const event = OSGEventBuilder.appUnsubscribe()
              event.location = 'app://Home'
              event.locationTitle = 'RN Test App @Home'
              OmniSegment.trackEvent(event);
              
              navigation.navigate("Login");

            }}
          >
      <Image
        source={require('../assets/app_images/avatar.png')}
        style={styles.Image}
      />
      </TouchableOpacity>
    </View>
  );
};


export default ProfilePic;

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.



<img width="894" alt="截圖 2024-02-19 晚上8 02 13" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/4b88fdcc-3c78-470b-955d-6faed5a1955c">


## Complete Registration
### Syntax and Usage

- Tracking with Email:
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGRecommendRequest,
  OSGRecommendType,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const RegisterScreen = ({ navigation }: any) => {
  const handleRegister = () => {
    OmniSegment.setCurrentPage("Register");

    const event = OSGEventBuilder.completeRegistration({email: 'renee@bebit-tech.com'})
    event.location = 'app://Register' // you can set your deeplink here
    event.locationTitle = 'Register'
    OmniSegment.trackEvent(event);

    navigation.navigate("Tab", { screen: "Home" });
   };

 return (
   <View style={styles.container}>
      <TouchableOpacity style={styles.button} onPress={handleLogin}>
        <Text style={styles.buttonText}>Login</Text>
      </TouchableOpacity>
   </View>
    )
  };
```
- Tracking with Registration Type:

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGRecommendRequest,
  OSGRecommendType,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const RegisterScreen = ({ navigation }: any) => {
  const handleRegister = () => {
    
    OmniSegment.setCurrentPage("Register");

    const event = OSGEventBuilder.completeRegistration({regType: 'Google'});
    event.location = 'app://Register' // you can set your deeplink here, if you have
    event.locationTitle = 'Register'
    OmniSegment.trackEvent(event);

    navigation.navigate("Tab", { screen: "Home" });
   };

 return (
   <View style={styles.container}>
      <TouchableOpacity style={styles.button} onPress={handleLogin}>
        <Text style={styles.buttonText}>Login</Text>
      </TouchableOpacity>
   </View>
    )
  };
```
### Explanation
- The label dictionary can include various keys like `email` or `regeType`. These keys can be customized based on the data you want to track.
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="889" alt="截圖 2024-02-19 下午1 07 53" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/f17451e2-af63-4891-bbed-ada058415ce7">

## Add To Cart
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const CoffeCardAddToCart = ({
    id,
    index,
    name,
    roasted,
    imagelink_square,
    special_ingredient,
    type,
    prices,
  }: any) => {
    addToCart({
      id,
      index,
      name,
      roasted,
      imagelink_square,
      special_ingredient,
      type,
      prices,
    });
    calculateCartPrice();

    const products: [OSGProduct] = [{ id, name }];
    const event = OSGEventBuilder.addToCart(products)
    event.location = 'app://Home'
    event.locationTitle = 'RN Test App @Home'
    OmniSegment.trackEvent(event);

  };
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="894" alt="截圖 2024-02-19 下午1 48 17" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/ea33c843-e04a-44b7-a557-6cbfa0ff046e">

## Product Impressions
### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const HomeScreen = ({ navigation }: any) => {
  const CoffeeList = useStore((state: any) => state.CoffeeList);

  useEffect(() => {
    OmniSegment.login("omnisegment20240101")
    OmniSegment.setCurrentPage("Home");

    const products: [OSGProduct] = CoffeeList.map((i) => ({id: i.id, name: i.name}))
    const event = OSGEventBuilder.productImpression(products)
    event.location = 'app://Home'
    event.locationTitle = 'RN Test App @Home'
    OmniSegment.trackEvent(event);
  },[])

  return (
    ...
  );
};
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="898" alt="截圖 2024-02-19 下午1 54 15" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/90fcf56d-35a7-480a-bdd0-816f93915e9e">

#### For pages without products, create a product impression event using an empty OSGProduct list to track page views, ensuring complete user engagement analytics.

### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

useEffect(() => {
    OmniSegment.login("omnisegment20240101")
    OmniSegment.setCurrentPage("Home");

    const event = OSGEventBuilder.productImpression([])
    event.location = 'app://Home'
    event.locationTitle = 'RN Test App @Home without any product'
    OmniSegment.trackEvent(event);
  },[])

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="890" alt="截圖 2024-02-19 下午2 27 32" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/a97f1edb-3299-4eeb-9416-7a4404166f01">



## Submit a search
### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const searchCoffee = (search: string) => {
    if (search != "") {
      ListRef?.current?.scrollToOffset({
        animated: true,
        offset: 0,
      });
      setCategoryIndex({ index: 0, category: categories[0] });
      setSortedCoffee([
        ...CoffeeList.filter((item: any) =>
          item.name.toLowerCase().includes(search.toLowerCase())
        ),
      ]);
      const event = OSGEventBuilder.search({label: search})
      event.location = 'app://Home'
      event.locationTitle = 'RN Test App @Home'
      OmniSegment.trackEvent(event);
    }
  };
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="890" alt="截圖 2024-02-19 下午2 00 23" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/260e64e6-626d-408b-8bc6-cebe5080420d">

## Product Clicks
### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const HomeScreen = ({ navigation }: any) => {

  return (
    <FlatList
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => {
            return (
              <TouchableOpacity
                onPress={() => {
                  navigation.push("Details", {
                    index: item.index,
                    id: item.id,
                    type: item.type,
                  });

                  const event = OSGEventBuilder.productClicked([{id:item.id, name: item.name}])
                  event.location = 'app://Home'
                  event.locationTitle = 'RN Test App @Home'
                  OmniSegment.trackEvent(event);
                }}
              >
                <CoffeeCard
                  id={item.id}
                  index={item.index}
                  type={item.type}
                  roasted={item.roasted}
                  imagelink_square={item.imagelink_square}
                  name={item.name}
                  special_ingredient={item.special_ingredient}
                  average_rating={item.average_rating}
                  price={item.prices[2]}
                  buttonPressHandler={CoffeCardAddToCart}
                />
              </TouchableOpacity>
            );
          }}
        />
  );
};
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="896" alt="截圖 2024-02-19 下午2 05 38" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/5be8cd6d-ea1e-4fa0-9842-dde2c2ccad0a">

## Add To Wishlist
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const ToggleFavourite = (favourite: boolean, type: string, id: string) => {
    if (favourite) {
      deleteFromFavoriteList(type, id)
    } else {
      addToFavoriteList(type, id)

      const event = OSGEventBuilder.addToWishlist([{id, name: type}])
      event.location = 'app://Detail'
      event.locationTitle = 'RN Test App @Detail'
      OmniSegment.trackEvent(event);
    }
  };
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="893" alt="截圖 2024-02-19 下午2 12 22" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/5779ff2e-8064-4918-b2e7-c0658df9cc0d">

## Remove from Cart
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

const decrementCartItemQuantityHandler = (id: string, size: string) => {
    decrementCartItemQuantity(id, size);
    calculateCartPrice();

    const products: [OSGProduct] = [{ id, name: size }];
    const event = OSGEventBuilder.removeFromCart(products)
    event.location = 'app://Cart'
    event.locationTitle = 'RN Test App @Cart'
    OmniSegment.trackEvent(event);
  };

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="890" alt="截圖 2024-02-19 下午2 17 25" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/bc1e867b-b2fa-4836-8d20-f475b0f3120d">

## Checkout
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

 useEffect(() => {
    OmniSegment.setCurrentPage("Cart");
    const products: [OSGProduct] = CartList.map((item: any) => ({id: item.id, name: item.name}));
    const event = OSGEventBuilder.checkout(products)
    event.location = 'app://Cart'
    event.locationTitle = 'RN Test App @Cart'
    OmniSegment.trackEvent(event);

  }, [])
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="894" alt="截圖 2024-02-19 下午2 22 20" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/0b118036-3f95-4180-b6a8-a3113fd5b58a">

## Product detail Impressions
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

useEffect(() => {
    OmniSegment.setCurrentPage("Detail");

    const event = OSGEventBuilder.productImpression([{id: ItemOfIndex.id, name: ItemOfIndex.name}])
    event.location = 'app://Detail'
    event.locationTitle = 'RN Test App @Detail'
    OmniSegment.trackEvent(event);
  }, [])

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="895" alt="截圖 2024-02-19 下午2 33 06" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/c487bbaf-98f2-4665-9dff-a36c28ed4520">

## Purchases
### Syntax and Usage
```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

 const buttonPressHandler = () => {
    setShowAnimation(true);
    addToOrderHistoryListFromCart();
    calculateCartPrice();

    const products: [OSGProduct] = CartList.map((item: any) => ({id: item.id, name: item.name}));
    const event = OSGEventBuilder.purchase(`transactionId-${test}`,amount, products)
    event.location = 'app://Payment'
    event.locationTitle = 'RN Test App @Payment'
    event.transactionShipping = "300"
    event.transactionTax = "500"

    OmniSegment.trackEvent(event);
   
    setTimeout(() => {
      setShowAnimation(false);
      navigation.navigate('Home');
    }, 2000);
  };

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="896" alt="截圖 2024-02-19 下午3 00 20" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/9a8f4b86-a540-47fd-9400-cf2c85a48f5a">

## Custom Event

Please ensure the custom event predefined in OmniSegment as per the guidelines on [Custom Event documentation](https://github.com/omnitag/omnitag/wiki/%E8%87%AA%E5%AE%9A%E7%BE%A9%E4%BA%8B%E4%BB%B6-Custom-Event)

### Syntax and Usage

```Typescript
import OmniSegment, {
  OSGEventBuilder,
  OSGProduct,
} from "@bebit-tech/omnisegment";

   return (
    <View style={styles.ScreenContainer}>
     {PaymentList.map((data: {name: string, icon: string, isIcon: boolean}) => (
            <TouchableOpacity
              key={data.name}
              onPress={() => {
                setPaymentMode(data.name);

                const event = OSGEventBuilder.custom('PaymentMode', data.name)
                event.location = 'app://Payment'
                event.locationTitle = 'RN Test App @Payment'

                OmniSegment.trackEvent(event);
              }}>
              <PaymentMethod
                paymentMode={paymentMode}
                name={data.name}
                icon={data.icon}
                isIcon={data.isIcon}
              />
            </TouchableOpacity>
          ))}
    </View>
  );
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="888" alt="截圖 2024-02-19 下午3 36 43" src="https://github.com/beBit-tech/bebit-tech-react-native-app-sdk/assets/32828379/9fb672db-b951-46cf-904e-de539aaee3eb">

