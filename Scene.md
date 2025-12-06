本节介绍项目中所有 Scene（场景）系统的架构、设计理念与使用方式。
目前Scenes类下只有MainMenuScene已完整实现，后续需进行游戏窗口大小的调整以及BaseScene、BattleScene等场景的实现。
# Scenes 目录结构
Classes/Scenes/
│
├── MainMenuScene.h / .cpp     ← 主菜单场景（已完整实现且设置为游戏启动场景）
├── BaseScene.h / .cpp         ← 游戏主逻辑/战斗场景 （待实现）
└── BattleScene.h / .cpp       
所有场景继承自cocos2d::Scene，并遵循 Cocos2d-x 标准模式：
```cpp
static Scene* createScene();
virtual bool init() override;
CREATE_FUNC(SceneName);
```

# MainMenuScene（主菜单场景）
## MainMenuScene 是游戏的启动场景，负责：
### 渲染背景与游戏 Logo
### 提供“Start Game/ Setting / Rules / Exit”入口
注意：后续所有按钮名称采用首字母大写，单词间以空格分隔的格式
### 通过点击按钮切换 UI Layer
### 负责跳转到后续场景
该场景已经完全可运行，是所有后续场景的入口。

## Layer 切换机制
下面的函数是整个 UI 切换的核心：
```cpp
void MainMenuScene::switchToLayer(Node* targetLayer)
{
    mainMenuLayer->setVisible(targetLayer == mainMenuLayer);
    settingsLayer->setVisible(targetLayer == settingsLayer);
    ruleLayer->setVisible(targetLayer == ruleLayer);
}
```
通过比较指针判断应该显示哪个 Layer，逻辑简洁、无状态，适合扩展。

## UI 构建流程
### 创建背景图
将背景作为Sprite的子类使用图片素材渲染

### 创建 Logo
将Void Kings作为Label的子类使用 TTF 字体渲染。

### 创建按钮
按钮使用以下公共样式：
```cpp
    float buttonWidth = 200;
    float buttonHeight = 50;
    float buttonSpacing = 70;
```

每个按钮通过：
```cpp
(visibleSize.width / 2, startY - buttonSpacing * n)
```
实现垂直排列。

创建按钮文字（Label）
```cpp
auto startLabel = Label::createWithSystemFont("按钮名", "字体风格", 字体大小);
startLabel->setColor(Color3B::字体颜色);
startLabel->setAnchorPoint(Vec2(0.5f,0.5f));
```

创建按钮可点击对象（MenuItemLabel）
```cpp
auto startButton = MenuItemLabel::create(
    startLabel,
    CC_CALLBACK_1(MainMenuScene::回调函数, this)
);
```

使用 DrawNode 绘制按钮背景
按钮背景分两层：
实心矩形（底色）
```cpp
startBg->drawSolidRect(
    Vec2(-buttonWidth / 2, -buttonHeight / 2),
    Vec2(buttonWidth / 2, buttonHeight / 2),
    Color4F(0.3f, 0.3f, 0.5f, 0.9f)//自定义颜色
);
```
边框（外框线）
```cpp
startBg->drawRect(
    Vec2(-buttonWidth / 2, -buttonHeight / 2),
    Vec2(buttonWidth / 2, buttonHeight / 2),
    Color4F(1.0f, 0.84f, 0.0f, 1.0f)//自定义颜色
);
```

把背景挂到按钮上
```cpp
startBg->setPosition(
    startButton->getContentSize().width / 2,
    startButton->getContentSize().height / 2
);//背景放在 MenuItemLabel 的正中心
startButton->addChild(startBg, -1);
```

### 创建 SettingsLayer / RuleLayer
结构类似，包含：一个标题 Label，一个 Return 按钮返回主界面

##  “开始游戏”跳转点
当前 onStart() 指向 BaseScene：
```cpp
auto scene = BaseScene::createScene();
Director::getInstance()->replaceScene(TransitionFade::create(0.5f, scene, Color3B::BLACK));
```
后续战斗场景同学只需要替换为：
```cpp
auto scene = BattleScene::createScene();
```
即可从主菜单跳转到自己的战斗场景。



