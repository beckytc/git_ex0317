# 霓虹貪食蛇（Neon Snake）— 多媒體遊戲專題

## (a) 專題簡介、使用套件、遊戲玩法

### 專題簡介
本專題以 Python 實作經典貪食蛇小遊戲，並於傳統玩法之上新增 **2 種特色玩法**：
1. **限時黃金果實（Combo Bonus）**：隨機生成倒數計時果實，限時內吃下可獲得額外加分與連擊倍率。
2. **動態障礙物與加速關卡（Dynamic Obstacles & Speed Tier）**：每達指定分數會新增障礙物並微幅提升移動速度，增加策略與反應難度。

### 使用套件
- Python 3.x
- `pygame`（視窗渲染、鍵盤事件處理、音效/計時控制）

安裝指令：
```bash
pip install -r requirements.txt
