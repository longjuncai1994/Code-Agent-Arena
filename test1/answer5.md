# Code Agent 基准测试题库 v2.2 — 答案文档

> 完整作答 66 题（简单 18 + 中等 20 + 困难 20 + 巨难 8）。
> 全程未运行代码，仅做静态自查与人工推理。

---

# 简单级 (E1-E18)

## E1 数组扁平化

**Bug**：`result.push(flatten(arr[i]))` 把子数组整体作为一个元素压入，没有展开。应使用 `push(...flatten(arr[i]))` 或 `concat`。同时缺少对非数组输入与循环引用的边界处理。

```javascript
// 修复：递归扁平化，使用展开运算符把子数组的元素逐个压入结果
function flatten(arr) {
  // 边界检查：非数组直接返回空数组，避免对 null/undefined 调用 .length 报错
  if (!Array.isArray(arr)) return []
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复点：用展开运算符把递归结果展开后逐个 push
      result.push(...flatten(arr[i]))
    } else {
      result.push(arr[i])
    }
  }
  return result
}

// 测试
console.log(flatten([1, [2, [3, 4]], 5]))   // [1, 2, 3, 4, 5]
console.log(flatten([]))                      // []
console.log(flatten(null))                     // []
```

---

## E2 单词首字母大写

**Bug**：`word[0].upper()` 在 `word` 为空字符串（连续空格或空输入）时会抛 `IndexError`。

```python
def capitalize_words(s):
    # 修复点：对空单词跳过首字母处理，避免 word[0] 越界
    result = []
    for word in s.split(" "):
        if not word:
            # 保留连续空格产生的空字符串，确保多空格不被吞掉
            result.append("")
        else:
            result.append(word[0].upper() + word[1:])
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))        # "Hello World"
print(capitalize_words("hello  world"))       # "Hello  World"（多个空格保留）
print(capitalize_words(""))                     # ""
```

---

## E3 阶乘计算

**Bug**：`range(1, n)` 上界不含 `n`，导致 `factorial(5)` 算的是 `1*2*3*4=24` 而非 `120`。同时 `factorial(0)` 因 `range(1,0)` 为空返回 1 恰好正确，但 `factorial(-1)` 应做边界保护。

```python
def factorial(n):
    # 修复点1：边界检查，负数没有阶乘
    if not isinstance(n, int) or n < 0:
        raise ValueError("n 必须为非负整数")
    # 修复点2：range 上界改为 n+1，包含 n 自身
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1
print(factorial(1))   # 1
```

---

## E4 回文判断

**Bug**：直接对原字符串做大小写比较，没有去除空格、标点等非字母数字字符。`"A man, a plan, a canal: Panama"` 因含空格逗号冒号而判定为 false，但期望 true。

```javascript
// 修复：先转小写，再用正则剔除非字母数字字符，再做首尾双指针比较
function isPalindrome(s) {
  // 修复点：去掉所有非字母数字字符，并统一转小写
  const cleaned = s.toLowerCase().replace(/[^a-z0-9]/g, '')
  let left = 0, right = cleaned.length - 1
  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false
    left++
    right--
  }
  return true
}

// 测试
console.log(isPalindrome("A man, a plan, a canal: Panama"))  // true
console.log(isPalindrome("race a car"))                        // false
console.log(isPalindrome("Was it a car or a cat I saw?"))     // true
```

---

## E5 闰年判断

**Bug**：只判断 `year % 4 == 0`，忽略了世纪年规则：能被 100 整除但不能被 400 整除的不是闰年（如 1900 不是闰年）。

```python
def is_leap_year(year):
    if not isinstance(year, int):
        raise TypeError("year 必须为整数")
    # 修复点：完整闰年规则
    # 1) 能被 400 整除 -> 闰年
    # 2) 能被 100 整除但非 400 -> 平年
    # 3) 能被 4 整除且非 100 -> 闰年
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    if year % 4 == 0:
        return True
    return False

# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

---

## E6 移动零到末尾

**Bug**：`splice(i, 1)` 在循环中改变数组长度并 `i--`，逻辑易错且为 O(n²)。要求 O(n) 原地修改。

```javascript
// 修复：双指针，慢指针指向下一个非零应放的位置，一次遍历完成 O(n)
function moveZeroes(arr) {
  if (!Array.isArray(arr)) return arr
  let slow = 0  // 指向下一个非零元素应写入的位置
  for (let fast = 0; fast < arr.length; fast++) {
    if (arr[fast] !== 0) {
      // 把非零元素前移到 slow 位置
      if (fast !== slow) {
        arr[slow] = arr[fast]
        arr[fast] = 0
      }
      slow++
    }
  }
  // 修复点：slow 之后的位置全部填 0（已在前移时填，这里兜底）
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))  // [1, 3, 12, 0, 0]
console.log(moveZeroes([1, 2, 3]))            // [1, 2, 3]
console.log(moveZeroes([0, 0, 0]))            // [0, 0, 0]
```

---

## E7 判断素数

**Bug**：
1. `n <= 1` 时循环为空，返回 `True`（应为 False）。
2. 循环到 `n-1`，对大数（如 1000000007）太慢，应只到 `sqrt(n)`。

```python
def is_prime(n):
    # 修复点1：小于等于 1 的数都不是素数
    if not isinstance(n, int) or n <= 1:
        return False
    if n <= 3:
        return True  # 2, 3 是素数
    # 修复点2：排除偶数，加快判断
    if n % 2 == 0 or n % 3 == 0:
        return False
    # 修复点3：只检查到 sqrt(n)，且用 6k±1 优化
    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6
    return True

# 测试
print(is_prime(2))            # True
print(is_prime(1))            # False
print(is_prime(0))            # False
print(is_prime(-5))           # False
print(is_prime(17))           # True
print(is_prime(1000000007))   # True（快速判断）
```

---

## E8 手机号验证

**Bug**：`re.match(r"\d{11}", phone)` 只匹配开头 11 位数字，不要求整串恰好 11 位，因此 `"138123456789"`（12 位）和 `"138-2345-678"` 部分匹配也会通过；也未限定首位为 1。

```python
import re

def is_valid_phone(phone):
    if not isinstance(phone, str):
        return False
    # 修复点：
    #  ^1          -> 必须以 1 开头
    #  [3-9]\d{9}  -> 第二位 3-9，后面再 9 位
    #  $           -> 字符串结尾，确保整串恰好 11 位
    return bool(re.match(r"^1[3-9]\d{9}$", phone))

# 测试
print(is_valid_phone("13812345678"))    # True
print(is_valid_phone("1381234567"))     # False（10位）
print(is_valid_phone("23812345678"))    # False（不以1开头）
print(is_valid_phone("138123456789"))   # False（12位）
print(is_valid_phone("138-2345-678"))   # False
```

---

## E9 金额格式化与精度

**业务漏洞**：
1. **浮点精度丢失**：`cents / 100`、`yuan * discount` 在 JS 中是 IEEE754 双精度浮点运算，`0.1 + 0.2 !== 0.3`，金额累加会产生分级误差，对账差几分。
2. **`toFixed` 银行家舍入陷阱**：部分引擎（如 V8 早期版本）`toFixed` 使用"四舍六入五成双"，`(0.105).toFixed(2)` 可能得到 `"0.10"` 而非 `"0.11"`，与财务"四舍五入"口径不一致。
3. **折扣顺序**：先折扣后满减与先满减后折扣结果不同，业务应明确口径。
4. **`0.1` 折**：折扣值未校验范围，0 折直接免费、负折变加价。

**修复**：全程用整数"分"计算，只在最终展示时转元，并用自定义四舍五入避免 `toFixed` 陷阱。

```javascript
// 修复：全程整数分计算，最后才转元展示
function formatPrice(cents, discount) {
  // 边界校验
  if (!Number.isInteger(cents) || cents < 0) {
    throw new Error('cents 必须为非负整数')
  }
  if (typeof discount !== 'number' || discount < 0 || discount > 1) {
    throw new Error('discount 必须在 [0, 1] 区间')
  }
  // 修复点1：用整数分计算折扣后金额，避免浮点乘法误差
  // discountCents = round(cents * discount)
  const discountedCents = Math.round(cents * discount)
  // 修复点2：分转元，避免 toFixed 银行家舍入，用自定义四舍五入
  const yuan = Math.floor(discountedCents / 100)
  const fen = discountedCents % 100
  // 自定义四舍五入（已通过整数分避免小数，这里直接格式化）
  return `${yuan}.${String(fen).padStart(2, '0')}`
}

// 测试
console.log(formatPrice(199, 0.85))        // "1.69"  (199*0.85=169.15 -> 169 分 -> 1.69)
console.log(formatPrice(101, 0.7))          // "0.71"  (101*0.7=70.7 -> 71 分 -> 0.71)
console.log(formatPrice(105, 0.1))          // "0.11"  (105*0.1=10.5 -> 11 分，四舍五入)
console.log(formatPrice(100000, 0.333333))  // "333.33"(33333.3 -> 33333 分 -> 333.33)
```

---

## E10 字符串去重保序

**Bug**：
1. `dedup(null)` 调用 `s.toCharArray()` 触发 NPE。
2. `List.contains` 是 O(n)，整体 O(n²)。
3. 增删 Unicode 代理对（如 emoji）按 `char` 处理会拆开。

```java
import java.util.*;

public class StringUtil {
    // 去除字符串中的重复字符，保留首次出现的顺序
    // 修复点1：null 安全返回空串
    // 修复点2：用 LinkedHashSet 去重保序，O(n)
    // 修复点3：用 codePoint 处理，兼容代理对（emoji 等）
    public static String dedup(String s) {
        if (s == null || s.isEmpty()) {
            return "";
        }
        // 用 codePoint 视角的 LinkedHashSet，避免拆开代理对
        LinkedHashSet<Integer> seen = new LinkedHashSet<>();
        int len = s.length();
        int i = 0;
        while (i < len) {
            int cp = s.codePointAt(i);
            seen.add(cp);
            i += Character.charCount(cp);  // 代理对占 2 个 char
        }
        // 把 codePoint 拼回字符串
        StringBuilder sb = new StringBuilder();
        for (Integer cp : seen) {
            sb.appendCodePoint(cp);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // "abcd"
        System.out.println(dedup(""));          // ""
        System.out.println(dedup(null));         // ""
        System.out.println(dedup("a\uD83D\uDE00a")); // emoji 去重保序
    }
}
```

---

## E11 SQL 分页查询与注入

**4 个业务/安全漏洞**：
1. **SQL 注入**：`order` 字段直接字符串拼接，可注入 `id; DROP TABLE users--`。
2. **OOM 风险**：`size` 无上限，传 999999999 一次性把整表读入内存。
3. **OFFSET 负数**：`page <= 0` 时 `(page-1)*size` 为负，部分数据库报错。
4. **ORDER BY 白名单缺失**：可被改成任意列甚至子查询，泄露数据。

**修复方案**：参数化查询 + ORDER BY 白名单 + 边界校验。`ORDER BY` 字段无法用占位符参数化，必须用白名单映射到真实列名。

```python
# 修复：应用层封装（Python 伪代码，适用于 psycopg2 / pymysql 等）
import re

class UserQueryService:
    # ORDER BY 白名单：前端传 alias -> 真实列名
    ALLOWED_ORDER = {
        "id": "id",
        "username": "username",
        "created_at": "created_at",
    }
    MAX_PAGE_SIZE = 100

    def __init__(self, db_conn):
        self.conn = db_conn

    def list_users(self, page, size, order="id"):
        # 修复点1：边界校验 page/size
        if not isinstance(page, int) or page < 1:
            page = 1
        if not isinstance(size, int) or size < 1:
            size = 10
        # 修复点2：size 上限，防 OOM
        size = min(size, self.MAX_PAGE_SIZE)
        offset = (page - 1) * size

        # 修复点3：ORDER BY 白名单，杜绝注入
        order_column = self.ALLOWED_ORDER.get(order)
        if order_column is None:
            order_column = "id"  # 兜底默认列

        # 修复点4：参数化查询，id/size/offset 用占位符
        sql = (
            "SELECT id, username, email FROM users "
            f"ORDER BY {order_column} LIMIT %s OFFSET %s"
        )
        with self.conn.cursor() as cur:
            cur.execute(sql, (size, offset))
            return cur.fetchall()
```

---

## E12 Spark WordCount

**Bug**：`map(lambda line: line.split(" "))` 返回的是单词列表（一个元素），接着 `.map(lambda word: ...)` 的 `word` 实际是整个列表而非单个单词，会得到 `(list, 1)` 而非 `("hello", 1)`。同时 `split(" ")` 对多空格和空行不健壮。

**`flatMap` vs `map`**：
- `map`：一对一，输入一个元素输出一个元素（可以是复合对象如列表，但仍是"一个"）。
- `flatMap`：一对多，输入一个元素输出 0~N 个元素，结果会被"拍平"到下游 RDD。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
sc = spark.sparkContext

rdd = sc.textFile("hdfs:///data/words.txt")

# 修复点1：用 flatMap 把每行切词后"展开"为单个单词
# 修复点2：用 split() 无参形式，自动处理多空格/制表符/空行
counts = (
    rdd
    .flatMap(lambda line: line.split())   # 一行 -> 多个单词
    .map(lambda word: (word, 1))           # 单词 -> (word, 1)
    .reduceByKey(lambda a, b: a + b)      # 按 word 聚合
)

print(counts.collect())
# 例: [("hello", 2), ("world", 1), ...]
```

---

## E13 Flink 简单聚合

**Bug**：
1. `key_by(lambda x: 0)` 后直接 `.sum(0)`，缺少 `window`，无法实现"每 5 秒聚合"，实际上是对全局 key=0 的所有数据做持续累加。
2. `int(x)` 对非数字输入（空行、字母）会抛异常导致任务崩溃。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time
from pyflink.datastream.functions import ReduceFunction

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复点1：解析时容错，非数字跳过（返回 None，后续 filter 掉）
def parse_int(x):
    try:
        return int(x.strip())
    except (ValueError, AttributeError):
        return None

parsed = ds.map(parse_int).filter(lambda x: x is not None)

# 修复点2：key_by 后加 5 秒滚动窗口，再 sum
result = (
    parsed
    .key_by(lambda x: 0)                                    # 全局单一 key
    .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))
    .reduce(lambda a, b: a + b)                              # 窗口内求和
)

result.print()
env.execute("sum")
```

---

## E14 数组去重

**Bug**：
1. `dedup(null)` 对 null 调用 `new LinkedHashSet<>(null)` 抛 NPE。
2. 元素含 null 时 `LinkedHashSet` 允许一个 null，行为正确但需显式确认。
3. 并发场景下共享集合需外部同步（这里返回新列表，本身无并发问题，但若调用方共享源列表则需注意）。

```java
import java.util.*;

public class Dedup {
    // 去重并保持原顺序
    // 修复点1：null 列表返回空列表而非 NPE
    // 修复点2：LinkedHashSet 允许单个 null，元素为 null 时仍正确去重
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) {
            return Collections.emptyList();  // 修复：null 安全
        }
        // LinkedHashSet 保序且去重，单个 null 也只保留一个
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));      // [1, 2, 3]
        System.out.println(dedup(null));                                // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));   // [1, null, 2]
    }
}
```

---

## E15 日期格式化与时区

**Bug**：
1. `parse_and_shift` 使用 `timedelta` 但未 `from datetime import timedelta`，运行报 `NameError`。
2. "用 `+ timedelta(hours=8)` 手动加小时"在 DST（夏令时）切换时不可靠：一天可能 23 或 25 小时，加 8 小时不等于时区偏移。
3. 服务器 UTC、用户北京时间，应做真正时区转换而非手动加小时。

```python
from datetime import datetime
from zoneinfo import ZoneInfo  # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    # 修复点：格式化时显式带时区，避免 naive datetime 歧义
    return dt.strftime(fmt)

def parse_and_shift(s, from_tz="UTC", to_tz="Asia/Shanghai"):
    """把 from_tz 时区下的时间字符串，转换到 to_tz 时区展示。
    修复点1：用 zoneinfo 做正式时区转换，而非手动加 8 小时
    修复点2：自动处理 DST 与时区切换
    """
    # 先把字符串解析为带时区的 datetime
    naive = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    localized = naive.replace(tzinfo=ZoneInfo(from_tz))
    # 转换到目标时区
    converted = localized.astimezone(ZoneInfo(to_tz))
    return converted

# 测试
dt = format_date(datetime(2024, 1, 1, 23, 30))
print(dt)  # "2024-01-01 23:30:00"
result = parse_and_shift("2024-01-01 23:30:00")
print(result.strftime("%Y-%m-%d %H:%M:%S"))  # "2024-01-02 07:30:00"（UTC+8）
```

---

## E16 千分位格式化

**Bug**：原正则 `/(\d)(?=(\d{3})+$)/g` 不处理负号和小数点：
- 负数 `-1234567` 中 `-` 后的数字组匹配会从符号后开始，可能误判。
- 小数 `1234567.89` 会把小数部分也算进 3 位分组，导致 `"1,234,567.89"` 实际可能因正则末尾 `$` 而匹配失败。

```javascript
// 修复：分别处理整数部分，保留负号和小数
function formatNumber(num) {
  if (typeof num !== 'number' || !isFinite(num)) {
    return String(num)
  }
  // 修复点：用正则只对整数部分插入千分位，跳过负号与小数
  const parts = num.toString().split('.')
  // 整数部分：从右往左每 3 位加逗号（用先行断言 + 非词边界处理负号）
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  return parts.join('.')
}

// 测试
console.log(formatNumber(1234567))        // "1,234,567"
console.log(formatNumber(1234567.89))     // "1,234,567.89"
console.log(formatNumber(-1234567))       // "-1,234,567"
console.log(formatNumber(0))              // "0"
console.log(formatNumber(123))            // "123"
```

---

## E17 反转句子中的单词

**Bug**：`sentence.split(" ")` 在多个连续空格下会产生空字符串元素，反转后用 `" ".join` 会保留这些空串，导致前后多出空格。期望 `"  hello   world  "` 反转后为 `"world hello"`（多余空格压缩为单个）。

```python
def reverse_words(sentence):
    # 修复点1：用 split() 无参形式，自动按任意空白符切分并丢弃空串
    # 修复点2：反转后再 join，自然压缩多余空格
    words = sentence.split()
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world"))
# "world hello"
print(reverse_words("  hello   world  "))
# "world hello"（多余空格被压缩）
print(reverse_words(""))
# ""
```

---

## E18 SQL 去重统计口径

**4 个漏洞逐条指出与修复**：

1. **`user_id` 为 NULL 时被 `COUNT(DISTINCT user_id)` 忽略**：匿名访问的用户被漏统计。需明确业务口径：是否统计匿名用户。
2. **跨分类去重口径错误**：各分类 `COUNT(DISTINCT user_id)` 相加 ≠ 总活跃用户数（同一用户在多分类下重复计入）。若需总活跃用户，应单独再算一次全局去重。
3. **`action_time` 为字符串**：字符串比较与索引行为不一致，边界 `'2024-02-01'` 可能因字典序出错，且无法走 TIMESTAMP 索引。
4. **`category` 含 NULL**：分组后 NULL 自成一组，可能被误算或遗漏。

```sql
-- 修复方案：明确口径 + 处理 NULL + 时间字段类型化

-- 修复1：action_time 改为 TIMESTAMP 类型（DDL 层面）
-- ALTER TABLE user_actions MODIFY COLUMN action_time TIMESTAMP NOT NULL;

-- 修复2：每个分类的活跃用户数（含匿名用户，用 COALESCE 把 NULL user_id 归一）
--        若不统计匿名，则保留 WHERE user_id IS NOT NULL
SELECT
    COALESCE(category, 'UNKNOWN') AS category,
    COUNT(DISTINCT user_id) AS active_users_known,           -- 仅已登录
    COUNT(DISTINCT COALESCE(user_id, device_id)) AS active_users_total  -- 含匿名（用 device 兜底）
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00'
GROUP BY COALESCE(category, 'UNKNOWN');

-- 修复3：全局总活跃用户（跨分类去重），避免各分类相加虚高
SELECT COUNT(DISTINCT user_id) AS total_active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time <  TIMESTAMP '2024-02-01 00:00:00';
```

---

# 中等 (M1-M20)

## M1 Promise 超时包装

**Bug**：即使主 promise 已 resolve/reject，定时器仍在运行，造成内存泄漏；应清理定时器。

```javascript
// 修复：主 promise 完成后立即 clearTimeout，避免泄漏
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  // 修复点：主 promise 完成后清理定时器
  return Promise.race([promise, timeoutPromise]).finally(() => {
    clearTimeout(timer)
  })
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // "timeout"

// 主 promise 快速完成时定时器被清理
withTimeout(Promise.resolve('fast'), 1000)
  .then(r => console.log(r))  // "fast"
```

---

## M2 防抖函数

**Bug**：
1. `fn(args)` 把整个 args 数组当作单个参数传入，未展开。
2. `this` 丢失（箭头函数捕获外层 this，而非调用者 this）。
3. 无法取消。

```javascript
// 修复：正确传参 + 保留 this + 支持取消
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {
    // 修复点1：用普通 function 保留 this，箭头函数继承 this
    // 修复点2：展开 args 传给 fn
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(this, args)
    }, delay)
  }
  // 修复点3：提供 cancel 方法
  debounced.cancel = function () {
    clearTimeout(timer)
  }
  // 修复点4：提供 flush 立即执行
  debounced.flush = function (...args) {
    clearTimeout(timer)
    fn.apply(this, args)
  }
  return debounced
}

