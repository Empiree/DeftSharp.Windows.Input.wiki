
# Keyboard

These classes provide global control and observation of the keyboard.

# KeyboardListener

The KeyboardListener class provides the ability to subscribe to global keyboard input events. This allows you, to get the information you need about the user's presses, sequences and key combinations. The whole operation of this class is based on subscriptions, you can subscribe to different events, customizing the configuration to suit your needs.

This class stores active subscriptions in properties: `Keys`, `Sequences` and `Combinations`.

Each object of the KeyboardListener class stores its own subscriptions. Keep this in mind when you use the `Unsubscribe` methods.

> [!NOTE]
> **Best Practice:** Before closing the application, unsubscribe from all events. This allows the application to release all the system resources it is using.

## Available subscription options

- Subscribe
- SubscribeAll
- SubscribeOnce
- SubscribeSequence
- SubscribeSequenceOnce
- SubscribeCombination
- SubscribeCombinationOnce

## Subscribe to the press event

In order to subscribe to press events, you need to call one of the subscribe method. 

```c#
var keyboardListener = new KeyboardListener();

// Subscription for each click
keyboardListener.Subscribe(Key.Space, key => Trace.WriteLine($"The {key} was pressed"));

// One-time subscription
keyboardListener.SubscribeOnce(Key.Space, key => Trace.WriteLine($"The {key} was pressed"));

// Subscription with interval and event type
keyboardListener.Subscribe(Key.Space, (key, eventType) =>
{
    Trace.WriteLine($"The {key} was pressed")
},
TimeSpan.FromSeconds(1), // Interval of callback triggering
KeyboardEvent.Up); // Subscribe to up events
```

Each subscription method returns a subscription object with all the details. Including the unique identifier and event type.

## Unsubscribe from the event

You can unsubscribe from an event using several options. Unsubscribe by GUID, by key, and unsubscribe from all events at once.

```c#
// Subscribe to the event
var subscription = keyboardListener.Subscribe(Key.A, key => { });
            
// 3 different unsubscribe options
keyboardListener.Unsubscribe(subscription.Id);
keyboardListener.Unsubscribe(Key.A);
keyboardListener.UnsubscribeAll(); 
```

## Get the current state of the keys

You can get information about the current state of the keys. To do this, you can use the already created properties, or you can call the `IsKeyPressed()` method.

```c#
var isNumLockActive = keyboardListener.IsNumLockActive;
var isCapsLockActive = keyboardListener.IsCapsLockActive;
            
var isWinPressed = keyboardListener.IsWinPressed;
var isAltPressed = keyboardListener.IsAltPressed;
var isCtrlPressed = keyboardListener.IsCtrlPressed;
var isShiftPressed = keyboardListener.IsShiftPressed;

var isSpacePressed = keyboardListener.IsKeyPressed(Key.Space);
```

--- 

# KeyboardManipulator

The KeyboardManipulator class provides the ability to control the keyboard. 

> [!NOTE]
> This class works with a single context. Therefore, all your objects of this class have the same state.

## Features

- Prevent input events 
- Set the press interval 
- Simulate of key presses

## Prevent input events

You can prevent global input events by default or with some condition. All locked keys are stored in the `LockedKeys` collection. The keys will be locked until you call the `Release()` method or the application is completed.

```c#
var keyboard = new KeyboardManipulator();
        
// Each press of this button will be ignored
keyboard.Prevent(Key.Delete); 

// Prevent with condition
keyboard.Prevent(Key.Escape, () => 
{
   var currentTime = DateTime.Now;

   return currentTime.Minute > 30;
});

// Release locked keys
keyboard.ReleaseAll();
```

To check the current state of a button you can use the `IsKeyLocked()` method.

```c#
keyboard.Prevent(Key.Space); 

keyboard.IsKeyLocked(Key.Space); // true
```

Also, the class has a `KeyPrevented` event that fires when a press has been prevented by this class.

```c#
keyboard.KeyPrevented += args => Trace.WriteLine($"Pressing the {args.KeyPressed} button has been prevented");
```

## Set the press interval

The interval setting allows you to control the frequency of presses. With `SetInterval()` method, you will set a global interval for pressing a key on the keyboard. As with locked buttons, the interval will remain until you remove it or the application is completed.

```c#
var keyboardManipulator = new KeyboardManipulator();
            
// Space will now trigger no more than once per second
keyboardManipulator.SetInterval(Key.Space, TimeSpan.FromSeconds(1));
            
// Remove interval
keyboardManipulator.ResetInterval(Key.Space); 
            
// Remove interval alternative
keyboardManipulator.SetInterval(Key.Space, TimeSpan.Zero);
```

## Simulate of key presses

You can simulate button presses from the keyboard with this class. The simulated keys are fully compatible with other pressed keys. If you press the Shift button and simulate the call of some key, the Shift modifier will be applied to this input.

```c#
var keyboardManipulator = new KeyboardManipulator();

// Single button press            
keyboardManipulator.Press(Key.Space);

// Combination press
keyboardManipulator.Press(Key.LeftCtrl, Key.V);
```
---

# KeyboardBinder

The KeyboardBinder class provides the ability to modify the bindings of the specified keys. All bindings are stored in the `BoundedKeys` property.

> [!NOTE]
> This class works with a single context. Therefore, all your objects of this class have the same state.

## Change the button bind

To change the button binding, you must call the `Bind()` method. This method always works, even if a bind already exists, it will just change it to a new one.

```c#
var keyboardBinder = new KeyboardBinder();
            
keyboardBinder.Bind(Key.Q, Key.W); 

// Now any time the 'Q' button is triggered, it will behave like the 'W' button
```

## Swap button bindings

In order to swap the button bindings, you can use the `Swap()` method.

```c#
var keyboardBinder = new KeyboardBinder();

keyboardBinder.Swap(Key.Q, Key.W);
            
// Alternative option
            
keyboardBinder.Bind(Key.Q, Key.W);
keyboardBinder.Bind(Key.W, Key.Q);
```

## Get current state

Get the current state of the bindings using the `IsKeyBounded()` method, which returns true/false depending on the existence of the binding. And `GetBoundKey()` method which returns the current key to which the specified key belongs.

```c#
var keyboardBinder = new KeyboardBinder();

keyboardBinder.Bind(Key.Q, Key.W);

keyboardBinder.IsKeyBounded(Key.Q); // true
keyboardBinder.GetBoundKey(Key.Q); // W
keyboardBinder.GetBoundKey(Key.W); // W
```

## Unbind the key

To unbind buttons, you need to call one of the `Unbind()` method overloads.

```c#
var keyboardBinder = new KeyboardBinder();

keyboardBinder.Bind(Key.Q, Key.W);

keyboardBinder.Unbind(Key.Q);

// Alternative option

keyboardBinder.UnbindAll();
```

---

# KeyboardInfo

This class provides various information about the keyboard, both physical and software.

## Get the current keyboard layout

This method helps to find out the active layout of the user.

```c#

var keyboardInfo = new KeyboardInfo();

// Getting the layout
var layout = keyboardInfo.Layout;
            
Trace.WriteLine(layout.Id); // 1033
Trace.WriteLine(layout.LocaleId); // 1033
Trace.WriteLine(layout.Name); // en-US 
Trace.WriteLine(layout.DisplayName); // English (United States)
```

## Get the current keyboard type

Up to 7 basic keyboard types are supported. 

```c#
var keyboardInfo = new KeyboardInfo();

// Getting the type
var type = keyboardInfo.Type;
            
Trace.WriteLine(type.Name); // IBM enhanced (101- or 102-key) keyboard
Trace.WriteLine(type.Value); // 4
```