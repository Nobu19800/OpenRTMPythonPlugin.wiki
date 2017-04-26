# 目次
* [ダウンロード](ダウンロード)
* [インストール](インストール)

[Choreonoid公式サイト](http://choreonoid.org/ja/manuals/latest/install/build-ubuntu.html)の手順と同じなので、あまり詳細には説明しません。

# ダウンロード
以下のコマンドを入力してください。

<pre>
git clone https://github.com/s-nakaoka/choreonoid.git
</pre>

gitをインストールしていない場合は以下のコマンドを入力してください。

<pre>
sudo apt-get install git
</pre>


# インストール

## 依存ライブラリ
Choreonoidには必要ライブラリをインストールするスクリプトが付属しているようなので、このスクリプトを起動してください。

<pre>
cd choreonoid
sh misc/script/install-requisites-ubuntu-14.04.sh
</pre>

## OpenRTM-aist-Python
以下のコマンドを入力してください。
<pre>
wget http://svn.openrtm.org/OpenRTM-aist-Python/tags/RELEASE_1_1_2/OpenRTM-aist-Python/installer/install_scripts/pkg_install_python_ubuntu.sh
sudo sh pkg_install_python_ubuntu.sh
</pre>


## Choreonoid
Choreonoidのフォルダに移動後、以下のコマンドを入力してください。

<pre>
mkdir build
cd build
cmake .. -DENABLE_PYTHON=ON -DBUILD_PYTHON_PLUGIN=ON -DBUILD_OPENRTM_PYTHON_PLUGIN=ON
make
sudo make install 
</pre>

<!--
※OpenRTMプラグインがインストールされていなくてもOpenRTMPythonプラグインは動作できますが、動作確認で[ChoreonoidのOpenRTMプラグインのチュートリアル](http://choreonoid.org/ja/manuals/latest/openrtm/tank-joystick-project.html)のアイテムを使用するためCORBAプラグイン、OpenRTMプラグインのインストールが必要です。
次ページの動作確認を実施する場合はOpenRTM-aist(C++版)のインストールを行う必要があります。
-->

<pre>
wget http://svn.openrtm.org/OpenRTM-aist/tags/RELEASE_1_1_2/OpenRTM-aist/build/pkg_install_ubuntu.sh
sudo sh pkg_install_ubuntu.sh
</pre>

cmakeコマンドのオプションを変更してビルドしてください。

<pre>
cmake .. -DENABLE_PYTHON=ON -DBUILD_PYTHON_PLUGIN=ON -DBUILD_OPENRTM_PYTHON_PLUGIN=ON -DENABLE_CORBA = ON -DBUILD_CORBA_PLUGIN=ON -DBUILD_OPENRTM_PLUGIN=ON
</pre>


