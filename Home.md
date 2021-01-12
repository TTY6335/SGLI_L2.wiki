Welcome to the SGLI_L2 wiki!

GCOM-C（しきさい）SGLIのL2 hdf5のファイルをgeotiffに変換し、ESRI:53008に地図投影するプログラムです。  
G-Portalでgeotiffに加工要求したファイルと同じ投影方法になっています。
古いバージョンのgdal,proj4では参照座標系にESRI:53008がない可能性があり、動かないかもしれません。  
gdal3系がインストールされている環境であれば動くと思います。  

# 使い方  
必要なモジュールはL1Bと同じです。  
`python h5_2_tiff.py input.h5 Image_data output.tif`  
Image_dataにはHDF5ファイル内のImage_data内のデータラベルを指定します。  

geotiffファイルにGCPを与え、与えたGCPからgdalWarpによる地図投影を行います。  
お使いの環境によっては、gdalWarpでメモリエラーが発生するかもしれません。  
    
# 位置の計算方法  
気候変動観測衛星「しきさい」(GCOM-C)データ利用ハンドブックA版に掲載されている画素位置の緯度経度計算方法を使用しています。  
ESRI:53008上での位置の計算は [しきさいポータルで紹介されている方法](https://shikisai.jaxa.jp/faq/faq0062_j.html) で計算しています。  


# 関連リンク
[JAXA G-Poral](https://gportal.jaxa.jp/gpr/?lang=ja)  
[気候変動観測衛星「しきさい」(GCOM-C) データ利用ハンドブックA版](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/GCOM-C_SHIKISAI_Data_Users_Handbook_jp_A.pdf)  
[SGLI レベル1 プロダクト フォーマットガイド](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/SGLI_Level1_Product_Format_Description_jp.pdf)  
[GLI高次プロダクト フォーマット説明書](https://gportal.jaxa.jp/gpr/assets/mng_upload/GCOM-C/SGLI_Higher_Level_Product_Format_Description_jp.pdf)  
L1プロダクトの処理は[こちら](https://github.com/TTY6335/SGLI_L1)