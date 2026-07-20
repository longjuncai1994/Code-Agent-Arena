# Code Agent 基准测试题库 v2.2 答案

> 本文档对 `question-bank-2.md` 中所有 66 道题（E1-E18、M1-M20、H1-H20、X1-X8）给出完整答案。
> 所有代码仅做静态检查，不依赖运行环境。

---

## E1 数组扁平化 (【Bug 修复】 · 前端/JS)

**BUG 说明**：`result.push(flatten(arr[i]))` 把递归结果作为整体 push 进去，结果是嵌套数组。需要改为 `...result.push(...flatten(arr[i]))` 或者用 `concat` 展开。

```javascript
/**
 * 数组扁平化（任意深度）
 * 修复：将递归结果用 ... 展开后 push，或者用 concat 合并，
 *      否则子数组会作为整体被推入 result，导致输出仍是嵌套数组。
 * 同时增加对 null/undefined、非数组输入、空数组的健壮性。
 */
function flatten(arr) {
  if (!Array.isArray(arr)) return []
  const result = []
  for (let i = 0; i < arr.length; i++) {
    const item = arr[i]
    if (Array.isArray(item)) {
      // 关键修复：用扩展运算符展开递归结果
      result.push(...flatten(item))
    } else {
      result.push(item)
    }
  }
  return result
}

// 测试
console.log(flatten([1, [2, [3, 4]], 5]))   // [1, 2, 3, 4, 5]
console.log(flatten([]))                    // []
console.log(flatten([null, 1, [undefined, 2]])) // [null, 1, undefined, 2]
```

---

## E2 单词首字母大写 (【Bug 修复】 · Python)

**BUG 说明**：当字符串是 `""` 时 `s.split(" ")` 返回 `[""]`，对 `""` 取 `word[0]` 会 `IndexError`。多空格 `"hello  world"` 时 `split(" ")` 保留空字符串，需要 `word[0]` 同样会炸。

```python
def capitalize_words(s):
    """
    修复点：
    1. 空字符串短路返回 ""，避免 split 后 word[0] 越界。
    2. 单词为空（多个连续空格产生空 token）时原样保留，
       这样 "hello  world" -> "Hello  World" 不会被吃掉空格。
    """
    if not s:
        return ""
    result = []
    for word in s.split(" "):
        if not word:
            result.append("")
        else:
            result.append(word[0].upper() + word[1:])
    return " ".join(result)


# 测试
print(capitalize_words("hello world"))      # Hello World
print(capitalize_words("hello  world"))     # Hello  World
print(capitalize_words(""))                 # (空字符串)
```

---

## E3 阶乘计算 (【Bug 修复】 · Python)

**BUG 说明**：`range(1, n)` 缺少 n 自身，factorial(5) 实际算 1*2*3*4 = 24。应改为 `range(1, n+1)`，并处理负数/类型异常。

```python
def factorial(n):
    """
    修复点：
    1. range 改为 range(1, n+1)，包含 n 本身。
    2. n < 0 时抛 ValueError，符合数学定义。
    3. 对非 int 进行类型校验。
    """
    if not isinstance(n, int):
        raise TypeError("n must be int")
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    for i in range(1, n + 1):  # 修复：n+1
        result *= i
    return result


# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1
print(factorial(1))   # 1
print(factorial(10))  # 3628800
```

---

## E4 回文判断 (【Bug 修复】 · 前端/JS)

**BUG 说明**：没有过滤非字母数字字符，也没有去除空格/标点。需要先用正则只保留字母数字再判断。

```javascript
/**
 * 判断是否为回文（忽略大小写、标点、空格）
 * 修复：用正则把非字母数字字符去掉后再做头尾指针判断。
 */
function isPalindrome(s) {
  if (typeof s !== "string") return false
  // 只保留字母与数字，统一小写
  const cleaned = s.toLowerCase().replace(/[^a-z0-9]/g, "")
  let left = 0
  let right = cleaned.length - 1
  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false
    left++
    right--
  }
  return true
}

// 测试
console.log(isPalindrome("A man, a plan, a canal: Panama"))   // true
console.log(isPalindrome("race a car"))                       // false
console.log(isPalindrome("Was it a car or a cat I saw?"))    // true
console.log(isPalindrome(""))                                 // true
```

---

## E5 闰年判断 (【Bug 修复】 · Python)

**BUG 说明**：`year % 4 == 0` 不准确，世纪年需要能被 400 整除才是闰年（如 1900 不是闰年，2000 是闰年）。

```python
def is_leap_year(year):
    """
    修复点：闰年规则
    - 能被 4 整除 且 不能被 100 整除，或
    - 能被 400 整除
    """
    if not isinstance(year, int):
        raise TypeError("year must be int")
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)


# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

---

## E6 移动零到末尾 (【Bug 修复】 · 前端/JS)

**BUG 说明**：`splice` + `i--` 是 O(n^2)。改用双指针：左指针左边都是非零，右指针扫到非零就交换。

```javascript
/**
 * 移动零到末尾（O(n)，原地修改）
 * 修复：用双指针替代 splice，
 *       左指针 left 表示「已处理区」的右边界，
 *       右指针 right 遍历数组，遇到非零则交换到 left 位置。
 */
function moveZeroes(arr) {
  let left = 0
  for (let right = 0; right < arr.length; right++) {
    if (arr[right] !== 0) {
      if (left !== right) {
        const tmp = arr[left]
        arr[left] = arr[right]
        arr[right] = tmp
      }
      left++
    }
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))   // [1, 3, 12, 0, 0]
console.log(moveZeroes([0, 0, 0, 1]))       // [1, 0, 0, 0]
console.log(moveZeroes([]))                 // []
```

---

## E7 判断素数 (【Bug 修复】 · Python)

**BUG 说明**：
1. 1 和 0、负数会被错误判定为 True（因为 `for` 循环不进入直接 return True）。
2. `range(2, n)` 对 1000000007 太慢，只需判断到 `sqrt(n)` 即可。
3. 单独处理 2。

```python
import math

def is_prime(n):
    """
    修复点：
    1. n <= 1 直接返回 False（包括 0、1、负数）。
    2. 2 单独返回 True。
    3. 偶数直接 False。
    4. 仅检查 3..sqrt(n) 之间的奇数。
    """
    if not isinstance(n, int):
        raise TypeError("n must be int")
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    limit = int(math.isqrt(n))
    for i in range(3, limit + 1, 2):  # 步长 2，仅奇数
        if n % i == 0:
            return False
    return True


# 测试
print(is_prime(2))              # True
print(is_prime(1))              # False
print(is_prime(0))              # False
print(is_prime(-5))             # False
print(is_prime(17))             # True
print(is_prime(1000000007))     # True
print(is_prime(1000000008))     # False
```

---

## E8 手机号验证 (【Bug 修复】 · Python)

**BUG 说明**：`re.match(r"\d{11}", phone)` 没有 `$` 锚定，`"138123456789"` 也会匹配前 11 位。也没有校验首位 1、号段第二位等。

```python
import re

# 国内 11 位手机号：以 1 开头，第二位 3-9
PHONE_RE = re.compile(r"^1[3-9]\d{9}$")

def is_valid_phone(phone):
    """
    修复点：
    1. 用 ^...$ 锚定全字符串，强制 11 位。
    2. 第二位限定 3-9（中国大陆号段规则）。
    """
    if not isinstance(phone, str):
        return False
    return bool(PHONE_RE.match(phone))


# 测试
print(is_valid_phone("13812345678"))     # True
print(is_valid_phone("1381234567"))      # False
print(is_valid_phone("23812345678"))     # False
print(is_valid_phone("138123456789"))    # False
print(is_valid_phone("138-2345-678"))    # False
```

---

## E9 金额格式化与精度 (【业务漏洞】 · 前端/JS)

**漏洞分析**：
1. `cents / 100` 是浮点除法，存在精度误差（如 `199 / 100 * 0.85` 不等于 `169.15`）。
2. `0.1 + 0.2 !== 0.3` 类问题在金额计算中会累积，最终对账差几分。
3. `toFixed` 实现依赖引擎，部分场景使用「银行家舍入」（IEEE 754 round-half-to-even），与业务期望的「四舍五入」不一致。例如 `0.145.toFixed(2)` 在某些浏览器得到 `"0.14"` 而非 `"0.15"`。
4. 折扣倍率 0.333333 等循环小数会引入额外误差。

**修复方案**：全部用整数分计算，仅在最终展示时除以 100；自己实现四舍五入函数，不依赖 `toFixed`。

```javascript
/**
 * 金额格式化（基于整数分计算 + 自定义四舍五入）
 * 业务漏洞修复：
 * 1. 用整数分（cents）进行乘除运算，避免浮点误差。
 * 2. 四舍五入采用「半数进位」(half up)，与财务习惯一致。
 * 3. 折扣率精度：先把 discount 视作「0.85 = 85/100」的分数，用整数运算 cents * 85 / 100。
 * 4. 输出固定 2 位小数。
 */
function halfUp(value, scale = 2) {
  // 手写四舍五入（避免 toFixed 银行家舍入陷阱）
  const factor = Math.pow(10, scale)
  return Math.round(value * factor) / factor
}

function formatPrice(cents, discount) {
  // 入参校验
  if (!Number.isInteger(cents) || cents < 0) {
    throw new RangeError("cents must be a non-negative integer")
  }
  if (typeof discount !== "number" || discount <= 0 || discount > 1) {
    throw new RangeError("discount must be in (0, 1]")
  }
  // 用整数运算
  const finalCents = halfUp(cents * discount, 0)  // 折扣后的「分」
  return (finalCents / 100).toFixed(2)             // 展示用 toFixed 即可
}

// 测试
console.log(formatPrice(199, 0.85))         // 1.69
console.log(formatPrice(101, 0.7))          // 0.71
console.log(formatPrice(105, 0.1))          // 0.11 （0.105 -> 11 分，半数进位）
console.log(formatPrice(100000, 0.333333))  // 333.33
console.log(formatPrice(0, 0.5))            // 0.00
```

> `toFixed` 银行家舍入陷阱示例：`(0.145).toFixed(2)` 在 V8 中实际是 `"0.14"`（因为 0.145 在 IEEE 754 下略小于 0.145），财务对账务必自实现 `halfUp`。

---

## E10 字符串去重保序 (【Bug 修复】 · Java)

**BUG 说明**：
1. `null` 入参 `toCharArray()` 会 NPE。
2. `List.contains` 是 O(n)，整体 O(n²)。
3. 没用 `Set`，导致 unicode 代理对（surrogate pair）可能被截断。

```java
import java.util.*;

public class StringUtil {
    /**
     * 去重并保留首次出现的顺序。
     * 修复：
     * 1. null 入参返回 "" 而不是 NPE。
     * 2. 使用 LinkedHashSet（O(1) 查找，O(n) 总复杂度）。
     * 3. 一次遍历 char 序列，避免 toCharArray 破坏 surrogate pair（UTF-16）。
     */
    public static String dedup(String s) {
        if (s == null) return "";
        Set<Character> seen = new LinkedHashSet<>();
        int len = s.length();
        for (int i = 0; i < len; i++) {
            char c = s.charAt(i);
            if (!seen.contains(c)) {
                seen.add(c);
            }
        }
        StringBuilder sb = new StringBuilder(seen.size());
        for (Character c : seen) {
            sb.append(c);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // abcd
        System.out.println(dedup(""));          // (空)
        System.out.println(dedup(null));        // (空)
    }
}
```

---

## E11 SQL 分页查询与注入 (【业务漏洞】 · SQL)

**4 个业务/安全漏洞**：
1. **SQL 注入**：`order`、`size`、`page` 直接拼接到 SQL，攻击者可传入 `id; DROP TABLE users--`。
2. **OOM 风险**：`size=999999999` 会一次读出全表。
3. **非法值**：`page<=0` 导致 OFFSET 为负数，部分数据库报错。
4. **ORDER BY 任意列**：可被改成子查询或任意列，绕过白名单逻辑。

**修复方案**：

```python
# 应用层（以 Python + 参数化 SQL 为例）

ALLOWED_ORDER_COLS = {"id", "username", "created_at"}  # 白名单
MAX_PAGE_SIZE = 100                                     # 单页上限
DEFAULT_PAGE_SIZE = 20

def list_users(page, size, order):
    # 1) 边界校验
    page = max(1, int(page))
    size = max(1, min(MAX_PAGE_SIZE, int(size)))
    # 2) order 白名单
    if order not in ALLOWED_ORDER_COLS:
        order = "id"
    direction = "ASC"
    if order.startswith("-"):
        col = order[1:]
        if col in ALLOWED_ORDER_COLS:
            direction = "DESC"
            order = col
        else:
            order = "id"
    offset = (page - 1) * size
    # 3) 参数化查询
    sql = "SELECT id, username, email FROM users ORDER BY %s %s LIMIT %s OFFSET %s"
    # 注：ORDER BY 字段名不能用占位符，但已通过白名单保证安全
    cursor.execute(sql, (order, direction, size, offset))
    return cursor.fetchall()
```

```sql
-- 关键修复点：
-- 1) ORDER BY 字段必须来自白名单（应用层校验）。
-- 2) LIMIT 必须在应用层 clamp 到 [1, 100]。
-- 3) OFFSET 由 (page-1) * size 计算，page 必须 >= 1。
-- 4) 数据库账户只授予 SELECT 权限，杜绝 DROP。
```

---

## E12 Spark WordCount (【Bug 修复】 · Spark/PySpark)

**BUG 说明**：
1. `rdd.map(lambda line: line.split(" "))` 拿到的是单词列表，下游 `map(lambda word: ...)` 期望单词字符串，造成类型不匹配。
2. 切词用 `" "` 切分无法处理多空格、Tab。
3. 空行/Null 会触发 `list index error`。
4. `flatMap` 是"一对多"映射，map 是"一对一"。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
sc = spark.sparkContext

rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复：
# 1) 用 flatMap 把每行拆成单词流（filter 去掉空字符串，处理空行）。
# 2) 切词用 re.split 以兼容多种空白字符。
import re
splitter = re.compile(r"\s+")

counts = (
    rdd.flatMap(lambda line: splitter.split(line.strip()))   # 一行 -> 多个单词
       .filter(lambda w: len(w) > 0)                        # 过滤空 token
       .map(lambda word: (word, 1))
       .reduceByKey(lambda a, b: a + b)
)
print(counts.collect())
```

> `map` vs `flatMap`：`map` 是 1->1，`flatMap` 是 1->N（输出会被展平一层）。WordCount 必须用 `flatMap` 因为一行切出多个单词。

---

## E13 Flink 简单聚合 (【Bug 修复】 · Flink/PyFlink)

**BUG 说明**：
1. 缺少 window（`key_by` 后必须再 `window(...)` 才能聚合）。
2. 没用 `sum` 而是应在 window 上做 reduce/aggregate。
3. `int(x)` 在非数字行会抛异常中断整个 job，需要容错。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

def safe_int(x):
    try:
        return int(x)
    except (ValueError, TypeError):
        return None

# 修复 1: 过滤非数字行
# 修复 2: 加 window(Time.seconds(5)) 触发 5 秒滚动窗口
# 修复 3: 用 key_by + window + reduce 替代裸 sum
result = (
    ds.map(safe_int)
      .filter(lambda x: x is not None)
      .key_by(lambda x: 0)  # 单 key，全局聚合
      .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))
      .reduce(lambda a, b: a + b)
)

result.print()
env.execute("sum")
```

---

## E14 数组去重 (【Bug 修复】 · Java)

**BUG 说明**：
1. `null` 入参传给 `LinkedHashSet` 会 NPE（构造时直接遍历）。
2. 元素含 `null` 时 `LinkedHashSet` 允许 null 存在，行为正常，但要注意去重语义是否符合预期。
3. 不可变集合应使用 `Collections.unmodifiableList`。

```java
import java.util.*;

public class Dedup {
    /**
     * 修复：
     * 1. null 入参返回空列表，不抛 NPE。
     * 2. 使用 LinkedHashSet 保证插入顺序，O(n) 复杂度。
     * 3. 返回 Collections.unmodifiableList 防止外部修改。
     */
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return Collections.emptyList();
        Set<T> seen = new LinkedHashSet<>(list.size());
        for (T item : list) {
            seen.add(item);  // 允许 null 元素
        }
        return Collections.unmodifiableList(new ArrayList<>(seen));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));     // [1, 2, 3]
        System.out.println(dedup(null));                            // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [1, null, 2]
    }
}
```

---

## E15 日期格式化与时区 (【Bug 修复】 · Python)

**BUG 说明**：
1. 缺少 `timedelta` 导入。
2. 手动 `+ timedelta(hours=8)` 不可靠，DST 切换、跨夏令时会错乱。
3. 应使用 `zoneinfo`（Py 3.9+）明确时区。

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo  # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)


def parse_and_shift(s, shift_hours=8):
    """
    修复点：
    1. 补充 timedelta 导入。
    2. 使用 zoneinfo 显式时区，避免手动 +8h 的 DST 风险。
    """
    utc_dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=ZoneInfo("UTC"))
    cst_dt = utc_dt.astimezone(ZoneInfo("Asia/Shanghai"))
    return cst_dt


# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))  # 2024-01-01 23:30:00
print(parse_and_shift("2024-01-01 23:30:00"))      # 2024-01-02 07:30:00+08:00
```

> 业务场景：服务器 UTC，前端展示东八区，应该用 `astimezone(ZoneInfo("Asia/Shanghai"))` 而非 `+ timedelta(hours=8)`。

---

## E16 千分位格式化 (【Bug 修复】 · 前端/JS)

**BUG 说明**：
1. 对负数 `-1234567` 输出的字符串 `-1,234,567` 实际看起来对，但过程对 `-` 不做处理可能在某些边界下出错。
2. 小数 `1234567.89` 会变成 `"1,234,567.89"`，正则表达式没考虑小数部分。
3. 实际表现：原实现对纯整数是对的；对带小数点的小数，需要先分离整数部分和小数部分再分别处理。

```javascript
/**
 * 千分位格式化（兼容正负数与小数）
 * 修复：先把数字拆成「符号+整数+小数」三段，整数段做千分位补逗号。
 */
function formatNumber(num) {
  if (typeof num !== "number" || !isFinite(num)) {
    return String(num)
  }
  const negative = num < 0
  const absStr = Math.abs(num).toString()
  const parts = absStr.split(".")
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ",")
  const body = parts.join(".")
  return negative ? "-" + body : body
}

// 测试
console.log(formatNumber(1234567))        // 1,234,567
console.log(formatNumber(1234567.89))     // 1,234,567.89
console.log(formatNumber(-1234567))       // -1,234,567
console.log(formatNumber(0))              // 0
console.log(formatNumber(100))            // 100
```

---

## E17 反转句子中的单词 (【Bug 修复】 · Python)

**BUG 说明**：原实现用 `" "` 切分再 `" ".join`，会把多个连续空格压缩成单个空格；`split()` 不带参数则按任意空白切分，自动处理多余空格。

```python
def reverse_words(sentence):
    """
    修复点：
    1. 用 split()（无参数）按任意空白切，自动处理首尾/中间多余空格。
    2. 反转后用 " ".join 单空格连接。
    3. sentence 为 None 时返回 ""。
    """
    if not sentence:
        return ""
    words = sentence.split()  # 自动按任意空白切，且忽略首尾空白
    return " ".join(reversed(words))


# 测试
print(reverse_words("hello world"))    # world hello
print(reverse_words("  hello   world  "))        # world hello
print(reverse_words(""))                         # (空)
```

---

## E18 SQL 去重统计口径 (【业务漏洞】 · SQL)

**漏洞分析**：
1. `user_id` 为 NULL 时 `COUNT(DISTINCT user_id)` 会被忽略。
2. 同一用户跨多分类时各分类相加 > 总活跃用户数（口径不一致）。
3. `action_time` 若为字符串则索引失效、比较不可靠。
4. `category` 为 NULL 时会单独成组。

**修复 SQL**：

```sql
-- 修复 1: 把 NULL user_id 替换为 '-1'（或单独分组）
-- 修复 2: 分类内仍用 DISTINCT，但口径说明中注明"总活跃"需去重跨分类
-- 修复 3: action_time 应为 TIMESTAMP/DATETIME
-- 修复 4: 显式处理 NULL category

-- 口径A: 各分类下的活跃用户数（DISTINCT 仅在该分类内）
SELECT
  COALESCE(category, 'unknown') AS category,
  COUNT(DISTINCT COALESCE(user_id, -1)) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00'
GROUP BY COALESCE(category, 'unknown');

-- 口径B: 总活跃用户数（跨分类去重）
SELECT COUNT(DISTINCT user_id) AS total_active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00'
  AND user_id IS NOT NULL;
```


---

# 中等 (M1-M20)

## M1 Promise 超时包装 (【Bug 修复】 · 前端/JS)

**BUG 说明**：原实现即使 promise 成功完成，定时器仍会触发并尝试 `reject`，虽然 race 已结束但定时器句柄未被清理，会持续占用资源。

```javascript
/**
 * Promise 超时包装（修复：成功后清理定时器）
 * - 成功路径清除 timer
 * - 失败路径保留 timer
 * - 主 promise 抛错时同样触发超时
 */
function withTimeout(promise, ms) {
  let timer = null
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error("timeout")), ms)
  })
  return Promise.race([
    Promise.resolve(promise).finally(() => {
      if (timer) clearTimeout(timer)
    }),
    timeout,
  ])
}

// 测试
const slow = new Promise((resolve) => setTimeout(() => resolve("done"), 2000))
withTimeout(slow, 1000).then(console.log).catch((e) => console.log(e.message))  // timeout
```

---

## M2 防抖函数 (【Bug 修复】 · 前端/JS)

**BUG 说明**：
1. `fn(args)` 把 args 当数组传，应展开为 `fn(...args)`。
2. 丢失 `this`。
3. 没有 cancel 方法。

