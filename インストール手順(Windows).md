#目次
* [ダウンロード](ダウンロード)
* [Choreonoidのビルド](Choreonoidのビルド)


このページではChoreonoidをソースからビルドします。自信のない人は諦めてください。

需要があるようならばビルド済みのファイルを配布することも考えます。

ほとんど[Choreonoid公式サイト](http://choreonoid.org/ja/manuals/1.5/install/build-windows.html)に掲載されている手順と同じですが、一部注意点があります。


## ダウンロード
以下のソフトウェアをダウンロードしてください。

* [Choreonoid](http://choreonoid.org/ja/download.html)

choreonoid-1.5.0.zipをダウンロードして適当な場所に展開してください。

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

<pre>
choreonoid
    |
    |- sample
         |- OpenRTMPythonPlugin
</pre>

#Choreonoidのビルド
CMake(cmake-gui)を起動してください。