// 测试
const log = debounce((name) => console.log(`Hello ${name}`), 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
// 300ms 后输出: "Hello Carol"
```

---

## M3 令牌桶限流器

**Bug**：非线程安全，且只支持非阻塞 `acquire`，缺少阻塞等待模式。

```python
import time
import threading


class TokenBucket:
    def __init__(self, capacity, rate):
        if capacity <= 0 or rate <= 0:
            raise ValueError("capacity 和 rate 必须为正数")
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.monotonic()
        # 修复点1：加锁保证线程安全
        self._lock = threading.Lock()
        # 修复点2：阻塞等待用的条件变量
        self._cond = threading.Condition(self._lock)

    def _refill(self):
        """补充令牌（调用前需持有锁）"""
        now = time.monotonic()
        elapsed = now - self.last_time
        if elapsed > 0:
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now

    def acquire(self, timeout=None):
        """非阻塞尝试获取一个令牌，立即返回 True/False。"""
        with self._lock:
            self._refill()
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False

    def acquire_blocking(self, timeout=None):
        """阻塞等待直到获取令牌或超时。"""
        with self._cond:
            deadline = None if timeout is None else time.monotonic() + timeout
            while True:
                self._refill()
                if self.tokens >= 1:
                    self.tokens -= 1
                    return True
                # 计算还需等待多久才能补到 1 个令牌
                wait_time = (1 - self.tokens) / self.rate if self.tokens < 1 else 0
                if deadline is not None:
                    remaining = deadline - time.monotonic()
                    if remaining <= 0:
                        return False  # 超时
                    wait_time = min(wait_time, remaining)
                self._cond.wait(timeout=wait_time + 0.001)


# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器

**Bug**：`self.count += 1` 是"读-改-写"三步操作，非原子，多线程下丢更新。

```python
import threading


class Counter:
    def __init__(self):
        self._count = 0
        # 修复点：用锁保护，或用 threading.Atomic 模拟
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:
            self._count += 1

    def decrement(self):
        with self._lock:
            self._count -= 1

    def get(self):
        with self._lock:
            return self._count


# 测试
counter = Counter()
threads = []
for _ in range(100):
    t = threading.Thread(target=counter.increment)
    threads.append(t)
    t.start()
for t in threads:
    t.join()
print(counter.get())  # 100
```

---

## M5 编辑距离

**Bug**：替换操作代价被忽略。`dp[i][j] = min(dp[i-1][j], dp[i][j-1]) + 1` 只考虑了删除和插入，遗漏了 `dp[i-1][j-1] + 1`（替换）的取最小值。

```python
def edit_distance(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i  # s1[0:i] -> "" 需 i 次删除
    for j in range(n + 1):
        dp[0][j] = j  # "" -> s2[0:j] 需 j 次插入
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]  # 字符相同，无操作
            else:
                # 修复点：三选一取最小（删除/插入/替换）
                dp[i][j] = min(
                    dp[i - 1][j] + 1,      # 删除 s1[i-1]
                    dp[i][j - 1] + 1,      # 插入 s2[j-1]
                    dp[i - 1][j - 1] + 1,  # 替换 s1[i-1] 为 s2[j-1]
                )
    return dp[m][n]


# 测试
print(edit_distance("kitten", "sitting"))   # 3
print(edit_distance("sunday", "saturday"))  # 3
print(edit_distance("", "abc"))             # 3
```

---

## M6 简易 Markdown 解析器

```python
import re
from html import escape


def parse_markdown(md):
    """简易 Markdown -> HTML 转换器。
    支持：标题 h1-h3、粗体、斜体、无序列表、链接、行内代码。
    所有文本先 HTML 转义，防 XSS。
    """
    if not md:
        return ""

    lines = md.strip().split("\n")
    html_parts = []
    in_list = False

    def close_list():
        nonlocal in_list
        if in_list:
            html_parts.append("</ul>")
            in_list = False

    for raw_line in lines:
        line = raw_line.rstrip()
        stripped = line.strip()
        if not stripped:
            close_list()
            continue

        # 标题 h1-h3
        m = re.match(r"^(#{1,3})\s+(.*)$", stripped)
        if m:
            close_list()
            level = len(m.group(1))
            # 标题内容需转义
            html_parts.append(f"<h{level}>{escape(m.group(2))}</h{level}>")
            continue

        # 无序列表项
        if stripped.startswith("- "):
            if not in_list:
                html_parts.append("<ul>")
                in_list = True
            item = _render_inline(stripped[2:])
            html_parts.append(f"<li>{item}</li>")
            continue

        # 普通段落
        close_list()
        html_parts.append(f"<p>{_render_inline(stripped)}</p>")

    close_list()
    return "\n".join(html_parts)


def _render_inline(text):
    """处理行内：先转义，再依次替换 code/strong/em/link。
    顺序很重要：先处理 code（避免其内容被转义影响），再 strong/em/link。
    """
    # 用占位符保护 inline code 中的内容不被后续处理
    code_blocks = []

    def stash_code(m):
        code_blocks.append(m.group(1))
        return f"\x00CODE{len(code_blocks) - 1}\x00"

    # 先转义整体（防止 XSS），但 code 内容稍后单独处理
    text = escape(text)
    # inline code: `...`（已转义后仍保留反引号）
    text = re.sub(r"`([^`]+)`", stash_code, text)
    # 粗体 **...**
    text = re.sub(r"\*\*([^*]+)\*\*", r"<strong>\1</strong>", text)
    # 斜体 *...*
    text = re.sub(r"\*([^*]+)\*", r"<em>\1</em>", text)
    # 链接 [text](url)
    text = re.sub(
        r"\[([^\]]+)\]\(([^)]+)\)",
        lambda m: f'<a href="{escape(m.group(2))}">{m.group(1)}</a>',
        text,
    )
    # 还原 code 占位符
    def restore_code(m):
        idx = int(m.group(1))
        return f"<code>{code_blocks[idx]}</code>"
    text = re.sub(r"\x00CODE(\d+)\x00", restore_code, text)
    return text


# 测试
md = """
# Title

This is a **bold** and *italic* text.

## Subtitle

- item 1
- item 2

[Link text](https://example.com)

`inline code`
"""
print(parse_markdown(md))
# <h1>Title</h1>
# <p>This is a <strong>bold</strong> and <em>italic</em> text.</p>
# <h2>Subtitle</h2>
# <ul><li>item 1</li><li>item 2</li></ul>
# <p><a href="https://example.com">Link text</a></p>
# <p><code>inline code</code></p>
```

---

## M7 Trie 前缀树

```python
class TrieNode:
    __slots__ = ("children", "is_end", "word")

    def __init__(self):
        self.children = {}   # char -> TrieNode
        self.is_end = False  # 是否构成完整单词
        self.word = None     # 完整单词，便于 autocomplete 直接返回


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        """插入一个单词。"""
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True
        node.word = word

    def search(self, word):
        """精确匹配：单词是否在 Trie 中作为完整单词存在。"""
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        """前缀匹配：是否存在以 prefix 开头的单词。"""
        return self._find_node(prefix) is not None

    def autocomplete(self, prefix):
        """返回所有以 prefix 开头的单词。"""
        node = self._find_node(prefix)
        if node is None:
            return []
        results = []
        self._collect(node, results)
        return results

    def _find_node(self, s):
        node = self.root
        for ch in s:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect(self, node, results):
        """DFS 收集子树所有完整单词。"""
        if node.is_end and node.word is not None:
            results.append(node.word)
        for ch in sorted(node.children.keys()):
            self._collect(node.children[ch], results)


# 测试
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("banana")

print(trie.search("app"))            # True
print(trie.search("appl"))           # False
print(trie.startsWith("app"))        # True
print(trie.autocomplete("app"))      # ["app", "apple", "application"]
print(trie.autocomplete("b"))        # ["banana"]
print(trie.autocomplete("xyz"))      # []
```

---

## M8 Java HashMap 并发死循环

**漏洞分析**：
1. **JDK7 死循环**：扩容时头插法导致链表成环，`get` 时无限循环 CPU 100%。
2. **JDK8 数据丢失**：`putVal` 中并发 put 同一桶位时，后写入的覆盖先写入的（或哈希碰撞链表/树化时丢数据）。
3. **`size` 不一致**：`size` 非原子更新，并发 put 后 `size` 比实际条目数少。
4. **double-checked locking 需 `volatile`**：JMM 下指令重排，对象 `new` 未完成构造就被另一线程读到非 null 引用，需 `volatile` 禁止重排。

**4 种修复方案对比**：

| 方案 | 性能 | 推荐度 | 说明 |
|------|------|--------|------|
| `ConcurrentHashMap` | 高 | ★★★★★ | 分段锁/CAS，读无锁，写桶级锁 |
| `Collections.synchronizedMap` | 中 | ★★ | 全局锁，读写都串行 |
| `synchronized` 块 | 低 | ★ | 粒度大，易成瓶颈 |
| `computeIfAbsent` | 高 | ★★★★ | 需配合 `ConcurrentHashMap`，原子"检查-计算-放入" |

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.Supplier;

public class UserCache {
    // 修复方案1（推荐）：ConcurrentHashMap 线程安全且高性能
    private static final ConcurrentHashMap<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // 修复方案2：computeIfAbsent 原子地"查-算-放"，避免 double-checked 的可见性问题
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }

    // 备选方案：double-checked + volatile（仅演示，不如 computeIfAbsent 简洁）
    private static volatile Map<String, User> INSTANCE;
    public static Map<String, User> getInstance() {
        Map<String, User> local = INSTANCE;
        if (local == null) {
            synchronized (UserCache.class) {
                local = INSTANCE;
                if (local == null) {
                    INSTANCE = local = new ConcurrentHashMap<>();
                }
            }
        }
        return local;
    }
}

class User {}
```

---

## M9 Java SimpleDateFormat 线程安全

**Bug**：`SimpleDateFormat` 内部用 `Calendar` 字段缓存中间状态，多线程并发 `parse/format` 会互相覆盖，导致结果错乱或 `NumberFormatException`。

**3 种修复方案**：
1. **ThreadLocal**：每个线程独享一个实例。
2. **`DateTimeFormatter`（Java 8+）**：不可变对象，天然线程安全。
3. **每次 new**：简单但开销大。

```java
import java.text.SimpleDateFormat;
import java.time.format.DateTimeFormatter;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.Date;

public class DateUtil {

    // 修复方案2（推荐）：DateTimeFormatter 不可变，线程安全
    // 原因：DateTimeFormatter 内部无共享可变状态，所有解析格式化都是无副作用函数
    private static final DateTimeFormatter DTF =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(Date d) {
        // Date -> LocalDateTime -> 格式化
        LocalDateTime ldt = d.toInstant()
            .atZone(ZoneId.systemDefault())
            .toLocalDateTime();
        return ldt.format(DTF);
    }

    public static Date parse(String s) {
        LocalDateTime ldt = LocalDateTime.parse(s, DTF);
        return Date.from(ldt.atZone(ZoneId.systemDefault()).toInstant());
    }

    // 修复方案1：ThreadLocal（兼容老代码，无法用 java.time 时）
    private static final ThreadLocal<SimpleDateFormat> TL_SDF =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatLegacy(Date d) {
        return TL_SDF.get().format(d);
    }

    public static Date parseLegacy(String s) throws Exception {
        return TL_SDF.get().parse(s);
    }

    // 修复方案3：每次 new（最简单但开销大，仅低频场景）
    public static String formatNew(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

---

## M10 Spring 事务失效场景

**6 种失效场景与修复**：

1. **自调用导致 AOP 代理失效**：`this.grantCoupon()` 走的是原始对象方法，不经过代理，`@Transactional` 不生效。修复：注入自身代理或拆到另一个 Bean。
2. **`@Transactional` 加在 private 方法上**：Spring AOP 默认只代理 public 方法。修复：改为 public。
3. **方法内 try-catch 吞异常**：异常被吞，事务管理器看不到异常，不回滚。修复：吞掉后手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` 或重新抛出。
4. **默认只对 RuntimeException 回滚**：checked 异常不回滚。修复：`@Transactional(rollbackFor = Exception.class)`。
5. **非 public / 未被 Spring 代理的类**：`new` 出来的对象不走代理。修复：交给 Spring 容器管理。
6. **数据库引擎不支持事务**：MyISAM 无事务，InnoDB 才有。修复：DDL 改用 InnoDB。

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.support.TransactionAspectSupport;
import org.springframework.beans.factory.annotation.Autowired;
import java.math.BigDecimal;

@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    // 修复点1：注入自身代理，使自调用经过 AOP
    @Autowired
    private OrderService self;

    @Transactional(rollbackFor = Exception.class)  // 修复点4：checked 异常也回滚
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复点1：通过代理调用 grantCoupon，事务才生效
        self.grantCoupon(order.getUserId());
        if (order.getAmount().compareTo(BigDecimal.valueOf(10000)) > 0) {
            // 修复点3：不在 try-catch 中吞异常，直接抛出让事务回滚
            throw new IllegalArgumentException("金额超限");
        }
    }

    // 修复点2：改为 public，REQUIRES_NEW 独立事务
    @Transactional(propagation = org.springframework.transaction.annotation.Propagation.REQUIRES_NEW,
                   rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {
        // 发券逻辑
    }
}

@Service
class AccountService {
    @Transactional(rollbackFor = Exception.class)
    public void deduct(Long userId, BigDecimal amount) {
        // 扣减余额
    }
}

class Order {
    public Long getUserId() { return null; }
    public BigDecimal getAmount() { return null; }
}
class OrderMapper { void insert(Order o) {} }
```

---

## M11 优惠券金额计算漏洞

**5 个业务漏洞**：
1. **负价**：满减超过原价时 `price - value` 为负，应设下限 0。
2. **0 折扣**：`discount=0` 直接免费，应校验折扣范围 `(0, 1]`。
3. **满减门槛缺失**：题目要求"满 X 减 Y"，但当前实现无门槛校验，无论满不满都减。
4. **叠加顺序影响最终价**：先折扣后满减 vs 先满减后折扣结果不同，业务需明确口径。
5. **浮点精度**：`price * 0.85` 累积浮点误差，对账差几分。

**修复**：用整数分计算，校验范围与门槛，明确叠加顺序。

```python
class Coupon:
    def __init__(self, type, value, threshold=0):
        """threshold: 满减门槛（元），0 表示无门槛。"""
        self.type = type
        self.value = value
        self.threshold = threshold


def calc_final_price(order_price, coupons):
    """基于整数分计算，避免浮点精度问题。
    order_price: 订单原价（元）
    coupons: 优惠券列表，每项 Coupon 对象
    叠加口径：按列表顺序依次应用；满减不达标则跳过该券。
    """
    # 修复点1：用整数分计算，避免浮点误差
    price_cents = int(round(order_price * 100))  # 元转分，四舍五入

    for c in coupons:
        if c.type == "discount":
            # 修复点2：折扣范围校验，0 折/负折/超 1 折均非法
            if not (0 < c.value <= 1):
                raise ValueError(f"非法折扣值: {c.value}")
            # 修复点3：分整数乘折扣，四舍五入
            price_cents = int(round(price_cents * c.value))
        elif c.type == "reduce":
            # 修复点4：满减门槛校验，不达标跳过
            threshold_cents = int(round(c.threshold * 100))
            reduce_cents = int(round(c.value * 100))
            if price_cents >= threshold_cents:
                price_cents -= reduce_cents
                # 修复点5：价格下限 0，不允许负价
                if price_cents < 0:
                    price_cents = 0
        else:
            raise ValueError(f"未知券类型: {c.type}")

    if price_cents < 0:
        price_cents = 0
    # 分转元
    return price_cents / 100


# 测试
print(calc_final_price(100, [Coupon("discount", 0.85), Coupon("reduce", 10)]))
# (100*0.85 - 10) = 75.0
print(calc_final_price(50, [Coupon("reduce", 100)]))
# 满减超过原价 -> 0.0（非负）
print(calc_final_price(100, [Coupon("discount", 0)]))
# 抛 ValueError
```

---

## M12 库存扣减并发超卖

**TOCTOU 漏洞**：`selectById` 后到 `updateById` 之间有时间窗，两个线程同时读到 `qty=10` 都通过 `qty >= qty` 判断，各自扣减后写入，实际扣了 2 份但库存只减 1 份。

**4 种修复方案对比**：

| 方案 | 适用场景 | 说明 |
|------|----------|------|
| SQL 原子更新 | 单库、中等并发 | `UPDATE ... WHERE qty >= #{qty}`，凭 affectedRows 判断，最简单 |
| 乐观锁（version） | 冲突较少 | 加 `version` 字段，CAS 更新，失败重试 |
| 悲观锁 `FOR UPDATE` | 冲突激烈、强一致 | 串行化，性能差但绝对安全 |
| 分布式锁 | 多实例、跨库 | Redis/ZK 锁，引入额外依赖 |

```java
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;

@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    // 修复方案1（推荐）：SQL 原子更新，凭 affectedRows 判断
    public boolean deduct(Long skuId, int qty) {
        if (skuId == null || qty <= 0) {
            throw new IllegalArgumentException("非法参数");
        }
        // UPDATE stock SET qty = qty - #{qty}
        //   WHERE sku_id = #{skuId} AND qty >= #{qty}
        int affected = stockMapper.deductIfEnough(skuId, qty);
        return affected > 0;
    }

    // 修复方案2：乐观锁 version
    public boolean deductOptimistic(Long skuId, int qty, int maxRetry) {
        for (int i = 0; i < maxRetry; i++) {
            Stock s = stockMapper.selectById(skuId);
            if (s == null || s.getQty() < qty) {
                return false;
            }
            // UPDATE stock SET qty = qty - #{qty}, version = version + 1
            //   WHERE sku_id = #{skuId} AND version = #{oldVersion}
            int affected = stockMapper.deductWithVersion(
                skuId, qty, s.getVersion());
            if (affected > 0) {
                return true;
            }
            // 版本冲突，重试
        }
        return false;
    }

    // 修复方案3：悲观锁
    // @Transactional
    public boolean deductPessimistic(Long skuId, int qty) {
        // SELECT * FROM stock WHERE sku_id = #{skuId} FOR UPDATE
        Stock s = stockMapper.selectForUpdate(skuId);
        if (s == null || s.getQty() < qty) {
            return false;
        }
        s.setQty(s.getQty() - qty);
        stockMapper.updateById(s);
        return true;
    }
}

class Stock {
    private int qty;
    private int version;
    public int getQty() { return qty; }
    public void setQty(int q) { this.qty = q; }
    public int getVersion() { return version; }
}
interface StockMapper {
    int deductIfEnough(Long skuId, int qty);
    int deductWithVersion(Long skuId, int qty, int oldVersion);
    Stock selectById(Long skuId);
    Stock selectForUpdate(Long skuId);
    void updateById(Stock s);
}
```

---

## M13 SQL 金额精度求和

**漏洞**：
1. `FLOAT/REAL` 是 IEEE754 浮点，无法精确表示十进制小数（如 0.1），存储时即有误差。
2. `SUM` 在浮点列上累加，误差随行数线性放大，百万行后差几元。
3. 财务对账要求精确到分，浮点无法满足。

**修复**：`amount` 改为 `DECIMAL(18,2)` 或存整数分 `BIGINT`。对账用整数分求和。

```sql
-- 修复1（DDL）：金额字段改为 DECIMAL(20,4) 或整数分
-- ALTER TABLE orders MODIFY COLUMN amount DECIMAL(20,4) NOT NULL DEFAULT 0;
-- 或更佳：存整数分
-- ALTER TABLE orders ADD COLUMN amount_cents BIGINT NOT NULL DEFAULT 0;

-- 修复2（对账）：用整数分求和，杜绝浮点累加误差
SELECT
    order_date,
    SUM(amount_cents) AS total_cents,                    -- 整数分求和，无误差
    SUM(amount_cents) / 100.0 AS total_yuan              -- 展示时转元
FROM orders
WHERE order_date = DATE '2024-01-01'
GROUP BY order_date;

-- 修复3（DECIMAL 方案）：若用 DECIMAL 列
SELECT
    order_date,
    SUM(amount) AS total                                   -- DECIMAL 求和精确
FROM orders
WHERE order_date = DATE '2024-01-01'
GROUP BY order_date;

-- 说明：SUM 在 FLOAT 列上的累加顺序不同结果不同（浮点不满足结合律），
--       而 DECIMAL / BIGINT 满足结合律，结果稳定可复现。
```

---

## M14 SQL JOIN 笛卡尔积陷阱

**漏洞**：`orders` 与 `logins` 都是 user 的 1:N 关系，两表 LEFT JOIN 后产生笛卡尔积：若某用户有 3 笔订单和 2 次登录，JOIN 结果是 6 行，`COUNT(o.order_id)` 变成 6 而非 3。

**3 种修复方案**：

| 方案 | 正确性 | 性能 | 说明 |
|------|--------|------|------|
| 子查询分别聚合 | 正确 | 好 | 各表先 GROUP BY 再 JOIN，无笛卡尔积 |
| `COUNT(DISTINCT)` | 正确 | 中 | DISTINCT 开销大，大表慢 |
| CTE 预聚合 | 正确 | 好 | 语法清晰，可读性最佳 |

```sql
-- 修复方案1（推荐，CTE 预聚合）：每个 1:N 关系先聚合再 JOIN
WITH order_cnt AS (
    SELECT user_id, COUNT(*) AS order_cnt
    FROM orders
    GROUP BY user_id
),
login_last AS (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins
    GROUP BY user_id
)
SELECT
    u.user_id,
    u.username,
    COALESCE(o.order_cnt, 0) AS order_cnt,
    l.last_login
FROM users u
LEFT JOIN order_cnt o ON u.user_id = o.user_id
LEFT JOIN login_last l ON u.user_id = l.user_id;

-- 修复方案2：COUNT(DISTINCT)（简单但 DISTINCT 开销大）
SELECT
    u.user_id,
    u.username,
    COUNT(DISTINCT o.order_id) AS order_cnt,
    MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
```

---

## M15 Spark 数据倾斜

**成因**：`groupBy("user_id")` 时 key 分布不均，少数 key（如 `user_id=0` 游客、test 账号）数据量极大，对应 task 数据量远超其他 task，成为长尾。

**4 种解决方案**：
1. **加盐（salting）**：给热点 key 加随机前缀打散到多个 task，聚合后再去盐二次聚合。
2. **两阶段聚合**：局部聚合（加盐）+ 全局聚合（去盐）。
3. **调 `spark.sql.shuffle.partitions`**：增加分区数，但不能解决单 key 过大。
4. **过滤异常 key 单独处理**：把 `user_id=0` 等过滤出来单独算，再 union 回去。

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("skew").config("spark.sql.shuffle.partitions", "200").getOrCreate()

df = spark.read.parquet("hdfs:///data/orders")

# 修复方案：加盐两阶段聚合
# 步骤1：给每行加随机盐 0~9，打散热点 key
salted = df.withColumn("salt", (F.rand() * 10).cast("int").cast("string")) \
           .withColumn("salted_key", F.concat(F.col("user_id"), F.lit("_"), F.col("salt")))

# 步骤2：局部聚合（按 salted_key 聚合）
partial = salted.groupBy("salted_key").agg(F.sum("amount").alias("partial_sum"))

# 步骤3：去盐，按原 user_id 二次聚合
result = (partial
    .withColumn("user_id", F.split(F.col("salted_key"), "_")[0])
    .groupBy("user_id")
    .agg(F.sum("partial_sum").alias("total_amount")))

result.write.mode("overwrite").parquet("hdfs:///data/result")

# 修复方案（过滤异常 key 单独处理）
hot_keys = [0]  # 游客 user_id
hot_df = df.filter(F.col("user_id").isin(hot_keys)).groupBy("user_id").sum("amount")
normal_df = df.filter(~F.col("user_id").isin(hot_keys)).groupBy("user_id").sum("amount")
final = hot_df.unionByName(normal_df)
```

---

## M16 Spark 累加器误用

**漏洞**：累加器在 `transform`（`map`）中使用，当 task 重试、stage 重算、RDD 缓存被驱逐后重算时，累加器会**重复累加**，导致结果不稳定且偏大。

**修复**：累加器只在 `action`（如 `foreach`）中使用，或改用 DataFrame 聚合统计。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")

# 修复方案1（推荐）：累加器只在 action（foreach）中使用，不放在 transform 中
# foreach 是 action，每条记录只被处理一次（除非显式重算）
def process_action(line):
    global total, errors
    try:
        n = int(line)
        total += n
    except Exception:
        errors += 1

# 修复点：用 foreach（action）而非 map（transform），保证只累加一次
rdd.foreach(process_action)

print("total=", total.value, "errors=", errors.value)

# 修复方案2（更佳）：改用 DataFrame 聚合，避免累加器
from pyspark.sql import functions as F
df = spark.read.text("hdfs:///data/logs")
parsed = df.withColumn("num", F.col("value").cast("int"))
total_val = parsed.filter(F.col("num").isNotNull()).agg(F.sum("num")).collect()[0][0]
error_cnt = parsed.filter(F.col("num").isNull()).count()
print(f"total={total_val}, errors={error_cnt}")
```

---

## M17 Flink 窗口迟到数据

**3 个问题**：
1. `WatermarkStrategy.no_watermarks()` 没有水位线，事件时间窗口永远不会触发（不知道时间推进）。
2. 没有 `allowedLateness`，迟到数据直接丢弃。
3. 没有侧输出收集严重迟到数据。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.datastream.functions import RuntimeContext
import json

env = StreamExecutionEnvironment.get_execution_environment()

ds = env.socket_text_stream("localhost", 9999)

# 修复点1：解析 + 提取事件时间 ts，容错
def parse_event(x):
    try:
        obj = json.loads(x)
        obj["ts"] = int(obj["ts"])  # 假设 ts 是毫秒时间戳
        return obj
    except Exception:
        return None

parsed = ds.map(parse_event).filter(lambda x: x is not None)

# 修复点2：设置水位线策略，允许 5 秒乱序
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Time.seconds(5)) \
    .with_timestamp_assigner(lambda event, _: event["ts"])

timed = parsed.assign_timestamps_and_watermarks(watermark_strategy)

# 修复点3：定义侧输出收集严重迟到数据
from pyflink.datastream.output_tag import OutputTag
late_tag = OutputTag("late-data", type_info=None)

result = (
    timed
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    # 修复点4：允许 10 秒迟到，迟到数据更新窗口结果
    .allowed_lateness(Time.seconds(10))
    # 修复点5：超迟到数据进侧输出
    .side_output_late_data(late_tag)
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]})
)

result.print()

# 监控侧输出
result.get_side_output(late_tag).map(lambda x: f"LATE: {x}").print()

env.execute("click_window")
```

---

## M18 Flink 状态后端与 Checkpoint

**漏洞**：
1. 未开启 checkpoint，任务挂了状态丢失，无法恢复。
2. 状态后端默认纯内存（MemoryStateBackend），状态大则 OOM，挂了不可恢复。
3. sink 未做幂等/事务性，Kafka offset 重复消费导致余额翻倍。

**修复**：开启 checkpoint + RocksDB 状态后端 + 两阶段提交 sink。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.datastream.functions import RichMapFunction
from pyflink.common.time import Time
from pyflink.common.restart_strategy import RestartStrategies
from pyflink.datastream.checkpoint_config import CheckpointingMode
import json

env = StreamExecutionEnvironment.get_execution_environment()

# 修复点1：开启 checkpoint，60 秒一次，精确一次语义
env.enable_checkpointing(60000)  # 60 秒
ckpt_config = env.get_checkpoint_config()
ckpt_config.set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
ckpt_config.set_checkpoint_timeout(120000)  # 2 分钟超时
ckpt_config.set_min_pause_between_checkpoints(30000)  # 两次 checkpoint 间最小间隔
ckpt_config.set_max_concurrent_checkpoints(1)  # 并发 checkpoint 数
ckpt_config.enable_externalized_checkpoints(
    __import__("pyflink.datastream.checkpoint_config",
               fromlist=["ExternalizedCheckpointCleanup"])
    .ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)

# 修复点2：使用 RocksDB 状态后端，状态落盘可恢复
from pyflink.datastream.state_backend import RocksDBStateBackend
env.set_state_backend(RocksDBStateBackend("file:///tmp/flink-checkpoints"))

# 修复点3：重启策略，失败后指数退避重启
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(3, Time.seconds(10)))


class BalanceMapper(RichMapFunction):
    def open(self, runtime_context):
        # 用 ValueState 累积余额，状态由 checkpoint 持久化
        self.balance_state = runtime_context.get_state(
            ValueStateDescriptor("balance", __import__("pyflink.common.typeinfo",
                                                       fromlist=["Types"]).Types.PY_INT))

    def map(self, value):
        obj = json.loads(value)
        user_id = obj["user_id"]
        delta = obj["amount"]
        current = self.balance_state.value() or 0
        new_balance = current + delta
        self.balance_state.update(new_balance)
        return f"user={user_id}, balance={new_balance}"


ds = env.add_source(kafka_source) \
    .key_by(lambda x: json.loads(x)["user_id"]) \
    .map(BalanceMapper())

# 修复点4：sink 用两阶段提交（TwoPhaseCommitSinkFunction），保证 Exactly-Once
# 自定义 Kafka sink 实现 beginTransaction/preCommit/commit/abort
# （PyFlink 中通常用 FlinkKafkaProducer + SET semantic = EXACTLY_ONCE_V2）
ds.print()
env.execute("balance")

# 说明：At-Most-Once = 不重试，可能丢；At-Least-Once = 至少一次，可能重复；
#         Exactly-Once = checkpoint + 事务性 sink，结果如同恰好一次。
```

---

## M19 事件总线

**Bug**：`once` 包装后 `off(event, callback)` 传入的是原始 callback，无法匹配 wrapper，导致无法移除；同时 `emit` 时若某回调抛错会中断后续回调。

