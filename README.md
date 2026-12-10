# Student-Attendance-Management-System
To develop an Android application to enter student details, mark attendance and calculate attendance percentage.

# EXPERIMENT: STUDENT ATTENDANCE MANAGEMENT SYSTEM USING ANDROID STUDIO

## 1. AIM
To design and develop an Android application using Android Studio that allows users to enter student details, mark students as Present or Absent, and calculate the attendance percentage through a user-friendly graphical interface.

## 2. SOFTWARE REQUIREMENTS
- Android Studio
- Java Programming Language
- XML Layout Editor
- Android Emulator or Android Mobile
- Android SDK

## 3. THEORY
Android Studio is an Integrated Development Environment (IDE) used to develop Android applications using Java and XML.

A Student Attendance Management System is an application used to maintain student information and record their daily attendance. It helps faculty members mark attendance and calculate the attendance percentage efficiently.

The application uses the following Android UI components:

- **EditText:** To enter student register number and name.
- **Button:** To add students and mark attendance as Present or Absent.
- **TextView:** To display student details, attendance status and attendance percentage.
- **LinearLayout:** To arrange the user interface components.
- **ScrollView:** To display multiple student records.

Java event-handling methods are used to process student details, record attendance and calculate attendance percentages.

The attendance percentage is calculated using the formula:

Attendance Percentage = (Number of Classes Attended / Total Number of Classes Conducted) × 100

For the application, the percentage can also be calculated based on the number of students marked Present out of the total students entered for a particular attendance session:

Present Percentage = (Number of Students Present / Total Number of Students) × 100

## 4. PROCEDURE
1. Open Android Studio.
2. Select New Project and choose Empty Views Activity.
3. Enter the project name as `StudentAttendance`.
4. Select Java as the programming language.
5. Design the user interface using the XML Layout Editor.
6. Add EditText fields to enter student register number and name.
7. Add a Button to add student details.
8. Add Present and Absent buttons to record attendance.
9. Add TextViews to display student details and attendance summary.
10. Open MainActivity.java and write the Java program to manage student information and attendance.
11. Use setOnClickListener() to handle button-click events.
12. Store student names and attendance status using suitable data structures.
13. Calculate the total number of students and students present.
14. Calculate the attendance percentage using the appropriate formula.
15. Display the attendance summary on the application screen.
16. Execute the application using an Android Emulator or physical Android device.
17. Enter student details, mark attendance and verify the calculated percentage.

## 5. ALGORITHM
1. Start the application.
2. Initialize the Android user interface components.
3. Accept the student register number.
4. Accept the student name.
5. Click the Add Student button.
6. Store the student details.
7. Display the student information.
8. Mark the student as Present or Absent.
9. Count the total number of students.
10. Count the number of students marked Present.
11. Calculate the attendance percentage using:

   Present Percentage = (Present Students / Total Students) × 100

12. Display the attendance summary.
13. Repeat the process for other students.
14. Stop.
# XML CODE
     <?xml version="1.0" encoding="utf-8"?>
    <ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:orientation="vertical"
        android:padding="20dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <TextView
            android:text="STUDENT ATTENDANCE SYSTEM"
            android:textSize="22sp"
            android:textStyle="bold"
            android:gravity="center"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="12dp"/>

        <EditText
            android:id="@+id/etRegNo"
            android:hint="Enter Register Number"
            android:inputType="text"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <EditText
            android:id="@+id/etName"
            android:hint="Enter Student Name"
            android:inputType="textCapWords"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/btnAdd"
            android:text="Add Student"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <TextView
            android:id="@+id/tvSummary"
            android:text="Total: 0 | Present: 0 | Attendance: 0%"
            android:textSize="17sp"
            android:textStyle="bold"
            android:padding="12dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <TextView
            android:text="Student Attendance List"
            android:textSize="18sp"
            android:textStyle="bold"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <LinearLayout
            android:id="@+id/studentContainer"
            android:orientation="vertical"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

    </LinearLayout>
    </ScrollView>
