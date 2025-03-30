## Flutter Widgets Overview Tutorial


### What Are Widgets?

In Flutter, everything you see on the screen is a **Widget**. Widgets are the basic building blocks of the user interface in Flutter. They represent parts of the screen, such as buttons, text, images, and layouts.

Widgets can be:
- **Stateless**: These widgets don’t change over time and remain constant throughout their lifetime.
- **Stateful**: These widgets change over time and can update based on user interactions or other factors.

---

### Key Types of Flutter Widgets

Let’s break down the two main categories of widgets in Flutter:

#### 1. Stateless Widgets
A **Stateless Widget** is a widget that doesn't change during the lifetime of the app. It remains the same unless the app is restarted. Stateless widgets are ideal for content that doesn’t depend on user interaction.

##### Example: **Text Widget**
```dart
Text('Hello, Flutter!')
```
This is a simple example of a **Stateless Widget**. It displays static text and doesn't change.

---

#### 2. Stateful Widgets
A **Stateful Widget** can change during its lifetime. It is used for dynamic content that changes based on user input or other factors like time or data from a server.

##### Example: **Button Widget**
```dart
RaisedButton(
  onPressed: () {
    print('Button Pressed!');
  },
  child: Text('Press Me'),
)
```
This is a **Stateful Widget** because the button’s state changes when pressed (e.g., changing color, performing an action).

---

### Common Flutter Widgets

#### 1. **Text Widget**
The `Text` widget is used to display a string of text.

##### Example:
```dart
Text('Welcome to Flutter!')
```
**Explanation**: This widget displays the text `Welcome to Flutter!` on the screen.

#### 2. **Container Widget**
The `Container` widget is a box model that allows you to customize its size, padding, margins, decoration, and more.

##### Example:
```dart
Container(
  padding: EdgeInsets.all(20),
  color: Colors.blue,
  child: Text('This is inside a container!'),
)
```
**Explanation**: The `Container` widget is used to add padding and a blue background color around the `Text` widget.

#### 3. **Column Widget**
The `Column` widget is used to arrange widgets vertically (top to bottom).

##### Example:
```dart
Column(
  children: <Widget>[
    Text('First Widget'),
    Text('Second Widget'),
    Text('Third Widget'),
  ],
)
```
**Explanation**: The `Column` widget stacks the three `Text` widgets vertically.

#### 4. **Row Widget**
The `Row` widget is used to arrange widgets horizontally (left to right).

##### Example:
```dart
Row(
  children: <Widget>[
    Icon(Icons.star),
    Text('Star Icon'),
  ],
)
```
**Explanation**: The `Row` widget places an icon and text next to each other.

#### 5. **Image Widget**
The `Image` widget displays an image in the app. You can use it to display images from the network, assets, or files.

##### Example:
```dart
Image.network('https://flutter.dev/images/flutter-logo-sharing.png')
```
**Explanation**: This widget fetches an image from the internet and displays it on the screen.

---

### Widget Tree in Flutter

Widgets in Flutter are organized in a tree-like structure called the **Widget Tree**. The widget tree defines the relationship between widgets. Each widget can have child widgets, which are placed inside it. This creates a hierarchy.

For example:
```dart
Column(
  children: <Widget>[
    Container(
      padding: EdgeInsets.all(10),
      child: Text('This is a container inside the column!'),
    ),
    RaisedButton(
      onPressed: () {
        print('Button Pressed!');
      },
      child: Text('Press Me'),
    ),
  ],
)
```

Here’s the hierarchy:
- `Column` is the parent widget.
- `Container` and `RaisedButton` are child widgets of the `Column`.

---

### Stateful vs Stateless Widgets

#### Stateless Widgets:
- Do not require mutable state.
- Only get built once and do not change.
  
##### Example:
```dart
Text('Hello World')
```

#### Stateful Widgets:
- Can change state during the app's lifetime.
- Rebuilds itself when state changes.

##### Example:
```dart
class MyButton extends StatefulWidget {
  @override
  _MyButtonState createState() => _MyButtonState();
}

class _MyButtonState extends State<MyButton> {
  int _count = 0;

  void _incrementCounter() {
    setState(() {
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        Text('Button pressed $_count times'),
        RaisedButton(
          onPressed: _incrementCounter,
          child: Text('Press Me'),
        ),
      ],
    );
  }
}
```
**Explanation**: Here, `MyButton` is a Stateful widget. When the button is pressed, the state of `_count` is updated, and the widget rebuilds to reflect the updated count.

---

### Conclusion

Widgets are the heart of Flutter. Understanding how to use **Stateless** and **Stateful** widgets allows you to create powerful and dynamic mobile apps. By organizing your widgets efficiently, you can create beautiful user interfaces and interactive experiences for your users.

---

### Visual Examples of Flutter Widgets

- **Text Widget**:  
  ![Text Widget](https://flutter.dev/images/flutter-logo-sharing.png)

- **Container Widget**:  
  ![Container Widget](https://i.pinimg.com/originals/26/f4/56/26f456b680083a273fc918d08000d1c4.jpg)

- **Column Widget**:  
  ![Column Widget](https://www.fluttercampus.com/_img/flutter_row_column_widgets.jpg)

- **Row Widget**:  
  ![Row Widget](https://flutter.dev/assets/flutter-row-widget-8b6c5a75ee8f6b1e97f9d9d7fe13a99d8f71b26202f8c33a1d57d69cf9d54490.png)

