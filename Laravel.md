# Laravel
## 快速入門
* 安裝 Laravel installer   
```composer global require "laravel/installer"```
* 建立專案  
```laravel new blog```
* 運行 Laravel
  * 進入 blog 資料夾
  * 啟動 php 內建開發伺服器  
```php artisan serve --host 0.0.0.0```
  * 瀏覽器開啟以下網址，即可看到首頁。  
```http://127.0.0.1:8000```
* 路由 Routing
    * 編輯頁面路由檔 routes/web.php，在最下方加入設定  
``` haxe
Route::get('users', function()
{
    return 'Users!';
});
```  
    * 在網址後加上 /users，就會看到頁面顯示 Users!
* 