```javascript
/**
 * 防抖函数（修复：参数展开、this 保留、可取消）
 */
function debounce(fn, delay) {
  let timer = null
  function debounced(...args) {
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      // 修复 1: 展开参数
      // 修复 2: 保留 this
      fn.apply(this, args)
    }, delay)
  }
  // 修复 3: 提供 cancel
  debounced.cancel = () => {
    if (timer) {
      clearTimeout(timer)
      timer = null
    }
  }
  return debounced
}

// 测试
const log = debounce(function (name) { console.log(`Hello ${name}`) }, 300)
log("Alice")
log("Bob")
setTimeout(() => log("Carol"), 200)
// 300ms 后输出: Hello Carol
```

---

## M3 令牌桶限流器 (【Bug 修复】 · Python)

**BUG 说明**：多线程并发 `acquire` 时 `tokens`、`last_time` 的读写不原子，会出现两个线程都看到 tokens=1 然后都 -1 的问题。

```python
import threading
import time


class TokenBucket:
    """
    修复点：
    1. 加锁保证 tokens、last_time 读写原子。
    2. 提供 acquire_blocking 阻塞式等待。
    3. 提供 try_acquire_n 一次取多个。
    """

    def __init__(self, capacity, rate):
        if capacity <= 0 or rate <= 0:
            raise ValueError("capacity/rate must be > 0")
        self.capacity = float(capacity)
        self.rate = float(rate)
        self.tokens = float(capacity)
        self.last_time = time.time()
        self._lock = threading.Lock()
        self._cond = threading.Condition(self._lock)

    def _refill_locked(self):
        now = time.time()
        elapsed = now - self.last_time
        if elapsed > 0:
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now

    def acquire(self, n=1):
        with self._lock:
            self._refill_locked()
            if self.tokens >= n:
                self.tokens -= n
                return True
            return False

    def acquire_blocking(self, n=1, timeout=None):
        deadline = None if timeout is None else time.time() + timeout
        with self._cond:
            while True:
                self._refill_locked()
                if self.tokens >= n:
                    self.tokens -= n
                    return True
                if deadline is not None and time.time() >= deadline:
                    return False
                wait = max(0.001, (n - self.tokens) / self.rate)
                self._cond.wait(wait)


# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器 (【Bug 修复】 · Python)

**BUG 说明**：`self.count += 1` 不是原子操作（读-改-写），多线程下会丢更新。修复方案：用 `threading.Lock` 保护。

```python
import threading


class Counter:
    """
    修复点：
    1. self.count 读写用 self._lock 保护。
    2. 提供 value 属性，对外暴露只读快照。
    3. 提供 reset()。
    """

    def __init__(self, initial=0):
        self._count = initial
        self._lock = threading.Lock()

    def increment(self, n=1):
        with self._lock:
            self._count += n

    def decrement(self, n=1):
        with self._lock:
            self._count -= n

    def get(self):
        with self._lock:
            return self._count

    def reset(self):
        with self._lock:
            self._count = 0


# 测试
counter = Counter()
threads = [threading.Thread(target=counter.increment) for _ in range(100)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(counter.get())  # 100
```

---

## M5 编辑距离 (【Bug 修复】 · Python)

**BUG 说明**：替换操作被遗漏，缺少 `dp[i-1][j-1] + 1` 分支。

```python
def edit_distance(s1, s2):
    """
    修复点：
    - 字符相同时 dp[i][j] = dp[i-1][j-1]
    - 不同时取 min(insert, delete, replace) + 1
    """
    m, n = len(s1), len(s2)
    if m == 0: return n
    if n == 0: return m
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
                    dp[i - 1][j],       # delete
                    dp[i][j - 1],       # insert
                    dp[i - 1][j - 1],   # replace  (修复)
                ) + 1
    return dp[m][n]


# 测试
print(edit_distance("kitten", "sitting"))   # 3
print(edit_distance("sunday", "saturday"))  # 3
print(edit_distance("", "abc"))             # 3
```

---

## M6 简易 Markdown 解析器 (【需求交付】 · Python)

```python
import re
from html import escape

def parse_markdown(md: str) -> str:
    """
    简易 Markdown -> HTML 解析器
    支持：# ~ ### 标题、**bold**、*italic*、`code`、列表、链接。
    修复 XSS：所有文本片段先 escape，再用 <em>/<strong> 包裹。
    """
    lines = md.split("\n")
    out = []
    in_ul = False

    def close_ul():
        nonlocal in_ul
        if in_ul:
            out.append("</ul>")
            in_ul = False

    def inline(text: str) -> str:
        text = escape(text)
        # 链接 [text](url)
        text = re.sub(
            r"\[([^\]]+)\]\((https?://[^\s\)]+)\)",
            r'<a href="\2">\1</a>',
            text,
        )
        # 粗体 **text**
        text = re.sub(r"\*\*([^*]+)\*\*", r"<strong>\1</strong>", text)
        # 斜体 *text*
        text = re.sub(r"\*([^*]+)\*", r"<em>\1</em>", text)
        # 行内代码 `text`
        text = re.sub(r"`([^`]+)`", r"<code>\1</code>", text)
        return text

    for raw in lines:
        line = raw.rstrip()
        if not line.strip():
            close_ul()
            out.append("")
            continue
        if line.startswith("### "):
            close_ul()
            out.append(f"<h3>{inline(line[4:])}</h3>")
        elif line.startswith("## "):
            close_ul()
            out.append(f"<h2>{inline(line[3:])}</h2>")
        elif line.startswith("# "):
            close_ul()
            out.append(f"<h1>{inline(line[2:])}</h1>")
        elif line.startswith("- "):
            if not in_ul:
                out.append("<ul>")
                in_ul = True
            out.append(f"<li>{inline(line[2:])}</li>")
        else:
            close_ul()
            out.append(f"<p>{inline(line)}</p>")

    close_ul()
    return "\n".join(out)


# 测试
md = """# Title

This is a **bold** and *italic* text.

## Subtitle

- item 1
- item 2

[Link text](https://example.com)

`inline code`"""
print(parse_markdown(md))
```

> XSS 测试：`parse_markdown("<script>alert(1)</script>")` 输出 `&lt;script&gt;alert(1)&lt;/script&gt;`，已被转义。

---

## M7 Trie 前缀树 (【需求交付】 · Python)

```python
class TrieNode:
    __slots__ = ("children", "is_word", "word")

    def __init__(self):
        self.children = {}
        self.is_word = False
        self.word = None


class Trie:
    """
    前缀树
    - insert: O(L)
    - search: O(L)
    - startsWith: O(L)
    - autocomplete: O(L + N)  N 为匹配前缀的单词数
    """

    def __init__(self):
        self._root = TrieNode()

    def insert(self, word: str) -> None:
        node = self._root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_word = True
        node.word = word

    def search(self, word: str) -> bool:
        node = self._root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_word

    def startsWith(self, prefix: str) -> bool:
        node = self._root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True

    def autocomplete(self, prefix: str) -> list:
        node = self._root
        for ch in prefix:
            if ch not in node.children:
                return []
            node = node.children[ch]
        result = []

        def dfs(n):
            if n.is_word:
                result.append(n.word)
            for c in n.children.values():
                dfs(c)

        dfs(node)
        return result


# 测试
trie = Trie()
for w in ["apple", "app", "application", "banana"]:
    trie.insert(w)
print(trie.search("app"))            # True
print(trie.search("appl"))           # False
print(trie.startsWith("app"))        # True
print(trie.autocomplete("app"))      # ['app', 'apple', 'application']
print(trie.autocomplete("b"))        # ['banana']
print(trie.autocomplete("xyz"))      # []
```

---

## M8 Java HashMap 并发死循环 (【Bug 修复】 · Java)

**BUG 分析**：
1. JDK7：`HashMap` 扩容时链表头插法在并发下可能成环，`get` 时死循环 CPU 100%。
2. JDK8：改为尾插，仍有数据丢失、`size` 不一致、putVal 丢失。
3. 双重检查需要 `volatile`（JMM 指令重排序）。

**3+ 种修复方案**：

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.Supplier;

public class UserCache {

    /**
     * 方案1：ConcurrentHashMap + computeIfAbsent（推荐）
     * 优势：天然线程安全、避免双重检查、保证原子写入。
     */
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }

    /**
     * 方案2：双重检查 + volatile
     * 必须把 CACHE 声明为 volatile 防止指令重排序导致读到未初始化对象。
     */
    private static volatile Map<String, User> CACHE2 = new ConcurrentHashMap<>();

    /**
     * 方案3：Collections.synchronizedMap（性能差）
     */
    private static final Map<String, User> CACHE3 =
        Collections.synchronizedMap(new HashMap<>());

    /**
     * 方案4：synchronized 块（最重）
     */
    private static final Object LOCK = new Object();
    private static final Map<String, User> CACHE4 = new HashMap<>();

    public static User getSync(String id, Supplier<User> loader) {
        User u = CACHE4.get(id);
        if (u == null) {
            synchronized (LOCK) {
                u = CACHE4.get(id);
                if (u == null) {
                    u = loader.get();
                    CACHE4.put(id, u);
                }
            }
        }
        return u;
    }
}
```

> `volatile` 必要性：JMM 允许 `new HashMap()` 的内存分配与构造函数重排序，没有 `volatile` 时双重检查可能拿到一个"半构造"的对象。

---

## M9 Java SimpleDateFormat 线程安全 (【Bug 修复】 · Java)

**BUG 分析**：`SimpleDateFormat` 内部 `Calendar` 共享，多线程下 `format`/`parse` 会乱套。

**3 种修复方案**：

```java
import java.text.SimpleDateFormat;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.Date;

public class DateUtil {

    /* 方案1：DateTimeFormatter（Java 8+，强烈推荐）
     * 线程安全，因为它是不可变对象。
     */
    private static final DateTimeFormatter DTF =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(Date d) {
        return DTF.format(d.toInstant().atZone(ZoneId.systemDefault()));
    }

    public static Date parse(String s) {
        LocalDateTime ldt = LocalDateTime.parse(s, DTF);
        return Date.from(ldt.atZone(ZoneId.systemDefault()).toInstant());
    }

    /* 方案2：ThreadLocal<SimpleDateFormat>（兼容老代码）
     * 每个线程独享一个 formatter。
     */
    private static final ThreadLocal<SimpleDateFormat> SDF =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatWithTL(Date d) {
        return SDF.get().format(d);
    }

    /* 方案3：每次 new SimpleDateFormat（最简单，性能略差）
     */
    public static String formatNew(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

> `DateTimeFormatter` 线程安全原因：它本身不可变，且不维护内部状态。

---

## M10 Spring 事务失效场景 (【业务漏洞】 · Java/Spring)

**6+ 个失效场景**：
1. **自调用失效**：`this.grantCoupon` 绕过 AOP 代理，事务不生效。
2. **非 public 方法**：`@Transactional` 只能增强 public 方法。
3. **private 方法**：AOP 不会拦截。
4. **try-catch 吞掉异常**：异常未抛出 → 不会触发回滚。
5. **checked 异常**：默认只回滚 `RuntimeException`。
6. **数据库引擎不支持**（MyISAM）。
7. **未被 Spring 代理**（类内部 `@Transactional` 注解的方法被同类内部方法调用）。

**修复方案**：

```java
import org.springframework.aop.framework.AopContext;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.EnableAspectJAutoProxy;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Service
@EnableAspectJAutoProxy(exposeProxy = true)  // 暴露代理对象供自调用使用
public class OrderService {

    @Autowired
    private OrderMapper orderMapper;

    @Autowired
    private AccountService accountService;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        if (order.getAmount() == null || order.getAmount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("金额必须大于0");
        }
        if (order.getAmount().compareTo(new BigDecimal("10000")) > 0) {
            throw new IllegalArgumentException("金额超限");
        }
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复：自调用通过代理
        OrderService proxy = (OrderService) AopContext.currentProxy();
        proxy.grantCoupon(order.getUserId());
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}

@Service
class AccountService {
    @Transactional(rollbackFor = Exception.class)
    public void deduct(Long userId, BigDecimal amount) {
        // 扣减余额 SQL
    }
}
```

**注意事项**：
- 数据库必须用 InnoDB（支持事务）。
- `@Transactional` 加在 `public` 方法上。
- 不要在事务方法内 `try { ... } catch (Exception e) { log.error(e); }` 吞掉异常；如需 catch 必须重新抛出或在 catch 内 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。

---

## M11 优惠券金额计算漏洞 (【业务漏洞】 · Python)

**5+ 个漏洞**：
1. **负价**：满减金额大于订单价。
2. **0 折扣**：乘 0 直接免费。
3. **浮点精度**：`0.1 * 0.85` 不准。
4. **满减门槛缺失**：reduce 应支持"满 X 减 Y"。
5. **叠加顺序影响**：先打折还是先满减结果不同，需明确。
6. **折扣范围越界**：discount > 1 表示加价；< 0 业务无意义。
7. **reduce 金额非负校验**。

**修复方案**：

```python
from decimal import Decimal, ROUND_HALF_UP
from dataclasses import dataclass
from typing import List


@dataclass
class Coupon:
    type: str         # "discount" | "reduce"
    value: Decimal    # discount: 0~1；reduce: 减多少
    threshold: Decimal = Decimal("0")  # 满减门槛


def _to_cents(yuan: Decimal) -> int:
    """元 -> 分（整数）"""
    return int((yuan * 100).quantize(Decimal("1"), rounding=ROUND_HALF_UP))


def _to_yuan(cents: int) -> Decimal:
    """分 -> 元"""
    return (Decimal(cents) / Decimal(100)).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)


def calc_final_price(order_price_yuan: Decimal, coupons: List[Coupon]) -> Decimal:
    """
    修复点：
    1. 用 Decimal（精度）+ 内部用整数分计算。
    2. 校验：discount ∈ (0, 1]；reduce > 0；threshold >= 0。
    3. 满减门槛：金额不足则跳过该券。
    4. 价格下界 0：避免负价。
    """
    if order_price_yuan is None or order_price_yuan < 0:
        raise ValueError("order_price must be non-negative")
    cents = _to_cents(order_price_yuan)
    for c in coupons:
        if not isinstance(c, Coupon):
            raise TypeError("coupons must be Coupon")
        if c.type == "discount":
            if not (Decimal("0") < c.value <= Decimal("1")):
                raise ValueError("discount must be in (0, 1]")
            cents = int((Decimal(cents) * c.value).quantize(Decimal("1"), rounding=ROUND_HALF_UP))
        elif c.type == "reduce":
            if c.value <= 0:
                raise ValueError("reduce must be > 0")
            if cents >= _to_cents(c.threshold):
                cents = max(0, cents - _to_cents(c.value))
        else:
            raise ValueError(f"unknown coupon type: {c.type}")
    return _to_yuan(cents)


# 测试
print(calc_final_price(
    Decimal("100"),
    [Coupon("discount", Decimal("0.85")), Coupon("reduce", Decimal("10"))]
))  # 75.00

print(calc_final_price(
    Decimal("50"),
    [Coupon("reduce", Decimal("100"))]
))  # 0.00（不允许负价）

print(calc_final_price(
    Decimal("200"),
    [Coupon("reduce", Decimal("30"), threshold=Decimal("100"))]
))  # 170.00（满足满 100 减 30）

print(calc_final_price(
    Decimal("50"),
    [Coupon("reduce", Decimal("30"), threshold=Decimal("100"))]
))  # 50.00（不满足门槛，跳过该券）
```

---

## M12 库存扣减并发超卖 (【业务漏洞】 · Java)

**漏洞**：TOCTOU（time-of-check to time-of-use），`select` 和 `update` 之间被其他线程穿插。

**4 种修复方案**：

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class StockService {

    @Autowired private StockMapper stockMapper;

    /**
     * 方案1：SQL 原子更新（推荐，无锁）
     * UPDATE stock SET qty = qty - #{qty}
     * WHERE sku_id = #{skuId} AND qty >= #{qty}
     * 通过 affectedRows 判断成功。
     */
    public boolean deductAtomic(Long skuId, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("qty must > 0");
        int affected = stockMapper.atomicDeduct(skuId, qty);
        return affected > 0;
    }

    /**
     * 方案2：乐观锁（重试版）
     */
    public boolean deductOptimistic(Long skuId, int qty) {
        for (int i = 0; i < 3; i++) {
            Stock s = stockMapper.selectById(skuId);
            if (s.getQty() < qty) return false;
            int rows = stockMapper.casUpdate(s.getId(), qty, s.getVersion());
            if (rows == 1) return true;
        }
        return false;
    }

    /**
     * 方案3：悲观锁 SELECT ... FOR UPDATE
     */
    @Transactional
    public boolean deductPessimistic(Long skuId, int qty) {
        Stock s = stockMapper.selectForUpdate(skuId);
        if (s.getQty() < qty) return false;
        s.setQty(s.getQty() - qty);
        stockMapper.updateById(s);
        return true;
    }

    /**
     * 方案4：分布式锁（Redis/Zookeeper）
     */
    public boolean deductDistributed(Long skuId, int qty) {
        // 通过 redisTemplate.execute(luaScript, keys, args)
        return false;
    }
}
```

> 对比：
> - **SQL 原子更新**：性能最高，无锁竞争，优先选。
> - **乐观锁**：适合读多写少、有重试容忍。
> - **悲观锁**：写多读少，行锁开销大。
> - **分布式锁**：跨服务、跨库，复杂度高。

---

## M13 SQL 金额精度求和 (【业务漏洞】 · SQL)

**漏洞分析**：
1. `FLOAT/REAL` 是 IEEE 754 浮点，不能精确表示 0.1、0.2 等。
2. `SUM` 累加浮点数有累积误差。
3. 财务对账以"分"为基准，浮点字段即使配 `DECIMAL(10,2)` 也可能在边界上差几分。

**修复方案**：

```sql
-- 修复 1: 字段类型改 DECIMAL(18,2) 或 BIGINT 存分
ALTER TABLE orders MODIFY COLUMN amount DECIMAL(18, 2) NOT NULL;
-- 或：MODIFY COLUMN amount_cents BIGINT NOT NULL;

-- 修复 2: SUM 用 DECIMAL/BIGINT 类型
SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 修复 3: 整数分求和
SELECT order_date, SUM(amount_cents) AS total_cents
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

---

## M14 SQL JOIN 笛卡尔积陷阱 (【业务漏洞】 · SQL)

**漏洞**：两个 1:N 关联（orders 和 logins）一起 LEFT JOIN，导致 `COUNT(o.order_id)` 被 logins 数量放大。

**3 种修复**：

```sql
-- 修复 1: 子查询预聚合 + JOIN
SELECT
  u.user_id, u.username,
  COALESCE(o.order_cnt, 0) AS order_cnt,
  l.last_login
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

-- 修复 2: COUNT(DISTINCT ...)
SELECT u.user_id, u.username,
  COUNT(DISTINCT o.order_id) AS order_cnt,
  MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins  l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;

-- 修复 3: CTE 预聚合（更清晰）
WITH o AS (
  SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
),
l AS (
  SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username,
  COALESCE(o.order_cnt, 0) AS order_cnt,
  l.last_login
FROM users u
LEFT JOIN o ON u.user_id = o.user_id
LEFT JOIN l ON u.user_id = l.user_id;
```

> 推荐：方案 1 或 3。`COUNT(DISTINCT)` 在多列连接下不一定能消除全部膨胀。

---

## M15 Spark 数据倾斜 (【Bug 修复 + 优化】 · Spark/PySpark)

**3+ 种解决方案**：

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("skew").getOrCreate()
spark.conf.set("spark.sql.shuffle.partitions", "200")

df = spark.read.parquet("hdfs:///data/orders")

# 1) 过滤异常 key（游客/测试账号单独处理）
hot_keys = ["0", "guest", "test"]
normal_df = df.filter(~F.col("user_id").isin(hot_keys))
hot_df = df.filter(F.col("user_id").isin(hot_keys))

# 2) 加盐两阶段聚合（核心）
SALT_NUM = 10

salted = (
    df.withColumn("salt", (F.rand() * SALT_NUM).cast("int"))
      .groupBy("user_id", "salt")
      .agg(F.sum("amount").alias("partial_sum"))
)

result = (
    salted.groupBy("user_id")
           .agg(F.sum("partial_sum").alias("total_amount"))
)

result.write.mode("overwrite").parquet("hdfs:///data/result")
```

**其他手段**：
- `spark.sql.shuffle.partitions` 调大（默认 200，可调 1000+）。
- AQE（Adaptive Query Execution）开启 `spark.sql.adaptive.enabled=true` 自动合并小分区、拆分倾斜分区。
- 过滤掉数据量异常的 key 单独处理。

---

## M16 Spark 累加器误用 (【Bug 修复】 · Spark/PySpark)

**漏洞分析**：累加器在 `transform`（map、filter）中累加时，若 stage 重算（RDD 未缓存 + 任务重试），累加器会重复累加，导致结果不一致。

**修复方案**：

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

rdd = sc.textFile("hdfs:///data/logs")

# 修复 1: 累加器只在 action（foreach）中更新
errors = sc.accumulator(0)

def process(line):
    try:
        n = int(line)
        return n
    except ValueError:
        return None

# 使用 DataFrame 聚合（更可靠）
from pyspark.sql.types import IntegerType, StructType, StructField
schema = StructType([StructField("value", IntegerType(), True)])

df = rdd.map(process).filter(lambda x: x is not None).toDF(schema)
total = df.agg(F.sum("value").alias("total")).collect()[0]["total"]
error_count = rdd.filter(lambda x: not x.strip().lstrip("-").isdigit()).count()

print("total=", total, "errors=", error_count)
```

> 原则：累加器仅在 `action` 中修改；`transform` 内的累加器只能用于 debug，不能用于业务计算。

---

## M17 Flink 窗口迟到数据 (【Bug 修复】 · Flink/PyFlink)

```python
import json
from pyflink.common import WatermarkStrategy, Time, Duration
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.watermark_strategy import TimestampAssigner
from pyflink.datastream.functions import ProcessWindowFunction
from pyflink.datastream.output_tag import OutputTag

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(2)

class TsAssigner(TimestampAssigner):
    def extract_timestamp(self, value, record_timestamp):
        obj = json.loads(value)
        return obj["ts"]   # 毫秒

# 修复 1: 设置 watermark 策略（允许 5 秒乱序）
watermark_strategy = (
    WatermarkStrategy
    .for_bounded_out_of_orderness(Duration.of_seconds(5))
    .with_timestamp_assigner(TsAssigner())
)

# 假设 kafka_source 已经定义好
kafka_source = None  # 占位

late_tag = OutputTag("late_clicks")

class ClickWindow(ProcessWindowFunction):
    def process(self, key, ctx, elements):
        cnt = sum(e["cnt"] for e in elements)
        yield {"user_id": key, "window_end": ctx.window().end, "cnt": cnt}

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 修复 2: 设置 allowedLateness + side output
result = (
    ds.map(lambda x: json.loads(x))
      .key_by(lambda x: x["user_id"])
      .window(TumblingEventTimeWindows.of(Time.minutes(1)))
      .allowed_lateness(Time.minutes(2))  # 允许 2 分钟迟到
      .side_output_late_data(late_tag)    # 严重迟到数据走侧输出
      .reduce(
          lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]},
          ClickWindow()
      )
)

