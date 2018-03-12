## Зависмости
```bash
sudo apt-get install libsdl2-2.0-0 libsdl2-dev libsdl2-net-2.0-0 \
libsdl2-net-dev libsdl2-image-2.0-0 libsdl2-image-dev libvorbis0a \
libvorbis-dev ffmpeg libavcodec-dev libavformat-dev libavutil-dev \
zlib1g zlib1g-dev git checkinstall
```

## Сборка clunk
```bash
git clone https://github.com/stalkerg/clunk
cd clunk
mkdir build
cd build
cmake ..
make -j2
checkinstall
...
sudo dpkg -i название_получившегося_пакета.deb
```

## Сборка вангеров
```bash
git clone https://github.com/KranX/Vangers.git
cd Vangers
# Выбираем нужную ветку, например hd: 
git checkout hd
mkdir build
cd build
cmake .. 
# для hd ветки: cmake .. -DBINARY_SCRIPT=OFF
make -j2
```

## Запуск

1. Перво-навперво нужно достать ресурсы, например, из steam. 
Нам нажна директория data, в steam это `~/.steam/steam/SteamApps/common/Vangers/data`. Копируем её в надежное место.
2. Далее берём `/Vangers/data` из git и объединяем её с нашей `/data` (которая в надежном месте) с заменой файла.
3. Помещаем в неё же только что собранный бинарник из `/Vangers/build/src`
4. Запускам
5. PROFIT (или нет).
