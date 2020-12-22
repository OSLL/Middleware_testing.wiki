# Systemtap

## Введение

Systemtap использует программы, написанные на их собственном скриптовом языке. 
Код на скриптовом C-подобном языке транслируется в код языке C, а затем компилируется в модуль ядра.
С помощью специальной утилиты данный модуль загружается в ядро и осуществляет работу по отслеживанию событий.
Данная утилита выводит все данные, выдаваемые модулем, в стандартный поток вывода или в файл.

## Установка

```
sudo apt install libelf-dev libdw-dev
cd /tmp && wget https://sourceware.org/systemtap/ftp/releases/systemtap-4.4.tar.gz
tar -xf systemtap-4.4.tar.gz && cd systemtap-4.4
./configure
make && sudo make install
```
## Установка debug symbols

Без них не все функции для профилирования буду доступны, потому требуется их установить:
printf "deb http://ddebs.ubuntu.com %s main restricted universe multiverse\n" $(lsb_release -cs){,-updates,-security,-proposed} | \
sudo tee -a /etc/apt/sources.list.d/ddebs.list
wget -O - http://ddebs.ubuntu.com/dbgsym-release-key.asc | sudo apt-key add -
sudo apt update
sudo apt install linux-image-$(uname -r)-dbgsym