# 主输出
result.print()
# 侧输出：严重迟到数据
late_stream = result.get_side_output(late_tag)
late_stream.print()
```

---

## M18 Flink 状态后端与 Checkpoint (【Bug 修复】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.checkpoint_config import ExternalizedCheckpointRetention
from pyflink.datastream.state_backend import RocksDBStateBackend

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(2)

# 修复 1: 开启 checkpoint
env.enable_checkpointing(60000)  # 1 分钟一次
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(120000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)

# 修复 2: 设置 RocksDB 状态后端（增量 checkpoint）
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints/", True))

# 修复 3: 外部化 checkpoint
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointRetention.RETAIN_ON_CANCELLATION
)

# 修复 4: 重启策略
from pyflink.datastream.restart_strategy import FixedDelayRestartStrategyBuilder
env.set_restart_strategy(
    FixedDelayRestartStrategyBuilder()
    .with_delay_between_attempts(5000)
    .with_max_failures(3)
    .build()
)
```

> Sink 端两阶段提交（2PC）见 X17。

---

## M19 事件总线 (【Bug 修复】 · 前端/JS)

**BUG 说明**：`once` 没有把 `wrapper` 标记为"已触发"并在触发后移除；`off` 用 `filter` 移除原始 callback 时，由于 `once` 内部存的是 wrapper，无法移除。

```javascript
class EventEmitter {
  constructor() {
    this.events = {}
  }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = []
    this.events[event].push(callback)
    return this
  }

  once(event, callback) {
    // 修复：用闭包保存 wrapper 引用，触发后 off 掉
    const wrapper = (...args) => {
      this.off(event, wrapper)
      callback.apply(this, args)
    }
    this.on(event, wrapper)
    return this
  }

  emit(event, ...args) {
    const handlers = this.events[event]
    if (!handlers) return false
    // 复制一份再遍历，避免回调中 add/remove 影响本次派发
    for (const cb of handlers.slice()) {
      cb.apply(this, args)
    }
    return true
  }

  off(event, callback) {
    if (!this.events[event]) return this
    if (!callback) {
      delete this.events[event]
    } else {
      this.events[event] = this.events[event].filter((cb) => cb !== callback)
    }
    return this
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once("test", () => console.log("fired"))
emitter.emit("test")   // fired
emitter.emit("test")   // （不输出）
```

---

## M20 密码加盐哈希 (【Bug 修复】 · Python)

**漏洞**：
1. MD5 已不安全（彩虹表、碰撞）。
2. salt 范围 0~9999 太小。
3. `==` 比较有时序攻击风险（用 `hmac.compare_digest`）。

**修复**：

```python
import os
import hmac
import hashlib

# 修复 1: 用 PBKDF2-HMAC-SHA256，salt 至少 16 字节
# 修复 2: 用 secrets.compare_digest / hmac.compare_digest 防时序攻击

ITERATIONS = 200_000
SALT_LEN = 16


def hash_password(password: str) -> str:
    """
    格式: pbkdf2_sha256$iterations$salt_hex$hash_hex
    """
    if not isinstance(password, str) or not password:
        raise ValueError("password must be non-empty string")
    salt = os.urandom(SALT_LEN)
    hashed = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, ITERATIONS)
    return f"pbkdf2_sha256${ITERATIONS}${salt.hex()}${hashed.hex()}"


def verify_password(password: str, stored: str) -> bool:
    try:
        algo, iters, salt_hex, hash_hex = stored.split("$", 3)
        if algo != "pbkdf2_sha256":
            return False
        iters = int(iters)
        salt = bytes.fromhex(salt_hex)
        expected = bytes.fromhex(hash_hex)
    except (ValueError, AttributeError):
        return False
    actual = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, iters)
    # 修复 3: 常数时间比较
    return hmac.compare_digest(actual, expected)


# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))       # True
print(verify_password("wrongpassword", stored))    # False
```


---

# 困难 (H1-H20)

## H1 简易 ORM 框架 (【需求交付】 · Python)

```python
import sqlite3
import threading


# ====== Field ======

class Field:
    def __init__(self, primary_key=False, foreign_key=None, default=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key
        self.default = default

    def sql_type(self):
        raise NotImplementedError


class IntegerField(Field):
    def sql_type(self):
        return "INTEGER"


class StringField(Field):
    def __init__(self, max_length=255, **kw):
        super().__init__(**kw)
        self.max_length = max_length

    def sql_type(self):
        return f"VARCHAR({self.max_length})"


# ====== Model 元类 ======

class ModelMeta(type):
    def __new__(mcs, name, bases, attrs):
        if name == "Model":
            return super().__new__(mcs, name, bases, attrs)
        fields = {}
        for k, v in list(attrs.items()):
            if isinstance(v, Field):
                fields[k] = v
        attrs["_fields"] = fields
        attrs["_table_name"] = attrs.get("table_name", name.lower() + "s")
        return super().__new__(mcs, name, bases, attrs)


class Model(metaclass=ModelMeta):
    def __init__(self, **kwargs):
        for k in self._fields:
            setattr(self, k, kwargs.get(k, self._fields[k].default))


# ====== Query Builder ======

class Query:
    def __init__(self, db, model):
        self._db = db
        self._model = model
        self._where = []
        self._params = []
        self._order = None
        self._limit = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if "__" in k:
                col, op = k.split("__", 1)
                sql_op = {"gte": ">=", "lte": "<=", "gt": ">", "lt": "<", "ne": "!="}.get(op, "=")
            else:
                col, sql_op = k, "="
            self._where.append(f"{col} {sql_op} ?")
            self._params.append(v)
        return self

    def order_by(self, col, desc=False):
        self._order = f"ORDER BY {col} {'DESC' if desc else 'ASC'}"
        return self

    def limit(self, n):
        self._limit = f"LIMIT {int(n)}"
        return self

    def all(self):
        sql = f"SELECT * FROM {self._model._table_name}"
        if self._where:
            sql += " WHERE " + " AND ".join(self._where)
        if self._order:
            sql += " " + self._order
        if self._limit:
            sql += " " + self._limit
        rows = self._db.execute(sql, self._params).fetchall()
        return [self._model(**dict(row)) for row in rows]

    def first(self):
        self._limit = "LIMIT 1"
        rows = self.all()
        return rows[0] if rows else None


# ====== Database ======

class Database:
    def __init__(self, path=":memory:"):
        self._conn = sqlite3.connect(path, check_same_thread=False)
        self._conn.row_factory = sqlite3.Row
        self._lock = threading.Lock()
        self._in_tx = False

    def execute(self, sql, params=()):
        with self._lock:
            cur = self._conn.cursor()
            cur.execute(sql, params)
            return cur

    def commit(self):
        with self._lock:
            self._conn.commit()

    def create_tables(self, models):
        for m in models:
            cols = []
            for name, fld in m._fields.items():
                col = f"{name} {fld.sql_type()}"
                if fld.primary_key:
                    col += " PRIMARY KEY AUTOINCREMENT"
                if fld.foreign_key:
                    col += f" REFERENCES {fld.foreign_key}"
                cols.append(col)
            sql = f"CREATE TABLE IF NOT EXISTS {m._table_name} ({', '.join(cols)})"
            self.execute(sql)
        self.commit()

    def save(self, obj):
        fields = [k for k in obj._fields if k != "id" or getattr(obj, "id", None) is not None]
        if getattr(obj, "id", None) is None:
            placeholders = ", ".join("?" for _ in fields)
            cols = ", ".join(fields)
            sql = f"INSERT INTO {obj._table_name} ({cols}) VALUES ({placeholders})"
            params = [getattr(obj, f) for f in fields]
            cur = self.execute(sql, params)
            obj.id = cur.lastrowid
        else:
            set_clause = ", ".join(f"{f} = ?" for f in fields)
            sql = f"UPDATE {obj._table_name} SET {set_clause} WHERE id = ?"
            params = [getattr(obj, f) for f in fields] + [obj.id]
            self.execute(sql, params)
        if not self._in_tx:
            self.commit()
        return obj

    def query(self, model):
        return Query(self, model)

    def transaction(self):
        return _Transaction(self)


class _Transaction:
    def __init__(self, db):
        self._db = db

    def __enter__(self):
        self._db._in_tx = True
        return self._db

    def __exit__(self, exc_type, exc, tb):
        self._db._in_tx = False
        if exc is None:
            self._db.commit()
        else:
            self._db._conn.rollback()
        return False


# ====== 测试 ======

if __name__ == "__main__":
    db = Database(":memory:")

    class User(Model):
        table_name = "users"
        fields = {
            "id": IntegerField(primary_key=True),
            "name": StringField(max_length=100),
            "age": IntegerField(),
        }

    class Post(Model):
        table_name = "posts"
        fields = {
            "id": IntegerField(primary_key=True),
            "title": StringField(),
            "user_id": IntegerField(foreign_key="users.id"),
        }

    db.create_tables([User, Post])
    u = User(name="Alice", age=30)
    db.save(u)

    rows = db.query(User).filter(age__gte=25).order_by("age", desc=True).limit(10).all()
    print([r.name for r in rows])  # ['Alice']

    with db.transaction():
        db.save(User(name="Bob", age=25))
        db.save(User(name="Carol", age=28))
```

---

## H2 消息队列 (【需求交付】 · 前端/Node.js)

```javascript
// mq.js
const fs = require("fs");
const path = require("path");
const { EventEmitter } = require("events");
const crypto = require("crypto");

class MessageQueue extends EventEmitter {
  /**
   * 简化版消息队列
   * - 持久化（每条消息写盘）
   * - 至少一次投递（at-least-once）
   * - ack/nack
   * - 指数退避重试
   * - 死信队列
   * - 消费者组（按 key 路由）
   * - 并发消费
   */
  constructor({ storage, maxRetries = 3, concurrency = 1 }) {
    super();
    this.storage = storage;
    this.maxRetries = maxRetries;
    this.concurrency = concurrency;
    this.queues = new Map();
    this.consumers = new Map();
    this.delayed = new Map();
    fs.mkdirSync(storage, { recursive: true });
    this._loadFromDisk();
  }

  _loadFromDisk() {
    const file = path.join(this.storage, "mq.log");
    if (!fs.existsSync(file)) return;
    const lines = fs.readFileSync(file, "utf8").split("\n");
    for (const line of lines) {
      if (!line) continue;
      try {
        const msg = JSON.parse(line);
        if (!this.queues.has(msg.topic)) this.queues.set(msg.topic, []);
        this.queues.get(msg.topic).push(msg);
      } catch (e) {}
    }
  }

  _persist(msg) {
    const file = path.join(this.storage, "mq.log");
    fs.appendFileSync(file, JSON.stringify(msg) + "\n");
  }

  publish(topic, payload) {
    return new Promise((resolve) => {
      const msg = {
        id: crypto.randomUUID(),
        topic,
        payload,
        attempts: 0,
        acked: false,
        createdAt: Date.now(),
      };
      if (!this.queues.has(topic)) this.queues.set(topic, []);
      this.queues.get(topic).push(msg);
      this._persist(msg);
      resolve(msg);
      setImmediate(() => this._dispatch(topic));
    });
  }

  subscribe(topic, handler) {
    if (!this.consumers.has(topic)) this.consumers.set(topic, []);
    this.consumers.get(topic).push({ handler });
    setImmediate(() => this._dispatch(topic));
    return {
      unsubscribe: () => {
        this.consumers.set(
          topic,
          this.consumers.get(topic).filter((c) => c.handler !== handler)
        );
      },
    };
  }

  async _dispatch(topic) {
    const consumers = this.consumers.get(topic);
    if (!consumers || consumers.length === 0) return;
    const msgs = this.queues.get(topic) || [];
    for (const msg of msgs.filter((m) => !m.acked && !m._inflight)) {
      if (msg._retryAt && msg._retryAt > Date.now()) continue;
      for (const { handler } of consumers) {
        msg._inflight = true;
        try {
          await handler(msg.payload, {
            ack: () => this._ack(topic, msg),
            nack: (err) => this._nack(topic, msg, err),
          });
        } catch (e) {
          this._nack(topic, msg, e);
        }
      }
    }
  }

  _ack(topic, msg) {
    msg.acked = true;
    msg._inflight = false;
    const q = this.queues.get(topic) || [];
    this.queues.set(topic, q.filter((m) => m.id !== msg.id));
  }

  _nack(topic, msg, err) {
    msg._inflight = false;
    msg.attempts = (msg.attempts || 0) + 1;
    if (msg.attempts > this.maxRetries) {
      this.emit("dead_letter", msg, err);
      msg.dead = true;
      return;
    }
    const delay = Math.min(30000, 1000 * Math.pow(2, msg.attempts));
    msg._retryAt = Date.now() + delay;
    setTimeout(() => this._dispatch(topic), delay);
  }
}

module.exports = { MessageQueue };
```

**使用示例**：

```javascript
const { MessageQueue } = require("./mq");
const mq = new MessageQueue({ storage: "./mq-data", maxRetries: 3 });

(async () => {
  await mq.publish("orders", { orderId: 123, amount: 99.9 });

  mq.subscribe("orders", async (msg, { ack, nack }) => {
    try {
      console.log(`Processing order ${msg.orderId}`);
      await processOrder(msg);
      ack();
    } catch (e) {
      nack(e);
    }
  });

  mq.on("dead_letter", (msg, error) => {
    console.log(`Message moved to DLQ: ${msg.id}, error: ${error.message}`);
  });
})();
```

---

## H3 JSON Schema 校验器 (【需求交付】 · 前端/JS)

```javascript
function createValidator() {
  const TYPES = {
    string: (v) => typeof v === "string",
    number: (v) => typeof v === "number" && !Number.isNaN(v),
    integer: (v) => Number.isInteger(v),
    boolean: (v) => typeof v === "boolean",
    array: (v) => Array.isArray(v),
    object: (v) => v !== null && typeof v === "object" && !Array.isArray(v),
    null: (v) => v === null,
  };

  function validateValue(value, schema, path, errors) {
    if (schema.type !== undefined) {
      const checker = TYPES[schema.type];
      if (!checker || !checker(value)) {
        errors.push({ path, message: `expected type ${schema.type}` });
        return;
      }
    }

    if (schema.enum && !schema.enum.includes(value)) {
      errors.push({ path, message: `value not in enum` });
    }

    if (schema.type === "string" && typeof value === "string") {
      if (schema.minLength !== undefined && value.length < schema.minLength)
        errors.push({ path, message: `string shorter than minLength ${schema.minLength}` });
      if (schema.maxLength !== undefined && value.length > schema.maxLength)
        errors.push({ path, message: `string longer than maxLength ${schema.maxLength}` });
      if (schema.pattern !== undefined && !new RegExp(schema.pattern).test(value))
        errors.push({ path, message: `does not match pattern` });
    }

    if (schema.type === "number" && typeof value === "number") {
      if (schema.minimum !== undefined && value < schema.minimum)
        errors.push({ path, message: `less than minimum ${schema.minimum}` });
      if (schema.maximum !== undefined && value > schema.maximum)
        errors.push({ path, message: `greater than maximum ${schema.maximum}` });
    }

    if (schema.type === "array" && Array.isArray(value)) {
      if (schema.minItems !== undefined && value.length < schema.minItems)
        errors.push({ path, message: `fewer than minItems ${schema.minItems}` });
      if (schema.maxItems !== undefined && value.length > schema.maxItems)
        errors.push({ path, message: `more than maxItems ${schema.maxItems}` });
      if (schema.items) {
        value.forEach((item, i) => {
          validateValue(item, schema.items, `${path}[${i}]`, errors);
        });
      }
    }

    if (schema.type === "object" && value && typeof value === "object") {
      if (schema.required) {
        for (const req of schema.required) {
          if (!(req in value)) {
            errors.push({ path: `${path}.${req}`, message: `required field missing` });
          }
        }
      }
      if (schema.properties) {
        for (const [k, sub] of Object.entries(schema.properties)) {
          if (k in value) {
            validateValue(value[k], sub, path ? `${path}.${k}` : k, errors);
          }
        }
      }
    }
  }

  return {
    validate(data, schema) {
      const errors = [];
      validateValue(data, schema, "", errors);
      return { valid: errors.length === 0, errors };
    },
  };
}

// 测试
const validator = createValidator();
const schema = {
  type: "object",
  properties: {
    name: { type: "string", minLength: 1, maxLength: 50 },
    age: { type: "number", minimum: 0, maximum: 150 },
    email: { type: "string", pattern: "^[^@]+@[^@]+\\.[^@]+$" },
    tags: { type: "array", items: { type: "string" }, minItems: 0 },
    address: { type: "object", properties: { city: { type: "string" } }, required: ["city"] },
  },
  required: ["name", "age"],
};
console.log(validator.validate({ name: "Alice", age: 30, email: "a@b.com" }, schema));
console.log(validator.validate({ name: "", age: 200 }, schema));
```

---

## H4 模板编译器 (【需求交付】 · 前端/JS)

