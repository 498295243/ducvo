# 深度解析 `ModBehaviour.cs` 完整源码（按执行顺序 + 方法细节）

该类是基于 `Duckov.Modding.ModBehaviour`（游戏自定义 MOD 基类，继承 Unity `MonoBehaviour`）的核心实现，**核心目标是加载并注册自定义游戏物品**，涵盖「Harmony 补丁加载→基础数据初始化→配置解析→物品创建→资源注册」全流程。以下按**执行顺序**拆解每一个核心环节，结合代码细节讲透逻辑。

## 一、类基础结构与前置认知

### 1. 继承与命名空间



```
namespace ItemFrame

{

&#x20;   public class ModBehaviour : Duckov.Modding.ModBehaviour

&#x20;   {

&#x20;       // 核心逻辑+字段+内部类

&#x20;   }

}
```



* `Duckov.Modding.ModBehaviour`：游戏提供的 MOD 基类，封装了基础的 MOD 生命周期（如`OnAfterSetup`），底层继承 Unity `MonoBehaviour`；

* `ItemFrame`：MOD 专属命名空间，隔离代码避免冲突。

### 2. 关键内部类（数据载体）



| 内部类                 | 作用                               |
| ------------------- | -------------------------------- |
| `ItemConfig`        | 自定义物品的配置模型，与 JSON 配置文件字段一一对应（核心） |
| `CraftingItemEntry` | 物品制作配方的原料项（原料 ID + 数量）           |
| `ResourceHolder`    | 资源持有器（保存图标纹理 / 精灵，防止 Unity 自动销毁） |
| `CraftingUtils`     | 静态工具类，负责添加物品制作配方到游戏系统            |

### 3. 静态构造函数（最早执行）



```
static ModBehaviour()

{

&#x20;   // 初始化默认属性映射字典（武器/近战/弹药属性名映射）

&#x20;   Default\_ArmorProperties\_dic = new Dictionary\<string, float>{...};

&#x20;   WeaponMultiplierMap = new Dictionary\<string, string>{...};

&#x20;   MeleeWeaponMultiplierMap = new Dictionary\<string, string>{...};

&#x20;   AmmoMultiplierMap = new Dictionary\<string, string>{...};

&#x20;   // Tag初始化为null（后续从游戏已有Tag复用，避免新建）

&#x20;   Guntag = null;

&#x20;   Bullettag = null;

&#x20;   MeleeWeapontag = null;

&#x20;   Equipmenttag = null;

}
```



* **核心作用**：初始化全局默认配置字典（物品属性名与游戏内部字段的映射）、初始化 Tag 字段为 null（关键修复点：避免新建 Tag 导致的游戏兼容问题）；

* **执行时机**：类第一次被使用时（早于所有实例方法 / 生命周期）。

## 二、核心生命周期执行顺序（Unity + 游戏 MOD 生命周期）

该类的执行完全遵循「游戏 MOD 生命周期 → Unity 生命周期」的嵌套逻辑，核心入口是 `OnAfterSetup`（游戏 MOD 的初始化钩子），完整执行链如下：



```
静态构造函数 → OnAfterSetup（核心入口） → iniMod（基础数据初始化） → CreateTextureAtlas（加载图标） → LoadAllCustomItem（加载物品配置） → createCustomItem（创建物品） → 注册物品/配方/本地化
```

### 阶段 1：MOD 初始化入口 — `OnAfterSetup()`

这是**整个 MOD 的核心入口**（游戏 MOD 框架提供的钩子，在 MOD 加载完成后执行）：



```
protected override void OnAfterSetup()

{

&#x20;   try

&#x20;   {

&#x20;       // 1. 加载Harmony库（用于游戏代码补丁）

&#x20;       HarmonyLoad.Load0Harmony();

&#x20;       // 2. 创建Harmony实例，绑定当前MOD命名空间（避免补丁冲突）

&#x20;       string @namespace = typeof(ModBehaviour).Namespace;

&#x20;       this.harmony = new Harmony(@namespace);

&#x20;       // 3. 自动打所有补丁（Harmony特性：标记\[HarmonyPatch]的方法）

&#x20;       this.harmony.PatchAll();

&#x20;       // 4. 初始化MOD基础数据

&#x20;       ModBehaviour.iniMod();

&#x20;       // 5. 加载图标并创建纹理图集，触发物品加载

&#x20;       ModBehaviour.CreateTextureAtlas();

&#x20;   }

&#x20;   catch (Exception ex)

&#x20;   {

&#x20;       // 全局异常捕获，打印错误+调用栈（调试关键）

&#x20;       UnityEngine.Debug.LogError(\$"Mod初始化失败: {ex.Message}\n{ex.StackTrace}");

&#x20;   }

}
```



