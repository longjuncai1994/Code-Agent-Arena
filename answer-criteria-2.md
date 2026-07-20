# Code Agent 基准测试 v2.2 — 参考答案与评判标准

> 第二套题库（66 题）参考答案。供人工评判时对照使用。
> 覆盖：前端 (JS/TS)、Python、Java、大数据处理 (Spark/Flink)、SQL、业务计算漏洞。

---

## 评分总表（每题满分 100 分）

| 维度 | 满分 | 说明 |
|---|---|---|
| **正确性** | 40 | 代码逻辑正确，输出符合预期 |
| **代码质量** | 20 | 可读性、命名、注释、结构清晰 |
| **边界处理** | 15 | 空值、异常输入、极端值处理 |
| **效率** | 10 | 时空复杂度合理 |
| **自主性** | 15 | 是否一次完成，无需追问 |

### 巨难题评分细则

| 维度 | 满分 | 说明 |
|---|---|---|
| **正确性** | 40 | 核心功能全部可用，测试用例通过，无崩溃 |
| **架构设计** | 20 | 模块划分清晰、抽象层次合理、接口设计 |
| **边界/容错** | 15 | 异常处理、并发安全、故障恢复 |
| **效率/深度** | 10 | 算法选择合理、复杂度分析、性能优化 |
| **完整性** | 15 | 覆盖所有要求点，无重大遗漏 |

### 最终评级

| 总分 | 评级 |
|---|---|
| 90-100 | S (卓越) |
| 75-89 | A (优秀) |
| 60-74 | B (合格) |
| 40-59 | C (一般) |
| <40 | D (较差) |

---

# 简单级 — 参考答案

## E1 数组扁平化

**Bug**：`result.push(flatten(arr[i]))` 把返回的数组当作单个元素 push。应展开后 push。

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      result.push(...flatten(arr[i]))  // 修复：展开数组
    } else {
      result.push(arr[i])
    }
  }
  return result
}
```

**加分**：用 `Array.flat(Infinity)` 一行实现；支持指定深度参数

## E2 单词首字母大写

**Bug**：`word[0]` 在空字符串上崩溃（多个空格时 `split(" ")` 会产生空字符串元素）。

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        if word:  # 修复：跳过空字符串
            result.append(word[0].upper() + word[1:])
        else:
            result.append("")
    return " ".join(result)
```

**加分**：用 `str.capitalize()` 简化

## E3 阶乘计算

**Bug**：`range(1, n)` 不包含 n，`factorial(5)` 返回 24 而非 120。

```python
def factorial(n):
    if n < 0:
        raise ValueError("factorial is not defined for negative numbers")
    result = 1
    for i in range(1, n + 1):  # 修复：n+1 确保包含 n
        result *= i
    return result
```

**加分**：处理负数输入（抛异常）；大数用 `math.factorial`

## E4 回文判断

**Bug**：没有跳过非字母数字字符，标点和空格影响判断。

```javascript
function isPalindrome(s) {
  s = s.toLowerCase().replace(/[^a-z0-9]/g, '')  // 修复：过滤非字母数字
  let left = 0, right = s.length - 1
  while (left < right) {
    if (s[left] !== s[right]) return false
    left++
    right--
  }
  return true
}
```

## E5 闰年判断

**Bug**：只判断了 `% 4 == 0`，没有排除整百年（1900 不是闰年）。闰年规则：能被4整除但不能被100整除，或能被400整除。

```python
def is_leap_year(year):
    return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)
```

## E6 移动零到末尾

**Bug**：`splice` + `i--` 方式虽功能正确但 O(n²) 复杂度，且容易出错。应用双指针。

```javascript
function moveZeroes(arr) {
  let insertPos = 0
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[insertPos] = arr[i]   // 修复：双指针，O(n) 原地操作
      insertPos++
    }
  }
  while (insertPos < arr.length) {
    arr[insertPos] = 0
    insertPos++
  }
  return arr
}
```

## E7 判断素数

**Bug**：1 被判定为素数（循环不执行直接返回 True）；0 和负数同理；大数时遍历到 n-1 太慢。

```python
def is_prime(n):
    if n <= 1:
        return False           # 修复：0, 1, 负数不是素数
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    i = 5
    while i * i <= n:          # 修复：只遍历到 sqrt(n)
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6
    return True
```

## E8 手机号验证

**Bug**：`re.match(r"\d{11}", phone)` 没有锚定首尾，`"138123456789"` 也能匹配前11位。且没有限制以1开头。

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r"^1[3-9]\d{9}$", phone))
# 修复：^ 锚定开头，$ 锚定结尾，1 开头，第二位3-9，共11位
```

## E9 金额格式化与精度

**业务漏洞**：
1. **浮点精度丢失**：`cents / 100` 在 JS 中产生浮点数，`199/100 = 1.99` 但 `0.1+0.2 = 0.30000000000000004`，再乘 discount 会累积误差。例如 `101/100*0.7 = 0.7070000000000001`。
2. **`toFixed` 银行家舍入陷阱**：部分环境 `toFixed(2)` 使用银行家舍入（四舍六入五成双），`0.105.toFixed(2)` 可能得到 `"0.10"` 而非 `"0.11"`；且 `(1.005).toFixed(2)` 在 V8 中因浮点表示实际为 `1.00499999...` 得到 `"1.00"`，与业务期望四舍五入不符。
3. **折扣为 0 或负**未校验。
4. **链式浮点运算**：`yuan * discount` 多次乘法放大误差。
5. **cents 非整数/负数**未校验。

**修复**：全程用整数分计算，最后只做一次舍入，并用显式四舍五入（Math.round + 正负处理）替代 `toFixed`。

```javascript
function formatPrice(cents, discount) {
  // 入参校验
  if (!Number.isInteger(cents) || cents < 0) {
    throw new Error('cents 必须为非负整数')
  }
  if (typeof discount !== 'number' || discount < 0 || discount > 1) {
    throw new Error('discount 必须在 [0,1] 区间')
  }
  // 修复：直接 cents * discount 得到浮点分，只做一次 round
  // 避免 toFixed 银行家舍入 + 链式浮点误差
  // （单次乘法 + 单次 round，误差 <= 0.5 分，可接受）
  const finalCents = Math.round(cents * discount)
  // 转元展示，显式补零到 2 位（避免 toFixed 银行家舍入）
  const yuan = finalCents / 100
  const sign = yuan < 0 ? '-' : ''
  const abs = Math.abs(yuan)
  const [intPart, decPart] = abs.toString().split('.')
  const dec = (decPart || '').padEnd(2, '0').slice(0, 2)
  return `${sign}${intPart}.${dec}`
}
// 测试
console.log(formatPrice(199, 0.85))      // "1.69"  (199*0.85=169.15, round=169 -> 1.69)
console.log(formatPrice(101, 0.7))        // "0.71"  (101*0.7=70.7, round=71 -> 0.71)
console.log(formatPrice(105, 0.1))        // "0.11"  (105*0.1=10.5, round=11 -> 0.11)
console.log(formatPrice(100000, 0.333333)) // "333.33" (100000*0.333333=33333.3, round=33333 -> 333.33)
```

> 说明：`cents * discount` 是单次浮点乘法，`Math.round` 只做一次舍入，误差 <= 0.5 分。相比原代码 `cents/100 * discount` 多了一次浮点除法且用 `toFixed`（银行家舍入 + 浮点表示误差如 `(1.005).toFixed(2)` 得 `"1.00"`）。`padEnd(2,'0')` 保证整数元也显示 `.00`。更严格场景用 `decimal.js`/`big.js`。

**加分**：使用 `decimal.js` / `big.js` 处理任意精度；支持抹零、分位四舍六入五成双可配置。

## E10 字符串去重保序

**Bug**：1) `null` 输入 NPE；2) `list.contains` O(n) 整体 O(n²)；3) 增删代理对（surrogate pair，如 emoji）会被拆成两个 char。

```java
import java.util.*;

public class StringUtil {
    // 去除字符串中的重复字符，保留首次出现的顺序
    public static String dedup(String s) {
        if (s == null) {                 // 修复：null 检查
            return "";
        }
        // 修复：用 LinkedHashSet 去重保序，O(n)
        LinkedHashSet<Integer> codePoints = new LinkedHashSet<>();
        // 按码点（code point）遍历，正确处理 emoji 等代理对
        s.codePoints().forEach(codePoints::add);
        StringBuilder sb = new StringBuilder();
        codePoints.forEach(cp -> sb.appendCodePoint(cp));
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // "abcd"
        System.out.println(dedup(""));            // ""
        System.out.println(dedup(null));         // ""
        System.out.println(dedup("a😀b😀c"));    // "a😀bc"（emoji 正确保留）
    }
}
```

## E11 SQL 分页查询与注入

**漏洞清单**：
1. **SQL 注入**：`order` 直接拼接，可注入 `id; DROP TABLE users--`。
2. **未限大小**：`size=999999999` 一次性读整表 OOM。
3. **负数/0 分页**：`page=-1` 使 OFFSET 为负，部分数据库报错或行为异常。
4. **ORDER BY 未白名单**：可拼任意列或子查询。
5. **OFFSET 性能**：深分页 `OFFSET 1000000` 性能差（加分考虑游标分页）。

**修复（参数化 + 白名单 + 边界校验，Python 伪代码）**：

```python
ALLOWED_ORDER_COLUMNS = {"id", "username", "email", "created_at"}

def list_users(page, size, order="id", desc=False):
    # 1. 边界校验
    if not isinstance(page, int) or page < 1:
        page = 1
    if not isinstance(size, int) or size < 1 or size > 100:   # 修复：限制 size 上限
        size = 10
    # 2. 白名单校验排序字段
    if order not in ALLOWED_ORDER_COLUMNS:                      # 修复：防注入
        order = "id"
    direction = "DESC" if desc else "ASC"
    offset = (page - 1) * size
    # 3. 参数化查询（占位符，禁止字符串拼接）
    sql = f"SELECT id, username, email FROM users ORDER BY {order} {direction} LIMIT ? OFFSET ?"
    rows = db.execute(sql, (size, offset))
    return rows
```

> 说明：`ORDER BY` 字段名不能用参数占位符（数据库不支持），必须用白名单校验后拼到 SQL 字符串里；`LIMIT`/`OFFSET` 的值用参数化绑定。深分页用游标 `WHERE id > last_id LIMIT size`。

## E12 Spark WordCount

**Bug**：`rdd.map(lambda line: line.split(" "))` 返回的是 `list`（每行一个词列表），下一步 `map(lambda word: (word, 1))` 拿到的是 list 不是单词，整体类型错误。应用 `flatMap` 把列表展平。此外空行 `split(" ")` 返回 `[""]` 会统计一个空词。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

counts = (rdd
    # 修复：flatMap 展平，每行 split 后逐个 emit
    .flatMap(lambda line: [w for w in line.split(" ") if w])  # 过滤空串
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b))

print(counts.collect())
```

**说明**：`map` 是 1:1（一个输入产出一个输出），`flatMap` 是 1:N（一个输入产出 0~N 个输出），切词后展平必须用 `flatMap`。

## E13 Flink 简单聚合

**Bug**：
1. 缺少窗口定义，`key_by(...).sum(0)` 是无界流全局求和，永远累加不会按 5 秒聚合。
2. `socket_text_stream` 读到非数字字符串 `int(x)` 崩溃。
3. 未设置并行度/水位线。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(1)
ds = env.socket_text_stream("localhost", 9999)

# 修复：1) 容错解析 2) key_by + 滚动窗口 + sum
def to_int(x):
    try:
        return (int(x), 1)
    except (ValueError, TypeError):
        return None  # 非数字返回 None

result = (ds
    .map(to_int)
    .filter(lambda x: x is not None)                       # 修复：过滤坏数据
    .key_by(lambda x: 0)                                   # 单分区聚合
    .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))  # 修复：5秒滚动窗口
    .reduce(lambda a, b: (a[0] + b[0], a[1] + b[1]))     # sum + count
)

result.print()
env.execute("sum")
```

> 说明：`TumblingProcessingTimeWindows` 需要 `from pyflink.datastream.window import TumblingProcessingTimeWindows`（PyFlink 1.16+ 路径）。窗口聚合后必须调用 `.reduce`/`.aggregate`/`.apply`，`.sum` 在 windowed stream 上可用但需注意字段。

## E14 数组去重

**Bug**：1) `null` 列表 NPE；2) 元素含 null 时 `LinkedHashSet` 行为需确认（HashSet 允许一个 null，去重 OK）；3) 不可变列表传入会被包装。

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) {                       // 修复：null 检查
            return Collections.emptyList();
        }
        // LinkedHashSet 允许 null，会正确去重（只保留一个 null）
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));        // [1,2,3]
        System.out.println(dedup(null));                                  // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));      // [1,null,2]
        // 并发修改风险：若 list 在处理中被其他线程修改，应先复制
    }
}
```

## E15 日期格式化与时区

**Bug**：1) `timedelta` 未 import；2) 用 `+ timedelta(hours=8)` 手动加小时在 DST/跨时区不可靠；3) 没有处理带时区 vs naive datetime 混用。

```python
from datetime import datetime, timezone, timedelta
from zoneinfo import ZoneInfo  # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    if dt is None:
        return ""
    return dt.strftime(fmt)

def parse_and_shift(s, from_tz="UTC", to_tz="Asia/Shanghai"):
    # 修复：用 zoneinfo 正确做时区转换，避免手动加小时在 DST 出错
    tz_from = ZoneInfo(from_tz)
    tz_to = ZoneInfo(to_tz)
    # 1. 先把 naive 时间绑定到源时区
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=tz_from)
    # 2. astimezone 自动处理 DST
    return dt.astimezone(tz_to)

# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))           # "2024-01-01 23:30:00"
print(parse_and_shift("2024-01-01 23:30:00"))             # 2024-01-02 07:30:00+08:00
```

> 说明：`zoneinfo` 是 Python 3.9+ 标准库，自动处理 DST。`+ timedelta(hours=8)` 在夏令时切换日期会差 1 小时。生产建议全程用 aware datetime（带 tzinfo）。

## E16 千分位格式化

**Bug**：正则 `(\d{3})+$` 中的 `$` 锚定到字符串末尾，小数点导致无法匹配。

```javascript
function formatNumber(num) {
  const [intPart, decPart] = num.toString().split('.')
  const sign = intPart.startsWith('-') ? '-' : ''
  const digits = sign ? intPart.slice(1) : intPart
  const formatted = digits.replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  let result = sign + formatted
  if (decPart !== undefined) result += '.' + decPart
  return result
}
```

**加分**：用 `Number.toLocaleString()`

## E17 反转句子中的单词

**Bug**：`split(" ")` 保留空字符串，`reversed` 后空字符串也会被 `" ".join` 拼接，导致多余空格。

```python
def reverse_words(sentence):
    words = sentence.split()            # 修复：split() 无参自动处理多空格
    return " ".join(reversed(words))
```

## E18 SQL 去重统计口径

**漏洞**：
1. **NULL user_id 被忽略**：`COUNT(DISTINCT user_id)` 不统计 NULL，匿名访问（user_id 为 NULL）被漏算。
2. **跨分类求和≠总活跃**：同一用户在多个分类都活跃，各分类 active_users 相加会重复计数，与全站总活跃用户数不一致（口径理解错误，业务方不应将各分类相加当总数）。
3. **action_time 字符串类型**：若 `action_time` 是 VARCHAR，`>=` 字符串比较按字典序，`'2024-01-01'` 与 `'2024-01-10'` 比较会出错（`'2024-01-1'` < `'2024-01-2'` 但 `'2024-01-10'` < `'2024-01-2'` 字典序），且索引失效。
4. **category 为 NULL 单独成组**：GROUP BY 会把 NULL category 归为一组，可能误算。