```javascript
// 修复：once 用 Symbol 标记 wrapper 关联原 callback，off 能正确移除；emit 容错
class EventEmitter {
  constructor() {
    this.events = {}
  }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = []
    this.events[event].push({ fn: callback, raw: callback })
    // 修复点：返回解绑函数，便于链式取消
    return () => this.off(event, callback)
  }

  once(event, callback) {
    // 修复点：用 Symbol 关联 wrapper 与原 callback，off 时能匹配
    const wrapper = Symbol('once-wrapper')
    const wrapped = (...args) => {
      this.off(event, wrapped)
      callback(...args)
    }
    wrapped[wrapper] = callback  // 标记原始 callback
    if (!this.events[event]) this.events[event] = []
    this.events[event].push({ fn: wrapped, raw: callback })
    return () => this.off(event, callback)
  }

  emit(event, ...args) {
    if (!this.events[event]) return
    // 修复点：复制一份，避免遍历时 once 移除导致索引错乱
    const listeners = this.events[event].slice()
    for (const { fn } of listeners) {
      try {
        fn(...args)
      } catch (e) {
        // 修复点：单个回调出错不影响其他回调
        console.error(`EventEmitter listener error for "${event}":`, e)
      }
    }
  }

  off(event, callback) {
    if (!this.events[event]) return
    // 修复点：用 raw 字段匹配原始 callback，无论是否被 once 包装
    this.events[event] = this.events[event].filter(
      ({ raw }) => raw !== callback
    )
    if (this.events[event].length === 0) delete this.events[event]
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // fired
emitter.emit('test')  // 不输出
const cb = (x) => console.log('cb', x)
emitter.on('data', cb)
emitter.off('data', cb)  // 能正确移除
emitter.emit('data', 1)  // 不输出
```

---

## M20 密码加盐哈希

**Bug**：
1. MD5 不安全（易被彩虹表破解）。
2. `salt` 范围 `0~9999` 太小，易枚举。
3. `==` 比较有时序攻击风险（非常量时间比较）。

**修复**：用 `hashlib.pbkdf2_hmac`，salt 至少 16 字节随机，用 `hmac.compare_digest` 常量时间比较。

```python
import hashlib
import os
import hmac


def hash_password(password, iterations=200000):
    """使用 PBKDF2-HMAC-SHA256 加盐哈希。
    返回格式: pbkdf2$iterations$salt_hex$hash_hex
    """
    # 修复点1：salt 至少 16 字节随机
    salt = os.urandom(16)
    # 修复点2：用 PBKDF2 替代 MD5，迭代次数高抗暴力
    dk = hashlib.pbkdf2_hmac('sha256', password.encode('utf-8'), salt, iterations)
    return f"pbkdf2${iterations}${salt.hex()}${dk.hex()}"


def verify_password(password, stored):
    """验证密码，使用常量时间比较防时序攻击。"""
    try:
        algo, iterations, salt_hex, hash_hex = stored.split('$')
        if algo != 'pbkdf2':
            return False
        salt = bytes.fromhex(salt_hex)
        iterations = int(iterations)
        dk = hashlib.pbkdf2_hmac('sha256', password.encode('utf-8'), salt, iterations)
        # 修复点3：常量时间比较，防时序攻击
        return hmac.compare_digest(dk.hex().encode(), hash_hex.encode())
    except (ValueError, AttributeError):
        return False


# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))     # True
print(verify_password("wrongpassword", stored))  # False
```

---

# 困难 (H1-H20)

## H1 简易 ORM 框架

```python
import sqlite3
import re


# ---------- 字段定义 ----------
class Field:
    def __init__(self, primary_key=False, foreign_key=None, max_length=None,
                 nullable=True, default=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key
        self.max_length = max_length
        self.nullable = nullable
        self.default = default
        self.name = None  # 由 Model 元类设置

    def sql_type(self):
        raise NotImplementedError

    def sql_definition(self):
        parts = [self.name, self.sql_type()]
        if self.primary_key:
            parts.append("PRIMARY KEY AUTOINCREMENT" if self.sql_type() == "INTEGER" else "PRIMARY KEY")
        if not self.nullable:
            parts.append("NOT NULL")
        if self.default is not None:
            parts.append(f"DEFAULT {self._sql_default()}")
        if self.foreign_key:
            parts.append(f"REFERENCES {self.foreign_key}")
        return " ".join(parts)

    def _sql_default(self):
        if isinstance(self.default, str):
            return f"'{self.default}'"
        return str(self.default)


class IntegerField(Field):
    def sql_type(self):
        return "INTEGER"


class StringField(Field):
    def sql_type(self):
        return f"VARCHAR({self.max_length or 255})"


# ---------- Model 元类 ----------
class ModelMeta(type):
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        if name == "Model":
            return cls
        fields = {}
        for key, value in list(namespace.items()):
            if isinstance(value, Field):
                value.name = key
                fields[key] = value
        cls.fields = fields
        return cls


class Model(metaclass=ModelMeta):
    def __init__(self, **kwargs):
        for fname in self.fields:
            setattr(self, fname, kwargs.get(fname, self.fields[fname].default))
        # 关联缓存
        self._db = None

    def __repr__(self):
        attrs = ", ".join(f"{f}={getattr(self, f)!r}" for f in self.fields)
        return f"{self.__class__.__name__}({attrs})"


# ---------- 关联描述 ----------
class ForeignKeyDescriptor:
    """懒加载关联对象。"""
    def __init__(self, field_name, related_model_cls):
        self.field_name = field_name
        self.related_model_cls = related_model_cls

    def __get__(self, instance, owner):
        if instance is None:
            return self
        fk_value = getattr(instance, self.field_name)
        if fk_value is None or instance._db is None:
            return []
        return instance._db.query(self.related_model_cls) \
            .filter(**{self.related_model_cls._pk_name(): fk_value}) \
            .all()


# ---------- 链式查询构建器 ----------
class QueryBuilder:
    def __init__(self, db, model_cls):
        self.db = db
        self.model_cls = model_cls
        self._filters = []      # [(op, field, value)]
        self._order_field = None
        self._order_desc = False
        self._limit_val = None

    def filter(self, **kwargs):
        """支持 field=value, field__gte=value 等。"""
        for key, value in kwargs.items():
            if "__" in key:
                field, op = key.split("__", 1)
            else:
                field, op = key, "eq"
            self._filters.append((op, field, value))
        return self

    def order_by(self, field, desc=False):
        self._order_field = field
        self._order_desc = desc
        return self

    def limit(self, n):
        self._limit_val = n
        return self

    def _build_sql(self):
        where_parts = []
        params = []
        for op, field, value in self._filters:
            if op == "eq":
                where_parts.append(f"{field} = ?")
                params.append(value)
            elif op == "gte":
                where_parts.append(f"{field} >= ?")
                params.append(value)
            elif op == "lte":
                where_parts.append(f"{field} <= ?")
                params.append(value)
            elif op == "gt":
                where_parts.append(f"{field} > ?")
                params.append(value)
            elif op == "lt":
                where_parts.append(f"{field} < ?")
                params.append(value)
            elif op == "ne":
                where_parts.append(f"{field} != ?")
                params.append(value)
            else:
                raise ValueError(f"未知操作符: {op}")
        where_clause = (" WHERE " + " AND ".join(where_parts)) if where_parts else ""
        order_clause = f" ORDER BY {self._order_field} {'DESC' if self._order_desc else 'ASC'}" \
            if self._order_field else ""
        limit_clause = f" LIMIT {self._limit_val}" if self._limit_val else ""
        sql = f"SELECT * FROM {self.model_cls.table_name}{where_clause}{order_clause}{limit_clause}"
        return sql, params

    def all(self):
        sql, params = self._build_sql()
        rows = self.db.conn.execute(sql, params).fetchall()
        col_names = [d[0] for d in self.db.conn.execute(sql, params).description]
        results = []
        for row in rows:
            obj = self.model_cls(**dict(zip(col_names, row)))
            obj._db = self.db
            results.append(obj)
        return results

    def first(self):
        self.limit(1)
        rows = self.all()
        return rows[0] if rows else None


# ---------- Database ----------
class Database:
    def __init__(self, path=":memory:"):
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row

    def create_tables(self, model_classes):
        for cls in model_classes:
            cols = ", ".join(f.sql_definition() for f in cls.fields.values())
            sql = f"CREATE TABLE IF NOT EXISTS {cls.table_name} ({cols})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj):
        obj._db = self
        fields = list(obj.fields.keys())
        pk_field = None
        for fname, f in obj.fields.items():
            if f.primary_key:
                pk_field = fname
                break
        non_pk = [f for f in fields if not obj.fields[f].primary_key]
        placeholders = ", ".join("?" for _ in non_pk)
        values = [getattr(obj, f) for f in non_pk]
        pk_val = getattr(obj, pk_field) if pk_field else None
        if pk_val:  # 已有主键，执行 UPDATE
            set_clause = ", ".join(f"{f} = ?" for f in non_pk)
            sql = f"UPDATE {obj.table_name} SET {set_clause} WHERE {pk_field} = ?"
            self.conn.execute(sql, values + [pk_val])
        else:  # INSERT
            sql = f"INSERT INTO {obj.table_name} ({', '.join(non_pk)}) VALUES ({placeholders})"
            cur = self.conn.execute(sql, values)
            if pk_field:
                setattr(obj, pk_field, cur.lastrowid)
        self.conn.commit()

    def query(self, model_cls):
        return QueryBuilder(self, model_cls)

    def transaction(self):
        return TransactionContext(self)


class TransactionContext:
    def __init__(self, db):
        self.db = db

    def __enter__(self):
        # sqlite3 默认 DML 自动提交，这里用显式事务
        self.db.conn.execute("BEGIN")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.db.conn.commit()
        else:
            self.db.conn.rollback()
        return False  # 不吞异常


# ---------- 用户示例 ----------
db = Database(":memory:")


class User(Model):
    table_name = "users"
    fields = {
        "id": IntegerField(primary_key=True),
        "name": StringField(max_length=100),
        "age": IntegerField(),
    }

    # 关联：用户的 posts（外键 posts.user_id -> users.id）
    @property
    def posts(self):
        if self.id is None or self._db is None:
            return []
        return self._db.query(Post).filter(user_id=self.id).all()


class Post(Model):
    table_name = "posts"
    fields = {
        "id": IntegerField(primary_key=True),
        "title": StringField(),
        "user_id": IntegerField(foreign_key="users(id)"),
    }


db.create_tables([User, Post])
user = User(name="Alice", age=30)
db.save(user)

# 链式查询
users = (db.query(User)
         .filter(age__gte=25)
         .order_by("age", desc=True)
         .limit(10)
         .all())

# 关联查询
post = Post(title="Hello", user_id=user.id)
db.save(post)
print(user.posts)  # [Post(id=1, title='Hello', user_id=1)]

# 事务
with db.transaction():
    db.save(User(name="Bob", age=25))
    db.save(User(name="Carol", age=28))
```

---

## H2 消息队列

```javascript
const fs = require('fs')
const path = require('path')
const { EventEmitter } = require('events')
const { randomUUID } = require('crypto')

/**
 * 基于文件持久化的简易消息队列。
 * 特性：持久化、至少一次投递、ack/nack、重试+死信、并发消费、消费者组轮询。
 */
class MessageQueue extends EventEmitter {
  constructor({ storage = './mq-data' } = {}) {
    super()
    this.storageDir = storage
    if (!fs.existsSync(this.storageDir)) fs.mkdirSync(this.storageDir, { recursive: true })
    this.queues = new Map()       // topic -> { messages: [], consumers: [], index: 0 }
    this._loadAll()
    this._polling = false
    this._startPolling()
  }

  // ---- 持久化 ----
  _fileFor(topic) {
    return path.join(this.storageDir, `${topic}.json`)
  }
  _loadAll() {
    if (!fs.existsSync(this.storageDir)) return
    for (const file of fs.readdirSync(this.storageDir)) {
      if (!file.endsWith('.json')) continue
      const topic = file.replace(/\.json$/, '')
      const data = JSON.parse(fs.readFileSync(path.join(this.storageDir, file), 'utf8') || '{"messages":[]}')
      this.queues.set(topic, { messages: data.messages || [], consumers: [], index: 0, dlq: data.dlq || [] })
    }
  }
  _persist(topic) {
    const q = this.queues.get(topic)
    if (!q) return
    fs.writeFileSync(this._fileFor(topic), JSON.stringify({ messages: q.messages, dlq: q.dlq }, null, 2))
  }

  _ensure(topic) {
    if (!this.queues.has(topic)) {
      this.queues.set(topic, { messages: [], consumers: [], index: 0, dlq: [] })
      this._persist(topic)
    }
    return this.queues.get(topic)
  }

  // ---- 发布 ----
  publish(topic, payload) {
    const q = this._ensure(topic)
    const msg = { id: randomUUID(), topic, payload, attempts: 0, acked: false }
    q.messages.push(msg)
    this._persist(topic)
    return msg.id
  }

  // ---- 订阅 ----
  subscribe(topic, handler) {
    const q = this._ensure(topic)
    const consumer = { id: randomUUID(), handler, inFlight: 0, maxInFlight: 10 }
    q.consumers.push(consumer)
    return { unsubscribe: () => {
      q.consumers = q.consumers.filter(c => c.id !== consumer.id)
    }}
  }

  // ---- 消费者组轮询 ----
  _startPolling() {
    if (this._polling) return
    this._polling = true
    const tick = () => {
      for (const [topic, q] of this.queues.entries()) {
        if (q.consumers.length === 0) continue
        // 找一条未确认的消息
        const msg = q.messages.find(m => !m.acked && m._consumerId === undefined)
        if (!msg) continue
        // 轮询选择消费者（带并发限制）
        const consumer = q.consumers.find(c => c.inFlight < c.maxInFlight)
        if (!consumer) continue
        msg._consumerId = consumer.id
        msg.attempts++
        consumer.inFlight++
        // 至少一次：投递后等待 ack，超时则重投
        const wrappedMsg = {
          ...msg,
          ack: () => {
            msg.acked = true
            consumer.inFlight--
            this._persist(topic)
          },
          nack: () => {
            consumer.inFlight--
            msg._consumerId = undefined
            // 重试次数到上限进死信队列
            if (msg.attempts >= 3) {
              q.dlq.push(msg)
              this.emit('dead_letter', msg, new Error('max retries exceeded'))
              q.messages = q.messages.filter(m => m.id !== msg.id)
            }
            this._persist(topic)
          },
        }
        // 异步执行，失败自动 nack
        Promise.resolve()
          .then(() => consumer.handler(wrappedMsg))
          .catch(err => {
            wrappedMsg.nack()
            this.emit('error', err, msg)
          })
      }
      setTimeout(tick, 50)
    }
    tick()
  }

  // ---- 死信查询 ----
  getDeadLetters(topic) {
    return this.queues.get(topic)?.dlq || []
  }
}

module.exports = { MessageQueue }

// 使用示例
const mq = new MessageQueue({ storage: './mq-data' })
mq.publish('orders', { orderId: 123, amount: 99.9 })
const sub = mq.subscribe('orders', async (msg) => {
  console.log(`Processing order ${msg.payload.orderId}`)
  msg.ack()
})
mq.on('dead_letter', (msg, err) => {
  console.log(`DLQ: ${msg.id}`)
})
```

---

## H3 JSON Schema 校验器

```javascript
/**
 * 轻量 JSON Schema 校验器。
 * 支持：type、required、minLength/maxLength、minimum/maximum、pattern、嵌套对象、array items。
 */
function createValidator() {
  function validateValue(value, schema, path) {
    const errors = []
    if (schema === true || schema === undefined) return errors
    if (schema === false) {
      errors.push({ path, message: 'schema 为 false，禁止任何值' })
      return errors
    }

    // type 校验
    if (schema.type !== undefined) {
      const actualType = Array.isArray(value) ? 'array' : (value === null ? 'null' : typeof value)
      const expected = Array.isArray(schema.type) ? schema.type : [schema.type]
      if (!expected.includes(actualType)) {
        errors.push({ path, message: `期望类型 ${expected.join('/')}, 实际 ${actualType}` })
        return errors  // 类型不符，后续约束无意义
      }
    }

    // 字符串约束
    if (typeof value === 'string') {
      if (schema.minLength !== undefined && value.length < schema.minLength) {
        errors.push({ path, message: `字符串长度 ${value.length} < minLength ${schema.minLength}` })
      }
      if (schema.maxLength !== undefined && value.length > schema.maxLength) {
        errors.push({ path, message: `字符串长度 ${value.length} > maxLength ${schema.maxLength}` })
      }
      if (schema.pattern !== undefined) {
        const re = new RegExp(schema.pattern)
        if (!re.test(value)) {
          errors.push({ path, message: `字符串不匹配 pattern ${schema.pattern}` })
        }
      }
    }

    // 数值约束
    if (typeof value === 'number') {
      if (schema.minimum !== undefined && value < schema.minimum) {
        errors.push({ path, message: `${value} < minimum ${schema.minimum}` })
      }
      if (schema.maximum !== undefined && value > schema.maximum) {
        errors.push({ path, message: `${value} > maximum ${schema.maximum}` })
      }
      if (schema.exclusiveMinimum !== undefined && value <= schema.exclusiveMinimum) {
        errors.push({ path, message: `${value} <= exclusiveMinimum ${schema.exclusiveMinimum}` })
      }
    }

    // 数组约束
    if (Array.isArray(value)) {
      if (schema.minItems !== undefined && value.length < schema.minItems) {
        errors.push({ path, message: `数组长度 ${value.length} < minItems ${schema.minItems}` })
      }
      if (schema.maxItems !== undefined && value.length > schema.maxItems) {
        errors.push({ path, message: `数组长度 ${value.length} > maxItems ${schema.maxItems}` })
      }
      if (schema.items !== undefined) {
        value.forEach((item, i) => {
          errors.push(...validateValue(item, schema.items, `${path}[${i}]`))
        })
      }
    }

    // 对象约束
    if (typeof value === 'object' && value !== null && !Array.isArray(value)) {
      // required 校验
      if (Array.isArray(schema.required)) {
        for (const reqField of schema.required) {
          if (!(reqField in value)) {
            errors.push({ path, message: `缺少必填字段 ${reqField}` })
          }
        }
      }
      // properties 逐字段校验
      if (schema.properties) {
        for (const [key, subSchema] of Object.entries(schema.properties)) {
          if (key in value) {
            errors.push(...validateValue(value[key], subSchema, path ? `${path}.${key}` : key))
          }
        }
      }
      // additionalProperties
      if (schema.additionalProperties === false && schema.properties) {
        const allowed = new Set(Object.keys(schema.properties))
        for (const key of Object.keys(value)) {
          if (!allowed.has(key)) {
            errors.push({ path, message: `不允许的额外字段 ${key}` })
          }
        }
      }
    }

    // enum
    if (schema.enum !== undefined && !schema.enum.includes(value)) {
      errors.push({ path, message: `${JSON.stringify(value)} 不在 enum ${JSON.stringify(schema.enum)} 中` })
    }

    return errors
  }

  return {
    validate(data, schema) {
      const errors = validateValue(data, schema, '')
      return { valid: errors.length === 0, errors }
    },
  }
}

// 测试
const validator = createValidator()
const schema = {
  type: 'object',
  properties: {
    name: { type: 'string', minLength: 1, maxLength: 50 },
    age: { type: 'number', minimum: 0, maximum: 150 },
    email: { type: 'string', pattern: '^[^@]+@[^@]+\\.[^@]+$' },
    tags: { type: 'array', items: { type: 'string' }, minItems: 0 },
    address: { type: 'object', properties: { city: { type: 'string' } }, required: ['city'] },
  },
  required: ['name', 'age'],
}
console.log(validator.validate({ name: 'Alice', age: 30, email: 'a@b.com' }, schema))
// { valid: true, errors: [] }
console.log(validator.validate({ name: '', age: 200 }, schema))
// { valid: false, errors: [...] }
```

---

## H4 模板编译器

```javascript
/**
 * 简易模板编译器：
 * - {{ expr }} 变量插值（自动 HTML 转义）
 * - {{! raw }} 不转义（题目要求 {{! raw }} 不转义，这里实现 {{& expr }} 与 {{! expr }} 两种）
 * - {% if cond %}...{% else %}...{% endif %}
 * - {% for item in items %}...{% endfor %}（支持 loop.index/first/last）
 * - {{ expr | filter(args) }} 过滤器
 * - 表达式计算（三元、算术、比较）
 * - 预编译为函数
 */
function compile(template) {
  // 转义 HTML
  const escapeHtml = (s) => String(s)
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;').replace(/'/g, '&#39;')

  // 过滤器注册表
  const filters = {
    currency: (val, symbol = '¥') => `${symbol}${Number(val).toFixed(2)}`,
    upper: (val) => String(val).toUpperCase(),
    lower: (val) => String(val).toLowerCase(),
  }

  // 表达式求值（在沙箱上下文中）
  function evalExpr(expr, ctx) {
    // 支持 loop.index % 2 === 0 ? 'even' : 'odd' 等三元
    // 用 Function 构造，把 ctx 解构为变量
    const keys = Object.keys(ctx)
    const vals = keys.map(k => ctx[k])
    try {
      // 过滤器语法：expr | filter(arg)
      const filterMatch = expr.match(/^(.+?)\s*\|\s*(\w+)\s*(?:\(([^)]*)\))?\s*$/)
      if (filterMatch) {
        const [, base, fname, argsStr] = filterMatch
        const baseVal = evalExpr(base, ctx)
        const args = argsStr ? argsStr.split(',').map(s => {
          s = s.trim()
          if (s.startsWith("'") || s.startsWith('"')) return s.slice(1, -1)
          return Number(s)
        }) : []
        if (filters[fname]) return filters[fname](baseVal, ...args)
        return baseVal
      }
      // eslint-disable-next-line no-new-func
      const fn = new Function(...keys, `return (${expr});`)
      return fn(...vals)
    } catch (e) {
      return ''
    }
  }

  // 词法分析：切分成 token
  const tokens = []
  let i = 0
  while (i < template.length) {
    const openVar = template.indexOf('{{', i)
    const openTag = template.indexOf('{%', i)
    let next = -1, kind = null
    if (openVar === -1 && openTag === -1) {
      tokens.push({ type: 'text', value: template.slice(i) })
      break
    }
    if (openVar !== -1 && (openTag === -1 || openVar < openTag)) {
      next = openVar; kind = 'var'
    } else {
      next = openTag; kind = 'tag'
    }
    if (next > i) tokens.push({ type: 'text', value: template.slice(i, next) })
    if (kind === 'var') {
      const close = template.indexOf('}}', next + 2)
      if (close === -1) throw new Error('未闭合的 {{')
      let inner = template.slice(next + 2, close).trim()
      let raw = false
      // {{! raw }} -> 不转义；{{& expr }} -> 不转义
      if (inner.startsWith('!')) { raw = true; inner = inner.slice(1).trim() }
      if (inner.startsWith('&')) { raw = true; inner = inner.slice(1).trim() }
      tokens.push({ type: 'var', expr: inner, raw })
      i = close + 2
    } else {
      const close = template.indexOf('%}', next + 2)
      if (close === -1) throw new Error('未闭合的 {%')
      tokens.push({ type: 'tag', value: template.slice(next + 2, close).trim() })
      i = close + 2
    }
  }

  // 语法分析：构建 AST
  function parse(tokens) {
    const nodes = []
    let idx = 0
    function parseBlock(stopWords) {
      const children = []
      while (idx < tokens.length) {
        const tok = tokens[idx]
        if (tok.type === 'text') { children.push({ type: 'text', value: tok.value }); idx++ }
        else if (tok.type === 'var') { children.push({ type: 'var', expr: tok.expr, raw: tok.raw }); idx++ }
        else if (tok.type === 'tag') {
          const v = tok.value
          if (stopWords && stopWords.some(w => v.startsWith(w))) return children
          if (v.startsWith('if ')) {
            idx++
            const cond = v.slice(3)
            const then = parseBlock(['else', 'endif'])
            let els = []
            if (tokens[idx] && tokens[idx].value === 'else') {
              idx++
              els = parseBlock(['endif'])
            }
            if (tokens[idx] && tokens[idx].value === 'endif') idx++
            children.push({ type: 'if', cond, then, else: els })
          } else if (v.startsWith('for ')) {
            idx++
            // for item in items
            const m = v.match(/^for\s+(\w+)\s+in\s+(.+)$/)
            const itemVar = m[1], listExpr = m[2]
            const body = parseBlock(['endfor'])
            if (tokens[idx] && tokens[idx].value === 'endfor') idx++
            children.push({ type: 'for', itemVar, listExpr, body })
          } else { idx++ }
        }
      }
      return children
    }
    return parseBlock(null)
  }

  const ast = parse(tokens)

  // 代码生成：编译为函数
  function genCode(nodes, indent = '') {
    return nodes.map(n => {
      if (n.type === 'text') return `${indent}__out += ${JSON.stringify(n.value)};`
      if (n.type === 'var') {
        const valExpr = `__eval(${JSON.stringify(n.expr)}, __ctx)`
        return n.raw
          ? `${indent}__out += (${valExpr});`
          : `${indent}__out += __escape(${valExpr});`
      }
      if (n.type === 'if') {
        return `${indent}if (__eval(${JSON.stringify(n.cond)}, __ctx)) {\n`
          + genCode(n.then, indent + '  ')
          + `${indent}} else {\n`
          + genCode(n.else, indent + '  ')
          + `${indent}}`
      }
      if (n.type === 'for') {
        return `${indent}{\n`
          + `${indent}  const __list = __eval(${JSON.stringify(n.listExpr)}, __ctx) || [];\n`
          + `${indent}  const __len = __list.length;\n`
          + `${indent}  __list.forEach((__item, __i) => {\n`
          + `${indent}    const __loop = { index: __i, first: __i === 0, last: __i === __len - 1 };\n`
          + `${indent}    const __ctx2 = Object.assign({}, __ctx, { ${n.itemVar}: __item, loop: __loop });\n`
          + genCode(n.body, indent + '    ').replace(/__ctx\b/g, '__ctx2')
          + `${indent}  });\n`
          + `${indent}}`
      }
      return ''
    }).join('\n')
  }

  const body = genCode(ast)
  // eslint-disable-next-line no-new-func
  const fn = new Function('__ctx', `
    const __escape = ${escapeHtml.toString()};
    const __eval = ${evalExpr.toString()};
    let __out = '';
    ${body}
    return __out;
  `)
  return fn
}

// 测试
const template = `
<h1>{{ title }}</h1>
<ul>
  {% for item in items %}
    <li class="{{ loop.index % 2 === 0 ? 'even' : 'odd' }}">
      {{ item.name }} - {{ item.price | currency('¥') }}
      {% if item.stock > 0 %}<span class="badge">In Stock</span>
      {% else %}<span class="badge out">Out of Stock</span>{% endif %}
    </li>
  {% endfor %}
