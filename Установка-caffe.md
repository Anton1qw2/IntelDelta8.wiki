Установка пакета caffe на Ubuntu 16.04 LTS и Python 3.5

Для начала нужно выполнить ряд команд

```sudo apt-get update
sudo apt-get upgrade
sudo apt-get install -y build-essential cmake git pkg-config
sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler libatlas-base-dev libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev

sudo apt-get install -y python3-dev
sudo apt-get install -y python3-numpy python3-scipy
```
В данном руководстве я расскажу как поставить caffe на CPU. Если у вас есть видиокарта NVIDIA то воспользуйтесь этим руководством:
 
https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-Installation-Guide#the-gpu-support-prerequisites.

Cкачать caffe можно по этой ссылке 

https://github.com/BVLC/caffe/archive/rc5.zip

Затем распакуйте архив или перейдите в папку если вы клонировали репозиторий и откройте там консоль.

Выполните следующую команду

```cp Makefile.config.example Makefile.config```

Выполнив данную команду вы создали конфигурационный файл из примера который был дан в репозитории, теперь нужно его настроить.
В первую очередь нужно расскоментировать строку:

> CPU_ONLY := 1

Она означает то что вы будете устанавливать caffe на CPU.

В процессе создания ____________________

