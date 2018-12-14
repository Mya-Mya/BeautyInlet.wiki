## BIColor 
本アプリケーション内で使用する色を定義する。
### Base
static Color
### Assort
static Color
### Accent
static Color

## BITask
各タスクのスーパークラス。
### cleaner
protected ChildTaskCleaner
### BITask(String name,ChildTaskCleaner cleaner)
コンストラクタ
name このタスクの名前
cleaner このタスクの管理者(管理者はChildTaskCleanerを実装する必要がある)
### ending()
タスクが終了する時に呼び出される。