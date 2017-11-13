Установка пакета caffe на Ubuntu 16.04 LTS и Python 3.5

Для начала нужно выполнить ряд команд

```
sudo apt-get upgrade
sudo apt-get install -y build-essential cmake git pkg-config
sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler libatlas-base-dev libboost-all-dev libgflags-dev libgoogle-glog-dev liblmdb-dev

sudo apt-get install -y python3-dev
sudo apt-get install -y python3-numpy python3-scipy
```
В данном руководстве я расскажу как поставить caffe на CPU. Если у вас есть видеокарта NVIDIA, то воспользуйтесь этим руководством:
 
https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-Installation-Guide#the-gpu-support-prerequisites.

Cкачать caffe можно по этой ссылке:

https://github.com/BVLC/caffe/archive/rc5.zip

Затем распакуйте архив или перейдите в папку, если вы клонировали репозиторий и откройте там консоль.

Выполните команды:

```
cd python
for req in $(cat requirements.txt); do pip install $req; done
```

или eсли вы устанавливаете для python3 и у вас по умолчанию в системе python2.

```
cd python
for req in $(cat requirements.txt); do pip3 install $req; done
```


>_________________________________________________________________________________________________________

### ****Внимание!****

Учтите что для корректной работы caffe вам потребуется версия  python-dateutil версии >=1.4, <2, иначе получите следующую ошибку:

``"Can't create weekday with n == 0" caffe``
>_________________________________________________________________________________________________________

Затем вернитесь в каталог caffe-master b выполните следующую команду

```cp Makefile.config.example Makefile.config```

Выполнив данную команду вы создали конфигурационный файл (Makefile.config) из примера, (Makefile.config.example) который был дан в репозитории, теперь нужно его настроить. Для этого откройте файл Makefile.config в текстовом редакторе.

В первую очередь нужно расскоментировать строку:

> CPU_ONLY := 1

Она означает то что вы будете устанавливать caffe на CPU.

Затем опускаемся ниже по файлу и находим примерно эти строки 

Для python 2.7:

> PYTHON_INCLUDE := /usr/include/python2.7 \   
>         /usr/lib/python2.7/dist-packages/numpy/core/include


Для python 3.5 (Или для вашей версии python 3+):

> PYTHON_LIBRARIES := boost_python3 python3.5m

> PYTHON_INCLUDE := /usr/include/python3.5 \

> /home/anton/.local/lib/python3.5/site-packages/numpy/core/include

Внимательно укажите путь к пакету numpy. Для этого можно выполнить команду:

`pip3 install numpy`

Вы увидите в консоли следующую строку, где будет указан путь до вашего пакета numpy

`Requirement already satisfied: numpy in /home/anton/.local/lib/python3.5/site-packages`

Снова пройдите вниз по файлу и найдите следующие строки. Они должны выглядеть примерно таким образом

> WITH_PYTHON_LAYER := 1

> INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial

> LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu /usr/lib/x86_64-linux-gnu/hdf5/serial

Затем выполните команду: 

``sudo ln -s /usr/lib/x86_64-linux-gnu/libboost_python-py35.so /usr/lib/x86_64-linux-gnu/libboost_python3.so``

Она выполняется для того, что бы избежать следующей ошибки:

> ImportError: ../python/caffe/_caffe.so: undefined symbol: _ZN5boost6python6detail11init_moduleER11PyModuleDefPFvvE

Затем откройте файл MakeFile в любом текстовом редакторе и замените эту строку кода:

> NVCCFLAGS += -ccbin=$(CXX) -Xcompiler -fPIC $(COMMON_FLAGS)

на следующую:

> NVCCFLAGS += -D_FORCE_INLINES -ccbin=$(CXX) -Xcompiler -fPIC $(COMMON_FLAGS)

Затем добавьте в файл CMakeLists.txt строки:

````
# ---[ Includes

set(${CMAKE_CXX_FLAGS} "-D_FORCE_INLINES ${CMAKE_CXX_FLAGS}")

````


После выполните блок команд

```
make clean - не обязательная команда но лучше перестраховаться)
make all
make test
make runtest
make pycaffe     
make distribute
```
Что бы заставить python работать с caffe нужно выполнить следующую команду

`export PYTHONPATH=/path/to/caffe-master/python:$PYTHONPATH`

Для того что бы использовать некоторые библиотеки нужно сделать что ты бы они были доступны из пути /usr/bin или /usr/lib или /usr/include.

Для того что бы получить сами бинарные файлы нужно перейти в скаченную папку с caffe и выполнить следующие команды
````
cd scripts
./download_model_binary.py ../models/bvlc_alexnet/
./download_model_binary.py ../models/bvlc_googlenet/
./download_model_binary.py ../models/bvlc_reference_caffenet/
./download_model_binary.py ../models/bvlc_reference_rcnn_ilsvrc13/
./download_model_binary.py ../models/finetune_flickr_style/
````
Затем выполните команду 

`sudo cp /путь/к/caffe-master/models /usr/lib -recursive`

вместо usr/bin может быть /usr/lib или /usr/include.

Затем выполните команды 

Для python2

````
python2 -m pip install ipykernel
python2 -m ipykernel install --user
````
Для python3

````
python3 -m pip install ipykernel
python3 -m ipykernel install --user
````
Все готово!

# Возможные ошибки

Во время команды make all может возникнуть ошибка связанная с gflag. Можно попробовать её исправить измени файл common.hpp который находится в /caffe-master/include/caffe/common.hpp и отредактировать следующие строки:

````
ifndef GFLAGS_GFLAGS_H_
namespace gflags = google
endif  GFLAGS_GFLAGS_H_
````

````
//ifndef GFLAGS_GFLAGS_H_
namespace gflags = google
//endif  GFLAGS_GFLAGS_H_
````

Если возникли какие то ещё ошибки, воспользуйтесь руководством по ссылке:

https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-Installation-Guide
