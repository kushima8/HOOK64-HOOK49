# HOOK64 組み立て済み版 ビルドガイド
 
### ご購入前にお読みください
 
本製品をご購入いただいた時点で、下記「譲渡・再販について」の内容に同意いただいたものとみなします。
 
### 譲渡・再販について
 
本製品は、実際にお使いになる方へ定価でお届けすることを目的に、電脳甲板工廠（九嶋八）が頒布しています。
この目的を守るため、また、正規の販売場所以外で入手された製品については同梱品の不足や不具合への対応ができないため、以下のとおり定めます。
 
1. 正規の販売場所は、BOOTH「電脳甲板工廠」、遊舎工房、および当方が告知したイベントです。
2. 本製品（完成品・未完成品・付属部品を問わず）を、ネットオークション、フリマサービス、その他の方法により、第三者へ有償で譲渡することを禁止します。
3. 正規の販売場所以外で入手された製品は、サポートの対象外とします。
4. 本項に反する行為を確認した場合、ご注文を取り消し、以後の販売をお断りすることがあります。
制定：2026年11月13日
 
## はじめに
![G8mPXopa0AAUuzB](https://github.com/user-attachments/assets/dab6c271-4ba7-4d58-8550-17ffff92859a)
このたびはご購入いただきありがとうございます。  
本製品は組み立てが必要なキットです。  
頒布によっては本体が程度組み立て済みの場合がございます。  
その場合は組み立ての「3.トッププレートにキースイッチを取り付け」からお願い致します  
  
作成にあたり不明点や疑問点などがありましたら、作者の[Twitterアカウント](https://twitter.com/kushima8)までリプライやDMでご連絡ください。  
Twitter以外で連絡を頂いても対応が厳しいです。  
FF外からのリプライは通知オフにしており気づかない場合がこざいますご了承ください。  
それとDiscordのコミュニティなどで作者以外の方だけに不明点や疑問点などを質問することは非推奨です。  
 
HOOK64は液晶タブレットに設置して使用することに主眼開発したキーボードです。  
 
写真は作成見本であり商品内容と同一ではありません。  
また仕様は予告なく変更されることがあります。  
 
ファームウェアに[qmk_firmware](https://github.com/qmk/qmk_firmware)を採用しています。  
QMKにHOOK64のコードはマージされていませんのでこの[ブランチ](https://github.com/kushima8/qmk_firmware/tree/hook)を使用してください。  
動作確認の為のコンパイル済みファームウェアを[HEXファイル](https://github.com/kushima8/HOOK64-HOOK49/tree/main/HOOK64/HEX)と[UF2ファイル](https://github.com/kushima8/HOOK64-HOOK49/tree/main/HOOK64/UF2)を用意しています。  
 
購入時にpro Microが付属している場合のみあらかじめファームウェアを書き込んであります。  
他のファームウェアを書き込む場合など下記サイトを参考にしてください。  
[（初心者編）自作キーボードにファームウェアを書き込む](https://salicylic-acid3.hatenablog.com/entry/qmk-toolbox)  
 
GUIから簡単にキー割り当てを変更できる[VIA](https://caniusevia.com/)と[Remap](https://remap-keys.app/)に対応しております。  
ロータリーエンコーダの回転割り当ても含め、設定できますのでご活用ください。  
VIAとRemapについては下記のサイトを参考にしてください。  
[（初心者編）VIAを使ってキーマップを書き換えよう](https://salicylic-acid3.hatenablog.com/entry/via-manual)  
[（初心者編）Remapを使ってキーマップを書き換えよう](https://salicylic-acid3.hatenablog.com/entry/remap-manual)  
 
以下の部品リストを参考に欠品がないか確認をお願いします。  
欠品や不良品などがありましたら確認したのちに対応いたします。  
ただし、海外など発送が難しい場合はこちらの指定する方法での一部返金などで対応します。  
あらかじめご了承ください。  
 
## 部品
 
### キットに付属しているもの
 
|名称|数量|備考|
|----|:---:|----|
|PCB|1枚||
|トッププレート|2枚||
|ケース|2個||
|M2 6mmスペーサー(ARB-2006E)|13個|丸型両メネジ|
|M2 4mmネジ|26本|
|2Uスタビライザー(Cherry MX互換)|2個|
|ロータリーエンコーダ|1個|Dシャフト|
|ミニブックエンド|2個|
 
※組み立て済みの場合は「ミニブックエンド」を除く部品が一体となって本体扱いで付属しております。
 
### 別途、購入が必ず必要なもの
以下の部品は別途購入してください。
 
|名称|数量|備考|
|----|:---:|----|
|キースイッチ(Kailh Choc V2系統)|49個||※1|
|キーキャップ(Kailh Choc V2系統)|49個|※1|
|ロータリーエンコーダ用ノブ|1個|Dシャフト キットに付属しない場合|
 
※使用可能なキースイッチについては、Kailh Choc V2系統のキースイッチ(2PIN)のみとなります。  
　下記動画内で紹介されているキースイッチであれば使用可能ですのでご参考してください。  
　https://www.youtube.com/watch?v=yv6PdiGenEw  
 
> **※1 おすすめの部品について**
>
> 別途購入が必要な部品について、作者が動作・使用感を確認しているものを紹介します。  
> あくまで一例ですので、対応する規格のものであればお好みの製品をお使いいただけます。
>
> **キースイッチ（Kailh Choc V2）**
>
> 次の2種類は、どちらも静音リングを内蔵したロープロファイルスイッチで、打鍵音が控えめです。  
> 5個入りのため、64個必要な場合は13袋（65個）ご購入ください。
>
> - [Kailh Choc V2 キースイッチ](https://shop.talpkeyboard.com/collections/kailh-chocv2)
> - [Kailh Deep Sea Silent MINI Islet（サイレントリニア / 45g）](https://shop.talpkeyboard.com/products/kailh-deep-sea-silent-mini-chocv2-islet) …… 引っかかりのない軽い押し心地が好みの方向け
> - [Kailh Deep Sea Silent MINI Whale（サイレントタクタイル / 45g）](https://shop.talpkeyboard.com/products/kailh-deep-sea-silent-mini-chocv2-whale) …… 押した感触をはっきり感じたい方向け
>
> **キーキャップ（Keychron ロープロファイル LSA / 日本語配列）**
>
> 日本語配列（JIS配列）のロープロファイルキーキャップを推奨します。  
> 次の2種類は、どちらも日本語配列のフルセットです。  
> レイアウトに合わせて大きさの合うものを選んで取り付けてください。
>
> - [JIS配列 ロープロファイル シャインスルー ABS LSA フルセット・キーキャップ（Black）](https://keychron.jp/products/jis-low-profile-shine-through-abs-lsa-full-set-keycap-set-black) …… ABS製で、刻印部分が光を通すシャインスルー仕様
> - [ロープロファイル・LSA Dye-Sub PBT JISキーキャップフルセット（Knight）](https://keychron.jp/products/low-profile-dye-sub-lsa-keycap-set-version-2-knight) …… PBT製で、刻印は昇華印刷（Dye-Sub）
>
> 上記キーキャップはMX互換ステム用のため、MX互換ステムを持つ**Choc V2に対応**します。
 
### オプション
以下の部品はオプション品です。
キーボードを光らせたいなどの場合のみ別途購入しはんだ付けを実施してください。
 
|名称|数量|備考|
|----|:---:|----|
|OLEDモジュール|1個|
|OLED用ピンソケット|1個|
|KB2040|1個||
|コンスルーピンヘッダ(3.5mm 12PIN)|2個|
 
※動作確認しているPro MicroとKB2040(RP2040 Kee Boar Driver Adafruit)は以下の通りになります。  
　下記以外のPro Microを使用する場合は動作しないことがあります。  
　使用する場合はご自身で調整してください。  
　Pro Micro（単体）黒基盤/青基盤  
　https://shop.yushakobo.jp/products/pro-micro?variant=42225070768359  
　RP2040 Kee Boar Driver  
　https://akizukidenshi.com/catalog/g/g117312/
 
## 組み立て
* 1.ケース組み立て
  * 2つあるケースそれぞれにスタビライザーを取り付けてください。  
  * 取り付け後、両方のケースにM2 6mmスペーサーをネジ穴の位置に合わせて配置し、M2 4mmネジで固定してください。  
![20260111_030211](https://github.com/user-attachments/assets/08ec17c0-6ca0-4bcc-88db-58d18e4e1336)
* 2.PCB取り付け
  * ２つある組み立てたケースに対し、スタビライザーの位置がPCBのネジ穴に合うようにPCBを配置してください。  
  * その後、M2 4mmネジで固定してください。  
![20260111_030958](https://github.com/user-attachments/assets/7fbf5948-5c66-4c54-b4e2-a838248b53f3)
* 3.トッププレートにキースイッチを取り付け
  * 2つあるトッププレートそれぞれの穴にキースイッチを取り付けてください。  
  * キースイッチがはまりにくい場合は、ヤスリなどを使用してトッププレートの穴を調整してください。  
  * キースイッチ取り付け後、各キースイッチにキーキャップを取り付けてください。  
![20260111_030834](https://github.com/user-attachments/assets/0dca7ca7-04dd-4a8a-ad21-ced6b997c984)
* 4.本体にトッププレートとキースイッチを取り付け
  * キースイッチを取り付けたトッププレートを、本体に差し込んでください。  
  * この際、スイッチのピンが曲がらないよう十分ご注意ください。  
  * 取り付け後、[Remap](https://remap-keys.app/)などを使用して、すべてのキースイッチが正しく認識されているか入力確認を行ってください。 
* 5.ブックエンドの取り付け（※画像は制作手順が類似している[HOOK69](https://github.com/kushima8/HOOK69)のものを使用しています）
  * 液晶タブレット上面に設置するため、ブックエンドを本体背面に取り付けます。  
  * 付属のブックエンドを、設置予定の液タブ上面の形状に合わせて折り曲げてください。  
![037](https://user-images.githubusercontent.com/58157342/201515040-f1c5532b-91ab-443b-96a2-05b214e00a33.jpg)
![038](https://user-images.githubusercontent.com/58157342/201515044-37e19a35-c16f-4ffb-9a21-d8dcd65fb2c9.jpg)
![039](https://user-images.githubusercontent.com/58157342/201515045-8ee43847-a1c7-4a05-86fb-dc21356845ca.jpg)
![040](https://user-images.githubusercontent.com/58157342/201515047-ed0a076c-9f26-4bf7-b57e-bb5ac02d6b99.jpg)
  * マスキングテープなどでキーボード本体に仮止めし、液タブ上面に設置してください。  
![041](https://user-images.githubusercontent.com/58157342/202377845-bb420fcd-b653-4810-9516-9d805eb1857e.jpg)
![042](https://user-images.githubusercontent.com/58157342/202377849-296d654f-d590-43b9-9705-ff169236decc.jpg)
![043](https://user-images.githubusercontent.com/58157342/202377851-5f8c7a56-6fab-4621-b63c-c3a862497d6d.jpg)
  * 設置後、ブックエンドの位置に問題がなければ仮止めを外し、両面テープなどで固定してください。  
  * 固定の際は、ネジ部分を避けるようご注意ください。  
組み立ての手順は、以上です。
 
## 接続・設定について
 
組み立て後の接続方法やキー割り当ての設定については、下記をご覧ください。
 
[接続・設定マニュアル（日本語）](../../HOOK64-49接続・設定マニュアル.md)
 
 
 
