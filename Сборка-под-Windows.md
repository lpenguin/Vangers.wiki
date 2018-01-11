# Сборка 32 битной версии

1. Скачать архив с префиксом из https://gist.github.com/lpenguin/6081341f66ef064878cf9d1556866544. Распаковать в `с:\prefix\vangers` (так чтобы была папка `c:\prefix\vangers\bin`). 
1. Положить исходники вангеров в `c:\prefix\vangers\src\Vangers`
1. Установить **CMake** (https://cmake.org/download/). Лучше сказать, чтобы он добавил `cmake` в `PATH` (Add CMake to the system PATH for all users)
1. Установить **MSYS2** (http://www.msys2.org/)
1. Запустить "MSYS2 MinGW 32-bit"
1. Выполнить 
```bash
pacman -S mingw-w64-i686-gcc
```
7. Создать директорию `/c/prefix/vangers/src/Vangers/build` 
```bash
mkdir /c/prefix/vangers/src/Vangers/build
```
8. Перейти в нее
```bash
cd /c/prefix/vangers/src/Vangers/build
```
9. Запустить `cmake`
```bash
cmake -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX:PATH=c:/prefix/vangers -DBINARY_SCRIPT=OFF ..
```
10. Результирующий `vangers.exe` будет в `/c/prefix/vangers/src/Vangers/build/src/vangers.exe`