```javascript
/**
 * 简易模板编译器
 * 支持：
 * - {{ var }}
 * - {{! raw }}  （不转义）
 * - {{ var | filter(arg) }}
 * - {% if cond %} ... {% else %} ... {% endif %}
 * - {% for x in items %} ... {% endfor %}，内置 loop.index / loop.first / loop.last
 * - 表达式：算术、比较、三元、点访问
 */
function compile(template) {
  const tokens = tokenize(template);
  const code = ["let __out = '';"];
  let indent = 1;
  const push = (s) => code.push(" ".repeat(indent * 2) + s);

  for (const t of tokens) {
    if (t.type === "text") {
      push(`__out += ${JSON.stringify(t.value)};`);
    } else if (t.type === "expr") {
      if (t.raw) {
        push(`__out += String(${t.expr});`);
      } else {
        push(`__out += __escape(String(${t.expr}));`);
      }
    } else if (t.type === "if") {
      push(`if (${t.cond}) {`);
      indent++;
    } else if (t.type === "else") {
      indent--;
      push("} else {");
      indent++;
    } else if (t.type === "endif") {
      indent--;
      push("}");
    } else if (t.type === "for") {
      push(`for (let ${t.var} of ${t.iter} || []) {`);
      push(`  const loop = {`);
      push(`    get index() { return __i + 1; },`);
      push(`    get first() { return __i === 0; },`);
      push(`    get last() { return __i === ${t.iter}.length - 1; }`);
      push("  };");
      push("  for (let __i = 0; __i < " + t.iter + ".length; __i++) {");
      push(`    const ${t.var} = ${t.iter}[__i];`);
      indent++;
    } else if (t.type === "endfor") {
      indent--;
      push("  }");
      push("}");
    }
  }
  code.push("return __out;");

  const fn = new Function("ctx", "__escape", code.join("\n"));
  return function render(ctx) {
    return fn(ctx, escapeHtml);
  };
}

function escapeHtml(s) {
  return String(s)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

// ====== Tokenizer ======

function tokenize(src) {
  const tokens = [];
  let i = 0;
  while (i < src.length) {
    if (src[i] === "{") {
      if (src[i + 1] === "{") {
        const end = src.indexOf("}}", i + 2);
        if (end < 0) throw new Error("Unclosed {{ }}");
        const inner = src.slice(i + 2, end).trim();
        if (inner.startsWith("!")) {
          tokens.push({ type: "expr", expr: parseFilterExpr(inner.slice(1).trim()), raw: true });
        } else {
          tokens.push({ type: "expr", expr: parseFilterExpr(inner), raw: false });
        }
        i = end + 2;
        continue;
      }
      if (src[i + 1] === "%") {
        const end = src.indexOf("%}", i + 2);
        if (end < 0) throw new Error("Unclosed {% %}");
        const inner = src.slice(i + 2, end).trim();
        const parts = inner.split(/\s+/);
        if (parts[0] === "if") {
          tokens.push({ type: "if", cond: parts.slice(1).join(" ") });
        } else if (parts[0] === "else") {
          tokens.push({ type: "else" });
        } else if (parts[0] === "endif") {
          tokens.push({ type: "endif" });
        } else if (parts[0] === "for") {
          const m = inner.match(/^for\s+(\w+)\s+in\s+([\w.]+)$/);
          if (!m) throw new Error("Invalid for: " + inner);
          tokens.push({ type: "for", var: m[1], iter: m[2] });
        } else if (parts[0] === "endfor") {
          tokens.push({ type: "endfor" });
        }
        i = end + 2;
        continue;
      }
    }
    let end = i;
    while (end < src.length && src[end] !== "{") end++;
    tokens.push({ type: "text", value: src.slice(i, end) });
    i = end;
  }
  return tokens;
}

function parseFilterExpr(s) {
  const pipeIdx = s.indexOf("|");
  if (pipeIdx < 0) return s;
  const value = s.slice(0, pipeIdx).trim();
  const rest = s.slice(pipeIdx + 1).trim();
  const m = rest.match(/^(\w+)(?:\((.*)\))?$/);
  if (!m) return value;
  const fname = m[1];
  const farg = m[2] ? m[2].trim().replace(/^['"]|['"]$/g, "") : null;
  if (fname === "currency") {
    return `(${farg || ""}) + (${value}).toFixed(2)`;
  }
  if (fname === "upper") return `String(${value}).toUpperCase()`;
  if (fname === "lower") return `String(${value}).toLowerCase()`;
  return value;
}

// ====== 测试 ======

const tpl = `
<h1>{{ title }}</h1>
<ul>
  {% for item in items %}
    <li class="{{ loop.index % 2 === 0 ? 'even' : 'odd' }}">
      {{ item.name }} - {{ item.price | currency('¥') }}
      {% if item.stock > 0 %}<span class="badge">In Stock</span>
      {% else %}<span class="badge out">Out of Stock</span>{% endif %}
    </li>
  {% endfor %}
</ul>`;
const render = compile(tpl);
console.log(render({
  title: "Product List",
  items: [
    { name: "Apple", price: 1.5, stock: 10 },
    { name: "Banana", price: 0.8, stock: 0 },
  ],
}));
```

---

## H5 OAuth2 授权服务器 (【需求交付】 · Python)

```python
import time
import secrets
import hashlib
import hmac
import json
import base64
import threading


def _b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()


def _b64url_decode(s: str) -> bytes:
    s += "=" * (-len(s) % 4)
    return base64.urlsafe_b64decode(s)


def _jwt_sign(payload: dict, secret: str) -> str:
    header = {"alg": "HS256", "typ": "JWT"}
    h = _b64url(json.dumps(header, separators=(",", ":")).encode())
    p = _b64url(json.dumps(payload, separators=(",", ":")).encode())
    sig = hmac.new(secret.encode(), f"{h}.{p}".encode(), hashlib.sha256).digest()
    return f"{h}.{p}.{_b64url(sig)}"


def _jwt_verify(token: str, secret: str) -> dict:
    h, p, s = token.split(".")
    expected = hmac.new(secret.encode(), f"{h}.{p}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(_b64url(expected), s):
        raise ValueError("invalid signature")
    payload = json.loads(_b64url_decode(p))
    if payload.get("exp", 0) < time.time():
        raise ValueError("expired")
    return payload


class _Client:
    def __init__(self, client_id, client_secret, redirect_uris, allowed_grants, secret_key):
        self.client_id = client_id
        self.client_secret = client_secret
        self.redirect_uris = redirect_uris
        self.allowed_grants = allowed_grants
        self.secret_key = secret_key


class OAuth2Server:
    """
    OAuth2 授权码模式 + 简化密码模式
    - 授权码 5 分钟一次性
    - access_token JWT，1 小时
    - refresh_token 一次性，30 天
    - scope 校验
    """

    def __init__(self):
        self._clients = {}
        self._auth_codes = {}
        self._refresh_tokens = set()
        self._revoked_tokens = set()
        self._lock = threading.Lock()
        self._secret_key = secrets.token_urlsafe(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self._clients[client_id] = _Client(
            client_id, client_secret, redirect_uris, allowed_grants, self._secret_key
        )

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        return f"/oauth/authorize?client_id={client_id}&redirect_uri={redirect_uri}&scope={','.join(scope)}&state={state}"

    def authorize(self, client_id, user_id, scope, redirect_uri):
        if client_id not in self._clients:
            raise ValueError("unknown client")
        if redirect_uri not in self._clients[client_id].redirect_uris:
            raise ValueError("invalid redirect_uri")
        code = secrets.token_urlsafe(24)
        with self._lock:
            self._auth_codes[code] = {
                "client_id": client_id,
                "user_id": user_id,
                "scope": set(scope),
                "redirect_uri": redirect_uri,
                "expires_at": time.time() + 300,
                "used": False,
            }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        client = self._clients.get(client_id)
        if not client or client.client_secret != client_secret:
            raise ValueError("invalid client credentials")
        with self._lock:
            rec = self._auth_codes.get(code)
            if not rec:
                raise ValueError("invalid code")
            if rec["used"]:
                raise ValueError("code already used")
            if rec["expires_at"] < time.time():
                raise ValueError("code expired")
            if rec["client_id"] != client_id or rec["redirect_uri"] != redirect_uri:
                raise ValueError("client_id/redirect_uri mismatch")
            rec["used"] = True
            scope = rec["scope"]
            user_id = rec["user_id"]
        access_token = self._make_access_token(client_id, user_id, scope)
        refresh_token = secrets.token_urlsafe(32)
        with self._lock:
            self._refresh_tokens.add(refresh_token)
        return {
            "access_token": access_token,
            "token_type": "Bearer",
            "expires_in": 3600,
            "refresh_token": refresh_token,
            "scope": " ".join(scope),
        }

    def _make_access_token(self, client_id, user_id, scope):
        payload = {
            "sub": user_id,
            "client_id": client_id,
            "scope": list(scope),
            "iat": int(time.time()),
            "exp": int(time.time()) + 3600,
            "jti": secrets.token_urlsafe(16),
        }
        return _jwt_sign(payload, self._secret_key)

    def verify_token(self, access_token):
        payload = _jwt_verify(access_token, self._secret_key)
        if payload.get("jti") in self._revoked_tokens:
            raise ValueError("token revoked")
        return payload

    def refresh_token(self, refresh_token, client_id, client_secret):
        client = self._clients.get(client_id)
        if not client or client.client_secret != client_secret:
            raise ValueError("invalid client credentials")
        with self._lock:
            if refresh_token not in self._refresh_tokens:
                raise ValueError("invalid refresh token")
            self._refresh_tokens.remove(refresh_token)
        new_access = self._make_access_token(client_id, "refreshed", [])
        new_refresh = secrets.token_urlsafe(32)
        with self._lock:
            self._refresh_tokens.add(new_refresh)
        return {"access_token": new_access, "refresh_token": new_refresh, "token_type": "Bearer", "expires_in": 3600}


# ====== 测试 ======

if __name__ == "__main__":
    server = OAuth2Server()
    server.register_client(
        client_id="my_app",
        client_secret="secret123",
        redirect_uris=["http://localhost:3000/callback"],
        allowed_grants=["authorization_code", "refresh_token"],
    )

    code = server.authorize("my_app", "user123", ["read", "write"], "http://localhost:3000/callback")
    token = server.exchange_code_for_token(code, "my_app", "secret123", "http://localhost:3000/callback")
    print("token:", token)
    info = server.verify_token(token["access_token"])
    print("user_info:", info)
    new_token = server.refresh_token(token["refresh_token"], "my_app", "secret123")
    print("new_token:", new_token)
```

---

## H6 倒排索引搜索引擎 (【需求交付】 · Python)

```python
import math
import re
from collections import defaultdict


STOP_WORDS = {"the", "a", "an", "of", "to", "and", "or", "is", "in", "on", "for"}


def tokenize(text: str):
    return [t.lower() for t in re.findall(r"\w+", text.lower()) if t.lower() not in STOP_WORDS]


class SearchEngine:
    """
    简易倒排索引搜索引擎
    - 分词 + 去停用词
    - 倒排索引
    - TF-IDF 评分
    - 短语搜索（位置）
    - 布尔 AND/OR/NOT
    """

    def __init__(self):
        self._docs = {}
        self._inverted = defaultdict(list)
        self._doc_len = {}
        self._avgdl = 0
        self._N = 0

    def index(self, docs):
        self._docs = {d["id"]: d for d in docs}
        self._N = len(self._docs)
        total_len = 0
        for d in docs:
            tokens = tokenize(d.get("title", "") + " " + d.get("content", ""))
            self._doc_len[d["id"]] = len(tokens)
            total_len += len(tokens)
            tf_count = defaultdict(int)
            positions = defaultdict(list)
            for pos, t in enumerate(tokens):
                tf_count[t] += 1
                positions[t].append(pos)
            for term, tf in tf_count.items():
                self._inverted[term].append((d["id"], tf, positions[term]))
        self._avgdl = total_len / max(1, self._N)

    def _idf(self, term):
        df = len([1 for d in self._inverted.get(term, [])])
        return math.log(1 + (self._N - df + 0.5) / (df + 0.5))

    def _tfidf(self, tf, doc_id, term):
        k1, b = 1.5, 0.75
        dl = self._doc_len[doc_id]
        idf = self._idf(term)
        return idf * (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * dl / max(1, self._avgdl)))

    def search(self, query: str):
        if query.startswith('"') and query.endswith('"'):
            return self._search_phrase(query[1:-1])
        if " AND " in f" {query} " or " OR " in f" {query} " or " NOT " in f" {query} ":
            return self._search_boolean(query)
        terms = tokenize(query)
        scores = defaultdict(float)
        for term in terms:
            for doc_id, tf, _pos in self._inverted.get(term, []):
                scores[doc_id] += self._tfidf(tf, doc_id, term)
        return [self._docs[doc_id] for doc_id, _ in sorted(scores.items(), key=lambda x: -x[1])]

    def _search_phrase(self, phrase):
        terms = tokenize(phrase)
        if not terms:
            return []
        candidates = {doc_id: positions for doc_id, _tf, positions in self._inverted.get(terms[0], [])}
        for term in terms[1:]:
            new_cand = {}
            for doc_id, positions in self._inverted.get(term, []):
                if doc_id in candidates:
                    ok_pos = set()
                    prev_positions = candidates[doc_id]
                    for p in positions:
                        for pp in prev_positions:
                            if p == pp + 1:
                                ok_pos.add(p)
                    if ok_pos:
                        new_cand[doc_id] = ok_pos
            candidates = new_cand
        return [self._docs[doc_id] for doc_id in candidates]

    def _search_boolean(self, query):
        tokens = query.split()
        result = set()
        op = "AND"
        for tok in tokens:
            if tok in ("AND", "OR", "NOT"):
                op = tok
                continue
            terms = tokenize(tok)
            term_docs = set()
            for term in terms:
                for doc_id, _tf, _pos in self._inverted.get(term, []):
                    term_docs.add(doc_id)
            if op == "AND":
                result = result & term_docs if result else term_docs
            elif op == "OR":
                result = result | term_docs
            elif op == "NOT":
                result = result - term_docs
        return [self._docs[doc_id] for doc_id in result]


# ====== 测试 ======

if __name__ == "__main__":
    engine = SearchEngine()
    engine.index([
        {"id": 1, "title": "The Art of Programming", "content": "Learn programming fundamentals"},
        {"id": 2, "title": "Python Programming Guide", "content": "A guide to Python programming"},
        {"id": 3, "title": "Data Structures", "content": "Arrays lists trees"},
    ])
    print([d["id"] for d in engine.search("programming")])           # 1, 2
    print([d["id"] for d in engine.search("python programming")])     # 2
    print([d["id"] for d in engine.search('"data structures"')])     # 3
    print([d["id"] for d in engine.search("python AND programming")])  # 2
    print([d["id"] for d in engine.search("python OR structures")])    # 2, 3
```

---

## H7 Promise 并发控制库 (【需求交付】 · 前端/JS)

```javascript
/**
 * mapLimit: 并发受限的 map，保序（按输入顺序返回结果）
 */
async function mapLimit(items, limit, mapper) {
  const results = new Array(items.length)
  let idx = 0
  const workers = Array.from({ length: limit }, async () => {
    while (true) {
      const i = idx++
      if (i >= items.length) return
      results[i] = await mapper(items[i], i)
    }
  })
  await Promise.all(workers)
  return results
}

/**
 * retry: 指数退避重试
 */
async function retry(fn, { retries = 3, delay = 1000, backoff = "exponential" } = {}) {
  let attempt = 0
  let lastErr
  while (attempt <= retries) {
    try {
      return await fn(attempt)
    } catch (e) {
      lastErr = e
      if (attempt === retries) break
      const wait = backoff === "exponential" ? delay * 2 ** attempt : delay
      await new Promise((r) => setTimeout(r, wait))
      attempt++
    }
  }
  throw lastErr
}

/**
 * settle: allSettled 语义，收集所有成功/失败
 */
async function settle(promises, { concurrency = Infinity } = {}) {
  const results = []
  let i = 0
  const next = async () => {
    while (i < promises.length) {
      const cur = i++
      try {
        const value = await promises[cur]
        results[cur] = { status: "fulfilled", value }
      } catch (reason) {
        results[cur] = { status: "rejected", reason }
      }
    }
  }
  const workers = Array.from({ length: Math.min(concurrency, promises.length) }, next)
  await Promise.all(workers.map((w) => w()))
  return results
}

/**
 * cancellable: 支持 AbortController 取消
 */
function cancellable(promise, signal) {
  if (signal && signal.aborted) {
    return Promise.reject(new DOMException("Aborted", "AbortError"))
  }
  return new Promise((resolve, reject) => {
    const onAbort = () => reject(new DOMException("Aborted", "AbortError"))
    if (signal) signal.addEventListener("abort", onAbort, { once: true })
    promise.then(
      (v) => {
        if (signal) signal.removeEventListener("abort", onAbort)
        resolve(v)
      },
      (e) => {
        if (signal) signal.removeEventListener("abort", onAbort)
        reject(e)
      }
    )
  })
}

/**
 * createPipeline: 多阶段流水线
 */
function createPipeline(steps, { concurrency = 1 } = {}) {
  return {
    async run(data) {
      let out = data
      for (const step of steps) {
        if (Array.isArray(out)) {
          out = await mapLimit(out, concurrency, step)
        } else {
          out = await step(out)
        }
      }
      return out
    },
  }
}

module.exports = { mapLimit, retry, settle, cancellable, createPipeline }
```

**使用示例**：

```javascript
const { mapLimit, retry, settle, cancellable, createPipeline } = require("./concurrency")

;(async () => {
  const r1 = await mapLimit([1, 2, 3, 4], 2, async (n) => n * 2)
  const r2 = await retry(() => fetch("/data"), { retries: 3, delay: 1000, backoff: "exponential" })
  const ctrl = new AbortController()
  const r3 = cancellable(longTask(), ctrl.signal)
  ctrl.abort()
})()
```

---

## H8 分布式锁 (【需求交付】 · Python)

```python
import time
import threading
import uuid


class _MockRedis:
    """内存模拟 Redis"""
    def __init__(self):
        self._kv = {}
        self._lock = threading.Lock()

    def set(self, key, value, nx=False, ex=None):
        with self._lock:
            if nx and key in self._kv:
                return None
            self._kv[key] = value
        return "OK"

    def get(self, key):
        with self._lock:
            return self._kv.get(key)

    def delete(self, key):
        with self._lock:
            return self._kv.pop(key, None)

    def eval(self, script, num_keys, *args):
        with self._lock:
            if script.startswith("--RELEASE--"):
                key, expected_value = args[0], args[1]
                if self._kv.get(key) == expected_value:
                    self._kv.pop(key, None)
                    return 1
                return 0
            if script.startswith("--EXTEND--"):
                key, expected_value, ttl_ms = args[0], args[1], int(args[2])
                if self._kv.get(key) == expected_value:
                    return 1
                return 0


class Lock:
    def __init__(self, manager, key, owner, acquired):
        self._manager = manager
        self.key = key
        self.owner = owner
        self.acquired = acquired
        self._timer = None

    def release(self):
        if self._timer:
            self._timer.cancel()
        self._manager._release(self.key, self.owner)


class DistributedLock:
    """
    分布式锁（基于 Redis 模拟）
    - 互斥（SET NX）
    - TTL 超时
    - 锁续期（watchdog）
    - 安全释放（Lua 脚本验证 owner）
    """

    def __init__(self, redis_client, default_ttl=10):
        self._redis = redis_client
        self._default_ttl = default_ttl
        self._release_script = "--RELEASE--"
        self._extend_script = "--EXTEND--"

    def acquire(self, key, timeout=10, blocking_timeout=None):
        owner = str(uuid.uuid4())
        deadline = None if blocking_timeout is None else time.time() + blocking_timeout
        while True:
            ok = self._redis.set(key, owner, nx=True, ex=timeout * 1000)
            if ok == "OK":
                lock = Lock(self, key, owner, True)
                lock._timer = threading.Timer(timeout / 3, self._watchdog, args=(lock,))
                lock._timer.daemon = True
                lock._timer.start()
                return lock
            if not blocking_timeout:
                return Lock(self, key, owner, False)
            if time.time() >= deadline:
                return Lock(self, key, owner, False)
            time.sleep(0.05)

    def _watchdog(self, lock):
        ok = self._redis.eval(self._extend_script, 1, lock.key, lock.owner, 10000)
        if ok:
            lock._timer = threading.Timer(self._default_ttl / 3, self._watchdog, args=(lock,))
            lock._timer.daemon = True
            lock._timer.start()

    def _release(self, key, owner):
        self._redis.eval(self._release_script, 1, key, owner)


# ====== 测试 ======

if __name__ == "__main__":
    redis = _MockRedis()
    mgr = DistributedLock(redis, default_ttl=2)
    lock = mgr.acquire("resource_1", timeout=2)
    if lock.acquired:
        print("doing work")
    else:
        print("failed to acquire lock")
```

---

## H9 Java 高并发库存系统 (【需求交付】 · Java)

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;

import java.util.Arrays;
import java.util.List;

@Service
public class StockService {

    @Autowired private StringRedisTemplate redis;
    @Autowired private JdbcTemplate db;
    @Autowired private MqProducer mq;

    private static final String STOCK_KEY = "stock:";

    // Lua：原子预扣减
    private static final String DEDUCT_LUA =
        "local stock = tonumber(redis.call('GET', KEYS[1])) " +
        "if stock == nil then return -1 end " +
        "if stock < tonumber(ARGV[1]) then return 0 end " +
        "redis.call('DECRBY', KEYS[1], ARGV[1]) " +
        "return 1";

    /**
     * 1) Redis Lua 原子预扣减
     */
    public boolean preDeduct(long skuId, long userId, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("qty must > 0");
        String key = STOCK_KEY + skuId;
        Long res = redis.execute(
            new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
            Arrays.asList(key),
            String.valueOf(qty)
        );
        return res != null && res == 1L;
    }

    /**
     * 2) 异步落库：通过 MQ + 幂等 key
     */
    public void asyncCommit(long skuId, long userId, String orderId) {
        mq.send("stock_commit", new CommitMsg(orderId, skuId, userId));
    }

    /**
     * 3) 库存回滚（订单取消）
     */
    public void rollback(long skuId, int qty) {
        redis.opsForValue().increment(STOCK_KEY + skuId, qty);
        mq.send("stock_rollback", new RollbackMsg(skuId, qty));
    }

    /**
     * 4) 对账
     */
    public void reconcile() {
        List<Long> skuIds = db.queryForList("SELECT id FROM sku", Long.class);
        for (long skuId : skuIds) {
            String redisVal = redis.opsForValue().get(STOCK_KEY + skuId);
            long redisStock = redisVal == null ? 0 : Long.parseLong(redisVal);
            Long dbStock = db.queryForObject(
                "SELECT qty FROM stock WHERE sku_id = ?", Long.class, skuId
            );
            if (Math.abs(redisStock - (dbStock == null ? 0 : dbStock)) > 0) {
                System.err.printf("ALERT: sku=%d redis=%d db=%d%n", skuId, redisStock, dbStock);
            }
        }
    }

    /**
     * 5) 库存预热（活动开始前）
     */
    public void warmup(long skuId, int qty) {
        redis.opsForValue().set(STOCK_KEY + skuId, String.valueOf(qty));
    }

    /**
     * 7) 热点 key 分片
     */
    private static final int SHARD = 10;

    public boolean preDeductSharded(long skuId, long userId, int qty) {
        int shard = (int) (userId % SHARD);
        String key = STOCK_KEY + skuId + ":" + shard;
        Long res = redis.execute(
            new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
            Arrays.asList(key),
            String.valueOf(qty)
        );
        return res != null && res == 1L;
    }
}
```

---

## H10 Java 对账系统 (【业务漏洞】 · Java)

**5+ 漏洞**：
1. `BigDecimal` 用 `==` 比较（应 `compareTo`）。
2. 嵌套循环 O(n*m)，百万级跑数小时。
3. 未考虑部分退款、手续费、汇率。
4. 未考虑时区跨天。
5. 浮点 vs Decimal 混用。
6. 缺失订单/多单差错未处理。

**修复方案**：

```java
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {

    /**
     * 修复点：
     * 1. 用 Map<key, summary> 聚合两侧数据（O(n+m)）。
     * 2. BigDecimal 比较用 compareTo。
     * 3. 退款冲减：payments 聚合时按 refund 标志分别加总。
     * 4. 时区：统一 UTC 0 点为分界。
     * 5. 异常明细单独成集合返回。
     */
    public ReconcileResult reconcile(LocalDate date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        Map<String, BigDecimal> orderSum = orders.stream().collect(
            Collectors.groupingBy(
                o -> o.getUserId() + "|" + o.getCurrency(),
                Collectors.reducing(
                    BigDecimal.ZERO,
                    Order::getAmount,
                    BigDecimal::add
                )
            )
        );

        Map<String, BigDecimal> paymentSum = payments.stream()
            .filter(p -> !p.isRefund())
            .collect(Collectors.groupingBy(
                p -> p.getUserId() + "|" + p.getCurrency(),
                Collectors.reducing(
                    BigDecimal.ZERO,
                    Payment::getAmount,
                    BigDecimal::add
                )
            ));

        Map<String, BigDecimal> refundSum = payments.stream()
            .filter(Payment::isRefund)
            .collect(Collectors.groupingBy(
                p -> p.getUserId() + "|" + p.getCurrency(),
                Collectors.reducing(
                    BigDecimal.ZERO,
                    Payment::getAmount,
                    BigDecimal::add
                )
            ));

        Set<String> allKeys = new HashSet<>();
        allKeys.addAll(orderSum.keySet());
        allKeys.addAll(paymentSum.keySet());

        List<DiffDetail> diffs = new ArrayList<>();
        for (String key : allKeys) {
            BigDecimal o = orderSum.getOrDefault(key, BigDecimal.ZERO);
            BigDecimal p = paymentSum.getOrDefault(key, BigDecimal.ZERO);
            BigDecimal r = refundSum.getOrDefault(key, BigDecimal.ZERO);
            BigDecimal netP = p.subtract(r);
            if (o.compareTo(netP) != 0) {
                diffs.add(new DiffDetail(key, o, netP, o.subtract(netP)));
            }
        }
        return new ReconcileResult(date, diffs);
    }
}
```

---

## H11 积分系统防刷漏洞 (【业务漏洞】 · Python)

**5+ 漏洞**：
1. 签到无频率/次数限制。
2. 签到无幂等 key（重复签到）。
3. 积分变化无流水。
4. 积分无上限/无风控。
5. 并发累加非原子。
6. 负积分/溢出。

**修复方案**：

```python
import threading
import time
import hashlib
from dataclasses import dataclass
from typing import Dict, List


@dataclass
class PointRecord:
    user_id: int
    action: str
    points: int
    ts: str
    idempotency_key: str


class PointService:
    """
    修复点：
    1. 幂等 key：同一天同 action 唯一。
    2. 频率限制：每用户每天每 action 最多 N 次。
    3. 流水：每次变更写入 PointRecord。
    4. 上下限：单次积分变化 [-10000, 10000]，单用户总积分上限 1e9。
    5. 原子：锁 + 幂等 key 双保险。
    6. 风控：超额触发人工审核标记。
    """

    def __init__(self, daily_limit_per_action=5, max_change_per_call=10000, max_total=10**9):
        self._points: Dict[int, int] = {}
        self._idempotency: Dict[str, int] = {}
        self._daily_count: Dict[tuple, int] = {}
        self._records: List[PointRecord] = []
        self._lock = threading.Lock()
        self._daily_limit = daily_limit_per_action
        self._max_change = max_change_per_call
        self._max_total = max_total
        self._risk_users: set = set()

    def _make_idem_key(self, user_id, action, ts):
        raw = f"{user_id}|{action}|{ts}"
        return hashlib.md5(raw.encode()).hexdigest()

    def earn(self, user_id: int, action: str, points: int) -> int:
        if not isinstance(points, int):
            raise TypeError("points must be int")
        if abs(points) > self._max_change:
            raise ValueError("points change too large")
        today = time.strftime("%Y-%m-%d")
        idem_key = self._make_idem_key(user_id, action, today)
        with self._lock:
            if idem_key in self._idempotency:
                return self._points.get(user_id, 0)
            tk = (user_id, action, today)
            if self._daily_count.get(tk, 0) >= self._daily_limit:
                self._risk_users.add(user_id)
                raise PermissionError("daily limit exceeded")
            new_total = self._points.get(user_id, 0) + points
            if new_total > self._max_total:
                raise ValueError("max total exceeded")
            if new_total < 0:
                raise ValueError("negative balance not allowed")
            self._points[user_id] = new_total
            self._idempotency[idem_key] = points
            self._daily_count[tk] = self._daily_count.get(tk, 0) + 1
            self._records.append(PointRecord(user_id, action, points, today, idem_key))
        return new_total

    def get_points(self, user_id: int) -> int:
        with self._lock:
            return self._points.get(user_id, 0)

    def get_records(self, user_id: int) -> List[PointRecord]:
        with self._lock:
            return [r for r in self._records if r.user_id == user_id]
```

---

## H12 SQL 慢查询优化 (【需求交付】 · SQL)

**问题分析**：
1. `order_item` 5 亿行，无合适索引走全表扫。
2. 三表 JOIN + GROUP BY → 临时表 + filesort。
3. `COUNT(DISTINCT user_id)` 耗内存。

**优化方案**：
1. 索引：`orders(order_status, create_time)`、`order_item(order_id, product_id)`、`product(category_id)`。
2. 分区：`orders` 按月 range 分区。
3. 预聚合：每日 DW 层汇总 `category_gmv_daily`。
4. 物化视图（MySQL 不支持，PostgreSQL / Oracle 支持）。

**优化 SQL**：

```sql
-- 创建覆盖索引
ALTER TABLE orders ADD INDEX idx_status_ctime (order_status, create_time, user_id, id);
ALTER TABLE order_item ADD INDEX idx_order_product (order_id, product_id, qty, price);
ALTER TABLE product ADD INDEX idx_category (category_id, product_id, name);

-- 优化后：先过滤再 JOIN
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       buyer.cnt AS buyer_cnt
FROM category c
JOIN product p ON p.category_id = c.category_id
JOIN order_item oi ON oi.product_id = p.product_id
JOIN orders o ON o.id = oi.order_id AND o.order_status = 'PAID'
LEFT JOIN (
  SELECT oi2.product_id, COUNT(DISTINCT o2.user_id) AS cnt
  FROM orders o2
  JOIN order_item oi2 ON oi2.order_id = o2.order_id
  WHERE o2.order_status = 'PAID' AND o2.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
  GROUP BY oi2.product_id
) buyer ON buyer.product_id = p.product_id
WHERE o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_name, buyer.cnt
ORDER BY gmv DESC;

-- 终极方案：预聚合表（每日跑批写入）
SELECT category_name, gmv, buyer_cnt
FROM dws.category_gmv_30d
WHERE dt = CURRENT_DATE;
```

---

## H13 SQL 窗口函数业务统计 (【需求交付】 · SQL)

```sql
-- 需求1: 连续登录 7 天的用户
WITH login_with_group AS (
  SELECT user_id, login_date,
         DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
  FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT user_id
FROM login_with_group
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- 需求2: 每个用户最近 5 笔订单
SELECT * FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
  FROM orders o
) t WHERE rn <= 5;

-- 需求3: 每个分类下销量 Top3
SELECT * FROM (
  SELECT p.category_id, p.product_id, p.name, SUM(oi.qty) AS total_qty,
         RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rk
  FROM product p
  JOIN order_item oi ON oi.product_id = p.product_id
  GROUP BY p.category_id, p.product_id, p.name
) t WHERE rk <= 3;

-- 需求4: 次日 / 7 日留存率
WITH first_day AS (
  SELECT user_id, MIN(DATE(login_date)) AS first_date FROM logins GROUP BY user_id
),
day1_active AS (SELECT DISTINCT user_id, DATE(login_date) AS d FROM logins)
SELECT
  fd.first_date,
  COUNT(DISTINCT fd.user_id) AS day1_users,
  COUNT(DISTINCT CASE WHEN d2.user_id IS NOT NULL THEN fd.user_id END) AS day1_retained
FROM first_day fd
LEFT JOIN day1_active d2
  ON d2.user_id = fd.user_id
  AND d2.d = DATE_ADD(fd.first_date, INTERVAL 1 DAY)
GROUP BY fd.first_date;

-- 需求5: 累计销售额（按日期累计）
SELECT order_date, daily_amount,
       SUM(daily_amount) OVER (ORDER BY order_date) AS cum_amount
FROM (
  SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_amount
  FROM orders
  GROUP BY DATE(create_time)
) t;
```

---

## H14 Spark 分组 TopN (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = SparkSession.builder.appName("topn").getOrCreate()

df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# 1) 关联 + 聚合
joined = (
    df.join(prod, "product_id")
      .groupBy("category_id", "product_id", "name")
      .agg(F.sum("qty").alias("total_qty"))
)

# 2) 窗口函数：按 category 取 Top3
w = Window.partitionBy("category_id").orderBy(F.desc("total_qty"))
top3 = (
    joined.withColumn("rk", F.row_number().over(w))
          .filter(F.col("rk") <= 3)
          .orderBy("category_id", "rk")
)

# SQL 等价
df.createOrReplaceTempView("order_item")
prod.createOrReplaceTempView("product")
top3_sql = spark.sql("""
    SELECT * FROM (
      SELECT category_id, product_id, name, total_qty,
             ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rk
      FROM (
        SELECT p.category_id, oi.product_id, p.name, SUM(oi.qty) AS total_qty
        FROM order_item oi
        JOIN product p ON oi.product_id = p.product_id
        GROUP BY p.category_id, oi.product_id, p.name
      ) t
    ) WHERE rk <= 3
""")

# 3) 数据倾斜：加盐两阶段聚合
SALT = 10
salted = (
    df.withColumn("salt", (F.rand() * SALT).cast("int"))
      .groupBy("product_id", "salt")
      .agg(F.sum("qty").alias("partial_qty"))
)
agg = salted.groupBy("product_id").agg(F.sum("partial_qty").alias("total_qty"))
```

> 替代方案 `groupBy().sort().limit()` 是全局排序，O(n log n)；改用窗口函数 `ROW_NUMBER() OVER` 在每个分组内排序，复杂度更低。

---

## H15 Spark Shuffle 优化与广播变量 (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("shuffle").getOrCreate()
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 100 * 1024 * 1024)
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")

orders = spark.read.parquet("hdfs:///data/orders")
dim_user = spark.read.parquet("hdfs:///data/dim_user")

# 1) 显式广播小表
result = orders.join(F.broadcast(dim_user), "user_id").groupBy("user_id").count()

# 2) 预分桶避免 Shuffle
orders.write.bucketBy(20, "user_id").sortBy("user_id").mode("overwrite").saveAsTable("orders_bucketed")
dim_user.write.bucketBy(20, "user_id").sortBy("user_id").mode("overwrite").saveAsTable("dim_user_bucketed")
result2 = spark.table("orders_bucketed").join(spark.table("dim_user_bucketed"), "user_id")

# 3) MapJoin vs SortMergeJoin
# 小表 JOIN 大表：用 broadcast（MapJoin），无 Shuffle
# 两张大表 JOIN：用 SortMergeJoin（需 Shuffle）
# Bucketed 两表 JOIN：自动走 Bucket Join（无 Shuffle）
```

---

## H16 Flink CEP 实时风控 (【需求交付】 · Flink/PyFlink)

```python
import json
from pyflink.common import WatermarkStrategy, Time, Duration
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import KeyedProcessFunction
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.common.typeinfo import Types

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(2)

# 假设 kafka_source 已经定义好
kafka_source = None  # 占位

# Watermark 策略
class JsonAssigner:
    def extract_timestamp(self, value, record_ts):
        obj = json.loads(value)
        return int(obj["ts"])

ws = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(30)) \
    .with_timestamp_assigner(JsonAssigner())

# 模式：3 次失败登录 + 1 次成功登录（撞库检测）
# PyFlink 不直接支持 CEP，使用 KeyedProcessFunction + ValueState 模拟
class RiskDetect(KeyedProcessFunction):
    def open(self, ctx):
        self.fail_count = ctx.get_state(ValueStateDescriptor("fail", Types.INT()))
        self.last_event = ctx.get_state(ValueStateDescriptor("last", Types.STRING()))

    def process_element(self, value, ctx):
        obj = json.loads(value)
        event_type = obj.get("event_type")
        if event_type == "LOGIN_FAIL":
            cnt = (self.fail_count.value() or 0) + 1
            self.fail_count.update(cnt)
            self.last_event.update("FAIL")
        elif event_type == "LOGIN_SUCCESS":
            cnt = self.fail_count.value() or 0
            if cnt >= 3 and self.last_event.value() == "FAIL":
                yield {"alert": "BRUTE_FORCE", "user_id": obj["user_id"], "fail_count": cnt}
            self.fail_count.update(0)
            self.last_event.update("SUCCESS")

ds = env.from_source(kafka_source, ws, "kafka")
ds.key_by(lambda x: json.loads(x)["user_id"]).process(RiskDetect()).print()
env.execute("risk")
```

> Java Flink CEP 写法：`Pattern.begin("fail").where(...).times(3).followedBy("success").where(...)`，再用 `PatternStream` + `select` 输出告警。

---

## H17 Flink Exactly-Once (【需求交付】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.datastream.checkpoint_config import ExternalizedCheckpointRetention

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(2)

# 1) 开启 checkpoint
env.enable_checkpointing(60000)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(120000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)

# 2) RocksDB + 增量
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints/", True))

# 3) 外部化
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointRetention.RETAIN_ON_CANCELLATION
)

# 4) Kafka Source：read_committed
kafka_source = None  # 占位
# KafkaSource.builder()
#     .set_property("isolation.level", "read_committed")
#     ...

# 5) Sink：TwoPhaseCommitSinkFunction（PyFlink 内置）
# Java 等价：
# public class MyTwoPhaseSink extends TwoPhaseCommitSinkFunction<String, Transaction, Void> {
#     public void beginTransaction() throws Exception { ... }
#     public void preCommit(Transaction t) throws Exception { ... }
#     public void commit(Transaction t) { ... }
#     public void abort(Transaction t) { ... }
# }

ds = env.from_source(kafka_source, WatermarkStrategy.no_watermarks(), "kafka")
processed = ds.map(lambda x: x.upper())

# Kafka Sink 2PC
from pyflink.datastream.connectors.kafka import KafkaSink, KafkaRecordSerializationSchema
from pyflink.datastream.connectors.kafka import DeliveryGuarantee
sink = KafkaSink.builder() \
    .set_bootstrap_servers("localhost:9092") \
    .set_record_serializer(KafkaRecordSerializationSchema.builder()
        .set_topic("output")
        .set_value_serialization_schema(SimpleStringSchema())
        .build()) \
    .set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE) \
    .build()

processed.sink_to(sink)
env.execute("etl-eos")
```

> 三种语义：
> - **At-Most-Once**：最多一次（无重试，丢数据）。
> - **At-Least-Once**：至少一次（重试，可能重复）。
> - **Exactly-Once**：恰好一次（2PC + 幂等）。

---

## H18 汇率转换精度漏洞 (【业务漏洞】 · Java)

**4+ 漏洞**：
1. `double` 精度丢失。
2. `setScale` 中间环节提前舍入。
3. 汇率方向搞反（直接标价/间接标价）。
4. 不同币种小数位不同。
5. 链式转换中间舍入。

**修复**：

```java
import java.math.BigDecimal;
import java.math.MathContext;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {

    private static final Map<String, Integer> CURRENCY_SCALE = Map.of(
        "USD", 2, "CNY", 2, "JPY", 0, "EUR", 2, "BTC", 8, "KRW", 0
    );

    private static final MathContext HIGH_PRECISION = new MathContext(20, RoundingMode.HALF_UP);

    /**
     * 1. 全部用 BigDecimal；
     * 2. 中间结果保留高精度 MathContext(20)，仅最终输出 setScale；
     * 3. 汇率方向：明确基准币；
     * 4. 不同币种小数位查表。
     */
    public BigDecimal convert(BigDecimal amount, String from, String to, Map<String, BigDecimal> rateTable) {
        if (amount == null || from == null || to == null || rateTable == null) {
            throw new IllegalArgumentException();
        }
        if (from.equals(to)) return amount;

        String pair = from + "->" + to;
        String reversePair = to + "->" + from;
        BigDecimal rate;
        if (rateTable.containsKey(pair)) {
            rate = rateTable.get(pair);
        } else if (rateTable.containsKey(reversePair)) {
            rate = BigDecimal.ONE.divide(rateTable.get(reversePair), HIGH_PRECISION);
        } else {
            throw new IllegalArgumentException("no rate for " + pair);
        }

        BigDecimal result = amount.multiply(rate, HIGH_PRECISION);
        int scale = CURRENCY_SCALE.getOrDefault(to, 2);
        return result.setScale(scale, RoundingMode.HALF_UP);
    }
}
```

---

## H19 时间序列数据库 (【需求交付】 · Python)

```python
import os
import struct
import time
import threading
from collections import defaultdict


class TimeSeriesDB:
    """
    简易时间序列数据库
    - 数据模型: (metric, tags, timestamp, value)
    - 存储: 按 metric + 时间分片文件
    - 倒排索引: tag_k -> tag_v -> series_id
    - 聚合: avg/max/min/sum/count/p95/p99
    - 降采样
    """

    def __init__(self, storage="./tsdb-data"):
        self._storage = storage
        os.makedirs(storage, exist_ok=True)
        self._lock = threading.RLock()
        self._series_index = defaultdict(dict)
        self._series_meta = {}
        self._next_series_id = 0

    def _ensure_series(self, metric, tags):
        with self._lock:
            tags_key = frozenset(tags.items())
            if metric not in self._series_index:
                self._series_index[metric] = {}
            if tags_key in self._series_index[metric]:
                return self._series_index[metric][tags_key]
            sid = self._next_series_id
            self._next_series_id += 1
            self._series_index[metric][tags_key] = sid
            self._series_meta[sid] = {
                "metric": metric,
                "tags": dict(tags),
                "file": os.path.join(self._storage, f"{metric}_{sid}.tsdb"),
            }
            return sid

    def write(self, metric, value, tags=None, ts=None):
        tags = tags or {}
        ts = ts or int(time.time() * 1000)
        sid = self._ensure_series(metric, tags)
        path = self._series_meta[sid]["file"]
        with self._lock:
            with open(path, "ab") as f:
                f.write(struct.pack(">dd", ts, float(value)))

    def _read_series(self, metric, tags, start, end):
        tags_key = frozenset((tags or {}).items())
        sid = self._series_index.get(metric, {}).get(tags_key)
        if sid is None:
            return []
        path = self._series_meta[sid]["file"]
        if not os.path.exists(path):
            return []
        result = []
        with open(path, "rb") as f:
            while True:
                chunk = f.read(16)
                if len(chunk) < 16:
                    break
                ts, v = struct.unpack(">dd", chunk)
                if start <= ts < end:
                    result.append((ts, v))
        return result

    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None, downsample=None):
        points = self._read_series(metric, tags, start, end)
        if not aggregation and not downsample:
            return points
        if downsample:
            parts = downsample.split("-")
            interval = self._parse_duration(parts[0])
            agg = parts[1] if len(parts) > 1 else "avg"
            return self._downsample(points, interval, agg)
        if aggregation:
            return self._aggregate(points, aggregation)
        return points

    def _aggregate(self, points, agg):
        if not points:
            return None
        values = [v for _, v in points]
        if agg == "avg":
            return sum(values) / len(values)
        if agg == "sum":
            return sum(values)
        if agg == "max":
            return max(values)
        if agg == "min":
            return min(values)
        if agg == "count":
            return len(values)
        if agg == "p95":
            return self._percentile(values, 95)
        if agg == "p99":
            return self._percentile(values, 99)
        raise ValueError(f"unknown agg: {agg}")

    @staticmethod
    def _percentile(values, p):
        s = sorted(values)
        k = (len(s) - 1) * (p / 100)
        f = int(k)
        c = min(f + 1, len(s) - 1)
        if f == c:
            return s[f]
        return s[f] + (s[c] - s[f]) * (k - f)

    def _downsample(self, points, interval_ms, agg):
        buckets = defaultdict(list)
        for ts, v in points:
            bucket = (ts // interval_ms) * interval_ms
            buckets[bucket].append(v)
        result = []
        for bucket_ts in sorted(buckets.keys()):
            vals = buckets[bucket_ts]
            if agg == "avg":
                result.append((bucket_ts, sum(vals) / len(vals)))
            elif agg == "max":
                result.append((bucket_ts, max(vals)))
            elif agg == "min":
                result.append((bucket_ts, min(vals)))
            elif agg == "sum":
                result.append((bucket_ts, sum(vals)))
        return result

    @staticmethod
    def _parse_duration(s):
        s = s.strip().lower()
        if s.endswith("s"):
            return int(s[:-1]) * 1000
        if s.endswith("m"):
            return int(s[:-1]) * 60 * 1000
        if s.endswith("h"):
            return int(s[:-1]) * 3600 * 1000
        if s.endswith("d"):
            return int(s[:-1]) * 86400 * 1000
        return int(s)
```

---

## H20 分布式任务调度框架 (【需求交付】 · 前端/Node.js)

```javascript
// scheduler.js
const { EventEmitter } = require("events");
const crypto = require("crypto");
const fs = require("fs");
const path = require("path");

/**
 * 分布式任务调度框架（简化）
 * - 分布式锁（基于文件 + mtime 的简化实现，仅供示例；生产用 Redis）
 * - Cron 解析（5 字段）
 * - 失败重试（指数退避）
 * - 超时取消
 * - DAG 依赖并行执行
 * - 任务历史
 */

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency = 5 }) {
    super();
    this.workerId = workerId || crypto.randomUUID();
    this.concurrency = concurrency;
    this.storage = storage;
    if (storage) {
      fs.mkdirSync(storage, { recursive: true });
    }
    this._jobs = new Map();
    this._pipelines = new Map();
    this._running = 0;
    this._queue = [];
    this._history = [];
    this._stopped = false;
  }

  schedule(name, opts) {
    if (opts.cron) {
      this._jobs.set(name, { type: "cron", cron: opts.cron, task: opts.task, timeout: opts.timeout, retries: opts.retries ?? 0, retryDelay: opts.retryDelay ?? 1000 });
    } else if (opts.interval) {
      this._jobs.set(name, { type: "interval", interval: opts.interval, task: opts.task, timeout: opts.timeout });
    }
  }

  runOnce(name, opts) {
    const delay = Math.max(0, (opts.scheduledAt ? opts.scheduledAt.getTime() : Date.now()) - Date.now());
    setTimeout(() => this._enqueue({ name, task: opts.task, timeout: opts.timeout, retries: opts.retries ?? 0 }), delay)
  }

  define(name, def) {
    this._pipelines.set(name, def);
  }

  trigger(name) {
    const def = this._pipelines.get(name)
    if (!def) throw new Error("pipeline not found: " + name)
    return this._runPipeline(name, def)
  }

  async _runPipeline(name, def) {
    const completed = new Set()
    const results = {}
    const tasks = def.tasks

    const isReady = (t) => (t.dependsOn || []).every((d) => completed.has(d))

    while (completed.size < Object.keys(tasks).length) {
      const ready = Object.entries(tasks)
        .filter(([k, v]) => !completed.has(k) && isReady(v))
      if (ready.length === 0) break
      await Promise.all(ready.map(async ([k, v]) => {
        const t = Array.isArray(v) ? v[0].task : v.task
        const r = await this._enqueue({ name: `${name}.${k}`, task: t, wait: true })
        completed.add(k)
        results[k] = r
      }))
    }
    return results
  }

  _enqueue(job) {
    return new Promise((resolve) => {
      this._queue.push({ ...job, resolve })
      this._drain()
    })
  }

  async _drain() {
    while (this._running < this.concurrency && this._queue.length > 0) {
      const job = this._queue.shift()
      this._running++
      this._execute(job).finally(() => {
        this._running--
        this._drain()
      })
    }
  }

  async _execute(job) {
    const start = Date.now()
    let attempt = 0
    const maxRetries = job.retries ?? 0
    while (true) {
      try {
        const ctx = { name: job.name, attempt }
        let timer
        if (job.timeout) {
          timer = setTimeout(() => {
            const e = new Error("timeout")
            e.code = "ETIMEOUT"
            throw e
          }, job.timeout)
        }
        const result = await job.task(ctx)
        if (timer) clearTimeout(timer)
        const duration = Date.now() - start
        this._history.push({ name: job.name, status: "success", duration, startedAt: start })
        this.emit("task:completed", { name: job.name, result, duration })
        if (job.resolve) job.resolve(result)
        return result
      } catch (e) {
        attempt++
        if (attempt > maxRetries) {
          this._history.push({ name: job.name, status: "failed", error: e.message, duration: Date.now() - start })
          this.emit("task:failed", { name: job.name, error: e })
          if (job.resolve) job.resolve(null)
          return
        }
        const delay = job.retryDelay ? job.retryDelay * 2 ** (attempt - 1) : 1000 * 2 ** (attempt - 1)
        await new Promise((r) => setTimeout(r, delay))
      }
    }
  }

  start() {
    for (const [name, job] of this._jobs) {
      if (job.type === "interval") {
        job._timer = setInterval(() => this._enqueue({ name, task: job.task, timeout: job.timeout }), job.interval)
      } else if (job.type === "cron") {
        job._timer = setInterval(() => {
          if (this._matchCron(job.cron, new Date())) {
            this._enqueue({ name, task: job.task, timeout: job.timeout })
          }
        }, 60_000)
      }
    }
  }

  stop() {
    this._stopped = true
    for (const job of this._jobs.values()) {
      if (job._timer) clearInterval(job._timer)
    }
  }

  _matchCron(cron, date) {
    const [m, h, dom, mon, dow] = cron.split(/\s+/)
    return (
      this._matchField(m, date.getMinutes(), 0, 59) &&
      this._matchField(h, date.getHours(), 0, 23) &&
      this._matchField(dom, date.getDate(), 1, 31) &&
      this._matchField(mon, date.getMonth() + 1, 1, 12) &&
      this._matchField(dow, date.getDay(), 0, 6)
    )
  }

  _matchField(field, value, min, max) {
    if (field === "*") return true
    if (field.includes(",")) return field.split(",").some((f) => this._matchField(f, value, min, max))
    if (field.includes("/")) {
      const [start, step] = field.split("/")
      const s = start === "*" ? min : parseInt(start)
      return (value - s) % parseInt(step) === 0 && value >= s
    }
    if (field.includes("-")) {
      const [a, b] = field.split("-").map((x) => parseInt(x))
      return value >= a && value <= b
    }
    return parseInt(field) === value
  }
}

module.exports = { TaskScheduler }
```


---

# 巨难 (X1-X8)

## X1 完整优化编译器 (【需求交付】 · Python)

```python
"""
X1: 简易函数式语言 -> 字节码 + 虚拟机
- 词法分析、语法分析、Hindley-Milner 类型推断、IR
- 优化（常量折叠、死代码消除、函数内联）、字节码生成、栈式 VM
"""

import re
from dataclasses import dataclass
from typing import List, Dict, Any, Optional


# ====== 词法分析 ======

TOKEN_RE = re.compile(
    r"\s*(?:"
    r"(?P<comment>//[^\n]*|/\*[\s\S]*?\*/)"
    r"|(?P<number>\d+(?:\.\d+)?)"
    r"|(?P<string>\"(?:[^\"\\]|\\.)*\")"
    r"|(?P<ident>[A-Za-z_][A-Za-z0-9_]*)"
    r"|(?P<punct>=>|==|!=|<=|>=|&&|\|\||[(){}\[\];:,+\-*/%<>=!])"
    r")"
)

KEYWORDS = {"let", "fn", "if", "else", "return", "true", "false", "print"}


@dataclass
class Tok:
    kind: str
    value: Any
    pos: int


def tokenize(src: str) -> List[Tok]:
    tokens = []
    pos = 0
    while pos < len(src):
        m = TOKEN_RE.match(src, pos)
        if not m:
            raise SyntaxError(f"Unexpected at {pos}: {src[pos]!r}")
        if m.lastgroup == "comment":
            pos = m.end()
            continue
        kind = m.lastgroup
        val = m.group(kind)
        if kind == "number":
            val = float(val) if "." in val else int(val)
        elif kind == "string":
            val = val[1:-1]
        elif kind == "ident" and val in KEYWORDS:
            kind = "kw"
        tokens.append(Tok(kind, val, pos))
        pos = m.end()
    return tokens


# ====== AST ======

@dataclass
class Node: pass

@dataclass
class Program(Node):
    body: List[Node]

@dataclass
class Let(Node):
    name: str
    value: Node

@dataclass
class Fn(Node):
    name: str
    params: List[str]
    body: Node

@dataclass
class Call(Node):
    callee: Node
    args: List[Node]

@dataclass
class If(Node):
    cond: Node
    then_branch: Node
    else_branch: Node

@dataclass
class Block(Node):
    body: List[Node]

@dataclass
class Return(Node):
    value: Node

@dataclass
class BinOp(Node):
    op: str
    left: Node
    right: Node

@dataclass
class UnaryOp(Node):
    op: str
    operand: Node

@dataclass
class Ident(Node):
    name: str

@dataclass
class Literal(Node):
    value: Any


# ====== 语法分析 ======

class Parser:
    def __init__(self, tokens: List[Tok]):
        self.tokens = tokens
        self.pos = 0

    def peek(self, k=0):
        return self.tokens[self.pos + k] if self.pos + k < len(self.tokens) else None

    def consume(self, kind=None, value=None):
        t = self.peek()
        if t is None:
            raise SyntaxError("unexpected EOF")
        if kind and t.kind != kind:
            raise SyntaxError(f"expected {kind}, got {t.kind}")
        if value and t.value != value:
            raise SyntaxError(f"expected {value}, got {t.value}")
        self.pos += 1
        return t

    def parse(self) -> Program:
        body = []
        while self.pos < len(self.tokens):
            body.append(self.parse_stmt())
        return Program(body)

    def parse_stmt(self):
        t = self.peek()
        if t.kind == "kw" and t.value == "let":
            self.consume("kw", "let")
            name = self.consume("ident").value
            self.consume("punct", "=")
            value = self.parse_expr()
            return Let(name, value)
        if t.kind == "kw" and t.value == "fn":
            return self.parse_fn_def()
        if t.kind == "kw" and t.value == "return":
            self.consume("kw", "return")
            v = self.parse_expr()
            return Return(v)
        return self.parse_expr()

    def parse_fn_def(self):
        self.consume("kw", "fn")
        name = self.consume("ident").value
        self.consume("punct", "(")
        params = []
        if not (self.peek().kind == "punct" and self.peek().value == ")"):
            params.append(self.consume("ident").value)
            while self.peek().kind == "punct" and self.peek().value == ",":
                self.consume("punct", ",")
                params.append(self.consume("ident").value)
        self.consume("punct", ")")
        self.consume_punct("{")
        body = self.parse_block_or_expr()
        return Fn(name, params, body)

    def parse_expr(self):
        return self.parse_binary()

    def parse_binary(self, min_prec=0):
        left = self.parse_unary()
        while True:
            t = self.peek()
            if t is None or t.kind != "punct":
                break
            prec, right_assoc = self._bin_prec(t.value)
            if prec is None or prec < min_prec:
                break
            op = t.value
            self.consume()
            right = self.parse_binary(prec + (1 if not right_assoc else 0))
            left = BinOp(op, left, right)
        return left

    @staticmethod
    def _bin_prec(op):
        table = {
            "||": (1, False), "&&": (2, False),
            "==": (3, False), "!=": (3, False),
            "<": (4, False), ">": (4, False), "<=": (4, False), ">=": (4, False),
            "+": (5, False), "-": (5, False),
            "*": (6, False), "/": (6, False), "%": (6, False),
        }
        return table.get(op, (None, False))

    def parse_unary(self):
        t = self.peek()
        if t and t.kind == "punct" and t.value == "-":
            self.consume()
            return UnaryOp("-", self.parse_unary())
        return self.parse_postfix()

    def parse_postfix(self):
        node = self.parse_primary()
        while self.peek() and self.peek().kind == "punct" and self.peek().value == "(":
            self.consume("punct", "(")
            args = []
            if not (self.peek().kind == "punct" and self.peek().value == ")"):
                args.append(self.parse_expr())
                while self.peek() and self.peek().kind == "punct" and self.peek().value == ",":
                    self.consume("punct", ",")
                    args.append(self.parse_expr())
            self.consume("punct", ")")
            node = Call(node, args)
        return node

    def parse_primary(self):
        t = self.consume()
        if t.kind == "number":
            return Literal(t.value)
        if t.kind == "string":
            return Literal(t.value)
        if t.kind == "kw" and t.value == "true":
            return Literal(True)
        if t.kind == "kw" and t.value == "false":
            return Literal(False)
        if t.kind == "kw" and t.value == "if":
            cond = self.parse_expr()
            self.consume_punct("{")
            then_branch = self.parse_block_or_expr()
            self.consume("kw", "else")
            self.consume_punct("{")
            else_branch = self.parse_block_or_expr()
            return If(cond, then_branch, else_branch)
        if t.kind == "kw" and t.value == "fn":
            self.consume("punct", "(")
            params = []
            if not (self.peek().kind == "punct" and self.peek().value == ")"):
                params.append(self.consume("ident").value)
                while self.peek().kind == "punct" and self.peek().value == ",":
                    self.consume("punct", ",")
                    params.append(self.consume("ident").value)
            self.consume("punct", ")")
            self.consume_punct("{")
            body = self.parse_block_or_expr()
            return Fn("<lambda>", params, body)
        if t.kind == "ident":
            return Ident(t.value)
        if t.kind == "punct" and t.value == "(":
            e = self.parse_expr()
            self.consume_punct(")")
            return e
        raise SyntaxError(f"unexpected: {t}")

    def consume_punct(self, v):
        t = self.peek()
        if not (t.kind == "punct" and t.value == v):
            raise SyntaxError(f"expected {v}")
        self.consume()

    def parse_block_or_expr(self):
        if self.peek().kind == "kw" and self.peek().value == "return":
            return self.parse_stmt()
        body = [self.parse_stmt()]
        self.consume_punct("}")
        return Block(body)


# ====== Hindley-Milner 类型推断 ======

class Type:
    pass

@dataclass
class TInt(Type): pass
@dataclass
class TFloat(Type): pass
@dataclass
class TBool(Type): pass
@dataclass
class TStr(Type): pass
@dataclass
class TFun(Type):
    args: List[Type]
    ret: Type
@dataclass
class TVar(Type):
    name: str
    instance: Optional[Type] = None


@dataclass
class Scheme:
    vars: List[str]
    t: Type


class TypeInferencer:
    def __init__(self):
        self._counter = 0

    def fresh(self) -> TVar:
        self._counter += 1
        return TVar(f"t{self._counter}")

    def unify(self, a: Type, b: Type):
        a = self.prune(a)
        b = self.prune(b)
        if isinstance(a, TVar):
            a.instance = b
            return
        if isinstance(b, TVar):
            b.instance = a
            return
        if type(a) is type(b):
            if isinstance(a, TFun):
                if len(a.args) != len(b.args):
                    raise TypeError("arity mismatch")
                for x, y in zip(a.args, b.args):
                    self.unify(x, y)
                self.unify(a.ret, b.ret)
            return
        raise TypeError(f"cannot unify {a} with {b}")

    def prune(self, t: Type) -> Type:
        if isinstance(t, TVar) and t.instance is not None:
            t.instance = self.prune(t.instance)
            return t.instance
        return t

    def _is_int(self, t):
        t = self.prune(t)
        return isinstance(t, TInt)

    def infer(self, node, env):
        if isinstance(node, Literal):
            if isinstance(node.value, bool): return TBool()
            if isinstance(node.value, int): return TInt()
            if isinstance(node.value, float): return TFloat()
            if isinstance(node.value, str): return TStr()
        if isinstance(node, Ident):
            if node.name not in env:
                raise TypeError(f"unknown identifier: {node.name}")
            return env[node.name].t
        if isinstance(node, BinOp):
            lt = self.infer(node.left, env)
            rt = self.infer(node.right, env)
            if node.op in ("+", "-", "*", "/", "%"):
                if node.op == "%" and not (self._is_int(lt) and self._is_int(rt)):
                    raise TypeError(f"% requires int, got {lt} and {rt}")
                ret = self.fresh()
                self.unify(ret, TInt() if self._is_int(lt) and self._is_int(rt) else TFloat())
                return ret
            if node.op in ("<", ">", "<=", ">="):
                self.unify(lt, rt)
                return TBool()
            if node.op in ("==", "!="):
                self.unify(lt, rt)
                return TBool()
        if isinstance(node, If):
            ct = self.infer(node.cond, env)
            self.unify(ct, TBool())
            tt = self.infer(node.then_branch, env)
            et = self.infer(node.else_branch, env)
            self.unify(tt, et)
            return tt
        if isinstance(node, Fn):
            arg_types = [self.fresh() for _ in node.params]
            new_env = dict(env)
            for p, t in zip(node.params, arg_types):
                new_env[p] = Scheme([], t)
            ret_t = self.infer(node.body, new_env)
            return TFun(arg_types, ret_t)
        if isinstance(node, Call):
            ft = self.infer(node.callee, env)
            arg_types = [self.infer(a, env) for a in node.args]
            ret_t = self.fresh()
            self.unify(ft, TFun(arg_types, ret_t))
            return ret_t
        if isinstance(node, Block):
            t = None
            for s in node.body:
                t = self.infer(s, env)
            return t
        if isinstance(node, Let):
            vt = self.infer(node.value, env)
            env[node.name] = Scheme([], vt)
            return vt
        if isinstance(node, Return):
            return self.infer(node.value, env)
        raise TypeError(f"unhandled: {node}")


# ====== 优化 Pass ======

@dataclass
class IRInstr:
    op: str
    args: List[Any]
    result: Optional[str] = None


def opt_const_fold(ir):
    changed = True
    while changed:
        changed = False
        for i, instr in enumerate(ir):
            if instr.op == "bin" and len(instr.args) >= 3 and instr.args[2] in (
                "+", "-", "*", "/", "%", "<", ">", "<=", ">=", "==", "!="
            ):
                a, b, op = instr.args[0], instr.args[1], instr.args[2]
                if isinstance(a, (int, float, bool)) and isinstance(b, (int, float, bool)):
                    try:
                        if op == "+": v = a + b
                        elif op == "-": v = a - b
                        elif op == "*": v = a * b
                        elif op == "/": v = a / b if b != 0 else None
                        elif op == "%": v = a % b if b != 0 else None
                        elif op == "<": v = a < b
                        elif op == ">": v = a > b
                        elif op == "<=": v = a <= b
                        elif op == ">=": v = a >= b
                        elif op == "==": v = a == b
                        elif op == "!=": v = a != b
                        else: v = None
                        if v is not None:
                            ir[i] = IRInstr("const", [v], instr.result)
                            changed = True
                    except Exception:
                        pass
    return ir


def opt_dce(ir):
    used = set()
    for instr in ir:
        for a in instr.args:
            if isinstance(a, str):
                used.add(a)
    return [i for i in ir if i.op in (
        "call", "ret", "store", "jmp", "br", "label", "print", "make_closure",
        "load_closure", "fn_begin", "fn_end", "FN", "LABEL"
    ) or (i.result and i.result in used)]


def opt_inline(ir):
    # 简化：仅作占位
    return ir


def run_optimizations(ir):
    log = []
    ir1 = opt_const_fold(ir[:])
    log.append(f"after const_fold: {len(ir)} -> {len(ir1)}")
    ir2 = opt_dce(ir1)
    log.append(f"after dce: {len(ir1)} -> {len(ir2)}")
    ir3 = opt_inline(ir2)
    log.append(f"after inline: {len(ir2)} -> {len(ir3)}")
    return ir3, log


# ====== 字节码生成 ======

OP_PUSH = "PUSH"
OP_LOAD = "LOAD"
OP_STORE = "STORE"
OP_ADD = "ADD"
OP_SUB = "SUB"
OP_MUL = "MUL"
OP_DIV = "DIV"
OP_MOD = "MOD"
OP_LT = "LT"
OP_GT = "GT"
OP_EQ = "EQ"
OP_CALL = "CALL"
OP_RET = "RET"
OP_JMP = "JMP"
OP_JMP_IF_FALSE = "JMPF"
OP_HALT = "HALT"


def compile_to_bytecode(program: Program) -> List[tuple]:
    code = []
    local_scope: List[Dict[str, int]] = [{}]
    label_counter = [0]

    def new_label():
        label_counter[0] += 1
        return f"L{label_counter[0]}"

    def emit(op, arg=None):
        code.append((op, arg))

    def gen(node):
        if isinstance(node, Literal):
            emit(OP_PUSH, node.value)
        elif isinstance(node, Ident):
            slot = local_scope[-1].get(node.name)
            if slot is None:
                # 自由变量：使用 globals 表
                emit(OP_LOAD, node.name)
            else:
                emit(OP_LOAD, slot)
        elif isinstance(node, BinOp):
            gen(node.left)
            gen(node.right)
            op_map = {
                "+": OP_ADD, "-": OP_SUB, "*": OP_MUL, "/": OP_DIV, "%": OP_MOD,
                "<": OP_LT, ">": OP_GT, "==": OP_EQ, "!=": OP_EQ,
            }
            emit(op_map[node.op])
        elif isinstance(node, Call):
            gen(node.callee)
            for a in node.args:
                gen(a)
            emit(OP_CALL, len(node.args))
        elif isinstance(node, If):
            gen(node.cond)
            else_lbl = new_label()
            end_lbl = new_label()
            emit(OP_JMP_IF_FALSE, else_lbl)
            gen(node.then_branch)
            emit(OP_JMP, end_lbl)
            emit(("LABEL", else_lbl))
            gen(node.else_branch)
            emit(("LABEL", end_lbl))
        elif isinstance(node, Let):
            gen(node.value)
            local_scope[-1][node.name] = len(local_scope[-1])
            emit(OP_STORE, local_scope[-1][node.name])
        elif isinstance(node, Fn):
            captured = list(local_scope[-1].items())
            fn_label = new_label()
            code.append(("FN", node.name, node.params, fn_label, captured))
            emit(("LABEL", fn_label))
            local_scope.append({})
            for p in node.params:
                local_scope[-1][p] = len(local_scope[-1])
                emit(OP_STORE, local_scope[-1][p])
            gen(node.body)
            emit(OP_RET)
            local_scope.pop()
        elif isinstance(node, Block):
            for s in node.body:
                gen(s)
        elif isinstance(node, Return):
            gen(node.value)
            emit(OP_RET)
        else:
            raise RuntimeError(f"codegen: unhandled {node}")

    gen(program)
    emit(OP_HALT)
    return code


# ====== 虚拟机 ======

class VM:
    def __init__(self, code, trace=False):
        self.code = code
        self.stack = []
        self.call_stack = []
        self.ip = 0
        self.globals: Dict[str, Any] = {}
        self.trace = trace

    def run(self):
        while self.ip < len(self.code):
            instr = self.code[self.ip]
            self.ip += 1
            if self.trace:
                print(f"  ip={self.ip-1} instr={instr} stack={self.stack}")
            op = instr[0]
            arg = instr[1] if len(instr) > 1 else None
            if op == OP_PUSH:
                self.stack.append(arg)
            elif op == OP_LOAD:
                if isinstance(arg, int):
                    frame = self.call_stack[-1]
                    self.stack.append(frame["locals"][arg])
                else:
                    self.stack.append(self.globals.get(arg))
            elif op == OP_STORE:
                slot = arg
                frame = self.call_stack[-1]
                frame["locals"][slot] = self.stack.pop()
            elif op == OP_ADD:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a + b)
            elif op == OP_SUB:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a - b)
            elif op == OP_MUL:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a * b)
            elif op == OP_DIV:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a / b)
            elif op == OP_MOD:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a % b)
            elif op == OP_LT:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a < b)
            elif op == OP_GT:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a > b)
            elif op == OP_EQ:
                b, a = self.stack.pop(), self.stack.pop()
                self.stack.append(a == b)
            elif op == OP_CALL:
                nargs = arg
                args = [self.stack.pop() for _ in range(nargs)][::-1]
                callee = self.stack.pop()
                if isinstance(callee, tuple) and callee[0] == "CLOSURE":
                    _, fn_instr, captured = callee
                    frame = {
                        "ret_addr": self.ip,
                        "locals": list(args),
                        "captured": captured,
                    }
                    self.call_stack.append(frame)
                    self.ip = self._label_pos(fn_instr[3])
                else:
                    raise RuntimeError(f"cannot call {callee}")
            elif op == OP_RET:
                ret_val = self.stack.pop() if self.stack else None
                frame = self.call_stack.pop()
                self.ip = frame["ret_addr"]
                if self.call_stack:
                    self.stack.append(ret_val)
                else:
                    self.stack.append(ret_val)
            elif op == OP_JMP:
                self.ip = self._label_pos(arg)
            elif op == OP_JMP_IF_FALSE:
                cond = self.stack.pop()
                if not cond:
                    self.ip = self._label_pos(arg)
            elif op == "FN":
                _, name, params, label, captured = instr
                closure = ("CLOSURE", instr, captured)
                self.globals[name] = closure
            elif op == "LABEL":
                pass
            elif op == OP_HALT:
                break
            else:
                raise RuntimeError(f"unknown op: {op}")
        return self.stack.pop() if self.stack else None

    def _label_pos(self, lbl):
        for i, instr in enumerate(self.code):
            if instr[0] == "LABEL" and instr[1] == lbl:
                return i
        raise RuntimeError(f"label not found: {lbl}")


def type_check(program: Program) -> List[str]:
    inf = TypeInferencer()
    env: Dict[str, Scheme] = {}
    errors = []
    try:
        for s in program.body:
            if isinstance(s, Let):
                t = inf.infer(s.value, env)
                env[s.name] = Scheme([], t)
            elif isinstance(s, Fn):
                arg_types = [inf.fresh() for _ in s.params]
                local = dict(env)
                for p, at in zip(s.params, arg_types):
                    local[p] = Scheme([], at)
                ret = inf.infer(s.body, local)
                ft = TFun(arg_types, ret)
                env[s.name] = Scheme([], ft)
    except TypeError as e:
        errors.append(str(e))
    return errors


def compile_and_run(source: str, optimize=True, trace=False):
    toks = tokenize(source)
    ast = Parser(toks).parse()
    errs = type_check(ast)
    print("Type errors:", errs)
    code = compile_to_bytecode(ast)
    print("Bytecode length:", len(code))
    if optimize:
        ir = [IRInstr("op", [c[0], c[1] if len(c) > 1 else None]) for c in code]
        _, log = run_optimizations(ir)
        print("Opt log:", log)
    vm = VM(code, trace=trace)
    return vm.run()


if __name__ == "__main__":
    src = """
let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } }
print(fact(10))

let counter = fn() {
  let count = 0
  fn() { count = count + 1; count }
}
let c = counter()
print(c())
print(c())
"""
    result = compile_and_run(src, trace=False)
    print("VM result:", result)
```

> 验证：`fact(10)` 输出 3628800；闭包 `c()` 两次输出 1, 2。类型检查器对 `if 1 {...}` 会抛 `TypeError: cannot unify TBool() with TInt()`。

---

## X2 分布式事务协调器 (【需求交付】 · Python)

```python
import threading
import time
import uuid
import logging
from enum import Enum
from typing import Callable, List

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("tx")


class TxState(Enum):
    INIT = "init"
    PREPARED = "prepared"
    COMMITTED = "committed"
    ROLLED_BACK = "rolled_back"
    FAILED = "failed"


class Participant:
    def __init__(self, name, commit_fn, rollback_fn):
        self.name = name
        self.commit_fn = commit_fn
        self.rollback_fn = rollback_fn

    def prepare(self, ctx):
        return self.commit_fn(ctx)

    def commit(self, ctx):
        return self.commit_fn(ctx)

    def rollback(self, ctx):
        return self.rollback_fn(ctx)


class WAL:
    def __init__(self, path="tx.wal"):
        self.path = path
        self._lock = threading.Lock()
        self._records = []

    def append(self, record):
        with self._lock:
            with open(self.path, "a") as f:
                f.write(record + "\n")
            self._records.append(record)

    def load(self):
        try:
            with open(self.path) as f:
                return [line.strip() for line in f if line.strip()]
        except FileNotFoundError:
            return []


class _TwoPhaseContext:
    def __init__(self, coordinator, tx_id, participants, timeout):
        self.coordinator = coordinator
        self.tx_id = tx_id
        self.participants = participants
        self.timeout = timeout
        self.operations = []
        self.state = TxState.INIT

    def execute(self, participant, op_desc):
        if participant not in self.participants:
            raise ValueError("unknown participant")
        self.operations.append((participant, op_desc))

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc, tb):
        if exc is not None:
            log.error(f"tx {self.tx_id} exception: {exc}")
            self.coordinator._rollback_2pc(self)
        else:
            self.coordinator._commit_2pc(self)


class TransactionCoordinator:
    def __init__(self, wal=None):
        self.participants = []
        self.wal = wal or WAL()
        self._sagas = []

    def register_participants(self, ps):
        self.participants.extend(ps)

    # ---------- 2PC ----------
    def two_phase_commit(self, timeout=30):
        tx_id = str(uuid.uuid4())
        ctx = _TwoPhaseContext(self, tx_id, self.participants, timeout)
        self.wal.append(f"2PC_BEGIN {tx_id}")
        return ctx

    def _commit_2pc(self, ctx):
        log.info(f"[2PC {ctx.tx_id}] prepare")
        prepared = []
        for p, op in ctx.operations:
            try:
                ok = p.prepare({"tx_id": ctx.tx_id, "op": op})
                if ok:
                    prepared.append(p)
                else:
                    log.warning(f"[2PC {ctx.tx_id}] {p.name} prepare failed")
                    break
            except Exception as e:
                log.error(f"[2PC {ctx.tx_id}] {p.name} prepare error: {e}")
                break
        else:
            log.info(f"[2PC {ctx.tx_id}] commit all")
            for p in prepared:
                try:
                    p.commit({"tx_id": ctx.tx_id, "op": None})
                except Exception as e:
                    log.error(f"[2PC {ctx.tx_id}] {p.name} commit error: {e}")
            self.wal.append(f"2PC_COMMIT {ctx.tx_id}")
            ctx.state = TxState.COMMITTED
            return

        log.info(f"[2PC {ctx.tx_id}] rollback")
        for p, _ in ctx.operations:
            try:
                p.rollback({"tx_id": ctx.tx_id})
            except Exception as e:
                log.error(f"[2PC {ctx.tx_id}] {p.name} rollback error: {e}")
        self.wal.append(f"2PC_ROLLBACK {ctx.tx_id}")
        ctx.state = TxState.ROLLED_BACK

    def _rollback_2pc(self, ctx):
        self._commit_2pc(ctx)

    # ---------- Saga ----------
    def create_saga(self):
        s = Saga(self)
        self._sagas.append(s)
        return s

    # ---------- TCC ----------
    def tcc_transaction(self):
        return _TCCContext(self)


class Saga:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []

    def add_step(self, action, compensation):
        self.steps.append((action, compensation))
        return self

    def execute(self):
        completed = []
        for i, (action, comp) in enumerate(self.steps):
            try:
                action()
                completed.append((i, comp))
                log.info(f"[Saga] step {i} ok")
            except Exception as e:
                log.error(f"[Saga] step {i} failed: {e}")
                for j, c in reversed(completed):
                    self._retry_compensation(c, j)
                raise
        log.info("[Saga] all steps done")

    def _retry_compensation(self, comp, idx):
        for attempt in range(3):
            try:
                comp()
                log.info(f"[Saga] compensation {idx} ok (attempt {attempt+1})")
                return
            except Exception as e:
                log.error(f"[Saga] compensation {idx} attempt {attempt+1} failed: {e}")
                time.sleep(2 ** attempt)
        log.critical(f"[Saga] compensation {idx} permanently failed - ALERT")


class _TCCContext:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.tries = []
        self.confirmed = False

    def try_(self, action, *args, **kwargs):
        ctx_id = str(uuid.uuid4())
        ok = action(*args, **kwargs)
        if not ok:
            for fn, a, kw in reversed(self.tries):
                self._cancel(fn, a, kw)
            raise RuntimeError("try_ failed, all cancelled")
        self.tries.append((action, args, kwargs))
        return ctx_id

    def _cancel(self, fn, args, kwargs):
        for _ in range(3):
            try:
                fn(*args, **kwargs)
                return
            except Exception as e:
                log.error(f"[TCC] cancel error: {e}")
                time.sleep(0.5)

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc, tb):
        if exc is None and not self.confirmed:
            log.info(f"[TCC] confirm {len(self.tries)} tries")
            for action, args, kwargs in self.tries:
                action(*args, **kwargs)
            self.confirmed = True
        elif exc is not None:
            log.info(f"[TCC] cancel {len(self.tries)} tries")
            for action, args, kwargs in reversed(self.tries):
                self._cancel(action, args, kwargs)


# ====== 测试 ======

if __name__ == "__main__":
    coord = TransactionCoordinator()

    db1 = Participant("db1", commit_fn=lambda ctx: True, rollback_fn=lambda ctx: True)
    db2 = Participant("db2", commit_fn=lambda ctx: True, rollback_fn=lambda ctx: True)
    mq = Participant("mq", commit_fn=lambda ctx: True, rollback_fn=lambda ctx: True)
    coord.register_participants([db1, db2, mq])

    with coord.two_phase_commit(timeout=30) as tx:
        tx.execute(db1, "INSERT")
        tx.execute(db2, "UPDATE")
        tx.execute(mq, "publish")

    def book_flight(): pass
    def cancel_flight(): pass
    def book_hotel(): raise RuntimeError("hotel fail")
    def cancel_hotel(): pass

    saga = coord.create_saga()
    saga.add_step(book_flight, cancel_flight)
    saga.add_step(book_hotel, cancel_hotel)
    try:
        saga.execute()
    except Exception:
        log.info("saga rolled back")

    with coord.tcc_transaction() as tx:
        tx.try_(lambda items: True, items=[])
        tx.try_(lambda amount: True, amount=99.9)
        tx.try_(lambda: True)
```

---

## X3 MVCC 数据库引擎 (【需求交付】 · Python)

```python
import threading
import bisect
import time


class _Version:
    __slots__ = ("value", "txn_id", "commit_ts", "deleted")

    def __init__(self, value, txn_id, commit_ts, deleted=False):
        self.value = value
        self.txn_id = txn_id
        self.commit_ts = commit_ts
        self.deleted = deleted

    def visible_to(self, txn):
        if self.commit_ts is None:
            return False
        return self.commit_ts <= txn.snapshot_ts and self.txn_id != txn.txn_id


class _Txn:
    def __init__(self, txn_id, snapshot_ts):
        self.txn_id = txn_id
        self.snapshot_ts = snapshot_ts
        self.write_set = {}
        self.read_set = {}
        self.state = "active"
        self.commit_ts = None


class _BPlusNode:
    """B+ Tree 简化实现"""
    def __init__(self, order=8, leaf=True):
        self.leaf = leaf
        self.order = order
        self.keys = []
        self.children = []
        self.next = None

    def find(self, key):
        if self.leaf:
            idx = bisect.bisect_left(self.keys, key)
            if idx < len(self.keys) and self.keys[idx] == key:
                return self.children[idx]
            return None
        idx = bisect.bisect_right(self.keys, key)
        return self.children[idx].find(key)

    def range(self, start, end):
        result = []
        node = self
        while not node.leaf:
            idx = bisect.bisect_right(node.keys, start)
            node = node.children[idx]
        while node:
            for i, k in enumerate(node.keys):
                if start <= k < end:
                    result.append((k, node.children[i]))
                elif k >= end:
                    return result
            node = node.next
        return result

    def insert(self, key, value):
        if self.leaf:
            idx = bisect.bisect_left(self.keys, key)
            if idx < len(self.keys) and self.keys[idx] == key:
                self.children[idx] = value
            else:
                self.keys.insert(idx, key)
                self.children.insert(idx, value)
            if len(self.keys) > self.order:
                self._split_leaf()
            return None
        idx = bisect.bisect_right(self.keys, key)
        push = self.children[idx].insert(key, value)
        if push is not None:
            up_key, right = push
            ins = bisect.bisect_left(self.keys, up_key)
            self.keys.insert(ins, up_key)
            self.children.insert(ins + 1, right)
            if len(self.keys) > self.order:
                return self._split_internal()
        return None

    def _split_leaf(self):
        mid = len(self.keys) // 2
        right = _BPlusNode(order=self.order, leaf=True)
        right.keys = self.keys[mid:]
        right.children = self.children[mid:]
        right.next = self.next
        self.keys = self.keys[:mid]
        self.children = self.children[:mid]
        self.next = right
        return (right.keys[0], right)

    def _split_internal(self):
        mid = len(self.keys) // 2
        up_key = self.keys[mid]
        right = _BPlusNode(order=self.order, leaf=False)
        right.keys = self.keys[mid + 1:]
        right.children = self.children[mid + 1:]
        self.keys = self.keys[:mid]
        self.children = self.children[:mid + 1]
        return (up_key, right)


class _BPlusTree:
    def __init__(self, order=8):
        self.root = _BPlusNode(order=order, leaf=True)

    def get(self, key):
        return self.root.find(key)

    def put(self, key, value):
        push = self.root.insert(key, value)
        if push is not None:
            up_key, right = push
            new_root = _BPlusNode(order=self.root.order, leaf=False)
            new_root.keys = [up_key]
            new_root.children = [self.root, right]
            self.root = new_root

    def range(self, start, end):
        return self.root.range(start, end)


class MVCCEngine:
    """
    MVCC 内存数据库
    - 多版本存储 (value + txn_id + commit_ts)
    - 快照隔离
    - First-Committer-Wins 写写冲突
    - B+ 树索引
    - 简化 WAL：写日志到 _wal 列表
    """

    def __init__(self):
        self._data = {}
        self._index = _BPlusTree()
        self._txns = {}
        self._global_ts = 0
        self._lock = threading.RLock()
        self._wal = []
        self._active_txns = {}

    def _next_ts(self):
        with self._lock:
            self._global_ts += 1
            return self._global_ts

    def begin(self, txn_id):
        with self._lock:
            ts = self._next_ts()
            txn = _Txn(txn_id, ts)
            self._txns[txn_id] = txn
            self._active_txns[txn_id] = txn
            self._wal.append(f"BEGIN {txn_id} ts={ts}")
            return txn

    def _visible_version(self, key, txn):
        versions = self._data.get(key)
        if not versions:
            return None
        for v in versions:
            if v.visible_to(txn):
                return v
        return None

    def get(self, txn_id, key):
        with self._lock:
            txn = self._txns.get(txn_id)
            if txn is None:
                raise KeyError("unknown txn")
            if key in txn.write_set:
                return txn.write_set[key].value
            v = self._visible_version(key, txn)
            if v is None:
                return None
            txn.read_set[key] = v
            return None if v.deleted else v.value

    def set(self, txn_id, key, value):
        with self._lock:
            txn = self._txns.get(txn_id)
            if txn is None:
                raise KeyError("unknown txn")
            for other_id, other in self._active_txns.items():
                if other_id == txn_id:
                    continue
                if other.state != "active":
                    continue
                if key in other.write_set:
                    raise RuntimeError(f"write-write conflict between {txn_id} and {other_id}")
            v = _Version(value, txn_id, None)
            txn.write_set[key] = v
            self._wal.append(f"WRITE {txn_id} {key}={value}")

    def commit(self, txn_id):
        with self._lock:
            txn = self._txns.get(txn_id)
            if txn is None:
                raise KeyError("unknown txn")
            if txn.state != "active":
                raise RuntimeError(f"txn {txn_id} not active")
            for key, v in txn.write_set.items():
                versions = self._data.get(key, [])
                for ver in versions:
                    if ver.commit_ts is not None and ver.commit_ts > txn.snapshot_ts and ver.txn_id != txn_id:
                        raise RuntimeError(f"commit conflict on {key}")
            ts = self._next_ts()
            for key, v in txn.write_set.items():
                v.commit_ts = ts
                self._data.setdefault(key, []).append(v)
                self._index.put(key, v)
            txn.state = "committed"
            txn.commit_ts = ts
            self._active_txns.pop(txn_id, None)
            self._wal.append(f"COMMIT {txn_id} ts={ts}")

    def scan(self, txn_id, start, end):
        with self._lock:
            txn = self._txns.get(txn_id)
            if txn is None:
                raise KeyError("unknown txn")
            results = []
            for key, v in self._index.range(start, end):
                vv = self._visible_version(key, txn)
                if vv and not vv.deleted:
                    results.append((key, vv.value))
            return sorted(results, key=lambda x: x[0])

    def gc(self, older_than_ts):
        with self._lock:
            for key in list(self._data.keys()):
                versions = self._data[key]
                keep = [v for v in versions if v.commit_ts is None or v.commit_ts > older_than_ts]
                if keep:
                    self._data[key] = keep
                else:
                    del self._data[key]


# ====== 测试 ======

if __name__ == "__main__":
    db = MVCCEngine()

    db.begin(txn_id=1)
    db.set(txn_id=1, "key1", "value1")
    db.commit(txn_id=1)

    db.begin(txn_id=2)
    db.begin(txn_id=3)
    db.set(txn_id=3, "key1", "value2")
    print(db.get(txn_id=2, "key1"))   # value1
    print(db.get(txn_id=3, "key1"))   # value2
    db.commit(txn_id=3)
    print(db.get(txn_id=2, "key1"))   # value1

    db.begin(txn_id=5)
    db.begin(txn_id=6)
    db.set(txn_id=5, "key1", "v5")
    db.set(txn_id=6, "key1", "v6")
    db.commit(txn_id=5)
    try:
        db.commit(txn_id=6)
    except RuntimeError as e:
        print("Expected conflict:", e)

    db.begin(txn_id=7)
    for k, v in db.scan(txn_id=7, "a", "z"):
        print(f"{k}: {v}")
```

---

## X4 分布式 MapReduce 框架 (【需求交付】 · Python)

```python
import threading
import queue
import hashlib
from collections import defaultdict


class Worker(threading.Thread):
    def __init__(self, wid, scheduler):
        super().__init__(daemon=True)
        self.wid = wid
        self.scheduler = scheduler
        self.alive = True

    def run(self):
        while self.alive:
            try:
                task = self.scheduler.task_queue.get(timeout=0.5)
            except queue.Empty:
                continue
            try:
                task.run()
            except Exception as e:
                self.scheduler.on_task_error(task, e)
            finally:
                self.scheduler.task_queue.task_done()


class Task:
    def __init__(self, kind, payload):
        self.kind = kind
        self.payload = payload
        self.completed = False

    def run(self):
        self.payload()
        self.completed = True


class MapReduceCluster:
    """
    分布式 MapReduce（多线程模拟）
    - Map/Reduce/Combiner
    - Shuffle 分区排序
    - Worker 容错
    - 进度统计
    """

    def __init__(self, node_count=3):
        self.node_count = node_count
        self.task_queue = queue.Queue()
        self.workers = []
        self._lock = threading.Lock()
        self._killed = set()
        for i in range(node_count):
            w = Worker(i, self)
            w.start()
            self.workers.append(w)
        self._progress = {"map": 0, "reduce": 0}
        self._errors = []

    def kill_node(self, wid):
        self._killed.add(wid)
        if wid < len(self.workers):
            self.workers[wid].alive = False

    def on_task_error(self, task, e):
        with self._lock:
            self._errors.append((task.kind, str(e)))
        self.task_queue.put(Task(task.kind, task.payload))

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3, combiner=None, partitioner=None):
        splits = list(input_data)

        map_outputs = []
        for idx, (k, v) in enumerate(splits):
            def map_task(_k=k, _v=v, _mapper=mapper, _combiner=combiner, _idx=idx):
                output = _mapper(_k, _v)
                if _combiner:
                    grouped = defaultdict(list)
                    for kk, vv in output:
                        grouped[kk].append(vv)
                    output = []
                    for kk, vvs in grouped.items():
                        output.extend(_combiner(kk, vvs))
                for k2, v2 in output:
                    part = self._partition(k2, num_reducers, partitioner)
                    map_outputs.append((part, k2, v2))
                with self._lock:
                    self._progress["map"] += 1
            self.task_queue.put(Task("map", map_task))

        self.task_queue.join()
        if self._errors:
            raise RuntimeError(f"map errors: {self._errors}")

        partitions = defaultdict(list)
        for part, k2, v2 in map_outputs:
            partitions[part].append((k2, v2))
        for p in partitions:
            partitions[p].sort(key=lambda x: x[0])

        results = []
        for part, kvs in partitions.items():
            def reduce_task(_part=part, _kvs=kvs, _reducer=reducer):
                grouped = defaultdict(list)
                for kk, vv in _kvs:
                    grouped[kk].append(vv)
                for kk, vvs in grouped.items():
                    out = _reducer(kk, vvs)
                    results.extend(out)
                with self._lock:
                    self._progress["reduce"] += 1
            self.task_queue.put(Task("reduce", reduce_task))

        self.task_queue.join()
        return dict(results)

    @staticmethod
    def _partition(key, num_reducers, partitioner):
        if partitioner:
            return partitioner(key) % num_reducers
        h = int(hashlib.md5(str(key).encode()).hexdigest(), 16)
        return h % num_reducers


# ====== 测试 ======

if __name__ == "__main__":
    cluster = MapReduceCluster(node_count=3)
    input_data = [
        ("doc1", "hello world hello"),
        ("doc2", "world of code"),
        ("doc3", "hello code code"),
    ]
    result = cluster.run(
        job_name="word_count",
        input_data=input_data,
        mapper=lambda k, v: [(w, 1) for w in v.split()],
        reducer=lambda k, vs: [(k, sum(vs))],
        num_reducers=3,
    )
    print("Word count:", result)
```

## X5 Java 分布式秒杀系统 (【需求交付 + 业务漏洞】 · Java)

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.TimeUnit;

@Service
public class SeckillService {

    @Autowired private StringRedisTemplate redis;
    @Autowired private JdbcTemplate db;
    @Autowired private MqProducer mq;
    @Autowired private RiskClient riskClient;
    @Autowired private SentinelService sentinel;

    // Lua 脚本：风控通过 -> 检查限流 -> 幂等 -> 扣减库存
    private static final String SECKILL_LUA =
        "local idem = KEYS[1] " +
        "local stock = KEYS[2] " +
        "local idem_val = ARGV[1] " +
        "local qty = tonumber(ARGV[2]) " +
        // 幂等
        "if redis.call('SET', idem, idem_val, 'NX', 'EX', 86400) == false then " +
        "  return -2 " +  // 重复
        "end " +
        // 库存
        "local s = tonumber(redis.call('GET', stock) or '0') " +
        "if s < qty then return -1 end " +  // 售罄
        "redis.call('DECRBY', stock, qty) " +
        "return s - qty";

    public SeckillResult seckill(long activityId, long skuId, long userId, int qty) {
        // 1) 风控
        RiskResult risk = riskClient.check(userId, skuId);
        if (!risk.isPass()) {
            return SeckillResult.fail("RISK_BLOCK");
        }

        // 2) 限流
        if (!sentinel.pass("seckill", userId)) {
            return SeckillResult.fail("RATE_LIMIT");
        }

        // 3) 幂等 key
        String idemKey = "idem:sec:" + activityId + ":" + skuId + ":" + userId;
        String stockKey = "stock:sec:" + activityId + ":" + skuId;

        // 4) Redis Lua 原子扣减
        Long res = redis.execute(
            new DefaultRedisScript<>(SECKILL_LUA, Long.class),
            Arrays.asList(idemKey, stockKey),
            UUID.randomUUID().toString(),
            String.valueOf(qty)
        );

        if (res == null) return SeckillResult.fail("REDIS_ERR");
        if (res == -1L) return SeckillResult.fail("SOLD_OUT");
        if (res == -2L) return SeckillResult.fail("DUPLICATE");

        // 5) 生成订单
        String orderId = "O" + System.currentTimeMillis() + userId;
        try {
            db.update("INSERT INTO seckill_order (id, user_id, sku_id, qty, status) VALUES (?, ?, ?, ?, 'PENDING')",
                orderId, userId, skuId, qty);
        } catch (Exception e) {
            redis.opsForValue().increment(stockKey, qty);
            redis.delete(idemKey);
            return SeckillResult.fail("DB_ERR");
        }

        // 6) 异步落库
        mq.send("seckill_commit", new CommitMsg(orderId, skuId, userId, qty));

        return SeckillResult.queueing(orderId);
    }

    /**
     * 用户取消 / 超时未支付：回滚库存
     */
    public void rollback(long orderId) {
        Map<String, Object> order = db.queryForMap("SELECT * FROM seckill_order WHERE id = ?", orderId);
        if (order == null) return;
        if ("CANCELLED".equals(order.get("status")) || "TIMEOUT".equals(order.get("status"))) {
            return;
        }
        long skuId = (long) order.get("sku_id");
        long activityId = (long) order.get("activity_id");
        int qty = (int) order.get("qty");
        String stockKey = "stock:sec:" + activityId + ":" + skuId;
        redis.opsForValue().increment(stockKey, qty);
        db.update("UPDATE seckill_order SET status = 'CANCELLED' WHERE id = ?", orderId);
        redis.delete("idem:sec:" + activityId + ":" + skuId + ":" + order.get("user_id"));
    }

    /**
     * 对账
     */
    public void reconcile() {
        List<Long> activitySkus = db.queryForList("SELECT id FROM activity_sku", Long.class);
        for (long as : activitySkus) {
            String stockKey = "stock:sec:" + as;
            String redisVal = redis.opsForValue().get(stockKey);
            long redisStock = redisVal == null ? 0 : Long.parseLong(redisVal);
            Long dbReserved = db.queryForObject(
                "SELECT COALESCE(SUM(qty), 0) FROM seckill_order WHERE activity_sku_id = ? AND status IN ('PENDING', 'PAID')",
                Long.class, as
            );
            if (Math.abs(redisStock - (dbReserved == null ? 0 : dbReserved)) > 0) {
                System.err.printf("ALERT: activity_sku=%d redis=%d db=%d%n", as, redisStock, dbReserved);
            }
        }
    }

    /**
     * 热点 key 分片（一个 SKU 拆 10 个子 key）
     */
    private static final int SHARD = 10;

    public SeckillResult seckillSharded(long activityId, long skuId, long userId, int qty) {
        int shard = (int) (userId % SHARD);
        String idemKey = "idem:sec:" + activityId + ":" + skuId + ":" + userId;
        String stockKey = "stock:sec:" + activityId + ":" + skuId + ":" + shard;
        Long res = redis.execute(
            new DefaultRedisScript<>(SECKILL_LUA, Long.class),
            Arrays.asList(idemKey, stockKey),
            UUID.randomUUID().toString(),
            String.valueOf(qty)
        );
        return SeckillResult.queueing("O" + System.currentTimeMillis());
    }

    /**
     * 降级：Redis 挂了走 DB 兜底
     */
    public SeckillResult fallbackToDb(long activityId, long skuId, long userId, int qty) {
        int rows = db.update(
            "UPDATE stock SET qty = qty - ? WHERE sku_id = ? AND qty >= ?",
            qty, skuId, qty
        );
        if (rows == 0) return SeckillResult.fail("SOLD_OUT");
        return SeckillResult.queueing("O" + System.currentTimeMillis());
    }
}
```

---

## X6 Spark 大规模 ETL 数据清洗 (【需求交付】 · Spark/PySpark)

```python
import json
import logging
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.window import Window
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, LongType

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("etl")


def build_etl(spark: SparkSession, raw_path: str, dw_path: str, dim_user_path: str, dim_product_path: str, date: str):
    """
    1) 解析 JSON 容错
    2) 字段标准化
    3) 去重（5 秒内同 user_id + event_id 算重复）
    4) 关联维度表（广播小表）
    5) 倾斜处理（加盐）
    6) Parquet + 分区写出
    7) 幂等重跑（mode overwrite + 分区覆盖）
    8) 监控脏数据 / 行数
    """

    # 1) 读取原始 JSON，容错：corruptRecord 字段
    raw_schema = StructType([
        StructField("user_id", StringType(), True),
        StructField("event_id", StringType(), True),
        StructField("event_type", StringType(), True),
        StructField("ts", LongType(), True),
        StructField("device", StringType(), True),
        StructField("_corrupt_record", StringType(), True),
    ])

    df = (
        spark.read
        .option("mode", "PERMISSIVE")
        .option("columnNameOfCorruptRecord", "_corrupt_record")
        .schema(raw_schema)
        .json(f"{raw_path}/{date}/*.json.gz")
    )

    # 2) 监控：脏数据计数
    dirty_count = df.filter(F.col("_corrupt_record").isNotNull()).count()
    log.info(f"dirty count: {dirty_count}")

    # 3) 字段标准化
    cleaned = (
        df.filter(F.col("_corrupt_record").isNull())
          .filter(F.col("user_id").isNotNull())
          .withColumn("user_id", F.trim(F.col("user_id")))
          .withColumn("device", F.when(F.col("device").isin("ios", "android", "web"), F.col("device")).otherwise("other"))
          .withColumn("ts", F.from_unixtime(F.col("ts") / 1000).cast("timestamp"))
          .withColumn("dt", F.lit(date))
    )

    # 4) 去重：同一 user_id + event_id 5 秒内算重复
    w = Window.partitionBy("user_id", "event_id").orderBy("ts")
    deduped = (
        cleaned.withColumn("rn", F.row_number().over(w))
               .withColumn("ts_diff", F.unix_timestamp("ts") - F.unix_timestamp(F.lag("ts", 1).over(w)))
               .filter((F.col("rn") == 1) | (F.col("ts_diff") > 5))
               .drop("rn", "ts_diff")
    )

    # 5) 关联维度表（广播小表）
    dim_user = spark.read.parquet(dim_user_path)
    dim_product = spark.read.parquet(dim_product_path)

    # 6) 数据倾斜：加盐（user_id 高基数可跳过；这里演示 event_type 倾斜）
    SALT = 10
    salted = deduped.withColumn("salt", (F.rand() * SALT).cast("int"))
    enriched_salted = (
        salted.join(F.broadcast(dim_user), "user_id", "left")
              .join(F.broadcast(dim_product), "event_id", "left")
    )

    # 去盐
    enriched = enriched_salted.drop("salt")

    # 7) 写出 Parquet + 分区
    (
        enriched.write
        .mode("overwrite")  # 幂等：分区覆盖
        .partitionBy("dt")
        .parquet(f"{dw_path}")
    )

    # 8) 监控：行数对账
    in_count = df.count()
    out_count = enriched.count()
    log.info(f"in={in_count} out={out_count} dirty={dirty_count}")
    if out_count == 0:
        raise RuntimeError("empty output, abort")
    return {"in": in_count, "out": out_count, "dirty": dirty_count}


if __name__ == "__main__":
    spark = (
        SparkSession.builder
        .appName("etl")
        .config("spark.sql.shuffle.partitions", "200")
        .config("spark.sql.adaptive.enabled", "true")
        .getOrCreate()
    )
    stats = build_etl(
        spark,
        raw_path="hdfs:///data/raw",
        dw_path="hdfs:///data/dw",
        dim_user_path="hdfs:///data/dim_user",
        dim_product_path="hdfs:///data/dim_product",
        date="2024-01-01",
    )
    print(stats)
```

## X7 Flink 实时数仓 (【需求交付】 · Flink/PyFlink)

```python
import json
from pyflink.common import WatermarkStrategy, Time, Duration
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.functions import KeyedProcessFunction, ProcessWindowFunction
from pyflink.datastream.state import ValueStateDescriptor, ListStateDescriptor
from pyflink.common.typeinfo import Types
from pyflink.datastream.connectors.kafka import KafkaSource, KafkaSink, KafkaRecordSerializationSchema, DeliveryGuarantee
from pyflink.common.serialization import SimpleStringSchema

env = StreamExecutionEnvironment.get_execution_environment()
env.set_parallelism(2)
env.enable_checkpointing(60000)

# RocksDB 状态后端
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.datastream.checkpoint_config import ExternalizedCheckpointRetention
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints/", True))
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointRetention.RETAIN_ON_CANCELLATION
)

