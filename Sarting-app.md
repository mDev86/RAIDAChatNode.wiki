### EN

***

### RU
Для запуска ноды необходимо иметь одну из [сборок](https://github.com/mDev86/RAIDAChatNode/tree/master/RAIDAChatNode/bin/Release/netcoreapp2.0).
Если нет версии для вашей ОС, тогда выполняем следующие действия:
1. Клонируем репозиторий
1. Устанавливаем на ПК [.NET core SDK 2.0+](https://www.microsoft.com/net/download)
1. Открываем коммандную строку и переходим в [каталог с проектом](https://github.com/mDev86/RAIDAChatNode/tree/master/RAIDAChatNode)
1. Выполняем команду `dotnet publish -c release -r {version OS}`, где {version OS} наименование ОС из [доступного списка ](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog). При успешной сборке в каталоге RAIDAChatNode/bin/Release/netcoreapp2.0/ создастся новый каталог с именем {version OS}.

Далее необходимо найти(создать) файл _appsettings.json_ и прописать настройки сервера. Всю информацию по настройке смотреть [тут](../Configuration.md).

После настройки выполнить файл RAIDAChatNode(unix) или RAIDAChatNode.exe(win)




