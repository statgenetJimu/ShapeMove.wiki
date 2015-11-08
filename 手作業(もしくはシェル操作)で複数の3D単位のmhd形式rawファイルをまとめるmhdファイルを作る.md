* 今、複数のmhdファイル + rawファイルのペアがある
* それぞれは3D画像になっている
* これを4Dに束ねる
* 4Dに束ねるとは、複数の3D-rawファイルを読み込みつつ、mhdファイルが4D対応になっていればよい
* 4D対応のmhdファイルは3D対応のそれのうち次元が影響する部分だけを書き換えればよい。書き換えて別名で保存する。画像の生情報のrawファイルはいじらなくてよい
 * NDims = 3　ここを 4に
 * TransformMatrix = 1 0 0 0 1 0 0 0 1 ここを4x4の単位行列(1 0 0 0 0 1 0 0 0 0 1 0 0 0 0 1)に
 * Offset = 0 0 0 ここを0 0 0 0 に
 * CenterOfRotation = 0 0 0 ここを 0 0 0 0に
 * ElementSpacing = 1 1 1 ここを 1 1 1 1に
 * DimSize = 256 256 11 ここを256 256 11 n (nは時刻数)に
* そして読み込みファイルを１枚から、複数枚にするために
 * ElementDataFile = T1.raw を
 * ElementDataFile = LISTとし、それに引き続いて、T1.raw T2.raw...とrawファイルを並べる
* これで4D用のmhd形式のできあがり
* [[MITKWorkbenchで4Dのmhdファイルを読み込む]]へ行こう
