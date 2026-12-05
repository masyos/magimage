TMAGImage
====

for Delphi.  
".mag" image load/save unit.  
".mag" image file format in the PC communication of Japan.  

滅び行く MAG の過去の栄光を顧みて.  


## Usage

 TJPEGImage といっしょ。  

## Install

適当なディレクトリに MAGImage.pas をおいてください。  
メニューの「コンポーネント」－「コンポーネントのインストール」を選んでユニットファイルに MAGImage.pas を選択して適当なパッケージに入れてください。  

アンインストールはインストールしたパッケージから MAGImage.pas を削除。


## Licence

MIT License.


## History

* 1997/01/13	Ver 0.80  
	* とりあえず Delphi 2.0 用に作成。  
	  (ただし、展開のみ。)  

* 1999/06/26	Ver 0.81  
	* Delphi 4.0J への対応ついでに、展開速度の向上を図る。  
	* ScanLine のおかげで展開時間が約半分に。  

* 1999/06/30	Ver 0.90  
	* ついでに圧縮も追加。  

* 1999/07/01	Ver 0.99(1.00β)  
	* 位置情報の追加と圧縮部の整理。  

* 1999/08/26	Ver 1.00  
	* ソースをちょいと整理。  

* 1999/10/20	Ver 1.01  
	* デザイン時に TImage 等の TPicture で使えるようにした。  
	* DIBNeeded を実行した際、正常なパレットにならないバグ修正。  

* 2012/07/13	Ver 1.02  
	* Mag.pas と MagType.pas を MagImage.pas にまとめた.  

* 2015/03/27	Ver 1.10  
	* Delphi XE2(Win32/Win64) に対応した.  
	4 から XE, XE4以降は動作確認していのでわからないです.  
	* 俺ライセンスから MIT License に.  

* 2024-04-07	Ver 1.11
	* Delphi 11 CE (Win32/Win64) に対応した.  

* 2026-12-05	Ver 1.12
	* データチェックを強化.
	* Delphi 13 CE に対応した.  
	* SPDX Identifier を追加.
