このページではChoreonoid対応OpenRTM-aist-Pythonプラグインの利用方法を説明します。

※現在公開しているプラグインはベータ版なので、最低限の機能しか実装されていません。

# 目次
* [インストール手順(Windows)](インストール手順(Windows))
* [インストール手順(Ubuntu)](インストール手順(Ubuntu))
* [動作確認](動作確認)
* [RTC作成](RTC作成)


# 概要
RTミドルウェアはRTコンポーネントと言われるソフトウェアモジュールを組み合わせることでロボットを構築するための共通規格です。
[OpenRTM-aist](http://www.openrtm.org/openrtm/ja/content/openrtm-aist-official-website)は産業技術総合研究所が開発しているRTミドエルウェアの実装です。
RTコンポーネントの蓄積、再利用により効率よくロボットシステムを開発できるようになっています。

[Choreonoid](http://choreonoid.org/ja/index.html)は産総研が開発しているロボット用統合GUIソフトウェアです。

Choreonoidにはロボットの動力学シミュレーションができるのですが、シミュレータ上のアクチュエータ、センサと制御ソフトウェア、操作デバイス等との接続を簡単に行うために[OpenRTMプラグイン](http://choreonoid.org/ja/manuals/latest/openrtm/index.html)が開発されています。

Choreonid付属のOpenRTMプラグインはC++でRTコンポーネントを実装可能ですが、ビルド環境構築が大変なのとコンパイルが非常に面倒くさいという難点があります。

本ソフトウェアはPythonで開発したRTコンポーネントをChoreonoid上で利用可能にするプラグインです。