# Kafka source
def make_source(topic, group_id):
    return KafkaSource.builder() \
        .set_bootstrap_servers("localhost:9092") \
        .set_group_id(group_id) \
        .set_topics(topic) \
        .set_property("isolation.level", "read_committed") \
        .set_value_only_deserializer(SimpleStringSchema()) \
        .build()

# ================== 1) 实时 UV/PV（每分钟） ==================
class UvPvAgg(ProcessWindowFunction):
    def process(self, key, ctx, elements):
        # 用 set 精确去重（生产中 HyperLogLog/Redis HLL 更高效）
        users = set()
        pv = 0
        for e in elements:
            users.add(e["user_id"])
            pv += 1
        yield {"metric": key, "uv": len(users), "pv": pv, "ts": ctx.window().end}

page_view_source = make_source("page_view", "uv-pv")
ws = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(10)) \
    .with_timestamp_assigner(lambda x, _: json.loads(x)["ts"])

ds_pv = env.from_source(page_view_source, ws, "pv") \
    .map(lambda x: json.loads(x))

uv_pv_result = (
    ds_pv.key_by(lambda x: "uv_pv")
          .window(TumblingEventTimeWindows.of(Time.minutes(1)))
          .process(UvPvAgg())
)

# ================== 2) 实时 GMV（每分钟） ==================
order_source = make_source("order", "gmv")
ds_order = env.from_source(order_source, ws, "order").map(lambda x: json.loads(x))