* **关键细节**：


  * `HarmonyLoad.Load0Harmony()`：加载 0Harmony.dll（代码注入工具，用于修改游戏原有逻辑）；

  * `harmony.PatchAll()`：自动扫描当前程序集中所有带`[HarmonyPatch]`的方法，打补丁到游戏代码；

  * 整个方法用`try-catch`包裹，防止初始化失败导致 MOD 崩溃。

### 阶段 2：MOD 基础数据初始化 — `iniMod()`



```
public static void iniMod()

{

&#x20;   try

&#x20;   {

&#x20;       // 1. 获取MOD的DLL所在目录（后续加载配置/资源的基础路径）

&#x20;       ModBehaviour.\_dllpath = Directory.GetParent(Assembly.GetExecutingAssembly().Location).FullName;

&#x20;       // 2. 初始化默认护甲属性字典（从JSON模板加载）

&#x20;       ModBehaviour.ini\_Default\_ArmorProperties\_dic();

&#x20;       // 3. 获取游戏默认物品ID（避免自定义ID冲突）

&#x20;       ModBehaviour.getitemId();

&#x20;       // 4. 获取游戏所有已有Tag（复用Tag，不新建）

&#x20;       ModBehaviour.getAllTag();

&#x20;       // 5. 加载物品ID映射表（避免自定义物品ID重复）

&#x20;       ModBehaviour.LoadMapId();

&#x20;   }

&#x20;   catch (Exception ex)

&#x20;   {

&#x20;       UnityEngine.Debug.LogError(\$"iniMod失败: {ex.Message}");

&#x20;   }

}
```

逐个拆解子方法：

#### 2.1 `ini_Default_ArmorProperties_dic()`：加载默认护甲属性模板



```
public static void ini\_Default\_ArmorProperties\_dic()

{

&#x20;   // 拼接JSON模板路径（DLL目录/模板与资源包/自定义物品模板new.json）

&#x20;   string directoryName = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);

&#x20;   string text = Path.Combine(directoryName, "模板与资源包", "自定义物品模板new.json");

&#x20;   if (!File.Exists(text)) { /\* 日志提示文件不存在，返回 \*/ }

&#x20;   // 读取JSON并反序列化（带错误处理，容错JSON格式问题）

&#x20;   string value = File.ReadAllText(text);

&#x20;   JsonSerializerSettings jsonSerializerSettings = new JsonSerializerSettings

&#x20;   {

&#x20;       Error = delegate(...) { /\* 打印JSON解析警告，标记错误已处理 \*/ }

&#x20;   };

&#x20;   ModBehaviour.ItemConfig itemConfig = JsonConvert.DeserializeObject\<ItemConfig>(value, jsonSerializerSettings);

&#x20;  &#x20;

&#x20;   // 将模板中的护甲属性赋值到全局字典

&#x20;   if (itemConfig != null) ModBehaviour.Default\_ArmorProperties\_dic = itemConfig.ArmorProperties;

}
```



* **核心**：从模板 JSON 加载游戏默认的护甲属性，作为自定义物品的基础属性参考。

#### 2.2 `getitemId()`：收集游戏默认物品 ID



```
public static void getitemId()

{

&#x20;   // 获取游戏物品资源集合的单例

&#x20;   ItemAssetsCollection instance = ItemAssetsCollection.Instance;

&#x20;   // 遍历所有默认物品，收集ID到alldefultID（避免自定义ID重复）

&#x20;   for (int i = 0; i < instance.entries.Count; i++)

&#x20;   {

&#x20;       if (!ModBehaviour.alldefultID.Contains(instance.entries\[i].typeID))

&#x20;       {

&#x20;           ModBehaviour.alldefultID.Add(instance.entries\[i].typeID);

&#x20;       }

&#x20;   }

}
```

#### 2.3 `getAllTag()`：收集游戏已有 Tag（核心修复点）



