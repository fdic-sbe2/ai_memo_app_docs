# DB構造

## 全体的な構造
```mermaid
flowchart LR
    カレンダー -->|1:n| 日
    日 -->|1:n| イベント
    日 -->|1:n| タスク
    イベント -->|1:n| タスク
    タスク -->|1:n| サブタスク
```
- タスクは2階層まで許可(タスク-サブタスク)[^1]
[^1]: [イベント内ToDoの階層数について #2](https://github.com/fdic-sbe2/ai_memo_app/issues/2)

## 用語等
- `pk` Primary Key
- `nn` Not Null

## event_table
| カラム名 | 型 | 属性 | 説明 |
| - | - | - | - |
| event_id | uuid4 | pk | イベントID |
| title | CharField | nn | タイトル |
| description | TextField |  | 説明、詳細 |
| start_at | DateTimeField | nn | 開始日時 |
| end_at | DateTimeField | nn | 終了日時 |
| is_all_day | BooleanField | nn | 終日イベントか？ |
| user_id | ForeignKey | nn | ユーザID |

### 詳細
- 終日イベントについて  
  00:00で、半開区間で記述  
  ex) 8/1~8/2の終日  
  - `start_at` = `8/1 00:00`  
  - `end_at` = `8/3 00:00`
  - `is_all_day` = `True`

## task_table
| カラム名 | 型 | 属性 | 説明 |
| - | - | - | - |
| task_id | uuid4 | pk | タスクID |
| parent_event_id | ForeignKey |  | 親のイベントID |
| parent_task_id | ForeignKey |  | 親のタスクID |
| due_at | DateTimeField | nn | タスクの期限 |
| title | CharField | nn | タイトル |
| is_completed | BooleanField | nn | 完了したか？ |
| user_id | ForeignKey | nn | ユーザID |

### タスクの種別(日のタスク、イベントのタスク、タスクの子タスク)の判別方法

| parent_event_id | parent_task_id | タスクの種別 |
| - | - | - |
| Null | Null | 日のタスク |
| 〇 | Null | イベントのタスク |
| Null | 〇 | タスクの子タスク |
| 〇 | 〇 | 禁止 |
