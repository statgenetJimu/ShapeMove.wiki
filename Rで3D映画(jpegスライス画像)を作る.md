* [このディレクトリ](https://github.com/statgenetJimu/ShapeMove/tree/master/Data/CellSim)に[my3dobject.R](https://github.com/statgenetJimu/ShapeMove/blob/master/Data/CellSim/my3dobject.R)なるRソースファイルがある
 * これは４個の球からなるオブジェクトを行列変換して移動・回転・拡縮・拡大させる
 * 適当なサイズの2Dのjpgファイルが時刻・z軸値で書き出される(シリアルナンバーの桁数をそろえるのがよいのだが、そこは放置状態)
* [このディレクトリ](https://github.com/statgenetJimu/ShapeMove/tree/master/Data/CellSim)にあるたくさんのjpgファイルがそれ
*これをVolumeFromSlicesにかけよう→[[VolumeFromSlices(ITKのサンプルプログラム)で3D単位でmhd形式にする]]