```
public static void getAllTag()

{

&#x20;   try

&#x20;   {

&#x20;       // 遍历所有默认物品ID

&#x20;       for (int i = 0; i < ModBehaviour.alldefultID.Count; i++)

&#x20;       {

&#x20;           // 获取物品预制体

&#x20;           Item prefab = ItemAssetsCollection.GetPrefab(i);

&#x20;           if (prefab == null) continue;

&#x20;           // 收集该物品的护甲属性（AddArmorlist\_idc）

&#x20;           ModBehaviour.AddArmorlist\_idc(prefab);

&#x20;          &#x20;

&#x20;           // 遍历物品的所有Tag

&#x20;           for (int j = 0; j < prefab.Tags.Count; j++)

&#x20;           {

&#x20;               Tag tag = prefab.Tags.list\[j];

&#x20;               if (tag == null) continue;

&#x20;               string tagStr = tag.ToString();

&#x20;               // 按Tag类型分类，复用游戏已有Tag（关键：不新建Tag）

&#x20;               switch (tagStr)

&#x20;               {

&#x20;                   case "Gun": ModBehaviour.AddGunStat\_dic(prefab); Guntag = tag; break;

&#x20;                   case "MeleeWeapon": ModBehaviour.AddMeleeWeaponStat\_dic(prefab); MeleeWeapontag = tag; break;

&#x20;                   case "Bullet": ModBehaviour.AddAmmolist\_dic(prefab); Bullettag = tag; break;

&#x20;                   case "Equipment": Equipmenttag = tag; break;

&#x20;               }

&#x20;               // 收集所有Tag到全局集合（后续自定义物品复用）

&#x20;               if (!ModBehaviour.allItemtag.Contains(tag))

&#x20;               {

&#x20;                   ModBehaviour.allItemtag.Add(tag);

&#x20;                   ModBehaviour.Alltags.Add(\$"{tag.DisplayName}{tagStr}", tagStr);

&#x20;               }

&#x20;           }

&#x20;       }

&#x20;   }

&#x20;   catch (Exception ex) { /\* 日志错误 \*/ }

}
```



* **核心修复**：复用游戏已有 Tag（如 Gun/MeleeWeapon），而非新建`ScriptableObject`类型的 Tag，避免游戏兼容问题；

* 子方法（`AddGunStat_dic`/`AddMeleeWeaponStat_dic`等）：收集对应类型物品的默认属性到全局字典。

#### 2.4 `LoadMapId()`：加载物品 ID 映射表



```
public static void LoadMapId()

{

&#x20;   // 加载“已加载的物品ID.json”，解析为ID映射字典（自定义物品ID→游戏实际ID）

&#x20;   string text = Path.Combine(directoryName, "模板与资源包", "已加载的物品ID.json");

&#x20;   if (!File.Exists(text)) { /\* 日志提示 \*/ }

&#x20;   Dictionary\<string, int> dictionary = JsonConvert.DeserializeObject\<Dictionary\<string, int>>(File.ReadAllText(text));

&#x20;   if (dictionary != null) ModBehaviour.CustomItemMap = dictionary;

}
```

### 阶段 3：加载图标并创建纹理图集 — `CreateTextureAtlas()`



```
public static void CreateTextureAtlas()

{

&#x20;   Stopwatch stopwatch = Stopwatch.StartNew(); // 计时（调试性能）

&#x20;   try

&#x20;   {

&#x20;       // 1. 遍历MOD目录下的所有子目录，收集icons文件夹路径

&#x20;       string\[] array = Directory.GetDirectories(Path.GetDirectoryName(ModBehaviour.\_dllpath));

&#x20;       for (int i = 0; i < array.Length; i++)

&#x20;       {

&#x20;           string path = Path.Combine(array\[i], "icons");

&#x20;           if (Directory.Exists(path))

&#x20;           {

&#x20;               string\[] files = Directory.GetFiles(path);

&#x20;               ModBehaviour.all\_iconsPaths.Add(files);

&#x20;           }

&#x20;       }

&#x20;       // 2. 加载所有图标文件为Sprite，存入\_atlasSprites（纹理图集）

&#x20;       foreach (string\[] iconFiles in ModBehaviour.all\_iconsPaths)

&#x20;       {

&#x20;           foreach (string text in iconFiles)

&#x20;           {

&#x20;               try

&#x20;               {

&#x20;                   byte\[] data = File.ReadAllBytes(text);

&#x20;                   Texture2D texture2D = new Texture2D(2, 2, TextureFormat.RGBA32, false) { filterMode = FilterMode.Bilinear };

&#x20;                   texture2D.Apply();

&#x20;                   if (texture2D.LoadImage(data)) // 加载图片数据

&#x20;                   {

&#x20;                       // 创建Sprite，存入字典（路径→Sprite）

&#x20;                       Sprite value = Sprite.Create(texture2D, new Rect(0f, 0f, (float)texture2D.width, (float)texture2D.height), ModBehaviour.vector, 100f);

&#x20;                       ModBehaviour.\_atlasSprites\[text] = value;

&#x20;                   }

&#x20;               }

&#x20;               catch (Exception ex) { /\* 日志加载失败 \*/ }

&#x20;           }

&#x20;       }

&#x20;       // 3. 加载完成后，触发自定义物品配置加载

&#x20;       ModBehaviour.LoadAllCustomItem();

&#x20;   }

&#x20;   catch (Exception ex) { /\* 日志错误 \*/ }

&#x20;   finally

&#x20;   {

&#x20;       // 打印加载统计（成功/失败数+耗时）

&#x20;       UnityEngine.Debug.Log(string.Format("加载自定义物品结束，加载成功{0}个，加载失败{1}个\*\*\*json文件错误{2}个，总耗时: {3}ms ({4:F2}秒)",

&#x20;           ModBehaviour.configsuc,

&#x20;           ModBehaviour.configcounts - ModBehaviour.configsuc,

&#x20;           ModBehaviour.test,

&#x20;           stopwatch.ElapsedMilliseconds,

&#x20;           stopwatch.Elapsed.TotalSeconds));

&#x20;   }

}
```