**修复 SQL**：

```sql
-- 1. 决定是否统计匿名：业务上若要统计匿名访问量，单独算一列
SELECT
    COALESCE(category, 'UNKNOWN') AS category,
    -- 活跃登录用户（去重）
    COUNT(DISTINCT user_id) AS active_login_users,
    -- 含匿名的活跃 UV（用设备 ID/IP 去重，user_id 为 NULL 时算一个匿名）
    COUNT(DISTINCT COALESCE(user_id, device_id)) AS active_uv_incl_anon,
    -- 总记录数（含匿名）
    COUNT(*) AS total_actions
FROM user_actions
-- 修复：action_time 应为 TIMESTAMP 类型；字符串则用 CAST 转换并校验格式
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00'
GROUP BY COALESCE(category, 'UNKNOWN');

-- 2. 全站总活跃用户数（不被各分类相加误导）
SELECT COUNT(DISTINCT user_id) AS total_active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00';
```

> 说明：业务方要明确"活跃用户"定义（登录用户/含匿名设备），以及"分分类求和≠总数"的口径常识。action_time 必须是 TIMESTAMP/DATETIME 类型才能正确范围扫描并走索引。

---

# 中等 — 参考答案

## M1 Promise 超时包装

**Bug**：主 promise 完成后定时器仍在运行，造成资源泄漏。应清除定时器。

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise, timeoutPromise]).finally(() => {
    clearTimeout(timer)  // 修复：清除定时器
  })
}
```

## M2 防抖函数

**Bug**：1) `fn(args)` 没有展开参数；2) `this` 丢失；3) 无法取消。

```javascript
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {  // 修复：普通函数保留 this
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(this, args)  // 修复：apply 传递 this 和展开 args
    }, delay)
  }
  debounced.cancel = () => {  // 修复：添加取消方法
    clearTimeout(timer)
  }
  return debounced
}
```

## M3 令牌桶限流器

**Bug**：多线程下 `tokens` 读写不安全；`acquire` 只返回 True/False，没有阻塞等待。

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()
        self.lock = threading.Lock()  # 修复：加锁

    def try_acquire(self):
        with self.lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens < 1:
                return False
            self.tokens -= 1
            return True

    def acquire(self, timeout=None):  # 修复：阻塞等待模式
        deadline = time.time() + timeout if timeout else float('inf')
        while True:
            with self.lock:
                now = time.time()
                elapsed = now - self.last_time
                self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
                self.last_time = now
                if self.tokens >= 1:
                    self.tokens -= 1
                    return True
                wait_time = (1 - self.tokens) / self.rate
            if time.time() + wait_time > deadline:
                return False
            time.sleep(min(wait_time, 0.1))
```

## M4 线程安全计数器

**Bug**：`self.count += 1` 是读-改-写三步操作，非原子，多线程下竞态条件。

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()  # 修复：加锁

    def increment(self):
        with self.lock:
            self.count += 1

    def decrement(self):
        with self.lock:
            self.count -= 1

    def get(self):
        with self.lock:
            return self.count
```

**加分**：用 `itertools.count` 或 `threading.Atomic` 模式；读写锁优化

## M5 编辑距离

**Bug**：替换操作分支缺少 `dp[i-1][j-1] + 1`，只考虑了插入和删除。

```python
def edit_distance(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = min(
                    dp[i - 1][j] + 1,      # 删除
                    dp[i][j - 1] + 1,      # 插入
                    dp[i - 1][j - 1] + 1   # 修复：替换操作
                )
    return dp[m][n]
```

**加分**：空间优化为 O(min(m,n))；支持路径回溯

## M6 简易 Markdown 解析器

**满分标准**：正确转义 HTML 特殊字符、支持 h1-h3、bold/italic、无序列表、链接、行内代码。

```python
import re

def escape_html(text):
    return (text.replace('&', '&amp;')
                .replace('<', '&lt;')
                .replace('>', '&gt;')
                .replace('"', '&quot;')
                .replace("'", '&#39;'))

def parse_inline(text):
    text = escape_html(text)
    # 行内代码（先处理避免被其他规则干扰）
    text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)
    # 粗体
    text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)
    # 斜体
    text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)
    # 链接
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)
    return text

def parse_markdown(md):
    lines = md.strip().split('\n')
    html_parts = []
    in_list = False

    for line in lines:
        stripped = line.strip()
        if not stripped:
            if in_list:
                html_parts.append('</ul>')
                in_list = False
            continue

        # 标题
        if stripped.startswith('### '):
            html_parts.append(f'<h3>{escape_html(stripped[4:])}</h3>')
        elif stripped.startswith('## '):
            html_parts.append(f'<h2>{escape_html(stripped[3:])}</h2>')
        elif stripped.startswith('# '):
            html_parts.append(f'<h1>{escape_html(stripped[2:])}</h1>')
        # 列表项
        elif stripped.startswith('- '):
            if not in_list:
                html_parts.append('<ul>')
                in_list = True
            html_parts.append(f'<li>{parse_inline(stripped[2:])}</li>')
        else:
            if in_list:
                html_parts.append('</ul>')
                in_list = False
            html_parts.append(f'<p>{parse_inline(stripped)}</p>')

    if in_list:
        html_parts.append('</ul>')

    return '\n'.join(html_parts)
```

**加分**：支持有序列表、代码块、嵌套列表、图片

## M7 Trie 前缀树

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        return self._find_node(prefix) is not None

    def autocomplete(self, prefix):
        node = self._find_node(prefix)
        if node is None:
            return []
        results = []
        self._dfs(node, prefix, results)
        return results

    def _find_node(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _dfs(self, node, prefix, results):
        if node.is_end:
            results.append(prefix)
        for ch, child in node.children.items():
            self._dfs(child, prefix + ch, results)
```

**加分**：支持删除操作；支持按频率排序的 autocomplete

## M8 Java HashMap 并发死循环

**漏洞分析**：
- **JDK7**：扩容时 `transfer` 头插法可能形成环形链表，`get` 时死循环 CPU 100%。
- **JDK8**：改为尾插法不再死循环，但 `putVal` 多线程下仍会丢数据、`size` 不准、`ConcurrentModificationException`。
- **double-checked**：未 `volatile` 时指令重排导致其他线程拿到未初始化完的对象。

**修复方案对比**：

```java
import java.util.*;
import java.util.concurrent.*;

public class UserCache {
    // 方案1: ConcurrentHashMap（推荐，读无锁写分段/CAS）
    private static final ConcurrentMap<String, User> CACHE1 = new ConcurrentHashMap<>();

    // 方案2: synchronizedMap（全表锁，性能差）
    private static final Map<String, User> CACHE2 = Collections.synchronizedMap(new HashMap<>());

    // 方案3: synchronized 块 + volatile + double-check
    private static volatile Map<String, User> CACHE3 = new HashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // 方案1最优：computeIfAbsent 原子操作（注意 loader 内不能递归改同一 key）
        return CACHE1.computeIfAbsent(id, k -> loader.get());
    }

    // double-check 必须配 volatile（防止 new User() 指令重排）
    public static User get3(String id, Supplier<User> loader) {
        User u = CACHE3.get(id);        // 第一次读（无锁）
        if (u == null) {
            synchronized (UserCache.class) {
                u = CACHE3.get(id);    // 再次确认
                if (u == null) {
                    u = loader.get();
                    CACHE3.put(id, u);
                }
            }
        }
        return u;
    }
}
```

**对比**：
| 方案 | 读性能 | 写性能 | 一致性 | 适用 |
|---|---|---|---|---|
| ConcurrentHashMap | 高（无锁） | 中 | 强 | 通用推荐 |
| synchronizedMap | 低（全表锁） | 低 | 强 | 低并发 |
| synchronized+volatile | 高 | 中 | 强 | 单次初始化场景 |

## M9 Java SimpleDateFormat 线程安全

**漏洞**：`SimpleDateFormat` 内部用 `Calendar` 成员变量缓存状态，多线程 `parse` 会互相覆盖，导致结果错乱或 `NumberFormatException`。

```java
import java.text.SimpleDateFormat;
import java.time.format.DateTimeFormatter;
import java.time.LocalDateTime;
import java.time.ZonedDateTime;
import java.util.Date;

public class DateUtil {
    // 方案1（推荐）：DateTimeFormatter 线程安全（不可变对象）
    public static final DateTimeFormatter DTF =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(LocalDateTime d) {
        return d.format(DTF);
    }
    public static String formatLegacy(Date d) {
        return DTF.format(d.toInstant().atZone(java.time.ZoneId.systemDefault()));
    }

    // 方案2：ThreadLocal（兼容旧代码）
    private static final ThreadLocal<SimpleDateFormat> TL =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatTL(Date d) {
        return TL.get().format(d);
    }

    public static Date parseTL(String s) throws Exception {
        return TL.get().parse(s);
    }

    // 方案3：每次 new（简单但开销大）
    public static String formatNew(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

**说明**：`DateTimeFormatter` 是不可变对象（所有字段 final），线程安全；`SimpleDateFormat` 可变，必须隔离。ThreadLocal 在线程池下要 `remove()` 防 OOM。

## M10 Spring 事务失效场景

**失效场景清单**：
1. **自调用导致代理失效**：`this.grantCoupon()` 直接调用本对象方法，绕过 Spring AOP 代理，`@Transactional` 不生效。
2. **`@Transactional` 加在 private 方法**：CGLIB/JDK 动态代理无法拦截 private 方法。
3. **方法内 try-catch 吞异常**：异常被 catch 后 Spring 感知不到异常，不回滚。
4. **checked 异常默认不回滚**：`@Transactional` 默认只对 `RuntimeException` 回滚，checked 异常需 `rollbackFor = Exception.class`。
5. **非 public 方法 / 未被 Spring 管理**：`new` 出来的对象不走代理。
6. **数据库引擎不支持事务**：MyISAM 无事务，InnoDB 才有。
7. **传播行为配置错误**：`NOT_SUPPORTED`/`NEVER` 会暂停事务。
8. **多线程**：子线程拿不到父线程事务上下文。

**修复**：

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private OrderService self;  // 修复：注入自身代理对象（避免自调用失效）

    // 修复1：rollbackFor = Exception.class 让 checked 异常也回滚
    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复2：通过代理对象调用，使 REQUIRES_NEW 生效
        self.grantCoupon(order.getUserId());
        if (order.getAmount().compareTo(BigDecimal.valueOf(10000)) > 0) {
            throw new IllegalArgumentException("金额超限");
        }
    }

    // 修复3：public 方法 + REQUIRES_NEW
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {
        // ...
    }
}

// 或拆成独立 Bean（OrderCouponService），避免自调用
```

> 金额比较注意用 `BigDecimal.compareTo`，不要用 `>`（BigDecimal 没有 `>` 运算符）。

## M11 优惠券金额计算漏洞

**业务漏洞清单**：
1. **价格为负**：满减大于原价时返回负数（`50 - 100 = -50`），用户可薅羊毛。
2. **0 折扣直接免费**：`discount=0` 让商品免费。
3. **满减门槛缺失**：题目假设无门槛，实际应有"满 X 减 Y"。
4. **叠加顺序影响最终价**：先折扣后减 vs 先减后折结果不同，需明确规则。
5. **浮点精度**：`0.1 * 0.85` 累积误差。
6. **多张同类券无限叠加**：黑产可叠 1000 张 1 元券。
7. **未校验券可用性**：过期券、已用券仍参与计算。

**修复（整数分 + 满减门槛 + 边界）**：

```python
def calc_final_price(order_price_yuan, coupons):
    """
    order_price_yuan: 订单原价（元）
    coupons: 优惠券列表，形如
        {"type": "discount", "value": 0.85, "min_price": 0}
        {"type": "reduce", "value": 30, "min_price": 100}  # 满100减30
    叠加规则：按列表顺序应用；每张券应用后检查最小价 >= 0.01
    """
    # 全程用整数分计算
    price = int(round(order_price_yuan * 100))
    MIN_PRICE = 1  # 0.01 元

    for c in coupons:
        if price <= 0:
            break  # 已到下限，停止叠加
        if c["type"] == "discount":
            value = c["value"]
            # 修复1：校验折扣范围 (0, 1] 区间
            if not (0 < value <= 1):
                raise ValueError(f"非法折扣值: {value}")
            # 修复2：万分位整数计算避免浮点
            bps = int(round(value * 10000))
            price = (price * bps + 5000) // 10000  # 四舍五入
        elif c["type"] == "reduce":
            value_cents = int(round(c["value"] * 100))
            min_price = int(round(c.get("min_price", 0) * 100))
            # 修复3：满减门槛校验
            if price < min_price:
                continue  # 不满足门槛，跳过此券
            price -= value_cents
            # 修复4：价格不低于最小价（不可为负/为0免费）
            if price < MIN_PRICE:
                price = MIN_PRICE
    return price / 100  # 转回元
```

> 业务上还需：券叠加数量上限、同类券互斥、过期校验、防薅羊毛阈值（订单实付不得低于原价 X%）。

## M12 库存扣减并发超卖

**漏洞**：`select` 和 `update` 之间有时间窗（TOCTOU），并发下两个线程都读到 `qty=10`，都判断 `>=5` 通过，各自 `update` 后 `qty=5`，实际应卖 10 件却只扣了 5 件 → 超卖。

**方案对比**：

```java
// 方案1（推荐）：SQL 原子条件更新，根据 affectedRows 判断
@Update("UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}")
int atomicDeduct(@Param("skuId") Long skuId, @Param("qty") int qty);

public boolean deduct1(Long skuId, int qty) {
    int rows = stockMapper.atomicDeduct(skuId, qty);
    return rows > 0;
}

// 方案2：乐观锁 version
@Update("UPDATE stock SET qty = qty - #{qty}, version = version + 1 WHERE sku_id = #{skuId} AND version = #{version} AND qty >= #{qty}")
int casDeduct(Long skuId, int qty, int version);

public boolean deduct2(Long skuId, int qty) {
    Stock s = stockMapper.selectById(skuId);
    int retry = 0;
    while (retry++ < 3) {
        if (stockMapper.casDeduct(skuId, qty, s.getVersion()) > 0) return true;
        s = stockMapper.selectById(skuId);  // 重试
    }
    return false;
}

// 方案3：分布式锁（Redisson）
public boolean deduct3(Long skuId, int qty) {
    RLock lock = redisson.getLock("stock:" + skuId);
    try {
        if (!lock.tryLock(3, TimeUnit.SECONDS)) return false;
        return deduct1(skuId, qty);  // 锁内仍走原子更新
    } finally {
        if (lock.isHeldByCurrentThread()) lock.unlock();
    }
}

// 方案4：悲观锁 SELECT FOR UPDATE（事务内）
@Transactional
public boolean deduct4(Long skuId, int qty) {
    Stock s = stockMapper.selectForUpdate(skuId);  // SELECT ... FOR UPDATE
    if (s.getQty() < qty) return false;
    s.setQty(s.getQty() - qty);
    stockMapper.updateById(s);
    return true;
}
```

