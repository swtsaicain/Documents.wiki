# Laravel
## 快速入門
* 安裝 Laravel installer   
```composer global require "laravel/installer"```
* 建立專案  
```laravel new blog```
* 編輯頁面路由檔 routes/web.php，在最下方加入設定  
```
Route::get('users', function()
{
    return 'Users!';
});
```
