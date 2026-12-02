# Ex. 05 Simple Calculator Using Android Studio

## Description
This project demonstrates the development of a simple calculator application using Android Studio. The application is developed using Java and XML and performs basic arithmetic operations such as addition, subtraction, multiplication, and division.

## Features
- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)
- User-friendly interface
- Input validation
- Division-by-zero handling
- Displays the calculated result

## Technologies Used
- Android Studio
- Java
- XML
- Android SDK

## Software Requirements
- Windows 10/11
- Android Studio
- Android Emulator or Android Device

## Aim
To develop a simple calculator application using Android Studio that performs basic arithmetic operations.

## Procedure
1. Open Android Studio and create a new project.
2. Select Empty Views Activity.
3. Set the project name as Calculator.
4. Select Java as the programming language.
5. Design the calculator interface using XML.
6. Add two EditText fields to enter numbers.
7. Add four buttons for arithmetic operations.
8. Write Java code in MainActivity.java to perform calculations.
9. Implement button click listeners for each operation.
10. Run the application using an Android Emulator or physical device.

## Program
```
Developed by: Naveen Kumar E
register number: 212224230181
```
### 1. activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp"
    android:gravity="center">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Simple Calculator"
        android:textSize="26sp"
        android:textStyle="bold"
        android:layout_marginBottom="30dp"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter First Number"
        android:inputType="numberDecimal|numberSigned"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Second Number"
        android:inputType="numberDecimal|numberSigned"/>

    <Button
        android:id="@+id/add"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Addition (+)"/>

    <Button
        android:id="@+id/sub"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Subtraction (-)"/>

    <Button
        android:id="@+id/mul"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Multiplication (*)"/>

    <Button
        android:id="@+id/div"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Division (/)"/>

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Result:"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"
        android:layout_marginTop="20dp"/>

</LinearLayout>
```

### 2. MainActivity.java
```java
package com.example.calculator;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2;
    TextView result;
    Button add, sub, mul, div;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        result = findViewById(R.id.result);

        add = findViewById(R.id.add);
        sub = findViewById(R.id.sub);
        mul = findViewById(R.id.mul);
        div = findViewById(R.id.div);

        add.setOnClickListener(v -> calculate('+'));
        sub.setOnClickListener(v -> calculate('-'));
        mul.setOnClickListener(v -> calculate('*'));
        div.setOnClickListener(v -> calculate('/'));
    }

    void calculate(char operator) {

        String a = num1.getText().toString();
        String b = num2.getText().toString();

        if (a.isEmpty() || b.isEmpty()) {
            Toast.makeText(this, "Enter both numbers",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        double n1 = Double.parseDouble(a);
        double n2 = Double.parseDouble(b);
        double res = 0;

        switch (operator) {
            case '+':
                res = n1 + n2;
                break;

            case '-':
                res = n1 - n2;
                break;

            case '*':
                res = n1 * n2;
                break;

            case '/':
                if (n2 == 0) {
                    Toast.makeText(this, "Cannot divide by zero",
                            Toast.LENGTH_SHORT).show();
                    return;
                }
                res = n1 / n2;
                break;
        }

        result.setText("Result: " + res);
    }
}
```

## Output
<img width="445" height="982" alt="image" src="https://github.com/user-attachments/assets/d4b7a89f-df72-4597-9430-fc1d12102d35" />

## Result
Thus, the simple calculator application was successfully developed and executed using Android Studio. The application performs addition, subtraction, multiplication, and division operations successfully.