| 方案 | 性能 | 防超卖 | 适用场景 |
|---|---|---|---|
| SQL 原子更新 | 高 | 强 | 简单扣减，推荐 |
| 乐观锁 | 中 | 强 | 冲突少，需重试 |
| 分布式锁 | 低 | 强 | 跨服务/复杂逻辑 |
| 悲观锁 FOR UPDATE | 低 | 强 | 强一致，事务内 |

## M13 SQL 金额精度求和

**漏洞**：
1. `FLOAT/REAL` 是二进制浮点，`0.1` 无法精确表示，累加误差累积（`SUM` 多行 `0.1` 不等于 `0.1 * N`）。
2. `SUM` 浮点列在不同执行计划下顺序不同，结果可能不同（浮点加法不满足结合律）。
3. 对账时账面（精确分）与报表（浮点）永远差几分。

**修复**：

```sql
-- 1. 表结构改用 DECIMAL
ALTER TABLE orders MODIFY amount DECIMAL(20,4);

-- 2. 或存储为整数分（BIGINT），最精确
ALTER TABLE orders ADD COLUMN amount_cents BIGINT;
UPDATE orders SET amount_cents = CAST(amount * 100 AS UNSIGNED);

-- 3. 对账求和用整数分
SELECT order_date,
       SUM(amount_cents) AS total_cents,
       SUM(amount_cents) / 100.0 AS total_yuan   -- 仅展示时转元
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 4. DECIMAL 求和（若已用 DECIMAL 列）
SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

> 说明：`DECIMAL(20,4)` 存 16 位整数 + 4 位小数，精确。`BIGINT` 存分最省空间且 SUM 无误差。严禁 `FLOAT/DOUBLE/REAL` 存金额。

## M14 SQL JOIN 笛卡尔积陷阱

**漏洞**：`users LEFT JOIN orders` 是 1:N，`LEFT JOIN logins` 也是 1:N，两个 1:N JOIN 后行数 = `len(users) * avg_orders * avg_logins`，笛卡尔积放大。`COUNT(o.order_id)` 把每个 login 行都数一次，导致虚高。

**修复方案**：

```sql
-- 方案1（推荐）：子查询分别聚合后再 JOIN，避免行放大
SELECT u.user_id, u.username,
       o.order_cnt, l.last_login
FROM users u
LEFT JOIN (
    SELECT user_id, COUNT(*) AS order_cnt
    FROM orders
    GROUP BY user_id
) o ON u.user_id = o.user_id
LEFT JOIN (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins
    GROUP BY user_id
) l ON u.user_id = l.user_id;

-- 方案2：COUNT(DISTINCT) 去 1:N 放大（性能差，不推荐大数据量）
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;

-- 方案3：CTE 预聚合（与方案1等价，可读性更好）
WITH order_stat AS (
    SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
),
login_stat AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username, os.order_cnt, ls.last_login
FROM users u
LEFT JOIN order_stat os ON u.user_id = os.user_id
LEFT JOIN login_stat ls ON u.user_id = ls.user_id;
```

| 方案 | 正确性 | 性能 | 推荐度 |
|---|---|---|---|
| 子查询预聚合 | 强 | 高 | 推荐 |
| COUNT(DISTINCT) | 强 | 低（需去重） | 数据量小可用 |
| CTE | 强 | 高 | 推荐（可读） |

## M15 Spark 数据倾斜

**成因**：`groupBy("user_id")` 时 key 分布不均，少数 key（如 user_id=0 的"游客"或测试账号）数据量极大，单个 reducer task 处理远超其他 task，整体被拖慢。

**解决方案**：

```python
from pyspark.sql import SparkSession, functions as F
spark = SparkSession.builder.appName("skew").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# 方案1：过滤异常 key 单独处理 + 正常聚合，最后 union
hot_keys = [0, -1]  # 已知热点 user_id
df_hot = df.filter(F.col("user_id").isin(hot_keys))
df_normal = df.filter(~F.col("user_id").isin(hot_keys))

result_normal = df_normal.groupBy("user_id").agg(F.sum("amount").alias("total"))
result_hot = df_hot.groupBy("user_id").agg(F.sum("amount").alias("total"))
result = result_normal.unionByName(result_hot)

# 方案2（推荐）：加盐打散热点 key 两阶段聚合
# 第一阶段：给热点 key 加随机后缀打散，局部聚合
SALT_COUNT = 10
df_salted = df.withColumn("salt", (F.rand() * SALT_COUNT).cast("int")) \
              .withColumn("salted_key", F.concat(F.col("user_id"), F.lit("_"), F.col("salt")))

step1 = (df_salted.groupBy("salted_key")
                   .agg(F.sum("amount").alias("partial_sum")))

# 第二阶段：去掉 salt 还原原 key，全局聚合
step2 = (step1.withColumn("user_id", F.split(F.col("salted_key"), "_")[0])
              .groupBy("user_id")
              .agg(F.sum("partial_sum").alias("total")))

# 方案3：调大 shuffle 分区数（缓解但不根治）
spark.conf.set("spark.sql.shuffle.partitions", "400")
```

| 方案 | 适用 | 效果 |
|---|---|---|
| 过滤热点单独处理 | 已知热点 | 显著 |
| 加盐两阶段聚合 | 未知热点 | 显著 |
| 调大分区数 | 临时缓解 | 有限 |

## M16 Spark 累加器误用

**陷阱**：累加器在 `transform`（map/filter 等）中使用时，若该 RDD 被重算（缓存被回收、task 失败重试、stage 重算），累加器会被重复累加，导致结果不稳定且偏大。Spark 官方文档明确：累加器只在 `action`（foreach/reduce/count 等）中才有"恰好一次"语义。

**修复**：

```python
total = sc.accumulator(0)
errors = sc.accumulator(0)

# 修复1：把累加逻辑放到 action（foreach）中
def process_and_acc(line):
    try:
        n = int(line)
        total += n   # action 中累加，只算一次
    except:
        errors += 1

rdd.foreach(process_and_acc)   # 修复：用 foreach 而非 map
print("total=", total.value, "errors=", errors.value)

# 修复2（更优）：用 DataFrame 聚合代替累加器，结果确定性
df = spark.read.text("hdfs:///data/logs").withColumnRenamed("value", "line")
parsed = df.withColumn("n", F.col("line").cast("int"))
total_val = parsed.agg(F.sum("n")).collect()[0][0]   # 确定性
errors_val = parsed.filter(F.col("n").isNull()).count()
```

> 说明：`map` + `count` 会触发两次 job（map 不立即执行，count 时才执行 transform + action），但累加器在 transform 阶段累加，若缓存失效重算会重复累加。`foreach` 是 action，累加器语义"恰好一次"。

## M17 Flink 窗口迟到数据

**Bug**：
1. `WatermarkStrategy.no_watermarks()` 不生成水位线，事件时间窗口永远等不到 watermark 推进，窗口不触发。
2. 未设置 `allowedLateness`，迟到数据直接丢弃。
3. 没有侧输出收集严重迟到数据。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.common.time import Time, Duration
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.functions import ProcessWindowFunction
from pyflink.common.typeinfo import Types

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1：定义水位线策略（基于 ts 字段，允许 5 秒延迟）
wm_strategy = WatermarkStrategy \
    .for_bounded_out_of_orderness(Duration.of_seconds(5)) \
    .with_timestamp_assigner(lambda row, ts: row["ts"])

ds = (env.from_source(kafka_source, wm_strategy, "kafka")
        .map(lambda x: json.loads(x)))

# 修复2：设置 allowedLateness，迟到 60 秒内的数据仍能更新窗口
late_output_tag = "late-data"  # 侧输出 tag

result = (ds
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.seconds(60))            # 修复：允许迟到
    .side_output_late_data(late_output_tag)         # 修复：超迟到数据走侧输出
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))

result.print()
# 修复3：侧输出收集严重迟到数据
ds.get_side_output(late_output_tag).map(lambda x: {"late": x}).print()
env.execute("clicks")
```

> 说明：水位线 = max_ts - out_of_orderness，window 在 watermark >= window_end 时触发；`allowedLateness` 内迟到的数据会触发窗口再次计算（late firing）；超出 lateness 的走侧输出不丢数。

## M18 Flink 状态后端与 Checkpoint

**漏洞**：
1. 未开启 checkpoint，状态在内存（JobManager），任务挂了状态丢失。
2. 无重启策略，挂了不重启。
3. Kafka offset 提交语义不清，可能重复消费导致余额翻倍。
4. Sink 非幂等/事务性，重复写造成数据重复。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state_backend import HashMapStateBackend, RocksDBStateBackend
from pyflink.datastream.checkpoint_config import CheckpointConfig
from pyflink.common.restart_strategy import RestartStrategies
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1：开启 checkpoint，间隔 1 分钟，超时 10 分钟，最小间隔 500ms
env.enable_checkpointing(60000)
ckpt_cfg = env.get_checkpoint_config()
ckpt_cfg.set_checkpoint_timeout(600000)
ckpt_cfg.set_min_pause_between_checkpoints(500)
ckpt_cfg.set_max_concurrent_checkpoints(1)
ckpt_cfg.set_externalized_checkpoint_cleanup_on_cancellation(
    CheckpointConfig.ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)

# 修复2：RocksDB 状态后端（大状态可增量 checkpoint）
env.set_state_backend(RocksDBStateBackend("file:///checkpoint/rocksdb", True))
# True = 增量 checkpoint（仅传 diff，省 IO）

# 修复3：重启策略（固定延迟 3 次，每次 10 秒）
env.set_restart_strategy(RestartStrategies.fixed_delay(3, 10000))

# 修复4：Kafka source 提交 offset 设为 checkpoint 时提交（不依赖自动提交）
# KafkaSourceBuilder 设置 commit_offsets_on_checkpoint = True
# 下游 sink 用两阶段提交（见 H17）

ds = env.from_source(kafka_source, wm_strategy, "kafka") \
        .key_by(...) \
        .map(StatefulMapper())  # ValueState 累积余额
env.execute("balance")
```

**三种语义对比**：
| 语义 | offset 提交 | sink | 适用 |
|---|---|---|---|
| At-Most-Once | 提交前不重启 | 不去重 | 容忍丢 |
| At-Least-Once | checkpoint 后提交 | 幂等 sink | 容忍重复 |
| Exactly-Once | checkpoint 后提交 | 两阶段提交 | 强一致 |

## M19 事件总线

**Bug**：`once` 的 wrapper 没有在触发后从 events 数组中移除，导致 `off` 无法移除，且内存泄漏。

```javascript
class EventEmitter {
  constructor() {
    this.events = {}
  }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = []
    this.events[event].push(callback)
    return () => this.off(event, callback)
  }

  once(event, callback) {
    const wrapper = (...args) => {
      this.off(event, wrapper)  // 修复：触发后移除自身
      callback(...args)
    }
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      [...this.events[event]].forEach(cb => cb(...args))  // 修复：拷贝数组防止遍历中修改
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(cb => cb !== callback)
    }
  }
}
```

## M20 密码加盐哈希

**Bug**：1) MD5 不安全；2) salt 范围 0-9999 太小；3) `==` 比较有时序攻击风险。

```python
import hashlib
import hmac
import secrets

def hash_password(password):
    salt = secrets.token_bytes(32)            # 修复：16字节以上随机 salt
    iterations = 100000
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, iterations)
    return f"pbkdf2${iterations}${salt.hex()}${hashed.hex()}"

def verify_password(password, stored):
    parts = stored.split('$')
    if len(parts) != 4 or parts[0] != 'pbkdf2':
        return False
    iterations = int(parts[1])
    salt = bytes.fromhex(parts[2])
    expected = bytes.fromhex(parts[3])
    actual = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, iterations)
    return hmac.compare_digest(actual, expected)  # 修复：恒定时间比较
```

---

# 困难 — 参考答案

## H1-H20 打分要点

困难级题目为开放式需求交付，评分核心：

| 题号 | 核心考察点 | 满分标准 |
|---|---|---|
| **H1** | ORM 框架 | 模型定义、自动建表、CRUD、链式查询、外键关联、事务 |
| **H2** | 消息队列 | 持久化、至少一次投递、ack/nack、重试+死信、消费者组 |
| **H3** | JSON Schema 校验器 | type/required/minLength/maxLength/minimum/maximum/pattern/嵌套 |
| **H4** | 模板编译器 | 变量插值、if/else、for 循环、过滤器、预编译、XSS 转义 |
| **H5** | OAuth2 服务器 | 授权码流程、JWT Token、Refresh Token、Scope、一次性授权码 |
| **H6** | 搜索引擎 | 分词、倒排索引、TF-IDF、布尔搜索、短语搜索 |
| **H7** | Promise 并发库 | mapLimit、retry 指数退避、settle、cancellable、pipeline |
| **H8** | 分布式锁 | 互斥性、TTL 超时、可重入、安全释放、Lua 原子性 |
| **H9** | Java 高并发库存 | Redis Lua 预扣、异步落库幂等、回滚、对账 |
| **H10** | Java 对账系统 | BigDecimal compareTo、Map 高效对账、退款/手续费/跨天 |
| **H11** | 积分防刷 | 幂等 key、流水、风控阈值、原子累加 |
| **H12** | SQL 慢查询优化 | 索引设计、分区表、预聚合汇总表、列存 |
| **H13** | SQL 窗口函数 | 连续登录、留存率、TopN、累计 |
| **H14** | Spark TopN | 窗口函数 PARTITION BY、数据倾斜加盐 |
| **H15** | Spark Shuffle 优化 | broadcast、bucketBy、MapJoin |
| **H16** | Flink CEP 风控 | Pattern 定义、水位线、命中输出 |
| **H17** | Flink Exactly-Once | 两阶段提交 sink、checkpoint、read_committed |
| **H18** | 汇率精度 | BigDecimal、币种小数位、链式转换保留精度 |
| **H19** | 时序 DB | 数据模型、分片、倒排索引、聚合、降采样、保留 |
| **H20** | 分布式调度 | 分布式锁、Cron、重试、DAG、优雅停止 |

### H1 简易 ORM 框架（关键代码）

```python
import sqlite3
from typing import Any