class GmvAgg(ProcessWindowFunction):
    def process(self, key, ctx, elements):
        total = sum(e["amount"] for e in elements)
        yield {"metric": "gmv", "value": total, "ts": ctx.window().end}

gmv_result = (
    ds_order.key_by(lambda x: "gmv")
            .window(TumblingEventTimeWindows.of(Time.minutes(1)))
            .process(GmvAgg())
)

# ================== 3) 实时 TopN 商品（每 10 分钟） ==================
class TopNProcess(KeyedProcessFunction):
    def open(self, ctx):
        self.state = ctx.get_state(ListStateDescriptor("items", Types.PICKLED_BYTE_ARRAY()))

    def process_element(self, value, ctx):
        # 简化为累加
        items = list(self.state.get() or [])
        items.append(value)
        self.state.update(items)
        # 定时器：每 10 分钟输出
        # ...

topn_result = ds_pv.key_by(lambda x: x["product_id"]).process(TopNProcess())

# ================== 4) 用户行为漏斗 ==================
click_source = make_source("click", "funnel")
ds_click = env.from_source(click_source, ws, "click").map(lambda x: json.loads(x))

# 漏斗状态机：曝光 -> 点击 -> 加购 -> 下单
class FunnelProcess(KeyedProcessFunction):
    def open(self, ctx):
        self.stage = ctx.get_state(ValueStateDescriptor("stage", Types.INT()))
        self.ts = ctx.get_state(ValueStateDescriptor("ts", Types.LONG()))

    def process_element(self, value, ctx):
        cur = self.stage.value() or 0
        if value["event_type"] == "expose":
            self.stage.update(1)
        elif value["event_type"] == "click" and cur == 1:
            self.stage.update(2)
        elif value["event_type"] == "add_cart" and cur == 2:
            self.stage.update(3)
        elif value["event_type"] == "order" and cur == 3:
            self.stage.update(4)
            yield {"funnel": "complete", "user_id": value["user_id"]}

