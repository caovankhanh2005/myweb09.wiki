# App Student Management

Quản lý thông tin sinh viên

+ Student
+ Subject
+ Mark

# The 4th sprint task:

## User story 7: Model Database

Database: nơi lưu trữ dữ liệu

Model: là lớp (class) dùng để đại diện cho một bảng trong database

```
class Student extends Model
{
    public $fillable = [
        'studentID',
        'studentName',
        'studentAddress',
    ];
}
```


## User story 8: ORM
## User story 9: CRUD