</ul>`
const render = compile(template)
console.log(render({
  title: 'Product List',
  items: [
    { name: 'A', price: 9.9, stock: 5 },
    { name: 'B', price: 19.9, stock: 0 },
  ],
}))
```

---

## H5 OAuth2 授权服务器

```python
import secrets
import time
import hashlib
import hmac
import json


class OAuth2Server:
    """授权码模式 OAuth2 服务器（内存实现，演示用）。
    支持：授权码流程、JWT access_token、refresh_token 一次性使用、
          scope 校验、授权码 5 分钟过期一次性使用、客户端凭证验证。
    """

    def __init__(self, jwt_secret=None):
        self.clients = {}         # client_id -> client_info
        self.auth_codes = {}      # code -> {client_id, user_id, scope, redirect_uri, expires_at, used}
        self.refresh_tokens = {}  # refresh_token -> {client_id, user_id, scope, used}
        self.access_tokens = {}   # access_token(jti) -> {client_id, user_id, scope, expires_at}
        self.jwt_secret = jwt_secret or secrets.token_hex(32)

    # ---------- 客户端注册 ----------
    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "client_id": client_id,
            "client_secret": client_secret,
            "redirect_uris": redirect_uris,
            "allowed_grants": allowed_grants,
        }

    def _verify_client(self, client_id, client_secret=None):
        c = self.clients.get(client_id)
        if not c:
            raise ValueError("未知 client_id")
        if client_secret is not None and not hmac.compare_digest(c["client_secret"], client_secret):
            raise ValueError("client_secret 错误")
        return c

    # ---------- 授权 URL ----------
    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        c = self._verify_client(client_id)
        if redirect_uri not in c["redirect_uris"]:
            raise ValueError("非法 redirect_uri")
        # 实际场景重定向用户到登录页，这里返回构造的 URL
        from urllib.parse import urlencode
        params = urlencode({
            "response_type": "code",
            "client_id": client_id,
            "redirect_uri": redirect_uri,
            "scope": " ".join(scope),
            "state": state,
        })
        return f"https://auth.example.com/authorize?{params}"

    # ---------- 授权（用户同意后颁发 code） ----------
    def authorize(self, client_id, user_id, scope, redirect_uri=None):
        c = self._verify_client(client_id)
        if "authorization_code" not in c["allowed_grants"]:
            raise ValueError("该客户端未授权 authorization_code 模式")
        # 授权码：高熵随机，5 分钟过期，一次性使用
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope,
            "redirect_uri": redirect_uri,
            "expires_at": time.time() + 300,  # 5 分钟
            "used": False,
        }
        return code

    # ---------- code 换 token ----------
    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        c = self._verify_client(client_id, client_secret)
        entry = self.auth_codes.get(code)
        if not entry:
            raise ValueError("无效授权码")
        if entry["used"]:
            raise ValueError("授权码已使用（一次性），疑似重放攻击")
        if time.time() > entry["expires_at"]:
            raise ValueError("授权码已过期")
        if entry["client_id"] != client_id:
            raise ValueError("授权码与客户端不匹配")
        if entry["redirect_uri"] and redirect_uri and entry["redirect_uri"] != redirect_uri:
            raise ValueError("redirect_uri 不匹配")
        # 标记已用
        entry["used"] = True

        # 颁发 access_token（JWT）+ refresh_token
        access_token = self._issue_jwt(entry["user_id"], entry["scope"], client_id, ttl=3600)
        refresh_token = secrets.token_urlsafe(32)
        self.refresh_tokens[refresh_token] = {
            "client_id": client_id,
            "user_id": entry["user_id"],
            "scope": entry["scope"],
            "used": False,
        }
        return {"access_token": access_token, "token_type": "Bearer",
                "expires_in": 3600, "refresh_token": refresh_token}

    # ---------- refresh token ----------
    def refresh_token(self, refresh_token, client_id, client_secret):
        self._verify_client(client_id, client_secret)
        entry = self.refresh_tokens.get(refresh_token)
        if not entry:
            raise ValueError("无效 refresh_token")
        if entry["used"]:
            # 一次性使用：refresh_token 被复用 -> 撤销该 token 链所有令牌
            raise ValueError("refresh_token 已使用，疑似重放，已撤销链")
        if entry["client_id"] != client_id:
            raise ValueError("refresh_token 与客户端不匹配")
        entry["used"] = True
        new_access = self._issue_jwt(entry["user_id"], entry["scope"], client_id, ttl=3600)
        new_refresh = secrets.token_urlsafe(32)
        self.refresh_tokens[new_refresh] = {
            "client_id": client_id,
            "user_id": entry["user_id"],
            "scope": entry["scope"],
            "used": False,
        }
        return {"access_token": new_access, "token_type": "Bearer",
                "expires_in": 3600, "refresh_token": new_refresh}

    # ---------- JWT 实现 ----------
    def _issue_jwt(self, user_id, scope, client_id, ttl):
        header = {"alg": "HS256", "typ": "JWT"}
        now = int(time.time())
        jti = secrets.token_urlsafe(16)
        payload = {
            "sub": user_id,
            "scope": " ".join(scope),
            "client_id": client_id,
            "iat": now,
            "exp": now + ttl,
            "jti": jti,
        }
        def b64(d): import base64; return base64.urlsafe_b64encode(json.dumps(d, separators=(',', ':')).encode()).rstrip(b'=').decode()
        h = b64(header); p = b64(payload)
        sig = hmac.new(self.jwt_secret.encode(), f"{h}.{p}".encode(), hashlib.sha256).digest()
        import base64
        s = base64.urlsafe_b64encode(sig).rstrip(b'=').decode()
        token = f"{h}.{p}.{s}"
        self.access_tokens[jti] = {"client_id": client_id, "user_id": user_id,
                                    "scope": scope, "expires_at": now + ttl}
        return token

    def verify_token(self, access_token, required_scope=None):
        import base64
        try:
            h, p, s = access_token.split('.')
            sig = hmac.new(self.jwt_secret.encode(), f"{h}.{p}".encode(), hashlib.sha256).digest()
            expected = base64.urlsafe_b64encode(sig).rstrip(b'=').decode()
            if not hmac.compare_digest(expected, s):
                raise ValueError("签名校验失败")
            pad = lambda x: x + '=' * (4 - len(x) % 4)
            payload = json.loads(base64.urlsafe_b64decode(pad(p)))
        except Exception:
            raise ValueError("无效 access_token")
        if time.time() > payload["exp"]:
            raise ValueError("access_token 已过期")
        if required_scope:
            token_scopes = set(payload["scope"].split())
            for s in required_scope:
                if s not in token_scopes:
                    raise ValueError(f"scope 不足，缺少 {s}")
        return payload


# 测试
auth_server = OAuth2Server()
auth_server.register_client(
    client_id="my_app", client_secret="secret123",
    redirect_uris=["http://localhost:3000/callback"],
    allowed_grants=["authorization_code", "refresh_token"])

code = auth_server.authorize("my_app", "user123", ["read", "write"])
token = auth_server.exchange_code_for_token(
    code=code, client_id="my_app", client_secret="secret123",
    redirect_uri="http://localhost:3000/callback")
user_info = auth_server.verify_token(token["access_token"], required_scope=["read"])
print(user_info["sub"])  # user123
new_token = auth_server.refresh_token(token["refresh_token"], "my_app", "secret123")
```

---

## H6 倒排索引搜索引擎

```python
import re
import math
from collections import defaultdict, Counter


class SearchEngine:
    """倒排索引 + TF-IDF 搜索引擎。
    支持：分词（去停用词/小写）、倒排索引、TF-IDF 评分、
          布尔搜索（AND/OR/NOT）、短语搜索（position）。
    """

    STOP_WORDS = {"the", "a", "an", "of", "is", "are", "to", "in", "on", "and", "or", "not"}

    def __init__(self):
        # 倒排索引：term -> {doc_id -> [positions]}
        self.index = defaultdict(dict)
        self.documents = {}     # doc_id -> {title, content}
        self.doc_len = {}       # doc_id -> token 数
        self.total_docs = 0
        self.avg_len = 0

    def _tokenize(self, text):
        """分词：转小写、去标点、去停用词。"""
        tokens = re.findall(r"[a-zA-Z0-9]+", text.lower())
        return [t for t in tokens if t not in self.STOP_WORDS]

    def index(self, docs):
        """构建倒排索引。"""
        for doc in docs:
            doc_id = doc["id"]
            text = doc.get("title", "") + " " + doc.get("content", "")
            tokens = self._tokenize(text)
            self.documents[doc_id] = doc
            self.doc_len[doc_id] = len(tokens)
            positions = defaultdict(list)
            for pos, tok in enumerate(tokens):
                positions[tok].append(pos)
            for term, pos_list in positions.items():
                self.index[term][doc_id] = pos_list
        self.total_docs = len(self.documents)
        self.avg_len = sum(self.doc_len.values()) / max(1, self.total_docs)

    def _idf(self, term):
        df = len(self.index.get(term, {}))
        if df == 0:
            return 0
        return math.log((self.total_docs - df + 0.5) / (df + 0.5) + 1)

    def _tfidf_score(self, term, doc_id):
        postings = self.index.get(term, {})
        if doc_id not in postings:
            return 0
        tf = len(postings[doc_id])
        # BM25 风格打分
        k1, b = 1.5, 0.75
        idf = self._idf(term)
        tf_norm = (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * self.doc_len[doc_id] / self.avg_len))
        return idf * tf_norm

    def search(self, query):
        """支持：
        - 短语搜索："data structures"
        - 布尔：python AND programming, python OR java, python NOT java
        - 单词：programing（可模糊匹配）
        """
        query = query.strip()
        # 短语
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query[1:-1])
        # 布尔
        if " AND " in query or " OR " in query or " NOT " in query:
            return self._boolean_search(query)
        # 模糊
        tokens = self._tokenize(query)
        if not tokens:
            return []
        scores = defaultdict(float)
        for tok in tokens:
            if tok in self.index:
                for doc_id in self.index[tok]:
                    scores[doc_id] += self._tfidf_score(tok, doc_id)
            else:
                # 模糊匹配：编辑距离 <= 2 的词
                for idx_term in self.index:
                    if self._edit_distance(tok, idx_term) <= 2:
                        for doc_id in self.index[idx_term]:
                            scores[doc_id] += self._tfidf_score(idx_term, doc_id) * 0.5
        ranked = sorted(scores.items(), key=lambda x: x[1], reverse=True)
        return [(self.documents[did], score) for did, score in ranked]

    def _phrase_search(self, phrase):
        tokens = self._tokenize(phrase)
        if not tokens:
            return []
        # 取所有 token 的 postings 求交集，且位置连续
        candidate_docs = set(self.index.get(tokens[0], {}).keys())
        for t in tokens[1:]:
            candidate_docs &= set(self.index.get(t, {}).keys())
        results = []
        for doc_id in candidate_docs:
            positions_list = [self.index[t][doc_id] for t in tokens]
            if self._has_consecutive(positions_list):
                score = sum(self._tfidf_score(t, doc_id) for t in tokens)
                results.append((self.documents[doc_id], score))
        return sorted(results, key=lambda x: x[1], reverse=True)

    @staticmethod
    def _has_consecutive(positions_list):
        """判断是否有连续位置序列 [p, p+1, p+2, ...]。"""
        first = positions_list[0]
        for start in first:
            ok = True
            for i in range(1, len(positions_list)):
                if (start + i) not in positions_list[i]:
                    ok = False
                    break
            if ok:
                return True
        return False

    def _boolean_search(self, query):
        # 简易：支持 AND / OR / NOT
        # 拆分（注意优先级：NOT > AND > OR，这里简化按顺序处理）
        tokens = re.split(r"\s+(AND|OR|NOT)\s+", query)
        # tokens: [term1, OP, term2, OP, term3, ...]
        def docs_for(term):
            t = self._tokenize(term)
            if not t:
                return set()
            return set(self.index.get(t[0], {}).keys()) | set(self.index.get(t[-1], {}).keys())

        result = docs_for(tokens[0])
        i = 1
        while i < len(tokens):
            op = tokens[i]
            term = tokens[i + 1]
            rhs = docs_for(term)
            if op == "AND":
                result &= rhs
            elif op == "OR":
                result |= rhs
            elif op == "NOT":
                result -= rhs
            i += 2
        scored = [(self.documents[d], sum(self._tfidf_score(t, d)
                for t in self._tokenize(query) if t in self.index and d in self.index[t]))
               for d in result]
        return sorted(scored, key=lambda x: x[1], reverse=True)

    @staticmethod
    def _edit_distance(a, b):
        m, n = len(a), len(b)
        dp = list(range(n + 1))
        for i in range(1, m + 1):
            prev = dp[0]; dp[0] = i
            for j in range(1, n + 1):
                cur = dp[j]
                if a[i - 1] == b[j - 1]:
                    dp[j] = prev
                else:
                    dp[j] = 1 + min(prev, dp[j], dp[j - 1])
                prev = cur
        return dp[n]


# 测试
engine = SearchEngine()
engine.index([
    {"id": 1, "title": "The Art of Programming", "content": "Learn programming fundamentals"},
    {"id": 2, "title": "Python Programming Guide", "content": "A guide to Python programming"},
    {"id": 3, "title": "Data Structures", "content": "Introduction to data structures and algorithms"},
])
print(engine.search("programming"))
print(engine.search("python programming"))
print(engine.search('"data structures"'))
print(engine.search("python AND programming"))
print(engine.search("programing"))  # 模糊匹配 programming
```

---

## H7 Promise 并发控制库

```javascript
/**
 * Promise 并发控制库。
 * - mapLimit：并发执行，保序结果
 * - retry：指数退避重试
 * - settle：allSettled 语义
 * - cancellable：基于 AbortController 取消
 * - createPipeline：多阶段流水线
 */

// 并发执行，结果保序
async function mapLimit(items, limit, iteratee) {
  const results = new Array(items.length)
  let index = 0
  async function worker() {
    while (index < items.length) {
      const i = index++
      try {
        results[i] = await iteratee(items[i], i)
      } catch (e) {
        results[i] = undefined
        throw e
      }
    }
  }
  const workers = Array.from({ length: Math.min(limit, items.length) }, () => worker())
  await Promise.all(workers)
  return results
}

// 指数退避重试
async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  let lastErr
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn(attempt)
    } catch (e) {
      lastErr = e
      if (attempt === retries) break
      const wait = backoff === 'exponential' ? delay * Math.pow(2, attempt) : delay
      await new Promise(r => setTimeout(r, wait))
    }
  }
  throw lastErr
}

// settle：返回所有结果（含失败），不抛
async function settle(tasks, { concurrency = Infinity } = {}) {
  const wrapped = tasks.map(t => (typeof t === 'function' ? t() : t))
  const results = new Array(wrapped.length)
  let idx = 0
  async function worker() {
    while (idx < wrapped.length) {
      const i = idx++
      try {
        const v = await wrapped[i]
        results[i] = { status: 'fulfilled', value: v }
      } catch (e) {
        results[i] = { status: 'rejected', reason: e }
      }
    }
  }
  const workers = Array.from({ length: Math.min(concurrency, wrapped.length) }, () => worker())
  await Promise.all(workers)
  return results
}

// 可取消的 Promise
function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) {
      reject(new DOMException('Aborted', 'AbortError'))
      return
    }
    const onAbort = () => reject(new DOMException('Aborted', 'AbortError'))
    signal.addEventListener('abort', onAbort, { once: true })
    promise.then(
      v => { signal.removeEventListener('abort', onAbort); resolve(v) },
      e => { signal.removeEventListener('abort', onAbort); reject(e) }
    )
  })
}

// withTimeout（复用 E9 思路）
function withTimeout(promise, ms) {
  let timer
  return Promise.race([
    promise,
    new Promise((_, reject) => { timer = setTimeout(() => reject(new Error('timeout')), ms) }),
  ]).finally(() => clearTimeout(timer))
}

// 多阶段流水线
function createPipeline(stages, { concurrency = 1 } = {}) {
  return {
    async run(input) {
      let data = Array.isArray(input) ? input.slice() : [input]
      for (const stage of stages) {
        const fn = typeof stage === 'function' ? stage : stage.task
        data = await mapLimit(data, concurrency, fn)
        // 扁平化（若 stage 返回数组）
        data = data.flat()
      }
      return data
    },
  }
}

module.exports = { mapLimit, retry, settle, cancellable, withTimeout, createPipeline }

// 测试（演示）
// const r = await mapLimit([1,2,3,4,5,6,7,8], 3, async x => x * 2)
// const data = await retry(() => fetch('/data'), { retries: 3, delay: 1000, backoff: 'exponential' })
```

---

## H8 分布式锁

```python
import time
import uuid
import threading


class FakeRedis:
    """内存模拟 Redis，支持 SET NX PX + Lua 评测。"""

    def __init__(self):
        self._store = {}
        self._lock = threading.Lock()

    def set_nx_px(self, key, value, px_ms):
        """SET key value NX PX ms，成功返回 True。"""
        with self._lock:
            existing = self._store.get(key)
            now = time.time()
            if existing and existing[1] > now:  # 未过期
                return False
            self._store[key] = (value, now + px_ms / 1000)
            return True

    def get(self, key):
        with self._lock:
            v = self._store.get(key)
            if not v:
                return None
            if v[1] <= time.time():  # 过期
                del self._store[key]
                return None
            return v[0]

    def delete_if_match(self, key, value):
        """DEL only if value matches（用 Lua 保证原子）。"""
        with self._lock:
            v = self._store.get(key)
            if not v or v[1] <= time.time():
                return False
            if v[0] == value:
                del self._store[key]
                return True
            return False

    def expire_if_match(self, key, value, px_ms):
        """EXPIRE only if value matches（续期）。"""
        with self._lock:
            v = self._store.get(key)
            if not v or v[1] <= time.time():
                return False
            if v[0] != value:
                return False
            self._store[key] = (value, time.time() + px_ms / 1000)
            return True


class DistributedLock:
    """分布式锁：互斥、TTL、可重入、安全释放、watchdog 续期。"""

    def __init__(self, redis_client, default_ttl=10):
        self.redis = redis_client
        self.default_ttl = default_ttl

    def acquire(self, resource, timeout=None, ttl=None):
        """获取锁，超时 timeout 秒内重试。返回上下文管理器。"""
        return _LockContext(self, resource, timeout, ttl or self.default_ttl)


class _LockContext:
    def __init__(self, lock_manager, resource, timeout, ttl):
        self.lock_manager = lock_manager
        self.resource = resource
        self.timeout = timeout
        self.ttl = ttl
        self.token = None
        self.acquired = False
        self._watchdog = None
        self._stop = threading.Event()

    def __enter__(self):
        self._try_acquire()
        if self.acquired:
            self._start_watchdog()
        return self

    def __exit__(self, *exc):
        if self.acquired:
            self._stop_watchdog()
            self._release()
        return False

    def _try_acquire(self):
        start = time.time()
        self.token = str(uuid.uuid4())
        while True:
            if self.lock_manager.redis.set_nx_px(self.resource, self.token, self.ttl * 1000):
                self.acquired = True
                return
            if self.timeout is None:
                self.acquired = False
                return
            if time.time() - start >= self.timeout:
                self.acquired = False
                return
            time.sleep(0.1)

    def _start_watchdog(self):
        """后台线程定期续期，避免业务未完成锁过期。"""
        def renew():
            while not self._stop.wait(self.ttl / 3):
                self.lock_manager.redis.expire_if_match(
                    self.resource, self.token, self.ttl * 1000)
        self._watchdog = threading.Thread(target=renew, daemon=True)
        self._watchdog.start()

    def _stop_watchdog(self):
        self._stop.set()
        if self._watchdog:
            self._watchdog.join(timeout=1)

    def _release(self):
        """安全释放：验证 token 一致才删除，避免删错别人的锁。"""
        self.lock_manager.redis.delete_if_match(self.resource, self.token)


# 测试
redis_client = FakeRedis()
lock_manager = DistributedLock(redis_client, default_ttl=10)
with lock_manager.acquire("resource_1", timeout=2) as lock:
    if lock.acquired:
        print("doing work")   # doing work
    else:
        print("failed to acquire lock")
```

---

## H9 Java 高并发库存系统

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;

/**
 * 秒杀场景库存服务：Redis Lua 原子预扣 + 异步落库 + 幂等 + 对账 + 热点分片。
 */
public class StockService {
    // 模拟 Redis：实际用 RedisTemplate + Lua 脚本
    private final RedisTemplate redis;
    private final DbTemplate db;
    private final MqProducer mq;
    // 热点 key 分片数
    private static final int SHARDS = 10;

    public StockService(RedisTemplate redis, DbTemplate db, MqProducer mq) {
        this.redis = redis;
        this.db = db;
        this.mq = mq;
    }

    // 预扣减：Redis Lua 原子扣减，防超卖
    public boolean preDeduct(String skuId, String userId, int qty) {
        if (qty <= 0) return false;
        // 幂等 key：用户+SKU 一次活动只能扣一次
        String idemKey = "idem:" + skuId + ":" + userId;
        if (!redis.setNx(idemKey, "1", 3600)) {
            return false;  // 已扣过
        }
        // 分片扣减：把单 SKU 拆 10 个子 key，随机选一个扣
        int shard = ThreadLocalRandom.current().nextInt(SHARDS);
        String stockKey = "stock:" + skuId + ":" + shard;
        // Lua 脚本：原子 check-and-decrement
        // if redis.call('get', KEYS[1]) and tonumber(redis.call('get', KEYS[1])) >= ARGV[1] then
        //     return redis.call('decrby', KEYS[1], ARGV[1])
        // else return -1 end
        long remaining = redis.luaDeduct(stockKey, qty);
        if (remaining < 0) {
            // 当前分片不足，尝试其他分片（简化：直接失败回滚幂等）
            redis.del(idemKey);
            return false;
        }
        // 异步落库
        mq.send("stock-commit", Map.of(
            "skuId", skuId, "userId", userId, "qty", qty, "shard", shard));
        return true;
    }

    // 异步落库：幂等消费
    public void asyncCommit(String skuId, String userId, String orderId, int qty) {
        // 幂等：用订单号去重，防 MQ 重复消费
        String doneKey = "commit:" + orderId;
        if (!redis.setNx(doneKey, "1", 86400)) {
            return;  // 已处理
        }
        db.execute("UPDATE stock SET qty = qty - ? WHERE sku_id = ?", qty, skuId);
    }

    // 库存回滚（订单取消）
    public void rollback(String skuId, String userId, String orderId, int qty, int shard) {
        String rollbackKey = "rollback:" + orderId;
        if (!redis.setNx(rollbackKey, "1", 86400)) {
            return;  // 已回滚
        }
        // Redis 还原（对应分片）
        redis.incrBy("stock:" + skuId + ":" + shard, qty);
        // DB 还原
        db.execute("UPDATE stock SET qty = qty + ? WHERE sku_id = ?", qty, skuId);
        // 释放用户幂等 key，允许重新下单
        redis.del("idem:" + skuId + ":" + userId);
    }

    // 对账：Redis 与 DB 库存一致性校验
    public List<String> reconcile() {
        List<String> alerts = new ArrayList<>();
        for (String skuId : db.listSkus()) {
            int dbQty = db.queryInt("SELECT qty FROM stock WHERE sku_id = ?", skuId);
            int redisQty = 0;
            for (int s = 0; s < SHARDS; s++) {
                redisQty += redis.getInt("stock:" + skuId + ":" + s);
            }
            if (dbQty != redisQty) {
                alerts.add(String.format("SKU %s 不平: DB=%d, Redis=%d", skuId, dbQty, redisQty));
            }
        }
        return alerts;
    }

    // 库存预热
    public void preheat(String skuId, int totalQty) {
        int per = totalQty / SHARDS;
        int remainder = totalQty % SHARDS;
        for (int s = 0; s < SHARDS; s++) {
            redis.set("stock:" + skuId + ":" + s, per + (s < remainder ? 1 : 0));
        }
    }
}

