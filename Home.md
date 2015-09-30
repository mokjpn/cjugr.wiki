Welcome to the cjugr wiki!

CJUG SDTM+R チームの学習成果を書いていくWikiです。/ a Wiki to describe progress of CJUG SDTM+R team

## 2015年9月会合で学習した内容 / Summary of meeting, Sep 2015

(見出し書いておくので、復習を兼ねて、参加した方は具体的なコマンドの追記をお願いします)

### Rの起動、プロンプト / Launch R, what the ">" prompt means.

### パッケージ R4CDISC, XMLのインストール / Installing external packages: R4CDISC, XML
> install.packages("R4CDISC")  
> library(R4CDISC)

### サンプルDataset-XML(Dataset-XML 1.0 ReleasePackage) のダウンロード / Download example dataset-XML
http://www.cdisc.org/system/files/members/standard/dataset_xml_1_0_1_.zip (要log in)  
解凍後★★★\Dataset-XML_1-0\Example\Untyped_Data_Example-sdtm\  

Package&Data

1. install Dependencies にチェック→installs  
2. Dataset.xmlをCDISC HPからインストール  
3. Example フォルダ クリック  
4. Untyped_Data_Exampleファイルクリック  

Rstudio: menu/Tools/Install Packages/Pakages:R4CDISC

### 作業ディレクトリの変更 / Change working directory
 > setwd("★★★/Dataset-XML_1-0/Example/Untyped_Data_Example-sdtm")

Rstudio: menu/Session/Set Working Directory/Choose Working Directory

> lb<-read.dataset.xml("lb.xml","define2-0-0-example-sdtm(2013-11-09).xml")  
> lb

> mh<-read.dataset.xml("mh.xml","define2-0-0-example-sdtm(2013-11-09).xml")  
> mh

### read.dataset.xml によるDataset-XMLの読み込みとデータフレーム化、変数への格納 / Read dataset-XML into the workspace by read.dataset.xml(), then assign the contents into a variable as a dataframe
> read.dataset.xml("lb.xml","define2-0-0-example-sdtm(2013-11-09).xml")  
> lb <- read.dataset.xml("lb.xml","define2-0-0-example-sdtm(2013-11-09).xml")

コード内のスペースは、別の意味に取られなければ、あってもなくてもよい。  
変数は小文字を使用する習慣がある。大文字は既にRが使用している可能性があるため。

### "$"によるデータフレームからの列の取り出し / Extract a column from a dataframe by using "$" operator.
> lb$LBTESTCD

### subset による行の絞り込み / Extract a row from a dataframe by subset()
> lbs <- subset(lb,LBTESTCD=="bili")

> slb<-subset(lb,VISIT=="WEEK 24" & LBTESTCD == "BILI")  
> slb<-subset(lb,USUBJID=="CDISC01.100008")  
> slb

> slb<-subset(lb,USUBJID=="CDISC01.100008" & LBTESTCD == "BILI")  
> slb

### as.numericによる文字列から数値への変換 / Convert numerical values into characters by as.numeric()
> as.numeric(lbs$LBSTRESN)

### summaryによる記述統計量算出 / Calculate descriptive statistics by summary()
> summary(as.numeric(lbs$LBSTRESN))  
> summary(as.numeric(slb$LBORRES))

### t.test によるone sample t-test / Perform one-sample t test by t.test()
> t.test(as.numeric(lbs$LBSTRESN))  
> t.test(as.numeric(slb$LBORRES))  
> t.test(as.numeric(slb$LBORRES), mu= 0.2)

## 次回以降の内容プラン / Topics for the next meeting

### boxplotによる箱ヒゲ図 / Draw boxplots by boxplot() or plot()

### read.csv によるCSVファイルの読み込み / Import comma-separated text data by read.csv()

### XLConnect によるExcelファイルの読み込み / Import Excel dataset by XLConnect package.

### dplyrによるかっこいいパイプ処理 / Pipeline operation by dplyr package

### tidyRパッケージによる、normalized datasetのde-normalized formatへの変更 / Convert normalized dataset into de-normalized form by tidyR package
