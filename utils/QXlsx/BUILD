sedit '117d' QXlsx/CMakeLists.txt &&
sedit '136i header/xlsxreadsax.h' QXlsx/CMakeLists.txt &&

source /etc/profile.d/qt6.rc &&

OPTS+=" -DCMAKE_INSTALL_PREFIX=$MODULE_PREFIX \
        -DCMAKE_BUILD_TYPE=Release \
        -DQT_VERSION_MAJOR=6 \
        -DBUILD_SHARED_LIBS=ON \
        -Wno-dev "

cmake -B $MODULE-$VERSION -S QXlsx -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install &&
cmake --install $MODULE-$VERSION