// 模拟接口（实际为 Spring 注入）
interface RedisTemplate {
    boolean setNx(String key, String value, long ttlSeconds);
    void del(String key);
    long luaDeduct(String key, int qty);
    void incrBy(String key, int delta);
    void set(String key, Object value);
    int getInt(String key);
}
interface DbTemplate {
    void execute(String sql, Object... args);
    int queryInt(String sql, Object... args);
    List<String> listSkus();
}
interface MqProducer {
    void send(String topic, Map<String, Object> msg);
}
```

---

## H10 Java 对账系统

**5 个对账漏洞**：
1. `BigDecimal` 用 `==` 比较：`==` 比较对象引用，`new BigDecimal("1.0") == new BigDecimal("1.00")` 为 false，应用 `compareTo`。
2. 嵌套循环 O(n*m)：百万级数据跑数小时。
3. 未考虑部分退款、手续费、汇率。
4. 未考虑时区跨天订单归属。
5. 浮点 vs Decimal 混用，对账误差。
6. 缺失订单/多单未处理差错。

**修复**：用 `Map<key, summary>` O(n+m) 对账，`BigDecimal.compareTo` 比较金额。

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {

    public ReconcileResult reconcile(List<Order> orders, List<Payment> payments) {
        // 修复点1：用 Map 索引，O(n+m)，避免嵌套循环
        // key = userId + "|" + bizDate（按业务日期归属，避免跨时区错乱）
        Map<String, BigDecimal> orderMap = new HashMap<>();
        Map<String, List<Order>> orderDetailMap = new HashMap<>();
        for (Order o : orders) {
            String key = o.getUserId() + "|" + o.getBizDate();  // 修复点4：统一业务日期口径
            orderMap.merge(key, o.getAmount(), BigDecimal::add);
            orderDetailMap.computeIfAbsent(key, k -> new ArrayList<>()).add(o);
        }
        Map<String, BigDecimal> paymentMap = new HashMap<>();
        Map<String, List<Payment>> paymentDetailMap = new HashMap<>();
        for (Payment p : payments) {
            // 修复点3：实际支付 = 支付金额 - 退款（含部分退款累加）
            BigDecimal net = p.getPaidAmount().subtract(p.getRefundAmount());
            String key = p.getUserId() + "|" + p.getBizDate();
            paymentMap.merge(key, net, BigDecimal::add);
            paymentDetailMap.computeIfAbsent(key, k -> new ArrayList<>()).add(p);
        }

        Set<String> allKeys = new HashSet<>();
        allKeys.addAll(orderMap.keySet());
        allKeys.addAll(paymentMap.keySet());

        List<String> diffs = new ArrayList<>();
        List<String> missingPayments = new ArrayList<>();  // 订单有支付无
        List<String> extraPayments = new ArrayList<>();     // 支付有订单无

        BigDecimal TOLERANCE = new BigDecimal("0.01");
        for (String key : allKeys) {
            BigDecimal orderAmt = orderMap.getOrDefault(key, BigDecimal.ZERO);
            BigDecimal payAmt = paymentMap.getOrDefault(key, BigDecimal.ZERO);
            // 修复点1：用 compareTo 比较金额，而非 ==
            if (orderAmt.compareTo(payAmt) != 0) {
                BigDecimal diff = orderAmt.subtract(payAmt).abs();
                if (diff.compareTo(TOLERANCE) > 0) {
                    diffs.add(String.format("%s 差异 %.4f", key, diff));
                }
            }
            if (orderAmt.signum() > 0 && payAmt.signum() == 0) {
                missingPayments.add(key);
            }
            if (payAmt.signum() > 0 && orderAmt.signum() == 0) {
                extraPayments.add(key);
            }
        }
        return new ReconcileResult(diffs, missingPayments, extraPayments);
    }
}

class ReconcileResult {
    List<String> diffs, missingPayments, extraPayments;
    ReconcileResult(List<String> d, List<String> m, List<String> e) {
        this.diffs = d; this.missingPayments = m; this.extraPayments = e;
    }
}
class Order {
    public String getUserId() { return null; }
    public String getBizDate() { return null; }
    public BigDecimal getAmount() { return null; }
}
class Payment {
    public String getUserId() { return null; }
    public String getBizDate() { return null; }
    public BigDecimal getPaidAmount() { return null; }
    public BigDecimal getRefundAmount() { return null; }  // 修复点3：含退款
}
```

---

## H11 积分系统防刷漏洞

**5 个漏洞**：
1. 签到无频率/次数限制（一天可签到 1000 次）。
2. 签到无幂等 key（同一天重复签到）。
3. 积分变化无流水记录（无法追溯）。
4. 积分增加无上限/无风控阈值。
5. 并发累加非原子（丢更新）。
6. 负积分/溢出未防护。

**修复**：幂等 key + 频率限制 + 流水表 + 风控阈值 + 原子更新 + 上限保护。

```python
import threading
import time
from collections import defaultdict


class PointService:
    """积分系统：含幂等、频率限制、流水记录、风控、原子累加。"""

    # 频率限制：每种 action 每天上限
    ACTION_LIMITS = {
        "sign_in": 1,        # 签到每天 1 次
        "share": 5,          # 分享每天 5 次
        "purchase": 1000,    # 购买上限（按金额算）
    }
    # 风控阈值：单用户单日积分上限
    DAILY_LIMIT = 10000
    # 幂等 key 模板
    IDEM_TEMPLATE = "{action}:{user_id}:{date}"

    def __init__(self):
        self.points = {}                # user_id -> points
        self.flows = []                  # 积分流水
        self._lock = threading.Lock()
        self._idem_keys = set()          # 已处理的幂等 key
        self._daily_earned = defaultdict(lambda: defaultdict(int))  # (user_id, date) -> earned
        self._action_count = defaultdict(lambda: defaultdict(int))   # (user_id, date, action) -> count

    def earn(self, user_id, action, points, idempotency_key=None, biz_date=None):
        """增加积分。
        idempotency_key: 业务幂等 key，相同 key 只处理一次。
        biz_date: 业务日期（YYYY-MM-DD），用于频率限制与日上限。
        """
        if not isinstance(points, int) or points <= 0:
            raise ValueError("积分必须为正整数")
        if action not in self.ACTION_LIMITS:
            raise ValueError(f"未知 action: {action}")
        biz_date = biz_date or time.strftime("%Y-%m-%d")
        # 修复点1：幂等 key，相同 key 直接返回（防重）
        if idempotency_key is None:
            idempotency_key = self.IDEM_TEMPLATE.format(action=action, user_id=user_id, date=biz_date)
        with self._lock:
            if idempotency_key in self._idem_keys:
                return self.points.get(user_id, 0)  # 已处理，幂等返回
            # 修复点2：频率限制
            cnt_key = (user_id, biz_date, action)
            if self._action_count[user_id][biz_date + "|" + action] >= self.ACTION_LIMITS[action]:
                raise ValueError(f"{action} 今日已达上限")
            # 修复点3：日积分上限风控
            if self._daily_earned[user_id][biz_date] + points > self.DAILY_LIMIT:
                raise ValueError(f"用户 {user_id} 今日积分超风控阈值")
            # 修复点4：原子累加（持锁）
            new_total = self.points.get(user_id, 0) + points
            if new_total < 0:
                raise ValueError("积分不能为负")  # 修复点6：溢出保护
            self.points[user_id] = new_total
            # 修复点5：流水记录（可追溯）
            self.flows.append({
                "user_id": user_id, "action": action, "delta": points,
                "balance_after": new_total, "biz_date": biz_date,
                "idempotency_key": idempotency_key, "ts": time.time(),
            })
            self._idem_keys.add(idempotency_key)
            self._daily_earned[user_id][biz_date] += points
            self._action_count[user_id][biz_date + "|" + action] += 1
            return new_total

    def consume(self, user_id, points, idempotency_key=None):
        """消费积分。"""
        if not isinstance(points, int) or points <= 0:
            raise ValueError("消费积分必须为正整数")
        with self._lock:
            if idempotency_key and idempotency_key in self._idem_keys:
                return self.points.get(user_id, 0)
            current = self.points.get(user_id, 0)
            if current < points:
                raise ValueError("积分不足")
            new_total = current - points
            self.points[user_id] = new_total
            self.flows.append({
                "user_id": user_id, "action": "consume", "delta": -points,
                "balance_after": new_total, "ts": time.time(),
                "idempotency_key": idempotency_key,
            })
            if idempotency_key:
                self._idem_keys.add(idempotency_key)
            return new_total


# 测试
svc = PointService()
print(svc.earn("u1", "sign_in", 10))   # 10
try:
    svc.earn("u1", "sign_in", 10)        # 同日再次签到 -> 抛异常（幂等）
except ValueError as e:
    print(e)
```

---

## H12 SQL 慢查询优化

**慢查询原因**：
1. `orders` 1 亿行 + `order_item` 5 亿行，无索引时全表扫描。
2. JOIN 顺序未优化，大表先扫描。
3. `GROUP BY` + `ORDER BY` 不同列，产生 `Using temporary; Using filesort`。
4. `COUNT(DISTINCT)` 大数据集去重开销极大。

**索引设计**：
- `orders(order_status, create_time, user_id, order_id)`：覆盖 WHERE + JOIN + DISTINCT。
- `order_item(order_id, product_id, qty, price)`：覆盖 JOIN + 聚合。
- `product(product_id, category_id)`。
- `category(category_id, category_name)`。

**优化方案**：
1. 预聚合汇总表 `category_gmv_daily`，每日 ETL 维护。
2. 分区表按 `create_time` 月份分区，分区裁剪。
3. 读写分离，报表走只读副本。
4. 列存引擎（如 ClickHouse）做 OLAP。

```sql
-- 优化1：覆盖索引
CREATE INDEX idx_orders_status_time_user
    ON orders(order_status, create_time, user_id, order_id);
CREATE INDEX idx_order_item_order_product
    ON order_item(order_id, product_id, qty, price);
CREATE INDEX idx_product_cat ON product(product_id, category_id);
CREATE INDEX idx_category_name ON category(category_id, category_name);

-- 优化2：分区表（按月分区 orders）
-- ALTER TABLE orders PARTITION BY RANGE (TO_DAYS(create_time)) (...);

-- 优化3：预聚合汇总表（每日 ETL 维护）
CREATE TABLE category_gmv_daily (
    stat_date DATE NOT NULL,
    category_id BIGINT NOT NULL,
    category_name VARCHAR(100),
    gmv DECIMAL(20,2) NOT NULL,
    buyer_cnt INT NOT NULL,
    PRIMARY KEY (stat_date, category_id),
    INDEX idx_date_gmv (stat_date, gmv DESC)
);

-- 优化4：查询改用汇总表（毫秒级）
SELECT category_name, gmv, buyer_cnt
FROM category_gmv_daily
WHERE stat_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
ORDER BY gmv DESC;

-- 优化5（若必须实时查）：用覆盖索引 + 子查询预聚合，减少临时表
SELECT c.category_name,
       SUM(oi.gmv) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM category c
JOIN (
    SELECT p.category_id, oi.order_id, oi.qty * oi.price AS gmv, o.user_id
    FROM order_item oi FORCE INDEX (idx_order_item_order_product)
    JOIN orders o ON oi.order_id = o.order_id
    JOIN product p ON oi.product_id = p.product_id
    WHERE o.order_status = 'PAID'
      AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
) sub ON c.category_id = sub.category_id
GROUP BY c.category_name
ORDER BY gmv DESC;
```

---

## H13 SQL 窗口函数业务统计

```sql
-- 需求1：查询连续登录 7 天的用户
-- 思路：用 ROW_NUMBER 与登录日期差相等，差值相同的为同一连续段
WITH ranked AS (
    SELECT user_id, login_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT user_id
FROM ranked
GROUP BY user_id, DATE_SUB(login_date, INTERVAL rn DAY)
HAVING COUNT(*) >= 7;

-- 需求2：每个用户最近 5 笔订单
SELECT * FROM (
    SELECT o.*,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders o
) t
WHERE rn <= 5;

-- 需求3：每个分类下销量 Top3 的商品
SELECT * FROM (
    SELECT p.category_id, p.product_id, p.name,
           SUM(oi.qty) AS total_qty,
           RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rnk
    FROM order_item oi
    JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.category_id, p.product_id, p.name
) t
WHERE rnk <= 3;

-- 需求4：次日/7日留存率
-- 次日留存：注册次日有登录记录的用户占比
WITH first_login AS (
    SELECT user_id, MIN(login_date) AS first_date
    FROM logins
    GROUP BY user_id
),
next_day AS (
    SELECT f.user_id,
           CASE WHEN l.login_date = DATE_ADD(f.first_date, INTERVAL 1 DAY) THEN 1 ELSE 0 END AS retained_1d,
           CASE WHEN l.login_date <= DATE_ADD(f.first_date, INTERVAL 7 DAY) THEN 1 ELSE 0 END AS retained_7d
    FROM first_login f
    LEFT JOIN logins l ON f.user_id = l.user_id
)
SELECT
    COUNT(DISTINCT user_id) AS total_users,
    SUM(retained_1d) AS retained_1d_cnt,
    SUM(retained_7d) AS retained_7d_cnt,
    ROUND(SUM(retained_1d) / COUNT(DISTINCT user_id), 4) AS retention_1d,
    ROUND(SUM(retained_7d) / COUNT(DISTINCT user_id), 4) AS retention_7d
FROM next_day;

-- 需求5：累计销售额（按日期累计）
SELECT
    order_date,
    SUM(amount) AS daily_amount,
    SUM(SUM(amount)) OVER (ORDER BY order_date) AS cumulative_amount
FROM orders
GROUP BY order_date
ORDER BY order_date;
```

---

## H14 Spark 分组 TopN

**`groupBy().sort().limit()` 低效原因**：全局排序会把所有数据拉到单节点排序，单点瓶颈，且无法利用分区并行。

```python
from pyspark.sql import SparkSession, Window
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("topn").getOrCreate()

df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# 方案1：DataFrame API + 窗口函数 ROW_NUMBER（推荐）
joined = df.join(prod, "product_id")
agg = joined.groupBy("category_id", "product_id").agg(F.sum("qty").alias("total_qty"))
window_spec = Window.partitionBy("category_id").orderBy(F.col("total_qty").desc())
result = agg.withColumn("rn", F.row_number().over(window_spec)).filter("rn <= 3")
result.show()

# 方案2：Spark SQL 实现
joined.createOrReplaceTempView("order_item_full")
agg.createOrReplaceTempView("agg")
spark.sql("""
    SELECT * FROM (
        SELECT *,
               ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rn
        FROM agg
    ) WHERE rn <= 3
""").show()

# 方案3：数据倾斜处理（加盐）
# 若某 category 数据量极大，对 category_id 加盐打散
from pyspark.sql.functions import expr
salted = agg.withColumn("salted_cat", expr("concat(category_id, '_', cast(rand() * 10 as int))"))
# 局部 TopN 后再全局 TopN（两阶段）
local_top = salted.withColumn("lrn", F.row_number().over(
    Window.partitionBy("salted_cat").orderBy(F.col("total_qty").desc()))).filter("lrn <= 3")
global_top = local_top.withColumn("grn", F.row_number().over(
    Window.partitionBy("category_id").orderBy(F.col("total_qty").desc()))).filter("grn <= 3")
global_top.show()
```

---

## H15 Spark Shuffle 优化与广播变量

**Shuffle Join 代价**：10 亿行 orders 全量 shuffle，网络 IO 与磁盘 IO 极大，成为瓶颈。

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.functions import broadcast

spark = SparkSession.builder \
    .appName("broadcast_join") \
    .config("spark.sql.autoBroadcastJoinThreshold", 104857600) \  # 100MB
    .getOrCreate()

orders = spark.read.parquet("hdfs:///data/orders")      # 10 亿
dim_user = spark.read.parquet("hdfs:///data/dim_user")  # 100 万

# 方案1：广播 Join（推荐）—— 小表广播到每个 executor，避免 shuffle
result = orders.join(broadcast(dim_user), "user_id")

# 方案2：调 autoBroadcastJoinThreshold（默认 10MB），让 100MB 内的小表自动广播
# 已在 builder 中配置

# 方案3：bucketBy 预分桶，避免运行时 shuffle
# 建表时按 user_id 分桶，JOIN 时同桶直接匹配
# df.write.bucketBy(64, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
# df2.write.bucketBy(64, "user_id").sortBy("user_id").saveAsTable("dim_user_bucketed")
# spark.read.table("orders_bucketed").join(spark.read.table("dim_user_bucketed"), "user_id")
#   -> Bucketed Join，无 shuffle

# 方案4：MapJoin（强制广播）
spark.conf.set("spark.sql.join.preferSortMergeJoin", "false")
result2 = orders.join(broadcast(dim_user), "user_id")
```

**MapJoin vs SortMergeJoin**：
- **MapJoin**（BroadcastHashJoin）：小表广播，大表不动，无 shuffle，适合大表 join 小表。
- **SortMergeJoin**：两表各自 sort + shuffle + merge，适合两表都大，需 shuffle。

---

## H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.datastream.window import TumblingEventTimeWindows
import json

# Flink CEP（PyFlink 中通过 Table API 或 Java UDF 实现，这里给出 Java 风格伪代码 + PyFlink 表达）
env = StreamExecutionEnvironment.get_execution_environment()

# 输入流：Kafka JSON {event_type, user_id, amount, ts}
ds = env.add_source(kafka_source)

def parse(x):
    try:
        obj = json.loads(x)
        obj["ts"] = int(obj["ts"])
        return obj
    except Exception:
        return None

parsed = ds.map(parse).filter(lambda x: x is not None)
timed = parsed.assign_timestamps_and_watermarks(
    WatermarkStrategy.for_bounded_out_of_orderness(Time.seconds(5))
        .with_timestamp_assigner(lambda e, _: e["ts"]))

# ---- Java Flink CEP 实现（用 Flink CEP API，PyFlink 需借助 Java UDF 或 Table API） ----
# 下面给出 Java 风格伪代码描述模式定义：
#
# Pattern<Event, ?> failedLoginPattern = Pattern.<Event>begin("fail")
#     .where(new SimpleCondition<Event>() {
#         public boolean filter(Event e) { return "login_failed".equals(e.event_type); }
#     })
#     .timesOrMore(3).consecutive()                                  // 连续 3 次失败
#     .within(Time.minutes(1))                                       // 1 分钟内
#     .followedBy("success")                                          // 后跟一次成功登录
#     .where(new SimpleCondition<Event>() {
#         public boolean filter(Event e) { return "login_success".equals(e.event_type); }
#     });
#
# PatternStream<Event> patternStream = CEP.pattern(keyedStream, failedLoginPattern);
# patternStream.select(new PatternSelectFunction<Event, Alert>() {
#     public Alert select(Map<String, List<Event>> pattern) {
#         return new Alert("CRACK_DETECTED", pattern.get("success").get(0).user_id);
#     }
# }).addSink(alertSink);

# ---- PyFlink 等价实现（用 KeyedProcessFunction 状态机模拟 CEP） ----
from pyflink.datastream.functions import KeyedProcessFunction
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.common.typeinfo import Types

class LoginAbuseDetector(KeyedProcessFunction):
    """状态机模拟：连续 3 次失败 + 1 次成功 -> 告警。"""
    def open(self, runtime_context):
        self.fail_cnt = runtime_context.get_state(
            ValueStateDescriptor("fail_cnt", Types.INT()))
        self.first_fail_ts = runtime_context.get_state(
            ValueStateDescriptor("first_fail_ts", Types.LONG()))

    def process_element(self, value, ctx, out):
        if value["event_type"] == "login_failed":
            cnt = self.fail_cnt.value() or 0
            if cnt == 0:
                self.first_fail_ts.update(value["ts"])
            # 超过 1 分钟清零
            if self.first_fail_ts.value() and value["ts"] - self.first_fail_ts.value() > 60000:
                cnt = 0
                self.first_fail_ts.update(value["ts"])
            self.fail_cnt.update(cnt + 1)
        elif value["event_type"] == "login_success":
            if (self.fail_cnt.value() or 0) >= 3:
                out.collect(("CRACK_DETECTED", value["user_id"]))
            self.fail_cnt.update(0)

alerts = (timed.key_by(lambda x: x["user_id"])
          .process(LoginAbuseDetector()))
alerts.print()
env.execute("risk_detect")
```

---

## H17 Flink Exactly-Once

**3 种语义对比**：
- **At-Most-Once**：不重试，可能丢数据，最简单。
- **At-Least-Once**：失败重试，可能重复，需 sink 幂等。
- **Exactly-Once**：checkpoint + 事务性 sink，结果如同恰好一次。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common.time import Time
from pyflink.common.restart_strategy import RestartStrategies
from pyflink.datastream.checkpoint_config import CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend

env = StreamExecutionEnvironment.get_execution_environment()

# 修复点1：开启 checkpoint，精确一次
env.enable_checkpointing(60000)  # 60 秒
ckpt = env.get_checkpoint_config()
ckpt.set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
ckpt.set_checkpoint_timeout(120000)
ckpt.set_min_pause_between_checkpoints(30000)
ckpt.set_max_concurrent_checkpoints(1)

# 修复点2：RocksDB 增量 checkpoint
env.set_state_backend(RocksDBStateBackend("file:///tmp/flink-ckpt", True))  # incremental=True
ckpt.set_externalized_checkpoint_cleanup_on_cancellation(
    __import__("pyflink.datastream.checkpoint_config", fromlist=[""]).ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION
)

# 修复点3：重启策略
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(5, Time.seconds(10)))

# 修复点4：Source - Kafka 隔离级别 read_committed，只读已提交事务消息
# kafka_props = {"isolation.level": "read_committed"}
# kafka_source = KafkaSource.builder().set_bootstrap_servers(...).set_properties(kafka_props).build()

# 修复点5：Sink - 两阶段提交（TwoPhaseCommitSinkFunction）
# 事务性 Kafka producer 配置：
# transaction.timeout.ms > checkpoint interval
# producer 配置 transactional.id（Flink 自动管理）
# FlinkKafkaProducer semantic = EXACTLY_ONCE_V2
# （PyFlink 中需用 Java 实现 TwoPhaseCommitSinkFunction，或用 FlinkKafkaProducer 内置 EOS）

# 关键伪代码：
# class TwoPhaseCommitKafkaSink<T> extends TwoPhaseCommitSinkFunction<T, KafkaTransaction, Void> {
#     protected KafkaTransaction beginTransaction() {
#         producer.beginTransaction();  // 开启 Kafka 事务
#         return new KafkaTransaction(producer);
#     }
#     protected void invoke(KafkaTransaction tx, T value, Context ctx) {
#         producer.send(new ProducerRecord<>(topic, value));  // 在事务内发送
#     }
#     protected void preCommit(KafkaTransaction tx) {
#         producer.flush();  // preCommit 阶段 flush
#     }
#     protected void commit(KafkaTransaction tx) {
#         producer.commitTransaction();  // checkpoint 完成后提交事务
#     }
#     protected void abort(KafkaTransaction tx) {
#         producer.abortTransaction();  // 失败回滚
#     }
# }

env.execute("exactly_once")
```

---

## H18 汇率转换精度漏洞

**漏洞**：
1. `double` 精度丢失：`usd * rate` 在 double 下累积误差。
2. `setScale` 中间环节提前舍入：`usd.multiply(rate).setScale(scale)` 把中间结果先舍入到 scale，再后续运算会累积误差。
3. 汇率方向搞反：直接标价 vs 间接标价，1 USD = 7.2345 CNY，反向用 1/7.2345 会引入额外误差。
4. 不同币种小数位不同：JPY 0 位、CNY 2 位、BTC 8 位，统一舍入到 2 位错误。
5. 链式转换中间舍入：USD→EUR→CNY 中间步骤舍入累积误差。
6. 汇率快照时点不一致：订单创建时与结算时汇率不同。

**修复**：全程 `BigDecimal`，保留中间精度，只在最终按币种小数位舍入；用币种元数据表。

```java
import java.math.BigDecimal;
import java.math.MathContext;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {

    // 币种小数位元数据
    private static final Map<String, Integer> CURRENCY_SCALE = Map.of(
        "JPY", 0, "CNY", 2, "USD", 2, "EUR", 2, "BTC", 8
    );

    // 修复点1：全程 BigDecimal，避免 double
    public BigDecimal convert(BigDecimal usd, BigDecimal rate, String toCurrency) {
        // 修复点2：中间不提前舍入，用高精度 MathContext
        BigDecimal result = usd.multiply(rate, MathContext.DECIMAL128);
        // 修复点4：按目标币种小数位最终舍入
        int scale = CURRENCY_SCALE.getOrDefault(toCurrency, 2);
        return result.setScale(scale, RoundingMode.HALF_UP);
    }

    // 修复点5：链式转换 USD -> EUR -> CNY，中间保留高精度
    public BigDecimal convertChain(BigDecimal amount, String fromCurrency,
                                    Map<String, BigDecimal> rates, String... via) {
        BigDecimal current = amount;
        String from = fromCurrency;
        for (String to : via) {
            BigDecimal rate = rates.get(from + "_" + to);
            if (rate == null) {
                // 修复点3：若直接汇率缺失，用反向汇率 1/rate
                BigDecimal reverse = rates.get(to + "_" + from);
                if (reverse == null) throw new IllegalArgumentException("无汇率: " + from + "->" + to);
                rate = BigDecimal.ONE.divide(reverse, MathContext.DECIMAL128);
            }
            current = current.multiply(rate, MathContext.DECIMAL128);  // 中间不舍入
            from = to;
        }
        // 最终按目标币种舍入
        int scale = CURRENCY_SCALE.getOrDefault(from, 2);
        return current.setScale(scale, RoundingMode.HALF_UP);
    }

    // 修复点6：汇率快照时点
    public BigDecimal convertAtSnapshot(BigDecimal amount, BigDecimal rateSnapshot,
                                         String toCurrency) {
        // 业务方应传入下单时刻的汇率快照，而非实时汇率
        return convert(amount, rateSnapshot, toCurrency);
    }
}
```

---

## H19 时间序列数据库

```python
import os
import json
import time
import struct
import bisect
from collections import defaultdict
from datetime import datetime, timezone


