# Fix doc build with libxml2 2.15
find -name index.docbook | xargs sed -e 's|index.html "|index.html"|g' -i &&

source /etc/profile.d/qt6.rc &&
export LANG='en_US.UTF-8'

OPTS+=" -DKDE_INSTALL_USE_QT_SYS_PATHS=ON \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_WITH_QT6=ON \
        -DGLIBC_LOCALE_GEN=OFF \
        -DINSTALL_SDDM_WAYLAND_SESSION=ON \
        -Wno-author"

if in_depends $MODULE kio-fuse; then
  OPTS+=" -DKIOFuse_PATH=/usr/lib/kio-fuse"
fi &&

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install
cmake --install $MODULE-$VERSION