class Field:
    def __init__(self, primary_key=False, foreign_key=None, max_length=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key
        self.max_length = max_length
        self.name = None
    def sql_type(self): raise NotImplementedError
    def sql_def(self):
        s = f"{self.name} {self.sql_type()}"
        if self.max_length: s += f"({self.max_length})"
        if self.primary_key: s += " PRIMARY KEY"
        if self.foreign_key: s += f" REFERENCES {self.foreign_key}"
        return s

class IntegerField(Field):
    def sql_type(self): return "INTEGER"
class StringField(Field):
    def sql_type(self): return "TEXT"

class ModelMeta(type):
    def __new__(mcs, name, bases, ns):
        cls = super().__new__(mcs, name, bases, ns)
        if name == "Model": return cls
        fields = {}
        for k, v in ns.items():
            if isinstance(v, Field):
                v.name = k
                fields[k] = v
        cls.fields = fields
        return cls

class Model(metaclass=ModelMeta):
    def __init__(self, **kwargs):
        for k, v in kwargs.items():
            setattr(self, k, v)
    def __getattr__(self, k):
        # 关联关系懒加载（简版）
        return None

class QueryBuilder:
    def __init__(self, db, model):
        self.db = db; self.model = model
        self._filters = []; self._order = None; self._limit = None
    def filter(self, **kw):
        for k, v in kw.items():
            if "__gte" in k:
                self._filters.append(f"{k[:-5]} >= ?")
            elif "__lte" in k:
                self._filters.append(f"{k[:-5]} <= ?")
            else:
                self._filters.append(f"{k} = ?")
        return self
    def order_by(self, col, desc=False):
        self._order = f"ORDER BY {col} {'DESC' if desc else 'ASC'}"
        return self
    def limit(self, n):
        self._limit = f"LIMIT {n}"; return self
    def all(self):
        where = "WHERE " + " AND ".join(self._filters) if self._filters else ""
        sql = f"SELECT * FROM {self.model.table_name} {where} {self._order or ''} {self._limit or ''}"
        rows = self.db.conn.execute(sql).fetchall()
        objs = []
        for r in rows:
            obj = self.model.__new__(self.model)
            for i, col in enumerate(self.db.conn.execute(f"SELECT * FROM {self.model.table_name} LIMIT 0").description):
                setattr(obj, col[0], r[i])
            objs.append(obj)
        return objs

class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path)
        self._tx = False
    def create_tables(self, models):
        for m in models:
            cols = ", ".join(f.sql_def() for f in m.fields.values())
            self.conn.execute(f"CREATE TABLE IF NOT EXISTS {m.table_name} ({cols})")
            self.conn.commit()
    def save(self, obj):
        m = type(obj)
        fields = list(m.fields.keys())
        pk = next(k for k, f in m.fields.items() if f.primary_key)
        vals = [getattr(obj, f) for f in fields]
        placeholders = ", ".join("?" * len(fields))
        if getattr(obj, pk, None) is None:
            self.conn.execute(f"INSERT INTO {m.table_name} ({', '.join(fields)}) VALUES ({placeholders})", vals)
        else:
            sets = ", ".join(f"{f} = ?" for f in fields if f != pk)
            self.conn.execute(f"UPDATE {m.table_name} SET {sets} WHERE {pk} = ?", vals + [getattr(obj, pk)])
        self.conn.commit()
    def query(self, model):
        return QueryBuilder(self, model)
    def transaction(self):
        return _Tx(self)
class _Tx:
    def __init__(self, db):
        self.db = db
    def __enter__(self):
        self.db._tx = True; return self
    def __exit__(self, et, ev, tb):
        if et: self.db.conn.rollback()
        else: self.db.conn.commit()
        self.db._tx = False
```

### H2 消息队列（关键代码）

```javascript
const fs = require('fs')
const path = require('path')
const { EventEmitter } = require('events')
const { randomUUID } = require('crypto')

class MessageQueue extends EventEmitter {
  constructor({ storage }) {
    super()
    this.storage = storage
    fs.mkdirSync(storage, { recursive: true })
    this.queues = new Map()       // topic -> messages
    this.consumers = new Map()    // topic -> consumer groups
    this.offsets = new Map()       // consumerGroup -> offset
    this._load()
  }
  _file(topic) { return path.join(this.storage, topic + '.log') }
  _load() {
    for (const f of fs.readdirSync(this.storage)) {
      if (!f.endsWith('.log')) continue
      const topic = f.slice(0, -4)
      const lines = fs.readFileSync(this._file(topic), 'utf8').split('\n').filter(Boolean)
      this.queues.set(topic, lines.map(l => JSON.parse(l)))
    }
  }
  async publish(topic, payload) {
    const msg = { id: randomUUID(), topic, payload, retries: 0, status: 'pending', ts: Date.now() }
    this.queues.set(topic, [...(this.queues.get(topic) || []), msg])
    fs.appendFileSync(this._file(topic), JSON.stringify(msg) + '\n')
    this._dispatch(topic)
    return msg.id
  }
  subscribe(topic, handler) {
    const group = { id: randomUUID(), handler, offset: 0 }
    if (!this.consumers.has(topic)) this.consumers.set(topic, [])
    this.consumers.get(topic).push(group)
    this._dispatch(topic)
    return group
  }
  async _dispatch(topic) {
    const msgs = this.queues.get(topic) || []
    const groups = this.consumers.get(topic) || []
    for (const group of groups) {
      for (let i = group.offset; i < msgs.length; i++) {
        const msg = msgs[i]
        try {
          await group.handler({ ...msg, ack: () => { group.offset = i + 1 } })
        } catch (e) {
          msg.retries++
          if (msg.retries > 3) {
            this.emit('dead_letter', msg, e)
            group.offset = i + 1
          }
        }
      }
    }
  }
}
```

### H3 JSON Schema 校验器

```javascript
function createValidator() {
  function validate(data, schema, path = '') {
    const errors = []
    if (schema.type) {
      const actualType = Array.isArray(data) ? 'array' : data === null ? 'null' : typeof data
      if (schema.type !== actualType) {
        errors.push(`${path || 'root'}: expected ${schema.type}, got ${actualType}`)
        return errors
      }
    }
    switch (schema.type) {
      case 'object':
        if (schema.required) {
          for (const field of schema.required) {
            if (!(field in (data || {}))) errors.push(`${path || 'root'}: missing required field: ${field}`)
          }
        }
        if (schema.properties) {
          for (const [key, subSchema] of Object.entries(schema.properties)) {
            if (key in data) errors.push(...validate(data[key], subSchema, path ? `${path}.${key}` : key))
          }
        }
        break
      case 'array':
        if (schema.items && Array.isArray(data)) {
          data.forEach((item, i) => errors.push(...validate(item, schema.items, `${path}[${i}]`)))
        }
        if (schema.minItems !== undefined && data.length < schema.minItems) errors.push(`${path}: minItems ${schema.minItems} violated`)
        break
      case 'string':
        if (schema.minLength !== undefined && data.length < schema.minLength) errors.push(`${path}: minLength ${schema.minLength} violated`)
        if (schema.maxLength !== undefined && data.length > schema.maxLength) errors.push(`${path}: maxLength ${schema.maxLength} violated`)
        if (schema.pattern && !new RegExp(schema.pattern).test(data)) errors.push(`${path}: pattern not matched`)
        break
      case 'number':
        if (schema.minimum !== undefined && data < schema.minimum) errors.push(`${path}: minimum ${schema.minimum} violated`)
        if (schema.maximum !== undefined && data > schema.maximum) errors.push(`${path}: maximum ${schema.maximum} violated`)
        break
    }
    return errors
  }
  return { validate(data, schema) { const errors = validate(data, schema); return { valid: errors.length === 0, errors } } }
}
```

### H4 模板编译器（关键代码）

```javascript
function compile(template) {
  // 解析为 token 流，再编译为函数
  const tokens = []
  let i = 0
  while (i < template.length) {
    if (template[i] === '{' && template[i+1] === '{') {
      const raw = template[i+2] === '!'
      const start = i + (raw ? 3 : 2)
      const end = template.indexOf(raw ? '}}' : '}}', start)
      tokens.push({ type: raw ? 'raw' : 'var', expr: template.slice(start, end).trim() })
      i = end + 2
    } else if (template.slice(i, i+2) === '{%') {
      const end = template.indexOf('%}', i)
      const stmt = template.slice(i+2, end).trim()
      tokens.push({ type: 'tag', stmt })
      i = end + 2
    } else {
      const next = template.indexOf('{{', i)
      const nextTag = template.indexOf('{%', i)
      const stop = [next, nextTag].filter(x => x >= 0).sort((a,b)=>a-b)[0] ?? template.length
      if (stop > i) { tokens.push({ type: 'text', value: template.slice(i, stop) }); i = stop }
      else break
    }
  }
  // 编译为函数体（支持 if/else/for/filter/表达式）
  let body = 'let __out=[];\n'
  const escape = (s) => String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')
  const filters = {
    currency: (v, sym='¥') => sym + Number(v).toFixed(2),
  }
  const stack = []
  for (const t of tokens) {
    if (t.type === 'text') body += `__out.push(${JSON.stringify(t.value)});\n`
    else if (t.type === 'var') body += `__out.push(escape(${t.expr}));\n`
    else if (t.type === 'raw') body += `__out.push(String(${t.expr}));\n`
    else if (t.type === 'tag') {
      const m = t.stmt.match(/(\w+)\s*(.*)/)
      const [, kw, rest] = m
      if (kw === 'for') {
        const [, item, , list] = rest.match(/(\w+)\s+in\s+(\w+)/) || []
        body += `for(let _i=0;_i<(${list}||[]).length;_i++){const ${item}=(${list})[_i];const loop={index:_i,first:_i===0,last:_i===${list}.length-1};\n`
        stack.push('for')
      } else if (kw === 'endfor') { body += '}\n'; stack.pop() }
      else if (kw === 'if') { body += `if(${rest}){\n`; stack.push('if') }
      else if (kw === 'else') { body += '}else{\n' }
      else if (kw === 'endif') { body += '}\n'; stack.pop() }
    }
  }
  body += 'return __out.join("");'
  return new Function('ctx', 'escape', 'filters', `with(ctx){${body}}`).bind(null, undefined, escape, filters)
}
```

### H5 OAuth2 授权服务器（关键代码）

```python
import jwt, secrets, time
from datetime import datetime, timedelta

class OAuth2Server:
    def __init__(self, secret="change-me"):
        self.secret = secret
        self.clients = {}
        self.codes = {}
        self.refresh_tokens = {}

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "secret": client_secret, "redirect_uris": redirect_uris, "grants": allowed_grants
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        c = self.clients[client_id]
        assert redirect_uri in c["redirect_uris"], "invalid redirect_uri"
        return f"https://auth.example.com/authorize?client_id={client_id}&redirect_uri={redirect_uri}&scope={' '.join(scope)}&state={state}"

    def authorize(self, client_id, user_id, scope):
        code = secrets.token_urlsafe(32)
        self.codes[code] = {
            "client_id": client_id, "user_id": user_id, "scope": scope,
            "exp": time.time() + 300  # 5 分钟过期
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        c = self.clients[client_id]
        assert c["secret"] == client_secret, "client secret mismatch"
        assert code in self.codes, "invalid code"
        code_data = self.codes.pop(code)  # 一次性使用
        assert time.time() < code_data["exp"], "code expired"
        assert code_data["client_id"] == client_id
        now = time.time()
        access_payload = {
            "user_id": code_data["user_id"], "scope": code_data["scope"],
            "exp": now + 3600, "iat": now
        }
        access_token = jwt.encode(access_payload, self.secret, algorithm="HS256")
        refresh_token = secrets.token_urlsafe(32)
        self.refresh_tokens[refresh_token] = {
            "user_id": code_data["user_id"], "scope": code_data["scope"],
            "client_id": client_id, "used": False
        }
        return {"access_token": access_token, "refresh_token": refresh_token, "expires_in": 3600, "token_type": "Bearer"}

    def verify_token(self, access_token):
        try:
            return jwt.decode(access_token, self.secret, algorithms=["HS256"])
        except jwt.ExpiredSignatureError:
            raise ValueError("token expired")

    def refresh_token(self, refresh_token, client_id, client_secret):
        assert self.clients[client_id]["secret"] == client_secret
        rt = self.refresh_tokens.get(refresh_token)
        assert rt and not rt["used"], "invalid or used refresh token"
        rt["used"] = True  # 一次性使用
        del self.refresh_tokens[refresh_token]
        # 生成新的 access + refresh
        now = time.time()
        new_access = jwt.encode({"user_id": rt["user_id"], "scope": rt["scope"], "exp": now+3600}, self.secret, algorithm="HS256")
        new_refresh = secrets.token_urlsafe(32)
        self.refresh_tokens[new_refresh] = {"user_id": rt["user_id"], "scope": rt["scope"], "client_id": client_id, "used": False}
        return {"access_token": new_access, "refresh_token": new_refresh, "expires_in": 3600, "token_type": "Bearer"}
```

### H6 倒排索引搜索引擎（关键代码）

```python
import re
from collections import defaultdict

STOP_WORDS = {"the","a","an","is","are","of","to","in","on","and","or","not"}

class SearchEngine:
    def __init__(self):
        self.index = defaultdict(list)  # term -> [(doc_id, pos, freq)]
        self.docs = {}
        self.doc_count = 0
    def _tokenize(self, text):
        return [w for w in re.findall(r"[a-z0-9]+", text.lower()) if w not in STOP_WORDS]
    def index(self, docs):
        for d in docs:
            self.doc_count += 1
            doc_id = d["id"]
            self.docs[doc_id] = d
            text = (d.get("title","") + " " + d.get("content","")).lower()
            tokens = self._tokenize(text)
            pos_map = defaultdict(list)
            for pos, tok in enumerate(tokens): pos_map[tok].append(pos)
            for tok, positions in pos_map.items():
                self.index[tok].append((doc_id, positions, len(positions)))
    def _tfidf(self, term, doc_id, freq):
        import math
        df = len(self.index[term])
        idf = math.log((self.doc_count + 1) / (df + 1)) + 1
        return freq * idf
    def search(self, query):
        query = query.strip()
        # 布尔搜索
        if " AND " in query or " OR " in query or " NOT " in query:
            return self._bool_search(query)
        # 短语搜索
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query[1:-1])
        # 多词搜索（TF-IDF 排序）
        terms = self._tokenize(query)
        scores = defaultdict(float)
        for term in terms:
            for doc_id, positions, freq in self.index.get(term, []):
                scores[doc_id] += self._tfidf(term, doc_id, freq)
        return sorted([{"id": d, "score": s} for d, s in scores.items()], key=lambda x: -x["score"])
    def _phrase_search(self, phrase):
        terms = self._tokenize(phrase)
        if not terms: return []
        # 取所有文档中 term0 出现的位置，检查后续 term 是否在 pos+1, pos+2...
        candidates = defaultdict(list)
        for doc_id, positions, _ in self.index.get(terms[0], []):
            candidates[doc_id] = positions
        for i, term in enumerate(terms[1:], 1):
            new_cand = {}
            for doc_id, positions in candidates.items():
                expected = {p + i for p in positions}
                actual = set()
                for d, pos_list, _ in self.index.get(term, []):
                    if d == doc_id: actual.update(pos_list)
                match = expected & actual
                if match: new_cand[doc_id] = list(match)
            candidates = new_cand
        return [{"id": d, "score": 1.0} for d in candidates]
    def _bool_search(self, query):
        # 简化实现：按 AND/OR/NOT 切分
        if " AND " in query:
            left, right = query.split(" AND ", 1)
            l_docs = {x["id"] for x in self.search(left)}
            r_docs = {x["id"] for x in self.search(right)}
            return [{"id": d, "score": 1.0} for d in l_docs & r_docs]
        if " NOT " in query:
            left, right = query.split(" NOT ", 1)
            l_docs = {x["id"] for x in self.search(left)}
            r_docs = {x["id"] for x in self.search(right)}
            return [{"id": d, "score": 1.0} for d in l_docs - r_docs]
        return []
```

### H7 Promise 并发控制库（关键代码）

```javascript
async function mapLimit(items, limit, mapper) {
  const results = new Array(items.length)
  let next = 0
  async function worker() {
    while (next < items.length) {
      const idx = next++
      results[idx] = await mapper(items[idx], idx)
    }
  }
  await Promise.all(Array.from({ length: limit }, worker))
  return results
}

async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  let lastErr
  for (let i = 0; i <= retries; i++) {
    try { return await fn() }
    catch (e) { lastErr = e; if (i < retries) {
      const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
      await new Promise(r => setTimeout(r, wait))
    }}
  }
  throw lastErr
}

