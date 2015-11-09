* ITKをインストールしよう(MITKソース版が入っていれば、ITKも入ってくるらしい)
* [ITKの利用例](http://itk.org/Wiki/ITK/Examples/IO/VolumeFromSlices)を見よう
* その[here to download VolumeFromSlices](https://github.com/lorensen/ITKWikiExamplesTarballs/raw/master/VolumeFromSlices.tar)をとってきて、解凍し、srcディレクトリに入れ、srcディレクトリと並置したbuildディレクトリを作り、その中から　ccmake ../src　とすれば、build以下に、VolumeFromSlicesという実行可能ファイルができるので、それを ./VolumeFromSclices として実行する
* この VolumeFromSclices　は正規表現を用いて複数シリアルナンバー入力ファイルを受け取る。また、拡張子 mhdなる出力ファイルを受け取る
* ./VolumeFromSlices hogetX_z%d.jpg 1 9 OUTtX.mhd
* のようにする。これは、hogetX_z1.jpg,...,hogetX_z9.jpg という９枚のjpgファイルを受け取り、OUTtX.mhdとOUTtX.rawとの２ファイルを作成する
* その出力例が[このディレクトリ](https://github.com/statgenetJimu/ShapeMove/tree/master/Data/CellSim)にある
* [mhdファイル例](https://github.com/statgenetJimu/ShapeMove/blob/master/Data/CellSim/T1.mhd)
* NDims=3 (3次元)であること、ElementDataFile = T1.raw　とT1.rawファイルを読み込ませる指定になっていることに注意する
* この後は[[手作業(もしくはシェル操作)で複数の3D単位のmhd形式rawファイルをまとめるmhdファイルを作る]]へ
* さらに3D画像の一つ一つにVolumeRendering を施すこともできる。それはVTKのExample [SmartVolumeMapper](http://www.vtk.org/Wiki/VTK/Examples/Cxx/VolumeRendering/SmartVolumeMapper)でできるはず