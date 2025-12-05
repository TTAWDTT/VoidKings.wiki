- _在这个项目中我们使用`rapidjson`库进行`json`解析，主要考虑到它的灵活性。其并非最优方案，最优的应该是`simdjson`，但是`rapidjson`简单一点_
### 解析模式
rapidjson支持两种解析模式：
- DOM模式：构建完整的json树（关于json树是啥，你们看看json文件格式就能理解了）
- SAX模式：流式的，我们用不到，很大的json可以用
### 核心类
类名 | 说明
-- | --
rapidjson::Document | DOM 树根节点，继承自 Value，代表整个 JSON 文档
rapidjson::Value | 表示一个 JSON 值（对象、数组、字符串、数字、true/false/null）
rapidjson::Type | 枚举类型：kNullType、kFalseType、kTrueType、kObjectType、kArrayType、kStringType、kNumberType
rapidjson::Allocator | 内存分配器，默认 CrtAllocator，推荐使用 MemoryPoolAllocator 提高性能
rapidjson::Writer | SAX 风格序列化（生成 JSON 字符串）
rapidjson::StringBuffer | 用来接收 Writer 生成的字符串

*我们主要用前两个，拿兵种举例子，Document存储每个兵种的所有数据，Value存储特定兵种的特定数据，通过这个来进行加载*
### 使用方式
#### 1.整体读取config
```cpp
// 从json文件中加载配置，输入为文件路径，返回是否成功
bool UnitManager::loadConfig(const std::string& jsonFile) {
    // 1. 读取JSON文件
    std::string fullPath = cocos2d::FileUtils::getInstance()->fullPathForFilename(jsonFile);
    std::string jsonData = cocos2d::FileUtils::getInstance()->getStringFromFile(fullPath);
    
    if (jsonData.empty()) {
        cocos2d::log("UnitManager: Failed to load config file: %s", jsonFile.c_str());
        return false;
    }

    // 2. 解析JSON -> 树结构
    rapidjson::Document doc;
    doc.Parse(jsonData.c_str());
    
    if (doc.HasParseError()) {
        cocos2d::log("UnitManager: JSON parse error at offset %zu", doc.GetErrorOffset());
        return false;
    }

    // 3. 检查是否有units数组 -> 解析后的顶层必须是units数组
    if (!doc.HasMember("units") || !doc["units"].IsArray()) {
        cocos2d::log("UnitManager: Missing 'units' array in config");
        return false;
    }

    // 4. 遍历解析每个单位配置
    const rapidjson::Value& units = doc["units"]; // 取出顶层unit数组便于便利
    for (rapidjson::SizeType i = 0; i < units.Size(); i++) {
        UnitConfig config;
		if (parseUnitConfig(units[i], config)) { // 将units[i]的数据解析到config结构体中
            _configCache[config.id] = config; // 解析后存入缓存，方便创建时调用
            cocos2d::log("UnitManager: Loaded unit [%d] %s", config.id, config.name.c_str());
        }
    }

    cocos2d::log("UnitManager: Successfully loaded %zu units", _configCache.size());
    return true;
}
```
#### 2.分解config进行配置导入
```cpp
bool UnitManager::parseUnitConfig(const rapidjson::Value& unitJson, UnitConfig& config) {
    // 必需字段检查
    if (!unitJson.HasMember("id") || !unitJson["id"].IsInt()) {
        cocos2d::log("UnitManager: Unit missing 'id' field");
        return false;
    }

    // 基础信息
    config.id = unitJson["id"].GetInt();
    config.name = unitJson.HasMember("name") ? unitJson["name"].GetString() : "Unknown";
    config.spriteFrameName = unitJson.HasMember("spriteFrameName") ? unitJson["spriteFrameName"].GetString() : "";

    // 等级相关数据 - 数组形式
    if (unitJson.HasMember("HP") && unitJson["HP"].IsArray()) {
        config.HP = parseFloatArray(unitJson["HP"]);
    }
    if (unitJson.HasMember("SPEED") && unitJson["SPEED"].IsArray()) {
        config.SPEED = parseFloatArray(unitJson["SPEED"]);
    }
    if (unitJson.HasMember("DP") && unitJson["DP"].IsArray()) {
        config.DP = parseFloatArray(unitJson["DP"]);
    }
    if (unitJson.HasMember("ATK") && unitJson["ATK"].IsArray()) {
        config.ATK = parseFloatArray(unitJson["ATK"]);
    }
    if (unitJson.HasMember("RANGE") && unitJson["RANGE"].IsArray()) {
        config.RANGE = parseFloatArray(unitJson["RANGE"]);
    }

    // AI类型
    int aiTypeValue = unitJson.HasMember("aiType") ? unitJson["aiType"].GetInt() : 0;
    config.aiType = parseAIType(aiTypeValue);

    // 布尔属性
    config.ISREMOTE = unitJson.HasMember("ISREMOTE") ? unitJson["ISREMOTE"].GetBool() : false;
    config.ISFLY = unitJson.HasMember("ISFLY") ? unitJson["ISFLY"].GetBool() : false;

    // 等级上限
    config.MAXLEVEL = unitJson.HasMember("MAXLEVEL") ? unitJson["MAXLEVEL"].GetInt() : 1;

    // 资源消耗
    config.COST_COIN = unitJson.HasMember("COST_COIN") ? unitJson["COST_COIN"].GetInt() : 0;
    config.COST_ELIXIR = unitJson.HasMember("COST_ELIXIR") ? unitJson["COST_ELIXIR"].GetInt() : 0;
    config.COST_POPULATION = unitJson.HasMember("COST_POPULATION") ? unitJson["COST_POPULATION"].GetInt() : 1;
    config.TRAIN_TIME = unitJson.HasMember("TRAIN_TIME") ? unitJson["TRAIN_TIME"].GetInt() : 30;

    return true;
}

std::vector<float> UnitManager::parseFloatArray(const rapidjson::Value& arr) {
    std::vector<float> result;
    for (rapidjson::SizeType i = 0; i < arr.Size(); i++) {
        if (arr[i].IsNumber()) {
            result.push_back(static_cast<float>(arr[i].GetDouble()));
        }
    }
    return result;
}
```