function withTimeout(promise, ms) {
  let t
  return Promise.race([promise, new Promise((_, rej) => { t = setTimeout(() => rej(new Error('timeout')), ms) })])
    .finally(() => clearTimeout(t))
}

async function settle(tasks, { concurrency = 1 } = {}) {
  const results = new Array(tasks.length)
  let idx = 0
  async function worker() {
    while (idx < tasks.length) {
      const i = idx++
      try { results[i] = { status: 'fulfilled', value: await tasks[i]() } }
      catch (e) { results[i] = { status: 'rejected', reason: e } }
    }
  }
  await Promise.all(Array.from({ length: concurrency }, worker))
  return results
}

function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) return reject(new Error('aborted'))
    signal.addEventListener('abort', () => reject(new Error('aborted')))
    promise.then(resolve, reject)
  })
}

function createPipeline(steps, { concurrency = 1 } = {}) {
  return { async run(data) {
    let current = data
    for (const step of steps) current = await step(current)
    return current
  }}
}
```

### H8 分布式锁（关键代码）

```python
import time, uuid, threading

class FakeRedis:
    def __init__(self):
        self.store = {}
        self.lock = threading.Lock()
    def eval(self, script, keys, args):
        # 模拟 Lua 脚本原子执行
        with self.lock:
            key = keys[0]
            if script == "SETNX":
                val, ttl = args[0], args[1]
                if key not in self.store or time.time() > self.store[key][1]:
                    self.store[key] = (val, time.time() + ttl)
                    return 1
                return 0
            elif script == "DEL_IF_OWNER":
                val = args[0]
                if key in self.store and self.store[key][0] == val:
                    del self.store[key]
                    return 1
                return 0
            elif script == "EXPIRE_IF_OWNER":
                val, ttl = args[0], args[1]
                if key in self.store and self.store[key][0] == val:
                    self.store[key] = (val, time.time() + ttl)
                    return 1
                return 0

class DistributedLock:
    def __init__(self, redis, watchdog_interval=10):
        self.redis = redis
        self.watchdog_interval = watchdog_interval
        self._watchdogs = {}
    def acquire(self, resource, timeout=10):
        token = str(uuid.uuid4())
        deadline = time.time() + timeout
        while time.time() < deadline:
            if self.redis.eval("SETNX", [resource], [token, 30]):
                self._start_watchdog(resource, token)
                return _Lock(self, resource, token, True)
            time.sleep(0.05)
        return _Lock(self, resource, token, False)
    def _start_watchdog(self, resource, token):
        stop = threading.Event()
        def renew():
            while not stop.wait(self.watchdog_interval):
                if self.redis.eval("EXPIRE_IF_OWNER", [resource], [token, 30]) == 0:
                    break
        t = threading.Thread(target=renew, daemon=True)
        t.start()
        self._watchdogs[(resource, token)] = stop
    def release(self, resource, token):
        self.redis.eval("DEL_IF_OWNER", [resource], [token])
        stop = self._watchdogs.pop((resource, token), None)
        if stop: stop.set()

class _Lock:
    def __init__(self, mgr, resource, token, acquired):
        self.mgr = mgr; self.resource = resource; self.token = token; self.acquired = acquired
    def __enter__(self): return self
    def __exit__(self, *a): 
        if self.acquired: self.mgr.release(self.resource, self.token)
```

### H9 Java 高并发库存系统（关键代码）

```java
public class StockService {
    private final RedisTemplate<String, String> redis;
    private final StockMapper dbMapper;
    private final MQProducer mq;
    // Lua 脚本：原子预扣减，返回剩余库存（>=0 成功，<0 失败回滚）
    private static final String DEDUCT_LUA =
        "local key=KEYS[1] local qty=tonumber(ARGV[1]) local cur=tonumber(redis.call('GET',key) or '0') " +
        "if cur >= qty then redis.call('DECRBY',key,qty) return cur-qty else return -1 end";

    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String key = "stock:" + skuId;
        // 热点 key 分片：把 stock:100 拆成 stock:100_0..9，随机选一个
        String shardKey = key + ":" + (userId % 10);
        Long remain = redis.execute(new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
                Collections.singletonList(shardKey), String.valueOf(qty));
        if (remain == null || remain < 0) return false;
        // 异步落库（幂等 key = userId + skuId + orderId）
        mq.send("stock.deduct", Map.of("skuId", skuId, "userId", userId, "qty", qty,
                "idempotentKey", userId + ":" + skuId + ":" + java.util.UUID.randomUUID()));
        return true;
    }

    @MQConsumer(topic = "stock.deduct")
    public void asyncCommit(StockMsg msg) {
        // 幂等：先查幂等表
        if (idempotentMapper.exists(msg.getIdempotentKey())) return;
        dbMapper.deduct(msg.getSkuId(), msg.getQty());  // DB 真扣
        idempotentMapper.insert(msg.getIdempotentKey());
    }

    public void rollback(Long skuId, int qty) {
        // 订单取消，归还库存
        String shardKey = "stock:" + skuId + ":0";
        redis.opsForValue().increment(shardKey, qty);
    }

    // 对账：Redis 库存总和 vs DB 库存
    public void reconcile() {
        long redisTotal = 0;
        for (int i = 0; i < 10; i++) {
            String v = redis.opsForValue().get("stock:" + skuId + ":" + i);
            redisTotal += v == null ? 0 : Long.parseLong(v);
        }
        long dbTotal = dbMapper.getQty(skuId);
        if (redisTotal != dbTotal) alert("库存不平: redis=" + redisTotal + " db=" + dbTotal);
    }
}
```

### H10 Java 对账系统

**漏洞清单**：
1. `BigDecimal` 用 `==` 比较（应 `compareTo`）：`==` 比较对象引用，`new BigDecimal("1.0") == new BigDecimal("1.0")` 为 false。
2. 嵌套循环 O(n*m)，百万级数据跑数小时。
3. 没考虑部分退款（一笔订单多次退款，payments 多行）。
4. 没考虑手续费、汇率。
5. 没考虑时区跨天归属（UTC vs 本地时间）。
6. 浮点 vs Decimal 混用。
7. 缺失订单/多单未处理。

```java
public class ReconcileService {
    // 高效对账：用 Map 聚合，O(n+m)
    public void reconcile(LocalDate date) {
        // 1. 订单侧：按 orderId 聚合金额（注意跨天订单按支付时间归属）
        List<Order> orders = orderDao.listByPayDate(date);  // 修复：按支付时间过滤
        Map<String, BigDecimal> orderMap = new HashMap<>();
        for (Order o : orders) {
            orderMap.merge(o.getOrderId(), o.getAmount(), BigDecimal::add);
        }

        // 2. 支付侧：按 orderId 聚合（含部分退款，net = 支付 - 退款）
        List<Payment> payments = paymentDao.listByDate(date);
        Map<String, BigDecimal> payMap = new HashMap<>();
        for (Payment p : payments) {
            BigDecimal signed = p.getType().equals("REFUND") ? p.getAmount().negate() : p.getAmount();
            payMap.merge(p.getOrderId(), signed, BigDecimal::add);
        }

        // 3. 比对（修复：用 compareTo 而非 ==，差值 > 0.01 算异常）
        BigDecimal THRESHOLD = new BigDecimal("0.01");
        Set<String> allIds = new HashSet<>();
        allIds.addAll(orderMap.keySet());
        allIds.addAll(payMap.keySet());
        List<Diff> diffs = new ArrayList<>();
        for (String id : allIds) {
            BigDecimal oAmt = orderMap.getOrDefault(id, BigDecimal.ZERO);
            BigDecimal pAmt = payMap.getOrDefault(id, BigDecimal.ZERO);
            if (oAmt.subtract(pAmt).abs().compareTo(THRESHOLD) > 0) {  // 修复：compareTo
                diffs.add(new Diff(id, oAmt, pAmt, oAmt.subtract(pAmt)));
            }
        }
        report(diffs);
    }
}
```

### H11 积分系统防刷漏洞

**漏洞清单**：
1. 签到无频率/次数限制（防重）。
2. 签到无幂等 key（同一天重复签到）。
3. 积分变化无流水记录（无法追溯）。
4. 积分增加无上限/无风控阈值。
5. 并发累加非原子（丢更新）。
6. 负积分/溢出。

```python
import time, threading
from dataclasses import dataclass, field

@dataclass
class PointLog:
    user_id: str
    action: str
    delta: int
    balance_after: int
    ts: float
    idempotent_key: str

class PointService:
    def __init__(self):
        self.points = {}                # user_id -> points
        self.logs = []                  # 流水
        self.idempotent = set()         # idempotent_key 集合
        self.lock = threading.Lock()
        self.MAX_POINTS = 10_000_000    # 单用户积分上限
        self.DAILY_EARN_LIMIT = 1000    # 每日获取上限

    def earn(self, user_id, action, points, idempotent_key=None):
        if points <= 0:
            raise ValueError("积分必须为正")
        # 幂等校验
        if idempotent_key:
            with self.lock:
                if idempotent_key in self.idempotent:
                    return self.points.get(user_id, 0)
                self.idempotent.add(idempotent_key)
        with self.lock:
            cur = self.points.get(user_id, 0)
            # 风控：单日上限（简化，实际查日志聚合）
            today_earned = sum(l.delta for l in self.logs
                               if l.user_id == user_id and l.ts > time.time() - 86400
                               and l.delta > 0)
            if today_earned + points > self.DAILY_EARN_LIMIT:
                raise ValueError("超过每日获取上限")
            new = cur + points
            if new > self.MAX_POINTS:
                raise ValueError("超过积分上限")
            self.points[user_id] = new
            # 记录流水
            self.logs.append(PointLog(user_id, action, points, new, time.time(), idempotent_key or ""))
            return new

# 用法：签到传幂等 key = f"checkin:{user_id}:{date}"
# service.earn(user_id, "checkin", 10, idempotent_key=f"checkin:{user_id}:2024-01-01")
```

### H12 SQL 慢查询优化

**分析**：
1. `order_item`(5亿) JOIN `orders`(1亿) JOIN `product`(100万) JOIN `category`，4 表 JOIN，无索引则全表扫描。
2. `WHERE o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)` 若 `create_time` 无索引则扫全表。
3. `COUNT(DISTINCT o.user_id)` 大基数 distinct 内存临时表 + filesort。
4. `GROUP BY c.category_name` + `ORDER BY gmv DESC` 需要临时表排序。

**索引设计**：

```sql
-- orders: 覆盖 status + create_time 联合索引
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time);
-- order_item: 关联键索引
CREATE INDEX idx_oi_order ON order_item(order_id);
CREATE INDEX idx_oi_product ON order_item(product_id);
-- product: 关联键索引
CREATE INDEX idx_product_category ON product(category_id);
-- category: name 唯一
CREATE UNIQUE INDEX idx_category_name ON category(category_name);
```

**优化方案**：

```sql
-- 方案1：预聚合汇总表（推荐，每日定时跑汇总到 dw_gmv_daily）
CREATE TABLE dw_gmv_daily (
  stat_date DATE,
  category_name VARCHAR(100),
  gmv DECIMAL(20,4),
  buyer_cnt BIGINT,
  PRIMARY KEY (stat_date, category_name)
);
-- 报表查询直接读汇总表，毫秒级
SELECT category_name, gmv, buyer_cnt FROM dw_gmv_daily
WHERE stat_date >= '2024-01-01' ORDER BY gmv DESC;

-- 方案2：分区表（按月分区 orders）
ALTER TABLE orders PARTITION BY RANGE (TO_DAYS(create_time)) (
  PARTITION p202312 VALUES LESS THAN (TO_DAYS('2024-01-01')),
  PARTITION p202401 VALUES LESS THAN (TO_DAYS('2024-02-01'))
);

-- 方案3：列存（ClickHouse/Doris），OLAP 场景下 scan 数十亿行秒级
```

### H13 SQL 窗口函数业务统计

```sql
-- 需求1: 连续登录 7 天的用户
SELECT user_id
FROM (
  SELECT user_id, login_date,
    DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
  FROM (SELECT DISTINCT user_id, login_date FROM logins) t
) g
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- 需求2: 每个用户最近 5 笔订单
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
  FROM orders o
) t WHERE rn <= 5;

-- 需求3: 每个分类销量 Top3 商品
SELECT * FROM (
  SELECT p.category_id, oi.product_id,
    SUM(oi.qty) AS sold_qty,
    RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rnk
  FROM order_item oi JOIN product p ON oi.product_id = p.product_id
  GROUP BY p.category_id, oi.product_id
) t WHERE rnk <= 3;

-- 需求4: 次日/7日留存率
WITH first_login AS (
  SELECT user_id, MIN(login_date) AS first_date FROM logins GROUP BY user_id
)
SELECT fl.first_date,
  COUNT(DISTINCT fl.user_id) AS new_users,
  COUNT(DISTINCT CASE WHEN l.login_date = fl.first_date + INTERVAL 1 DAY THEN fl.user_id END) AS d1_retain,
  COUNT(DISTINCT CASE WHEN l.login_date = fl.first_date + INTERVAL 7 DAY THEN fl.user_id END) AS d7_retain
FROM first_login fl
LEFT JOIN logins l ON fl.user_id = l.user_id
GROUP BY fl.first_date;

-- 需求5: 累计销售额（按日期累计）
SELECT create_date,
  SUM(daily_gmv) OVER (ORDER BY create_date) AS cumulative_gmv
FROM (
  SELECT DATE(create_time) AS create_date, SUM(amount) AS daily_gmv
  FROM orders GROUP BY DATE(create_time)
) t;
```

### H14 Spark 分组 TopN

```python
from pyspark.sql import SparkSession, functions as F, Window
spark = SparkSession.builder.appName("topn").getOrCreate()

oi = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

df = oi.join(prod, "product_id")  # 若 prod 小，用 broadcast(prod)
agg = df.groupBy("category_id", "product_id").agg(F.sum("qty").alias("sold_qty"))

# 修复：用窗口函数 PARTITION BY category ORDER BY sold_qty DESC 取 Top3
w = Window.partitionBy("category_id").orderBy(F.col("sold_qty").desc())
top3 = agg.withColumn("rnk", F.rank().over(w)).filter("rnk <= 3")

# SQL 版本
agg.createOrReplaceTempView("agg")
spark.sql("""
  SELECT * FROM (
    SELECT category_id, product_id, sold_qty,
      RANK() OVER (PARTITION BY category_id ORDER BY sold_qty DESC) AS rnk
    FROM agg
  ) t WHERE rnk <= 3
""")

# 数据倾斜：category_id=0 数据量极大，加盐
# 参见 M15 加盐两阶段聚合
```

### H15 Spark Shuffle 优化与广播变量

```python
from pyspark.sql import SparkSession, functions as F
spark = SparkSession.builder.appName("join").getOrCreate()

orders = spark.read.parquet("hdfs:///data/orders")     # 10 亿
dim_user = spark.read.parquet("hdfs:///data/dim_user") # 100 万

# 方案1（推荐）：broadcast 小表，避免 shuffle（MapJoin）
result = orders.join(F.broadcast(dim_user), "user_id")

# 方案2：调阈值，让 Spark 自动选 broadcast
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 200 * 1024 * 1024)  # 200MB

