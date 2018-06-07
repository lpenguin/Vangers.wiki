# Сборка 32 битной версии

1. Скачать архив с префиксом из https://gist.github.com/lpenguin/6081341f66ef064878cf9d1556866544. Распаковать в `с:\prefix\vangers` (так чтобы была папка `c:\prefix\vangers\bin`). 
1. Положить исходники вангеров в `c:\prefix\vangers\src\Vangers`
1. Установить **MSYS2** (http://www.msys2.org/) - (msys2-i686-xxx.exe - 32bit версия (**НУЖНА ИМЕННО 32-BIT ВЕРСИЯ!!!**)
1. Запустить "MSYS2 MinGW 32-bit"
1. Выполнить 
    ```bash
    pacman -S --needed mingw-w64-i686-gcc mingw-w64-i686-cmake make mingw-w64-i686-hdf5 mingw-w64-i686-glew mingw-w64-i686-glm git mingw-w64-i686-make mc
    ```
1. Желательно после этого перезапустить "MSYS2 MinGW 32-bit"
1. Создать директорию `/c/prefix/vangers/src/Vangers/build` и перейти в нее
    ```bash
    mkdir /c/prefix/vangers/src/Vangers/build
    cd /c/prefix/vangers/src/Vangers/build
    ```
1. Запустить `cmake`
    ```bash
    # Если собираем master-ветку
    cmake -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX:PATH=c:/prefix/vangers  ..
    # Если собираем HD-ветку, нужно выключить флаг BINARY_SCRIPT
    cmake -G "MSYS Makefiles" -DBINARY_SCRIPT=OFF -DCMAKE_INSTALL_PREFIX:PATH=c:/prefix/vangers  ..

    ```
1. Запустить сборку
    ```bash
    make
    # или
    make -j2 # 2 - количество ядер
    ```
1. Результирующий `vangers.exe` будет в `/c/prefix/vangers/src/Vangers/build/src/vangers.exe`

## Создание дистрибутива (сборки приложения, dll-библиотек и свойственных выбранным вами исходникам игровых данных)
1. Создать папку `/c/prefix/vangers/src/Vangers/build/dist/bin`
    ```bash
    mkdir -p dist/bin
    ```
1. Скопировать бинарный файл и зависимости
    ```
    cp src/vangers.exe dist/bin
    cp /c/prefix/vangers/bin/zlib1.dll dist/bin
    cp /c/prefix/vangers/bin/avformat-57.dll dist/bin
    cp /c/prefix/vangers/bin/avcodec-57.dll dist/bin
    cp /c/prefix/vangers/bin/avutil-55.dll dist/bin
    cp /c/prefix/vangers/bin/swresample-2.dll dist/bin
    cp /c/prefix/vangers/bin/SDL2.dll dist/bin/
    cp /c/prefix/vangers/bin/SDL2_image.dll dist/bin/
    cp /c/prefix/vangers/bin/SDL2_net.dll dist/bin/
    cp /c/prefix/vangers/lib/libclunk.dll dist/bin/
    cp /c/prefix/vangers/bin/libvorbisfile-3.dll dist/bin/
    cp /c/prefix/vangers/bin/libvorbis-0.dll dist/bin/
    cp /c/prefix/vangers/bin/libogg-0.dll dist/bin/
    cp /c/msys32/mingw32/bin/libgcc_s_dw2-1.dll dist/bin
    cp /c/msys32/mingw32/bin/libstdc++-6.dll dist/bin
    cp /c/msys32/mingw32/bin/libwinpthread-1.dll dist/bin
    cp /c/msys32/mingw32/bin/glew32.dll dist/bin
    cp /c/prefix/vangers/bin/libpng16-16.dll dist/bin

    ```
1. Скопировать папку `data`
     ```
     cp -r ../data/ dist/
     ```
1. Скопировать bin и data поверх соответствующих папок в Steam-версии либо скопировать содержимое bin и data в папку игры Steam-версии, все старые файлы заменить.