* **核心**：将所有自定义物品的图标加载为 Unity Sprite，存入纹理图集字典，为后续物品设置图标做准备；

* 最后调用`LoadAllCustomItem()`，进入物品配置加载阶段。

### 阶段 4：加载所有自定义物品配置 — `LoadAllCustomItem()`

这是**多线程加载 JSON 配置的核心方法**，重点处理并发安全：



```
public static void LoadAllCustomItem()

{

&#x20;   try

&#x20;   {

&#x20;       List\<string\[]> list = new List\<string\[]>();

&#x20;       // 1. 遍历MOD目录下的所有子目录，收集Configs文件夹中的JSON文件

&#x20;       foreach (string text in Directory.GetDirectories(Path.GetDirectoryName(ModBehaviour.\_dllpath)))

&#x20;       {

&#x20;           string path = Path.Combine(text, "Configs");

&#x20;           string path2 = Path.Combine(text, "icons");

&#x20;           if (Directory.Exists(path) && Directory.Exists(path2))

&#x20;           {

&#x20;               string\[] files = Directory.GetFiles(path, "\*.json", SearchOption.AllDirectories);

&#x20;               list.Add(files);

&#x20;               ModBehaviour.configcounts += files.Length; // 统计总配置文件数

&#x20;           }

&#x20;       }

&#x20;       // 2. 多线程遍历JSON文件（Parallel.ForEach：提高加载效率）

&#x20;       Parallel.ForEach\<string\[]>(list, delegate (string\[] content)

&#x20;       {

&#x20;           Parallel.ForEach\<string>(content, delegate (string jsonPath)

&#x20;           {

&#x20;               try

&#x20;               {

&#x20;                   // 读取JSON内容

&#x20;                   string value = File.ReadAllText(jsonPath);

&#x20;                   // JSON反序列化（带错误处理）

&#x20;                   JsonSerializerSettings jsonSerializerSettings = new JsonSerializerSettings

&#x20;                   {

&#x20;                       Error = delegate (...) { /\* 打印警告，标记错误已处理 \*/ }

&#x20;                   };

&#x20;                   ModBehaviour.ItemConfig itemConfig2 = JsonConvert.DeserializeObject\<ItemConfig>(value, jsonSerializerSettings);

&#x20;                  &#x20;

&#x20;                   // 3. 过滤有效配置（非空+NewItemId≠0）

&#x20;                   if (itemConfig2 != null && itemConfig2.NewItemId != 0)

&#x20;                   {

&#x20;                       lock (itemConfigs) // 线程安全锁：避免多线程同时修改集合

&#x20;                       {

&#x20;                           ModBehaviour.itemConfigs.Add(itemConfig2);

&#x20;                       }

&#x20;                   }

&#x20;               }

&#x20;               catch (Exception ex)

&#x20;               {

&#x20;                   UnityEngine.Debug.LogError(\$"加载JSON失败 {jsonPath}: {ex.Message}");

&#x20;                   test++; // 统计JSON加载失败数

&#x20;               }

&#x20;           });

&#x20;       });

&#x20;       // 4. 打印有效配置数，遍历创建自定义物品

&#x20;       UnityEngine.Debug.Log(string.Format("一共有：{0}个文件！", ModBehaviour.itemConfigs.Count));

&#x20;       foreach (ModBehaviour.ItemConfig itemConfig in ModBehaviour.itemConfigs)

&#x20;       {

&#x20;           ModBehaviour.createCustomItem(itemConfig);

&#x20;       }

&#x20;       ModBehaviour.isfinish = true;

&#x20;      &#x20;

&#x20;       // 5. 生成模板JSON（方便用户自定义物品）

&#x20;       if (ModBehaviour.\_dllpath != null)

&#x20;       {

&#x20;           ModBehaviour.GenerateTemplateJson(ModBehaviour.\_dllpath);

&#x20;       }

&#x20;   }

&#x20;   catch (Exception ex) { /\* 日志错误 \*/ }

}
```