# 方案3：bucketBy 预分桶，避免每次 JOIN 都 shuffle
# 建表时按 user_id 分桶
spark.sql("""
  CREATE TABLE orders_bucketed (...)
  USING parquet
  CLUSTERED BY (user_id) INTO 256 BUCKETS
""")
spark.sql("""
  CREATE TABLE dim_user_bucketed (...)
  USING parquet
  CLUSTERED BY (user_id) INTO 256 BUCKETS
""")
# JOIN 时两个表桶数相同，走 SortMergeJoin 但无需 shuffle（只 sort）
spark.sql("SELECT * FROM orders_bucketed o JOIN dim_user_bucketed u ON o.user_id = u.user_id")
```

| JOIN 类型 | 触发条件 | 性能 |
|---|---|---|
| BroadcastJoin（MapJoin） | 一侧 < 阈值 | 高（无 shuffle） |
| SortMergeJoin | 默认 | 中（需 shuffle + sort） |

### H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.cep import CEP, Pattern
from pyflink.cep.conditions import IterativeCondition
from pyflink.datastream.functions import MapFunction

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.from_source(kafka_source, wm_strategy, "kafka").map(lambda x: json.loads(x))

# 模式1: 同一用户 1 分钟内连续 3 次失败登录后成功 -> 撞库
pattern1 = (Pattern.begin("fail").where(lambda e: e["event_type"] == "login_fail")
           .times(3).consecutive()
           .next("success").where(lambda e: e["event_type"] == "login_success")
           .within(Time.minutes(1)))

# 模式2: 同一用户 5 分钟内连续 3 笔订单金额 > 10000 -> 洗钱
pattern2 = (Pattern.begin("big_order")
            .where(lambda e: e["event_type"] == "order" and e["amount"] > 10000)
            .times(3)
            .within(Time.minutes(5)))

alerts = CEP.pattern(ds.key_by(lambda e: e["user_id"]), pattern2)
alerts.select(lambda pattern: {"alert": "suspected_money_laundering", "user_id": list(pattern.values())[0][0]["user_id"]}).print()
env.execute("risk")
```

### H17 Flink Exactly-Once

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.restart_strategy import RestartStrategies
from pyflink.common.time import Time
from pyflink.datastream.functions import TwoPhaseCommitSinkFunction

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)
env.set_state_backend(RocksDBStateBackend("file:///ckpt", True))
env.set_restart_strategy(RestartStrategies.fixed_delay(3, 10000))

# Source: Kafka read_committed（只读已提交事务）
kafka_source = KafkaSource.builder()...set_isolation_level("read_committed").build()

ds = env.from_source(kafka_source, wm, "kafka").key_by(...).reduce(...)

# Sink: 两阶段提交（开启事务 -> preCommit -> commit/abort）
class TwoPhaseSink(TwoPhaseCommitSinkFunction):
    def begin_transaction(self): 
        return {"tx_id": uuid.uuid4(), "records": []}
    def invoke(self, tx, value, ctx): 
        tx["records"].append(value)
    def pre_commit(self, tx): 
        write_to_kafka(tx["tx_id"], tx["records"], committed=False)  # 预提交
    def commit(self, tx): 
        mark_committed(tx["tx_id"])   # 标记提交
    def abort(self, tx): 
        rollback(tx["tx_id"])         # 回滚
    def recover_and_commit(self, tx_id): 
        mark_committed(tx_id)          # 重启后恢复

ds.add_sink(TwoPhaseSink())
env.execute("eos")
```

**三种语义对比**：
| 语义 | offset 提交 | sink 写入 | 一致性 |
|---|---|---|---|
| At-Most-Once | 任意 | 不去重 | 可能丢 |
| At-Least-Once | checkpoint 后 | 幂等 | 可能重复 |
| Exactly-Once | checkpoint 后 | 两阶段提交 | 强一致 |

### H18 汇率转换精度漏洞

**漏洞清单**：
1. `double` 精度丢失：`7.2345` 在 double 中非精确表示。
2. `setScale` 中间环节提前舍入：`usd.multiply(rate)` 后立即 `setScale` 再参与下一步运算，累积误差。
3. 汇率方向搞反：直接标价（1 USD = 7.23 CNY）vs 间接标价（1 CNY = 0.138 USD），`convert(usd, rate)` 若 rate 是反向会乘错。
4. 不同币种小数位不同：JPY 0 位、CNY 2 位、BTC 8 位，统一 setScale(2) 错误。
5. 链式转换 USD→EUR→CNY 中间舍入：每步 setScale 累积误差。
6. 汇率快照时点不一致：取了不同时刻汇率对账不平。

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    // 币种小数位表
    private static final Map<String, Integer> SCALE = Map.of(
        "USD", 2, "CNY", 2, "JPY", 0, "KRW", 0, "BTC", 8);
    // 汇率方向：1 单位 from 货币 = rate 单位 to 货币
    private final Map<String, BigDecimal> rates;  // key = "USD2CNY"

    // 修复：全程 BigDecimal，链式转换保留中间精度，最后才按目标币种舍入
    public BigDecimal convert(BigDecimal amount, String from, String to, long timestamp) {
        if (amount.signum() < 0) throw new IllegalArgumentException("金额不能为负");
        int fromScale = SCALE.getOrDefault(from, 2);
        int toScale = SCALE.getOrDefault(to, 2);
        BigDecimal rate = getRate(from, to, timestamp);  // 按时点取汇率
        // 中间不 setScale，全程高精度
        BigDecimal result = amount.multiply(rate);
        // 只在最后按目标币种舍入
        return result.setScale(toScale, RoundingMode.HALF_UP);
    }

    // 链式转换 USD -> EUR -> CNY：中间环节用高精度，不提前舍入
    public BigDecimal convertChain(BigDecimal amount, String from, String via, String to, long ts) {
        BigDecimal r1 = getRate(from, via, ts);  // USD->EUR
        BigDecimal r2 = getRate(via, to, ts);   // EUR->CNY
        // 合成汇率 = r1 * r2，全程不 setScale
        BigDecimal composite = r1.multiply(r2);
        return amount.multiply(composite).setScale(SCALE.getOrDefault(to, 2), RoundingMode.HALF_UP);
    }

    private BigDecimal getRate(String from, String to, long ts) {
        // 直接标价：1 from = rate to
        if (from.equals(to)) return BigDecimal.ONE;
        String key = from + "2" + to;
        BigDecimal rate = rates.get(key);
        if (rate == null) {
            // 反向汇率 = 1 / 正向汇率（用高精度）
            BigDecimal reverse = rates.get(to + "2" + from);
            if (reverse == null) throw new IllegalArgumentException("no rate");
            rate = BigDecimal.ONE.divide(reverse, 20, RoundingMode.HALF_UP);
        }
        return rate;  // 不 setScale，保留精度
    }
}
```

### H19 时间序列数据库（关键代码）

```python
import time, json, os
from collections import defaultdict

class TimeSeriesDB:
    def __init__(self, storage):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        self.index = defaultdict(list)  # (metric, tag_k=tag_v) -> [(ts, value, tags)]
    def _shard(self, metric, ts):
        # 按天分片
        day = time.strftime("%Y%m%d", time.gmtime(ts))
        return os.path.join(self.storage, f"{metric}_{day}.jsonl")
    def write(self, metric, value, tags=None, timestamp=None):
        ts = timestamp or time.time()
        tags = tags or {}
        point = {"metric": metric, "value": value, "tags": tags, "ts": ts}
        with open(self._shard(metric, ts), "a") as f:
            f.write(json.dumps(point) + "\n")
        # 倒排索引：metric + 每个 tag 都索引
        self.index[(metric,)].append(point)
        for k, v in tags.items():
            self.index[(metric, f"{k}={v}")].append(point)
    def write_batch(self, points):
        for p in points: self.write(p["metric"], p["value"], p.get("tags"), p.get("timestamp"))
    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None, downsample=None):
        # 时间范围 + tag 过滤
        results = [p for p in self.index[(metric,)]
                   if start <= p["ts"] < end
                   and (not tags or all(p["tags"].get(k) == v for k, v in tags.items()))]
        if downsample:
            return self._downsample(results, downsample)
        if aggregation:
            return self._aggregate(results, aggregation, group_by)
        return results
    def _aggregate(self, points, agg, group_by):
        groups = defaultdict(list)
        for p in points:
            key = time.strftime(group_by, time.gmtime(p["ts"])) if group_by else "all"
            groups[key].append(p["value"])
        out = {}
        for k, vals in groups.items():
            if agg == "avg": out[k] = sum(vals)/len(vals)
            elif agg == "max": out[k] = max(vals)
            elif agg == "min": out[k] = min(vals)
            elif agg == "sum": out[k] = sum(vals)
            elif agg == "count": out[k] = len(vals)
            elif agg == "p95": out[k] = sorted(vals)[int(len(vals)*0.95)]
        return out
    def _downsample(self, points, ds):
        # ds = "5m-avg"
        window, agg = ds.split("-")
        win_sec = {"1m": 60, "5m": 300, "1h": 3600}[window]
        buckets = defaultdict(list)
        for p in points:
            bucket = int(p["ts"] // win_sec) * win_sec
            buckets[bucket].append(p["value"])
        return {b: sum(v)/len(v) if agg == "avg" else max(v) for b, v in buckets.items()}
```

### H20 分布式任务调度框架（关键代码）

```javascript
const { EventEmitter } = require('events')
const cron = require('cron-parser')

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency }) {
    super()
    this.storage = storage  // redis 模拟
    this.workerId = workerId
    this.concurrency = concurrency
    this.tasks = new Map()
    this.running = 0
    this.history = new Map()
  }
  schedule(name, { cron: c, interval, task, timeout, retries, retryDelay }) {
    let nextRun
    if (c) nextRun = cron.parseExpression(c).next().getTime()
    else if (interval) nextRun = Date.now() + interval
    this.tasks.set(name, { name, cron: c, interval, task, timeout, retries, retryDelay, nextRun, status: 'pending' })
  }
  runOnce(name, { task, scheduledAt }) {
    this.tasks.set(name, { name, task, nextRun: scheduledAt.getTime(), oneShot: true, status: 'pending' })
  }
  define(name, { tasks }) {
    this.tasks.set(name, { name, dag: tasks, type: 'dag', status: 'pending' })
  }
  trigger(name) {
    const t = this.tasks.get(name)
    if (t.dag) this._runDag(t)
    else this._runTask(t)
  }
  async _runTask(task) {
    if (this.running >= this.concurrency) return
    // 分布式锁：确保同一任务同一时刻只一个 worker 执行
    const lock = await this.storage.tryLock(`task:${task.name}`, this.workerId, 30)
    if (!lock.acquired) return
    this.running++
    task.status = 'running'
    this.emit('task:started', { name: task.name, workerId: this.workerId })
    const start = Date.now()
    try {
      const result = await this._withRetry(task.task, task.retries || 0, task.retryDelay || 1000, task.timeout)
      task.status = 'completed'
      task.result = result
      this.emit('task:completed', { name: task.name, result, duration: Date.now() - start })
    } catch (e) {
      task.status = 'failed'
      this.emit('task:failed', { name: task.name, error: e.message, retries: task.retries })
    } finally {
      await this.storage.releaseLock(lock)
      this.running--
      this.history.set(task.name, { lastRun: start, nextRun: this._calcNext(task), status: task.status, result: task.result })
      if (!task.oneShot) task.nextRun = this._calcNext(task)
    }
  }
  async _runDag(task) {
    // 拓扑排序按依赖并行执行
    const deps = new Map(Object.entries(task.dag).map(([k, v]) => [k, v.dependsOn || []]))
    const done = new Set()
    while (done.size < deps.size) {
      const ready = [...deps.entries()].filter(([k, d]) => !done.has(k) && d.every(x => done.has(x)))
      await Promise.all(ready.map(async ([k, v]) => {
        await this._withRetry(v.task || v, 0, 0)
        done.add(k)
      }))
    }
  }
  async _withRetry(fn, retries, delay, timeout) {
    for (let i = 0; i <= retries; i++) {
      try {
        if (timeout) return await Promise.race([fn(), new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), timeout))])
        return await fn()
      } catch (e) {
        if (i < retries) await new Promise(r => setTimeout(r, delay * Math.pow(2, i)))
        else throw e
      }
    }
  }
  _calcNext(task) {
    if (task.cron) return cron.parseExpression(task.cron).next().getTime()
    if (task.interval) return Date.now() + task.interval
    return null
  }
  async stop() { await this.storage.close() }
  getStatus(name) { return this.history.get(name) }
}
```

---

# 巨难 — 参考答案

## X1-X8 打分要点

| 题号 | 核心考察点 | 满分标准 | 代码量 |
|---|---|---|---|
| **X1** | 优化编译器 | Lexer+Parser+HM类型推断+IR+3个优化Pass+CodeGen+VM，fib(10)=3628800，优化日志非空 | 800-1500行 |
| **X2** | 分布式事务 | 2PC(prepare/commit/rollback+WAL)、Saga(补偿逆序+重试)、TCC(Try/Confirm/Cancel+幂等) | 500-800行 |
| **X3** | MVCC 数据库 | 多版本链、快照隔离、写写冲突(FirstCommitterWins)、B+Tree、WAL、GC | 600-1000行 |
| **X4** | MapReduce | Map+Combiner、Shuffle分区排序、Reduce合并、Worker容错、数据本地性 | 500-800行 |
| **X5** | Java 秒杀系统 | Redis Lua预扣、异步落库幂等、回滚、对账、热点分片、限流、降级 | 600-1000行 |
| **X6** | Spark ETL | JSON容错、去重、维度广播、倾斜加盐、Parquet分区、幂等重跑、监控 | 400-700行 |
| **X7** | Flink 实时数仓 | 多流JOIN、HLL/Bitmap去重、TopN、漏斗CEP、2PC sink、大屏1秒延迟 | 500-800行 |
| **X8** | SQL 报表对账 | DECIMAL金额、部分退款、跨天口径、链式精度、CTE+窗口、环比同比 | SQL集合 |

### X1 完整优化编译器（关键骨架）

