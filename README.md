# student_record_management
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

struct Student {
    int roll;
    string name;
    float marks;
};

// Function to add a student
void addStudent() {
    Student s;
    ofstream out("students.txt", ios::app);
    
    cout << "Enter Roll Number: ";
    cin >> s.roll;
    cout << "Enter Name: ";
    cin.ignore();
    getline(cin, s.name);
    cout << "Enter Marks: ";
    cin >> s.marks;

    out << s.roll << " " << s.name << " " << s.marks << endl;
    out.close();

    cout << "Student record added successfully.\n";
}

// Function to display all students
void displayStudents() {
    ifstream in("students.txt");
    Student s;
    cout << "\n--- All Student Records ---\n";
    while (in >> s.roll >> s.name >> s.marks) {
        cout << "Roll: " << s.roll << ", Name: " << s.name << ", Marks: " << s.marks << endl;
    }
    in.close();
}

// Function to search a student by roll number
void searchStudent() {
    ifstream in("students.txt");
    Student s;
    int target;
    bool found = false;

    cout << "Enter Roll Number to Search: ";
    cin >> target;

    while (in >> s.roll >> s.name >> s.marks) {
        if (s.roll == target) {
            cout << "Record Found: " << s.name << " - " << s.marks << " marks\n";
            found = true;
            break;
        }
    }

    if (!found) {
        cout << "Student not found.\n";
    }

    in.close();
}

// Function to delete a student record
void deleteStudent() {
    ifstream in("students.txt");
    ofstream temp("temp.txt");
    Student s;
    int target;
    bool deleted = false;

    cout << "Enter Roll Number to Delete: ";
    cin >> target;

    while (in >> s.roll >> s.name >> s.marks) {
        if (s.roll != target) {
            temp << s.roll << " " << s.name << " " << s.marks << endl;
        } else {
            deleted = true;
        }
    }

    in.close();
    temp.close();

    remove("students.txt");
    rename("temp.txt", "students.txt");

    if (deleted) {
        cout << "Record deleted successfully.\n";
    } else {
        cout << "Record not found.\n";
    }
}

// Main menu
int main() {
    int choice;

    do {
        cout << "\n--- Student Record Management System ---\n";
        cout << "1. Add Student\n";
        cout << "2. Display All Students\n";
        cout << "3. Search Student\n";
        cout << "4. Delete Student\n";
        cout << "5. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1: addStudent(); break;
            case 2: displayStudents(); break;
            case 3: searchStudent(); break;
            case 4: deleteStudent(); break;
            case 5: cout << "Exiting program.\n"; break;
            default: cout << "Invalid choice. Try again.\n";
        }
    } while (choice != 5);

    return 0;
}