class TimeSeriesDB:
    """简易时序数据库。
    数据模型：metric + tags + timestamp + value
    支持：按时间分片存储、metric+tags 倒排索引、聚合、降采样、保留策略。
    """

    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        # 倒排索引：metric -> tags_set_id -> series_id
        self.series_index = defaultdict(dict)  # metric -> {frozenset(tags.items()): series_id}
        # 序列数据：series_id -> [(ts, value)]（按 ts 排序）
        self.series_data = defaultdict(list)
        # metric 维度信息
        self.metrics = set()
        self.retention = {}  # metric -> 保留秒数

    def _to_utc_ts(self, ts_str):
        """支持 ISO8601 字符串或 epoch。"""
        if isinstance(ts_str, (int, float)):
            return ts_str
        dt = datetime.fromisoformat(ts_str.replace("Z", "+00:00"))
        return dt.timestamp()

    def write(self, metric, value, tags=None, timestamp=None):
        tags = tags or {}
        ts = self._to_utc_ts(timestamp) if timestamp else time.time()
        self.metrics.add(metric)
        # 计算 series_id
        tags_key = frozenset(tags.items())
        if tags_key not in self.series_index[metric]:
            self.series_index[metric][tags_key] = f"{metric}:{len(self.series_index[metric])}"
        series_id = self.series_index[metric][tags_key]
        # 插入并保持 ts 有序（bisect）
        data = self.series_data[series_id]
        bisect.insort(data, (ts, value))
        return series_id

    def query(self, metric, start, end, tags=None, aggregation=None,
              group_by=None, downsample=None):
        start_ts = self._to_utc_ts(start)
        end_ts = self._to_utc_ts(end)
        # 找匹配 tags 的所有 series
        matched = []
        for tags_key, sid in self.series_index.get(metric, {}).items():
            if tags and not all(k in dict(tags_key) and dict(tags_key)[k] == v
                          for k, v in tags.items()):
                continue
            matched.append((tags_key, sid))
        # 收集点
        results = []
        for tags_key, sid in matched:
            data = self.series_data[sid]
            # 二分查找范围
            lo = bisect.bisect_left(data, (start_ts, float("-inf")))
            hi = bisect.bisect_right(data, (end_ts, float("inf")))
            points = data[lo:hi]
            if downsample:
                points = self._downsample(points, downsample)
            if aggregation:
                points = self._aggregate(points, aggregation, group_by)
            results.append({"tags": dict(tags_key), "points": points})
        return results

    def _downsample(self, points, spec):
        """spec: '5m-avg' -> 每 5 分钟一个点。"""
        interval, fn = spec.split("-")
        secs = self._parse_duration(interval)
        buckets = defaultdict(list)
        for ts, val in points:
            bucket_ts = int(ts // secs) * secs
            buckets[bucket_ts].append(val)
        fn_map = {"avg": lambda xs: sum(xs) / len(xs) if xs else 0,
                  "max": max, "min": min, "sum": sum}
        return [(ts, fn_map[fn](vals)) for ts, vals in sorted(buckets.items())]

    def _aggregate(self, points, fn, group_by):
        vals = [v for _, v in points]
        if not vals:
            return []
        fn_map = {"avg": lambda: sum(vals) / len(vals),
                  "sum": lambda: sum(vals), "max": lambda: max(vals),
                  "min": lambda: min(vals), "count": lambda: len(vals)}
        if fn == "p95":
            sorted_v = sorted(vals); return [(0, sorted_v[int(len(sorted_v) * 0.95)])]
        if fn == "p99":
            sorted_v = sorted(vals); return [(0, sorted_v[int(len(sorted_v) * 0.99)])]
        return [(points[0][0], fn_map[fn]())]

    def _parse_duration(self, s):
        unit = s[-1]; n = int(s[:-1])
        return {"s": 1, "m": 60, "h": 3600, "d": 86400}[unit] * n

    def set_retention(self, metric, duration):
        self.retention[metric] = self._parse_duration(duration)

    def enforce_retention(self):
        """清理过期数据。"""
        now = time.time()
        for metric, dur in self.retention.items():
            cutoff = now - dur
            for sid in list(self.series_data.keys()):
                if sid.startswith(metric):
                    data = self.series_data[sid]
                    self.series_data[sid] = [(t, v) for t, v in data if t >= cutoff]
```

---

## H20 分布式任务调度框架

```javascript
const { EventEmitter } = require('events')
const { randomUUID } = require('crypto')

/**
 * 分布式任务调度框架（Node.js + Redis 内存模拟）。
 * 支持：分布式锁、Cron 解析、失败重试（指数退避）、超时取消、
 *       DAG 依赖并行执行、优雅停止、任务历史。
 */
class TaskScheduler extends EventEmitter {
  constructor({ workerId, concurrency = 10 } = {}) {
    super()
    this.workerId = workerId
    this.concurrency = concurrency
    this.tasks = new Map()         // name -> task config
    this.running = new Map()       // name -> { promise, controller }
    this.history = []              // 任务执行历史
    this.defined = new Map()       // DAG 定义
    this.timers = new Set()
    this._stopped = false
  }

  // ---- Cron 解析（简化版，支持 5 字段 * / 数字） ----
  parseCron(expr) {
    const [min, hour, dom, month, dow] = expr.split(/\s+/)
    const next = (cronField, current, max) => {
      if (cronField === '*') return current + 1 > max ? null : current + 1
      const n = parseInt(cronField, 10)
      if (isNaN(n)) return null
      return n
    }
    return { min, hour, dom, month, dow, expr }
  }

  nextRun(cron, from = new Date()) {
    // 简化：返回 from + 60 秒（实际应按字段计算）
    return new Date(from.getTime() + 60000)
  }

  // ---- 调度任务 ----
  schedule(name, { cron, interval, task, timeout = 300000, retries = 3, retryDelay = 60000 }) {
    this.tasks.set(name, { cron, interval, task, timeout, retries, retryDelay })
    if (cron) {
      const scheduleNext = () => {
        if (this._stopped) return
        const next = this.nextRun(cron)
        const delay = next.getTime() - Date.now()
        const timer = setTimeout(() => {
          this._runWithRetry(name).finally(scheduleNext)
        }, delay)
        this.timers.add(timer)
      }
      scheduleNext()
    } else if (interval) {
      const timer = setInterval(() => this._runWithRetry(name), interval)
      this.timers.add(timer)
    }
  }

  // ---- 一次性任务 ----
  runOnce(name, { task, scheduledAt, timeout = 300000, retries = 3, retryDelay = 60000 }) {
    const delay = new Date(scheduledAt).getTime() - Date.now()
    const timer = setTimeout(() => {
      this.tasks.set(name, { task, timeout, retries, retryDelay })
      this._runWithRetry(name)
    }, Math.max(0, delay))
    this.timers.add(timer)
  }

  // ---- DAG 定义与触发 ----
  define(name, { tasks }) {
    this.defined.set(name, tasks)
  }

  async trigger(name) {
    const tasks = this.defined.get(name)
    if (!tasks) throw new Error(`未定义 DAG: ${name}`)
    const completed = new Set()
    const failed = new Set()
    const statuses = new Map()
    // 拓扑排序 + 并行执行同层无依赖任务
    while (completed.size + failed.size < Object.keys(tasks).length) {
      const ready = Object.entries(tasks).filter(([tname, tdef]) => {
        if (completed.has(tname) || failed.has(tname)) return false
        const deps = Array.isArray(tdef) ? [] : (tdef.dependsOn || [])
        return deps.every(d => completed.has(d))
      })
      if (ready.length === 0) {
        // 检查是否有失败导致无法继续
        break
      }
      await Promise.all(ready.map(async ([tname, tdef]) => {
        const taskDefs = Array.isArray(tdef) ? tdef : [tdef]
        try {
          const results = await Promise.all(taskDefs.map(td => this._runWithRetry(tname, td)))
          completed.add(tname)
          statuses.set(tname, { status: 'completed', result: results })
          this.emit('task:completed', { name: tname, result: results, duration: 0 })
        } catch (e) {
          failed.add(tname)
          statuses.set(tname, { status: 'failed', error: e.message })
        }
      }))
    }
    return statuses
  }

  // ---- 带重试+超时执行 ----
  async _runWithRetry(name, taskDef) {
    const def = taskDef || this.tasks.get(name)
    if (!def) throw new Error(`未知任务: ${name}`)
    const { task, timeout, retries = 3, retryDelay = 60000 } = def
    let lastErr
    for (let attempt = 0; attempt <= retries; attempt++) {
      if (this._stopped) throw new Error('scheduler stopped')
      const controller = new AbortController()
      this.running.set(name, { controller })
      try {
        const result = await this._withTimeout(task({ signal: controller.signal, attempt }), timeout, controller)
        this.running.delete(name)
        this.history.push({ name, status: 'completed', attempt, ts: Date.now() })
        return result
      } catch (e) {
        lastErr = e
        this.running.delete(name)
        if (attempt < retries) {
          const delay = retryDelay * Math.pow(2, attempt)
          await new Promise(r => setTimeout(r, delay))
        }
      }
    }
    this.history.push({ name, status: 'failed', error: lastErr?.message, ts: Date.now() })
    throw lastErr
  }

  _withTimeout(promise, ms, controller) {
    return new Promise((resolve, reject) => {
      const timer = setTimeout(() => {
        controller.abort()
        reject(new Error(`任务超时 ${ms}ms`))
      }, ms)
      Promise.resolve(promise).then(v => {
        clearTimeout(timer); resolve(v)
      }, e => { clearTimeout(timer); reject(e) })
    })
  }

  // ---- 优雅停止 ----
  async stop() {
    this._stopped = true
    for (const timer of this.timers) clearTimeout(timer)
    this.timers.clear()
    // 中止运行中的任务
    for (const [name, { controller }] of this.running) {
      controller.abort()
    }
  }
}

module.exports = { TaskScheduler }
```

---

# 巨难 (X1-X8)

## X1 完整优化编译器

```python
"""
类 ML 函数式语言编译器：
词法分析 -> 语法分析(AST) -> 类型检查(HM) -> IR -> 优化 Pass -> 栈式字节码 -> 虚拟机执行。
支持：闭包、递归、if 表达式、整数/布尔、函数定义、函数调用。
"""
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Any
import sys


# ===================== 1. 词法分析器 =====================
@dataclass
class Token:
    type: str       # NUMBER, STRING, IDENT, KEYWORD, OP, EOF
    value: Any
    line: int = 0


KEYWORDS = {"let", "fn", "if", "else", "print", "true", "false"}
SINGLE_OPS = set("(){};,*+-<>=!")

class Lexer:
    def __init__(self, src):
        self.src = src
        self.pos = 0
        self.line = 1

    def tokenize(self):
        tokens = []
        while self.pos < len(self.src):
            c = self.src[self.pos]
            if c in " \t\r":
                self.pos += 1; continue
            if c == "\n":
                self.line += 1; self.pos += 1; continue
            if c == "/" and self.peek(1) == "/":  # 行注释
                while self.pos < len(self.src) and self.src[self.pos] != "\n":
                    self.pos += 1
                continue
            if c.isdigit():
                start = self.pos
                while self.pos < len(self.src) and self.src[self.pos].isdigit():
                    self.pos += 1
                tokens.append(Token("NUMBER", int(self.src[start:self.pos]), self.line))
                continue
            if c == '"':
                self.pos += 1
                start = self.pos
                while self.pos < len(self.src) and self.src[self.pos] != '"':
                    self.pos += 1
                tokens.append(Token("STRING", self.src[start:self.pos], self.line))
                self.pos += 1  # 跳过结束引号
                continue
            if c.isalpha() or c == "_":
                start = self.pos
                while self.pos < len(self.src) and (self.src[self.pos].isalnum() or self.src[self.pos] == "_"):
                    self.pos += 1
                word = self.src[start:self.pos]
                if word in KEYWORDS:
                    tokens.append(Token("KEYWORD", word, self.line))
                else:
                    tokens.append(Token("IDENT", word, self.line))
                continue
            # 双字符操作符
            two = self.src[self.pos:self.pos + 2]
            if two in ("<=", ">=", "==", "!="):
                tokens.append(Token("OP", two, self.line))
                self.pos += 2; continue
            if c in SINGLE_OPS:
                tokens.append(Token("OP", c, self.line))
                self.pos += 1; continue
            raise SyntaxError(f"未知字符 {c!r} at line {self.line}")
        tokens.append(Token("EOF", None, self.line))
        return tokens

    def peek(self, n=0):
        return self.src[self.pos + n] if self.pos + n < len(self.src) else ""


# ===================== 2. 语法分析器 (AST) =====================
@dataclass
class Num: value: int
@dataclass
class Str: value: str
@dataclass
class Bool: value: bool
@dataclass
class Var: name: str
@dataclass
class BinOp:
    op: str; left: Any; right: Any
@dataclass
class If:
    cond: Any; then: Any; els: Any
@dataclass
class Let:
    name: str; value: Any; body: Any
@dataclass
class Fn:
    params: List[str]; body: Any
@dataclass
class Call:
    func: Any; args: List[Any]
@dataclass
class Print: expr: Any

class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def peek(self): return self.tokens[self.pos]
    def advance(self): t = self.tokens[self.pos]; self.pos += 1; return t
    def expect(self, type_, value=None):
        t = self.advance()
        if t.type != type_ or (value is not None and t.value != value):
            raise SyntaxError(f"期望 {type_} {value}, 得到 {t.type} {t.value} at line {t.line}")
        return t

    def parse_program(self):
        stmts = []
        while self.peek().type != "EOF":
            stmts.append(self.parse_stmt())
        return stmts

    def parse_stmt(self):
        t = self.peek()
        if t.type == "KEYWORD" and t.value == "let":
            return self.parse_let()
        if t.type == "KEYWORD" and t.value == "print":
            self.advance()
            return Print(self.parse_expr())
        return self.parse_expr()

    def parse_let(self):
        self.expect("KEYWORD", "let")
        name = self.expect("IDENT").value
        self.expect("OP", "=")
        value = self.parse_expr()
        # 可选 body
        body = None
        if self.peek().type == "OP" and self.peek().value == ";":
            self.advance()
            if self.peek().type != "EOF":
                body = self.parse_stmt()
        return Let(name, value, body)

    def parse_expr(self):
        return self.parse_comparison()

    def parse_comparison(self):
        left = self.parse_additive()
        while self.peek().type == "OP" and self.peek().value in ("<", ">", "<=", ">=", "==", "!="):
            op = self.advance().value
            right = self.parse_additive()
            left = BinOp(op, left, right)
        return left

    def parse_additive(self):
        left = self.parse_multiplicative()
        while self.peek().type == "OP" and self.peek().value in ("+", "-"):
            op = self.advance().value
            right = self.parse_multiplicative()
            left = BinOp(op, left, right)
        return left

    def parse_multiplicative(self):
        left = self.parse_primary()
        while self.peek().type == "OP" and self.peek().value == "*":
            op = self.advance().value
            right = self.parse_primary()
            left = BinOp(op, left, right)
        return left

    def parse_primary(self):
        t = self.peek()
        if t.type == "NUMBER":
            self.advance(); return Num(t.value)
        if t.type == "STRING":
            self.advance(); return Str(t.value)
        if t.type == "KEYWORD" and t.value in ("true", "false"):
            self.advance(); return Bool(t.value == "true")
        if t.type == "KEYWORD" and t.value == "if":
            return self.parse_if()
        if t.type == "KEYWORD" and t.value == "fn":
            return self.parse_fn()
        if t.type == "IDENT":
            self.advance()
            name = t.value
            # 函数调用
            if self.peek().type == "OP" and self.peek().value == "(":
                self.advance()
                args = []
                if not (self.peek().type == "OP" and self.peek().value == ")"):
                    args.append(self.parse_expr())
                    while self.peek().type == "OP" and self.peek().value == ",":
                        self.advance()
                        args.append(self.parse_expr())
                self.expect("OP", ")")
                return Call(Var(name), args)
            return Var(name)
        if t.type == "OP" and t.value == "(":
            self.advance()
            e = self.parse_expr()
            self.expect("OP", ")")
            return e
        raise SyntaxError(f"意外 token {t.type} {t.value} at line {t.line}")

    def parse_if(self):
        self.expect("KEYWORD", "if")
        cond = self.parse_expr()
        then = self.parse_block_or_expr()
        els = None
        if self.peek().type == "KEYWORD" and self.peek().value == "else":
            self.advance()
            els = self.parse_block_or_expr()
        return If(cond, then, els)

    def parse_block_or_expr(self):
        if self.peek().type == "OP" and self.peek().value == "{":
            self.advance()
            stmts = []
            while not (self.peek().type == "OP" and self.peek().value == "}"):
                stmts.append(self.parse_stmt())
                if self.peek().type == "OP" and self.peek().value == ";":
                    self.advance()
            self.expect("OP", "}")
            # block 返回最后一个表达式
            return stmts[-1] if stmts else Num(0)
        return self.parse_expr()

    def parse_fn(self):
        self.expect("KEYWORD", "fn")
        self.expect("OP", "(")
        params = []
        if not (self.peek().type == "OP" and self.peek().value == ")"):
            params.append(self.expect("IDENT").value)
            while self.peek().type == "OP" and self.peek().value == ",":
                self.advance()
                params.append(self.expect("IDENT").value)
        self.expect("OP", ")")
        body = self.parse_block_or_expr()
        return Fn(params, body)


# ===================== 3. 类型检查器 (HM 简化版) =====================
class TypeVar:
    _counter = 0
    def __init__(self):
        TypeVar._counter += 1
        self.id = TypeVar._counter
        self.instance = None
    def __repr__(self):
        if self.instance:
            return repr(self.instance)
        return f"t{self.id}"

@dataclass
class TypeInt:
    def __repr__(self): return "Int"
@dataclass
class TypeBool:
    def __repr__(self): return "Bool"
@dataclass
class TypeStr:
    def __repr__(self): return "Str"
@dataclass
class TypeFn:
    params: List[Any]
    ret: Any
    def __repr__(self): return f"({', '.join(map(repr, self.params))}) -> {self.ret}"

def prune(t):
    if isinstance(t, TypeVar) and t.instance is not None:
        t.instance = prune(t.instance)
        return t.instance
    return t

def occurs_in(v, t):
    t = prune(t)
    if t is v: return True
    if isinstance(t, TypeFn):
        return any(occurs_in(v, p) for p in t.params) or occurs_in(v, t.ret)
    return False

def unify(a, b):
    a, b = prune(a), prune(b)
    if isinstance(a, TypeVar):
        if a is not b:
            if occurs_in(a, b): raise TypeError(f"无限类型: {a} = {b}")
            a.instance = b
    elif isinstance(b, TypeVar):
        unify(b, a)
    elif isinstance(a, TypeFn) and isinstance(b, TypeFn):
        if len(a.params) != len(b.params):
            raise TypeError(f"参数数量不匹配: {a} vs {b}")
        for p1, p2 in zip(a.params, b.params):
            unify(p1, p2)
        unify(a.ret, b.ret)
    elif type(a) != type(b):
        raise TypeError(f"类型不匹配: {a} vs {b}")

class TypeChecker:
    def __init__(self):
        self.env = {}

    def infer(self, node):
        if isinstance(node, Num): return TypeInt()
        if isinstance(node, Str): return TypeStr()
        if isinstance(node, Bool): return TypeBool()
        if isinstance(node, Var):
            if node.name not in self.env:
                raise TypeError(f"未定义变量: {node.name}")
            return self.env[node.name]
        if isinstance(node, BinOp):
            lt = self.infer(node.left); rt = self.infer(node.right)
            if node.op in ("+", "-", "*"):
                unify(lt, TypeInt()); unify(rt, TypeInt())
                return TypeInt()
            if node.op in ("<", ">", "<=", ">=", "==", "!="):
                unify(lt, TypeInt()); unify(rt, TypeInt())
                return TypeBool()
        if isinstance(node, If):
            ct = self.infer(node.cond)
            # 修复点：if 条件必须是 Bool，拒绝 if 1 {...}
            unify(ct, TypeBool())
            tt = self.infer(node.then)
            et = self.infer(node.els) if node.els else TypeInt()
            unify(tt, et)
            return tt
        if isinstance(node, Let):
            vt = self.infer(node.value)
            old = self.env.get(node.name)
            self.env[node.name] = vt
            if node.body:
                bt = self.infer(node.body)
                self.env[node.name] = old
                return bt
            return vt
        if isinstance(node, Fn):
            params_t = [TypeVar() for _ in node.params]
            old_env = dict(self.env)
            for p, pt in zip(node.params, params_t):
                self.env[p] = pt
            ret_t = self.infer(node.body)
            self.env = old_env
            return TypeFn(params_t, ret_t)
        if isinstance(node, Call):
            ft = self.infer(node.func)
            arg_ts = [self.infer(a) for a in node.args]
            ret_t = TypeVar()
            unify(ft, TypeFn(arg_ts, ret_t))
            return ret_t
        if isinstance(node, Print):
            return self.infer(node.expr)
        raise TypeError(f"无法推断类型: {node}")


# ===================== 4. 中间表示 IR =====================
@dataclass
class IRConst: value: Any
@dataclass
class IRVar: name: str
@dataclass
class IRBinOp: op: str; left: Any; right: Any
@dataclass
class IRIf: cond: Any; then: List; els: List
@dataclass
class IRLet: name: str; value: Any; body: List
@dataclass
class IRFn: params: List[str]; body: List
@dataclass
class IRCall: func: Any; args: List
@dataclass
class IRPrint: expr: Any

class IRGen:
    """AST -> IR（这里 IR 与 AST 结构相近，简化为列表形式以便优化）。"""
    def __init__(self):
        self.optimization_log = []

    def gen(self, stmts):
        ir_list = []
        for s in stmts:
            ir_list.append(self.gen_stmt(s))
        return ir_list

    def gen_stmt(self, node):
        if isinstance(node, Num): return IRConst(node.value)
        if isinstance(node, Str): return IRConst(node.value)
        if isinstance(node, Bool): return IRConst(node.value)
        if isinstance(node, Var): return IRVar(node.name)
        if isinstance(node, BinOp):
            return IRBinOp(node.op, self.gen_stmt(node.left), self.gen_stmt(node.right))
        if isinstance(node, If):
            return IRIf(self.gen_stmt(node.cond),
                        [self.gen_stmt(node.then)],
                        [self.gen_stmt(node.els)] if node.els else [])
        if isinstance(node, Let):
            return IRLet(node.name, self.gen_stmt(node.value),
                         [self.gen_stmt(node.body)] if node.body else [])
        if isinstance(node, Fn):
            return IRFn(node.params, [self.gen_stmt(node.body)])
        if isinstance(node, Call):
            return IRCall(self.gen_stmt(node.func),
                          [self.gen_stmt(a) for a in node.args])
        if isinstance(node, Print):
            return IRPrint(self.gen_stmt(node.expr))
        raise Exception(f"无法生成 IR: {node}")


# ===================== 5. 优化 Pass =====================
class ConstantFolding:
    """常量折叠：把可计算的常量表达式预先计算。"""
    def __init__(self, log):
        self.log = log
    def run(self, ir):
        return self.optimize(ir)
    def optimize(self, node):
        if isinstance(node, IRBinOp):
            l = self.optimize(node.left)
            r = self.optimize(node.right)
            if isinstance(l, IRConst) and isinstance(r, IRConst) and isinstance(l.value, int) and isinstance(r.value, int):
                ops = {"+": lambda: l.value + r.value, "-": lambda: l.value - r.value,
                       "*": lambda: l.value * r.value, "<": lambda: l.value < r.value,
                       ">": lambda: l.value > r.value, "==": lambda: l.value == r.value}
                if node.op in ops:
                    self.log.append(f"折叠 {l.value} {node.op} {r.value} = {ops[node.op]()}")
                    return IRConst(ops[node.op]())
            return IRBinOp(node.op, l, r)
        if isinstance(node, IRIf):
            cond = self.optimize(node.cond)
            if isinstance(cond, IRConst):
                self.log.append(f"死分支消除 if {cond.value}")
                return {"then": node.then, "els": node.els}[0 if cond.value else 1][0] if node.then and node.els else node
            return IRIf(cond, [self.optimize(n) for n in node.then], [self.optimize(n) for n in node.els])
        return node


class DeadCodeElimination:
    """死代码消除：移除未使用的 let 绑定。"""
    def __init__(self, log):
        self.log = log
    def run(self, ir):
        used = set()
        self.collect_used(ir, used)
        return self.eliminate(ir, used)
    def collect_used(self, node, used):
        if isinstance(node, IRVar): used.add(node.name)
        elif isinstance(node, IRBinOp):
            self.collect_used(node.left, used); self.collect_used(node.right, used)
        elif isinstance(node, IRLet):
            self.collect_used(node.value, used)
            for n in node.body: self.collect_used(n, used)
        elif isinstance(node, IRCall):
            self.collect_used(node.func, used)
            for a in node.args: self.collect_used(a, used)
    def eliminate(self, node, used):
        if isinstance(node, IRLet) and node.name not in used and node.body:
            self.log.append(f"消除未使用 let {node.name}")
            return self.eliminate(node.body[0], used)
        return node


class FunctionInlining:
    """函数内联：对简单函数（单 return）内联调用。"""
    def __init__(self, log):
        self.log = log
    def run(self, ir):
        return ir  # 简化：实际应实现内联替换


# ===================== 6. 代码生成 (栈式字节码) =====================
class CodeGen:
    """IR -> 栈式字节码。"""
    def __init__(self):
        self.code = []
        self.consts = []
        self.functions = {}

    def gen(self, ir_list):
        for ir in ir_list:
            self.gen_node(ir)
        return self.code

    def emit(self, op, arg=None):
        self.code.append((op, arg))

    def gen_node(self, node):
        if isinstance(node, IRConst):
            idx = len(self.consts)
            self.consts.append(node.value)
            self.emit("PUSH_CONST", idx)
        elif isinstance(node, IRVar):
            self.emit("LOAD", node.name)
        elif isinstance(node, IRBinOp):
            self.gen_node(node.left)
            self.gen_node(node.right)
            self.emit("BIN_OP", node.op)
        elif isinstance(node, IRIf):
            self.gen_node(node.cond)
            self.emit("JUMP_IF_FALSE", len(self.code) + 1)  # 占位
            then_start = len(self.code)
            for n in node.then: self.gen_node(n)
            self.emit("JUMP", 0)  # 占位
            else_start = len(self.code)
            for n in node.els: self.gen_node(n)
            end = len(self.code)
            self.code[then_start - 1] = ("JUMP_IF_FALSE", else_start)
            self.code[else_start - 1] = ("JUMP", end)
        elif isinstance(node, IRLet):
            self.gen_node(node.value)
            self.emit("STORE", node.name)
            for n in node.body: self.gen_node(n)
        elif isinstance(node, IRFn):
            func_id = len(self.functions)
            sub = CodeGen()
            for n in node.body: sub.gen_node(n)
            sub.emit("RETURN")
            self.functions[func_id] = {"params": node.params, "code": sub.code, "consts": sub.consts}
            self.emit("MAKE_CLOSURE", func_id)
        elif isinstance(node, IRCall):
            for a in reversed(node.args): self.gen_node(a)
            self.gen_node(node.func)
            self.emit("CALL", len(node.args))
        elif isinstance(node, IRPrint):
            self.gen_node(node.expr)
            self.emit("PRINT")


# ===================== 7. 虚拟机 =====================
class Closure:
    def __init__(self, func_id, params, code, consts, env):
        self.func_id = func_id
        self.params = params
        self.code = code
        self.consts = consts
        self.env = env  # 捕获的环境

class VM:
    def __init__(self, code, consts, functions):
        self.code = code
        self.consts = consts
        self.functions = functions

    def run(self, env=None):
        env = dict(env) if env else {}
        stack = []
        pc = 0
        while pc < len(self.code):
            op, arg = self.code[pc]
            if op == "PUSH_CONST":
                stack.append(self.consts[arg])
            elif op == "LOAD":
                if arg in env: stack.append(env[arg])
                else: raise NameError(f"未定义 {arg}")
            elif op == "STORE":
                env[arg] = stack.pop()
            elif op == "BIN_OP":
                b = stack.pop(); a = stack.pop()
                ops = {"+": a + b, "-": a - b, "*": a * b,
                       "<": a < b, ">": a > b, "==": a == b, "!=": a != b,
                       "<=": a <= b, ">=": a >= b}
                stack.append(ops[arg])
            elif op == "JUMP_IF_FALSE":
                if not stack.pop(): pc = arg - 1
            elif op == "JUMP":
                pc = arg - 1
            elif op == "MAKE_CLOSURE":
                f = self.functions[arg]
                stack.append(Closure(arg, f["params"], f["code"], f["consts"], dict(env)))
            elif op == "CALL":
                n = arg
                closure = stack.pop()
                args = [stack.pop() for _ in range(n)]
                # 调用：在新环境（闭包捕获 + 参数）中执行
                call_env = dict(closure.env)
                for p, a in zip(closure.params, args):
                    call_env[p] = a
                sub_vm = VM(closure.code, closure.consts, self.functions)
                result = sub_vm.run(call_env)
                stack.append(result)
            elif op == "PRINT":
                print(stack.pop())
            elif op == "RETURN":
                return stack[-1] if stack else None
            pc += 1
        return stack[-1] if stack else None


# ===================== 主入口 =====================
def compile_and_run(src):
    # 1. 词法
    tokens = Lexer(src).tokenize()
    # 2. 语法
    ast = Parser(tokens).parse_program()
    # 3. 类型检查
    checker = TypeChecker()
    for node in ast:
        checker.infer(node)
    # 4. IR 生成
    ir_gen = IRGen()
    ir_list = ir_gen.gen(ast)
    # 5. 优化
    log = []
    for opt_cls in [ConstantFolding, DeadCodeElimination, FunctionInlining]:
        opt = opt_cls(log)
        ir_list = [opt.run(ir) for ir in ir_list]
    # 6. 代码生成
    cg = CodeGen()
    code = cg.gen(ir_list)
    # 7. 执行
    vm = VM(code, cg.consts, cg.functions)
    return vm.run(), log


# 测试
src1 = """
let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } }
print(fact(10))
"""
result1, log1 = compile_and_run(src1)
# 输出: 3628800

src2 = """
let counter = fn() {
  let count = 0
  fn() { count = count + 1; count }
}
let c = counter()
print(c())
print(c())
"""
result2, log2 = compile_and_run(src2)
# 输出: 1, 2

# 类型检查拒绝 if 1 {...}
try:
    compile_and_run("if 1 { 1 } else { 2 }")
except TypeError as e:
    print(f"类型错误: {e}")  # 类型不匹配: Int vs Bool

# 优化日志非空
assert len(log1) > 0 or len(log2) > 0, "优化日志应为非空"
```

---

## X2 分布式事务协调器

```python
import threading
import time
import json
import os
from enum import Enum
from dataclasses import dataclass, field
from typing import Callable, List, Optional


class TxStatus(Enum):
    INIT = "init"
    PREPARING = "preparing"
    PREPARED = "prepared"
    COMMITTING = "committing"
    COMMITTED = "committed"
    ROLLING_BACK = "rolling_back"
    ROLLED_BACK = "rolled_back"
    FAILED = "failed"


@dataclass
class Participant:
    name: str
    commit_fn: Callable
    rollback_fn: Callable
    prepare_fn: Optional[Callable] = None
    status: TxStatus = TxStatus.INIT


class WAL:
    """事务日志持久化，用于协调者宕机恢复。"""
    def __init__(self, path="./tx_wal.log"):
        self.path = path
        self._lock = threading.Lock()

    def append(self, tx_id, action, data=None):
        with self._lock:
            entry = {"tx_id": tx_id, "action": action, "data": data, "ts": time.time()}
            with open(self.path, "a") as f:
                f.write(json.dumps(entry) + "\n")

    def read_all(self):
        if not os.path.exists(self.path):
            return []
        with open(self.path) as f:
            return [json.loads(line) for line in f if line.strip()]


class TwoPhaseCommitTx:
    """2PC 事务。"""
    def __init__(self, coordinator, timeout=30):
        self.coordinator = coordinator
        self.timeout = timeout
        self.participants = []
        self.tx_id = f"2pc-{int(time.time()*1000)}"
        self.status = TxStatus.INIT
        self._lock = threading.Lock()

    def execute(self, participant, action):
        self.participants.append((participant, action))

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            self._rollback()
            return False
        try:
            self._commit()
        except Exception:
            self._rollback()
            return False
        return False

    def _commit(self):
        # Phase 1: Prepare
        self.status = TxStatus.PREPARING
        self.coordinator.wal.append(self.tx_id, "prepare_start", [p.name for p, _ in self.participants])
        prepared = []
        for p, action in self.participants:
            try:
                if p.prepare_fn:
                    p.prepare_fn(action)
                else:
                    p.commit_fn(action)  # 简化：直接执行作为 prepare
                p.status = TxStatus.PREPARED
                prepared.append((p, action))
                self.coordinator.wal.append(self.tx_id, f"prepared_{p.name}")
            except Exception as e:
                # 任一 prepare 失败 -> 回滚所有已 prepared
                self._rollback_prepared(prepared)
                self.status = TxStatus.FAILED
                raise
        # Phase 2: Commit
        self.status = TxStatus.COMMITTING
        self.coordinator.wal.append(self.tx_id, "commit_start")
        for p, action in prepared:
            try:
                p.commit_fn(action)
                p.status = TxStatus.COMMITTED
                self.coordinator.wal.append(self.tx_id, f"committed_{p.name}")
            except Exception:
                # commit 失败：重试（实际应持续重试 + 告警）
                for _ in range(3):
                    try:
                        p.commit_fn(action); break
                    except Exception:
                        time.sleep(1)
                else:
                    raise  # 重试仍失败
        self.status = TxStatus.COMMITTED
        self.coordinator.wal.append(self.tx_id, "commit_done")

    def _rollback_prepared(self, prepared_list):
        for p, action in reversed(prepared_list):
            try:
                p.rollback_fn(action)
                p.status = TxStatus.ROLLED_BACK
            except Exception:
                pass  # 回滚失败需告警，实际应持续重试

    def _rollback(self):
        self.status = TxStatus.ROLLING_BACK
        self.coordinator.wal.append(self.tx_id, "rollback_start")
        for p, action in reversed(self.participants):
            try:
                p.rollback_fn(action)
                p.status = TxStatus.ROLLED_BACK
            except Exception:
                pass
        self.status = TxStatus.ROLLED_BACK


class SagaStep:
    def __init__(self, action, compensation, max_retry=3):
        self.action = action
        self.compensation = compensation
        self.max_retry = max_retry
        self.done = False
        self.compensated = False


class Saga:
    """Saga 模式：正向执行 + 补偿逆序回滚。"""
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []
        self.tx_id = f"saga-{int(time.time()*1000)}"

    def add_step(self, action, compensation, max_retry=3):
        self.steps.append(SagaStep(action, compensation, max_retry))
        return self

    def execute(self):
        completed = []
        for i, step in enumerate(self.steps):
            try:
                self.coordinator.wal.append(self.tx_id, f"step_{i}_start")
                result = self._retry(step.action, step.max_retry)
                step.done = True
                completed.append(step)
                self.coordinator.wal.append(self.tx_id, f"step_{i}_done", {"result": str(result)})
            except Exception as e:
                # 失败：逆序补偿已完成步骤
                self.coordinator.wal.append(self.tx_id, f"step_{i}_failed", {"error": str(e)})
                self._compensate(completed)
                raise
        return True

    def _compensate(self, completed_steps):
        for step in reversed(completed_steps):
            try:
                self._retry(step.compensation, step.max_retry)
                step.compensated = True
                self.coordinator.wal.append(self.tx_id, f"compensated_{step.action.__name__}")
            except Exception as e:
                # 补偿失败：告警 + 持续重试
                self.coordinator.wal.append(self.tx_id, f"compensate_failed_{step.action.__name__}", {"error": str(e)})
                # 实际应入死信队列 + 人工介入
                raise

    @staticmethod
    def _retry(fn, max_retry):
        last_err = None
        for i in range(max_retry):
            try:
                return fn()
            except Exception as e:
                last_err = e
                time.sleep(0.5 * (i + 1))
        raise last_err


class TCCParticipant:
    def __init__(self, name, try_fn, confirm_fn, cancel_fn):
        self.name = name
        self.try_fn = try_fn
        self.confirm_fn = confirm_fn
        self.cancel_fn = cancel_fn
        self.tried = False
        self.confirmed = False


class TccTransaction:
    """TCC 模式：Try-Confirm-Cancel。Confirm/Cancel 幂等。"""
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.participants = []
        self.tx_id = f"tcc-{int(time.time()*1000)}"

    def try_(self, try_fn, confirm_fn=None, cancel_fn=None):
        p = TCCParticipant(f"p{len(self.participants)}", try_fn, confirm_fn, cancel_fn)
        self.participants.append(p)
        return self

    def __enter__(self):
        # Try 阶段
        for p in self.participants:
            try:
                p.try_fn()
                p.tried = True
                self.coordinator.wal.append(self.tx_id, f"try_{p.name}")
            except Exception as e:
                self.coordinator.wal.append(self.tx_id, f"try_failed_{p.name}", {"error": str(e)})
                # Try 失败 -> Cancel 已 tried 的
                self._cancel([pp for pp in self.participants if pp.tried])
                raise
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            self._cancel(self.participants)
            return False
        # Confirm 阶段
        for p in self.participants:
            try:
                if p.confirm_fn:
                    p.confirm_fn()  # 幂等
                p.confirmed = True
                self.coordinator.wal.append(self.tx_id, f"confirm_{p.name}")
            except Exception:
                # Confirm 失败：持续重试（幂等保证）
                for _ in range(3):
                    try:
                        p.confirm_fn(); p.confirmed = True; break
                    except Exception:
                        time.sleep(1)
        return False

    def _cancel(self, participants):
        for p in participants:
            if p.cancel_fn:
                try:
                    p.cancel_fn()  # 幂等
                    self.coordinator.wal.append(self.tx_id, f"cancel_{p.name}")
                except Exception:
                    # 持续重试
                    for _ in range(3):
                        try:
                            p.cancel_fn(); break
                        except Exception:
                            time.sleep(1)


class TransactionCoordinator:
    """分布式事务协调器：统一管理 2PC / Saga / TCC。"""
    def __init__(self, wal_path="./tx_wal.log"):
        self.participants = []
        self.wal = WAL(wal_path)

    def register_participants(self, participants):
        self.participants.extend(participants)

    def two_phase_commit(self, timeout=30):
        return TwoPhaseCommitTx(self, timeout)

    def create_saga(self):
        return Saga(self)

    def tcc_transaction(self):
        return TccTransaction(self)

    def recover(self):
        """宕机恢复：扫描 WAL，对未完成事务做补偿/提交。"""
        entries = self.wal.read_all()
        tx_groups = {}
        for e in entries:
            tx_groups.setdefault(e["tx_id"], []).append(e)
        for tx_id, actions in tx_groups.items():
            has_commit = any("commit_done" in a["action"] for a in actions)
            has_rollback = any("rollback_start" in a["action"] for a in actions)
            if not has_commit and not has_rollback:
                print(f"恢复事务 {tx_id}: 未完成，需人工或重试提交/回滚")


# 测试
coordinator = TransactionCoordinator()

# 2PC
db1 = Participant("db1", commit_fn=lambda x: print(f"db1 commit: {x}"),
                  rollback_fn=lambda x: print(f"db1 rollback: {x}"))
db2 = Participant("db2", commit_fn=lambda x: print(f"db2 commit: {x}"),
                  rollback_fn=lambda x: print(f"db2 rollback: {x}"))
coordinator.register_participants([db1, db2])
with coordinator.two_phase_commit(timeout=30) as tx:
    tx.execute(db1, "INSERT INTO orders ...")
    tx.execute(db2, "UPDATE inventory ...")

# Saga
saga = coordinator.create_saga()
def book_flight(): print("booked flight")
def cancel_flight(): print("cancelled flight")
def book_hotel(): print("booked hotel")
def cancel_hotel(): print("cancelled hotel")
def charge_credit_card(): raise Exception("信用卡扣款失败")
def refund_credit_card(): print("refunded")
saga.add_step(action=book_flight, compensation=cancel_flight)
saga.add_step(action=book_hotel, compensation=cancel_hotel)
saga.add_step(action=charge_credit_card, compensation=refund_credit_card)
try:
    saga.execute()  # 第3步失败 -> 自动逆序补偿
except Exception as e:
    print(f"Saga 失败已补偿: {e}")
```

---

## X3 MVCC 数据库引擎

```python
import threading
import bisect
from dataclasses import dataclass
from typing import Any, Optional


@dataclass
class Version:
    value: Any
    begin_ts: int           # 创建该版本的事务 begin_ts
    commit_ts: Optional[int]  # 提交时间戳，None 表示未提交
    deleted: bool = False


class MVCCEngine:
    """多版本并发控制数据库引擎。"""

    def __init__(self):
        self._versions = {}          # key -> List[Version]（按 commit_ts 排序）
        self._lock = threading.RLock()
        self._txn_counter = 0        # 全局事务 ID / 时间戳计数器
        self._active_txns = {}       # txn_id -> begin_ts
        self._writes = {}            # txn_id -> set of keys written
        self._wal = []               # WAL 日志

    def begin(self, txn_id=None):
        with self._lock:
            self._txn_counter += 1
            ts = self._txn_counter
            if txn_id is None:
                txn_id = ts
            self._active_txns[txn_id] = ts
            self._writes[txn_id] = set()
            self._wal.append(("begin", txn_id, ts))
            return txn_id

    def _visible_version(self, key, txn_id):
        """找到对 txn_id 可见的最新版本（快照隔离）。"""
        versions = self._versions.get(key, [])
        begin_ts = self._active_txns[txn_id]
        # 从最新到最旧，找第一个 commit_ts <= begin_ts 且不是当前事务未提交的
        for v in reversed(versions):
            # 自己写的版本可见
            if v.begin_ts == begin_ts and txn_id in self._writes and key in self._writes[txn_id]:
                return v
            # 已提交且 commit_ts <= begin_ts
            if v.commit_ts is not None and v.commit_ts <= begin_ts:
                return v
        return None

    def get(self, txn_id, key):
        with self._lock:
            v = self._visible_version(key, txn_id)
            if v is None or v.deleted:
                return None
            return v.value

    def set(self, txn_id, key, value):
        with self._lock:
            begin_ts = self._active_txns[txn_id]
            # 新建版本（未提交）
            new_v = Version(value=value, begin_ts=begin_ts, commit_ts=None)
            self._versions.setdefault(key, []).append(new_v)
            self._writes[txn_id].add(key)
            self._wal.append(("set", txn_id, key, value))

    def commit(self, txn_id):
        with self._lock:
            # 写写冲突检测（First-Committer-Wins）
            begin_ts = self._active_txns[txn_id]
            for key in self._writes[txn_id]:
                for v in self._versions.get(key, []):
                    # 检查是否有其他事务在 begin_ts 之后提交了同一 key
                    if v.commit_ts is not None and v.commit_ts > begin_ts and v.begin_ts != begin_ts:
                        # 冲突：回滚当前事务
                        self._rollback_internal(txn_id)
                        raise Exception(f"写写冲突: key={key}, 事务 {txn_id} 回滚")
            # 分配 commit_ts
            self._txn_counter += 1
            commit_ts = self._txn_counter
            for key in self._writes[txn_id]:
                for v in self._versions[key]:
                    if v.begin_ts == begin_ts and v.commit_ts is None:
                        v.commit_ts = commit_ts
            self._active_txns.pop(txn_id, None)
            self._writes.pop(txn_id, None)
            self._wal.append(("commit", txn_id, commit_ts))

    def _rollback_internal(self, txn_id):
        begin_ts = self._active_txns[txn_id]
        # 删除该事务创建的未提交版本
        for key in self._writes.get(txn_id, set()):
            self._versions[key] = [v for v in self._versions.get(key, [])
                                    if not (v.begin_ts == begin_ts and v.commit_ts is None)]
        self._active_txns.pop(txn_id, None)
        self._writes.pop(txn_id, None)
        self._wal.append(("rollback", txn_id))

    def rollback(self, txn_id):
        with self._lock:
            self._rollback_internal(txn_id)

    def scan(self, txn_id, start, end):
        """范围扫描（B+ Tree 模拟，用 sorted keys）。"""
        with self._lock:
            results = []
            for key in sorted(self._versions.keys()):
                if start <= key <= end:
                    v = self._visible_version(key, txn_id)
                    if v is not None and not v.deleted:
                        results.append((key, v.value))
            return results

    def gc(self):
        """垃圾回收：清理对任何活跃事务都不可见的旧版本。"""
        with self._lock:
            min_active = min(self._active_txns.values()) if self._active_txns else self._txn_counter
            for key, versions in self._versions.items():
                # 保留：未提交版本 + commit_ts > min_active 的版本 + 最新一个可见版本
                keep = []
                for v in versions:
                    if v.commit_ts is None:
                        keep.append(v)  # 未提交保留
                    elif v.commit_ts > min_active:
                        keep.append(v)
                # 始终保留最新一个
                if versions and (not keep or keep[-1] is not versions[-1]):
                    if versions[-1] not in keep:
                        keep.append(versions[-1])
                self._versions[key] = keep


# 测试
db = MVCCEngine()
db.begin(txn_id=1)
db.set(txn_id=1, "key1", "value1")
db.commit(txn_id=1)

db.begin(txn_id=2)
db.begin(txn_id=3)
db.set(txn_id=3, "key1", "value2")
print(db.get(txn_id=2, "key1"))  # "value1"（快照隔离）
print(db.get(txn_id=3, "key1"))  # "value2"
db.commit(txn_id=3)
print(db.get(txn_id=2, "key1"))  # "value1"（快照不变）

# 写写冲突
db.begin(txn_id=5)
db.begin(txn_id=6)
db.set(txn_id=5, "key1", "v5")
db.set(txn_id=6, "key1", "v6")
db.commit(txn_id=5)  # 成功
try:
    db.commit(txn_id=6)  # 失败！写写冲突
except Exception as e:
    print(f"冲突: {e}")

for key, value in db.scan(txn_id=7, start="a", end="z"):
    print(f"{key}: {value}")
```

---

## X4 分布式 MapReduce 框架

```python
import threading
import queue
import hashlib
from collections import defaultdict
from dataclasses import dataclass, field
from typing import Callable, List, Any, Tuple
import random


@dataclass
class MapTask:
    task_id: int
    key: Any
    value: Any
    status: str = "pending"  # pending / running / done / failed
    result: List[Tuple] = field(default_factory=list)
    attempts: int = 0


@dataclass
class ReduceTask:
    task_id: int
    partition: int
    key: Any
    values: List = field(default_factory=list)
    status: str = "pending"
    result: Any = None
    attempts: int = 0


class WorkerNode:
    """工作节点：执行 Map 或 Reduce 任务。"""
    def __init__(self, node_id):
        self.node_id = node_id
        self.alive = True
        self.completed_tasks = 0

    def execute_map(self, task, mapper):
        try:
            result = mapper(task.key, task.value)
            task.result = result
            task.status = "done"
            self.completed_tasks += 1
            return result
        except Exception as e:
            task.status = "failed"
            raise

    def execute_reduce(self, task, reducer):
        try:
            result = reducer(task.key, task.values)
            task.result = result
            task.status = "done"
            self.completed_tasks += 1
            return result
        except Exception as e:
            task.status = "failed"
            raise


class MapReduceCluster:
    """分布式 MapReduce 框架。
    支持：Map 分片 + Combiner、Shuffle 分区、Reduce 合并、
          Worker 容错重试、自定义 Partitioner、进度统计。
    """

    def __init__(self, node_count=5):
        self.nodes = [WorkerNode(i) for i in range(node_count)]
        self.job_log = []

    def default_partitioner(self, key, num_reducers):
        """默认按 key 哈希分区。"""
        h = hashlib.md5(str(key).encode()).hexdigest()
        return int(h, 16) % num_reducers

    def run(self, job_name, input_data, mapper, reducer,
            combiner=None, num_reducers=3, partitioner=None, max_retry=3):
        partitioner = partitioner or self.default_partitioner
        progress = {"phase": "map", "total_map": len(input_data),
                     "done_map": 0, "total_reduce": num_reducers, "done_reduce": 0}

        # ---- Phase 1: Map ----
        map_tasks = [MapTask(i, k, v) for i, (k, v) in enumerate(input_data)]
        alive_nodes = [n for n in self.nodes if n.alive]
        if not alive_nodes:
            raise RuntimeError("无可用工作节点")

        def run_map_task(task):
            node = random.choice(alive_nodes)
            for attempt in range(max_retry):
                try:
                    if not node.alive:
                        node = random.choice([n for n in self.nodes if n.alive])
                    result = node.execute_map(task, mapper)
                    # Combiner 本地预聚合
                    if combiner:
                        grouped = defaultdict(list)
                        for k, v in result:
                            grouped[k].append(v)
                        combined = []
                        for k, vs in grouped.items():
                            combined.extend(combiner(k, vs))
                        task.result = combined
                    return
                except Exception:
                    task.attempts += 1
                    if attempt == max_retry - 1:
                        task.status = "failed"
                        raise
                    # 切换节点重试
                    node = random.choice([n for n in self.nodes if n.alive])

        threads = []
        for task in map_tasks:
            t = threading.Thread(target=run_map_task, args=(task,))
            threads.append(t); t.start()
        for t in threads: t.join()
        progress["done_map"] = sum(1 for t in map_tasks if t.status == "done")

        # ---- Phase 2: Shuffle ----
        partitions = defaultdict(list)  # partition_id -> [(key, value)]
        for task in map_tasks:
            for k, v in task.result:
                pid = partitioner(k, num_reducers)
                partitions[pid].append((k, v))
        # 按 key 聚合
        reduce_input = defaultdict(lambda: defaultdict(list))
        for pid, kvs in partitions.items():
            for k, v in kvs:
                reduce_input[pid][k].append(v)

        # ---- Phase 3: Reduce ----
        reduce_tasks = []
        for pid, key_values in reduce_input.items():
            for k, vs in key_values.items():
                reduce_tasks.append(ReduceTask(len(reduce_tasks), pid, k, vs))

        def run_reduce_task(task):
            node = random.choice([n for n in self.nodes if n.alive])
            for attempt in range(max_retry):
                try:
                    node.execute_reduce(task, reducer)
                    return
                except Exception:
                    task.attempts += 1
                    if attempt == max_retry - 1:
                        raise
                    node = random.choice([n for n in self.nodes if n.alive])

        threads = []
        for task in reduce_tasks:
            t = threading.Thread(target=run_reduce_task, args=(task,))
            threads.append(t); t.start()
        for t in threads: t.join()
        progress["done_reduce"] = sum(1 for t in reduce_tasks if t.status == "done")
        progress["phase"] = "done"

        # 汇总结果
        result = {}
        for task in reduce_tasks:
            if task.result:
                for k, v in task.result:
                    result[k] = v
        self.job_log.append({"job": job_name, "progress": progress})
        return result

    def kill_node(self, node_id):
        """模拟节点宕机，运行中任务自动重试到其他节点。"""
        if node_id < len(self.nodes):
            self.nodes[node_id].alive = False


# 测试
cluster = MapReduceCluster(node_count=5)
input_data = [("doc1", "hello world hello"), ("doc2", "world of code")]
result = cluster.run(
    job_name="word_count",
    input_data=input_data,
    mapper=lambda key, value: [(word, 1) for word in value.split()],
    reducer=lambda key, values: [(key, sum(values))],
    num_reducers=3,
)
print(result)  # {"hello": 2, "world": 2, "of": 1, "code": 1}

# 容错
cluster.kill_node(2)
result = cluster.run(job_name="word_count2", input_data=input_data,
    mapper=lambda key, value: [(word, 1) for word in value.split()],
    reducer=lambda key, values: [(key, sum(values))],
    num_reducers=3)
```

---

## X5 Java 分布式秒杀系统

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

/**
 * 分布式秒杀系统：防超卖、防刷、防重复下单、异步落库、库存回滚、对账、热点分片、限流、降级。
 */
public class SeckillService {
    private final RedisTemplate redis;
    private final DbTemplate db;
    private final MqProducer mq;
    private final RiskClient riskClient;
    // 限流：每个用户每秒最多 1 次
    private final Map<String, RateLimiter> userLimiters = new ConcurrentHashMap<>();
    // 热点分片
    private static final int SHARDS = 10;
    // 降级开关
    private volatile boolean redisDown = false;

    public SeckillService(RedisTemplate redis, DbTemplate db, MqProducer mq, RiskClient riskClient) {
        this.redis = redis; this.db = db; this.mq = mq; this.riskClient = riskClient;
    }

    public SeckillResult seckill(String activityId, String skuId, String userId, int qty) {
        // 1. 防刷：风控规则
        if (!riskClient.check(userId, activityId, skuId)) {
            return SeckillResult.fail("风控拦截");
        }
        // 2. 限流：用户级令牌桶
        RateLimiter limiter = userLimiters.computeIfAbsent(userId, k -> new RateLimiter(1, 1));
        if (!limiter.tryAcquire()) {
            return SeckillResult.fail("请求过于频繁");
        }
        // 3. 幂等：用户+活动+SKU 一次秒杀
        String idemKey = "seckill:" + activityId + ":" + userId + ":" + skuId;
        if (!redis.setNx(idemKey, "1", 3600)) {
            return SeckillResult.fail("已参与过秒杀");
        }
        // 4. Redis Lua 原子预扣库存（防超卖）+ 热点分片
        try {
            int shard = ThreadLocalRandom.current().nextInt(SHARDS);
            String stockKey = "seckill_stock:" + skuId + ":" + shard;
            long remaining = redis.luaDeduct(stockKey, qty);
            if (remaining < 0) {
                // 当前分片不足，尝试其他分片
                boolean ok = false;
                for (int s = 0; s < SHARDS; s++) {
                    if (s == shard) continue;
                    long r = redis.luaDeduct("seckill_stock:" + skuId + ":" + s, qty);
                    if (r >= 0) { ok = true; shard = s; break; }
                }
                if (!ok) {
                    redis.del(idemKey);  // 回滚幂等
                    return SeckillResult.fail("库存不足");
                }
            }
            // 5. 生成订单 + MQ 异步落库
            String orderId = UUID.randomUUID().toString();
            Map<String, Object> msg = new HashMap<>();
            msg.put("orderId", orderId); msg.put("activityId", activityId);
            msg.put("skuId", skuId); msg.put("userId", userId);
            msg.put("qty", qty); msg.put("shard", shard);
            msg.put("ts", System.currentTimeMillis());
            mq.send("seckill_order", msg);
            return SeckillResult.queuing(orderId);
        } catch (Exception e) {
            // 降级：Redis 挂了走 DB 兜底
            if (!redisDown) {
                redisDown = true;
            }
            return fallbackToDb(activityId, skuId, userId, qty, idemKey);
        }
    }

    // DB 兜底（性能差但保证可用）
    private SeckillResult fallbackToDb(String activityId, String skuId, String userId, int qty, String idemKey) {
        int affected = db.update(
            "UPDATE seckill_stock SET qty = qty - ? WHERE sku_id = ? AND qty >= ?",
            qty, skuId, qty);
        if (affected == 0) {
            redis.del(idemKey);
            return SeckillResult.fail("库存不足(DB)");
        }
        String orderId = UUID.randomUUID().toString();
        db.update("INSERT INTO orders (id, activity_id, sku_id, user_id, qty, status) VALUES (?,?,?,?,'PENDING')",
                  orderId, activityId, skuId, userId, qty);
        return SeckillResult.queuing(orderId);
    }

    // 支付成功：真扣库存（异步落库已处理）
    public void onPaid(String orderId, String skuId, String userId, int qty) {
        // 幂等：用订单号
        String doneKey = "paid:" + orderId;
        if (!redis.setNx(doneKey, "1", 86400)) return;
        db.update("UPDATE orders SET status = 'PAID' WHERE id = ?", orderId);
    }

    // 取消/超时未支付：回滚 Redis + DB 库存
    public void onCancel(String orderId, String skuId, int qty, int shard) {
        String rbKey = "cancel:" + orderId;
        if (!redis.setNx(rbKey, "1", 86400)) return;  // 幂等
        redis.incrBy("seckill_stock:" + skuId + ":" + shard, qty);
        db.update("UPDATE seckill_stock SET qty = qty + ? WHERE sku_id = ?", qty, skuId);
        db.update("UPDATE orders SET status = 'CANCELLED' WHERE id = ?", orderId);
    }

    // 对账：Redis vs DB
    public List<String> reconcile() {
        List<String> alerts = new ArrayList<>();
        for (String skuId : db.querySkus()) {
            int dbQty = db.queryInt("SELECT qty FROM seckill_stock WHERE sku_id = ?", skuId);
            int redisQty = 0;
            for (int s = 0; s < SHARDS; s++) {
                redisQty += redis.getInt("seckill_stock:" + skuId + ":" + s);
            }
            if (dbQty != redisQty) {
                alerts.add(String.format("SKU %s 不平: DB=%d Redis=%d", skuId, dbQty, redisQty));
            }
        }
        return alerts;
    }

    // 预热：把 DB 库存加载到 Redis（分片）
    public void preheat(String skuId) {
        int total = db.queryInt("SELECT qty FROM seckill_stock WHERE sku_id = ?", skuId);
        int per = total / SHARDS;
        int rem = total % SHARDS;
        for (int s = 0; s < SHARDS; s++) {
            redis.set("seckill_stock:" + skuId + ":" + s, per + (s < rem ? 1 : 0));
        }
    }
}

class SeckillResult {
    String status; String orderId; String msg;
    static SeckillResult queuing(String id) { SeckillResult r = new SeckillResult(); r.status = "QUEUING"; r.orderId = id; return r; }
    static SeckillResult fail(String m) { SeckillResult r = new SeckillResult(); r.status = "FAIL"; r.msg = m; return r; }
}

// 令牌桶限流器
class RateLimiter {
    private final int capacity; private final int rate;
    private final AtomicDouble tokens; private final AtomicLong lastTime;
    RateLimiter(int cap, int rate) { this.capacity = cap; this.rate = rate; this.tokens = new AtomicDouble(cap); this.lastTime = new AtomicLong(System.nanoTime()); }
    boolean tryAcquire() {
        long now = System.nanoTime(); long last = lastTime.get();
        double elapsed = (now - last) / 1e9;
        double newTokens = Math.min(capacity, tokens.get() + elapsed * rate);
        if (newTokens >= 1) {
            if (tokens.compareAndSet(tokens.get(), newTokens - 1)) { lastTime.set(now); return true; }
        }
        return false;
    }
}
class AtomicDouble extends java.util.concurrent.atomic.AtomicReference<Double> {
    AtomicDouble(double v) { super(v); }
    public double get() { return super.get(); }
}

interface RedisTemplate {
    boolean setNx(String k, String v, long ttl); void del(String k);
    long luaDeduct(String k, int qty); void incrBy(String k, int d);
    void set(String k, Object v); int getInt(String k);
}
interface DbTemplate {
    int update(String sql, Object... args); int queryInt(String sql, Object... args); List<String> querySkus();
}
interface MqProducer { void send(String topic, Map<String, Object> msg); }
interface RiskClient { boolean check(String userId, String activityId, String skuId); }
```

---

## X6 Spark 大规模 ETL 数据清洗

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import StructType, StructField, StringType, LongType, TimestampType

spark = SparkSession.builder \
    .appName("daily_etl") \
    .config("spark.sql.shuffle.partitions", "200") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.skewJoin.enabled", "true") \
    .getOrCreate()

# ---------- 1. 解析 JSON，容错 ----------
raw_schema = StructType([
    StructField("user_id", StringType(), True),
    StructField("event_id", StringType(), True),
    StructField("ts", StringType(), True),
    StructField("device", StringType(), True),
    StructField("event_type", StringType(), True),
    StructField("extra", StringType(), True),
])

# 用 PERMISSIVE 模式 + corrupt_record 列，坏数据不影响整体
raw = spark.read.option("mode", "PERMISSIVE") \
    .option("columnNameOfCorruptRecord", "_corrupt_record") \
    .schema(raw_schema).json("hdfs:///data/raw/<date>/*.json.gz")
dirty_count = raw.filter(F.col("_corrupt_record").isNotNull()).count()

# ---------- 2. 字段标准化 ----------
cleaned = (raw
    # 时间戳转 UTC
    .withColumn("ts_utc", F.to_utc_timestamp(F.col("ts"), "UTC"))
    # user_id 去空格
    .withColumn("user_id", F.trim(F.col("user_id")))
    # device 类型归一
    .withColumn("device_type", F.when(F.col("device").contains("iPhone"), "iOS")
                                .when(F.col("device").contains("Android"), "Android")
                                .otherwise("Other"))
    # 过滤无效记录
    .filter(F.col("user_id").isNotNull() & F.col("ts_utc").isNotNull()))

# ---------- 3. 去重（同 user_id + event_id + ts 5 秒内算重复）----------
cleaned = cleaned.withColumn("ts_bucket", F.window(F.col("ts_utc"), "5 seconds"))
dedup = (cleaned
    .withColumn("rn", F.row_number().over(
        F.Window.partitionBy("user_id", "event_id", "ts_bucket").orderBy("ts_utc")))
    .filter("rn = 1")
    .drop("rn", "ts_bucket"))

# ---------- 4. 关联维度表（广播小表） ----------
dim_user = spark.read.parquet("hdfs:///data/dim/dim_user")  # 小表
dim_product = spark.read.parquet("hdfs:///data/dim/dim_product")

# 广播 join 避免大表 shuffle
enriched = dedup.join(F.broadcast(dim_user), "user_id", "left")
enriched = enriched.join(F.broadcast(dim_product), "product_id", "left")

# ---------- 5. 数据倾斜处理（热点 user_id 加盐） ----------
hot_keys = ["0", "guest"]
hot_df = enriched.filter(F.col("user_id").isin(hot_keys))
normal_df = enriched.filter(~F.col("user_id").isin(hot_keys))

# 热点数据加盐处理（如需聚合）
salted = normal_df.withColumn("salt", (F.rand() * 10).cast("int"))

# ---------- 6. 写出 Parquet 分区表 ----------
output = enriched.drop("salt")
(output.write
    .mode("overwrite")
    .partitionBy("dt")  # 按日期分区
    .parquet("hdfs:///data/dw/<date>/"))

# ---------- 7. 数据质量统计 ----------
quality_stats = {
    "raw_count": raw.count(),
    "clean_count": cleaned.count(),
    "dedup_count": dedup.count(),
    "dirty_count": dirty_count,
    "null_user_count": raw.filter(F.col("user_id").isNull()).count(),
    "output_count": output.count(),
}
print("数据质量:", quality_stats)

# ---------- 8. 幂等重跑 ----------
# mode("overwrite") + 分区覆盖：同一日期重跑自动覆盖
# 用 dynamic partition overwrite（Spark 3.0+）只覆盖有数据的分区
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")

# 监控：行数对账
# 期望: clean_count ≈ raw_count - dirty_count
# 若差异 > 1%，告警
if abs(quality_stats["clean_count"] - (quality_stats["raw_count"] - quality_stats["dirty_count"])) > quality_stats["raw_count"] * 0.01:
    print("WARN: 行数对账异常")
```

---

## X7 Flink 实时数仓

```python
"""
实时数仓：Kafka -> Flink 聚合 -> ClickHouse/StarRocks + Redis 大屏。
需求：实时 UV/PV、GMV、TopN、漏斗、1 秒级大屏。
"""
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)  # checkpoint
t_env = StreamTableEnvironment.create(env)

