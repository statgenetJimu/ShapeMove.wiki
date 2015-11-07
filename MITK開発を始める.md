* この記事の目次
 * MITKの構成
 * MITK開発のための環境づくり
 * MITKを知る
 * 開発の第一歩
 * テスト実行
* MITKの構成
 * [この図](http://docs.mitk.org/nightly/MitkOverview.pnghttp://docs.mitk.org/nightly/MitkOverview.png)を見て構成を理解する
 * ITK,VTK,CTK,Qtを基礎とする
 * ITKは画像のハンドリングをする、セグメンテーションもする
 * VTKは視覚化機能を提供する
 * CTKはDICOMファイルの諸々を提供する
 * QtはGUIを提供する
 * ITKとVTKとからMITK-coreができている
 * MTIK-モジュールはITK,VTKで作る
 * MITKアプリはこのITK,VTKで作ったモジュールをDICOMにつなぎQtをかぶせて作る
* MITK開発のための環境づくり
 * 3OS(Windows,Linux/X11,Mac OS X)対応だが、
 * 下記については定期的にチェックされて保証されている(公式保証)
 * Ubuntu Linux 14.04(x64) + GNU 4.8 compiler
 * Ubuntu Linux 12.04(x64) + GNU 4.7 (ppa:ubuntu-toolchain-r/test) compiler
 * Windows 7(x64) + MSVC 2012 Express Update 4 compiler
 * Apple OS X 10.10 "Yosemite" + Clang 6.0 compiler
 * 以下は保証程度が下がる(が公式保証)
 * Ubuntu Linux 12.04(x86) + GNU 4.7 (ppa:ubuntu-toolchain-4/test) compiler
 * Windows 7(x64) + MSVC 2012 Express Update 4(x86) compiler
 * Windows 8(x64) + MSVC 2013 Community Update 4 compiler
 * Apple OS X 10.9 "Mavericks" + Clang 5.0 compiler
 