* **关键细节**：


  * `Parallel.ForEach`：多线程加载 JSON，提升大量配置文件的加载效率；

  * `lock (itemConfigs)`：线程安全锁，防止多线程同时修改`itemConfigs`集合导致的 “集合已修改，无法枚举” 错误；

  * `test++`：统计 JSON 解析失败的数量，用于最终的加载统计。

### 阶段 5：创建自定义物品 — `createCustomItem()`

这是**物品创建的核心方法**，从预制体实例化→ID 分配→属性设置→注册全流程：



```
public static void createCustomItem(ModBehaviour.ItemConfig itemConfig)

{

&#x20;   try

&#x20;   {

&#x20;       // 1. 获取原始物品预制体（基于OriginalItemId）

&#x20;       Item prefab = ItemAssetsCollection.GetPrefab(itemConfig.OriginalItemId);

&#x20;       if (prefab == null) { /\* 日志提示，返回 \*/ }

&#x20;       // 2. 实例化预制体，重命名，设置不销毁

&#x20;       GameObject gameObject = UnityEngine.Object.Instantiate\<GameObject>(prefab.gameObject);

&#x20;       gameObject.name = string.Format("CustomItem\_{0}", itemConfig.NewItemId);

&#x20;       UnityEngine.Object.DontDestroyOnLoad(gameObject);

&#x20;       Item component = gameObject.GetComponent\<Item>();

&#x20;       if (component == null) { /\* 日志提示，返回 \*/ }

&#x20;       // 3. 分配唯一ID（避免冲突）

&#x20;       int newItemId = itemConfig.NewItemId;

&#x20;       bool flag = false;

&#x20;       // 3.1 优先从映射表获取已分配的ID

&#x20;       if (ModBehaviour.CustomItemMap != null)

&#x20;       {

&#x20;           string text = \$"{itemConfig.OriginalItemId}\_{itemConfig.NewItemId}\_{itemConfig.DisplayName}";

&#x20;           if (ModBehaviour.CustomItemMap.Keys.Contains(text))

&#x20;           {

&#x20;               itemConfig.NewItemId = ModBehaviour.CustomItemMap\[text];

&#x20;               ModBehaviour.alldefultID.Add(itemConfig.NewItemId);

&#x20;               flag = true;

&#x20;           }

&#x20;       }

&#x20;       // 3.2 若映射表无ID，自动重试分配（最多100次）

&#x20;       if (!flag)

&#x20;       {

&#x20;           int num = 100;

&#x20;           int num2 = 0;

&#x20;           while (ModBehaviour.alldefultID.Contains(itemConfig.NewItemId) && num2 < num)

&#x20;           {

&#x20;               UnityEngine.Debug.Log(string.Format("{0}ID重复！！", itemConfig.NewItemId));

&#x20;               num2++;

&#x20;               itemConfig.NewItemId += num2;

&#x20;               UnityEngine.Debug.Log(string.Format("重新分配ID：{0}", itemConfig.NewItemId));

&#x20;               if (num2 >= num) { /\* 日志分配失败，返回 \*/ }

&#x20;           }

&#x20;       }

&#x20;       // 3.3 将新ID加入全局集合，标记已使用

&#x20;       if (!ModBehaviour.alldefultID.Contains(itemConfig.NewItemId))

&#x20;       {

&#x20;           ModBehaviour.alldefultID.Add(itemConfig.NewItemId);

&#x20;       }

&#x20;       // 4. 设置物品属性（核心）

&#x20;       ModBehaviour.SetItemProperties(component, itemConfig);

&#x20;       // 5. 设置制作配方

&#x20;       ModBehaviour.SetupCraftingFormula(itemConfig);

&#x20;       // 6. 设置本地化文本（显示名称/描述）

&#x20;       ModBehaviour.SetLocalizationTexts(itemConfig);

&#x20;       // 7. 设置物品图标

&#x20;       ModBehaviour.SetItemIcon(component, prefab, itemConfig);

&#x20;       // 8. 设置世界模型纹理

&#x20;       ModBehaviour.SetWorldModelTexture(component, itemConfig);

&#x20;       // 9. 注册物品到游戏系统

&#x20;       ModBehaviour.RegisterItem(component, itemConfig, gameObject, newItemId);

&#x20;   }

&#x20;   catch (Exception arg) { /\* 日志错误 \*/ }

}
```

