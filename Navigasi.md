# Navigasi

* Untuk menavigasi, disini kita dapat menggunakan class navigator_custom.

* pertama import terlebih dahulu class tersebut:
```dart
import 'package:flutterboiler/utils/navigator_custom.dart';
``` 

* untuk mengganti screen yg skr dengan screen yg baru dapat menggunakan 'pushReplacement'.
```dart
context.pushReplacement(to: 'login');
```

* untuk menambah screen diatas screen yg skr dapat menggunakan 'push'
```dart
context.push(to: 'notification');
```
