Hospital Patient & Appointment Queue Management System
Project Description
The Hospital Patient & Appointment Queue Management System is a simple menu-driven application developed using the C programming language.

This project helps manage patient appointments in a hospital. It allows users to add patient appointment details, display all appointments, update appointment status, and save or load appointment records using file handling.

The project demonstrates important C programming concepts such as structures, nested structures, arrays of structures, structure pointers, and file handling.

Features
Add Appointment: Enter patient ID, patient name, doctor or department, appointment date, and appointment time.
Display Appointments: View all stored patient appointment details.
Update Appointment Status: Change the appointment status to Pending, Confirmed, Completed, or Cancelled using structure pointers.
Save Appointments: Store appointment details in a text file (appointments.txt).
Load Appointments: Retrieve previously saved appointment details from the file.
Menu-Driven Interface: Perform different operations using a simple menu.
Concepts Used

C Concept	Description
Structures	Stores patient appointment information.
Nested Structures	Uses separate Date and Time structures inside Appointment.
Array of Structures	Stores multiple patient appointments.
Structure Pointers	Updates appointment status using pointers.
File Handling	Saves and loads appointment records.
Switch Case	Handles menu options.
Loops	Repeats menu operations and displays records.
How to Compile and Run
Requirements
C compiler (GCC recommended).
Windows, Linux, or macOS.
Terminal or command prompt.
Step 1: Clone the Repository
Open your terminal and enter:


bash
git clone YOUR_GITHUB_REPOSITORY_URL
Replace YOUR_GITHUB_REPOSITORY_URL with your actual GitHub repository URL.

Step 2: Open the Project Folder

bash
cd YOUR_REPOSITORY_NAME
Step 3: Compile the C Program
If you are using GCC, enter:


bash
gcc main.c -o appointment
Step 4: Run the Program
Windows:


bash
appointment.exe
Linux / macOS:


bash
./appointment
Sample Input and Output
Main Menu

text
===== HOSPITAL APPOINTMENT SYSTEM =====
1. Add Appointment
2. Display Appointments
3. Update Appointment Status
4. Save Appointments to File
5. Load Appointments from File
6. Exit

Enter your choice: 1
Adding an Appointment
Sample Input:


text
Enter Patient ID: 101
Enter Patient Name: Rahul
Enter Doctor/Department: Cardiology
Enter Date (DD MM YYYY): 28 12 2026
Enter Time (HH MM): 10 30
Output:


text
Appointment added successfully!
Displaying Appointments
Sample Input:


text
Enter your choice: 2
Output:


text
===== APPOINTMENT DETAILS =====

Patient ID: 101
Patient Name: Rahul
Doctor/Department: Cardiology
Date: 28-12-2026
Time: 10:30
Status: Pending
Updating Appointment Status
Sample Input:


text
Enter your choice: 3
Enter Patient ID to update status: 101

1. Pending
2. Confirmed
3. Completed
4. Cancelled

Enter new status: 2
Output:


text
Appointment status updated!
The appointment status is now Confirmed.

Saving Appointments
Sample Input:


text
Enter your choice: 4
Output:


text
Appointments saved successfully!
The appointment details are saved in appointments.txt.

Loading Appointments
Sample Input:


text
Enter your choice: 5
Output:


text
Appointments loaded successfully!
Previously saved appointment details are loaded into the program.

Exiting the Program

text
Enter your choice: 6
Exiting Appointment System...
File Structure

text
Hospital-Patient-Appointment-Queue/
│
├── main.c
├── appointments.txt
└── README.md
Note: appointments.txt is created automatically when you save appointment details. It does not need to exist before running the program.

Limitations
The program supports a maximum of 100 appointments.
Patient and doctor/department names are entered without spaces.
Appointment records are stored in a text file.
Appointment data is stored in memory while the program is running and can be saved for future use.
Learning Outcomes
Through this project, I learned how to:

Create and use structures in C.
Implement nested structures.
Manage multiple records using arrays of structures.
Access and modify structure members using pointers.
Perform file operations to save and retrieve data.
Develop a menu-driven application using C.
Author
Developed as a C programming project to demonstrate structures, pointers, arrays, and file handling.

Before uploading to GitHub
Make sure your repository contains:

main.c – Your C source code.

README.md – The project documentation above.

appointments.txt – Optional; it will be generated automatically when the program saves appointment data.