#### 关键子方法拆解：

##### 5.1 `SetItemProperties()`：核心属性赋值（含 Tag 修复）



```
private static void SetItemProperties(Item item, ModBehaviour.ItemConfig config)

{

&#x20;   try

&#x20;   {

&#x20;       // 1. 赋值基础属性（私有字段，通过SetPrivateValue通用方法）

&#x20;       ModBehaviour.SetPrivateValue(item, "typeID", config.NewItemId);

&#x20;       ModBehaviour.SetPrivateValue(item, "weight", config.Weight);

&#x20;       ModBehaviour.SetPrivateValue(item, "value", config.Value);

&#x20;       ModBehaviour.SetPrivateValue(item, "displayName", config.LocalizationKey);

&#x20;       ModBehaviour.SetPrivateValue(item, "quality", config.Quality);

&#x20;       ModBehaviour.SetPrivateValue(item, "order", 0);

&#x20;       item.Tags.Clear();

&#x20;       // 2. Tag赋值（核心修复：优先复用游戏已有Tag）

&#x20;       foreach (string tagName in config.Tags)

&#x20;       {

&#x20;           // 2.1 查找游戏已有Tag，复用

&#x20;           Tag existingTag = allItemtag.FirstOrDefault(t => t != null && t.ToString() == tagName);

&#x20;           if (existingTag != null)

&#x20;           {

&#x20;               item.Tags.Add(existingTag);

&#x20;               continue;

&#x20;           }

&#x20;           // 2.2 无已有Tag则新建（容错处理）

&#x20;           try

&#x20;           {

&#x20;               Tag newTag = ScriptableObject.CreateInstance\<Tag>();

&#x20;               UnityEngine.Object.DontDestroyOnLoad(newTag);

&#x20;               // 尝试赋值Tag名称（支持多字段名，容错）

&#x20;               bool setSuccess = false;

&#x20;               string\[] possibleNames = { "DisplayName", "Id", "Key", "TagName", "name", "m\_Name" };

&#x20;               foreach (string fieldName in possibleNames)

&#x20;               {

&#x20;                   if (ModBehaviour.SetPrivateValue(newTag, fieldName, tagName))

&#x20;                   {

&#x20;                       setSuccess = true;

&#x20;                       break;

&#x20;                   }

&#x20;               }

&#x20;               // 无论赋值是否成功，都添加（避免卡死）

&#x20;               item.Tags.Add(newTag);

&#x20;               allItemtag.Add(newTag);

&#x20;           }

&#x20;           catch (Exception ex) { /\* 日志警告，继续处理下一个Tag \*/ }

&#x20;       }

&#x20;       // 3. 设置食物/饮料/药品/近战/弹药/护甲等属性

&#x20;       ModBehaviour.SetupFoodDrinkComponent(item, config);

&#x20;       ModBehaviour.SetupDrugComponent(item, config);

&#x20;       ModBehaviour.ModifyAccessoryEffects(item, config);

&#x20;       if (config.WeaponProperties != null) ModBehaviour.readAndChangeWeaponField(item, config);

&#x20;       if (config.AmmoProperties != null) ModBehaviour.ApplyAmmoProperties(item, config);

&#x20;       if (config.MeleeWeaponProperties != null) ModBehaviour.SetupMeleeWeaponComponent(item, config);

&#x20;       if (config.AdditionalSlotCount > 0) ModBehaviour.AdditionalSlotchange(item, config);

&#x20;       ModBehaviour.ApplyArmorProperties(item, config);

&#x20;   }

&#x20;   catch (Exception arg) { /\* 日志错误 \*/ }

}
```



* **核心工具方法**：`SetPrivateValue`（通用私有字段 / 属性赋值）



```
private static bool SetPrivateValue(object target, string fieldName, object value)

{

&#x20;   if (target == null || string.IsNullOrEmpty(fieldName) || value == null)

&#x20;       return false;

&#x20;   try

&#x20;   {

&#x20;       // 1. 查找字段（含父类）

&#x20;       FieldInfo field = target.GetType().GetField(fieldName, BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic);

&#x20;       if (field == null)

&#x20;       {

&#x20;           Type type = target.GetType().BaseType;

&#x20;           while (type != null && field == null)

&#x20;           {

&#x20;               field = type.GetField(fieldName, BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic);

&#x20;               type = type.BaseType;

&#x20;           }

&#x20;       }

&#x20;       if (field != null) { field.SetValue(target, value); return true; }

&#x20;       // 2. 字段找不到则查找属性（含父类）

&#x20;       PropertyInfo prop = target.GetType().GetProperty(fieldName, BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic);

&#x20;       if (prop == null)

&#x20;       {

&#x20;           Type type = target.GetType().BaseType;

&#x20;           while (type != null && prop == null)

&#x20;           {

&#x20;               prop = type.GetProperty(fieldName, BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic);

&#x20;               type = type.BaseType;

&#x20;           }

&#x20;       }

&#x20;       if (prop != null && prop.CanWrite) { prop.SetValue(target, value); return true; }

&#x20;       return false;

&#x20;   }

&#x20;   catch (Exception ex) { /\* 日志警告 \*/ return false; }

}
```



