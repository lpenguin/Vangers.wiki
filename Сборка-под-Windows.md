# Сборка 32 битной версии

1. Скачать архив с префиксом из https://gist.github.com/lpenguin/6081341f66ef064878cf9d1556866544. Распаковать в `с:\prefix\vangers` (так чтобы была папка `c:\prefix\vangers\bin`). 
1. Положить исходники вангеров в `c:\prefix\vangers\src\Vangers`
1. Установить **CMake** (https://cmake.org/download/). 
1. Установить **MSYS2** (http://www.msys2.org/) - (msys2-i686-xxx.exe - 32bit версия)
1. Запустить "MSYS2 MinGW 32-bit"
1. Выполнить 
```bash
pacman -S mingw-w64-i686-gcc make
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
/c/Program\ Files/CMake/bin/cmake -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX:PATH=c:/prefix/vangers -DBINARY_SCRIPT=OFF ..
```
10. Запустить сборку
```bash
make
# или
make -j2 # 2 - количество ядер
```
11. Результирующий `vangers.exe` будет в `/c/prefix/vangers/src/Vangers/build/src/vangers.exe`

