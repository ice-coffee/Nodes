---
status: draft
updated: 2026-12-01
scope: nlohmann/json 3.x，C++17
---

# nlohmann/json：在 C++ 中解析、构造与转换 JSON

nlohmann/json 是单头文件第三方库，命名空间为 `nlohmann`，核心类型是 `nlohmann::json`。一个 20 行左右的 C++ 程序可以完成 JSON 文本解析、字段访问和对象序列化。

字段缺失、类型不匹配和异常处理会决定代码能否用于实际项目。示例使用 C++17 语法，手写字段映射和 `from_json` / `to_json` 转换分别说明。

## 引入与编译

nlohmann/json 不属于 C++ 标准库，使用前需要把 `json.hpp` 放进工程的头文件搜索路径。它不需要单独链接二进制库。

```c++
#include <nlohmann/json.hpp>

using json = nlohmann::json;
```

如果使用包管理器，安装方式取决于工程构建系统。以 CMake 为例，项目已经通过包管理器提供 `nlohmann_json::nlohmann_json` 时，可以这样链接：

```cmake
find_package(nlohmann_json CONFIG REQUIRED)
target_link_libraries(app PRIVATE nlohmann_json::nlohmann_json)
```

关键点是只需要头文件和 CMake target；不要为它添加不存在的运行时库链接项。

## 解析 JSON 文本

`json::parse` 把字符串、输入流或迭代器范围解析成 `json` 对象。解析失败时，默认抛出 `nlohmann::json::parse_error`。

```c++
#include <iostream>
#include <nlohmann/json.hpp>
#include <string>

using json = nlohmann::json;

int main() {
    const std::string text = R"({
        "name": "Ada",
        "age": 37,
        "enabled": true,
        "tags": ["cpp", "json"]
    })";

    const json value = json::parse(text);
    std::cout << value.at("name").get<std::string>() << '\n';
    std::cout << value.at("tags").at(0).get<std::string>() << '\n';
}
```

这段代码解决文本到结构化对象的转换；`R"(...)"` 是原始字符串字面量，减少 JSON 内部双引号的转义。

### 解析失败时不抛异常

输入来自网络、文件或用户时，可以使用 `json::parse` 的 `allow_exceptions` 参数。失败后返回一个 discarded 值，必须通过 `is_discarded()` 判断结果。

```c++
const std::string text = R"({"id": 10)";
const json value = json::parse(text, nullptr, false);

if (value.is_discarded()) {
    std::cerr << "invalid JSON\n";
    return 1;
}
```

对单次解析而言，异常版本更容易定位错误；批量处理不可信文本时，无异常版本可以把失败转成显式分支。

## 访问字段与数组元素

`at()` 适合字段必须存在的场景，缺失字段会抛出 `json::out_of_range`；`operator[]` 适合构造 JSON，也可以在访问对象字段时创建缺失键。

```c++
json value = {
    {"name", "Ada"},
    {"scores", {90, 95, 88}}
};

const std::string name = value.at("name").get<std::string>();
const int first_score = value.at("scores").at(0).get<int>();

value["city"] = "London";       // 缺失键会被创建
value["scores"].push_back(100); // 向数组追加元素
```

读取外部 JSON 时，不应使用 `operator[]` 代替必填字段校验。拼写错误或字段缺失会改变原对象，问题会延迟到后续代码才暴露。

### `value()` 读取可选字段

`value(key, default_value)` 在字段不存在时返回默认值，但字段存在且类型不匹配时仍会抛出类型异常。

```c++
const int retry_count = value.value("retry_count", 3);
const bool debug = value.value("debug", false);
```

如果字段可能同时缺失或类型错误，应先用 `contains()` 和 `is_*()` 检查，或者捕获 `json::exception`。

```c++
if (value.contains("retry_count") && value["retry_count"].is_number_integer()) {
    const int retry_count = value["retry_count"].get<int>();
}
```

## 判断 JSON 类型

`json` 可以表示对象、数组、字符串、布尔值、整数、浮点数和 `null`。访问前先判断类型，可以把外部输入的错误转成明确的校验失败。

| 判断函数 | 对应 JSON 类型 |
| --- | --- |
| `is_object()` | 对象 |
| `is_array()` | 数组 |
| `is_string()` | 字符串 |
| `is_boolean()` | 布尔值 |
| `is_number_integer()` | 整数 |
| `is_number_float()` | 浮点数 |
| `is_null()` | `null` |
| `is_discarded()` | 解析失败后的特殊值 |

遍历对象时，`items()` 同时提供键和值；遍历数组时，直接遍历 `json` 对象即可。

```c++
for (const auto& [key, item] : value.items()) {
    std::cout << key << ": " << item << '\n';
}

for (const auto& score : value.at("scores")) {
    std::cout << score.get<int>() << '\n';
}
```

结构未知时，`items()` 比把对象强行转换成 `std::map` 更直接；结构已知时，应使用 `at()` 或类型转换尽早校验。

## 构造与序列化 JSON

初始化列表可以直接构造对象和数组，`dump()` 把 `json` 对象序列化为字符串。

```c++
json value = {
    {"name", "Ada"},
    {"active", true},
    {"roles", {"admin", "reviewer"}}
};

const std::string compact = value.dump();
const std::string pretty = value.dump(2);
```

`dump(2)` 使用 2 个空格缩进，适合日志和配置文件；网络传输通常使用无缩进结果以减少字节数。

