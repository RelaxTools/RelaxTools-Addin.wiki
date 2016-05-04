#RelaxTools-Addin のカスタマイズ方法

## Excel のリボンカスタマイズについては以下を参考。

2007 Office Fluent リボンをカスタマイズする (開発者向け) (パート 1/3)
https://msdn.microsoft.com/ja-jp/library/aa338202(v=office.12).aspx

2007 Office Fluent リボンをカスタマイズする (開発者向け) (パート 2/3)
https://msdn.microsoft.com/ja-jp/library/aa338199(v=office.12).aspx

2007 Office Fluent リボンをカスタマイズする (開発者向け) (パート 3/3)
https://msdn.microsoft.com/ja-jp/library/aa722523(v=office.12).aspx

初心者忘備録
http://www.ka-net.org/

## 作業手順

1. RelaxTools.xlsm にマクロを作成する。
1. RelaxTools.xlsm の help シートにマクロの説明を記述する。
1. customUI.xmlにマクロと同名のIDでUIをデザインする。
1. customUI.xml を RelaxTools.xlsm の中に配置する。
(Excelのファイルは Zip なので RelaxTools.xlsm.zip などとリネームすると更新可能)
1. RelaxTools.xlsm を開き、Excelアドイン(*.xlam)で保存する。