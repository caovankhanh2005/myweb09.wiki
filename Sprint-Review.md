# Sprint Review
# Review user stories of Sprint on 22 August 2025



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

```
$duong = "Duong";
        echo $duong . "<br>";

        $age = 19;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 5;
        $b = 10;
        $sum = $a + $b;
        echo "sum = $sum<br>";
```
<img width="1026" height="324" alt="image" src="https://github.com/user-attachments/assets/bcdb509f-7b9a-4e1c-81be-03491111d747" />

# User Story 2:

php programming Control The goal of this user story was to explore how PHP manages program flow, including loops, conditional statements, and function control.

Key Points Covered:

If Statements: Used to execute code based on conditions.

Switch Case: A control structure that allows multi-way branching.

Loops: Loops like for, while, and foreach were explored to execute repetitive tasks.

Break & Continue: These keywords allow control over the flow of loops, with break exiting the loop and continue skipping to the next iteration.

Function Calls: Functions were discussed as a method for breaking up code into reusable pieces, with the return statement used to output values.

Review Outcome: The task was completed successfully. All concepts related to control structures in PHP were covered effectively, and understanding of how to manage control flow in PHP was demonstrated.

```class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.";
        } else {
            $output .= "Bạn chưa đủ tuổi.";
        }

        $output .= "<br>Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }

        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "<br>Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }

        return $output;
    }
}
```
<img width="1072" height="380" alt="image" src="https://github.com/user-attachments/assets/080486a0-1dba-4397-aedc-2448dc1ae4f2" />

# User Story 3:

Methods This user story focused on understanding PHP methods, which are essential for structuring and organizing code, particularly in object-oriented programming.

Key Points Covered:

Defining Methods: Methods are functions defined inside classes in PHP and are used to define behaviors for objects.

Public, Private, and Protected Methods: PHP supports different access modifiers for methods, allowing for the restriction or exposure of functionality.

Static Methods: Methods that belong to the class itself, rather than to instances of the class.

Constructor and Destructor: Special methods for initializing and cleaning up objects (__construct, __destruct).

_ Calling Methods: Methods are invoked using the object or the class name, depending on whether they are instance or static methods.

Review Outcome: This user story was completed successfully. The concept of methods, including access modifiers and static methods, was well understood.

```
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.<br>";
        } else {
            $output .= "Bạn chưa đủ tuổi.<br>";
        }

        // Vòng lặp for
        $output .= "Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }
        $output .= "<br>";

        // Foreach
        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }
        $output .= "<br>";

        // Dùng Calculator
        $calc = new Calculator();
        $output .= "5 + 3 = " . $calc->add(5, 3) . "<br>";
        $output .= "5 - 3 = " . $calc->subtract(5, 3);

        return $output;
    }
}

class Calculator {
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}
```
<img width="1270" height="490" alt="image" src="https://github.com/user-attachments/assets/d418904d-19e7-40d8-9042-9a4aa33cedfc" />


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
```
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\AdminController;
use App\Http\Controllers\CartController;
use App\Http\Controllers\SearchController;

Route::get('/', [HomeController::class, 'index'])->name('home');

// Đăng nhập / đăng ký
Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login']);
Route::get('/register', [AuthController::class, 'showRegister'])->name('register');
Route::post('/register', [AuthController::class, 'register']);
Route::get('/logout', [AuthController::class, 'logout'])->name('logout');

// Quản lý sản phẩm
Route::get('/products', [ProductController::class, 'index'])->name('products.index');
Route::get('/products/{id}', [ProductController::class, 'detail'])->name('products.detail');
Route::get('/products/{id}/edit', [ProductController::class, 'edit'])->name('products.edit');
Route::post('/products/{id}', [ProductController::class, 'update'])->name('products.update');

// Giỏ hàng
Route::get('/cart', [CartController::class, 'index'])->name('cart');
Route::post('/cart/add/{id}', [CartController::class, 'add'])->name('cart.add');

// Trang admin
Route::middleware(['auth', 'userAccess:admin'])->group(function () {
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.dashboard');
    Route::get('/admin/products', [AdminController::class, 'manageProducts'])->name('admin.products');
});

// Tìm kiếm
Route::get('/search', [SearchController::class, 'search'])->name('search');
```

## Route Introduction
Điều khiển / định tuyến bộ điều khiển (Controller) thực hiện gửi dữ liệu (Model) ra bộ hiển hiển thị (View).

# User Story 6: Controllers

## Nội Dung

Xử lí logic công việc giữa dữ liệu (Model) và giao diện (View)

## code:

SinhvienController.php

Path: App\Http\Controllers\SinhvienController

