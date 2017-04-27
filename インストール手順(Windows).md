<!--
# 目次
* [ダウンロード](#ダウンロード)
* [Choreonoidのビルド](#Choreonoidのビルド)
* [動作確認に必要なソフトウェアのインストール](#動作確認に必要なソフトウェアのインストール)
-->


このページではChoreonoidをソースからビルドします。
以下の手順は上級者向けだと思うので、自信がない場合は諦めてください。

需要があるようならばビルド済みのファイルを配布することも考えます。

ほとんど[Choreonoid公式サイト](http://choreonoid.org/ja/manuals/1.5/install/build-windows.html)に掲載されている手順と同じですが、一部注意点があります。


## ダウンロード
以下のソフトウェアをダウンロードしてください。

* [Choreonoid](http://choreonoid.org/ja/download.html)

choreonoid-1.5.0.zipをダウンロードして適当な場所に展開してください。
ChoreonoidのGithubの最新のソースコードですが、少なくともこちらの環境ではビルドに成功していないので1.5.0を入手してください。
このページでは`C:/workspace/choreonoid-1.5.0`に展開します。

ただし、Qtのmocファイル生成時にパスに日本語が入っていると失敗する場合があるようなので、C:\workspace等に展開する事をお勧めします。

* [Visual Studio](https://www.microsoft.com/ja-jp/dev/products/visual-studio-2015.aspx?Search=true)

Visual Studio 2012、2013、2015のどれかをインストールしてください。



* [Qt](https://www.qt.io/download-open-source/)
インストーラーを実行してインストールしてください。
かならずVisual Studioのバージョンに合ったものを選択するようにしてください。
環境によっては新しいバージョンのQtでOpenGLの描画が失敗する場合があります。
今のところ原因が特定できていないため、失敗した場合はQt 5.4あたりをインストールし直すことをお勧めします。


* [Python](https://www.python.org/)
Python 2.7をインストールしてください。
32bitか64bitかは注意してください。

※不具合のため2.7.11以外をインストールしてください。


* [OpenRTM-aist](http://www.openrtm.org/openrtm/ja)
できるだけ、1.1.2以降をインストールしてください。

* [CMake](https://cmake.org/)

* [Boost](http://www.boost.org/users/download/)
必ず32bitか64bitかはOpenRTM-aistやQt、Pythonに合わせてください。

* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page)
適当な場所に展開してください。


* [OpenRTMPythonPlugin](https://github.com/Nobu19800/OpenRTMPythonPlugin/archive/master.zip)
Choreonoidを展開したフォルダのsampleフォルダに展開してください。
この例では`C:/workspace/choreonoid-1.5.0/sample/OpenRTMPythonPlugin`に展開します。

<pre>
choreonoid-1.5.0
    |
    |- sample
         |- OpenRTMPythonPlugin
</pre>

#Choreonoidのビルド
## CMake
CMake(cmake-gui)を起動してください。

![cmake_choreonoid1](https://cloud.githubusercontent.com/assets/6216077/25434221/722e2f2e-2ac6-11e7-83d0-1b65290b7c46.png)

`Where is the source code`にはChoreonoidを展開したディレクトリパスを指定してください。

`Where to build the binaries`には適当なフォルダをしていします。
この例では`C:/workspace/choreonoid-1.5.0/build`に設定します。

Configureボタンを押すと必要ライブラリの情報の収集等が始まります。
途中で`BOOST_LIBRARYDIR`、`BOOST_ROOT`、`EIGEN_DIR`の設定が必要になる場合があるので設定してください。

|Name|Value|
|---|---|
|BOOST_LIBRARYDIR|`C:/local/boost_1_63_0/lib32-msvc-12.0`|
|BOOST_ROOT|`C:/local/boost_1_63_0`|
|EIGEN_DIR|`C:/workspace/eigen`|

以下の項目にチェックを入れてください。

* ENABLE_PYTHON
* BUILD_PYTHON_PLUGIN
* BUILD_OPENRTM_PYTHON_PLUGIN

<!--
※OpenRTMプラグインがインストールされていなくてもOpenRTMPythonプラグインは動作できますが、動作確認で[ChoreonoidのOpenRTMプラグインのチュートリアル](http://choreonoid.org/ja/manuals/latest/openrtm/tank-joystick-project.html)のアイテムを使用するためCORBAプラグイン、OpenRTMプラグインのインストールが必要です。
次ページの動作確認を実施する場合は以下の項目のチェックを入れてください。

* ENABLE_CORBA
* BUILD_CORBA_PLUGIN
* BUILD_OPENRTM_PLUGIN
-->

`Generate`ボタンを押せばソリューションファイルやプロジェクトファイルが生成されます。

## Visual Studio

生成されたChoreonoid.slnをダブルクリックしてVisual Studioを起動してください。


そのままの状態ではPythonプラグインでコンパイルエラーが発生するため一部のソースコードをコメントアウトします。

### PyEigenTypes
280～317行目付近をコメントアウトしてください。
<pre>
void exportPyEigenTypes()
{
	
    numpy = python::import("numpy");
    numpy_ndarray = numpy.attr("ndarray");
    numpy_array = numpy.attr("array");
    numpy_ndarray_tolist = numpy_ndarray.attr("tolist");
    /*
    python::to_python_converter<Vector2, Vector_to_ndarray_converter<Vector2> >();
    ndarray_to_Vector_converter<Vector2, 2>();
    pylist_to_Vector_converter<Vector2, 2>();

    (省略)

    python::to_python_converter<Position, Transform_to_ndarray_converter<Position> >();
    ndarray_to_Transform_converter<Position>();
    pylist_to_Transform_converter<Position>();
    */
    python::def("rpyFromRot", cnoid::rpyFromRot);
</pre>

### PyBodyModule.cpp
127～209行目付近をコメントアウトしてください。

<pre>
    boost::python::import("cnoid.Util");
	
    {
        /*
        scope linkScope = 
            class_< Link, LinkPtr, bases<Referenced> >("Link")

     (省略)
            .def("info", Link_info)
            .def("info", Link_info2)
            .def("floatInfo", Link_floatInfo)
            ;
            */
		
        enum_<Link::JointType>("JointType")
</pre>

次にソリューションのビルドを行ってください。

最後にINSTALLのプロジェクトを右クリックして、`INSTALLのみをビルド`を選択してください。

![vs_choreonoid2](https://cloud.githubusercontent.com/assets/6216077/25438392/435c6e8c-2ad4-11e7-8b7c-9f0e39949659.png)

これで`C:/Choreonoid`にChoreonoidがインストールされます。


## 動作確認に必要なソフトウェアのインストール
動作確認のためにゲームパッドのRTCを使用しますが、このRTCの動作には[PySDL2](http://pysdl2.readthedocs.io/en/rel_0_9_5/)がインストールされている必要があります。

動作確認用のRTCに必要というだけなので、次ページの動作確認を行わない場合はインストールの必要はありません。

ソースコードをダウンロードしてください。

* [PySDL2-0.9.5.zip](https://bitbucket.org/marcusva/py-sdl2/downloads/)


コマンドプロンプトでダウンロードしたフォルダに移動して以下のコマンドでインストールします。

<pre>
> python setup.py install
</pre>


さらにSDL2のランタイムライブラリが必要なので、ダウンロードして`SDL2.dll`を`C/Python27`にコピーしてください。

* [SDL2-2.0.5](https://www.libsdl.org/download-2.0.php)

これで準備完了です。