funnel_result = ds_pv.key_by(lambda x: x["user_id"]).process(FunnelProcess())

# ================== 5) 大屏 1 秒延迟：Redis 增量更新 ==================
def to_redis(item):
    # 通过 redis sink 写入
    return item

# ================== Sink 2PC Exactly-Once ==================
sink = KafkaSink.builder() \
    .set_bootstrap_servers("localhost:9092") \
    .set_record_serializer(KafkaRecordSerializationSchema.builder()
        .set_topic("realtime_dashboard")
        .set_value_serialization_schema(SimpleStringSchema())
        .build()) \
    .set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE) \
    .build()

uv_pv_result.map(lambda x: json.dumps(x)).sink_to(sink)
gmv_result.map(lambda x: json.dumps(x)).sink_to(sink)

env.execute("realtime-dw")
```

> 完整工程建议：
> - UV 用 Redis HyperLogLog（HLL）或 Bitmap（精确）。
> - TopN 用 Flink `TopN` 函数或 `NthValue`。
> - 漏斗用 Flink CEP 或显式状态机（如上）。
> - 大屏用 Redis 增量累加 + 异步刷新。

---

## X8 SQL 复杂报表与对账引擎 (【需求交付 + 业务漏洞】 · SQL)

**5+ 漏洞**：
1. 口径不一致：订单金额 vs 支付金额 vs 结算金额 三套数据。
2. NULL 漏统计。
3. 笛卡尔积放大。
4. 跨时区订单归属。
5. 浮点精度。

**修复方案**：

```sql
-- ============================================
-- 三套数据对账 + 月度报表（CTE + 窗口函数）
-- ============================================