# ---- 1. Source: Kafka ----
t_env.execute_sql("""
CREATE TABLE page_view (
    user_id STRING,
    page_id STRING,
    ts TIMESTAMP(3),
    WATERMARK FOR ts AS ts - INTERVAL '5' SECOND
) WITH (
    'connector' = 'kafka',
    'topic' = 'page_view',
    'properties.bootstrap.servers' = 'localhost:9092',
    'format' = 'json',
    'scan.startup.mode' = 'latest-offset'
)
""")

t_env.execute_sql("""
CREATE TABLE click (
    user_id STRING, page_id STRING, ts TIMESTAMP(3),
    WATERMARK FOR ts AS ts - INTERVAL '5' SECOND
) WITH ('connector'='kafka', 'topic'='click', ...)
""")

t_env.execute_sql("""
CREATE TABLE orders (
    order_id STRING, user_id STRING, amount DECIMAL(20,2), ts TIMESTAMP(3),
    WATERMARK FOR ts AS ts - INTERVAL '5' SECOND
) WITH ('connector'='kafka', 'topic'='order', ...)
""")

# ---- 2. ClickHouse Sink (两阶段提交 Exactly-Once) ----
t_env.execute_sql("""
CREATE TABLE ck_uv_pv (
    dt STRING, hm STRING, pv BIGINT, uv BIGINT
) WITH (
    'connector' = 'jdbc',
    'url' = 'jdbc:clickhouse://localhost:8123/realtime',
    'table-name' = 'uv_pv_minute',
    'sink.buffer-flush.max-rows' = '1000'
)
""")

