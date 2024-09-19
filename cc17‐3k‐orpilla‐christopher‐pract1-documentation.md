# cc17-3k-orpilla-christopher-pract1 documentation
let’s make it simple, let’s follow this template given from the activity and design it as we code.

![image](https://github.com/user-attachments/assets/85b11f2c-61a1-4961-b24b-933bbe6a2d17)


## Pre-requisite

- Ability to create and run a project in Android Studio.
- Experience with XML views, which includes Text and Image views.

---

# Firstly, what’s an XML?

- in full name, `extensible markup language` ,  is a markup language used to define data and its structure in a way that is both human-readable and machine-readable. In Android development, XML is commonly used to define the layout and UI elements of an app.
- is used to define the user interface layout of an app. This includes specifying how views (like buttons, text fields, and images) are arranged on the screen.

# Where is my XML?

`Typically`, its in app folder:

```kotlin
 > res > layout > xml > activity_main.xml
```

but in my case, i don’t have it:

![image](https://github.com/user-attachments/assets/acd67caf-9f5a-4e2e-b46c-d1720034d82e)


`Solution`, is to just create the file:

- **Add the `layout` Folder**:
    - In Android Studio, right-click on the `res` folder.
    - Choose `New` > `Directory`.
    - Name the new directory `layout`.
- **Create a New XML Layout File**:
    - Right-click on the newly created `layout` folder.
    - Choose `New` > `Layout Resource File`.
    - Name your XML file (e.g., `activity_main.xml`).
- **Edit Your XML Layout**:
    - Once the XML file is created, you can edit it in the XML editor or design view.
    - You can add various UI components like `TextView`, `ImageView`, `Button`, etc.

### Finally added:

![image](https://github.com/user-attachments/assets/f9d499b0-937a-41c9-98ac-3f191f6c2e00)


---

### Using XML

yes, i believe we can code but , Kotlin has a feature that lets us visualize as we put all together our UI called the `Pallete` . so rather than coding it in the XML file, we use the `Pallete` instead.

### Hierarchy

1 ) at the top, we have `LinearLayout` :

```kotlin
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

</LinearLayout>
```

this is a column and aligns `UI` vertically, as in `y` axis.

2 ) the `Image`

![image](https://github.com/user-attachments/assets/1ac11d49-c9c0-4f43-ae6e-96dcb937922c)


i dragged out the image and imported my picture, and the sizes are not set properly:

![image](https://github.com/user-attachments/assets/a664daa6-0b97-46eb-bac8-8f29c4856d73)


```kotlin
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:src="@drawable/professional_me_enhanced" />
</LinearLayout>
```

we can resize our pic by modifying our `Palette` :

![image](https://github.com/user-attachments/assets/ed9ebdfd-6492-4cf5-959f-42a746736a4c)


### “ I want to lower my picture “

we can drag `View` from our `Palette` and put it above of our `Image` in which will serve as a Spacer View, essentially moving our pic lower:

![image](https://github.com/user-attachments/assets/ca2e8e57-4fd5-4e32-b809-1d03ae9d9aa4)


But a more conventional way seems to be with the use of `Constraints Layouts`.

### What are constraint Layouts?

`ConstraintLayout` is the modern standard in Android UI design because of its flexibility and performance. Properly using it can help create responsive layouts that work across various screen sizes without deeply nested views.

---

### First let’s convert our `Linear Layout` to `Constraint Layout`

![image](https://github.com/user-attachments/assets/534399ce-05c5-4436-9233-09b57c3c5790)


now we do reset!

- revert back the xml code
- and let our `Palette` be empty again

## Redo and now we can be flexible!

![image](https://github.com/user-attachments/assets/2f3602f9-a88b-4e3e-976a-a8cb7d1579e1)


![image](https://github.com/user-attachments/assets/195903b5-2d87-48d0-a801-953c930aa3a4)


```kotlin
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/linearLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView4"
        android:layout_width="235dp"
        android:layout_height="325dp"
        android:contentDescription="TODO"
        android:src="@drawable/professional_me_enhanced"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        tools:layout_editor_absoluteY="68dp"
        tools:ignore="ContentDescription,HardcodedText,MissingConstraints" />

    <EditText
        android:id="@+id/editTextText"
        android:layout_width="252dp"
        android:layout_height="48dp"
        android:layout_marginTop="28dp"
        android:autofillHints=""
        android:ems="10"
        android:inputType="text"
        android:text="@string/christopher_jiovanni_a_orpilla"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.496"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/imageView4"
        tools:ignore="LabelFor,TextSizeCheck" />

    <TextView
        android:id="@+id/textView5"
        android:layout_width="77dp"
        android:layout_height="22dp"
        android:layout_marginTop="16dp"
        android:autofillHints=""
        android:text="@string/it_student"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/editTextText"
        tools:ignore="TextSizeCheck" />

    <EditText
        android:id="@+id/editTextText2"
        android:layout_width="256dp"
        android:layout_height="48dp"
        android:layout_marginBottom="20dp"
        android:ems="10"
        android:inputType="text"
        android:text="@string/_09687763882"
        app:layout_constraintBottom_toTopOf="@+id/editTextText3"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.632"
        app:layout_constraintStart_toStartOf="parent"
        tools:ignore="Autofill,LabelFor" />

    <EditText
        android:id="@+id/editTextText4"
        android:layout_width="261dp"
        android:layout_height="38dp"
        android:layout_marginBottom="100dp"
        android:ems="10"
        android:inputType="text"
        android:text="christopher.j.@gmail.com"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.64"
        app:layout_constraintStart_toStartOf="parent"
        tools:ignore="Autofill,HardcodedText,LabelFor,TouchTargetSizeCheck,TextSizeCheck" />

    <EditText
        android:id="@+id/editTextText3"
        android:layout_width="261dp"
        android:layout_height="48dp"
        android:layout_marginBottom="20dp"
        android:ems="10"
        android:inputType="text"
        android:text="Jubibani"
        app:layout_constraintBottom_toTopOf="@+id/editTextText4"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.64"
        app:layout_constraintStart_toStartOf="parent"
        tools:ignore="Autofill,DuplicateSpeakableTextCheck,HardcodedText,LabelFor" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

# Emulator might not display XML

I think, we’re getting there! now, before running it on emulator, we have to link xml first.

## currently our `Activity.kt` :

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            Pract1Theme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    Greeting(
                        name = "Android",
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}
```

1 ) Make sure `R.layout.activity_main` matches your XML layout file name (`activity_main.xml`)

- `R.layout.activity_main` is a reference to the `activity_main.xml` file in the `res/layout` directory.
- When you call `setContentView(R.layout.activity_main)`, it inflates (i.e., renders and loads) the layout specified in `activity_main.xml` as the content for the current activity (e.g., `MainActivity`).

### Revise the code to:

```kotlin
package com.example.pract1 //this might be different depending on your project name

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.enableEdgeToEdge

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)

    }
}

```

now it shows on emulator:

![image](https://github.com/user-attachments/assets/15e2e819-4881-42b8-b7c3-aefbf2af12c6)


---

### `TextView` vs `PlainText`

- i misused the plain text so i changed it to text view.

![image](https://github.com/user-attachments/assets/99d5b6d6-ef66-4a1b-91c9-e6e7218fb86f)


### **Comparison**

- **Static vs. Editable**:
    - `TextView` is for displaying text that cannot be changed by the user.
    - `EditText` is for input fields where users can type or modify text.
- **Use Cases**:
    - Use `TextView` for labels, instructions, or any text that should remain constant.
    - Use `EditText` for forms, user input fields, and any scenario where you need user interaction.

---

# Adding Attributes:

### Adding colors the Text view

```kotlin
android:textColor="@android:color/white"

```

### Text Size

```kotlin
android:textSize="16sp"
```

### Final Output:

![image](https://github.com/user-attachments/assets/c379ca98-44c7-44fe-9e5c-5f5493b2c195)