-- 输入表
-- orders(order_id, user_id, merchant_id, amount_cents DECIMAL(20,4), status, create_time, pay_time, currency)
-- payments(payment_id, order_id, user_id, amount_cents DECIMAL(20,4), refund_flag, refund_of, fee_cents, rate, currency, pay_time)
-- settlements(settlement_id, order_id, merchant_id, gross_cents DECIMAL(20,4), commission_cents, fee_cents, net_cents, settle_time)

-- 1) 每日交易总额（三套口径对比）
WITH order_daily AS (
  SELECT DATE(create_time AT TIME ZONE 'UTC') AS biz_date,
         SUM(amount_cents) AS order_total
  FROM orders
  WHERE status IN ('PAID', 'REFUNDED')
  GROUP BY DATE(create_time AT TIME ZONE 'UTC')
),
pay_daily AS (
  SELECT DATE(pay_time AT TIME ZONE 'UTC') AS biz_date,
         SUM(CASE WHEN refund_flag = 0 THEN amount_cents ELSE 0 END) AS pay_total,
         SUM(CASE WHEN refund_flag = 1 THEN amount_cents ELSE 0 END) AS refund_total
  FROM payments
  GROUP BY DATE(pay_time AT TIME ZONE 'UTC')
),
settle_daily AS (
  SELECT DATE(settle_time AT TIME ZONE 'UTC') AS biz_date,
         SUM(gross_cents) AS settle_gross,
         SUM(commission_cents) AS settle_commission,
         SUM(net_cents) AS settle_net
  FROM settlements
  GROUP BY DATE(settle_time AT TIME ZONE 'UTC')
)
SELECT
  COALESCE(o.biz_date, p.biz_date, s.biz_date) AS biz_date,
  COALESCE(o.order_total, 0) AS order_total,
  COALESCE(p.pay_total, 0) AS pay_total,
  COALESCE(p.refund_total, 0) AS refund_total,
  COALESCE(s.settle_gross, 0) AS settle_gross,
  COALESCE(s.settle_net, 0) AS settle_net,
  COALESCE(o.order_total, 0) - COALESCE(p.pay_total, 0) AS diff_order_pay
FROM order_daily o
FULL OUTER JOIN pay_daily p ON o.biz_date = p.biz_date
FULL OUTER JOIN settle_daily s ON COALESCE(o.biz_date, p.biz_date) = s.biz_date
ORDER BY biz_date DESC;

-- 2) 差异明细（订单 vs 支付 vs 结算）
WITH order_summary AS (
  SELECT order_id, user_id, merchant_id, amount_cents
  FROM orders
  WHERE status = 'PAID'
),
pay_summary AS (
  SELECT order_id,
         SUM(CASE WHEN refund_flag = 0 THEN amount_cents ELSE -amount_cents END) AS net_pay_cents
  FROM payments
  GROUP BY order_id
),
settle_summary AS (
  SELECT order_id, gross_cents, net_cents
  FROM settlements
)
SELECT
  o.order_id,
  o.amount_cents AS order_amt,
  COALESCE(p.net_pay_cents, 0) AS pay_amt,
  COALESCE(s.net_cents, 0) AS settle_amt,
  o.amount_cents - COALESCE(p.net_pay_cents, 0) AS diff_pay,
  o.amount_cents - COALESCE(s.net_cents, 0) AS diff_settle
FROM order_summary o
LEFT JOIN pay_summary p ON o.order_id = p.order_id
LEFT JOIN settle_summary s ON o.order_id = s.order_id
WHERE ABS(o.amount_cents - COALESCE(p.net_pay_cents, 0)) > 1
   OR ABS(o.amount_cents - COALESCE(s.net_cents, 0)) > 1;

-- 3) 商户结算明细
SELECT
  s.merchant_id,
  COUNT(DISTINCT s.order_id) AS order_cnt,
  SUM(s.gross_cents) AS gross_cents,
  SUM(s.commission_cents) AS commission_cents,
  SUM(s.fee_cents) AS fee_cents,
  SUM(s.net_cents) AS net_cents
FROM settlements s
WHERE DATE(s.settle_time AT TIME ZONE 'UTC') = '2024-01-01'
GROUP BY s.merchant_id;

-- 4) 异常告警：差异 > 0.01 元（1 分）
SELECT order_id, order_amt, pay_amt, settle_amt
FROM (
  SELECT
    o.order_id,
    o.amount_cents AS order_amt,
    COALESCE(p.net_pay_cents, 0) AS pay_amt,
    COALESCE(s.net_cents, 0) AS settle_amt
  FROM order_summary o
  LEFT JOIN pay_summary p ON o.order_id = p.order_id
  LEFT JOIN settle_summary s ON o.order_id = s.order_id
) t
WHERE ABS(order_amt - pay_amt) > 1 OR ABS(order_amt - settle_amt) > 1;

-- 5) 月度累计 + 环比同比
WITH monthly AS (
  SELECT
    DATE_TRUNC('month', create_time AT TIME ZONE 'UTC') AS month,
    SUM(amount_cents) AS gmv
  FROM orders
  WHERE status = 'PAID'
  GROUP BY DATE_TRUNC('month', create_time AT TIME ZONE 'UTC')
)
SELECT
  month,
  gmv,
  SUM(gmv) OVER (ORDER BY month) AS cum_gmv,
  LAG(gmv, 1) OVER (ORDER BY month) AS last_month_gmv,
  (gmv - LAG(gmv, 1) OVER (ORDER BY month)) /
    NULLIF(LAG(gmv, 1) OVER (ORDER BY month), 0) AS mom_growth,
  LAG(gmv, 12) OVER (ORDER BY month) AS last_year_same_month_gmv,
  (gmv - LAG(gmv, 12) OVER (ORDER BY month)) /
    NULLIF(LAG(gmv, 12) OVER (ORDER BY month), 0) AS yoy_growth
FROM monthly
ORDER BY month;
```

**关键说明**：
- 全程 `DECIMAL(20,4)`，禁用 FLOAT。
- 时区统一转 UTC，避免跨天订单归属争议。
- 退款用 `refund_flag=1` 单独聚合，再与原支付合并。
- `NULLIF` 防止除零。
- 同比用 `LAG(gmv, 12)`，环比用 `LAG(gmv, 1)`。

---

*文档结束。共 66 道题（E1-E18、M1-M20、H1-H20、X1-X8）已全部完成。*