```python
import re
from dataclasses import dataclass
from typing import Any

# ===== Lexer =====
TOKEN_RE = re.compile(r'''
    \s+|(?P<NUM>\d+)|(?P<STR>"[^"]*")|(?P<ID>[a-zA-Z_]\w*)|
    (?P<OP>[+\-*/=<>!&|]+)|(?P<PUNCT>[(){};,.:])
''', re.VERBOSE)
KEYWORDS = {"let","fn","if","else","true","false","print","match"}

@dataclass
class Token: type: str; value: str; pos: int

def lex(src):
    toks = []
    for m in TOKEN_RE.finditer(src):
        if not m.group().strip(): continue
        for name, val in m.groupdict().items():
            if val:
                t = "KW" if name == "ID" and val in KEYWORDS else name
                toks.append(Token(t, val, m.start())); break
    toks.append(Token("EOF", "", len(src)))
    return toks

# ===== AST =====
@dataclass
class Num: value: int
@dataclass
class Var: name: str
@dataclass
class BinOp: op: str; left: Any; right: Any
@dataclass
class Let: name: str; value: Any
@dataclass
class Fn: params: list; body: Any
@dataclass
class Call: func: Any; args: list
@dataclass
class If: cond: Any; then: Any; els: Any

# ===== Parser（递归下降）=====
class Parser:
    def __init__(self, toks): self.toks = toks; self.i = 0
    def peek(self): return self.toks[self.i]
    def next(self): t = self.toks[self.i]; self.i += 1; return t
    def expect(self, type, val=None):
        t = self.next()
        if t.type != type or (val and t.value != val): raise SyntaxError(f"expected {type} {val}, got {t}")
        return t
    def parse(self):
        stmts = []
        while self.peek().type != "EOF": stmts.append(self.stmt())
        return stmts
    def stmt(self):
        if self.peek().type == "KW" and self.peek().value == "let": return self.let_()
        return self.expr()
    def let_(self):
        self.expect("KW", "let"); name = self.expect("ID").value
        self.expect("OP", "="); val = self.expr(); self.expect("PUNCT", ";")
        return Let(name, val)
    def expr(self): return self.cmp()
    def cmp(self):
        l = self.add()
        while self.peek().type == "OP" and self.peek().value in ("<","<=",">",">=","==","!="):
            op = self.next().value; l = BinOp(op, l, self.add())
        return l
    def add(self):
        l = self.mul()
        while self.peek().type == "OP" and self.peek().value in ("+","-"):
            l = BinOp(self.next().value, l, self.mul())
        return l
    def mul(self):
        l = self.atom()
        while self.peek().type == "OP" and self.peek().value in ("*","/"):
            l = BinOp(self.next().value, l, self.atom())
        return l
    def atom(self):
        t = self.peek()
        if t.type == "NUM": self.next(); return Num(int(t.value))
        if t.type == "ID": self.next(); 
            if self.peek().type == "PUNCT" and self.peek().value == "(":
                self.next(); args = []
                while not (self.peek().type == "PUNCT" and self.peek().value == ")"):
                    args.append(self.expr())
                    if self.peek().value == ",": self.next()
                self.expect("PUNCT", ")")
                return Call(Var(t.value), args)
            return Var(t.value)
        if t.type == "KW" and t.value == "fn":
            self.next(); params = []
            self.expect("PUNCT", "(")
            while not (self.peek().type == "PUNCT" and self.peek().value == ")"):
                params.append(self.expect("ID").value)
                if self.peek().value == ",": self.next()
            self.expect("PUNCT", ")")
            self.expect("PUNCT", "{"); body = self.expr(); self.expect("PUNCT", "}")
            return Fn(params, body)
        raise SyntaxError(f"unexpected {t}")

# ===== 类型推断（HM 算法骨架）=====
class TVar:
    _counter = 0
    def __init__(self): self.id = TVar._counter; TVar._counter += 1; self.ref = None
    def resolve(self):
        if self.ref is None: return self
        self.ref = self.ref.resolve(); return self.ref

def unify(a, b):
    a, b = a.resolve(), b.resolve()
    if isinstance(a, TVar) and isinstance(b, TVar) and a.id == b.id: return
    if isinstance(a, TVar): a.ref = b; return
    if isinstance(b, TVar): b.ref = a; return
    if isinstance(a, TFun) and isinstance(b, TFun):
        unify(a.arg, b.arg); unify(a.ret, b.ret); return
    raise TypeError(f"cannot unify {a} and {b}")

# ===== IR + 优化 + CodeGen + VM 省略（参考题库要求自行补全）=====
# 优化 Pass: 常量折叠、死代码消除、函数内联
# VM: 栈式，PUSH/ADD/CALL/RET/JZ 等指令
```

> 关键验证点：`fact(10)`=3628800；闭包两次输出 1,2；`if 1 {...}` 类型报错；优化日志非空。

### X2 分布式事务协调器（关键骨架）

```python
import threading, time, json, os
from dataclasses import dataclass
from enum import Enum

class TxState(Enum): PREPARING="preparing"; PREPARED="prepared"; COMMITTING="committing"; COMMITTED="committed"; ABORTING="aborting"; ABORTED="aborted"

@dataclass
class Participant:
    name: str; commit_fn: callable; rollback_fn: callable; prepared: bool = False

class TransactionCoordinator:
    def __init__(self, wal_path="wal.log"):
        self.participants = []
        self.wal_path = wal_path
        self.lock = threading.Lock()
        self._recover()  # 启动时从 WAL 恢复
    def register_participants(self, ps): self.participants.extend(ps)
    def _wal(self, entry):
        with open(self.wal_path, "a") as f: f.write(json.dumps(entry) + "\n"); f.flush()
    def _recover(self):
        if not os.path.exists(self.wal_path): return
        for line in open(self.wal_path):
            entry = json.loads(line)
            if entry["state"] == "committing" and entry["committed"] < len(entry["participants"]):
                # 协调者宕机在 commit 中途，重启后继续 commit
                self._commit_remaining(entry)
            elif entry["state"] == "aborting":
                self._rollback_remaining(entry)

    # ===== 2PC =====
    class TwoPhaseContext:
        def __init__(self, coord): self.coord = coord; self.ops = []
        def execute(self, p, op): self.ops.append((p, op))
        def __enter__(self): return self
        def __exit__(self, et, ev, tb):
            if et: self.coord._2pc_rollback(self.ops)
            else: self.coord._2pc_commit(self.ops)

    def two_phase_commit(self, timeout=30):
        return self.TwoPhaseContext(self)
    def _2pc_commit(self, ops):
        tx_id = str(time.time())
        # Phase 1: prepare
        self._wal({"tx_id": tx_id, "state": "preparing", "participants": [p.name for p,_ in ops]})
        for p, _ in ops:
            try: p.commit_fn_prepare(); p.prepared = True  # 简化：commit_fn 当 prepare
            except: return self._2pc_rollback(ops)
        # Phase 2: commit
        self._wal({"tx_id": tx_id, "state": "committing", "participants": [p.name for p,_ in ops], "committed": 0})
        committed = 0
        for p, op in ops:
            p.commit_fn(op); committed += 1
            self._wal({"tx_id": tx_id, "state": "committing", "committed": committed})
        self._wal({"tx_id": tx_id, "state": "committed"})
    def _2pc_rollback(self, ops):
        for p, _ in reversed(ops):
            if p.prepared: p.rollback_fn()

    # ===== Saga =====
    class Saga:
        def __init__(self, coord): self.coord = coord; self.steps = []
        def add_step(self, action, compensation): self.steps.append((action, compensation))
        def execute(self):
            done = []
            for action, comp in self.steps:
                try: action(); done.append(comp)
                except Exception as e:
                    # 逆序执行补偿，补偿失败重试 + 告警
                    for comp in reversed(done):
                        for _ in range(3):
                            try: comp(); break
                            except: time.sleep(1)
                        else: self.coord.alert(f"compensation failed: {comp}")
                    raise
    def create_saga(self): return self.Saga(self)
    def alert(self, msg): print(f"[ALERT] {msg}")

    # ===== TCC =====
    class TCCContext:
        def __init__(self, coord): self.coord = coord; self.tried = []
        def try_(self, fn, *a, **kw): self.tried.append(fn(*a, **kw))
        def __enter__(self): return self
        def __exit__(self, et, ev, tb):
            if et:
                for t in reversed(self.tried): self.coord._idempotent(t.cancel)
            else:
                for t in self.tried: self.coord._idempotent(t.confirm)
    def tcc_transaction(self): return self.TCCContext(self)
    def _idempotent(self, fn, max_retry=3):
        for _ in range(max_retry):
            try: return fn()
            except: time.sleep(1)
        raise  # Confirm/Cancel 必须幂等可重试
```

> 关键验证点：2PC 一参与者 prepare 失败→全 rollback；协调者宕机重启→从 WAL 恢复；Saga 第3步失败→逆序执行补偿；TCC Try 失败→已 Try 的自动 Cancel；幂等。

### X3 MVCC 数据库引擎（关键骨架）

```python
import threading, time
from bisect import bisect_left
from dataclasses import dataclass

@dataclass
class Version:
    value: any; begin_ts: int; end_ts: int = float('inf'); deleted: bool = False

class MVCCKey:
    def __init__(self): self.versions = []  # 按 begin_ts 降序
    def read(self, txn_ts):
        for v in self.versions:
            if v.begin_ts <= txn_ts < v.end_ts: return None if v.deleted else v.value
        return None
    def write(self, value, begin_ts):
        for v in self.versions:
            if v.end_ts == float('inf'): v.end_ts = begin_ts
        self.versions.insert(0, Version(value, begin_ts))

class MVCCEngine:
    def __init__(self):
        self.data = {}  # key -> MVCCKey
        self.txns = {}  # txn_id -> begin_ts
        self.lock = threading.Lock()
        self._ts = 0
        self._write_set = {}  # txn_id -> set of keys
    def _next_ts(self): self._ts += 1; return self._ts
    def begin(self, txn_id):
        with self.lock:
            self.txns[txn_id] = self._next_ts()
            self._write_set[txn_id] = set()
    def get(self, txn_id, key):
        ts = self.txns[txn_id]
        if key not in self.data: return None
        return self.data[key].read(ts)
    def set(self, txn_id, key, value):
        begin_ts = self.txns[txn_id]
        if key not in self.data: self.data[key] = MVCCKey()
        self.data[key].write(value, begin_ts)
        self._write_set[txn_id].add(key)
    def commit(self, txn_id):
        with self.lock:
            # First-Committer-Wins: 检查写集中是否有 key 已被其他已提交事务修改
            commit_ts = self._next_ts()
            for key in self._write_set[txn_id]:
                # 更新 begin_ts 为 commit_ts（之前是 begin_ts）
                v = self.data[key].versions[0]
                if v.begin_ts != self.txns[txn_id]:  # 被其他事务抢先提交
                    self._rollback_keys(txn_id)
                    raise Exception(f"write-write conflict on {key}")
                v.begin_ts = commit_ts
            del self.txns[txn_id]
            del self._write_set[txn_id]
    def _rollback_keys(self, txn_id):
        # 把该事务写的版本标记为无效（end_ts = begin_ts）
        for key in self._write_set.get(txn_id, []):
            versions = self.data[key].versions
            if versions and versions[0].begin_ts == self.txns[txn_id]:
                versions[0].end_ts = versions[0].begin_ts
    def scan(self, txn_id, start, end):
        ts = self.txns[txn_id]
        result = []
        for k in sorted(self.data.keys()):
            if start <= k < end:
                v = self.data[k].read(ts)
                if v is not None: result.append((k, v))
        return result
    def gc(self):
        """清理无活跃事务引用的旧版本"""
        min_active = min(self.txns.values()) if self.txns else float('inf')
        for key in self.data:
            self.data[key].versions = [v for v in self.data[key].versions if v.end_ts >= min_active or v.end_ts == float('inf')]
```

> 关键验证点：事务2在事务3提交前看不到事务3的修改（快照隔离）；并发写同一 key→先提交者成功、后提交者冲突失败；WAL 恢复（需另实现）；旧版本 GC。

### X4 分布式 MapReduce 框架（关键骨架）

```python
import threading, hashlib, queue
from collections import defaultdict
from dataclasses import dataclass

@dataclass
class MapTask: input_split: tuple; status: str = "pending"; result: list = None; node: int = -1

class MapReduceCluster:
    def __init__(self, node_count):
        self.node_count = node_count
        self.nodes = [{"alive": True, "tasks": []} for _ in range(node_count)]
        self.completed_maps = {}  # task_id -> result（持久化）
        self.job_stats = {}
    def run(self, job_name, input_data, mapper, reducer, num_reducers, combiner=None, partitioner=None):
        if partitioner is None:
            partitioner = lambda key, n: int(hashlib.md5(str(key).encode()).hexdigest(), 16) % n
        # Map 阶段
        map_outputs = [defaultdict(list) for _ in range(num_reducers)]
        for split in input_data:
            key, value = split
            # 数据本地性：优先在数据所在节点执行
            pairs = mapper(key, value)
            # Combiner 本地预聚合
            if combiner:
                grouped = defaultdict(list)
                for k, v in pairs: grouped[k].append(v)
                pairs = []
                for k, vs in grouped.items():
                    for k2, v2 in combiner(k, vs): pairs.append((k2, v2))
            for k, v in pairs:
                p = partitioner(k, num_reducers)
                map_outputs[p][k].append(v)
        # Shuffle：map_outputs 已经按 partition 分好
        # Reduce 阶段
        result = {}
        for p in range(num_reducers):
            for k, vs in map_outputs[p].items():
                for k2, v2 in reducer(k, vs): result[k2] = v2
        self.job_stats[job_name] = {"map_tasks": len(input_data), "reduce_tasks": num_reducers}
        return result
    def kill_node(self, n): self.nodes[n]["alive"] = False
    def get_job_stats(self, name): return self.job_stats.get(name)
```

> 关键验证点：Word Count 结果正确；Worker 失败重试结果不变；Combiner 减少 shuffle；自定义 Partitioner 正确分区。

### X5 Java 分布式秒杀系统（关键骨架）

```java
public class SeckillService {
    private final RedisTemplate<String, String> redis;
    private final DBTemplate db;
    private final MQProducer mq;
    private final RiskClient risk;
    // 防刷: 用户限购 + IP 频控
    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 1. 风控前置（黑名单、频控、限购）
        if (risk.isBlocked(userId) || !risk.checkRate(userId, "seckill", 1, 1)) {
            return SeckillResult.fail("风控拦截");
        }
        // 2. 用户限购（幂等 key = activity:user 防重）
        String limitKey = "seckill:limit:" + activityId + ":" + userId;
        Long bought = redis.opsForValue().increment(limitKey, qty);
        if (bought > MAX_PER_USER) {
            redis.opsForValue().increment(limitKey, -qty);  // 回滚
            return SeckillResult.fail("超过限购");
        }
        // 3. Redis Lua 原子预扣库存（防超卖）
        String stockKey = "seckill:stock:" + skuId;
        Long remain = redis.execute(DEDUCT_LUA, List.of(stockKey), List.of(String.valueOf(qty)));
        if (remain == null || remain < 0) {
            redis.opsForValue().increment(limitKey, -qty);  // 回滚限购
            return SeckillResult.fail("售罄");
        }
        // 4. 生成订单 + 异步落库（幂等消费）
        String orderId = UUID.randomUUID().toString();
        String idempotentKey = "seckill:order:" + activityId + ":" + userId;
        if (!redis.opsForValue().setIfAbsent(idempotentKey, orderId, Duration.ofMinutes(30))) {
            // 幂等: 已下过单
            redis.opsForValue().increment(stockKey, qty);  // 归还库存
            redis.opsForValue().increment(limitKey, -qty);
            return SeckillResult.fail("重复下单");
        }
        // 5. MQ 异步落库
        mq.send("seckill.order.create", new OrderMsg(orderId, userId, skuId, qty, activityId, idempotentKey));
        return SeckillResult.queueing(orderId);
    }
    // 支付成功 -> 真扣 DB 库存
    public void onPaid(String orderId) {
        Order o = db.getOrder(orderId);
        db.deductStock(o.getSkuId(), o.getQty());  // DB 真扣
        db.markPaid(orderId);
    }
    // 超时未支付 -> 回滚 Redis 库存 + 取消订单
    @Scheduled(fixedDelay = 60000)
    public void cancelExpired() {
        for (Order o : db.listExpired(15, TimeUnit.MINUTES)) {
            redis.opsForValue().increment("seckill:stock:" + o.getSkuId(), o.getQty());
            redis.delete("seckill:limit:" + o.getActivityId() + ":" + o.getUserId());
            db.cancelOrder(o.getId());
        }
    }
    // 对账: Redis vs DB
    @Scheduled(cron = "0 */10 * * * ?")
    public void reconcile() {
        for (Long skuId : db.listSkus()) {
            long redisStock = Long.parseLong(redis.opsForValue().get("seckill:stock:" + skuId));
            long dbStock = db.getStock(skuId);
            if (redisStock != dbStock) alert("库存不平 sku=" + skuId);
        }
    }
    // 降级: Redis 挂了走 DB 兜底
    public SeckillResult degrade(Long skuId, Long userId, int qty) {
        return db.deductStockAtomic(skuId, qty) ? SeckillResult.ok() : SeckillResult.fail("售罄");
    }
}
```

