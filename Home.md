laravel readme

MVC:
M-> app/Task.php 會自已對應,資料庫的tasks資料表(對應複數)
V-> resouce裡面
C-> app/HTTP/controller

model的關聯
一對多:hasMany(Task::class);
多對一:belongsTo(user::class);