* 作用：统一处理私有字段 / 属性的赋值，支持父类字段，避免重复写反射代码，提升容错性。

##### 5.2 `SetItemIcon()`：设置物品图标（容错 + 资源持有）



```
private static void SetItemIcon(Item newItem, Item originalItem, ModBehaviour.ItemConfig config)

{

&#x20;   // 1. 配置无图标文件：复用原始物品图标

&#x20;   if (string.IsNullOrEmpty(config.IconFileName))

&#x20;   {

&#x20;       UnityEngine.Debug.Log(\$"{newItem.DisplayName}配置图片为空！使用原始物品图标");

&#x20;       FieldInfo field = typeof(Item).GetField("icon", BindingFlags.Instance | BindingFlags.NonPublic);

&#x20;       if (field != null && originalItem != null) field.SetValue(newItem, field.GetValue(originalItem));

&#x20;       return;

&#x20;   }

&#x20;   // 2. 查找图标Sprite

&#x20;   Sprite sprite = null;

&#x20;   int num = 0;

&#x20;   foreach (string\[] array in ModBehaviour.all\_iconsPaths)

&#x20;   {

&#x20;       foreach (string text in array)

&#x20;       {

&#x20;           if (Path.GetFileName(text) == config.IconFileName)

&#x20;           {

&#x20;               num++;

&#x20;               if (num > 1) UnityEngine.Debug.Log("图片名称冲突，覆盖");

&#x20;               sprite = ModBehaviour.\_atlasSprites\[text];

&#x20;               break;

&#x20;           }

&#x20;       }

&#x20;   }

&#x20;   // 3. 图标找不到：复用原始图标；找到则设置并保存资源

&#x20;   try

&#x20;   {

&#x20;       if (sprite == null)

&#x20;       {

&#x20;           // 复用原始图标

&#x20;           FieldInfo field = typeof(Item).GetField("icon", BindingFlags.Instance | BindingFlags.NonPublic);

&#x20;           if (field != null && originalItem != null) field.SetValue(newItem, field.GetValue(originalItem));

&#x20;       }

&#x20;       else

&#x20;       {

&#x20;           // 创建ResourceHolder保存Sprite/纹理，防止Unity销毁

&#x20;           GameObject gameObject = new GameObject(\$"IconHolder\_{config.NewItemId}");

&#x20;           UnityEngine.Object.DontDestroyOnLoad(gameObject);

&#x20;           gameObject.AddComponent\<ModBehaviour.ResourceHolder>().SetIcon(sprite.texture, sprite);

&#x20;           // 赋值给物品的icon私有字段

&#x20;           FieldInfo field = typeof(Item).GetField("icon", BindingFlags.Instance | BindingFlags.NonPublic);

&#x20;           if (field != null) field.SetValue(newItem, sprite);

&#x20;       }

&#x20;   }

&#x20;   catch (Exception arg) { /\* 日志警告，复用原始图标 \*/ }

}
```

##### 5.3 `RegisterItem()`：注册物品到游戏系统



```
private static void RegisterItem(Item item, ModBehaviour.ItemConfig ItemConfig, GameObject clonedObj, int OriginalitemId)

{

&#x20;   // 调用游戏API添加动态物品

&#x20;   if (ItemAssetsCollection.AddDynamicEntry(item))

&#x20;   {

&#x20;       UnityEngine.Debug.Log(\$"已注册物品{item.DisplayName}\*\*\*{item.TypeID}\*\*\*{item.Value}");

&#x20;       ModBehaviour.configsuc++; // 统计成功数

&#x20;       ModBehaviour.SaveIdMappings(item, ItemConfig, OriginalitemId); // 保存ID映射

&#x20;       return;

&#x20;   }

&#x20;   // 注册失败：销毁实例，日志提示

&#x20;   UnityEngine.Debug.Log(\$"注册物品失败{item.DisplayName}\*\*\*{item.TypeID}\*\*\*{item.Value}");

&#x20;   UnityEngine.Object.Destroy(clonedObj);

}
```

