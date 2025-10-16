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
## User Story 11: Middlewere
Đây là một phần rất quan trọng để kiểm soát việc truy cập và bảo vệ route (đặc biệt là phần Authentication, phân quyền admin/user, v.v.).

app/Http/Middleware/RedirectIfAuthenticated.php

```
<?php

namespace App\Http\Middleware;

use App\Providers\RouteServiceProvider;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class RedirectIfAuthenticated
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string ...$guards): Response
    {
        $guards = empty($guards) ? [null] : $guards;

        foreach ($guards as $guard) {
            if (Auth::guard($guard)->check()) {
                return redirect(RouteServiceProvider::HOME);
            }
        }

        return $next($request);
    }
}
```

## User Story 12: Authentication
Authentication (xác thực người dùng) trong project

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class AuthController extends Controller
{
    // Hiển thị form đăng nhập
    public function showLogin()
    {
        return view('auth.login');
    }

    // Xử lý đăng nhập
    public function login(Request $request)
    {
        $credentials = $request->only('email', 'password');

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();
            return redirect()->route('home');
        }

        return back()->withErrors([
            'email' => 'Sai email hoặc mật khẩu.',
        ]);
    }

    // Hiển thị form đăng ký
    public function showRegister()
    {
        return view('auth.register');
    }

    // Xử lý đăng ký
    public function register(Request $request)
    {
        $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6|confirmed',
        ]);

        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);

        Auth::login($user);

        return redirect()->route('home');
    }

    // Đăng xuất
    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('login');
    }
}
```

Xử lý đăng ký/đăng nhập của wep

## User Story 13: Blade template
1.Cấu trúc Blade Template trong project
![alt](url
<img width="930" height="578" alt="image" src="https://github.com/user-attachments/assets/832be08f-f006-4548-ae97-0b203517e687" />
)
2.File Layout chính – layouts/app.blade.php

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title')</title>
    <link href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css" rel="stylesheet" />
    <script src="https://cdn.jsdelivr.net/gh/alpinejs/alpine@v2.8.2/dist/alpine.min.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css">
</head>
<body>
    <div class="flex flex-row">
        <div class="w-64 h-screen bg-blue-800 sticky top-0 text-white">
            <div class="p-4 text-center text-xl font-bold">Admin</div>
            <a href="{{ route('admin/products') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-house-door-fill"></i> Home
            </a>
            <div class="my-4 "></div>
            <a href="{{ route('logout') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-box-arrow-in-right"></i> Logout
            </a>
        </div>
        <div class="flex-1 p-8">
            @yield('contents')
        </div>
    </div>
</body>
</html>
```

3.View kế thừa layout – ví dụ auth/login.blade.php

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet"  href="{{ asset('css/login.css') }}">
    <title>Login</title>
</head>
<body>
    <section>
        <div class="box">
            <h1>Sign In</h1>

            <form action="{{route('login.action')}}" method="post" class="box-log">
                @csrf
                <div class="box-log-lbl">
                    <label for="email">Email</label>
                    <input type="text" name="email" id="email" required="">
                </div>
                
                <div class="box-log-lbl">
                    <label for="password">Password</label>
                    <input type="password" name="password" id="password" required="">
                    @if (session('error'))
                        <span class="error-message">{{ session('error') }}</span>
                    @endif
                </div>

                <div class="box-check">
                    <div class="checkbox">
                        <div>
                            <input type="checkbox" name="remember" id="remember">
                        </div>
                        <div>
                            <label for="remember">Remember me</label>
                        </div>
                    </div>
                    <a href="#">Forget password?</a>
                </div>
                <button>Sign In</button>
                <p>Don't have an account yet? <a href="{{route('register')}}">Sign up</a></p>
            </form>
        </div>
    </section>

   
</body>
</html>
```

Một vài cú pháp Blade quan trọng

![alt](url
<img width="1306" height="808" alt="image" src="https://github.com/user-attachments/assets/95424e07-fa46-43b6-bd5b-fba85df9b718" />
)
# Sprint Meeting 7
RESTful API là một kiểu giao tiếp giữa client và server (thường qua HTTP) tuân theo các nguyên tắc REST (Representational State Transfer)
Client (frontend, app di động, Postman, v.v.) gửi yêu cầu (request) đến server.
Server (Laravel) trả về dữ liệu (response), thường ở dạng JSON.

```
// ============================================================
    // ============== RESTful API (cho SportX app) ================
    // ============================================================

    public function apiIndex()
    {
        return response()->json(Product::orderBy('created_at', 'desc')->get(), 200);
    }

    public function apiShow($id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        return response()->json($product, 200);
    }

    public function apiStore(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'price' => 'required|numeric|min:0',
            'image_url' => 'nullable|string', // Nếu bạn upload qua API thì dùng URL
        ]);

        $product = Product::create($validated);
        return response()->json($product, 201);
    }

    public function apiUpdate(Request $request, $id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        $product->update($request->only(['title', 'price', 'image_url']));
        return response()->json($product, 200);
    }

    public function apiDestroy($id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        $product->delete();
        return response()->json(['message' => 'Product deleted successfully'], 200);
    }
```


```
Route::get('/products', [ProductController::class, 'apiIndex']);
Route::get('/products/{id}', [ProductController::class, 'apiShow']);
Route::post('/products', [ProductController::class, 'apiStore']);
Route::put('/products/{id}', [ProductController::class, 'apiUpdate']);
Route::delete('/products/{id}', [ProductController::class, 'apiDestroy']);
```

## User Story 14: Restful API (get)
![alt](url
<img width="3350" height="1478" alt="image" src="https://github.com/user-attachments/assets/308fd701-a3de-4438-930a-548c6f97f8d5" />
)
## User Story 15: Restful API (Post)
![alt](url
<img width="2464" height="1472" alt="image" src="https://github.com/user-attachments/assets/131c30fd-3878-4f3b-a8df-a287d6250438" />
)
## User Story 16: Restful API (PUT)
![alt](url
<img width="2484" height="1648" alt="image" src="https://github.com/user-attachments/assets/93cc5339-ab8f-40a3-a665-0f40c3084f8d" />
)
## User Story 17: Restful API (DELETE)
![alt](url
<img width="2492" height="1604" alt="image" src="https://github.com/user-attachments/assets/88a053ac-d3b3-4e04-a093-698dc574f2ad" />
)