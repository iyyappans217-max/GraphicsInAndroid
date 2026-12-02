# 🎨 Experiment 07 – Drawing Basic Graphical Primitives

## 🎯 Aim

To create and design an Android application that draws basic graphical primitives such as **Circle, Rectangle, Square, and Line** on the screen using Android Studio.

## 🛠️ Equipment Required

- Android Studio (Latest Version)
- Android SDK
- Android Emulator or Android Device

## 📋 Algorithm

1. Open **Android Studio** and navigate to `File → New → New Project`.
2. Enter the application name as **Graphical** and click **Next**.
3. Select the required Minimum SDK and click **Next**.
4. Choose **Empty Views Activity** and click **Finish**.
5. Design the application layout in `activity_main.xml`.
6. Create a Bitmap and Canvas object in the `MainActivity.java` file.
7. Create a Paint object and set the required color and text size.
8. Use Canvas methods to draw basic graphical primitives:
   - `drawCircle()` – To draw a circle.
   - `drawRect()` – To draw a rectangle and square.
   - `drawLine()` – To draw a line.
   - `drawText()` – To display text.
9. Save the project and run the application.

## 💻 Program

### 1️⃣ activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/imageView1"
        android:layout_width="413dp"
        android:layout_height="736dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### 2️⃣ MainActivity.java

```java
package com.example.graphical;

import androidx.appcompat.app.AppCompatActivity;
import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.drawable.BitmapDrawable;
import android.os.Bundle;
import android.widget.ImageView;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Creating a Bitmap
        Bitmap bg = Bitmap.createBitmap(
                720, 1280, Bitmap.Config.ARGB_8888
        );

        // Setting Bitmap as background for ImageView
        ImageView i = findViewById(R.id.imageView1);
        i.setBackgroundDrawable(new BitmapDrawable(getResources(), bg));

        // Creating Canvas object
        Canvas canvas = new Canvas(bg);

        // Creating Paint object
        Paint paint = new Paint();
        paint.setColor(Color.GREEN);
        paint.setTextSize(50);

        // Drawing a Circle
        canvas.drawText("Circle", 120, 150, paint);
        canvas.drawCircle(200, 350, 150, paint);

        // Drawing a Rectangle
        canvas.drawText("Rectangle", 420, 150, paint);
        canvas.drawRect(400, 200, 650, 700, paint);

        // Drawing a Square
        canvas.drawText("Square", 120, 800, paint);
        canvas.drawRect(50, 850, 350, 1150, paint);

        // Drawing a Line
        canvas.drawText("Line", 500, 800, paint);
        canvas.drawLine(520, 850, 520, 1150, paint);
    }
}
```

## 📱 Output

The application successfully displays the following graphical primitives:

- 🟢 Circle
- 🟩 Rectangle
- 🟩 Square
- ➖ Line
<img width="1003" height="513" alt="image" src="https://github.com/user-attachments/assets/cdfddc9e-371d-4410-a277-25b90a13e58e" />



## ✅ Result

Thus, a simple Android application to create and display basic graphical primitives such as Circle, Rectangle, Square, and Line using Android Studio was successfully developed and executed.

---