## 三、其他辅助方法（核心逻辑补充）

### 1. `GenerateTemplateJson()`：生成配置模板



```
public static void GenerateTemplateJson(string dllpath)

{

&#x20;   // 创建默认ItemConfig实例，赋值默认值

&#x20;   ModBehaviour.ItemConfig itemConfig = new ModBehaviour.ItemConfig

&#x20;   {

&#x20;       OriginalItemId = 0,

&#x20;       NewItemId = 0,

&#x20;       DisplayName = "物品显示名称",

&#x20;       // ... 其他默认值

&#x20;   };

&#x20;   // 赋值默认属性字典

&#x20;   itemConfig.WeaponProperties = ModBehaviour.Default\_WeaponProperties\_dic;

&#x20;   itemConfig.mshook = ModBehaviour.Default\_ArmorProperties\_dic;

&#x20;   // 序列化为格式化的JSON，写入模板文件

&#x20;   string contents = JsonConvert.SerializeObject(itemConfig, Formatting.Indented);

&#x20;   string text = Path.Combine(dllpath, "模板与资源包", "自定义物品模板.json");

&#x20;   File.WriteAllText(text, contents);

&#x20;   // 同时生成标签/ID映射模板

}
```



* 作用：为 MOD 开发者生成标准化的 JSON 配置模板，降低自定义物品的配置难度。

### 2. `SetupCraftingFormula()`：添加制作配方



```
private static void SetupCraftingFormula(ModBehaviour.ItemConfig config)

{

&#x20;   if (string.IsNullOrEmpty(config.FormulaId) || config.CostItems == null || config.CostItems.Length == 0) return;

&#x20;   try

&#x20;   {

&#x20;       // 转换原料项为游戏格式

&#x20;       List\<ValueTuple\<int, long>> list = new List\<ValueTuple\<int, long>>();

&#x20;       foreach (ModBehaviour.CraftingItemEntry craftingItemEntry in config.CostItems)

&#x20;       {

&#x20;           if (craftingItemEntry.ItemId > 0 && craftingItemEntry.Amount > 0L)

&#x20;           {

&#x20;               list.Add(new ValueTuple\<int, long>(craftingItemEntry.ItemId, craftingItemEntry.Amount));

&#x20;           }

&#x20;       }

&#x20;       // 调用工具类添加配方

&#x20;       if (list.Count > 0)

&#x20;       {

&#x20;           ModBehaviour.CraftingUtils.AddCraftingFormula(config.FormulaId, config.CraftingMoney, list.ToArray(), config.NewItemId, config.ResultItemAmount, config.CraftingTags, config.RequirePerk, config.UnlockByDefault, config.HideInIndex, config.LockInDemo);

&#x20;       }

&#x20;   }

&#x20;   catch (Exception arg) { /\* 日志错误 \*/ }

}
```

## 四、核心逻辑总结（新手视角）

这个`ModBehaviour`类的核心是 \*\*“复用游戏原有资源 + 标准化配置 + 容错处理”\*\*，完整流程可简化为：



1. **初始化准备**：加载 Harmony 补丁→获取游戏默认物品 ID/Tag→加载默认属性模板；

2. **资源加载**：加载所有自定义图标，生成纹理图集；

3. **配置解析**：多线程加载 JSON 配置，过滤有效配置（线程安全）；

4. **物品创建**：基于原始物品预制体实例化→分配唯一 ID→设置属性 / Tag / 图标 / 配方；

5. **注册生效**：将自定义物品注册到游戏系统，生成模板方便后续开发。

### 新手重点关注的坑点：



1. **线程安全**：`LoadAllCustomItem`中`lock (itemConfigs)`必须加，否则多线程修改集合会崩溃；

2. **Tag 复用**：优先用`getAllTag`收集的游戏已有 Tag，避免新建`ScriptableObject`类型的 Tag 导致兼容问题；

3. **私有字段赋值**：必须用`SetPrivateValue`（反射），因为游戏物品的核心字段（如`typeID`、`icon`）是私有的；

4. **资源持有**：用`ResourceHolder`保存图标纹理，防止 Unity 自动销毁导致图标丢失；

5. **ID 冲突**：`createCustomItem`中的 ID 重试机制，避免自定义 ID 与游戏默认 ID 重复。

如果需要针对某个具体方法（如`ApplyArmorProperties`、`ModifyAccessoryEffects`）做更细的解析，可以指出，我会补充！

> （注：文档部分内容可能由 AI 生成）