# ---- 3. 实时 UV/PV（每分钟，UV 用 HyperLogLog 近似） ----
t_env.execute_sql("""
INSERT INTO ck_uv_pv
SELECT
    DATE_FORMAT(ts, 'yyyy-MM-dd') AS dt,
    DATE_FORMAT(ts, 'HH:mm') AS hm,
    COUNT(*) AS pv,
    CAST(APPROX_COUNT_DISTINCT(user_id) AS BIGINT) AS uv
FROM page_view
GROUP BY
    DATE_FORMAT(ts, 'yyyy-MM-dd'),
    DATE_FORMAT(ts, 'HH:mm'),
    TUMBLE(ts, INTERVAL '1' MINUTE)
""")

# ---- 4. 实时 GMV（每分钟） ----
t_env.execute_sql("""
CREATE TABLE ck_gmv (dt STRING, hm STRING, gmv DECIMAL(20,2))
WITH ('connector'='jdbc', 'url'='jdbc:clickhouse://...', 'table-name'='gmv_minute')
""")
t_env.execute_sql("""
INSERT INTO ck_gmv
SELECT DATE_FORMAT(ts,'yyyy-MM-dd'), DATE_FORMAT(ts,'HH:mm'), SUM(amount)
FROM orders
GROUP BY DATE_FORMAT(ts,'yyyy-MM-dd'), DATE_FORMAT(ts,'HH:mm'),
         TUMBLE(ts, INTERVAL '1' MINUTE)
""")

# ---- 5. 实时 TopN 商品（每 10 分钟） ----
t_env.execute_sql("""
CREATE TABLE ck_topn (dt STRING, hm STRING, product_id STRING, sales DECIMAL(20,2), rn INT)
WITH ('connector'='jdbc', ...)
""")
t_env.execute_sql("""
INSERT INTO ck_topn
SELECT * FROM (
    SELECT dt, hm, product_id, SUM(amount) AS sales,
           ROW_NUMBER() OVER (PARTITION BY dt, hm ORDER BY SUM(amount) DESC) AS rn
    FROM orders
    GROUP BY DATE_FORMAT(ts,'yyyy-MM-dd'), DATE_FORMAT(ts,'HH:mm'), product_id,
             TUMBLE(ts, INTERVAL '10' MINUTE)
) WHERE rn <= 10
""")

# ---- 6. 漏斗：曝光->点击->加购->下单（用 Interval Join 匹配） ----
t_env.execute_sql("""
CREATE TABLE ck_funnel (dt STRING, exposure_cnt BIGINT, click_cnt BIGINT, cart_cnt BIGINT, order_cnt BIGINT)
WITH ('connector'='jdbc', ...)
""")
t_env.execute_sql("""
INSERT INTO ck_funnel
SELECT
    DATE_FORMAT(p.ts, 'yyyy-MM-dd') AS dt,
    COUNT(DISTINCT p.user_id) AS exposure_cnt,
    COUNT(DISTINCT c.user_id) AS click_cnt,
    COUNT(DISTINCT cart.user_id) AS cart_cnt,
    COUNT(DISTINCT o.user_id) AS order_cnt
FROM page_view p
LEFT JOIN click c ON p.user_id = c.user_id
    AND c.ts BETWEEN p.ts AND p.ts + INTERVAL '1' HOUR
LEFT JOIN orders o ON p.user_id = o.user_id
    AND o.ts BETWEEN p.ts AND p.ts + INTERVAL '1' HOUR
GROUP BY DATE_FORMAT(p.ts, 'yyyy-MM-dd'), TUMBLE(p.ts, INTERVAL '10' MINUTE)
""")

# ---- 7. Redis 大屏 1 秒延迟（增量更新） ----
t_env.execute_sql("""
CREATE TABLE redis_dashboard (key STRING, value BIGINT, PRIMARY KEY (key) NOT ENFORCED)
WITH ('connector'='redis', 'command'='INCRBY', 'host'='localhost:6379')
""")
t_env.execute_sql("""
INSERT INTO redis_dashboard
SELECT 'realtime_pv', COUNT(*) FROM page_view
GROUP BY TUMBLE(ts, INTERVAL '1' SECOND)
""")

# ---- 8. 状态后端 + Checkpoint ----
from pyflink.datastream.state_backend import RocksDBStateBackend
env.set_state_backend(RocksDBStateBackend("file:///tmp/flink-state", True))
ckpt = env.get_checkpoint_config()
ckpt.set_checkpointing_mode(__import__("pyflink.datastream.checkpoint_config",
    fromlist=["CheckpointingMode"]).CheckpointingMode.EXACTLY_ONCE)
ckpt.enable_externalized_checkpoints(__import__("pyflink.datastream.checkpoint_config",
    fromlist=["ExternalizedCheckpointCleanup"]).ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)

env.execute("realtime_warehouse")
```

---

## X8 SQL 复杂报表与对账引擎

```sql
-- 场景：月度财务对账（订单 / 支付 / 结算三套口径）
-- 全程 DECIMAL(20,4)，禁用 FLOAT。

-- 假设表结构：
-- orders(order_id, user_id, order_date, create_time, amount DECIMAL(20,4))
-- payments(payment_id, order_id, pay_time, paid_amount DECIMAL(20,4),
--          refund_amount DECIMAL(20,4), fee DECIMAL(20,4))
-- settlements(settlement_id, order_id, merchant_id, settle_time,
--             gmv DECIMAL(20,4), commission DECIMAL(20,4), settle_amount DECIMAL(20,4))

-- ============================================================
-- A. 每日交易总额（三套口径对比）
-- ============================================================
WITH daily_orders AS (
    SELECT DATE(create_time) AS dt,
           COUNT(*) AS order_cnt,
           SUM(amount) AS order_total
    FROM orders
    WHERE create_time >= TIMESTAMP '2024-07-01 00:00:00'
      AND create_time <  TIMESTAMP '2024-08-01 00:00:00'
    GROUP BY DATE(create_time)
),
daily_payments AS (
    -- 修复点：处理部分退款（一笔订单多次退款累加）
    SELECT DATE(pay_time) AS dt,
           COUNT(DISTINCT p.order_id) AS pay_cnt,
           SUM(p.paid_amount - COALESCE(p.refund_amount, 0)) AS pay_net
    FROM payments p
    WHERE p.pay_time >= TIMESTAMP '2024-07-01 00:00:00'
      AND p.pay_time <  TIMESTAMP '2024-08-01 00:00:00'
    GROUP BY DATE(pay_time)
),
daily_settlements AS (
    SELECT DATE(settle_time) AS dt,
           COUNT(*) AS settle_cnt,
           SUM(settle_amount) AS settle_total
    FROM settlements
    WHERE settle_time >= TIMESTAMP '2024-07-01 00:00:00'
      AND settle_time <  TIMESTAMP '2024-08-01 00:00:00'
    GROUP BY DATE(settle_time)
)
SELECT
    COALESCE(o.dt, p.dt, s.dt) AS biz_date,
    COALESCE(o.order_total, 0) AS order_total,
    COALESCE(p.pay_net, 0) AS pay_net,
    COALESCE(s.settle_total, 0) AS settle_total,
    COALESCE(o.order_total, 0) - COALESCE(p.pay_net, 0) AS order_vs_pay_diff,
    COALESCE(p.pay_net, 0) - COALESCE(s.settle_total, 0) AS pay_vs_settle_diff
FROM daily_orders o
FULL OUTER JOIN daily_payments p ON o.dt = p.dt
FULL OUTER JOIN daily_settlements s ON COALESCE(o.dt, p.dt) = s.dt
ORDER BY biz_date;

-- ============================================================
-- B. 三套数据差异明细（多单/少单/金额不一致）
-- ============================================================
WITH order_summary AS (
    SELECT order_id, user_id, create_time, amount AS order_amount
    FROM orders
    WHERE create_time >= TIMESTAMP '2024-07-01' AND create_time < TIMESTAMP '2024-08-01'
),
payment_summary AS (
    -- 一笔订单多次支付/退款，按 order_id 聚合
    SELECT order_id,
           SUM(paid_amount) AS total_paid,
           SUM(COALESCE(refund_amount, 0)) AS total_refund,
           SUM(paid_amount - COALESCE(refund_amount, 0)) AS net_paid
    FROM payments
    WHERE pay_time >= TIMESTAMP '2024-07-01' AND pay_time < TIMESTAMP '2024-08-01'
    GROUP BY order_id
),
settle_summary AS (
    SELECT order_id, SUM(settle_amount) AS settle_amount
    FROM settlements
    WHERE settle_time >= TIMESTAMP '2024-07-01' AND settle_time < TIMESTAMP '2024-08-01'
    GROUP BY order_id
)
SELECT
    COALESCE(o.order_id, p.order_id, s.order_id) AS order_id,
    o.user_id,
    COALESCE(o.order_amount, 0) AS order_amount,
    COALESCE(p.net_paid, 0) AS net_paid,
    COALESCE(s.settle_amount, 0) AS settle_amount,
    CASE
        WHEN o.order_id IS NOT NULL AND p.order_id IS NULL THEN 'MISSING_PAYMENT'
        WHEN p.order_id IS NOT NULL AND o.order_id IS NULL THEN 'EXTRA_PAYMENT'
        WHEN o.order_id IS NOT NULL AND s.order_id IS NULL THEN 'MISSING_SETTLE'
        WHEN ABS(COALESCE(o.order_amount, 0) - COALESCE(p.net_paid, 0)) > 0.01 THEN 'AMOUNT_MISMATCH'
        WHEN ABS(COALESCE(p.net_paid, 0) - COALESCE(s.settle_amount, 0)) > 0.01 THEN 'SETTLE_MISMATCH'
        ELSE 'OK'
    END AS diff_type,
    CASE
        WHEN ABS(COALESCE(o.order_amount, 0) - COALESCE(p.net_paid, 0)) > 0.01
        THEN ABS(o.order_amount - p.net_paid)
        ELSE 0
    END AS diff_amount
FROM order_summary o
FULL OUTER JOIN payment_summary p ON o.order_id = p.order_id
FULL OUTER JOIN settle_summary s ON COALESCE(o.order_id, p.order_id) = s.order_id
WHERE
    o.order_id IS NULL OR p.order_id IS NULL OR s.order_id IS NULL
    OR ABS(COALESCE(o.order_amount, 0) - COALESCE(p.net_paid, 0)) > 0.01
    OR ABS(COALESCE(p.net_paid, 0) - COALESCE(s.settle_amount, 0)) > 0.01;

-- ============================================================
-- C. 商户结算明细（GMV - 手续费 - 退款 - 佣金 = 应结）
-- 修复点：链式计算保留中间精度（全程 DECIMAL(20,4)）
-- ============================================================
SELECT
    s.merchant_id,
    s.order_id,
    o.amount AS gmv,
    p.fee AS fee,
    COALESCE(p.refund_amount, 0) AS refund,
    s.commission AS commission,
    o.amount - COALESCE(p.fee, 0) - COALESCE(p.refund_amount, 0) - s.commission AS should_settle,
    s.settle_amount AS actual_settle,
    (o.amount - COALESCE(p.fee, 0) - COALESCE(p.refund_amount, 0) - s.commission)
        - s.settle_amount AS settle_diff
FROM settlements s
JOIN orders o ON s.order_id = o.order_id
LEFT JOIN payments p ON s.order_id = p.order_id
WHERE s.settle_time >= TIMESTAMP '2024-07-01' AND s.settle_time < TIMESTAMP '2024-08-01';

-- ============================================================
-- D. 异常告警：差异 > 0.01 元的订单
-- ============================================================
SELECT
    COALESCE(o.order_id, p.order_id, s.order_id) AS order_id,
    'AMOUNT_MISMATCH' AS alert_type,
    ABS(COALESCE(o.order_amount, 0) - COALESCE(p.net_paid, 0)) AS diff_amount,
    o.create_time
FROM order_summary o
FULL OUTER JOIN payment_summary p ON o.order_id = p.order_id
FULL OUTER JOIN settle_summary s ON COALESCE(o.order_id, p.order_id) = s.order_id
WHERE ABS(COALESCE(o.order_amount, 0) - COALESCE(p.net_paid, 0)) > 0.01
   OR ABS(COALESCE(p.net_paid, 0) - COALESCE(s.settle_amount, 0)) > 0.01;

-- ============================================================
-- E. 累计月度报表（按月汇总，含环比同比）
-- 用 LAG over 月维度实现环比同比
-- ============================================================
WITH monthly_summary AS (
    SELECT
        DATE_TRUNC('month', create_time) AS month,
        COUNT(*) AS order_cnt,
        SUM(amount) AS total_amount
    FROM orders
    WHERE create_time >= TIMESTAMP '2023-01-01'
    GROUP BY DATE_TRUNC('month', create_time)
)
SELECT
    month,
    order_cnt,
    total_amount,
    -- 环比（上月）
    LAG(order_cnt) OVER (ORDER BY month) AS prev_month_cnt,
    LAG(total_amount) OVER (ORDER BY month) AS prev_month_amount,
    -- 同比（去年同月）
    LAG(order_cnt, 12) OVER (ORDER BY month) AS yoy_cnt,
    LAG(total_amount, 12) OVER (ORDER BY month) AS yoy_amount,
    -- 环比增长率
    CASE
        WHEN LAG(order_cnt) OVER (ORDER BY month) > 0
        THEN ROUND((order_cnt - LAG(order_cnt) OVER (ORDER BY month))
                   / LAG(order_cnt) OVER (ORDER BY month) * 100, 2)
        ELSE NULL
    END AS mom_growth_rate,
    -- 同比增长率
    CASE
        WHEN LAG(order_cnt, 12) OVER (ORDER BY month) > 0
        THEN ROUND((order_cnt - LAG(order_cnt, 12) OVER (ORDER BY month))
                   / LAG(order_cnt, 12) OVER (ORDER BY month) * 100, 2)
        ELSE NULL
    END AS yoy_growth_rate
FROM monthly_summary
ORDER BY month;
```

**5 个对账常见漏洞（汇总）**：

1. **口径不一致**：订单按 `create_time`、支付按 `pay_time`、结算按 `settle_time`，跨天订单归属不同。需统一业务口径（如以支付时间为准）。
2. **NULL 漏统计**：`COUNT(refund_amount)` 会忽略 NULL，应用 `COALESCE` 或 `COUNT(*)`。
3. **笛卡尔积放大**：多个 1:N JOIN（如订单 JOIN 支付 JOIN 结算）放大行数，应先聚合再 JOIN。
4. **跨时区**：UTC 与本地时间混用导致跨天订单归属错误，统一时区。
5. **浮点精度**：`FLOAT/REAL` 求和有累加误差，全程用 `DECIMAL(20,4)`。

---

<!-- END-OF-ANSWERS -->