```
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Controller;
use App\Models\Category;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

class CategoryController extends Controller
{
    public function index()
    {
        $categories = Category::withCount('products')->paginate(10);
        return view('admin.pages.categories.index', compact('categories'));
    }

    public function create()
    {
        return view('admin.pages.categories.create');
    }

    public function store(Request $request)
    {
        $request->validate(
            [
                'name' => 'required|string|max:255|unique:categories',
                'description' => 'nullable|string',
            ],
            [
                'name.required' => 'Tên danh mục là bắt buộc.',
                'name.unique' => 'Tên danh mục đã tồn tại.',
                'description.string' => 'Mô tả phải là một chuỗi.',
            ]
        );

        Category::create([
            'name' => $request->name,
            'slug' => Str::slug($request->name),
            'description' => $request->description,
        ]);

        if ($request->ajax()) {
            return response()->json([
                'success' => true,
                'message' => 'Tạo danh mục thành công',
                'redirect' => route('admin.categories.index')
            ]);
        }

        return redirect()->route('admin.categories.index')->with('success', 'Tạo danh mục thành công');
    }

    public function edit(Category $category)
    {
        return view('admin.pages.categories.edit', compact('category'));
    }

    public function update(Request $request, Category $category)
    {
        $request->validate([
            'name' => 'required|string|max:255|unique:categories,name,' . $category->id,
            'description' => 'nullable|string',
        ]);

        $category->update([
            'name' => $request->name,
            'slug' => Str::slug($request->name),
            'description' => $request->description,
        ]);

        if ($request->ajax()) {
            return response()->json([
                'success' => true,
                'message' => 'Cập nhật danh mục thành công',
                'redirect' => route('admin.categories.index')
            ]);
        }

        return redirect()->route('admin.categories.index')->with('success', 'Cập nhật danh mục thành công');
    }

    public function destroy(Category $category)
    {
        $category->delete();

        return redirect()->route('admin.categories.index')->with('success', 'Xóa danh mục thành công');
    }
}

```
# User Story 7: View

Hiển thị dữ liệu tới người dùng
Giao diện cho đầu vào dữ liệu người dùng. 

## Code

Resources\Views\SinhVien.blade.php

```
@extends('layouts.user')

@section('title', 'Home')

<link rel="stylesheet" href="{{ asset('css/home.css') }}">

@section('contents')

<main class="container">
    @if(isset($query))
        <h2 class="text-lg font-semibold mb-4">Kết quả tìm kiếm cho: "{{ $query }}"</h2>
    @endif

    <div class="product-grid">
        @if($products->count() > 0)
            @foreach($products as $product)
                <div class="product-card">
                    <div class="product-image-container">
                        <img src="{{ asset('storage/' . $product->image_url) }}" alt="{{ $product->title }}" class="product-image">
                    </div>

                    <div class="product-content">
                        <h2 class="product-title">{{ $product->title }}</h2>
                        <p class="product-price">{{ number_format($product->price, 0, ',', '.') }} VNĐ</p>
                        <div class="product-actions">
                            <a href="{{ route('product.detail', ['id' => $product->id]) }}" class="btn-detail">
                                <i class="fas fa-eye"></i> View Details
                            </a>  
                            <button type="submit" class="btn-cart">
                                <i class="fas fa-shopping-cart"></i> Add to Cart
                            </button>        
                        
                            
                        </div>
                    </div>
                </div>
            @endforeach
        @else
            <p class="no-products">Không tìm thấy sản phẩm nào.</p>
        @endif
    </div>
</main>
<script>
    function addToCart(productId) {
        fetch(`/cart/add/${productId}`, { method: 'POST', headers: { 'X-CSRF-TOKEN': '{{ csrf_token() }}' } })
        .then(response => response.json())
        .then(data => {
            if (data.success) {
                updateCartUI();
                alert('Sản phẩm đã được thêm vào giỏ hàng!');
            }
        });
    }

    function updateCart(formElement) {
    let formData = new FormData(formElement);
    let actionUrl = formElement.action;

    fetch(actionUrl, {
        method: "POST",
        body: formData,
        headers: { "X-CSRF-TOKEN": '{{ csrf_token() }}' }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            updateCartUI();
            setTimeout(() => { Alpine.store('cart').openCart = true; }, 100);
        }
    });
}

</script>

@endsection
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


use Closure;
use Illuminate\Http\Request;

class AdminMiddleware
{
    public function handle(Request $request, Closure $next)
    {

        if (!auth()->check() || !auth()->user()->isAdmin()) {
            abort(403);
        }

        return $next($request);
    }
}

```

## User Story 12: Authentication
Authentication (xác thực người dùng) trong project

```
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;
use Illuminate\Auth\Events\Registered;
use Illuminate\Validation\Rules;

class AuthController extends Controller
{
    public function register()
    {
        return view('client.pages.auth.register');
    }

    public function registerStore(Request $request)
    {
        $request->validate(
            [
                'name' => ['required', 'string', 'max:255'],
                'email' => ['required', 'string', 'email', 'max:255', 'unique:users'],
                'password' => ['required', 'string', 'min:8'],
            ],
            [
                'email.unique' => 'Email đã tồn tại.',
                'password.min' => 'Mật khẩu phải có ít nhất 8 ký tự.',
            ]
        );

        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);

        Auth::login($user);

        return redirect()->route('home')->with('success', 'Đăng ký tài khoản thành công!');
    }

    public function login()
    {
        return view('client.pages.auth.login');
    }

    public function loginStore(Request $request)
    {
        $credentials = $request->validate([
            'email' => ['required', 'string', 'email'],
            'password' => ['required', 'string'],
        ], [
            'email.required' => 'Email là bắt buộc.',
            'password.required' => 'Mật khẩu là bắt buộc.',
        ]);

        if (Auth::attempt($credentials, $request->boolean('remember'))) {
            $request->session()->regenerate();

            return redirect()->intended(route('home'));
        }

        return back()->withErrors([
            'email' => 'Thông tin đăng nhập không khớp.',
        ])->onlyInput('email');
    }

    public function logout(Request $request)
    {
        Auth::guard('web')->logout();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect('/');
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