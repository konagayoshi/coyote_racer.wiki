ソフトウェアのページ

OpenCVのインストールメモ

 sudo apt-get install python-dev libatlas-base-dev libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev

E: パッケージ 'python-numpy' にはインストール候補がありません
libatlas-base-dev

注意、'python-dev' の代わりに 'python-dev-is-python2' を選択します
python3-dev
python2-dev

 libjasper1 : 依存: libjpeg8 (>= 8c) しかし、インストールすることができません
E: 問題を解決することができません。壊れた変更禁止パッケージがあります。
-D WITH_JASPER=OFF

export OPENCV_EXTRA_MODULES_PATH='/home/konagayoshi/opencv/opencv_contrib/modules'
export BUILD_DOCS='/home/konagayoshi'
export BUILD_EXAMPLES='/home/konagayoshi'

export OPENCV_EXTRA_MODULES_PATH='/home/konagayoshi/opencv/opencv_contrib/modules'
export BUILD_DOCS='/home/konagayoshi'
export BUILD_EXAMPLES='/home/konagayoshi'



cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_JASTER=OFF ..