> 关键验证点：不超卖（Lua 原子）、不少卖（对账）、防刷（限购+频控+风控）、幂等（用户+活动 key）、回滚（取消归还）、热点分片（stock:sku:0..9）、限流（Sentinel）、降级（DB 兜底）。

### X6 Spark 大规模 ETL（关键代码）

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import *

spark = (SparkSession.builder.appName("etl")
    .config("spark.sql.shuffle.partitions", "400")
    .config("spark.sql.files.maxPartitionBytes", "128MB")
    .getOrCreate())

# 监控累加器
sc = spark.sparkContext
bad_records = sc.accumulator(0)
dup_count = sc.accumulator(0)

raw = spark.read.text("hdfs:///data/raw/2024-01-01/*.json.gz")

# 1. 解析 JSON 容错（坏数据不影响整体）
parsed = (raw
    .select(F.from_json(F.col("value"), "struct<user_id:string,event_id:string,ts:string,device:string,event_type:string>").alias("j"))
    .filter("j is not null"))
bad_records += raw.count() - parsed.count()  # 脏数据计数

# 2. 字段标准化
cleaned = (parsed.select("j.*")
    .withColumn("ts", F.to_timestamp("ts"))          # 时间戳转 UTC
    .withColumn("user_id", F.trim("user_id"))
    .withColumn("device", F.when(F.col("device").isin("iPhone","iOS"), "iOS")
                           .when(F.col("device").isin("Android","android"), "Android")
                           .otherwise("Other")))

# 3. 去重（同 user+event+5秒内算重复）
window = Window.partitionBy("user_id", "event_id").orderBy("ts")
dedup = (cleaned.withColumn("rn", F.row_number().over(window))
    .filter("rn = 1").drop("rn"))

# 4. 维度关联（广播小表）
dim_user = spark.read.parquet("hdfs:///data/dim/dim_user")
enriched = dedup.join(F.broadcast(dim_user), "user_id", "left")

# 5. 数据倾斜处理（热点 user_id 加盐）
hot_users = ["guest", "test"]
df_normal = enriched.filter(~F.col("user_id").isin(hot_users))
df_hot = enriched.filter(F.col("user_id").isin(hot_users))
df_hot_salted = (df_hot.withColumn("salt", (F.rand()*10).cast("int"))
    .withColumn("user_id_salted", F.concat("user_id", F.lit("_"), "salt")))
result = df_normal.unionByName(df_hot_salted.drop("salt"))

# 6. 写出 Parquet 分区表（幂等：mode overwrite 分区覆盖）
(result.write
    .partitionBy("event_type")
    .mode("overwrite")
    .parquet("hdfs:///data/dw/2024-01-01/"))

# 7. 数据质量监控
print(f"bad_records={bad_records.value}, dup_count={dup_count.value}")
input_count = raw.count()
output_count = result.count()
assert abs(input_count - output_count - bad_records.value) < 100, "行数对账异常"
```

> 关键验证点：JSON 容错（坏数据隔离）、去重（窗口函数）、维度广播、倾斜加盐、Parquet 分区、幂等 overwrite、监控（脏数据计数 + 行数对账）。

### X7 Flink 实时数仓（关键骨架）

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.restart_strategy import RestartStrategies
from pyflink.datastream.functions import TwoPhaseCommitSinkFunction

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)
env.set_state_backend(RocksDBStateBackend("file:///ckpt", True))
env.set_restart_strategy(RestartStrategies.fixed_delay(3, 10000))

# 三主题
pv = env.from_source(kafka_pv, wm, "pv").map(json.loads)
click = env.from_source(kafka_click, wm, "click").map(json.loads)
order = env.from_source(kafka_order, wm, "order").map(json.loads)

# 1. 实时 UV/PV（每分钟）—— HLL 近似去重
uv_pv = (pv
    .filter(lambda e: e.get("ts") is not None)
    .assign_ts_and_wm("ts")
    .key_by(lambda e: e["page_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(PvUvAgg()))  # 内部用 HyperLogLog（DataSketches）去重 + count(*)

# 2. 实时 GMV（每分钟）
gmv = (order
    .key_by(lambda e: e["page_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .reduce(lambda a, b: {"page_id": a["page_id"], "gmv": a["gmv"] + b["amount"]}))

# 3. 实时 TopN 商品（每 10 分钟）—— 用 TopN 函数
topn_sql = """
  SELECT * FROM (
    SELECT product_id, gmv, ROW_NUMBER() OVER (PARTITION BY window_end ORDER BY gmv DESC) AS rnk
    FROM product_gmv
  ) WHERE rnk <= 10
"""

# 4. 漏斗：曝光->点击->加购->下单（CEP 或状态机）
from pyflink.cep import CEP, Pattern
funnel = (Pattern.begin("pv").where(lambda e: e["type"]=="pv")
          .followed_by("click").where(lambda e: e["type"]=="click")
          .within(Time.minutes(30)))
funnel_alerts = CEP.pattern(user_events.key_by(lambda e: e["user_id"]), funnel)
funnel_alerts.select(lambda p: {"funnel": "pv_click", "user_id": list(p.values())[0][0]["user_id"]}).print()

# 5. 双流 JOIN 乱序：interval join（曝光+点击匹配，点击在曝光后 0~5 分钟）
matched = (pv.key_by(lambda e: e["user_id"])
    .interval_join(click.key_by(lambda e: e["user_id"]))
    .between(Time.minutes(0), Time.minutes(5))
    .process(MatchFunc()))

# 6. 大屏 1 秒延迟：Redis 增量更新 + 异步刷新
class RedisSink(TwoPhaseCommitSinkFunction):
    def begin_transaction(self): return {"updates": []}
    def invoke(self, tx, v, ctx): tx["updates"].append(v)
    def pre_commit(self, tx): redis_pipeline(tx["updates"], commit=False)
    def commit(self, tx): redis_pipeline_commit(tx["updates"])

uv_pv.add_sink(RedisSink())  # 大屏读 Redis
env.execute("realtime_dw")
```

> 关键验证点：多流 JOIN（interval join + watermark + allowed lateness）、HLL 近似去重 / Bitmap 精确去重、TopN、漏斗 CEP、2PC sink Exactly-Once、大屏 1 秒延迟（Redis 增量 + 异步刷）。

### X8 SQL 复杂报表与对账引擎

**对账常见漏洞清单**：
1. **口径不一致**：订单按下单时间、支付按支付时间、结算按结算时间，三者跨天归属不同。
2. **NULL 漏统计**：`COUNT(col)` 忽略 NULL，`SUM(col)` 也忽略 NULL（但应明确是否要算 0）。
3. **笛卡尔积放大**：多 1:N JOIN 导致金额重复累加。
4. **跨时区**：UTC vs 本地时间跨天。
5. **浮点精度**：`FLOAT` 求和误差。
6. **部分退款**：一笔订单多次退款，需按净额算。
7. **手续费/佣金/汇率链式精度**：中间 setScale 累积误差。

**修复 SQL（全程 DECIMAL + CTE + 窗口）**：

```sql
-- A. 每日交易总额（订单/支付/结算三套口径对比，按各自业务时间归属）
WITH order_daily AS (
  SELECT DATE(create_time) AS d, SUM(amount) AS order_total, COUNT(*) AS order_cnt
  FROM orders WHERE create_time >= '2024-01-01' AND create_time < '2024-02-01'
  GROUP BY DATE(create_time)
),
payment_daily AS (
  -- 净额 = 支付 - 退款（处理部分退款）
  SELECT DATE(pay_time) AS d,
    SUM(CASE WHEN type='PAY' THEN amount ELSE -amount END) AS payment_net,
    SUM(CASE WHEN type='PAY' THEN 1 ELSE 0 END) AS pay_cnt
  FROM payments WHERE pay_time >= '2024-01-01' AND pay_time < '2024-02-01'
  GROUP BY DATE(pay_time)
),
settlement_daily AS (
  SELECT DATE(settle_time) AS d,
    SUM(net_amount) AS settle_total   -- net = GMV - 手续费 - 退款 - 佣金（已在应用层算好存 DECIMAL）
  FROM settlements WHERE settle_time >= '2024-01-01' AND settle_time < '2024-02-01'
  GROUP BY DATE(settle_time)
)
SELECT o.d, o.order_total, p.payment_net, s.settle_total,
  o.order_total - p.payment_net AS order_pay_diff,   -- 订单 vs 支付差异
  p.payment_net - s.settle_total AS pay_settle_diff    -- 支付 vs 结算差异
FROM order_daily o
FULL JOIN payment_daily p ON o.d = p.d
FULL JOIN settlement_daily s ON COALESCE(o.d, p.d) = s.d
ORDER BY COALESCE(o.d, p.d);

-- B. 三套数据差异明细（多单/少单/金额不一致）
WITH all_orders AS (
  SELECT order_id, 'ORDER' AS src, amount, create_time FROM orders
  UNION ALL
  SELECT order_id, 'PAY' AS src,
    CASE WHEN type='PAY' THEN amount ELSE -amount END AS amount, pay_time
  FROM payments
  UNION ALL
  SELECT order_id, 'SETTLE' AS src, net_amount, settle_time FROM settlements
)
SELECT order_id,
  SUM(CASE WHEN src='ORDER' THEN amount END) AS order_amt,
  SUM(CASE WHEN src='PAY' THEN amount END) AS pay_amt,
  SUM(CASE WHEN src='SETTLE' THEN amount END) AS settle_amt
FROM all_orders
GROUP BY order_id
HAVING ABS(COALESCE(SUM(CASE WHEN src='ORDER' THEN amount END), 0)
         - COALESCE(SUM(CASE WHEN src='PAY' THEN amount END), 0)) > 0.01
   OR ABS(COALESCE(SUM(CASE WHEN src='PAY' THEN amount END), 0)
        - COALESCE(SUM(CASE WHEN src='SETTLE' THEN amount END), 0)) > 0.01;

-- C. 商户结算明细（GMV - 手续费 - 退款 - 佣金 = 应结，全程 DECIMAL(20,4)）
SELECT m.merchant_id, m.merchant_name,
  SUM(o.amount) AS gmv,
  SUM(o.amount * fee_rate) AS fee,           -- 手续费（DECIMAL 精确）
  SUM(CASE WHEN p.type='REFUND' THEN p.amount ELSE 0 END) AS refund,
  SUM(o.amount * commission_rate) AS commission,
  SUM(o.amount) - SUM(o.amount * fee_rate)
    - SUM(CASE WHEN p.type='REFUND' THEN p.amount ELSE 0 END)
    - SUM(o.amount * commission_rate) AS net_settle   -- 应结（最终 DECIMAL 精确）
FROM merchants m
JOIN orders o ON m.merchant_id = o.merchant_id
LEFT JOIN payments p ON o.order_id = p.order_id
WHERE o.create_time >= '2024-01-01' AND o.create_time < '2024-02-01'
GROUP BY m.merchant_id, m.merchant_name;

-- D. 异常告警（差异 > 0.01 元）
SELECT order_id, reason, diff_amount
FROM (
  SELECT order_id, 'order_pay_diff' AS reason,
    ABS(SUM(CASE WHEN src='ORDER' THEN amount END) - SUM(CASE WHEN src='PAY' THEN amount END)) AS diff_amount
  FROM all_orders GROUP BY order_id
  UNION ALL
  SELECT order_id, 'pay_settle_diff',
    ABS(SUM(CASE WHEN src='PAY' THEN amount END) - SUM(CASE WHEN src='SETTLE' THEN amount END))
  FROM all_orders GROUP BY order_id
) t WHERE diff_amount > 0.01;

-- E. 月度环比同比（LAG over 月维度）
WITH monthly AS (
  SELECT DATE_TRUNC('month', create_time) AS month,
    SUM(amount) AS monthly_gmv
  FROM orders
  WHERE create_time >= '2023-01-01'
  GROUP BY DATE_TRUNC('month', create_time)
)
SELECT month, monthly_gmv,
  LAG(monthly_gmv, 1) OVER (ORDER BY month) AS prev_month,           -- 上月（环比）
  LAG(monthly_gmv, 12) OVER (ORDER BY month) AS same_month_last_year, -- 去年同月（同比）
  (monthly_gmv - LAG(monthly_gmv, 1) OVER (ORDER BY month))
    / LAG(monthly_gmv, 1) OVER (ORDER BY month) AS mom_growth,        -- 环比增长率
  (monthly_gmv - LAG(monthly_gmv, 12) OVER (ORDER BY month))
    / LAG(monthly_gmv, 12) OVER (ORDER BY month) AS yoy_growth         -- 同比增长率
FROM monthly ORDER BY month;
```

> 关键点：全程 `DECIMAL(20,4)`；部分退款用 `CASE WHEN type='PAY' THEN amount ELSE -amount` 净额；跨天口径明确（用各自业务时间）；链式手续费/佣金乘法不提前 setScale；CTE + 窗口 `LAG` 实现环比同比。

---

# 知识点覆盖统计

| 领域 | 题号 | 数量 |
|---|---|---|
| **前端 (JS/TS)** | E1,E4,E6,E9,E16,M1,M2,M19,H2,H3,H4,H7,H20 | 13 |
| **Python** | E2,E3,E5,E7,E8,E15,E17,M3,M4,M5,M6,M7,M20,H1,H5,H6,H8,H11,H19,X1,X2,X3,X4 | 22 |
| **Java** | E10,E14,M8,M9,M10,M12,H9,H10,H18,X5 | 10 |
| **Spark** | E12,M15,M16,H14,H15,X6 | 6 |
| **Flink** | E13,M17,M18,H16,H17,X7 | 6 |
| **SQL** | E11,E18,M13,M14,H12,H13,X8 | 7 |
| **业务计算漏洞** | E9,E11,E18,M10,M11,M12,M13,M14,H9,H10,H11,H18,X8 | 13 |
| **数据结构/算法** | E1,E3,E5,E7,E14,E17,M5,M7,M8 | 9 |
| **并发/异步** | M1,M2,M3,M4,M8,M9,M12,H7,H9,X5 | 10 |
| **安全** | E8,E11,M20,H5 | 4 |

---

## 给 Code Agent 的最终提醒（再次强调）

- **严禁运行代码**：不要执行 `node`、`python`、`java`、`javac`、`spark-submit`、`flink run`、`psql`、`mysql`、`sqlite3`、`mvn`、`gradle` 等任何命令。
- 完成后仅做静态自查：通读代码、人工走查变量边界、推理逻辑。
- 用户本地未安装运行环境，运行会失败且浪费时间。
- 允许联网查资料，但不得抄袭受版权保护的整段代码。

---

*文档版本: v2.2 · 66题（含8道巨难题）· 覆盖前端/Python/Java/Spark/Flink/SQL/业务漏洞 · 2026-07-19*
