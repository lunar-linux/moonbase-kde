source /etc/profile.d/qt6.rc &&
export LANG='en_US.UTF-8'
export PYTHONDONTWRITEBYTECODE=1 

OPTS+=" -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_TESTS=OFF \
        -DSHIBOKEN_PYTHON_LIBRARIES=$(pkgconf python3-embed --libs) \
        -DNO_QT_TOOLS=ON"

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
PYTHONPATH="$PWD"/build/sources cmake --build $MODULE-$VERSION &&
export PATH="/usr/lib/qt6/bin:$PATH"
python setup.py egg_info --build-type=all &&

prepare_install
cmake --install $MODULE-$VERSION
