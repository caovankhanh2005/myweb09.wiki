# Sprint Review
# Review user stories of Sprint on 22 August 2025

OK

# The 2nd Sprint Tasks:


# User Story 1:

The goal was to understand the foundational syntax of PHP and its usage in writing dynamic and efficient PHP code.

Key Points Covered:

PHP Tags: PHP code is enclosed within tags, and = ?> for short echo syntax.

Variables: Variables in PHP begin with the $ symbol, followed by the variable name.

Statements & Semicolons: PHP statements end with semicolons (;), signaling the end of an instruction.

Data Types: PHP supports a variety of data types, including strings, integers, booleans, arrays, and objects.

Control Structures: If-else, loops (for, while, foreach), and switch statements were also discussed.

Functions: Functions are defined using the function keyword followed by a name and parentheses for parameters.* 


Review Outcome: The user story was successfully completed. All the key elements of PHP syntax were clearly understood, including variables, operators, loops, and control structures. php Syntax

# User Story 2:

php programming Control The goal of this user story was to explore how PHP manages program flow, including loops, conditional statements, and function control.

Key Points Covered:

If Statements: Used to execute code based on conditions.

Switch Case: A control structure that allows multi-way branching.

Loops: Loops like for, while, and foreach were explored to execute repetitive tasks.

Break & Continue: These keywords allow control over the flow of loops, with break exiting the loop and continue skipping to the next iteration.

Function Calls: Functions were discussed as a method for breaking up code into reusable pieces, with the return statement used to output values.

Review Outcome: The task was completed successfully. All concepts related to control structures in PHP were covered effectively, and understanding of how to manage control flow in PHP was demonstrated.

# User Story 3:

Methods This user story focused on understanding PHP methods, which are essential for structuring and organizing code, particularly in object-oriented programming.

Key Points Covered:

Defining Methods: Methods are functions defined inside classes in PHP and are used to define behaviors for objects.

Public, Private, and Protected Methods: PHP supports different access modifiers for methods, allowing for the restriction or exposure of functionality.

Static Methods: Methods that belong to the class itself, rather than to instances of the class.

Constructor and Destructor: Special methods for initializing and cleaning up objects (__construct, __destruct).

_ Calling Methods: Methods are invoked using the object or the class name, depending on whether they are instance or static methods.

Review Outcome: This user story was completed successfully. The concept of methods, including access modifiers and static methods, was well understood.



# User Story 4:

Php in Web App Development This user story emphasized the role of PHP in the broader context of web application development.

Key Points Covered:

Dynamic Content Generation: PHP is widely used to generate dynamic web pages by embedding PHP code within HTML.

Database Interaction: PHP works seamlessly with MySQL (or other databases) for CRUD operations (Create, Read, Update, Delete).

Sessions and Cookies: PHP handles user sessions and cookies, which are essential for maintaining state across page requests.

Handling Forms: PHP is used to process form data sent via GET or POST methods, including validation and saving to a database.

Security: PHP includes built-in functions for security, like filtering input, protecting against SQL injection, and using prepared statements.

Frameworks: Tools like Laravel make PHP development even more efficient by offering features like routing, middleware, and ORM (Eloquent).

Review Outcome: This user story was successfully completed. PHP's role in web development was clearly understood, including its ability to create dynamic pages, interact with databases, and manage sessions.

# Sprint Meeting 3: <Module & Review>

# User Strong 5: Route

## Route Introduction
Điều khiển / định tuyến bộ điều khiển (Controller) thực hiện gửi dữ liệu (Model) ra bộ hiển hiển thị (View).

# User Story 6: Controllers

## Nội Dung

Xử lí logic công việc giữa dữ liệu (Model) và giao diện (View)

## code:

SinhvienController.php

Path: App\Http\Controllers\SinhvienController

```
php artisan make:controller SinhvienController

class SinhvienController extends Controller
{
    public function hienthiSinhvien(){
      
      $diachi ="Dai hoc Phenika";
    
        return(view('SinhVien', compact('diachi')));
    }
}


```
# User Story 7: View