### 修改、删除和合并

对象字段可以直接赋值，`erase()` 删除字段，`update()` 把另一个对象的键值写入当前对象。

```c++
value["active"] = false;
value.erase("roles");

json extra = {
    {"version", 1},
    {"active", true}
};
value.update(extra); // 同名键 active 使用 extra 中的值
```

`update()` 会覆盖同名键；需要保留原值时，应先用 `contains()` 判断，或显式写出合并规则。

## STL 类型与 JSON 互转

nlohmann/json 支持常见 STL 容器的转换，例如 `std::vector<int>` 和 `std::map<std::string, T>`。可选值类型的支持应按项目锁定版本核对，必要时提供自定义序列化器。

读取容器使用 `get<T>()`，写入则通过 json 构造函数完成。

```c++
#include <map>
#include <string>
#include <vector>

std::vector<int> scores = {90, 95, 88};
json array = scores;

std::map<std::string, int> counters = {
    {"ok", 3},
    {"failed", 1}
};
json object = counters;

const auto restored = array.get<std::vector<int>>();
```

转换要求 JSON 结构和目标 C++ 类型匹配。字符串不会自动按十进制文本解析成整数；字符串键的映射通常对应 JSON 对象。

**数值转换不负责业务范围校验。** 浮点数转整数可能截断小数，转换到较窄整数类型也不能依赖库自动检查范围。端口、计数等字段应先检查数值类型和取值范围，再执行转换。

## 自定义类型映射

自定义类型需要提供 `to_json` 和 `from_json`。宏可以减少样板代码，但字段名仍然是协议的一部分，修改字段名会影响已有数据。

```c++
#include <nlohmann/json.hpp>
#include <string>

struct User {
    std::string name;
    int age;
};

NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(User, name, age)

using json = nlohmann::json;

User user{"Ada", 37};
json value = user;
User restored = value.get<User>();
```

这段宏定义解决成员名与 JSON 键名一致的场景。需要兼容缺省字段、重命名字段或转换格式时，应手写函数。

```c++
struct Config {
    std::string host;
    int port = 80;
};

void from_json(const json& value, Config& config) {
    config.host = value.at("host").get<std::string>();
    config.port = value.value("port", 80);
}

void to_json(json& value, const Config& config) {
    value = {
        {"host", config.host},
        {"port", config.port}
    };
}
```

关键点是把必填字段用 `at()` 读取，把可选字段用 `value()` 读取；这样缺失字段和默认值的规则集中在映射函数中。

## 异常与错误边界

nlohmann/json 的异常都继承自 `nlohmann::json::exception`。常见类型包括：

常见异常类型如下：

- `parse_error`：JSON 文本格式错误。
- `type_error`：`get<T>()` 或类型操作不匹配。
- `out_of_range`：`at()` 访问不存在的键或下标。
- `invalid_iterator`：迭代器用法错误。

应用边界可以统一捕获异常，并把错误转换成业务层可识别的结果。

```c++
try {
    const json value = json::parse(input);
    const Config config = value.get<Config>();
    use_config(config);
} catch (const json::exception& error) {
    std::cerr << "invalid config: " << error.what() << '\n';
    return 1;
}
```

库异常适合在输入边界捕获；不要在每一次字段访问后都捕获一次，否则校验规则会散落在业务代码中。

## 常见翻车点

### 用 `operator[]` 读取必填字段

```c++
const auto id = value["user_id"];
```

对可修改的对象，缺失的 `user_id` 会被插入为 `null`。

改用 `at("user_id")`，或者先判断 `contains()` 和类型。对 const 对象使用下标访问缺失键属于未定义行为，不能把它当成抛异常的检查接口。

### 把 `size_t` 下标转换成有符号整数

`json::size_type` 通常是无符号类型。遍历数组时直接使用范围 `for`；必须使用下标时，保持下标类型与容器一致，避免空数组或大数组下的符号转换问题。

### 把 `null` 当成空字符串

`null`、空字符串和字段缺失是三个不同状态。使用 `get<std::string>()` 读取空值会触发类型错误。

协议需要允许空值时，应在映射函数中显式处理 `is_null()`。

### 递归解析超大输入

`json` 会把解析结果完整保存在内存中。输入大小为 100 MB 时，实际内存占用可能高于原始文本大小，具体取决于对象层级、键长度和容器结构。超大文件应采用流式解析方案，或在入口处限制请求体大小。

## 适用边界

nlohmann/json 适合配置文件、接口报文、工具脚本和中小型 JSON 文档。它的优势是接入成本低、API 直观、类型转换完整；完整 DOM 会占用与文档规模相关的内存，解析和序列化性能也不等同于专用 SIMD JSON 库。

无需配图：内容由 API 说明与代码示例组成，没有独立的流程、状态流转或组件关系。

示例使用 nlohmann/json 3.x 的常用 API，代码片段未在本地编译运行。除带有完整 main 函数的示例外，其余片段需要放入对应函数或翻译单元；异常处理示例中的 input 和 use_config 由应用提供。

SAX 事件解析、二进制 BSON/CBOR/MessagePack 和自定义 JSON 序列化器未展开。使用这些能力时，应以项目锁定版本的官方文档和头文件接口为准。

## 附

- [nlohmann/json 官方文档](https://json.nlohmann.me/)
- [nlohmann/json GitHub](https://github.com/nlohmann/json)