# JAVA PROGRAM
 
    package com.example.studentattendance;

    import android.app.Activity;
    import android.os.Bundle;
    import android.view.View;
    import android.widget.*;

    import java.util.ArrayList;

    public class MainActivity extends Activity {

    EditText etRegNo, etName;
    Button btnAdd;
    TextView tvSummary;
    LinearLayout studentContainer;

    ArrayList<String> studentNames = new ArrayList<>();
    ArrayList<Boolean> attendance = new ArrayList<>();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etRegNo = findViewById(R.id.etRegNo);
        etName = findViewById(R.id.etName);
        btnAdd = findViewById(R.id.btnAdd);
        tvSummary = findViewById(R.id.tvSummary);
        studentContainer = findViewById(R.id.studentContainer);

        btnAdd.setOnClickListener(v -> addStudent());
    }

    void addStudent() {

        String reg = etRegNo.getText().toString().trim();
        String name = etName.getText().toString().trim();

        if (reg.isEmpty() || name.isEmpty()) {
            Toast.makeText(this,
                    "Enter all student details",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        if (studentNames.contains(reg)) {
            Toast.makeText(this,
                    "Register number already exists",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        studentNames.add(reg);
        attendance.add(false);

        LinearLayout row = new LinearLayout(this);
        row.setOrientation(LinearLayout.VERTICAL);
        row.setPadding(8, 12, 8, 12);

        TextView student = new TextView(this);
        student.setText(reg + " - " + name);
        student.setTextSize(17);

        LinearLayout buttons = new LinearLayout(this);

        Button present = new Button(this);
        present.setText("Present");

        Button absent = new Button(this);
        absent.setText("Absent");

        buttons.addView(present,
                new LinearLayout.LayoutParams(0,
                        -2, 1));

        buttons.addView(absent,
                new LinearLayout.LayoutParams(0,
                        -2, 1));

        row.addView(student);
        row.addView(buttons);

        studentContainer.addView(row);

        final int index = attendance.size() - 1;

        present.setOnClickListener(v -> {
            attendance.set(index, true);
            updateSummary();
            Toast.makeText(this, name + " Present",
                    Toast.LENGTH_SHORT).show();
        });

        absent.setOnClickListener(v -> {
            attendance.set(index, false);
            updateSummary();
            Toast.makeText(this, name + " Absent",
                    Toast.LENGTH_SHORT).show();
        });

        etRegNo.setText("");
        etName.setText("");

        updateSummary();
    }

    void updateSummary() {

        int total = attendance.size();
        int present = 0;

        for (boolean status : attendance) {
            if (status) {
                present++;
            }
        }

        double percentage = total == 0 ? 0 :
                (present * 100.0) / total;

        tvSummary.setText(
                "Total: " + total +
                " | Present: " + present +
                " | Attendance: " +
                String.format("%.2f", percentage) + "%"
        );
    }
    }
## 6. EXPECTED OUTPUT

<img width="1600" height="815" alt="image" src="https://github.com/user-attachments/assets/366d52fa-c264-4ff2-9c43-b752bb0a26b6" />

## 7. APPLICATION FEATURES
- User-friendly graphical interface.
- Add student register numbers and names.
- Mark students as Present or Absent.
- Display student attendance details.
- Calculate present and absent counts.
- Calculate attendance percentage automatically.
- Support multiple student entries.
- Validate student information before adding records.

## 8. RESULT
Thus, the Student Attendance Management System Android application was successfully designed and developed using Android Studio with Java and XML. The application allows users to enter student details, mark attendance as Present or Absent, and calculate the attendance percentage successfully.

## 9. CONCLUSION
The experiment provides practical knowledge of Android application development, XML-based user interface design, Java programming, event handling, data management and percentage calculations using Android Studio.