Hiển thị dữ liệu tới người dùng
Giao diện cho đầu vào dữ liệu người dùng. 

## Code

Resources\Views\SinhVien.blade.php

```
php artisan make:view SinhVien
```
do SinhVienController điều khiển

Hiệu ứng đồ họa
+ CSS
+ JavaScript

Thư viện có sẵn: Bootstrap

https://getbootstrap.com/docs/5.3/getting-started/introduction/

## code

```
<html>
<body>
   
      <p>Tôi là Khánh </p> {{$diachi}}
</body>

</html>

```

# Output of Sprint 3



![alt](https://github.com/caovankhanh2005/myweb09/blob/main/img/output_US5_7.png)



##  User story 8: ORM

ORM là kĩ thuật làm việc với cơ sở dữ liệu bằng đối tượng

### code
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```

1. Student Model
Class Student extends Model {

}

```
php artisan key:generate
```
2. Student table
```
php artisan make:migration create_Students_table

```
2 methods:
+ Up
```
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('_students', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('StudentID');
            $table->string('StudentName');
            $table->string('StudentAddress');
        });
    }
```
+ Down
```
 public function down(): void
    {
        Schema::dropIfExists('_students');
    }
```
3. Cho dữ liệu vào DatabaseSeeder
```
php artisan db:seed

```
Data:
```
Students::create(
            [
            'StudentID' => '01',
            'StudentName' => 'Nguyen Van A',
            'StudentAddress'=> 'Ha Noi',
            ],
            [
            'StudentID' => '02',
            'StudentName' => 'Nguyen Van B',
            'StudentAddress'=> 'Ha Nam',
            ]
         );
```
### Review

![alt](https://github.com/tuanmanh205/myWebN09/blob/main/img/Screenshot%202025-09-12%20090333.png)

##  User story 9: CRUD
1. Định nghĩa
Là 4 thao tác cơ bản khi làm việc với dữ liệu (Create-Read-Update-Delete)

2. Code

Read StudentController
```
class StudentController extends Controller
{
    public function readStudent()
    {
        $student = Student::All();
        return view('Student', compact('student'));
    }
}
```

Student.blade.php
```
<div>
  
@foreach($student as $st)

<div class ="row">
<div class ="col"> {{$st -> studentName}}</div>
<div class ="col"> {{$st -> studentAddress}}</div>

</div>

@endforeach
</div>
```
### Review


## User Story 10: CRUD
CRUD operations are the basic functions for interacting with data in a database:

Create: Insert new records into the database.

+ Read: Retrieve records from the database.

+ Update: Modify existing records in the database.

+ Delete: Remove records from the database.

In the context of your health management system, CRUD operations would handle tasks like adding new patients, viewing patient data, updating records, and deleting old data (e.g., when a patient's record is no longer needed).

+ Example Code for a Health Management System using ORM (SQLAlchemy) Let’s say you’re using Flask for the backend and SQLAlchemy as the ORM. Here's an example of how you might structure the code for the Patient model and CRUD operations. CRUD Operations (Using ORM)
Create

```
def create_patient(name, birth_date, medical_history=None):
    new_patient = Patient(name=name, birth_date=birth_date, medical_history=medical_history)
    db.session.add(new_patient)
    db.session.commit()
    return new_patient
```

Read (Retrieve All Patients)

```
def get_all_patients():
    return Patient.query.all()
Read (Retrieve a Single Patient by ID)
def get_patient_by_id(patient_id):
    return Patient.query.get(patient_id)
```

Update (Modify Patient Data)

```
def update_patient(patient_id, name=None, birth_date=None, medical_history=None):
    patient = Patient.query.get(patient_id)
    if patient:
        if name:
            [patient.name](http://patient.name/) = name
        if birth_date:
            patient.birth_date = birth_date
        if medical_history:
            patient.medical_history = medical_history
        db.session.commit()
    return patient
```

Delete (Remove a Patient)

```
def delete_patient(patient_id):
    patient = Patient.query.get(patient_id)
    if patient:
        db.session.delete(patient)
        db.session.commit()
    return patient
```