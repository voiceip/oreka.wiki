### Manual Compilation

You can build the `orkaudio` source code on your system by running the following commands


```bash

#build silk dependency
mkdir -p /opt/silk
git clone --depth 1 https://github.com/gaozehua/SILKCodec.git /opt/silk/SILKCodec
cd /opt/silk/SILKCodec/SILK_SDK_SRC_FIX
CFLAGS='-fPIC' make all


#build opus dependency
mkdir -p /opt/opus
git clone  https://github.com/xiph/opus.git /opt/opus
cd /opt/opus
git checkout v1.2.1
./autogen.sh
./configure --enable-shared --with-pic --enable-static
make
make install

# setup some symlinks so that build process finds them
ln -s /usr/local/lib/libopus.so /usr/local/lib/libopusstatic.so
ln -s /usr/include/opus /opt/opus/include/opus


#g729
mkdir -p /opt/bcg729
git clone --depth 1 https://github.com/BelledonneCommunications/bcg729.git /opt/bcg729
cd /opt/bcg729
cmake . -DCMAKE_INSTALL_PREFIX=/usr
make
make install

#make orkbase
cd /oreka-src/orkbasecxx
autoreconf -i
./configure CXX=g++
make
make install

#orkaudio

cd /oreka-src/orkaudio
autoreconf -i
./configure CXX=g++
make
make install
```