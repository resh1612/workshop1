## WORKSHOP 01 
## ADDITION OF TWO NUMBERS


## AIM: 
To develop an Android application that takes two numbers as input from the user, calculates their sum, and displays the result on the screen.

## EQUIPMENTS REQUIRED:
Android Studio(Min. required Artic Fox)

## ALGORITHM:

Step 1: Open Android Studio, click File → New → New Project.

Step 2: Type the Application name (e.g., AdditionApp) and click Next.

Step 3: Select the Minimum SDK and click Next.

Step 4: Choose Empty Activity and click Next, then click Finish.

Step 5: Design the layout in activity_main.xml with two EditTexts, one Button, and one TextView.

Step 6: Initialize UI components in MainActivity.java.

Step 7: Write code to read input numbers, perform addition, and display the result in TextView.

Step 8: Handle invalid input using try-catch.

Step 9: Save the project and run the application.

## PROGRAM:
MainActivity.java
```
package com.example.workshop;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.*;
import android.view.View;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    Button btnAdd;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        btnAdd = findViewById(R.id.btnAdd);
        result = findViewById(R.id.result);

        btnAdd.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                try {
                    double n1 = Double.parseDouble(num1.getText().toString());
                    double n2 = Double.parseDouble(num2.getText().toString());
                    double sum = n1 + n2;
                    result.setText("Sum: " + sum);
                } catch (NumberFormatException e) {
                    result.setText("Please enter valid numbers");
                }
            }
        });
```
activity_main.xml

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp"
    android:background="#F4F6F9">

    <TextView
        android:id="@+id/title"
        android:text="Addition App"
        android:textSize="24sp"
        android:textStyle="bold"
        android:textColor="#333333"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp"
        android:layout_gravity="center" />

    <EditText
        android:id="@+id/num1"
        android:hint="Enter First Number"
        android:inputType="numberDecimal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="12dp"
        android:textColor="#000000"
        android:background="#FFFFFF"
        android:layout_marginBottom="16dp" />

    <EditText
        android:id="@+id/num2"
        android:hint="Enter Second Number"
        android:inputType="numberDecimal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="12dp"
        android:textColor="#000000"
        android:background="#FFFFFF"
        android:layout_marginBottom="24dp" />

    <Button
        android:id="@+id/btnAdd"
        android:text="Add"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:backgroundTint="#6200EE"
        android:textColor="#FFFFFF"
        android:textSize="16sp"
        android:layout_marginBottom="20dp" />

    <TextView
        android:id="@+id/result"
        android:text="Result will appear here"
        android:textSize="18sp"
        android:textColor="#000000"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center" />

</LinearLayout>
    }
}

```

## OUTPUT:

![WhatsApp Image 2025-10-07 at 22 30 41_77270309](https://github.com/user-attachments/assets/49773427-f1fe-4195-a410-206a218d5097)

![WhatsApp Image 2025-10-07 at 22 31 06_9f84c715](https://github.com/user-attachments/assets/e32e36db-50ca-4f92-923c-1443bee8dd2e)

## RESULT:
Thus, a simple Android app to add two numbers and display the result was developed and executed successfully.


