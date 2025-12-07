### HUD界面
**需要实现的组件**：
- 顶部资源栏（金币、圣水、工人、人口）
- 底部建造菜单（分类：防御、资源、军事、装饰）
- 建筑信息面板（点击建筑弹出）
- 快捷按钮（商店、设置、任务）

**实现建议**：
```cpp
// 创建 Classes/UI/HUD.h
class HUD : public Layer {
public:
    static HUD* create();
    
    // 更新资源显示
    void updateResourceDisplay(ResourceType type, int value);
    
    // 显示建筑信息
    void showBuildingInfo(Building* building);
    
private:
    Label* _goldLabel;
    Label* _elixirLabel;
    Menu* _buildMenu;
    Node* _buildingInfoPanel;
};
```

**美术需求**：
- UI底板PNG（顶栏、建造菜单背景）
- 资源图标（金币、圣水、工人、人口）
- 建筑图标（所有建筑缩略图）
- 按钮素材（正常、按下、禁用三态）

## 战斗进攻UI
```cpp
// 在 BattleScene 中添加
class BattleScene : public Scene {
    // 顶部战斗信息
    Label* _destructionLabel;      // 摧毁率：45%
    Label* _timeLabel;             // 剩余时间：2:30
    Label* _lootLabel;             // 可掠夺：金币 5000
    
    // 底部兵种选择栏
    Menu* _troopMenu;
    std::map<int, int> _availableTroops;  // unitId -> count
    
    // 当前选中兵种
    int _selectedUnitId = -1;
    
    void onTroopButtonClick(int unitId);
    void onMapClick(Vec2 position);  // 放置士兵
};
```