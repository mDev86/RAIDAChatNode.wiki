## EN
### Server configuration
***
## RU
### Настройка сервера
Все параметры для работы сервера указываются в файле _appsettings.json_.

Ниже показан формат данного файла  и все возможные настройки:
```JSON
{ 
    "Connection":{
      "Addr" : "192.168.0.102",                         
      "Port" : 49001,
      "SSL" : {
        "IP": "192.168.0.102",
        "SerialNumb": "‎17 01 ee 13 52 a5 36 99 47 c3 93 60 08 74 ed 70",	
        "PathFile": "D:\\cert.pfx",
        "Password": "Qwe123"
      }
    },
    "DataBase": {                                     
      "NameDB" : "SQLite",                            
      "ConnectionString" : "Filename=RAIDAChat.db",
      "CntConnect": 10    
    },
    "TransactionRollback" : 60,                       
    "LimitMsgForDialog" : 100,                        
    "CleanUpTimer" : 3600,                            
    "SyncWorldTime" : 86400,                          
    "TrustedServers":[
      "http://192.168.0.102:49002"                    
    ]
}
```

Секция _**Connection** (Обязательно)_ содержит сетевые параметры ноды:
* _**Addr** (Обязательно)_ : IP4 адрес или DNS имя по которому будет доступен сервер
* _**Port**_ : Порт для подключения клиентов по WebSocket
* _**SSL**_ : Настройки для использования защищенного SSL соединения
* * _**IP** (Обязательно)_ : Только IP4 совпвдающее с Addr
* * _**SerialNumb** (вариант-1)_ : Серийный номер используемого сертификата
* * _**PathFile** (вариант-2)_ : Путь до файла сертификата с расширением pfx
* * _**Password** (вариант-2)_ : Пароль от файла
>При использовании SSL соединения можно указать один из вариантов: 
>1) Использовать только серийный номер сертификата (SerialNumb) предварительно установив его в реестр (Локальный компьютер -> Доверенные корневые центры сертификации)
>2) Указать только PathFile и Password

Секция _**DataBase**_ содержит параметры подключения к базе данных. 
* _**NameDB**_ : Наименование БД, которая будет использоваться (Доступные варианты: _SQLite_, _MySQL_, _MSSQL_)
* _**ConnectionString**_ : Строка подключения к БД. Если в ней отсутствуют пара логин-пароль для подключения, то в процессе запуска сервера потребуется указать данную информацию.
* _**CntConnect**_ : Количество попыток подключения к БД с интервалом в 1 секунду
>**Внимание!** Доступно использование только реляционных БД:
>* MySQL
>* SQLite
>* MSSQL
>
> Пример подключения к `MySQL` с указанием пары логин-пароль
> ```JSON
>"DataBase": {
>    "NameDB" : "MySQL",                            
>    "ConnectionString" : "server=localhost;port=3306;database=raidachat;user id=root;password=root;"
>}
>```
> Пример подключения к `MSSQL` _без_ указани пары логин-пароль
> ```JSON
>"DataBase": {
>    "NameDB" : "MSSQL",                            
>    "ConnectionString" : "data source=SEREGA\\SQLSERV2016;initial catalog=CloudChatPortable;persist security info=True;multipleactiveresultsets=True"
>}
>```
>**Внимание!** Пользователь СУБД должен иметь права на создание новой БД


