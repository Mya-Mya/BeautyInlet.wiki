# 既知のクラス、列挙
* Boss
* BIFrame 
* Datas
* TimeLine
* TimeLineViewer 

## Boss
* MapによってBIFrameから継承された各タスクを管理する。
## TimeLine 
* 

# タスクの運営方針
* 全てのタスクは、時刻表に明記された時刻に従いBossフレームによって呼び出され、管理される。
* 各タスクにはTaskNameにより一つの名前が割り当てられる。
* BIFrameを継承している必要がある。
* 終了するタイミングを任意で定める必要がある。
* Datasに任意のオブジェクトの保存や読み出しを行うことができる。
