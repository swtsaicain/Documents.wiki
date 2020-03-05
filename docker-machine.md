# docker-machine
## 操作命令
* 建立 docker host vm  
```docker-machine create -d "virtualbox" xxx```
* 刪除 docker host vm  
```docker-machine rm xxx```
* 取得連線此 docker host 的環境變數設定指令  
```docker-machine env xxx```
* 設定連接某個 docker host vm，等同於執行docker env回傳之設定資訊  
```@FOR /f "tokens=*" %i IN ('docker-machine env xxx') DO @%i```
* 列出可用的 docker host vm  
```docker-machine ls```
* 取得 docker host vm 的連線 ip  
```docker-machine ip xxx```
* 啟動 machine  
```docker-machine start xxx```
* 停止 machine  
```docker-machine stop xxx```

* 各指令若需指定 machine name，在不指定的情況下，其預設 machine name 為 default。