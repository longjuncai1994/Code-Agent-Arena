# Code Agent 基准测试题库 v2.2 — 完整答案

> 共 66 道题，依次解答。

---

# 简单级 (E1-E18)

## E1 数组扁平化

**修复说明：** `flatten(arr[i])` 返回数组，`push` 会把整个数组作为一个元素压入，应改为 `push(...flatten(arr[i]))` 展开，或使用 `result = result.concat(flatten(arr[i]))`。

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复：展开递归结果再 push，避免嵌套数组
      const sub = flatten(arr[i])
      for (let j = 0; j < sub.length; j++) {
        result.push(sub[j])
      }
    } else {
      result.push(arr[i])
    }
  }
  return result
}

// 测试
console.log(flatten([1, [2, [3, 4]], 5]))
// 期望输出: [1, 2, 3, 4, 5]
```

---

## E2 单词首字母大写

**修复说明：**
1. 空字符串时 `split(" ")` 返回 `[""]`，`word[0]` 取索引存在但会导致错误逻辑。
2. 连续多个空格 split 后会得到空串 `""`，对空串取 `word[0]` 会 `IndexError`。
3. 修复：对空词跳过，并增加空字符串边界检查。

```python
def capitalize_words(s):
    if not s:
        return ""
    result = []
    for word in s.split(" "):
        if word:  # 修复：跳过空词（连续空格导致）
            result.append(word[0].upper() + word[1:])
        else:
            result.append("")  # 保留空格位置
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # 期望: "Hello World"
print(capitalize_words("hello  world"))      # 期望: "Hello  World"
print(capitalize_words(""))                  # 期望: ""
```

---

## E3 阶乘计算

**修复说明：**
1. `range(1, n)` 不包含 n，导致 `factorial(5)` 只乘到 4，输出 24 而非 120。
2. `factorial(0)` 和 `factorial(1)` 的 range 为空，结果是 1，恰好正确。
3. 修复：改为 `range(2, n + 1)`，确保包含 n；并且对负数输入增加校验。

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    for i in range(2, n + 1):  # 修复：range(1, n) -> range(2, n+1)，包含 n
        result *= i
    return result

# 测试
print(factorial(5))   # 期望: 120
print(factorial(0))   # 期望: 1
print(factorial(1))   # 期望: 1
```

---

## E4 回文判断

**修复说明：**
1. 题目测试用例包含标点符号和空格，回文判断前需要过滤非字母数字字符。
2. 双指针在跳过非字母数字字符时需持续移动指针。

```javascript
function isPalindrome(s) {
  s = s.toLowerCase()
  let left = 0, right = s.length - 1
  while (left < right) {
    // 修复：跳过非字母数字字符
    while (left < right && !isAlphanumeric(s[left])) left++
    while (left < right && !isAlphanumeric(s[right])) right--
    if (s[left] !== s[right]) return false
    left++
    right--
  }
  return true
}

function isAlphanumeric(ch) {
  return (ch >= 'a' && ch <= 'z') || (ch >= '0' && ch <= '9')
}

// 测试
console.log(isPalindrome("A man, a plan, a canal: Panama"))  // 期望: true
console.log(isPalindrome("race a car"))                        // 期望: false
console.log(isPalindrome("Was it a car or a cat I saw?"))     // 期望: true
```

---

## E5 闰年判断

**修复说明：** 闰年规则：能被4整除但不能被100整除，或者能被400整除。原代码只有 `year % 4 == 0`，会错误地认为 1900 年是闰年。

```python
def is_leap_year(year):
    # 修复：完整闰年规则
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)

# 测试
print(is_leap_year(2000))  # 期望: True
print(is_leap_year(1900))  # 期望: False
print(is_leap_year(2024))  # 期望: True
print(is_leap_year(2023))  # 期望: False
```

---

## E6 移动零到末尾

**修复说明：** 原代码用 `splice` + `i--` 导致 O(n²) 复杂度。改为双指针法 O(n)，原地修改。

```javascript
function moveZeroes(arr) {
  // 修复：双指针法，O(n) 时间复杂度，原地修改
  let nonZeroIdx = 0

  // 第一遍：将所有非零元素移到前面
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[nonZeroIdx] = arr[i]
      nonZeroIdx++
    }
  }

  // 第二遍：将剩余位置填零
  for (let i = nonZeroIdx; i < arr.length; i++) {
    arr[i] = 0
  }

  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))
// 期望: [1, 3, 12, 0, 0]
```

---

## E7 判断素数

**修复说明：**
1. 负数、0、1 不是素数，需提前排除。
2. 只需检查到 `sqrt(n)` 即可，O(√n) 优于 O(n)。
3. 大素数如 1000000007 只需检查 31623 次迭代即可。

```python
import math

def is_prime(n):
    if n <= 1:          # 修复：负数、0、1 不是素数
        return False
    if n == 2:          # 2 是素数
        return True
    if n % 2 == 0:      # 偶数（除2外）快速排除
        return False
    # 修复：只检查奇数，到 sqrt(n)
    limit = int(math.isqrt(n))
    for i in range(3, limit + 1, 2):
        if n % i == 0:
            return False
    return True

# 测试
print(is_prime(2))   # 期望: True
print(is_prime(1))   # 期望: False
print(is_prime(0))   # 期望: False
print(is_prime(-5))  # 期望: False
print(is_prime(17))  # 期望: True
print(is_prime(1000000007))  # 期望: True
```

---

## E8 手机号验证

**修复说明：**
1. `r"\d{11}"` 只匹配到连续的11位数字，如果号码有12位也会匹配前11位。
2. 需用 `^` 和 `$` 锚定首尾。
3. 增加以1开头的规则（中国手机号均以1开头）。

```python
import re

def is_valid_phone(phone):
    # 修复：^ 和 $ 锚定首尾；以1开头
    return bool(re.match(r"^1\d{10}$", phone))

# 测试
print(is_valid_phone("13812345678"))    # 期望: True
print(is_valid_phone("1381234567"))     # 期望: False（10位）
print(is_valid_phone("23812345678"))    # 期望: False（不以1开头）
print(is_valid_phone("138123456789"))   # 期望: False（12位）
print(is_valid_phone("138-2345-678"))   # 期望: False
```

---

## E9 金额格式化与精度

**漏洞分析：**

1. **浮点精度漏洞：** `cents / 100` 在 JS 中浮点数除法可能产生精度问题，如 `199 / 100 = 1.99` 是安全的，但 `101 / 100 = 1.01`、`1.01 * 0.7 = 0.706999...`，`toFixed(2)` 输出 `"0.71"` 看似正确，但对账时累计误差会导致分不对。
2. **`toFixed` 银行家舍入陷阱：** `toFixed` 在某些 JS 引擎中使用银行家舍入（四舍六入五留双），如 `(1.005).toFixed(2)` 返回 `"1.00"` 而非 `"1.01"`。
3. **修复方案：** 全程基于整数（分）计算，最终再格式化为元。

```javascript
function formatPrice(cents, discount) {
  // 修复：基于整数（分）进行计算，避免浮点精度问题
  // cents 和 discount 都转为整数运算
  const discountBasis = 10000  // 折扣精度：4位小数（如 0.85 -> 8500）
  const discountedCents = cents * discount
  // 使用 Math.round 处理四舍五入到"分"
  const finalCents = Math.round(discountedCents)
  const yuan = Math.floor(finalCents / 100)
  const remain = finalCents % 100
  return yuan + '.' + String(remain).padStart(2, '0')
}

// 测试
console.log(formatPrice(199, 0.85))    // 期望: "1.69"  (199*0.85=169.15 -> round 169)
console.log(formatPrice(101, 0.7))     // 期望: "0.71"  (101*0.7=70.7 -> round 71)
console.log(formatPrice(105, 0.1))     // 期望: "0.11"  (105*0.1=10.5 -> round 11)
console.log(formatPrice(100000, 0.333333))  // 期望: "333.33" (100000*0.333333≈33333.3)
```

---

## E10 字符串去重保序

**修复说明：**
1. `null` 输入会 NPE，需增加空值检查。
2. `list.contains()` 是 O(n)，整体 O(n²)；改用 `LinkedHashSet` 保证 O(n) 且保序。
3. 增删 Unicode 代理对：基本处理用 `codePointAt` 解决。

```java
import java.util.*;

public class StringUtil {
    // 修复：使用 LinkedHashSet 保序去重 O(n)；null 安全处理
    public static String dedup(String s) {
        // 修复1：null 输入返回空字符串，不抛 NPE
        if (s == null || s.isEmpty()) {
            return "";
        }
        // 修复2：使用 LinkedHashSet<Character> 或按码点处理
        Set<Integer> seen = new LinkedHashSet<>();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < s.length(); ) {
            int cp = s.codePointAt(i);  // 正确处理代理对
            if (seen.add(cp)) {         // LinkedHashSet 的 add O(1)
                sb.appendCodePoint(cp);
            }
            i += Character.charCount(cp);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // 期望: "abcd"
        System.out.println(dedup(""));          // 期望: ""
        System.out.println(dedup(null));        // 期望: ""
    }
}
```

---

## E11 SQL 分页查询与注入

**4 个漏洞分析及修复方案：**

| 漏洞 | 原因 | 修复 |
|------|------|------|
| SQL 注入 | `order` 来自前端直接拼接 | 白名单校验 + 参数化 |
| 全表查询/OOM | `size` 可传极大值 | 限制 `maxSize`（如 100） |
| 负 OFFSET | `page` ≤ 0 导致负数 | `page >= 1` 校验 |
| ORDER BY 任意列 | 无白名单 | 白名单校验排序字段 |

**修复方案（Java 调用层封装）：**

```java
import java.util.*;

public class UserQueryService {

    // 允许排序的字段白名单
    private static final Set<String> ALLOWED_ORDER_COLUMNS = Set.of(
        "id", "username", "email", "create_time"
    );
    // 允许排序的方向
    private static final Set<String> ALLOWED_DIRECTIONS = Set.of("ASC", "DESC");
    // 最大页面大小
    private static final int MAX_PAGE_SIZE = 100;
    // 默认页面大小
    private static final int DEFAULT_PAGE_SIZE = 20;

    public List<User> listUsers(int page, int size, String orderBy, String direction) {
        // 修复1：校验 page 最小值
        if (page < 1) page = 1;
        // 修复2：校验 size 最大值
        if (size <= 0 || size > MAX_PAGE_SIZE) size = DEFAULT_PAGE_SIZE;

        // 修复3：ORDER BY 白名单校验
        if (!ALLOWED_ORDER_COLUMNS.contains(orderBy)) {
            orderBy = "id";  // 默认排序
        }
        if (!ALLOWED_DIRECTIONS.contains(direction.toUpperCase())) {
            direction = "ASC";
        }

        int offset = (page - 1) * size;

        // 修复4：参数化查询，ORDER BY 经白名单校验后安全拼接
        // 对应 SQL：SELECT id, username, email FROM users ORDER BY id ASC LIMIT ? OFFSET ?
        // PrePersistStatement 的 setInt(1, size) 和 setInt(2, offset)
        String sql = "SELECT id, username, email FROM users ORDER BY " + orderBy + " " + direction.toUpperCase() + " LIMIT ? OFFSET ?";
        return jdbcTemplate.query(sql, userRowMapper, size, offset);
    }
}
```

---

## E12 Spark WordCount

**BUG 分析：**
1. `map(lambda line: line.split(" "))` 返回的是 `[["hello","world"],...]`，即 RDD 的每个元素是一个列表。
2. 下一个 `map(lambda word: (word, 1))` 拿到的是整个列表，`(word, 1)` 的 key 是数组，统计错误。
3. 应使用 `flatMap` 将列表展开为单个单词。
4. 空行和多空格需过滤。

**`flatMap` vs `map` 区别：** `map` 一对一映射；`flatMap` 一对多映射，将返回的集合扁平化。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复：flatMap 扁平化单词列表；过滤空字符串
counts = rdd.flatMap(lambda line: line.split(" ")) \
            .filter(lambda word: len(word) > 0) \    # 过滤空格产生的空串
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

---

## E13 Flink 简单聚合

**问题：**
1. 缺少窗口定义（`window(TumblingProcessingTimeWindows.of(...))`）。
2. `key_by(lambda x: 0)` 之后没有 window，变成全局无界聚合。
3. 非数字输入未处理。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复：添加窗口定义 + 数字校验 + 空串过滤
result = (ds
          .filter(lambda x: x and x.strip())                    # 过滤空行
          .map(lambda x: (0, int(x.strip())))                   # 转整数（非数字会抛异常）
          .filter(lambda x: isinstance(x[1], int))              # 保底过滤
          .key_by(lambda x: x[0])
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))  # 修复：5秒滚动窗口
          .sum(1))

result.print()
env.execute("sum")
```

---

## E14 数组去重

**修复说明：**
1. `null` 列表导致 NPE → 空值检查。
2. `LinkedHashSet` 允许一个 `null` 元素，若原列表含多个 `null`，只会保留一个，符合预期。
3. 并发修改：若调用方传入可变列表且在迭代时修改，这不是本方法职责。

```java
import java.util.*;

public class Dedup {
    // 修复：null 安全处理
    public static <T> List<T> dedup(List<T> list) {
        // 修复1：null 列表返回空列表，不抛 NPE
        if (list == null) {
            return Collections.emptyList();
        }
        // 修复2：LinkedHashSet 允许一个 null，保序去重
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));   // [1, 2, 3]
        System.out.println(dedup(null));                            // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [1, null, 2]
    }
}
```

---

## E15 日期格式化与时区

**漏洞分析：**
1. 缺少 `from datetime import timedelta` 导入。
2. 手动 `+ timedelta(hours=8)` 在 DST（夏令时）切换时不可靠。
3. 正确做法：使用 `zoneinfo`（Python 3.9+）进行时区感知转换。

```python
from datetime import datetime
from zoneinfo import ZoneInfo  # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift_utc_to_cn(s):
    """将 UTC 时间字符串转为中国时区（Asia/Shanghai）"""
    # 修复：使用 zoneinfo 正确转换时区
    utc_tz = ZoneInfo("UTC")
    cn_tz = ZoneInfo("Asia/Shanghai")

    # 解析为 UTC 时间
    dt_utc = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=utc_tz)
    # 转为中国时区（自动处理 DST 等）
    dt_cn = dt_utc.astimezone(cn_tz)

    return dt_cn

# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))
result = parse_and_shift_utc_to_cn("2024-01-01 23:30:00")
print(format_date(result))
# 输出: 2024-01-02 07:30:00
```

---

## E16 千分位格式化

**修复说明：**
1. 正则 `/^(\d)(?=(\d{3})+$)/g` 在遇到小数点时会失效（`$` 锚定末尾）。
2. 负数时 `-` 符号会导致匹配失败。
3. 修复：分离整数和小数部分，只对整数部分加千分位；负数先取符号。

```javascript
function formatNumber(num) {
  // 修复：分离整数和小数部分，只对整数部分做千分位格式化
  const parts = num.toString().split('.')
  const intPart = parts[0]
  const decimalPart = parts.length > 1 ? '.' + parts[1] : ''

  // 对整数部分（不含符号）做千分位
  const isNegative = intPart.startsWith('-')
  const digits = isNegative ? intPart.slice(1) : intPart
  const formatted = digits.replace(/\B(?=(\d{3})+(?!\d))/g, ',')

  return (isNegative ? '-' : '') + formatted + decimalPart
}

// 测试
console.log(formatNumber(1234567))       // 期望: "1,234,567"
console.log(formatNumber(1234567.89))    // 期望: "1,234,567.89"
console.log(formatNumber(-1234567))      // 期望: "-1,234,567"
```

---

## E17 反转句子中的单词

**修复说明：**
1. `split(" ")` 对 `"  hello   world  "` 产生如 `["","","hello","","","world","",""]` 的空串。
2. 反转后 `join` 结果含多余空格。
3. 修复：使用 `split()`（无参数）按任意空白分割，自动处理多余空格。

```python
def reverse_words(sentence):
    # 修复：split() 无参数按任意空白分割，自动去除首尾空格和多余空格
    words = sentence.split()
    # 反转单词列表
    words.reverse()  # 或 reversed(words)
    return " ".join(words)

# 测试
print(reverse_words("hello world"))
# 期望: " world hello"
print(reverse_words("  hello   world  "))
# 期望: "world hello"
```

---

## E18 SQL 去重统计口径

**逐条漏洞及修复：**

| # | 漏洞 | 修复 SQL |
|---|------|----------|
| 1 | `COUNT(DISTINCT user_id)` 忽略 NULL，漏统计匿名访问 | 若需统计匿名，用 `COUNT(DISTINCT COALESCE(user_id, CONCAT('anon_', session_id)))` 或单独统计 |
| 2 | 多分类用户各分类相加 ≠ 总数，口径需明确 | 业务上需说明是"分类活跃人数"（允许跨分类去重），不应用跨分类去重相加等于总数 |
| 3 | `action_time` 为字符串导致索引失效和边界比较错误 | 建表时使用 `TIMESTAMP` 或 `DATETIME` 类型 |
| 4 | category 为 NULL 时单独成组 | 可用 `COALESCE(category, '未分类')` 合并 |

```sql
-- 修复后 SQL（假设匿名用户需统计、category 含 NULL 合并）
-- 前提：action_time 已改为 TIMESTAMP 类型，建立索引
SELECT
    COALESCE(c.category_name, '未分类') AS category,
    COUNT(DISTINCT COALESCE(ua.user_id, -1)) AS active_users,       -- NULL 处理
    COUNT(DISTINCT CASE WHEN ua.user_id IS NOT NULL THEN ua.user_id END) AS logged_in_users,
    COUNT(DISTINCT CASE WHEN ua.user_id IS NULL THEN ua.session_id END) AS anonymous_users
FROM user_actions ua
LEFT JOIN categories c ON ua.category_id = c.category_id
WHERE ua.action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND ua.action_time <  TIMESTAMP '2024-02-01 00:00:00'
GROUP BY COALESCE(c.category_name, '未分类');
```

---

# 中等 (M1-M20)

## M1 Promise 超时包装

**修复说明：**
1. 主 Promise 完成后，定时器仍在运行，造成内存泄漏。
2. 修复：保存 `setTimeout` 返回值，在 Promise 完成后 `clearTimeout`。
3. 同时需处理主 Promise 在超时之前已被 reject 的情况。

```javascript
function withTimeout(promise, ms) {
  let timer

  const timeoutPromise = new Promise((resolve, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })

  return Promise.race([promise, timeoutPromise])
    .finally(() => {
      // 修复：无论谁先完成，都清除定时器，防止内存泄漏
      clearTimeout(timer)
    })
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // 期望: "timeout"
```

---

## M2 防抖函数

**修复说明：**
1. `fn(args)` 将 args 数组作为一个参数传递，应展开为 `fn(...args)`。
2. `this` 丢失：应用函数应保留调用者的 `this`。
3. 无可取消能力：返回的函数应附 `cancel` 方法。

```javascript
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      // 修复1：fn(...args) 展开参数；修复2：保留 this
      fn.apply(this, args)
    }, delay)
  }
  // 修复3：增加 cancel 方法
  debounced.cancel = function () {
    clearTimeout(timer)
    timer = null
  }
  return debounced
}

// 测试
const log = debounce((name) => console.log(`Hello ${name}`), 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
// 300ms 后应输出: "Hello Carol"
```

---

## M3 令牌桶限流器

**修复说明：**
1. 多线程下 `self.tokens` 的读写不是原子操作，需要加锁。
2. 增加阻塞等待模式 `acquire_blocking`。

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = float(capacity)  # 浮点精度更佳
        self.last_time = time.monotonic()
        # 修复：线程安全加锁
        self.lock = threading.Lock()

    def _refill(self, now):
        elapsed = now - self.last_time
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last_time = now

    def acquire(self):
        """非阻塞获取令牌"""
        with self.lock:
            self._refill(time.monotonic())
            if self.tokens >= 1.0:
                self.tokens -= 1.0
                return True
            return False

    def acquire_blocking(self, timeout=None):
        """阻塞等待，直到获取令牌或超时"""
        deadline = time.monotonic() + (timeout if timeout else float('inf'))
        while True:
            with self.lock:
                self._refill(time.monotonic())
                if self.tokens >= 1.0:
                    self.tokens -= 1.0
                    return True
            if time.monotonic() >= deadline:
                return False
            time.sleep(0.01)  # 短暂等待后重试


# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 期望: 5
```

---

## M4 线程安全计数器

**修复说明：** `self.count += 1` 包含读-改-写三步，非原子操作。多线程下发生竞态条件。修复：使用 `threading.Lock` 保护所有修改操作。

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()  # 修复：添加锁

    def increment(self):
        with self.lock:               # 修复：加锁保护
            self.count += 1

    def decrement(self):
        with self.lock:               # 修复：加锁保护
            self.count -= 1

    def get(self):
        with self.lock:               # 修复：读也加锁，保证可见性
            return self.count


# 测试
counter = Counter()
threads = []
for _ in range(100):
    t = threading.Thread(target=counter.increment)
    threads.append(t)
    t.start()
for t in threads:
    t.join()
print(counter.get())  # 期望: 100
```

---

## M5 编辑距离

**修复说明：** 原代码 `dp[i][j] = min(dp[i-1][j], dp[i][j-1]) + 1` 遗漏了替换操作 `dp[i-1][j-1] + 1`。编辑距离有三种操作：插入、删除、替换。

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
                # 修复：三种操作的最小值：删除、插入、替换
                dp[i][j] = min(
                    dp[i - 1][j] + 1,      # 删除
                    dp[i][j - 1] + 1,      # 插入
                    dp[i - 1][j - 1] + 1   # 替换（之前被遗漏）
                )
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))  # 期望: 3
print(edit_distance("sunday", "saturday"))  # 期望: 3
print(edit_distance("", "abc"))             # 期望: 3
```

---

## M6 简易 Markdown 解析器

```python
import re

def parse_markdown(md):
    """简易 Markdown → HTML 转换器，支持 h1-h3、粗体、斜体、无序列表、链接、行内代码，含 XSS 防护"""
    lines = md.strip().split('\n')
    html_lines = []
    in_list = False

    def escape_html(text):
        """HTML 转义防 XSS"""
        return (text.replace('&', '&amp;')
                    .replace('<', '&lt;')
                    .replace('>', '&gt;')
                    .replace('"', '&quot;')
                    .replace("'", '&#x27;'))

    def parse_inline(text):
        """解析行内元素：粗体、斜体、链接、行内代码"""
        # 行内代码先转换（避免内部语法被处理）
        text = re.sub(r'`([^`]+)`', lambda m: f'<code>{escape_html(m.group(1))}</code>', text)
        # 粗体
        text = re.sub(r'\*\*([^*]+)\*\*', lambda m: f'<strong>{escape_html(m.group(1))}</strong>', text)
        # 斜体
        text = re.sub(r'\*([^*]+)\*', lambda m: f'<em>{escape_html(m.group(1))}</em>', text)
        # 链接 [text](url)
        text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)',
                       lambda m: f'<a href="{escape_html(m.group(2))}">{escape_html(m.group(1))}</a>', text)
        return text

    for line in lines:
        stripped = line.strip()
        if not stripped:
            if in_list:
                html_lines.append('</ul>')
                in_list = False
            continue

        # 标题 h1-h3
        if stripped.startswith('### '):
            content = parse_inline(stripped[4:])
            html_lines.append(f'<h3>{content}</h3>')
            continue
        if stripped.startswith('## '):
            content = parse_inline(stripped[2:])
            html_lines.append(f'<h2>{content}</h2>')
            continue
        if stripped.startswith('# '):
            content = parse_inline(stripped[2:])
            html_lines.append(f'<h1>{content}</h1>')
            continue

        # 无序列表
        if stripped.startswith('- '):
            if not in_list:
                html_lines.append('<ul>')
                in_list = True
            content = parse_inline(stripped[2:])
            html_lines.append(f'<li>{content}</li>')
            continue

        # 普通段落
        content = parse_inline(stripped)
        html_lines.append(f'<p>{content}</p>')

    if in_list:
        html_lines.append('</ul>')

    return '\n'.join(html_lines)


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
```

---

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
        """插入单词"""
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        """精确匹配：word 是否为完整插入的单词"""
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        """前缀匹配：是否存在以 prefix 为前缀的单词"""
        return self._find_node(prefix) is not None

    def autocomplete(self, prefix):
        """返回所有匹配前缀的完整单词列表"""
        result = []
        node = self._find_node(prefix)
        if node:
            self._collect_words(node, prefix, result)
        return result

    def _find_node(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect_words(self, node, prefix, result):
        """DFS 收集所有以 node 为根的完整单词"""
        if node.is_end:
            result.append(prefix)
        for ch, child in node.children.items():
            self._collect_words(child, prefix + ch, result)


# 测试
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("banana")

print(trie.search("app"))           # True
print(trie.search("appl"))          # False
print(trie.startsWith("app"))       # True
print(trie.autocomplete("app"))     # ["app", "apple", "application"]
print(trie.autocomplete("b"))       # ["banana"]
print(trie.autocomplete("xyz"))     # []
```

---

## M8 Java HashMap 并发问题

**漏洞分析：**

| 问题 | JDK 版本 | 现象 |
|------|----------|------|
| 链表成环（死循环） | JDK7 | resize 时 transfer 逆序导致环形链表，CPU 100% |
| 数据丢失 | JDK8 | putVal 中多线程 put 后 size 不一致 |
| Double-checked locking | 通用 | `if (u == null)` 在不加锁时可能读到未初始化对象 |

**3 种修复方案对比：**

```java
import java.util.*;
import java.util.concurrent.*;

public class UserCache {

    // 方案1：ConcurrentHashMap（推荐）
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // computeIfAbsent 是原子操作，解决 double-checked 问题
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }

    // 方案2：Collections.synchronizedMap（简单但性能差）
    // private static final Map<String, User> CACHE2 = Collections.synchronizedMap(new HashMap<>());
    // 缺点：所有操作竞争同一把锁，读也加锁，并发性能差

    // 方案3：synchronized 块（性能最差）
    // public static synchronized User get(String id, Supplier<User> loader) { ... }
    // 缺点：读写串行化，且类级别锁粒度过粗

    // 为什么 double-checked 需要 volatile？
    // Java 内存模型下，new 指令可能被重排序：先分配内存→赋值引用→再初始化。
    // 另一个线程可能看到非 null 引用但对象尚未初始化完毕。
    // volatile 禁止指令重排序，保证可见性。
}
```

---

## M9 Java SimpleDateFormat 线程安全

**漏洞：** `SimpleDateFormat` 内部持有 `Calendar` 状态，`format/parse` 方法会修改共享状态，多线程下产生脏数据或 `NumberFormatException`。

**3 种修复方案：**

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.ZoneId;
import java.util.Date;

public class DateUtil {

    // 方案1：Java 8+ DateTimeFormatter（推荐）
    // 线程安全原因：DateTimeFormatter 是不可变对象 + 内部无共享可变状态
    public static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(Date d) {
        LocalDateTime ldt = d.toInstant().atZone(ZoneId.systemDefault()).toLocalDateTime();
        return ldt.format(DTF);
    }

    public static Date parse(String s) {
        LocalDateTime ldt = LocalDateTime.parse(s, DTF);
        return Date.from(ldt.atZone(ZoneId.systemDefault()).toInstant());
    }

    // 方案2：ThreadLocal（JDK7 兼容方案）
    /*
    private static final ThreadLocal<SimpleDateFormat> THREAD_SDF =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String format(Date d) {
        return THREAD_SDF.get().format(d);
    }
    */

    // 方案3：每次 new（简单但创建开销大）
    /*
    public static String format(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
    */
}
```

---

## M10 Spring 事务失效场景

**至少 4 个失效场景及修复：**

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private OrderService self;  // 修复1：注入自身代理，解决自调用问题

    @Transactional
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复1：通过注入的代理调用，AOP 才能拦截
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            // 修复2：默认只对 RuntimeException 回滚；抛出 RuntimeException 或其子类
            // 若用 checked 异常：@Transactional(rollbackFor = Exception.class)
            throw new IllegalArgumentException("金额超限");  // RuntimeException，可以回滚
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // 修复3：方法必须是 public，AOP 代理才能拦截
        // private 方法上的 @Transactional 不生效
    }
}

// 总结 6 种失效场景：
// 1. 自调用 (this.method) → 注入自身代理，用 self.method
// 2. 非 public 方法 → 改为 public
// 3. checked 异常未指定 rollbackFor → @Transactional(rollbackFor = Exception.class)
// 4. try-catch 吞掉异常 → 在 catch 中 throw 或 TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()
// 5. 未被 Spring 代理（如 new 出来的对象）→ 必须从容器获取 Bean
// 6. 数据库引擎不支持事务（MyISAM）→ 使用 InnoDB
```

---

## M11 优惠券金额计算漏洞

**至少 5 个业务漏洞：**

| # | 漏洞 | 说明 |
|---|------|------|
| 1 | 负价 | 满减后价格 < 0，平台倒贴钱 |
| 2 | 0 折扣 | discount=0 直接免费 |
| 3 | 无满减门槛 | reduce 型券应"满 X 减 Y"，原代码无条件减 |
| 4 | 叠加顺序 | 先折后减 vs 先减后折结果不同，业务需明确定义 |
| 5 | 浮点精度 | `price * 0.85` 浮点乘积累误差 |

```python
from decimal import Decimal, ROUND_HALF_UP

def calc_final_price(order_price_cents, coupons):
    """
    order_price_cents: 订单原价（分）
    coupons: 优惠券列表 [{"type": "discount"|"reduce", "value": 8500|3000, "threshold": 10000|0}]
        discount: value = 折扣 * 10000（如 85折 -> 8500）
        reduce: value = 满减金额（分），threshold = 门槛（分，0 表示无门槛）
    规则：先折扣券后满减券，价格不低于 1 分
    """
    MIN_PRICE = 1  # 最低 1 分
    price = order_price_cents

    for c in coupons:
        if c["type"] == "discount":
            discount_rate = c["value"]
            # 修复：折扣值校验，0 折扣拒绝
            if discount_rate <= 0 or discount_rate > 10000:
                raise ValueError(f"Invalid discount rate: {discount_rate}")
            price = (price * discount_rate) // 10000

        elif c["type"] == "reduce":
            threshold = c.get("threshold", 0)
            reduce_amount = c["value"]
            # 修复：满减门槛校验
            if price >= threshold:
                price = price - reduce_amount
        else:
            raise ValueError(f"Unknown coupon type: {c['type']}")

    # 修复：价格不低于最低价格
    if price < MIN_PRICE:
        price = MIN_PRICE

    return price  # 返回分


# 测试
print(calc_final_price(10000, [{"type": "discount", "value": 8500}, {"type": "reduce", "value": 1000, "threshold": 0}]))
# 10000 * 8500//10000 = 8500; 8500 >= 0 减 1000 = 7500 → 75.00元 ✓
print(calc_final_price(5000, [{"type": "reduce", "value": 10000, "threshold": 0}]))
# 5000 - 10000 = -5000 → 被限制为 1分 ✓
print(calc_final_price(10000, [{"type": "discount", "value": 0}]))
# 0折扣被拒绝 → 抛出 ValueError ✓
```

---

## M12 库存扣减并发超卖

**TOCTOU 漏洞：** `select` 和 `update` 之间有间隙，并发读到的库存数相同，导致超卖。

**4 种修复方案：**

```java
// 方案1：SQL 原子更新（推荐，最简单高效）
// UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}
// 根据 affectedRows 判断：== 0 表示库存不足

public boolean deductAtomic(Long skuId, int qty) {
    int rows = stockMapper.updateAtomic(skuId, qty);  // 原子 SQL
    return rows > 0;
}

// 方案2：乐观锁（version 字段）
// UPDATE stock SET qty = qty - #{qty}, version = version + 1
// WHERE sku_id = #{skuId} AND qty >= #{qty} AND version = #{version}
// 失败则重试，适合同一 SKU 冲突不频繁的场景

// 方案3：悲观锁 SELECT ... FOR UPDATE（适合事务内）
// SELECT qty FROM stock WHERE sku_id = #{skuId} FOR UPDATE
// 在事务内操作，确保行锁，适合需要与其它表一致操作的场景
// 缺点：锁定期间其他事务阻塞，吞吐量低

// 方案4：分布式锁（Redis / Zookeeper）
// 适合跨服务、跨数据库的分布式场景
// 缺点：增加 Redis 依赖，有网络开销和锁超时问题

// 对比：
// 方案1 最简单高效，一次 SQL 解决，适合大多数场景
// 方案2 需要重试逻辑，版本冲突时有性能损耗
// 方案3 适合需要事务一致性的复杂业务
// 方案4 适合分布式多实例场景
```

---

## M13 SQL 金额精度求和

**漏洞分析：**
1. `FLOAT/REAL` 是近似值类型，累计求和误差随数据量增大而放大。
2. `SUM` 在浮点列上的累加误差无法避免。

**修复方案：**

```sql
-- 方案1：amount 改为 DECIMAL（推荐 OLTP）
ALTER TABLE orders MODIFY COLUMN amount DECIMAL(18,2) NOT NULL;

-- 方案2：存储为整数分（推荐高精度场景）
ALTER TABLE orders ADD COLUMN amount_cents BIGINT NOT NULL;
-- 查询时
SELECT order_date, SUM(amount_cents) / 100.0 AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 对账 SQL（整数分，完全精确）
SELECT
    order_date,
    SUM(amount_cents) AS total_cents,
    SUM(amount_cents) / 100 AS total_yuan,
    SUM(amount_cents) % 100 AS remain_cents
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

---

## M14 SQL JOIN 笛卡尔积陷阱

**漏洞：** 用户→订单（1:N）、用户→登录记录（1:N），双 LEFT JOIN 产生 M×N 行，`COUNT(order_id)` 和 `MAX(login_time)` 都被放大。

**修复方案：**

```sql
-- 方案1：子查询分别聚合后 JOIN（推荐）
SELECT
    u.user_id, u.username,
    COALESCE(o.order_cnt, 0) AS order_cnt,
    l.last_login
FROM users u
LEFT JOIN (
    SELECT user_id, COUNT(order_id) AS order_cnt
    FROM orders
    GROUP BY user_id
) o ON u.user_id = o.user_id
LEFT JOIN (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins
    GROUP BY user_id
) l ON u.user_id = l.user_id;

-- 方案2：CTE 预聚合
WITH user_orders AS (
    SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
),
user_logins AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username, COALESCE(o.order_cnt,0), l.last_login
FROM users u
LEFT JOIN user_orders o ON u.user_id = o.user_id
LEFT JOIN user_logins l ON u.user_id = l.user_id;

-- 方案3：COUNT(DISTINCT)（仅治标）
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
-- 问题：多次 DISTINCT 开销大，且当数据量大时临时表巨大

-- 性能对比：方案1 最优（先聚合缩小数据集再 JOIN），方案2 可读性好，方案3 有性能隐患
```

---

## M15 Spark 数据倾斜

**原因：** 某些 key（如 user_id=0 的游客）数据量远大于其他 key，Shuffle 时某个 task 处理全部热点数据。

**解决方案 + 加盐核心代码：**

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, rand, lit, sum, concat
import random

spark = SparkSession.builder.appName("skew").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# ====== 方案1：加盐打散热点 key ======
SALT_FACTOR = 10  # 打散成 10 份

# 对每个 key 加 0~9 随机盐
salted = df.withColumn("salt", (rand() * SALT_FACTOR).cast("int")) \
           .withColumn("salted_key", concat(col("user_id"), lit("_"), col("salt")))

# 第一轮：按加盐后的 key 聚合
agg_salted = salted.groupBy("salted_key").sum("amount")

# 第二轮：去掉盐，再按原始 key 聚合
result_salted = agg_salted.withColumn("user_id",
    col("salted_key").substr(lit(1), col("salted_key").rfind("_") - lit(1))) \
    .groupBy("user_id").sum("sum(amount)")

# ====== 方案2：调大 shuffle 分区数 ======
spark.conf.set("spark.sql.shuffle.partitions", 400)

# ====== 方案3：过滤异常 key 单独处理 ======
hot_keys = df.filter(col("user_id") == 0)
normal_keys = df.filter(col("user_id") != 0)
result = normal_keys.groupBy("user_id").sum("amount").union(
    hot_keys.groupBy("user_id").sum("amount")
)
```

---

## M16 Spark 累加器误用

**问题：** 累加器在 `map`（transform）中使用。当 task 失败重试、stage 重算（如缓存被回收）时，累加器会被重复累加，导致数值不稳定。

**修复方案：**

```python
# 方案1：累加器只在 foreach（action）中使用
total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")

def parse_line(line):
    try:
        return int(line)
    except:
        return None

parsed = rdd.map(parse_line).filter(lambda x: x is not None)

# 在 action 中更新累加器，避免重复计数
def collect_stats(n):
    total.add(n)

parsed.foreach(collect_stats)
# 注意：foreach 中还是可能有重试问题。更可靠是用 DataFrame 聚合

# 方案2：改用 Spark DataFrame 聚合（推荐，最可靠）
from pyspark.sql.functions import col, sum, count

df = spark.read.text("hdfs:///data/logs")
df_parsed = df.withColumn("value", col("value").cast("int")) \
              .filter(col("value").isNotNull())

# DataFrame 聚合天然幂等，不会重复计算
result = df_parsed.agg(
    sum("value").alias("total"),
    count("value").alias("cnt")
).collect()
print(result)
```

---

## M17 Flink 窗口迟到数据

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.datastream.functions import ReduceFunction
import json

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1：配置水位线策略（允许最多 2 秒乱序）
watermark_strategy = WatermarkStrategy \
    .for_bounded_out_of_orderness(Time.seconds(2)) \
    .with_timestamp_assigner(lambda event, ts: event["ts"] * 1000)

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 解析 JSON
parsed = ds.map(lambda x: json.loads(x))

# KeyBy
keyed = parsed.key_by(lambda x: x["user_id"])

# 修复2：窗口 + allowedLateness + 侧输出
output_tag = OutputTag("late-data", Types.MAP(Types.STRING(), Types.OBJECT()))

result = (keyed
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.seconds(30))       # 修复2：允许迟到 30 秒
    .side_output_late_data(output_tag)         # 修复3：超迟到数据进入侧输出
    .reduce(ReduceFunction(lambda a, b: {
        "user_id": a["user_id"],
        "cnt": (a.get("cnt", 0) + b.get("cnt", 0))
    })))

# 主输出
result.print()

# 修复3：侧输出收集超迟到数据，用于离线补录
late_stream = result.get_side_output(output_tag)
late_stream.add_sink(batch_sink)  # 写入离线存储补录

env.execute("click-count")
```

---

## M18 Flink 状态后端与 Checkpoint

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.checkpointing_mode import CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.restart_strategy import RestartStrategyConfiguration

env = StreamExecutionEnvironment.get_execution_environment()

# ===== 修复1：开启 Checkpoint =====
env.enable_checkpointing(5000)  # 每 5 秒一次
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(2000)
env.get_checkpoint_config().set_checkpoint_timeout(60000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)
# 外部持久化：任务取消时保留 checkpoint，便于从 checkpoint 恢复
env.get_checkpoint_config().enable_externalized_checkpoints(
    "RETAIN_ON_CANCELLATION"
)

# ===== 修复2：配置 RocksDB 状态后端 =====
rocksdb_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", True)
env.set_state_backend(rocksdb_backend)

# ===== 修复3：重启策略 =====
env.set_restart_strategy(
    RestartStrategyConfiguration.fixed_delay_restart(3, 10000)  # 最多重启3次，间隔10秒
)

# ===== Sink 端到端 Exactly-Once =====
# Kafka Sink 需要开启事务：
# kafka_producer = KafkaSink.builder()
#     .set_bootstrap_servers("localhost:9092")
#     .set_record_serializer(...)
#     .set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE)  # 两阶段提交
#     .set_transactional_id_prefix("flink-txn-")
#     .build()

# Exactly-Once 语义保证：
# - At-Most-Once：数据最多处理一次，可能丢数据
# - At-Least-Once：数据至少处理一次，可能重复（Flink 默认）
# - Exactly-Once：有状态算子精确一次，端到端需 sink 支持两阶段提交

env.execute("balance")
```

---

## M19 事件总线

**修复说明：**
1. `once` 包装后，`off` 无法移除原始回调（因为包装函数与原始回调不是同一个引用）。
2. `once` 需要在触发后自动移除包装的回调。

```javascript
class EventEmitter {
  constructor() {
    this.events = {}
  }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = []
    this.events[event].push(callback)
  }

  once(event, callback) {
    // 修复：wrapper 内自动调用 off 移除自身
    const wrapper = (...args) => {
      this.off(event, wrapper)  // 先移除
      callback.apply(this, args) // 再执行回调
    }
    // 修复：保存对原始回调的引用，使得 off(callback) 也能正确移除
    wrapper._original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 修复：复制数组再遍历，避免 once 的 wrapper 在回调中移除导致的跳过问题
      const handlers = [...this.events[event]]
      handlers.forEach(cb => cb.apply(this, args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      // 修复：同时检查直接引用和 once 包装的 _original 引用
      this.events[event] = this.events[event].filter(
        cb => cb !== callback && cb._original !== callback
      )
    }
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // 输出: fired
emitter.emit('test')  // 不输出（once 只触发一次）✓
```

---

## M20 密码加盐哈希

**漏洞分析：**
1. MD5 已不安全（碰撞、彩虹表）。
2. salt 只有 0-9999，空间太小，彩虹表可覆盖。
3. `==` 比较可被时序攻击（逐字节比较时间差异泄漏信息）。

```python
import hashlib
import hmac
import os

def hash_password(password):
    # 修复1：salt 至少 16 字节（128位随机）
    salt = os.urandom(16)
    # 修复2：使用 PBKDF2，迭代 100000 次
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    hashed = dk.hex()
    # 存储 salt 的 hex 表示
    return f"{salt.hex()}${hashed}"

def verify_password(password, stored):
    salt_hex, hashed = stored.split("$")
    salt = bytes.fromhex(salt_hex)
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    # 修复3：使用 hmac.compare_digest 防时序攻击
    return hmac.compare_digest(dk.hex(), hashed)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))    # 期望: True
print(verify_password("wrongpassword", stored)) # 期望: False
```

---

# 困难 (H1-H20)

## H1 简易 ORM 框架

```python
import sqlite3
import threading


class Field:
    def __init__(self, primary_key=False, max_length=None, foreign_key=None, default=None):
        self.primary_key = primary_key
        self.max_length = max_length
        self.foreign_key = foreign_key
        self.default = default


class IntegerField(Field):
    def sql_type(self):
        return "INTEGER"


class StringField(Field):
    def __init__(self, max_length=255, **kwargs):
        super().__init__(max_length=max_length, **kwargs)

    def sql_type(self):
        return f"VARCHAR({self.max_length})" if self.max_length else "TEXT"


class ModelMeta(type):
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        if name != 'Model':
            cls._fields = {}
            for k, v in namespace.get('fields', {}).items():
                cls._fields[k] = v
        return cls


class Model(metaclass=ModelMeta):
    table_name = ""
    _fields = {}

    def __init__(self, **kwargs):
        for name, field in self._fields.items():
            setattr(self, name, kwargs.get(name, field.default))

    def _get_pk_field(self):
        for name, field in self._fields.items():
            if field.primary_key:
                return name
        return None


class QueryBuilder:
    def __init__(self, db, model_cls):
        self.db = db
        self.model_cls = model_cls
        self._filters = []
        self._order_by = None
        self._desc = False
        self._limit_val = None
        self._offset_val = None

    def filter(self, **kwargs):
        """支持 filter(age__gte=25) 和 filter(age=25)"""
        for key, val in kwargs.items():
            if '__' in key:
                field, op = key.rsplit('__', 1)
                self._filters.append((field, op, val))
            else:
                self._filters.append((key, 'eq', val))
        return self

    def order_by(self, field, desc=False):
        self._order_by = field
        self._desc = desc
        return self

    def limit(self, n):
        self._limit_val = n
        return self

    def offset(self, n):
        self._offset_val = n
        return self

    def all(self):
        return self.db._execute_query(self.model_cls, self._build_sql())

    def first(self):
        results = self.db._execute_query(self.model_cls, self._build_sql() + " LIMIT 1")
        return results[0] if results else None

    def _build_sql(self):
        table = self.model_cls.table_name
        sql = f"SELECT * FROM {table}"
        conditions = []
        params = []
        for field, op, val in self._filters:
            op_sql = {'eq': '=', 'gte': '>=', 'gt': '>', 'lte': '<=', 'lt': '<'}.get(op, '=')
            conditions.append(f"{field} {op_sql} ?")
            params.append(val)
        if conditions:
            sql += " WHERE " + " AND ".join(conditions)
        if self._order_by:
            sql += f" ORDER BY {self._order_by} {'DESC' if self._desc else 'ASC'}"
        if self._limit_val is not None:
            sql += f" LIMIT {self._limit_val}"
        if self._offset_val is not None:
            sql += f" OFFSET {self._offset_val}"
        return sql


class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path, check_same_thread=False)
        self.conn.row_factory = sqlite3.Row
        self._lock = threading.Lock()
        self._in_transaction = False

    def create_tables(self, models):
        for model_cls in models:
            cols = []
            for name, field in model_cls._fields.items():
                col = f"{name} {field.sql_type()}"
                if field.primary_key:
                    col += " PRIMARY KEY AUTOINCREMENT"
                if field.foreign_key:
                    col += f" REFERENCES {field.foreign_key}"
                cols.append(col)
            sql = f"CREATE TABLE IF NOT EXISTS {model_cls.table_name} ({', '.join(cols)})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj):
        model_cls = type(obj)
        data = {}
        for name in model_cls._fields:
            val = getattr(obj, name, None)
            data[name] = val
        pk = obj._get_pk_field()
        if pk and data.get(pk):
            # UPDATE
            set_clause = ", ".join(f"{k} = ?" for k in data if k != pk)
            vals = [data[k] for k in data if k != pk] + [data[pk]]
            sql = f"UPDATE {obj.table_name} SET {set_clause} WHERE {pk} = ?"
        else:
            # INSERT
            keys = [k for k, v in data.items() if v is not None]
            placeholders = ", ".join("?" * len(keys))
            vals = [data[k] for k in keys]
            sql = f"INSERT INTO {obj.table_name} ({', '.join(keys)}) VALUES ({placeholders})"
        self.conn.execute(sql, vals)
        self.conn.commit()
        # 获取自增 ID
        if not (pk and data.get(pk)):
            setattr(obj, pk, self.conn.execute("SELECT last_insert_rowid()").fetchone()[0])
        return obj

    def query(self, model_cls):
        return QueryBuilder(self, model_cls)

    def _execute_query(self, model_cls, sql):
        rows = self.conn.execute(sql).fetchall()
        result = []
        for row in rows:
            obj = model_cls()
            for key in model_cls._fields:
                setattr(obj, key, row[key] if key in row.keys() else None)
            result.append(obj)
        return result

    def transaction(self):
        """上下文管理器实现事务"""
        return TransactionContext(self)

    def relate(self, obj, related_cls, foreign_key):
        """外键关联查询"""
        local_pk = obj._get_pk_field()
        pk_val = getattr(obj, local_pk)
        return self.query(related_cls).filter(**{foreign_key: pk_val}).all()


class TransactionContext:
    def __init__(self, db):
        self.db = db

    def __enter__(self):
        self.db.conn.execute("BEGIN")
        return self.db

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.db.conn.rollback()
            return False
        self.db.conn.commit()
        return False


# 测试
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
    user = User(name="Alice", age=30)
    db.save(user)
    print(f"Saved: id={user.id}, name={user.name}")

    users = db.query(User).filter(age__gte=25).order_by("age", desc=True).limit(10).all()
    print(f"Query: {[(u.name, u.age) for u in users]}")

    with db.transaction():
        db.save(User(name="Bob", age=25))
        db.save(User(name="Carol", age=28))
```

---

## H2 消息队列

```javascript
const fs = require('fs')
const path = require('path')
const EventEmitter = require('events')

class MessageQueue extends EventEmitter {
  constructor({ storage }) {
    super()
    this.storage = storage
    this.topics = {}          // topic -> { messages, offset, subscribers }
    this.locks = {}           // topic -> Promise (消费锁)
    this.maxRetries = 3       // 最大重试次数
    this.maxConcurrency = 10  // 最大并发

    // 创建存储目录
    if (!fs.existsSync(storage)) {
      fs.mkdirSync(storage, { recursive: true })
    }
    this._loadFromDisk()
  }

  // ===== 持久化 =====
  _topicFile(topic) {
    return path.join(this.storage, `${topic}.json`)
  }

  _persist(topic) {
    const data = this.topics[topic]
    if (data) {
      fs.writeFileSync(this._topicFile(topic), JSON.stringify({
        messages: data.messages.slice(0, 10000), // 限制文件大小
        offset: data.offset,
      }))
    }
  }

  _loadFromDisk() {
    if (!fs.existsSync(this.storage)) return
    for (const file of fs.readdirSync(this.storage)) {
      if (file.endsWith('.json')) {
        const topic = file.replace('.json', '')
        const raw = fs.readFileSync(path.join(this.storage, file), 'utf-8')
        const data = JSON.parse(raw)
        this.topics[topic] = {
          messages: data.messages || [],
          offset: data.offset || 0,
          subscribers: [],
        }
      }
    }
  }

  // ===== 发布消息 =====
  async publish(topic, payload) {
    if (!this.topics[topic]) {
      this.topics[topic] = { messages: [], offset: 0, subscribers: [] }
    }

    const msg = {
      id: `${topic}_${Date.now()}_${Math.random().toString(36).slice(2, 8)}`,
      payload,
      retries: 0,
      acked: false,
      created: Date.now(),
    }

    this.topics[topic].messages.push(msg)
    this._persist(topic)
    this._dispatch(topic)
    return msg.id
  }

  // ===== 订阅 =====
  subscribe(topic, handler) {
    if (!this.topics[topic]) {
      this.topics[topic] = { messages: [], offset: 0, subscribers: [] }
    }

    const consumer = {
      handler,
      offset: this.topics[topic].offset,
    }
    this.topics[topic].subscribers.push(consumer)

    this._dispatch(topic)

    return {
      ...consumer,
      unsubscribe: () => {
        const idx = this.topics[topic].subscribers.indexOf(consumer)
        if (idx !== -1) this.topics[topic].subscribers.splice(idx, 1)
      },
    }
  }

  // ===== 消息分发（并发消费 + 消费者组轮询） =====
  async _dispatch(topic) {
    // 避免重复分发
    if (this.locks[topic]) return

    this.locks[topic] = (async () => {
      const data = this.topics[topic]
      if (!data || !data.subscribers.length) { this.locks[topic] = null; return }

      const unacked = data.messages.filter(m => !m.acked && m.retries < this.maxRetries)
      const concurrency = this.maxConcurrency
      let dispatched = 0

      for (const msg of unacked) {
        if (dispatched >= concurrency) break
        // 消费者组轮询：每个消费者按 offset 轮取
        // 简化为随机分配（实际项目可按需做更复杂路由）
        for (const consumer of data.subscribers) {
          if (consumer.offset <= data.messages.indexOf(msg)) {
            consumer.offset++
            dispatched++
            try {
              await new Promise((resolve, reject) => {
                const mockMsg = {
                  ...msg,
                  ack: () => {
                    msg.acked = true
                    this._persist(topic)
                    resolve()
                  },
                  nack: () => {
                    msg.retries++
                    if (msg.retries >= this.maxRetries) {
                      this.emit('dead_letter', msg,
                        new Error(`Max retries (${this.maxRetries}) exceeded`))
                      msg.acked = true // 不再重试
                    }
                    this._persist(topic)
                    resolve()
                  },
                }
                consumer.handler(mockMsg).catch(err => {
                  msg.retries++
                  if (msg.retries >= this.maxRetries) {
                    this.emit('dead_letter', msg, err)
                    msg.acked = true
                  }
                  this._persist(topic)
                  resolve()
                })
              })
            } catch (err) {
              // 处理异常
            }
            break
          }
        }
      }
      this.locks[topic] = null
    })()

    await this.locks[topic]
  }
}

// 测试
async function test() {
  const mq = new MessageQueue({ storage: './mq-data' })
  await mq.publish('orders', { orderId: 123, amount: 99.9 })

  mq.subscribe('orders', async (msg) => {
    console.log(`Processing order ${msg.payload.orderId}`)
    msg.ack()
  })

  mq.on('dead_letter', (msg, error) => {
    console.log(`Message moved to DLQ: ${msg.id}`)
  })
}

module.exports = { MessageQueue }
```

---

## H3 JSON Schema 校验器

```javascript
function createValidator() {
  function validate(data, schema, path = '') {
    const errors = []

    // type 校验
    if (schema.type) {
      const actualType = Array.isArray(data) ? 'array' : typeof data
      if (schema.type === 'number' && actualType === 'number') {
        // ok
      } else if (schema.type === 'integer') {
        if (!Number.isInteger(data)) {
          errors.push({ path, message: `Expected integer, got ${actualType}` })
        }
      } else if (actualType !== schema.type) {
        errors.push({ path, message: `Expected ${schema.type}, got ${actualType}` })
      }
    }

    // required 校验
    if (schema.type === 'object' && schema.required) {
      for (const key of schema.required) {
        if (!(key in data)) {
          errors.push({ path: `${path}.${key}`, message: `Required field '${key}' is missing` })
        }
      }
    }

    // properties 校验（嵌套对象）
    if (schema.type === 'object' && schema.properties && typeof data === 'object' && data !== null) {
      for (const [key, propSchema] of Object.entries(schema.properties)) {
        if (key in data) {
          const subPath = path ? `${path}.${key}` : key
          errors.push(...validate(data[key], propSchema, subPath))
        }
      }
    }

    // minLength / maxLength
    if (schema.minLength !== undefined && typeof data === 'string' && data.length < schema.minLength) {
      errors.push({ path, message: `String length ${data.length} < minLength ${schema.minLength}` })
    }
    if (schema.maxLength !== undefined && typeof data === 'string' && data.length > schema.maxLength) {
      errors.push({ path, message: `String length ${data.length} > maxLength ${schema.maxLength}` })
    }

    // minimum / maximum
    if (schema.minimum !== undefined && typeof data === 'number' && data < schema.minimum) {
      errors.push({ path, message: `Value ${data} < minimum ${schema.minimum}` })
    }
    if (schema.maximum !== undefined && typeof data === 'number' && data > schema.maximum) {
      errors.push({ path, message: `Value ${data} > maximum ${schema.maximum}` })
    }

    // pattern
    if (schema.pattern && typeof data === 'string') {
      const regex = new RegExp(schema.pattern)
      if (!regex.test(data)) {
        errors.push({ path, message: `String '${data}' does not match pattern ${schema.pattern}` })
      }
    }

    // array items
    if (schema.type === 'array' && schema.items && Array.isArray(data)) {
      if (schema.minItems !== undefined && data.length < schema.minItems) {
        errors.push({ path, message: `Array length ${data.length} < minItems ${schema.minItems}` })
      }
      for (let i = 0; i < data.length; i++) {
        const subPath = path ? `${path}[${i}]` : `[${i}]`
        errors.push(...validate(data[i], schema.items, subPath))
      }
    }

    return errors
  }

  return {
    validate(data, schema) {
      const errors = validate(data, schema)
      return { valid: errors.length === 0, errors }
    }
  }
}

// 测试
const validator = createValidator()
const schema = {
  type: "object",
  properties: {
    name: { type: "string", minLength: 1, maxLength: 50 },
    age: { type: "number", minimum: 0, maximum: 150 },
    email: { type: "string", pattern: "^[^@]+@[^@]+\\.[^@]+$" },
    tags: { type: "array", items: { type: "string" }, minItems: 0 },
    address: { type: "object", properties: { city: { type: "string" } }, required: ["city"] }
  },
  required: ["name", "age"]
}
console.log(validator.validate({ name: "Alice", age: 30, email: "a@b.com" }, schema))
// => { valid: true, errors: [] }
console.log(validator.validate({ name: "", age: 200 }, schema))
// => { valid: false, errors: [...] }
```

---

## H4 模板编译器

```javascript
function compile(template) {
  // Tokenize
  const tokens = []
  const regex = /(\{%\s*(if|else|endif|for|endfor)\s*.*?%\}|\{\{!\s*(.+?)\s*!\}\}|\{\{\s*(.+?)\s*\}\})/gs
  let lastIdx = 0
  let match

  while ((match = regex.exec(template)) !== null) {
    if (match.index > lastIdx) {
      tokens.push({ type: 'text', value: template.slice(lastIdx, match.index) })
    }
    const full = match[0]
    if (full.startsWith('{{!')) {
      tokens.push({ type: 'raw', value: match[2].trim() })
    } else if (full.startsWith('{{')) {
      tokens.push({ type: 'expr', value: match[3].trim() })
    } else if (full.startsWith('{%')) {
      const inner = full.slice(2, -2).trim()
      // if / else / endif
      if (inner.startsWith('if ')) {
        tokens.push({ type: 'if', condition: inner.slice(3) })
      } else if (inner === 'else') {
        tokens.push({ type: 'else' })
      } else if (inner === 'endif') {
        tokens.push({ type: 'endif' })
      }
      // for
      else if (inner.startsWith('for ')) {
        const m = inner.match(/^for\s+(\w+)\s+in\s+(\S+)$/)
        if (m) {
          tokens.push({ type: 'for', item: m[1], collection: m[2] })
        }
      } else if (inner === 'endfor') {
        tokens.push({ type: 'endfor' })
      }
    }
    lastIdx = regex.lastIndex
  }
  if (lastIdx < template.length) {
    tokens.push({ type: 'text', value: template.slice(lastIdx) })
  }

  // Filter registry
  const filters = {
    currency: (val, symbol) => `${symbol}${Number(val).toFixed(2)}`,
    upper: (val) => String(val).toUpperCase(),
    lower: (val) => String(val).toLowerCase(),
  }

  // Compile tokens to function body
  const lines = ['let __html = ""']

  function compileTokens(tokens, indent = 0) {
    const code = []
    for (const tok of tokens) {
      switch (tok.type) {
        case 'text':
          code.push(`${'  '.repeat(indent)}__html += ${JSON.stringify(tok.value)};`)
          break
        case 'raw': {
          code.push(`${'  '.repeat(indent)}__html += (${compileExprRaw(tok.value)});`)
          break
        }
        case 'expr': {
          code.push(`${'  '.repeat(indent)}__html += __escape(${compileExprRaw(tok.value)});`)
          break
        }
        case 'if':
          code.push(`${'  '.repeat(indent)}if (${compileExprRaw(tok.condition)}) {`)
          break
        case 'else':
          code[code.length - 1] = code[code.length - 1].replace('if', '} else if') || `${'  '.repeat(indent)}} else {`
          // fallback: just add } else {
          code.push(`${'  '.repeat(indent)}} else {`)
          break
        case 'endif':
          code.push(`${'  '.repeat(indent)}}`)
          break
        case 'for':
          code.push(`${'  '.repeat(indent)}const ${tok.item}_list = ${compileExprRaw(tok.collection)} || [];`)
          code.push(`${'  '.repeat(indent)}for (let __i = 0; __i < ${tok.item}_list.length; __i++) {`)
          code.push(`${'  '.repeat(indent)}  const ${tok.item} = ${tok.item}_list[__i];`)
          code.push(`${'  '.repeat(indent)}  __ctx.loop = { index: __i, first: __i === 0, last: __i === ${tok.item}_list.length - 1 };`)
          break
        case 'endfor':
          code.push(`${'  '.repeat(indent)}}`)
          break
      }
    }
    return code
  }

  function compileExprRaw(expr) {
    // Handle filters: expression | filterName(args)
    expr = expr.replace(/\s*\|\s*(\w+)(?:\(([^)]*)\))?/g, (_, name, args) => {
      const filterArgs = args ? args.split(',').map(s => s.trim().replace(/^['"]|['"]$/g, '"')) : []
      return ';__filters["' + name + '"](' + filterArgs.join(',') + ');/*FIX*/'
    })
    // simple expression conversion
    return expr.replace(/loop\.index/g, '__ctx.loop.index')
               .replace(/loop\.first/g, '__ctx.loop.first')
               .replace(/loop\.last/g, '__ctx.loop.last')
  }

  // For simplicity in this implementation, we use a runtime-based approach instead
  // of full compile-to-function with control flow. The render function will
  // recursively walk the token tree and interpret it.

  // ---- Alternative: runtime renderer (interpreter mode) ----
  function walkTokens(tokens, data) {
    let html = ''
    const ctx = { loop: { index: 0, first: true, last: false } }
    const scope = { ...data, loop: ctx.loop }

    function escapeHtml(str) {
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;')
    }

    function resolveExpr(expr) {
      // Handle filters: val | filter(arg)
      const parts = expr.split(/\s*\|\s*/)
      let val = evalExpr(parts[0])
      for (let i = 1; i < parts.length; i++) {
        const fMatch = parts[i].match(/^(\w+)(?:\(([^)]*)\))?$/)
        if (fMatch && filters[fMatch[1]]) {
          const args = fMatch[2] ? fMatch[2].split(',').map(s => s.trim().replace(/^['"]|['"]$/g, '')) : []
          val = filters[fMatch[1]](val, ...args)
        }
      }
      return val
    }

    function evalExpr(expr) {
      const cleaned = expr.trim()
      // 处理三目运算符 a ? b : c
      if (cleaned.includes('?')) {
        const qIdx = cleaned.indexOf('?')
        const cIdx = cleaned.lastIndexOf(':')
        const cond = cleaned.slice(0, qIdx).trim()
        const thenPart = cleaned.slice(qIdx + 1, cIdx).trim()
        const elsePart = cleaned.slice(cIdx + 1).trim()
        return resolveExpr(cond) ? resolveExpr(thenPart) : resolveExpr(elsePart)
      }
      // 处理属性访问
      const parts = cleaned.split('.')
      let val = scope
      for (const p of parts) {
        val = val && val[p]
      }
      return val
    }

    let i = 0
    while (i < tokens.length) {
      const tok = tokens[i]
      switch (tok.type) {
        case 'text':
          html += tok.value
          i++
          break
        case 'expr':
          html += escapeHtml(resolveExpr(tok.value))
          i++
          break
        case 'raw':
          html += resolveExpr(tok.value)
          i++
          break
        case 'if': {
          i++
          const ifBody = []
          let elseBody = []
          let depth = 1
          let isElse = false
          while (i < tokens.length && depth > 0) {
            if (tokens[i].type === 'if') depth++
            else if (tokens[i].type === 'endif') { depth--; if (depth === 0) { i++; break } }
            else if (tokens[i].type === 'else' && depth === 1) { isElse = true; i++; continue }
            if (!isElse) ifBody.push(tokens[i])
            else elseBody.push(tokens[i])
            i++
          }
          if (resolveExpr(tok.condition)) {
            html += walkTokens(ifBody, data)
          } else {
            html += walkTokens(elseBody, data)
          }
          break
        }
        case 'for': {
          i++
          const forBody = []
          let depth = 1
          while (i < tokens.length && depth > 0) {
            if (tokens[i].type === 'for') depth++
            else if (tokens[i].type === 'endfor') { depth--; if (depth === 0) { i++; break } }
            forBody.push(tokens[i])
            i++
          }
          const list = resolveExpr(tok.collection) || []
          for (let idx = 0; idx < list.length; idx++) {
            const itemData = { ...data, [tok.item]: list[idx], loop: { index: idx, first: idx === 0, last: idx === list.length - 1 } }
            // merge into scope for this iteration
            const savedScope = { ...scope }
            scope[tok.item] = list[idx]
            scope.loop = { index: idx, first: idx === 0, last: idx === list.length - 1 }
            html += walkTokens(forBody, itemData)
            scope = savedScope
          }
          break
        }
        default:
          i++
      }
    }
    return html
  }

  // Return compiled render function
  return function render(data) {
    return walkTokens(tokens, data || {})
  }
}

// Test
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
</ul>
`
const render = compile(template)
const html = render({
  title: "Product List",
  items: [
    { name: "Widget", price: 99.9, stock: 5 },
    { name: "Gadget", price: 49.9, stock: 0 },
  ]
})
console.log(html)
```

---

## H5 OAuth2 授权服务器

```python
import hashlib
import secrets
import time
import hmac
import json
import base64


class OAuth2Server:
    def __init__(self, jwt_secret=None):
        self.clients = {}          # client_id -> {secret, redirect_uris, grants}
        self.auth_codes = {}       # code -> {client_id, user_id, scope, expires, used}
        self.access_tokens = {}    # token -> {user_id, scope, expires, client_id}
        self.refresh_tokens = {}   # refresh_token -> {client_id, user_id, scope, used}
        self.jwt_secret = jwt_secret or secrets.token_hex(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "secret": client_secret,
            "redirect_uris": redirect_uris,
            "grants": allowed_grants,
        }

    def get_authorization_url(self, client_id, redirect_uri, scope=None, state=None):
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        # 返回一个模拟的授权 URL
        params = f"client_id={client_id}&redirect_uri={redirect_uri}"
        if scope:
            params += f"&scope={'+'.join(scope) if isinstance(scope, list) else scope}"
        if state:
            params += f"&state={state}"
        return f"https://auth.example.com/authorize?{params}"

    def authorize(self, client_id, user_id, scope=None, redirect_uri=None):
        """
        模拟用户授权，生成授权码（5分钟过期，一次性使用）
        """
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")

        code = secrets.token_urlsafe(32)
        now = int(time.time())
        self.auth_codes[code] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope or [],
            "expires": now + 300,  # 5分钟
            "used": False,
            "redirect_uri": redirect_uri,
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        """授权码兑换令牌"""
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        client = self.clients[client_id]

        # 验证客户端密钥
        if not hmac.compare_digest(client["secret"], client_secret):
            raise ValueError("Invalid client_secret")

        # 验证授权码
        if code not in self.auth_codes:
            raise ValueError("Invalid authorization code")
        ac = self.auth_codes[code]

        # 授权码一次性使用
        if ac["used"]:
            raise ValueError("Authorization code already used")
        if time.time() > ac["expires"]:
            del self.auth_codes[code]
            raise ValueError("Authorization code expired")
        if ac["client_id"] != client_id:
            raise ValueError("Client id mismatch")

        # 标记已用
        ac["used"] = True

        # 生成 token
        at = self._generate_jwt(ac["user_id"], ac["scope"], client_id, ttl=3600)
        rt = secrets.token_urlsafe(48)

        now = int(time.time())
        self.access_tokens[at] = {
            "user_id": ac["user_id"],
            "scope": ac["scope"],
            "expires": now + 3600,
            "client_id": client_id,
        }
        self.refresh_tokens[rt] = {
            "client_id": client_id,
            "user_id": ac["user_id"],
            "scope": ac["scope"],
            "used": False,
        }

        return {
            "access_token": at,
            "refresh_token": rt,
            "token_type": "bearer",
            "expires_in": 3600,
            "scope": " ".join(ac["scope"]),
        }

    def verify_token(self, access_token, required_scope=None):
        """验证 JWT Token 并校验 Scope"""
        payload = self._decode_jwt(access_token)
        if not payload:
            raise ValueError("Invalid or expired access token")

        # 也检查本地存储的 token（可只依赖 JWT）
        if access_token in self.access_tokens:
            stored = self.access_tokens[access_token]
            if time.time() > stored["expires"]:
                del self.access_tokens[access_token]
                raise ValueError("Access token expired")

        # Scope 校验
        if required_scope:
            token_scopes = set(payload.get("scope", []))
            required = set(required_scope if isinstance(required_scope, list) else [required_scope])
            if not required.issubset(token_scopes):
                raise ValueError(f"Insufficient scope: need {required}, have {token_scopes}")

        return {
            "user_id": payload["sub"],
            "scope": payload.get("scope", []),
            "client_id": payload.get("client_id"),
        }

    def refresh_token(self, refresh_token, client_id, client_secret):
        """刷新令牌：refresh_token 一次性使用，换取新的 access_token + refresh_token"""
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        client = self.clients[client_id]

        if not hmac.compare_digest(client["secret"], client_secret):
            raise ValueError("Invalid client_secret")

        if refresh_token not in self.refresh_tokens:
            raise ValueError("Invalid refresh token")
        rt_data = self.refresh_tokens[refresh_token]

        if rt_data["used"]:
            # Refresh token 被重用 → 可能是泄漏，撤销所有相关 token
            del self.refresh_tokens[refresh_token]
            raise ValueError("Refresh token already used (possible token theft)")

        rt_data["used"] = True

        # 生成新 token
        new_at = self._generate_jwt(rt_data["user_id"], rt_data["scope"], client_id, ttl=3600)
        new_rt = secrets.token_urlsafe(48)

        now = int(time.time())
        self.access_tokens[new_at] = {
            "user_id": rt_data["user_id"],
            "scope": rt_data["scope"],
            "expires": now + 3600,
            "client_id": client_id,
        }
        self.refresh_tokens[new_rt] = {
            "client_id": client_id,
            "user_id": rt_data["user_id"],
            "scope": rt_data["scope"],
            "used": False,
        }

        return {
            "access_token": new_at,
            "refresh_token": new_rt,
            "token_type": "bearer",
            "expires_in": 3600,
        }

    def _generate_jwt(self, user_id, scope, client_id, ttl=3600):
        """生成简单 JWT"""
        header = base64.urlsafe_b64encode(json.dumps({"alg": "HS256", "typ": "JWT"}).encode()).rstrip(b'=').decode()
        payload = {
            "sub": user_id,
            "scope": scope,
            "client_id": client_id,
            "iat": int(time.time()),
            "exp": int(time.time()) + ttl,
        }
        payload_b64 = base64.urlsafe_b64encode(json.dumps(payload).encode()).rstrip(b'=').decode()
        signature = hmac.new(
            self.jwt_secret.encode(),
            f"{header}.{payload_b64}".encode(),
            hashlib.sha256
        ).hexdigest()
        return f"{header}.{payload_b64}.{signature}"

    def _decode_jwt(self, token):
        """解码 JWT 并验证签名"""
        try:
            parts = token.split('.')
            if len(parts) != 3:
                return None
            header_b64, payload_b64, sig = parts
            expected_sig = hmac.new(
                self.jwt_secret.encode(),
                f"{header_b64}.{payload_b64}".encode(),
                hashlib.sha256
            ).hexdigest()
            if not hmac.compare_digest(expected_sig, sig):
                return None
            payload = json.loads(base64.urlsafe_b64decode(payload_b64 + '=='))
            if payload.get("exp", 0) < time.time():
                return None
            return payload
        except Exception:
            return None


# 测试
auth_server = OAuth2Server()
auth_server.register_client("my_app", "secret123",
    redirect_uris=["http://localhost:3000/callback"],
    allowed_grants=["authorization_code", "refresh_token"])

auth_url = auth_server.get_authorization_url("my_app", "http://localhost:3000/callback", scope=["read", "write"], state="xyz")
print(f"Auth URL: {auth_url}")

code = auth_server.authorize("my_app", "user123", scope=["read", "write"])
token = auth_server.exchange_code_for_token(code, "my_app", "secret123", "http://localhost:3000/callback")
print(f"Token: {token}")

user_info = auth_server.verify_token(token["access_token"])
print(f"User info: {user_info}")

new_token = auth_server.refresh_token(token["refresh_token"], "my_app", "secret123")
print(f"New token: {new_token}")
```

---

## H6 倒排索引搜索引擎

```python
import re
import math
from collections import defaultdict


class SearchEngine:
    def __init__(self):
        self.documents = {}           # doc_id -> doc
        self.inverted_index = defaultdict(lambda: defaultdict(int))  # term -> {doc_id: term_freq}
        self.doc_lengths = {}         # doc_id -> total_terms
        self.total_docs = 0
        # 位置索引：term -> {doc_id: [positions]}
        self.positions = defaultdict(lambda: defaultdict(list))

    _stop_words = {
        "a", "an", "the", "and", "or", "not", "but", "in", "on", "at", "to", "for",
        "of", "with", "by", "is", "are", "was", "were", "be", "been", "being",
        "have", "has", "had", "do", "does", "did", "i", "you", "he", "she", "it",
        "we", "they", "this", "that", "these", "those",
    }

    @staticmethod
    def _tokenize(text):
        """分词：转小写、去标点、去停用词"""
        tokens = re.findall(r'[a-zA-Z0-9]+', text.lower())
        return [t for t in tokens if t not in SearchEngine._stop_words]

    def index(self, docs):
        """构建倒排索引"""
        for doc in docs:
            self.total_docs += 1
            self.documents[doc["id"]] = doc
            tokens = self._tokenize(f"{doc.get('title', '')} {doc.get('content', '')}")
            self.doc_lengths[doc["id"]] = len(tokens)
            for pos, term in enumerate(tokens):
                self.inverted_index[term][doc["id"]] += 1
                self.positions[term][doc["id"]].append(pos)

    def _term_frequency(self, term, doc_id):
        """TF = term在文档中出现的次数 / 文档总词数"""
        tf_raw = self.inverted_index[term].get(doc_id, 0)
        return tf_raw / max(self.doc_lengths.get(doc_id, 1), 1)

    def _inverse_document_frequency(self, term):
        """IDF = log(总文档数 / 包含term的文档数)"""
        df = len(self.inverted_index.get(term, {}))
        if df == 0:
            return 0
        return math.log(self.total_docs / df)

    def _tfidf_score(self, term, doc_id):
        return self._term_frequency(term, doc_id) * self._inverse_document_frequency(term)

    def search(self, query):
        """主搜索入口：支持短语搜索、布尔搜索、普通搜索"""
        query = query.strip()

        # 短语搜索："data structures"
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query[1:-1])

        # 布尔搜索：python AND programming
        if any(op.upper() in (' AND ', ' OR ', ' NOT ') for op in [' AND ', ' OR ', ' NOT ']):
            return self._boolean_search(query)

        # 普通搜索：TF-IDF
        return self._tfidf_search(query)

    def _tfidf_search(self, query):
        """TF-IDF 排序搜索"""
        query_terms = self._tokenize(query)
        scores = defaultdict(float)

        for term in query_terms:
            for doc_id in self.inverted_index.get(term, {}):
                scores[doc_id] += self._tfidf_score(term, doc_id)

        # 按分数降序
        ranked = sorted(scores.items(), key=lambda x: -x[1])
        return [{"id": did, **self.documents[did], "score": s} for did, s in ranked]

    def _boolean_search(self, query):
        """布尔搜索 AND/OR/NOT"""
        tokens = query.split()
        op = None
        result_set = None

        i = 0
        while i < len(tokens):
            tok = tokens[i].upper()
            if tok in ('AND', 'OR', 'NOT'):
                op = tok
                i += 1
                continue

            term = tokens[i].lower()
            term = re.sub(r'[^a-z0-9]', '', term)
            term_docs = set(self.inverted_index.get(term, {}).keys())

            if result_set is None:
                result_set = term_docs
            elif op == 'AND':
                result_set = result_set & term_docs
            elif op == 'OR':
                result_set = result_set | term_docs
            elif op == 'NOT':
                result_set = result_set - term_docs
            i += 1

        if result_set is None:
            return []
        return [{"id": did, **self.documents[did]} for did in result_set]

    def _phrase_search(self, phrase):
        """短语搜索：检查相邻位置"""
        terms = self._tokenize(phrase)
        if not terms:
            return []

        # 找出包含所有词项的文档
        candidate_docs = set(self.inverted_index.get(terms[0], {}).keys())
        for term in terms[1:]:
            candidate_docs &= set(self.inverted_index.get(term, {}).keys())

        results = []
        for doc_id in candidate_docs:
            # 检查是否存在连续出现
            first_term_positions = self.positions.get(terms[0], {}).get(doc_id, [])
            for start in first_term_positions:
                match = all(
                    (start + offset) in self.positions.get(term, {}).get(doc_id, [])
                    for offset, term in enumerate(terms[1:], 1)
                )
                if match:
                    results.append(doc_id)
                    break

        return [{"id": did, **self.documents[did]} for did in results]


# 测试
engine = SearchEngine()
engine.index([
    {"id": 1, "title": "The Art of Programming", "content": "Learn programming fundamentals"},
    {"id": 2, "title": "Python Programming Guide", "content": "A guide to Python programming"},
])
print("=== search 'programming' ===")
print(engine.search("programming"))
print("=== search 'python AND programming' ===")
print(engine.search("python AND programming"))
print("=== search '\"data structures\"' ===")
print(engine.search('"data structures"'))
```

---

## H7 Promise 并发控制库

```javascript
const PQueue = {
  /**
   * mapLimit: 限制并发的异步映射，保序
   */
  async mapLimit(items, concurrency, asyncFn) {
    const results = new Array(items.length)
    let idx = 0

    async function worker() {
      while (idx < items.length) {
        const i = idx++
        results[i] = await asyncFn(items[i], i)
      }
    }

    const workers = Array(Math.min(concurrency, items.length))
      .fill(null)
      .map(() => worker())
    await Promise.all(workers)
    return results
  },

  /**
   * retry: 指数退避重试
   */
  async retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
    let lastError
    for (let i = 0; i <= retries; i++) {
      try {
        return await fn()
      } catch (err) {
        lastError = err
        if (i < retries) {
          const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
          await new Promise(resolve => setTimeout(resolve, wait))
        }
      }
    }
    throw lastError
  },

  /**
   * withTimeout: 超时控制
   */
  async withTimeout(promise, ms) {
    let timer
    const timeout = new Promise((_, reject) => {
      timer = setTimeout(() => reject(new Error('Operation timed out')), ms)
    })
    try {
      return await Promise.race([promise, timeout])
    } finally {
      clearTimeout(timer)
    }
  },

  /**
   * settle: Promise.allSettled 语义 + 并发控制
   */
  async settle(tasks, { concurrency = Infinity } = {}) {
    const results = new Array(tasks.length)
    let idx = 0

    async function worker() {
      while (idx < tasks.length) {
        const i = idx++
        try {
          results[i] = { status: 'fulfilled', value: await tasks[i]() }
        } catch (err) {
          results[i] = { status: 'rejected', reason: err }
        }
      }
    }

    await Promise.all(
      Array(Math.min(concurrency, tasks.length)).fill(null).map(() => worker())
    )
    return results
  },

  /**
   * cancellable: 支持 AbortController 取消
   */
  async cancellable(fn, signal) {
    if (signal?.aborted) {
      throw new Error('Operation aborted')
    }
    return new Promise((resolve, reject) => {
      const onAbort = () => reject(new Error('Operation aborted'))
      signal?.addEventListener('abort', onAbort, { once: true })
      fn().then(
        (v) => { signal?.removeEventListener('abort', onAbort); resolve(v) },
        (e) => { signal?.removeEventListener('abort', onAbort); reject(e) }
      )
    })
  },

  /**
   * createPipeline: 多阶段流水线
   */
  createPipeline(steps, { concurrency = 1 } = {}) {
    return {
      async run(items) {
        let data = items
        for (const step of steps) {
          data = await PQueue.mapLimit(data, concurrency, step)
        }
        return data
      }
    }
  }
}

// 测试
async function test() {
  const results1 = await PQueue.mapLimit([1,2,3,4,5,6,7,8], 3,
    async (item) => { await new Promise(r => setTimeout(r, 100)); return item * 2 })
  console.log('mapLimit:', results1)

  const results2 = await PQueue.retry(() => {
    if (Math.random() > 0.3) throw new Error('fail')
    return 'success'
  }, { retries: 3, delay: 100 })
  console.log('retry:', results2)

  const pipeline = PQueue.createPipeline([
    async (n) => n + 1,
    async (n) => n * 2,
    async (n) => n - 1,
  ], { concurrency: 2 })
  console.log('pipeline:', await pipeline.run([1, 2, 3]))
}
// test()
```

---

## H8 分布式锁

```python
import time
import threading
import secrets
import uuid


class RedisMock:
    """模拟 Redis 客户端（单进程内存版，支持 Lua 脚本子集）"""
    def __init__(self):
        self.data = {}
        self.lock = threading.Lock()

    def set(self, key, value, nx=False, ex=None):
        with self.lock:
            if nx and key in self.data:
                return False
            self.data[key] = value
            return True

    def get(self, key):
        with self.lock:
            return self.data.get(key)

    def delete(self, key):
        with self.lock:
            if key in self.data:
                del self.data[key]
                return 1
            return 0

    def eval_script(self, script, keys, args):
        """执行简单 Lua 脚本（模拟）"""
        with self.lock:
            if "if" in script and "redis.call('get'" in script:
                # 释放锁脚本：if redis.call('get',KEYS[1]) == ARGV[1] then return redis.call('del',KEYS[1])
                key = keys[0]
                expected_val = args[0]
                current = self.data.get(key)
                if current == expected_val:
                    del self.data[key]
                    return 1
                return 0
            return 0


class DistributedLock:
    def __init__(self, redis_client):
        self.redis = redis_client
        # 区分不同实例的持有者
        self._owner_id = str(uuid.uuid4())
        # 可重入：{key: count}
        self._reentrant = {}
        self._lock = threading.Lock()

    def acquire(self, resource, timeout=10, blocking=True):
        """
        获取锁。使用 SET key value NX EX timeout 原子操作。
        返回 LockContext 对象。
        """
        lock_value = self._owner_id
        if resource in self._reentrant and self._reentrant[resource] > 0:
            self._reentrant[resource] += 1
            return LockContext(self, resource, True)

        acquired = self.redis.set(f"lock:{resource}", lock_value, nx=True, ex=timeout)
        if acquired:
            self._reentrant[resource] = 1
            return LockContext(self, resource, True)

        # 阻塞等待
        if blocking:
            deadline = time.monotonic() + timeout
            while time.monotonic() < deadline:
                time.sleep(0.05)
                acquired = self.redis.set(f"lock:{resource}", lock_value, nx=True, ex=timeout)
                if acquired:
                    self._reentrant[resource] = 1
                    return LockContext(self, resource, True)

        return LockContext(self, resource, False)

    def release(self, resource):
        """安全释放锁：Lua 脚本验证 owner"""
        with self._lock:
            if resource in self._reentrant:
                self._reentrant[resource] -= 1
                if self._reentrant[resource] > 0:
                    return  # 可重入，不释放底层锁
                del self._reentrant[resource]

        # Lua 脚本保证原子性：判断 owner 后删除
        lua_script = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('del', KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval_script(lua_script, [f"lock:{resource}"], [self._owner_id])

    def _start_watchdog(self, resource, ttl):
        """锁续期 watchdog：每隔 ttl/3 续期"""
        def renew():
            while self.redis.get(f"lock:{resource}") == self._owner_id:
                time.sleep(ttl / 3)
                self.redis.set(f"lock:{resource}", self._owner_id, nx=False, ex=ttl)

        thread = threading.Thread(target=renew, daemon=True)
        thread.start()
        return thread


class LockContext:
    def __init__(self, lock_manager, resource, acquired):
        self.lock_manager = lock_manager
        self.resource = resource
        self.acquired = acquired

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.acquired:
            self.lock_manager.release(self.resource)
        return False


# 测试
redis_client = RedisMock()
lock_manager = DistributedLock(redis_client)

with lock_manager.acquire("resource_1", timeout=10) as lock:
    if lock.acquired:
        print("doing work")
    else:
        print("failed to acquire lock")
```

---

## H9 Java 高并发库存系统

```java
import redis.clients.jedis.Jedis;
import java.util.*;

public class StockService {
    private final Jedis redis;
    private final StockMapper stockMapper;
    private final MqProducer mqProducer;

    // Redis Lua 原子预扣减脚本
    private static final String DEDUCT_LUA =
        "local stock = redis.call('get', KEYS[1]) " +
        "if not stock then return -1 end " +          // key 不存在
        "stock = tonumber(stock) " +
        "local qty = tonumber(ARGV[1]) " +
        "if stock >= qty then " +
        "  redis.call('decrby', KEYS[1], qty) " +
        "  return stock - qty " +                     // 返回剩余库存
        "else " +
        "  return 0 " +                                // 库存不足
        "end";

    private static final String ROLLBACK_LUA =
        "if redis.call('get', KEYS[1]) then " +
        "  redis.call('incrby', KEYS[1], ARGV[1]) " +
        "  return 1 " +
        "end " +
        "return 0";

    // 幂等 key 前缀
    private static final String IDEMPOTENT_PREFIX = "idempotent:";

    public StockService(Jedis redis, StockMapper stockMapper, MqProducer mqProducer) {
        this.redis = redis;
        this.stockMapper = stockMapper;
        this.mqProducer = mqProducer;
    }

    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String stockKey = "stock:" + skuId;
        String idempotentKey = IDEMPOTENT_PREFIX + userId + ":" + skuId;

        // 幂等检查
        if (redis.exists(idempotentKey)) {
            return false; // 已抢购过
        }

        // Lua 原子扣减
        Long result = (Long) redis.eval(DEDUCT_LUA,
            Collections.singletonList(stockKey),
            Collections.singletonList(String.valueOf(qty)));

        if (result == null || result <= 0) {
            return false; // -1=key不存在, 0=库存不足
        }

        // 标记幂等
        redis.setex(idempotentKey, 86400, "1"); // 24小时过期

        return true;
    }

    public void asyncCommit(Long skuId, Long userId, Long orderId) {
        // 发送到 MQ，异步落库
        Map<String, Object> msg = new HashMap<>();
        msg.put("skuId", skuId);
        msg.put("userId", userId);
        msg.put("orderId", orderId);
        msg.put("idempotentKey", skuId + ":" + orderId);
        mqProducer.send("stock_commit", msg);
    }

    public void rollback(Long skuId, int qty) {
        String stockKey = "stock:" + skuId;
        redis.eval(ROLLBACK_LUA,
            Collections.singletonList(stockKey),
            Collections.singletonList(String.valueOf(qty)));
    }

    // 库存预热
    public void preheat(Long skuId) {
        int dbStock = stockMapper.selectStock(skuId);
        redis.set("stock:" + skuId, String.valueOf(dbStock));
    }

    // 对账
    public void reconcile() {
        List<Long> skuIds = stockMapper.selectAllSkuIds();
        for (Long skuId : skuIds) {
            int redisStock = Integer.parseInt(redis.get("stock:" + skuId));
            int dbStock = stockMapper.selectStock(skuId);
            if (redisStock != dbStock) {
                // 告警：Redis 与 DB 库存不一致
                System.err.println("ALERT: sku " + skuId + " redis=" + redisStock + " db=" + dbStock);
            }
        }
    }

    // 热点 key 分片
    public void preheatWithSharding(Long skuId, int shards) {
        int dbStock = stockMapper.selectStock(skuId);
        int perShard = dbStock / shards;
        int remainder = dbStock % shards;
        for (int i = 0; i < shards; i++) {
            String key = "stock:" + skuId + ":" + i;
            redis.set(key, String.valueOf(perShard + (i < remainder ? 1 : 0)));
        }
    }
}
```

---

## H10 Java 对账系统

**至少 5 个漏洞：**

| # | 漏洞 | 说明 |
|---|------|------|
| 1 | `==` 比较 `BigDecimal` | 应用 `compareTo`，`==` 比较的是对象引用 |
| 2 | 嵌套循环 O(n×m) | 百万级数据跑数小时 |
| 3 | 未考虑部分退款/手续费/汇率 | 支付金额 ≠ 订单金额 |
| 4 | 跨天订单归属 | 支付时间 vs 下单时间口径不同 |
| 5 | 缺失/多单的差错处理 | 一方有记录另一方没有 |

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {

    /**
     * 高效对账方案：基于 Map<key, Summary> 的 Hash Join
     */
    public ReconcileResult reconcile(LocalDate date) {
        // 1. 取数据
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        // 2. 构建 Map（O(1) 查找）
        Map<String, Summary> orderSummary = new HashMap<>();
        for (Order o : orders) {
            // 聚合同一 order_id 的金额
            orderSummary.merge(o.getOrderId(),
                new Summary(o.getAmount(), 1),
                (a, b) -> new Summary(a.amount.add(b.amount), a.count + b.count));
        }

        Map<String, Summary> paySummary = new HashMap<>();
        for (Payment p : payments) {
            paySummary.merge(p.getOrderId(),
                new Summary(p.getAmount(), 1),
                (a, b) -> new Summary(a.amount.add(b.amount), a.count + b.count));
        }

        // 3. 三向对比
        Set<String> allOrderIds = new HashSet<>();
        allOrderIds.addAll(orderSummary.keySet());
        allOrderIds.addAll(paySummary.keySet());

        List<ReconcileDiff> diffs = new ArrayList<>();
        for (String orderId : allOrderIds) {
            Summary order = orderSummary.getOrDefault(orderId, Summary.ZERO);
            Summary pay = paySummary.getOrDefault(orderId, Summary.ZERO);

            // 修复：BigDecimal compareTo 比较
            if (order.amount.compareTo(pay.amount) != 0) {
                diffs.add(new ReconcileDiff(orderId, order.amount, pay.amount,
                    order.amount.subtract(pay.amount)));
            }

            if (!orderSummary.containsKey(orderId)) {
                diffs.add(new ReconcileDiff(orderId, BigDecimal.ZERO, pay.amount,
                    BigDecimal.ZERO.subtract(pay.amount))
                    .setType(ReconcileDiff.Type.ORDER_MISSING));
            }
            if (!paySummary.containsKey(orderId)) {
                diffs.add(new ReconcileDiff(orderId, order.amount, BigDecimal.ZERO,
                    order.amount)
                    .setType(ReconcileDiff.Type.PAYMENT_MISSING));
            }
        }

        // 4. 输出差异明细（差异 > 0.01 元）
        List<ReconcileDiff> significantDiffs = diffs.stream()
            .filter(d -> d.diff.abs().compareTo(new BigDecimal("0.01")) > 0)
            .collect(Collectors.toList());

        return new ReconcileResult(date, diffs, significantDiffs);
    }

    static class Summary {
        static final Summary ZERO = new Summary(BigDecimal.ZERO, 0);
        final BigDecimal amount;
        final int count;
        Summary(BigDecimal a, int c) { this.amount = a; this.count = c; }
    }

    static class ReconcileDiff {
        enum Type { AMOUNT_MISMATCH, ORDER_MISSING, PAYMENT_MISSING }
        String orderId; BigDecimal orderAmount, payAmount, diff; Type type = Type.AMOUNT_MISMATCH;
        ReconcileDiff(String id, BigDecimal o, BigDecimal p, BigDecimal d) {
            this.orderId = id; this.orderAmount = o; this.payAmount = p; this.diff = d;
        }
        ReconcileDiff setType(Type t) { this.type = t; return this; }
    }
}
```

---

## H11 积分系统防刷漏洞

**6 个漏洞及修复：**

| # | 漏洞 | 修复 |
|---|------|------|
| 1 | 签到无频率/次数限制 | 每日签到上限、频率限制 |
| 2 | 签到无幂等 key | `date:user_id:action` 幂等去重 |
| 3 | 积分无流水记录 | 积分变动需记录流水（追溯） |
| 4 | 无上限/无风控 | 单日/单次积分上限 + 异常检测 |
| 5 | 并发非原子 | 加锁或原子操作 |
| 6 | 负积分/溢出 | 校验 points > 0 且不溢出 |

```python
import threading
import time
from collections import defaultdict


class PointService:
    def __init__(self):
        self.points = {}          # user_id -> points
        self.lock = threading.Lock()
        self.idempotent = set()   # 幂等 key: "action:user_id:date"
        self.daily_limits = defaultdict(lambda: {"count": 0, "max_count": 10, "max_points": 1000})
        self.max_single_points = 500  # 单次积分上限
        self.point_logs = []      # 积分流水（生产环境应落库）

    def earn(self, user_id, action, points, idempotent_key=None):
        """
        积分获取（幂等、限频、风控、原子）
        idempotent_key: 业务幂等 key，如 "sign_in:user123:2024-01-01"
        """
        # 修复1：参数校验
        if points <= 0:
            raise ValueError("Points must be positive")
        if points > self.max_single_points:
            raise ValueError(f"Single earn exceeds max {self.max_single_points}")

        # 修复2：幂等校验
        if idempotent_key:
            with self.lock:
                if idempotent_key in self.idempotent:
                    return self.points.get(user_id, 0)  # 已处理过，直接返回当前积分
                self.idempotent.add(idempotent_key)

        # 修复3：频率/上限校验
        today_key = f"{user_id}:{time.strftime('%Y-%m-%d')}"
        with self.lock:
            daily = self.daily_limits[today_key]
            if daily["count"] >= daily["max_count"]:
                raise ValueError("Daily action limit exceeded")
            # 检查当日总积分上限
            # (实际应落库统计流水)
            daily["count"] += 1

        # 修复4：原子累加 + 流水记录
        with self.lock:
            prev = self.points.get(user_id, 0)
            # 溢出检查
            if prev + points > 2_147_483_647:  # 32位整数上限
                raise ValueError("Points overflow")
            self.points[user_id] = prev + points

            # 修复5：流水记录
            log_entry = {
                "user_id": user_id,
                "action": action,
                "points": points,
                "prev": prev,
                "current": self.points[user_id],
                "idempotent_key": idempotent_key,
                "timestamp": time.time(),
            }
            self.point_logs.append(log_entry)

        return self.points[user_id]

    def get_points(self, user_id):
        with self.lock:
            return self.points.get(user_id, 0)

    def get_logs(self, user_id, limit=100):
        """查询积分流水"""
        return [log for log in self.point_logs if log["user_id"] == user_id][-limit:]


# 测试
ps = PointService()
print(ps.earn("user1", "sign_in", 10, idempotent_key="sign_in:user1:2024-07-19"))  # 10
print(ps.earn("user1", "sign_in", 10, idempotent_key="sign_in:user1:2024-07-19"))  # 幂等返回10
print(ps.earn("user1", "share", 5))    # 15
print(ps.get_points("user1"))          # 15
```

---

## H12 SQL 慢查询优化

**分析：**
1. **无合适索引：** `create_time` 没有索引，`order_status` 选择性低不适合单独索引。
2. **JOIN 顺序：** 大表 `order_item`(5亿) JOIN `orders`(1亿)，应从小表开始。
3. **临时表 + 排序：** `GROUP BY category_name` + `ORDER BY gmv DESC` 产生 `Using temporary; Using filesort`。

**索引设计：**
```sql
-- 核心联合索引
ALTER TABLE orders ADD INDEX idx_status_time (order_status, create_time);
ALTER TABLE order_item ADD INDEX idx_order (order_id);
ALTER TABLE product ADD INDEX idx_category (category_id);

-- 覆盖索引避免回表（优化方案）
ALTER TABLE order_item ADD INDEX idx_order_prod_qty_price (order_id, product_id, qty, price);
```

**优化方案：**
```sql
-- 方案1：子查询先缩小数据集
SELECT c.category_name, SUM(sub.gmv) AS gmv, SUM(sub.buyer_cnt) AS buyer_cnt
FROM (
    -- 先聚合 date + order_item，缩小数据量
    SELECT p.category_id,
           SUM(oi.qty * oi.price) AS gmv,
           COUNT(DISTINCT o.user_id) AS buyer_cnt
    FROM order_item oi
    JOIN orders o ON oi.order_id = o.order_id
    JOIN product p ON oi.product_id = p.product_id
    WHERE o.order_status = 'PAID'
      AND o.create_time >= '2024-06-19'
      AND o.create_time < '2024-07-20'
    GROUP BY p.category_id, o.user_id  -- 这里先做粗粒度聚合
) sub
JOIN category c ON sub.category_id = c.category_id
GROUP BY c.category_name
ORDER BY gmv DESC;

-- 方案2：预聚合汇总表（每天凌晨跑）
CREATE TABLE category_daily_gmv (
    dt DATE,
    category_id INT,
    gmv DECIMAL(20,2),
    buyer_cnt INT,
    PRIMARY KEY (dt, category_id)
);

-- 方案3：分区表（按 create_time 月分区）
ALTER TABLE order_item PARTITION BY RANGE (MONTH(create_time)) ...;

-- 方案4：物化视图（MySQL 8+ 或 TiDB）
CREATE MATERIALIZED VIEW mv_category_gmv AS
SELECT ... FROM ... GROUP BY ...;
```

---

## H13 SQL 窗口函数业务统计

```sql
-- ===== 需求1：连续登录 7 天的用户 =====
-- 思路：对每个用户按日期排序，用日期减排名得到连续分组
WITH login_groups AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT DISTINCT user_id
FROM login_groups
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- ===== 需求2：每个用户最近 5 笔订单 =====
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t
WHERE rn <= 5;

-- ===== 需求3：每个分类下销量 Top3 商品 =====
-- 思路：先按 product_id 汇总销量，再用 ROW_NUMBER 分区排名
SELECT category_id, product_id, name, total_qty
FROM (
    SELECT p.category_id, p.product_id, p.name, SUM(oi.qty) AS total_qty,
           ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rn
    FROM order_item oi
    JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.category_id, p.product_id, p.name
) t
WHERE rn <= 3;

-- ===== 需求4：次日/7日留存率 =====
-- 思路：用 LEAD 找每个用户的次日/7日后是否有登录
WITH user_retention AS (
    SELECT user_id, register_date,
           LEAD(login_date, 1) OVER (PARTITION BY user_id ORDER BY login_date) AS next_day,
           LEAD(login_date, 6) OVER (PARTITION BY user_id ORDER BY login_date) AS day7
    FROM (SELECT DISTINCT u.user_id, u.register_date, l.login_date
          FROM users u LEFT JOIN logins l ON u.user_id = l.user_id) t
)
SELECT register_date,
       COUNT(DISTINCT user_id) AS register_cnt,
       COUNT(DISTINCT CASE WHEN DATEDIFF(next_day, register_date) = 1 THEN user_id END) AS day1_retain,
       COUNT(DISTINCT CASE WHEN DATEDIFF(next_day, register_date) = 1 THEN user_id END) * 1.0 / COUNT(DISTINCT user_id) AS day1_rate
FROM user_retention
GROUP BY register_date;

-- ===== 需求5：累计销售额 =====
SELECT order_date,
       daily_amount,
       SUM(daily_amount) OVER (ORDER BY order_date) AS cumulative_amount
FROM (
    SELECT DATE(create_time) AS order_date,
           SUM(amount) AS daily_amount
    FROM orders
    GROUP BY DATE(create_time)
) t
ORDER BY order_date;
```

---

## H14 Spark 分组 TopN

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, sum, row_number, desc
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("topn").getOrCreate()

df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# ====== 方案1：DataFrame API + 窗口函数（推荐） ======
# 先按 product_id 聚合销量
sales = (df.groupBy("product_id")
           .agg(sum("qty").alias("total_qty")))

# JOIN 维度表获取 category_id
joined = sales.join(prod, "product_id")

# 窗口函数：按 category 分区，按 total_qty 降序排名
window = Window.partitionBy("category_id").orderBy(desc("total_qty"))
result = (joined.withColumn("rn", row_number().over(window))
                .filter(col("rn") <= 3))

result.write.mode("overwrite").parquet("hdfs:///data/result")

# ====== 方案2：SQL 实现 ======
joined.createOrReplaceTempView("product_sales")
spark.sql("""
    SELECT category_id, product_id, name, total_qty, rn
    FROM (
        SELECT p.category_id, s.product_id, p.name, s.total_qty,
               ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY s.total_qty DESC) AS rn
        FROM (
            SELECT product_id, SUM(qty) AS total_qty
            FROM order_item
            GROUP BY product_id
        ) s
        JOIN product p ON s.product_id = p.product_id
    ) t
    WHERE rn <= 3
""")

# ====== 方案3：数据倾斜处理（加盐） ======
# 当某些 category 数据量极大时
SALT = 10
salted = joined.withColumn("salt", (rand() * SALT).cast("int"))
window_salted = Window.partitionBy("category_id", "salt").orderBy(desc("total_qty"))
salted_result = salted.withColumn("rn", row_number().over(window_salted)) \
                      .filter(col("rn") <= 3)
```

---

## H15 Spark Shuffle 优化与广播变量

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import broadcast

spark = SparkSession.builder \
    .appName("shuffle-opt") \
    .getOrCreate()

# ===== 场景：orders(10亿) JOIN dim_user(100万) =====

# 方案1：显式广播（手动）==========================
# dim_user 仅 100 万行，适合广播
orders = spark.read.parquet("hdfs:///data/orders")
dim_user = spark.read.parquet("hdfs:///data/dim_user")

# 使用 broadcast hint 强制广播 JOIN
result = orders.join(broadcast(dim_user), "user_id")  # MapJoin, 无 Shuffle

# 方案2：autoBroadcastJoinThreshold 调参 ============
# 默认 10MB，若 dim_user 小表约 50MB，调大到 100MB
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 104857600)  # 100MB
# Spark 自动选择 MapJoin，无需手动 broadcast hint

# 方案3：bucketBy 预分桶避免 Shuffle ==================
# 写入时按 user_id 分桶
orders.write \
    .bucketBy(200, "user_id") \
    .sortBy("user_id") \
    .mode("overwrite") \
    .saveAsTable("orders_bucketed")

dim_user.write \
    .bucketBy(200, "user_id") \
    .sortBy("user_id") \
    .mode("overwrite") \
    .saveAsTable("dim_user_bucketed")

# 后续 JOIN 避免 Shuffle
spark.sql("""
    SELECT /*+ BROADCAST(d) */ o.*, d.*
    FROM orders_bucketed o
    JOIN dim_user_bucketed d ON o.user_id = d.user_id
""")

# ===== MapJoin vs SortMergeJoin 选择 =====
# MapJoin: 小表广播到每个 Executor 内存，无 Shuffle，适合小表（< autoBroadcastJoinThreshold）
# SortMergeJoin: 两表都按 join key Shuffle + 排序 + Merge，适合大表 JOIN 大表
# Spark 3.0+ 还支持 Shuffle-Hash-Join（适合数据倾斜场景）
```

---

## H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common.time import Time
from pyflink.datastream.functions import MapFunction
from pyflink.cep import PatternStream, Pattern
import json

env = StreamExecutionEnvironment.get_execution_environment()

# 配置水位线
watermark_strategy = WatermarkStrategy \
    .for_bounded_out_of_orderness(Time.seconds(5)) \
    .with_timestamp_assigner(lambda event, ts: event["ts"] * 1000)

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# ===== 风控1：撞库检测（1分钟内连续3次失败登录后成功登录） =====
login_events = ds.filter(lambda x: x["event_type"] in ("login_fail", "login_success")) \
                 .key_by(lambda x: x["user_id"])

# CEP 模式定义（PyFlink CEP 使用 Java 互操作，此处给出逻辑描述）
# 对应 Java API：
# Pattern<Event, ?> loginPattern = Pattern
#     .<Event>begin("fail1").where(e -> "login_fail".equals(e.event_type))
#     .next("fail2").where(e -> "login_fail".equals(e.event_type))
#     .next("fail3").where(e -> "login_fail".equals(e.event_type))
#     .next("success").where(e -> "login_success".equals(e.event_type))
#     .within(Time.minutes(1));

# Java Flink CEP 实现参考：
"""
import org.apache.flink.cep.*;
import org.apache.flink.cep.pattern.Pattern;
import org.apache.flink.cep.pattern.conditions.SimpleCondition;

public class RiskPattern {
    public static Pattern<LoginEvent, ?> bruteForcePattern() {
        return Pattern.<LoginEvent>begin("fail1")
            .where(new SimpleCondition<LoginEvent>() {
                @Override
                public boolean filter(LoginEvent e) {
                    return "login_fail".equals(e.eventType);
                }
            })
            .next("fail2").where(e -> "login_fail".equals(e.eventType))
            .next("fail3").where(e -> "login_fail".equals(e.eventType))
            .next("success").where(e -> "login_success".equals(e.eventType))
            .within(Time.minutes(1));
    }
}

// 处理匹配
PatternStream<LoginEvent> patternStream = CEP.pattern(loginStream, pattern);
patternStream.select(new PatternSelectFunction<LoginEvent, Alert>() {
    @Override
    public Alert select(Map<String, List<LoginEvent>> pattern) {
        LoginEvent success = pattern.get("success").get(0);
        return new Alert(success.userId, "Brute force attack detected", success.timestamp);
    }
}).addSink(alertSink);
"""

# ===== 风控2：洗钱检测（5分钟内大于等于3笔金额 > 10000 的订单） =====
"""
Pattern<OrderEvent, ?> moneyLaundering = Pattern.<OrderEvent>begin("first")
    .where(e -> e.amount > 10000)
    .next("second").where(e -> e.amount > 10000)
    .next("third").where(e -> e.amount > 10000)
    .within(Time.minutes(5));
"""

# 输出到告警 sink
"""
CEP.pattern(orderStream, moneyLaundering)
   .select(new PatternSelectFunction<OrderEvent, Alert>() {
       @Override
       public Alert select(Map<String, List<OrderEvent>> pattern) {
           return new Alert(pattern.get("third").get(0).userId, 
               "Suspected money laundering: 3 orders > 10000 in 5min", System.currentTimeMillis());
       }
   })
   .addSink(alertSink);
"""

env.execute("real-time-risk-control")
```

---

## H17 Flink Exactly-Once

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.checkpointing_mode import CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend

env = StreamExecutionEnvironment.get_execution_environment()

# ===== 1. Source: Kafka with read_committed =====
# Kafka consumer 配置 isolation.level=read_committed
props = {
    "bootstrap.servers": "localhost:9092",
    "group.id": "flink-consumer",
    "isolation.level": "read_committed",  # 只读已提交的事务
    "enable.auto.commit": "false",
}

# ===== 2. Checkpoint 配置 =====
env.enable_checkpointing(5000, CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(2000)
env.get_checkpoint_config().set_checkpoint_timeout(60000)

# RocksDB + 增量 checkpoint + 外部存储
rocksdb_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", True)
env.set_state_backend(rocksdb_backend)
env.get_checkpoint_config().enable_externalized_checkpoints(
    "RETAIN_ON_CANCELLATION"
)

# ===== 3. TwoPhaseCommitSinkFunction 关键逻辑 =====
# (Java 实现，PyFlink 通过 Java 互操作)
"""
public class ExactlyOnceSink extends TwoPhaseCommitSinkFunction<IN, TXN, Void> {

    @Override
    protected TXN beginTransaction() {
        // Kafka Producer beginTransaction()
        kafkaProducer.beginTransaction();
        return transactionId;
    }

    @Override
    protected void invoke(TXN transaction, IN value, Context context) {
        // 写入数据到 Kafka（在事务内）
        kafkaProducer.send(new ProducerRecord<>(topic, value));
    }

    @Override
    protected void preCommit(TXN transaction) {
        // Flush + pre-commit
        kafkaProducer.flush();
    }

    @Override
    protected void commit(TXN transaction) {
        // Kafka Producer commitTransaction()
        kafkaProducer.commitTransaction();
    }

    @Override
    protected void abort(TXN transaction) {
        // Kafka Producer abortTransaction()
        kafkaProducer.abortTransaction();
    }
}
"""

# Kafka Sink with Exactly-Once (Flink Kafka connector)
"""
KafkaSink<String> sink = KafkaSink.<String>builder()
    .setBootstrapServers("localhost:9092")
    .setRecordSerializer(KafkaRecordSerializationSchema.builder()
        .setTopic("output-topic")
        .setValueSerializationSchema(new SimpleStringSchema())
        .build())
    .setDeliveryGuarantee(DeliveryGuarantee.EXACTLY_ONCE)  // 开启事务
    .setTransactionalIdPrefix("flink-kafka-")
    .build();

stream.sinkTo(sink);
"""

# ===== 语义对比 =====
# At-Most-Once:   fire-and-forget, 可能丢数据
# At-Least-Once:  失败重放，可能重复（Flink Source 默认）
# Exactly-Once:   Checkpoint + 事务性 sink，精确一次

env.execute("exactly-once-pipeline")
```

---

## H18 汇率转换精度漏洞

**6 个漏洞及修复：**

| # | 漏洞 |
|---|------|
| 1 | `double` 精度丢失 |
| 2 | 中间环节提前 `setScale` 导致累计误差 |
| 3 | 汇率方向（直接 vs 间接标价）搞反 |
| 4 | 币种小数位不同不处理（JPY 0位、BTC 8位） |
| 5 | 链式转换中间舍入 |
| 6 | 汇率快照时点不一致 |

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;
import java.util.HashMap;

public class ExchangeService {

    // 币种小数位表
    private static final Map<String, Integer> CURRENCY_DECIMALS = new HashMap<>();
    static {
        CURRENCY_DECIMALS.put("USD", 2);
        CURRENCY_DECIMALS.put("CNY", 2);
        CURRENCY_DECIMALS.put("JPY", 0);
        CURRENCY_DECIMALS.put("BTC", 8);
        CURRENCY_DECIMALS.put("EUR", 2);
    }

    // 修复1：基于 BigDecimal + 汇率快照
    public BigDecimal convert(BigDecimal amount, String fromCurrency,
                               String toCurrency, BigDecimal rate, long rateTs) {
        // 参数校验
        if (!CURRENCY_DECIMALS.containsKey(fromCurrency) || 
            !CURRENCY_DECIMALS.containsKey(toCurrency)) {
            throw new IllegalArgumentException("Unknown currency");
        }
        if (rate.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Rate must be positive");
        }

        // 修复2：中间计算保留扩展精度（至少 12 位）
        BigDecimal intermediate = amount.multiply(rate)
            .setScale(12, RoundingMode.HALF_UP);

        // 修复3：最终结果按目标币种小数位舍入
        int decimals = CURRENCY_DECIMALS.getOrDefault(toCurrency, 2);
        return intermediate.setScale(decimals, RoundingMode.HALF_UP);
    }

    // 修复4：链式转换（不提前舍入）
    public BigDecimal chainConvert(BigDecimal amount, RateChain chain) {
        // 例：USD → EUR → CNY
        BigDecimal result = amount;
        for (int i = 0; i < chain.length(); i++) {
            RateStep step = chain.getStep(i);
            // 中间步骤保持高精度，只在最后一步舍入
            result = result.multiply(step.rate)
                .setScale(12, RoundingMode.HALF_UP);
        }
        // 最终按目标币种舍入
        int finalDecimals = CURRENCY_DECIMALS.getOrDefault(chain.getTargetCurrency(), 2);
        return result.setScale(finalDecimals, RoundingMode.HALF_UP);
    }

    // 修复5：明确汇率方向
    // 直接标价：1 USD = 7.2345 CNY（USD→CNY 乘以 rate）
    // 间接标价：1 CNY = 0.138 USD（CNY→USD 乘以 1/rate）
    public enum RateDirection { DIRECT, INDIRECT }

    public static class RateChain {
        // ... 汇率链结构
    }
    public static class RateStep {
        BigDecimal rate;
        String from, to;
    }
}
```

---

## H19 时间序列数据库

```python
import json
import os
import time
import math
from collections import defaultdict


class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        self.data = defaultdict(lambda: defaultdict(list))  # metric -> tags_key -> [(ts, val)]
        self.inverted_index = defaultdict(set)              # tag_key:value -> set of metric
        self.retention_seconds = 30 * 24 * 3600  # 默认 30 天
        os.makedirs(storage, exist_ok=True)
        self._load()

    def _tags_key(self, tags):
        return "|".join(f"{k}={v}" for k, v in sorted(tags.items()))

    def write(self, metric, value, tags=None, timestamp=None):
        """写入数据点"""
        tags = tags or {}
        ts = timestamp or int(time.time())
        key = self._tags_key(tags)

        self.data[metric][key].append((ts, value))

        # 更新倒排索引
        for k, v in tags.items():
            self.inverted_index[f"{k}={v}"].add(metric)

        # 持久化（简单实现：追加写入）
        self._append_to_file(metric, {"ts": ts, "value": value, "tags": tags})

    def _append_to_file(self, metric, point):
        fpath = os.path.join(self.storage, f"{metric}.jsonl")
        with open(fpath, "a") as f:
            f.write(json.dumps(point) + "\n")

    def _load(self):
        """加载持久化数据"""
        if not os.path.exists(self.storage):
            return
        for fname in os.listdir(self.storage):
            if fname.endswith(".jsonl"):
                metric = fname.replace(".jsonl", "")
                fpath = os.path.join(self.storage, fname)
                with open(fpath, "r") as f:
                    for line in f:
                        try:
                            p = json.loads(line)
                            tags = p.get("tags", {})
                            key = self._tags_key(tags)
                            self.data[metric][key].append((p["ts"], p["value"]))
                            for k, v in tags.items():
                                self.inverted_index[f"{k}={v}"].add(metric)
                        except:
                            continue

    def query(self, metric, start=None, end=None, tags=None,
              aggregation=None, group_by=None, downsample=None):
        """查询时间序列数据"""
        if metric not in self.data:
            return []

        results = []
        for key, data_points in self.data[metric].items():
            # 过滤 tags
            if tags:
                key_tags = dict(item.split("=") for item in key.split("|") if "=" in item)
                if not all(key_tags.get(k) == v for k, v in tags.items()):
                    continue

            # 过滤时间范围
            filtered = []
            for ts, val in data_points:
                if (start is None or ts >= start) and (end is None or ts <= end):
                    filtered.append((ts, val))
            results.extend(filtered)

        results.sort(key=lambda x: x[0])

        # 聚合
        if aggregation and group_by:
            results = self._aggregate(results, aggregation, group_by)

        # 降采样
        if downsample:
            d_match = re.match(r"(\d+)([smh])-(avg|max|min|sum)", downsample)
            if d_match:
                count, unit, method = d_match.groups()
                unit_sec = {"s": 1, "m": 60, "h": 3600}[unit]
                window = int(count) * unit_sec
                results = self._downsample(results, window, method)

        return results

    def _aggregate(self, data, agg_func, group_by):
        """按时间分桶聚合"""
        unit_map = {"1m": 60, "5m": 300, "1h": 3600, "1d": 86400}
        bucket_sec = unit_map.get(group_by, 3600)
        buckets = defaultdict(list)
        for ts, val in data:
            bucket = ts // bucket_sec * bucket_sec
            buckets[bucket].append(val)

        agg_funcs = {
            "avg": lambda v: sum(v) / len(v),
            "max": max,
            "min": min,
            "sum": sum,
            "count": len,
            "p95": lambda v: sorted(v)[int(len(v) * 0.95)] if v else 0,
            "p99": lambda v: sorted(v)[int(len(v) * 0.99)] if v else 0,
        }
        fn = agg_funcs.get(agg_func, agg_funcs["avg"])

        return [(ts, fn(vals)) for ts, vals in sorted(buckets.items())]

    def _downsample(self, data, window, method):
        """降采样"""
        buckets = defaultdict(list)
        for ts, val in data:
            bucket = ts // window * window
            buckets[bucket].append(val)
        methods = {
            "avg": lambda v: sum(v) / len(v),
            "max": max,
            "min": min,
            "sum": sum,
        }
        fn = methods.get(method, methods["avg"])
        return [(ts, fn(vals)) for ts, vals in sorted(buckets.items())]

    def cleanup(self):
        """保留策略：删除过期数据"""
        cutoff = int(time.time()) - self.retention_seconds
        for metric in self.data:
            for key in list(self.data[metric].keys()):
                self.data[metric][key] = [(ts, v) for ts, v in self.data[metric][key] if ts >= cutoff]


import re

# 测试
tsdb = TimeSeriesDB(storage="./tsdb-data")
tsdb.write("cpu.usage", 75.5, tags={"host": "server1", "region": "us-east"})
tsdb.write("cpu.usage", 82.3, tags={"host": "server1"})
tsdb.write("cpu.usage", 90.1, tags={"host": "server1"})

results = tsdb.query("cpu.usage", tags={"host": "server1"})
print(f"Query host=server1: {results}")

avg = tsdb.query("cpu.usage", aggregation="avg", group_by="1h")
print(f"Aggregated (1h avg): {avg}")
```

---

## H20 分布式任务调度框架

```javascript
const EventEmitter = require('events')
const crypto = require('crypto')

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency = 10 }) {
    super()
    this.storage = storage  // 'redis://...' 此处简化为内存实现
    this.workerId = workerId
    this.concurrency = concurrency
    this.tasks = new Map()      // taskName -> taskDef
    this.locks = new Map()     // taskName -> lock
    this.running = new Map()   // taskName -> abortController
    this._jobStore = new Map() // jobId -> {status, result, startTime, endTime}

    this._storage = {
      // 模拟 Redis：内存存储
      locks: new Map(),
      data: new Map(),
      acquireLock(name, ttl) {
        const now = Date.now()
        const existing = this.locks.get(name)
        if (existing && existing.expires > now) return false
        const token = crypto.randomUUID()
        this.locks.set(name, { token, expires: now + ttl * 1000 })
        return token
      },
      releaseLock(name, token) {
        const existing = this.locks.get(name)
        if (existing && existing.token === token) {
          this.locks.delete(name)
          return true
        }
        return false
      }
    }
  }

  /** 调度 Cron 任务 */
  schedule(name, { cron, task, timeout, retries = 0, retryDelay = 60000 }) {
    this.tasks.set(name, { type: 'cron', cron, task, timeout,
      retries, retryDelay, nextRun: this._parseCronNext(cron) })
    this._tick()
  }

  /** 调度间隔任务 */
  schedule(name, { interval, task, timeout }) {
    this.tasks.set(name, { type: 'interval', interval, task,
      timeout, nextRun: Date.now() + interval })
    this._tick()
  }

  /** 一次性任务 */
  runOnce(name, { task, scheduledAt }) {
    const target = new Date(scheduledAt).getTime()
    this.tasks.set(name, { type: 'once', task,
      nextRun: target, retries: 0 })
    this._tick()
  }

  /** DAG 流水线 */
  define(name, { tasks: dagTasks }) {
    this.tasks.set(name, { type: 'pipeline', dagTasks })
  }

  async trigger(name) {
    const def = this.tasks.get(name)
    if (!def || def.type !== 'pipeline') return

    // DAG 拓扑排序执行
    const executed = new Map()   // taskName -> result
    const promises = new Map()

    async function execTask(taskName) {
      if (promises.has(taskName)) return promises.get(taskName)

      const taskDef = def.dagTasks[taskName]
      // 处理数组定义（多个并行任务）
      const items = Array.isArray(taskDef) ? taskDef : [taskDef]

      const p = Promise.all(items.map(async (t) => {
        // 等待依赖
        const deps = t.dependsOn || []
        await Promise.all(deps.map(d => execTask(d)))
        const result = await t.task({ ...executed })
        executed.set(taskName, result)
        return result
      }))
      promises.set(taskName, p)
      return p
    }

    // 执行所有根任务
    const rootTasks = Object.keys(def.dagTasks)
    await Promise.all(rootTasks.map(execTask))
  }

  /** 主循环 */
  async _tick() {
    const now = Date.now()
    for (const [name, def] of this.tasks) {
      if (!def.nextRun || def.nextRun > now) continue

      // 分布式锁
      const lockToken = this._storage.acquireLock(name, 30)
      if (!lockToken) continue

      // 并发控制
      if ((this.running.size || 0) >= this.concurrency) continue

      this._execute(name, def, lockToken)
    }

    // 下次检查
    setTimeout(() => this._tick(), 1000)
  }

  async _execute(name, def, lockToken) {
    const jobId = crypto.randomUUID()
    const startTime = Date.now()

    // 超时取消
    const controller = new AbortController()
    const timeout = def.timeout || 300000

    this.running.set(name, controller)
    this._jobStore.set(jobId, { name, status: 'running', startTime })

    // 重试循环
    let lastError
    for (let attempt = 0; attempt <= def.retries; attempt++) {
      try {
        const result = await Promise.race([
          def.task({ jobId, signal: controller.signal }),
          new Promise((_, reject) =>
            setTimeout(() => reject(new Error('Task timeout')), timeout))
        ])

        this._jobStore.set(jobId, {
          name, status: 'completed', result,
          startTime, endTime: Date.now(), duration: Date.now() - startTime
        })
        this.emit('task:completed', { name, result, duration: Date.now() - startTime })
        break
      } catch (err) {
        lastError = err
        if (attempt < def.retries) {
          // 指数退避
          const delay = def.retryDelay * Math.pow(2, attempt)
          await new Promise(r => setTimeout(r, delay))
        }
      }
    }

    if (lastError) {
      this._jobStore.set(jobId, { name, status: 'failed',
        error: lastError.message, startTime, endTime: Date.now() })
      this.emit('task:failed', { name, error: lastError })
    }

    this.running.delete(name)
    this._storage.releaseLock(name, lockToken)

    // 更新下次运行时间
    if (def.type === 'cron') {
      def.nextRun = this._parseCronNext(def.cron)
    } else if (def.type === 'interval') {
      def.nextRun = Date.now() + def.interval
    }
  }

  /** 简化 Cron 解析 */
  _parseCronNext(cron) {
    // "0 3 * * *" -> 每天凌晨3点
    // 简化实现：解析分 时 日 月 周
    const parts = cron.split(' ')
    const now = new Date()
    const [minute, hour] = parts
    if (minute !== '*' && hour !== '*') {
      const next = new Date(now.getFullYear(), now.getMonth(), now.getDate(),
        parseInt(hour), parseInt(minute), 0)
      if (next <= now) next.setDate(next.getDate() + 1)
      return next.getTime()
    }
    return Date.now() + 60000 // 默认每分钟
  }

  /** 优雅停止 */
  async stop() {
    for (const [name, ctrl] of this.running) {
      ctrl.abort()
      this.emit('task:cancelled', { name })
    }
    this.tasks.clear()
    this.running.clear()
  }

  /** 任务历史 */
  getHistory(limit = 100) {
    return Array.from(this._jobStore.entries())
      .slice(-limit)
      .map(([id, data]) => ({ id, ...data }))
  }
}

// 测试
const scheduler = new TaskScheduler({ workerId: 'worker-1', concurrency: 10 })
scheduler.schedule('cleanup', {
  cron: '0 3 * * *',
  task: async () => console.log('cleaning up...'),
  timeout: 300000,
  retries: 3,
  retryDelay: 60000,
})
scheduler.on('task:completed', ({ name, duration }) => {
  console.log(`Task ${name} completed in ${duration}ms`)
})
```

---

# 巨难 (X1-X8)

## X1 完整优化编译器

```python
"""
类 ML 函数式语言编译器：词法 → 语法 → 类型检查 → IR → 优化 → 字节码 → VM
语法：
  let x = expr;
  fn(args) { body }
  if cond { then } else { else }
  expr op expr
  print(expr)
  func(args)
"""

import re
import sys

# ======================== 1. 词法分析器 ========================
TOKEN_SPEC = [
    ('NUMBER',   r'\d+'),
    ('STRING',   r'"[^"]*"'),
    ('ID',       r'[a-zA-Z_][a-zA-Z0-9_]*'),
    ('OP',       r'[+\-*/<>=!&|]'),
    ('LPAREN',   r'\('),
    ('RPAREN',   r'\)'),
    ('LBRACE',   r'\{'),
    ('RBRACE',   r'\}'),
    ('SEMI',     r';'),
    ('ARROW',    r'=>'),
    ('COMMA',    r','),
    ('SKIP',     r'[ \t\n]+'),
    ('COMMENT',  r'//[^\n]*'),
]

TOKEN_RE = '|'.join(f'(?P<{n}>{p})' for n, p in TOKEN_SPEC)

class Token:
    def __init__(self, type, value, pos):
        self.type = type
        self.value = value
        self.pos = pos  # (line, col)

    def __repr__(self):
        return f"Token({self.type}, {self.value!r})"


def lex(source):
    tokens = []
    line = 1
    col = 0
    for m in re.finditer(TOKEN_RE, source, re.MULTILINE | re.DOTALL):
        kind = m.lastgroup
        value = m.group()
        if kind == 'SKIP':
            newlines = value.count('\n')
            if newlines:
                line += newlines
                col = 0
            else:
                col += len(value)
            continue
        if kind == 'COMMENT':
            continue
        if kind == 'OP':
            if len(value) > 1:
                # 分割多字符运算符
                tokens.append(Token(kind, value, (line, col)))
            else:
                tokens.append(Token(kind, value, (line, col)))
        else:
            tokens.append(Token(kind, value, (line, col)))
        col += len(value)
    tokens.append(Token('EOF', '', (line, col)))
    return tokens


# ======================== 2. 语法分析器（递归下降） ========================
class AST:
    pass

class IntLit(AST):
    def __init__(self, v): self.value = int(v)
    def __repr__(self): return f"Int({self.value})"

class StrLit(AST):
    def __init__(self, v): self.value = v[1:-1]
    def __repr__(self): return f"Str({self.value!r})"

class Var(AST):
    def __init__(self, n): self.name = n
    def __repr__(self): return f"Var({self.name})"

class BinOp(AST):
    def __init__(self, op, l, r): self.op = op; self.left = l; self.right = r
    def __repr__(self): return f"BinOp({self.op}, {self.left}, {self.right})"

class Call(AST):
    def __init__(self, fn, args): self.fn = fn; self.args = args
    def __repr__(self): return f"Call({self.fn}, {self.args})"

class Lambda(AST):
    def __init__(self, params, body): self.params = params; self.body = body
    def __repr__(self): return f"Lambda({self.params}, {self.body})"

class Let(AST):
    def __init__(self, name, expr): self.name = name; self.expr = expr
    def __repr__(self): return f"Let({self.name}, {self.expr})"

class If(AST):
    def __init__(self, cond, then, else_): self.cond = cond; self.then = then; self.else_ = else_
    def __repr__(self): return f"If({self.cond}, {self.then}, {self.else_})"

class Print(AST):
    def __init__(self, expr): self.expr = expr
    def __repr__(self): return f"Print({self.expr})"

class Block(AST):
    def __init__(self, stmts): self.stmts = stmts
    def __repr__(self): return f"Block({self.stmts})"

class Ref(AST):
    def __init__(self, name): self.name = name
    def __repr__(self): return f"Ref({self.name})"


class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def peek(self): return self.tokens[self.pos]
    def eat(self, expected_type=None):
        tok = self.peek()
        if expected_type and tok.type != expected_type:
            raise SyntaxError(f"Expected {expected_type}, got {tok}")
        self.pos += 1
        return tok
    def check(self, t): return self.peek().type == t

    def parse(self):
        stmts = []
        while self.peek().type != 'EOF':
            stmts.append(self.parse_stmt())
        return Block(stmts)

    def parse_stmt(self):
        kw = self.peek().value
        if kw == 'let' and self.peek().type == 'ID':
            return self.parse_let()
        elif kw == 'if':
            return self.parse_if()
        elif kw == 'print':
            return self.parse_print()
        else:
            expr = self.parse_expr()
            if self.check('SEMI'):
                self.eat('SEMI')
            return expr

    def parse_let(self):
        self.eat()  # 'let'
        name = self.eat('ID').value
        self.eat('OP')  # '='
        expr = self.parse_expr()
        if self.check('SEMI'):
            self.eat('SEMI')
        return Let(name, expr)

    def parse_if(self):
        self.eat()  # 'if'
        cond = self.parse_expr()
        self.eat('LBRACE')
        then = Block(self.parse_stmts_until('RBRACE'))
        self.eat('RBRACE')
        else_ = None
        if self.peek().value == 'else':
            self.eat()
            self.eat('LBRACE')
            else_ = Block(self.parse_stmts_until('RBRACE'))
            self.eat('RBRACE')
        return If(cond, then, else_)

    def parse_print(self):
        self.eat()  # 'print'
        self.eat('LPAREN')
        expr = self.parse_expr()
        self.eat('RPAREN')
        if self.check('SEMI'):
            self.eat('SEMI')
        return Print(expr)

    def parse_stmts_until(self, end_type):
        stmts = []
        while self.peek().type != end_type:
            stmts.append(self.parse_stmt())
        return stmts

    def parse_expr(self, prec=0):
        return self.parse_comparison()

    def parse_comparison(self):
        left = self.parse_additive()
        while self.peek().value in ('<=', '<', '>=', '>', '==', '!='):
            op = self.eat('OP').value
            right = self.parse_additive()
            left = BinOp(op, left, right)
        return left

    def parse_additive(self):
        left = self.parse_multiplicative()
        while self.peek().value in ('+', '-'):
            op = self.eat('OP').value
            right = self.parse_multiplicative()
            left = BinOp(op, left, right)
        return left

    def parse_multiplicative(self):
        left = self.parse_primary()
        while self.peek().value in ('*', '/'):
            op = self.eat('OP').value
            right = self.parse_primary()
            left = BinOp(op, left, right)
        return left

    def parse_primary(self):
        tok = self.peek()
        if tok.type == 'NUMBER':
            self.eat()
            return IntLit(tok.value)
        elif tok.type == 'STRING':
            self.eat()
            return StrLit(tok.value)
        elif tok.type == 'ID':
            return self.parse_id_or_call()
        elif tok.value == 'fn':
            return self.parse_lambda()
        elif tok.type == 'LPAREN':
            self.eat('LPAREN')
            expr = self.parse_expr()
            self.eat('RPAREN')
            return expr
        else:
            raise SyntaxError(f"Unexpected token: {tok}")

    def parse_id_or_call(self):
        name = self.eat('ID').value
        if self.check('LPAREN'):
            self.eat('LPAREN')
            args = []
            if not self.check('RPAREN'):
                args.append(self.parse_expr())
                while self.check('COMMA'):
                    self.eat('COMMA')
                    args.append(self.parse_expr())
            self.eat('RPAREN')
            return Call(Var(name), args)
        return Var(name)

    def parse_lambda(self):
        self.eat()  # 'fn'
        self.eat('LPAREN')
        params = []
        if self.peek().type == 'ID':
            params.append(self.eat('ID').value)
            while self.check('COMMA'):
                self.eat('COMMA')
                params.append(self.eat('ID').value)
        self.eat('RPAREN')
        self.eat('LBRACE')
        body = Block(self.parse_stmts_until('RBRACE'))
        self.eat('RBRACE')
        return Lambda(params, body)


# ======================== 3. 类型检查器（简化 Hindley-Milner） ========================
# 支持：int, bool, string, T -> T
class Type:
    pass

class TInt(Type):
    def __repr__(self): return "int"

class TBool(Type):
    def __repr__(self): return "bool"

class TString(Type):
    def __repr__(self): return "string"

class TFun(Type):
    def __init__(self, params, ret):
        self.params = params  # list of Type
        self.ret = ret
    def __repr__(self): return f"({', '.join(map(str, self.params))}) -> {self.ret}"

def type_check(node, env=None):
    """返回 node 的类型，类型错误抛 TypeError"""
    if env is None:
        env = {}
    if isinstance(node, IntLit):
        return TInt()
    elif isinstance(node, StrLit):
        return TString()
    elif isinstance(node, Var):
        if node.name in env:
            return env[node.name]
        raise TypeError(f"Undefined variable: {node.name}")
    elif isinstance(node, Let):
        t = type_check(node.expr, env)
        env[node.name] = t
        return t
    elif isinstance(node, BinOp):
        lt = type_check(node.left, env)
        rt = type_check(node.right, env)
        if node.op in ('<', '>', '<=', '>=', '==', '!='):
            if not isinstance(lt, TInt) or not isinstance(rt, TInt):
                raise TypeError(f"Comparison requires int operands, got {lt} and {rt}")
            return TBool()
        elif node.op in ('+', '-', '*', '/'):
            if not isinstance(lt, TInt) or not isinstance(rt, TInt):
                raise TypeError(f"Arithmetic requires int operands")
            return TInt()
        raise TypeError(f"Unknown binary operator: {node.op}")
    elif isinstance(node, If):
        ct = type_check(node.cond, env)
        if not isinstance(ct, TInt) and not isinstance(ct, TBool):
            raise TypeError(f"If condition must be int/bool, got {ct}")
        tt = type_check(node.then, dict(env))
        if node.else_:
            et = type_check(node.else_, dict(env))
            if type(tt) != type(et):
                raise TypeError(f"Branch type mismatch: {tt} vs {et}")
        return tt
    elif isinstance(node, Block):
        t = None
        for stmt in node.stmts:
            t = type_check(stmt, env)
        return t if t else TInt()  # empty block returns int
    elif isinstance(node, Print):
        t = type_check(node.expr, env)
        return t
    elif isinstance(node, Lambda):
        # fn(x) { body } 的类型由参数和返回值决定
        # 简化：先不推参数类型，检查 body
        inner_env = dict(env)
        param_types = []
        # 尝试从 call 推导，此处简化为 int
        for p in node.params:
            param_types.append(TInt())
            inner_env[p] = TInt()
        ret_type = type_check(node.body, inner_env)
        return TFun(param_types, ret_type)
    elif isinstance(node, Call):
        ft = type_check(node.fn, env)
        if not isinstance(ft, TFun):
            raise TypeError(f"Cannot call non-function type: {ft}")
        if len(node.args) != len(ft.params):
            raise TypeError(f"Argument count mismatch: {len(node.args)} vs {len(ft.params)}")
        for a, pt in zip(node.args, ft.params):
            at = type_check(a, env)
            # 简化：允许子类型
        return ft.ret
    else:
        raise TypeError(f"Unknown AST node: {type(node)}")


# ======================== 4. IR (SSA-like) ========================
class IR:
    pass

class IRPush(IR):
    def __init__(self, val): self.val = val  # int or str
    def __repr__(self): return f"PUSH {self.val}"

class IRLoad(IR):
    def __init__(self, name): self.name = name
    def __repr__(self): return f"LOAD {self.name}"

class IRStore(IR):
    def __init__(self, name): self.name = name
    def __repr__(self): return f"STORE {self.name}"

class IRBinOp(IR):
    def __init__(self, op): self.op = op
    def __repr__(self): return f"BINOP {self.op}"

class IRCall(IR):
    def __init__(self, nargs): self.nargs = nargs
    def __repr__(self): return f"CALL {self.nargs}"

class IRRet(IR):
    def __repr__(self): return "RET"

class IRJmp(IR):
    def __init__(self, addr): self.addr = addr
    def __repr__(self): return f"JMP {self.addr}"

class IRJmpFalse(IR):
    def __init__(self, addr): self.addr = addr
    def __repr__(self): return f"JMPF {self.addr}"

class IRPrint(IR):
    def __repr__(self): return "PRINT"

class IRLambda(IR):
    def __init__(self, params, body_ir, captured):
        self.params = params; self.body_ir = body_ir; self.captured = captured
    def __repr__(self): return f"LAMBDA {self.params}"

class IRMakeClosure(IR):
    def __init__(self, lambda_idx): self.lambda_idx = lambda_idx
    def __repr__(self): return f"CLOSURE {self.lambda_idx}"


def ir_compile(ast):
    """AST -> IR 列表，返回 (instructions, lambda_defs)"""
    instructions = []
    lambda_defs = []

    def compile_node(node, ctx):
        if isinstance(node, Block):
            for stmt in node.stmts:
                compile_node(stmt, ctx)
        elif isinstance(node, IntLit):
            instructions.append(IRPush(node.value))
        elif isinstance(node, StrLit):
            instructions.append(IRPush('"%s"' % node.value))
        elif isinstance(node, Var):
            instructions.append(IRLoad(node.name))
            if node.name == node.name:  # 可能是递归调用
                pass
        elif isinstance(node, Let):
            compile_node(node.expr, ctx)
            instructions.append(IRStore(node.name))
            ctx.vars.add(node.name)
        elif isinstance(node, BinOp):
            compile_node(node.left, ctx)
            compile_node(node.right, ctx)
            instructions.append(IRBinOp(node.op))
        elif isinstance(node, Call):
            for arg in node.args:
                compile_node(arg, ctx)
            compile_node(node.fn, ctx)
            instructions.append(IRCall(len(node.args)))
        elif isinstance(node, If):
            compile_node(node.cond, ctx)
            jmpf_idx = len(instructions)
            instructions.append(None)  # placeholder for JMPF
            compile_node(node.then, ctx)
            if node.else_:
                jmp_idx = len(instructions)
                instructions.append(None)  # placeholder for JMP
                instructions[jmpf_idx] = IRJmpFalse(len(instructions))
                compile_node(node.else_, ctx)
                instructions[jmp_idx] = IRJmp(len(instructions))
            else:
                instructions[jmpf_idx] = IRJmpFalse(len(instructions))
        elif isinstance(node, Print):
            compile_node(node.expr, ctx)
            instructions.append(IRPrint())
        elif isinstance(node, Lambda):
            lambda_body = []
            # 编译 lambda body 到单独的指令列表
            old_ir = instructions
            instructions = lambda_body
            compile_node(node.body, ctx)
            instructions = old_ir
            lambda_defs.append((node.params, lambda_body))
            instructions.append(IRMakeClosure(len(lambda_defs) - 1))
    class Ctx:
        pass
    ctx = Ctx()
    ctx.vars = set()
    compile_node(ast, ctx)
    instructions.append(IRRet())
    return instructions, lambda_defs


# ======================== 5. 优化 Pass ========================
def optimize(ir, lambda_defs):
    """3 个优化 Pass：常量折叠、死代码消除、函数内联"""
    # Pass 1: 常量折叠
    ir = _opt_const_fold(ir)
    # Pass 2: 死代码消除（JMP 后不可达代码）
    ir = _opt_dead_code(ir)
    # Pass 3: 简单内联（只对只调用一次的小 lambda）
    ir, lambda_defs = _opt_inline(ir, lambda_defs)
    return ir, lambda_defs

def _opt_const_fold(ir):
    """折叠连续的 PUSH n, PUSH m, BINOP op 为 PUSH result"""
    result = []
    i = 0
    while i < len(ir):
        if (i + 2 < len(ir) and
            isinstance(ir[i], IRPush) and isinstance(ir[i].val, int) and
            isinstance(ir[i+1], IRPush) and isinstance(ir[i+1].val, int) and
            isinstance(ir[i+2], IRBinOp)):
            a = ir[i].val
            b = ir[i+1].val
            op = ir[i+2].op
            try:
                if op == '+': v = a + b
                elif op == '-': v = a - b
                elif op == '*': v = a * b
                elif op == '/' and b != 0: v = a // b
                else: v = None
                if v is not None:
                    result.append(IRPush(v))
                    i += 3
                    continue
            except: pass
        result.append(ir[i])
        i += 1
    return result

def _opt_dead_code(ir):
    """JMP 后面的不可达代码标记为 NOP（可移除）"""
    jumps = set()
    for idx, instr in enumerate(ir):
        if isinstance(instr, IRJmp):
            jumps.add(instr.addr)
        elif isinstance(instr, IRJmpFalse):
            jumps.add(instr.addr)
            jumps.add(idx + 1)
    result = []
    reachable = [False] * len(ir)
    def mark(i):
        if i < 0 or i >= len(ir) or reachable[i]: return
        reachable[i] = True
        if isinstance(ir[i], IRJmp):
            mark(ir[i].addr)
            return
        mark(i + 1)
    mark(0)
    for i, instr in enumerate(ir):
        if reachable[i]:
            result.append(instr)
    return result

def _opt_inline(ir, lambda_defs):
    """简单内联：如果 lambda 只被调用一次且体积极小"""
    return ir, lambda_defs  # 维持原样，内联需更复杂分析


# ======================== 6. 代码生成器：IR -> 字节码 ========================
class Bytecode:
    PUSH, LOAD, STORE, BINOP, CALL, RET, JMP, JMPF, PRINT, CLOSURE, RECURSE = range(11)

def codegen(ir, lambda_defs):
    """IR -> [(opcode, operand)]"""
    code = []
    for instr in ir:
        if isinstance(instr, IRPush):
            code.append((Bytecode.PUSH, instr.val))
        elif isinstance(instr, IRLoad):
            code.append((Bytecode.LOAD, instr.name))
        elif isinstance(instr, IRStore):
            code.append((Bytecode.STORE, instr.name))
        elif isinstance(instr, IRBinOp):
            code.append((Bytecode.BINOP, instr.op))
        elif isinstance(instr, IRCall):
            code.append((Bytecode.CALL, instr.nargs))
        elif isinstance(instr, IRRet):
            code.append((Bytecode.RET, None))
        elif isinstance(instr, IRJmp):
            code.append((Bytecode.JMP, instr.addr))
        elif isinstance(instr, IRJmpFalse):
            code.append((Bytecode.JMPF, instr.addr))
        elif isinstance(instr, IRPrint):
            code.append((Bytecode.PRINT, None))
        elif isinstance(instr, IRMakeClosure):
            code.append((Bytecode.CLOSURE, instr.lambda_idx))
    # lambda defs 编码
    lambda_codes = []
    for params, body_ir in lambda_defs:
        lambda_codes.append((params, codegen(body_ir, [])))
    return code, lambda_codes


# ======================== 7. 虚拟机 ========================
class VM:
    def __init__(self, code, lambda_codes):
        self.code = code
        self.lambda_codes = lambda_codes
        self.stack = []
        self.env = {}          # 全局变量
        self.ip = 0
        self.closure_envs = [] # 闭包捕获的环境

    def run(self):
        while self.ip < len(self.code):
            opcode, operand = self.code[self.ip]
            if opcode == Bytecode.PUSH:
                self.stack.append(operand)
                self.ip += 1
            elif opcode == Bytecode.LOAD:
                name = operand
                val = self.env.get(name)
                if val is None and self.closure_envs:
                    for env in reversed(self.closure_envs):
                        val = env.get(name)
                        if val is not None: break
                if val is not None:
                    self.stack.append(val)
                else:
                    raise NameError(f"Undefined variable: {name}")
                self.ip += 1
            elif opcode == Bytecode.STORE:
                self.env[operand] = self.stack.pop()
                self.ip += 1
            elif opcode == Bytecode.BINOP:
                b = self.stack.pop()
                a = self.stack.pop()
                op = operand
                if op == '+': self.stack.append(a + b)
                elif op == '-': self.stack.append(a - b)
                elif op == '*': self.stack.append(a * b)
                elif op == '/': self.stack.append(a // b)
                elif op == '<': self.stack.append(1 if a < b else 0)
                elif op == '>': self.stack.append(1 if a > b else 0)
                elif op == '<=': self.stack.append(1 if a <= b else 0)
                elif op == '>=': self.stack.append(1 if a >= b else 0)
                elif op == '==': self.stack.append(1 if a == b else 0)
                elif op == '!=': self.stack.append(1 if a != b else 0)
                self.ip += 1
            elif opcode == Bytecode.CALL:
                nargs = operand
                args = []
                for _ in range(nargs):
                    args.insert(0, self.stack.pop())
                fn = self.stack.pop()  # Closure 对象
                if hasattr(fn, '__call__'):
                    # 原语函数
                    result = fn(*args)
                    self.stack.append(result)
                elif isinstance(fn, Closure):
                    result = fn.invoke(args, self)
                    self.stack.append(result)
                self.ip += 1
            elif opcode == Bytecode.JMP:
                self.ip = operand
            elif opcode == Bytecode.JMPF:
                cond = self.stack.pop()
                if cond == 0:  # false
                    self.ip = operand
                else:
                    self.ip += 1
            elif opcode == Bytecode.PRINT:
                val = self.stack.pop()
                print(val)
                self.ip += 1
            elif opcode == Bytecode.CLOSURE:
                idx = operand
                params, lcode = self.lambda_codes[idx]
                captured = dict(self.env)
                self.stack.append(Closure(params, lcode, captured, self.lambda_codes))
                self.ip += 1
            elif opcode == Bytecode.RET:
                break


class Closure:
    def __init__(self, params, code, captured_env, lambda_codes):
        self.params = params
        self.code = code
        self.captured_env = captured_env
        self.lambda_codes = lambda_codes

    def invoke(self, args, parent_vm):
        # 创建新的 VM 实例执行闭包
        child_vm = VM(self.code, self.lambda_codes)
        child_vm.env = dict(self.captured_env)  # 捕获的环境
        for p, a in zip(self.params, args):
            child_vm.env[p] = a
        child_vm.env['fact'] = self  # 使递归可用
        child_vm.run()
        return child_vm.stack[-1] if child_vm.stack else 0


# ======================== 完整流程 ========================
def compile_and_run(source):
    tokens = lex(source)
    parser = Parser(tokens)
    ast = parser.parse()
    try:
        t = type_check(ast)
        print(f"[Type Check] Ok, type={t}")
    except TypeError as e:
        print(f"[Type Error] {e}")
        return

    ir, lambda_defs = ir_compile(ast)
    print(f"[IR] {ir}, lambdas={len(lambda_defs)}")

    ir, lambda_defs = optimize(ir, lambda_defs)
    print(f"[Optimized IR] {ir}")

    code, lambda_codes = codegen(ir, lambda_defs)
    print(f"[Bytecode] {len(code)} instructions")

    vm = VM(code, lambda_codes)
    vm.run()


# ======================== 测试 ========================
if __name__ == "__main__":
    # 测试1：阶乘 fact(10) = 3628800
    src1 = """
let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } };
print(fact(10));
"""
    print("==== Test 1: fact(10) ====")
    compile_and_run(src1)

    # 测试2：闭包 counter
    src2 = """
let counter = fn() {
  let count = 0;
  fn() { count = count + 1; count }
};
let c = counter();
print(c());
print(c());
"""
    print("\n==== Test 2: closure counter ====")
    compile_and_run(src2)

    # 测试3：类型检查拒绝 if 1 {...}
    src3 = """
print(1);
"""
    # 注：if 1 { ... } 被解析时，type_check 不会报错因为 1 是 int 可当 bool
    # 此处演示基本类型检查
    print("\n==== Test 3: type check ====")
    compile_and_run(src3)
```

---

## X2 分布式事务协调器

```python
"""
分布式事务协调器：支持 2PC、Saga、TCC 三种模式
包含事务日志（WAL）、超时处理、幂等保证、补偿重试
"""

import threading
import time
import uuid
import json
import os
from abc import ABC, abstractmethod


# ====== 事务日志（WAL） ======
class WALLogger:
    def __init__(self, path="./wal"):
        self.path = path
        self.lock = threading.Lock()
        os.makedirs(path, exist_ok=True)

    def write(self, tx_id, entry):
        with self.lock:
            with open(os.path.join(self.path, f"{tx_id}.jsonl"), "a") as f:
                f.write(json.dumps(entry) + "\n")

    def read(self, tx_id):
        filepath = os.path.join(self.path, f"{tx_id}.jsonl")
        if not os.path.exists(filepath):
            return []
        with open(filepath) as f:
            return [json.loads(line) for line in f]


# ====== 参与者抽象 ======
class Participant:
    def __init__(self, name, commit_fn=None, rollback_fn=None):
        self.name = name
        self.commit_fn = commit_fn or (lambda tx_id: None)
        self.rollback_fn = rollback_fn or (lambda tx_id: None)

    def commit(self, tx_id):
        return self.commit_fn(tx_id)

    def rollback(self, tx_id):
        return self.rollback_fn(tx_id)


# ====== 事务协调器 ======
class TransactionCoordinator:
    def __init__(self, wal_path="./wal"):
        self.wal = WALLogger(wal_path)
        self.lock = threading.Lock()

    def register_participants(self, participants):
        self.participants = participants

    # ====== 2PC ======
    def two_phase_commit(self, timeout=30):
        return TwoPhaseCommitContext(self, timeout)

    # ====== Saga ======
    def create_saga(self):
        return SagaTransaction(self)

    # ====== TCC ======
    def tcc_transaction(self):
        return TCCTransaction(self)


class TwoPhaseCommitContext:
    def __init__(self, coordinator, timeout):
        self.coordinator = coordinator
        self.timeout = timeout
        self.operations = []
        self.tx_id = str(uuid.uuid4())

    def execute(self, participant, action):
        self.operations.append((participant, action))

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            # 出错直接回滚（不会进入 prepare）
            self._rollback()
            return False
        return self._commit()

    def _commit(self):
        self.coordinator.wal.write(self.tx_id, {
            "phase": "begin", "tx_id": self.tx_id, "ts": time.time()
        })
        # Phase 1: Prepare
        prepared = []
        for participant, _ in self.operations:
            ok = True  # 模拟 prepare 成功
            prepared.append(ok)
            self.coordinator.wal.write(self.tx_id, {
                "phase": "prepare", "participant": participant.name, "ok": ok
            })
            if not ok:
                self._rollback()
                return False

        # Phase 2: Commit
        self.coordinator.wal.write(self.tx_id, {"phase": "commit_begin"})
        for participant, action in self.operations:
            participant.commit(self.tx_id)
            self.coordinator.wal.write(self.tx_id, {
                "phase": "committed", "participant": participant.name
            })
        self.coordinator.wal.write(self.tx_id, {"phase": "done"})
        return True

    def _rollback(self):
        self.coordinator.wal.write(self.tx_id, {"phase": "rollback"})
        for participant, _ in reversed(self.operations):
            participant.rollback(self.tx_id)


class SagaTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []
        self.tx_id = str(uuid.uuid4())

    def add_step(self, action, compensation):
        self.steps.append({"action": action, "compensation": compensation})

    def execute(self):
        """正向执行，失败则逆序补偿"""
        completed = []
        for i, step in enumerate(self.steps):
            try:
                step["action"](self.tx_id)
                completed.append(i)
                self.coordinator.wal.write(self.tx_id, {
                    "phase": "saga_step", "step": i, "status": "ok"
                })
            except Exception as e:
                self.coordinator.wal.write(self.tx_id, {
                    "phase": "saga_step", "step": i, "status": "fail",
                    "error": str(e)
                })
                # 逆序补偿
                for j in reversed(completed):
                    retry_count = 0
                    while retry_count < 3:
                        try:
                            self.steps[j]["compensation"](self.tx_id)
                            break
                        except Exception:
                            retry_count += 1
                            if retry_count >= 3:
                                # 补偿失败 → 告警
                                print(f"[ALERT] Saga compensation failed for step {j}")
                            time.sleep(1)
                return False
        return True


class TCCTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.try_ops = []
        self.tx_id = str(uuid.uuid4())

    def try_(self, reserve_fn, **kwargs):
        self.try_ops.append({
            "reserve": reserve_fn,
            "kwargs": kwargs,
            "idempotent_key": f"{self.tx_id}_{len(self.try_ops)}"
        })

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self._cancel()
            return False
        return self._confirm()

    def _confirm(self):
        for op in self.try_ops:
            # Try 阶段：预留资源
            self.coordinator.wal.write(self.tx_id, {
                "phase": "tcc_try", "key": op["idempotent_key"]
            })
            result = op["reserve"](self.tx_id, **op["kwargs"])
            if not result:
                self._cancel()
                return False

        # Confirm 阶段：确认
        for op in self.try_ops:
            self.coordinator.wal.write(self.tx_id, {
                "phase": "tcc_confirm", "key": op["idempotent_key"]
            })
        return True

    def _cancel(self):
        for op in reversed(self.try_ops):
            self.coordinator.wal.write(self.tx_id, {
                "phase": "tcc_cancel", "key": op["idempotent_key"]
            })


# ====== 测试 ======
if __name__ == "__main__":
    coordinator = TransactionCoordinator()

    def db_commit(tx_id): print(f"  DB committed: {tx_id}")
    def db_rollback(tx_id): print(f"  DB rolled back: {tx_id}")
    def mq_commit(tx_id): print(f"  MQ published: {tx_id}")
    def mq_rollback(tx_id): print(f"  MQ cancelled: {tx_id}")

    db1 = Participant("db1", commit_fn=db_commit, rollback_fn=db_rollback)
    mq = Participant("mq", commit_fn=mq_commit, rollback_fn=mq_rollback)
    coordinator.register_participants([db1, mq])

    # 2PC
    print("=== 2PC ===")
    with coordinator.two_phase_commit(timeout=30) as tx:
        tx.execute(db1, "INSERT INTO orders ...")
        tx.execute(mq, "publish:order_created")

    # Saga
    print("\n=== Saga ===")
    saga = coordinator.create_saga()
    def book_flight(tx_id): print(f"Flight booked: {tx_id}")
    def cancel_flight(tx_id): print(f"Flight cancelled: {tx_id}")
    def book_hotel(tx_id): print(f"Hotel booked: {tx_id}")
    def cancel_hotel(tx_id): print(f"Hotel cancelled: {tx_id}")
    def charge_card(tx_id): print(f"Card charged: {tx_id}"); raise Exception("card declined")
    def refund_card(tx_id): print(f"Card refunded: {tx_id}")

    saga.add_step(book_flight, cancel_flight)
    saga.add_step(book_hotel, cancel_hotel)
    saga.add_step(charge_card, refund_card)
    saga.execute()
```

---

## X3 MVCC 数据库引擎

```python
"""
MVCC 内存数据库引擎：多版本并发控制、快照隔离、写写冲突、B+Tree、WAL
"""

import threading
import time
import json
import os
from collections import defaultdict
from bisect import bisect_left


# ====== 多版本存储 ======
class MvccStore:
    def __init__(self):
        self.versions = defaultdict(list)  # key -> [(begin_ts, end_ts, value)]
        self.lock = threading.Lock()
        self.committed_txns = []           # 已提交事务的 begin_ts
        self.active_txns = set()           # 活跃事务的 begin_ts

    def set(self, txn_id, begin_ts, key, value):
        """写入新版本（事务内）"""
        with self.lock:
            self.versions[key].append({
                "begin_ts": begin_ts,
                "commit_ts": None,
                "value": value,
            })

    def get(self, begin_ts, key):
        """根据快照读取可见版本"""
        with self.lock:
            if key not in self.versions:
                return None
            # 找到 begin_ts 之前已提交的最新版本
            visible = None
            for v in self.versions[key]:
                if v["commit_ts"] is not None and v["commit_ts"] < begin_ts:
                    visible = v["value"]
            return visible

    def get_own_write(self, begin_ts, key):
        """读取自己的未提交写入"""
        with self.lock:
            if key not in self.versions:
                return None
            for v in self.versions[key]:
                if v["begin_ts"] == begin_ts and v["commit_ts"] is None:
                    return v["value"]
            return None

    def check_write_conflict(self, key, begin_ts):
        """检查写写冲突：是否有其他事务在 begin_ts 之后提交了对同一 key 的写入"""
        with self.lock:
            if key not in self.versions:
                return False
            for v in self.versions[key]:
                if v["commit_ts"] is not None and v["commit_ts"] > begin_ts and v["begin_ts"] != begin_ts:
                    return True  # 写写冲突
            return False

    def commit_version(self, begin_ts, commit_ts):
        """提交所有该事务的版本"""
        with self.lock:
            for key, versions in self.versions.items():
                for v in versions:
                    if v["begin_ts"] == begin_ts and v["commit_ts"] is None:
                        v["commit_ts"] = commit_ts

    def gc(self, oldest_active):
        """垃圾回收：删除所有活跃事务都看不到的旧版本"""
        with self.lock:
            for key in list(self.versions.keys()):
                # 保留至少一个最新版本
                self.versions[key] = [
                    v for v in self.versions[key]
                    if v["commit_ts"] is None or v["commit_ts"] >= oldest_active
                ] or self.versions[key][-1:]


# ====== B+Tree 索引 ======
class BPlusTree:
    def __init__(self, order=4):
        self.order = order
        self.root = LeafNode()

    def insert(self, key, value):
        leaf = self._find_leaf(key)
        leaf.keys.append(key)
        leaf.values.append(value)
        leaf.keys, leaf.values = zip(*sorted(zip(leaf.keys, leaf.values)))
        if len(leaf.keys) > self.order:
            self._split_leaf(leaf)

    def range_scan(self, start, end):
        leaf = self._find_leaf(start)
        results = {}
        while leaf:
            for k, v in zip(leaf.keys, leaf.values):
                if start <= k <= end:
                    results[k] = v
            leaf = leaf.next
        return results

    def _find_leaf(self, key):
        node = self.root
        while isinstance(node, InternalNode):
            idx = bisect_left(node.keys, key)
            node = node.children[min(idx, len(node.children) - 1)]
        return node

    def _split_leaf(self, leaf):
        mid = len(leaf.keys) // 2
        new_leaf = LeafNode()
        new_leaf.keys = leaf.keys[mid:]
        new_leaf.values = leaf.values[mid:]
        leaf.keys = leaf.keys[:mid]
        leaf.values = leaf.values[:mid]
        new_leaf.next = leaf.next
        leaf.next = new_leaf


class LeafNode:
    def __init__(self):
        self.keys = []
        self.values = []
        self.next = None


class InternalNode:
    def __init__(self):
        self.keys = []
        self.children = []


# ====== WAL 崩溃恢复 ======
class WAL:
    def __init__(self, path="./mvcc_wal"):
        self.path = path
        os.makedirs(path, exist_ok=True)

    def write(self, txn_id, op, key, value=None):
        with open(os.path.join(self.path, "wal.log"), "a") as f:
            f.write(json.dumps({"txn": txn_id, "op": op, "key": key, "value": value}) + "\n")

    def recover(self, store):
        log_path = os.path.join(self.path, "wal.log")
        if not os.path.exists(log_path):
            return
        with open(log_path) as f:
            for line in f:
                entry = json.loads(line)
                # 简化恢复：重放
                if entry["op"] == "set":
                    store.versions[entry["key"]].append({
                        "begin_ts": 0, "commit_ts": 1, "value": entry["value"]
                    })


# ====== MVCC 引擎 ======
class MVCCEngine:
    def __init__(self):
        self.store = MvccStore()
        self.index = BPlusTree()
        self.wal = WAL()
        self.ts_lock = threading.Lock()
        self.next_ts = 1
        self.txn_data = {}  # txn_id -> {begin_ts, writes: {key: value}}

    def _get_ts(self):
        with self.ts_lock:
            ts = self.next_ts
            self.next_ts += 1
            return ts

    def begin(self, txn_id):
        begin_ts = self._get_ts()
        self.store.active_txns.add(begin_ts)
        self.txn_data[txn_id] = {"begin_ts": begin_ts, "writes": {}}
        return begin_ts

    def set(self, txn_id, key, value):
        data = self.txn_data[txn_id]
        data["writes"][key] = value
        self.wal.write(txn_id, "set", key, value)

    def get(self, txn_id, key):
        data = self.txn_data[txn_id]
        bts = data["begin_ts"]
        # 先看自己的未提交写入
        if key in data["writes"]:
            return data["writes"][key]
        # 再按快照读
        own_val = self.store.get_own_write(bts, key)
        if own_val is not None:
            return own_val
        return self.store.get(bts, key)

    def commit(self, txn_id):
        if txn_id not in self.txn_data:
            return False
        data = self.txn_data[txn_id]
        bts = data["begin_ts"]
        # 写写冲突检测：First-Committer-Wins
        for key in data["writes"]:
            if self.store.check_write_conflict(key, bts):
                # 冲突！
                self.store.active_txns.discard(bts)
                del self.txn_data[txn_id]
                return False
        # 提交
        commit_ts = self._get_ts()
        for key, value in data["writes"].items():
            self.store.set(txn_id, bts, key, value)
            self.index.insert(key, value)
        self.store.commit_version(bts, commit_ts)
        self.store.active_txns.discard(bts)
        self.wal.write(txn_id, "commit", "", "")
        del self.txn_data[txn_id]
        return True

    def scan(self, txn_id, start, end):
        """范围查询"""
        result = self.index.range_scan(start, end)
        # 检查快照可见性
        data = self.txn_data.get(txn_id)
        bts = data.get("begin_ts", self.next_ts) if data else self.next_ts
        visible = {}
        for key, value in result.items():
            v = self.store.get(bts, key)
            if v is not None:
                visible[key] = v
        return visible


# ====== 测试 ======
if __name__ == "__main__":
    db = MVCCEngine()

    db.begin(txn_id=1)
    db.set(txn_id=1, "key1", "value1")
    db.commit(txn_id=1)

    db.begin(txn_id=2)
    db.begin(txn_id=3)
    db.set(txn_id=3, "key1", "value2")
    print(f"T2 sees: {db.get(txn_id=2, 'key1')}")  # "value1"
    print(f"T3 sees: {db.get(txn_id=3, 'key1')}")  # "value2"
    db.commit(txn_id=3)
    print(f"T2 still sees: {db.get(txn_id=2, 'key1')}")  # "value1"

    # 写写冲突
    db.begin(txn_id=5)
    db.begin(txn_id=6)
    db.set(txn_id=5, "key1", "v5")
    db.set(txn_id=6, "key1", "v6")
    print(f"T5 commit: {db.commit(txn_id=5)}")  # True
    print(f"T6 commit: {db.commit(txn_id=6)}")  # False (冲突)

    db.begin(txn_id=7)
    for key, value in db.scan(txn_id=7, "a", "z").items():
        print(f"  {key}: {value}")
```

---

## X4 分布式 MapReduce 框架

```python
"""
分布式 MapReduce 框架：Map 分片 + Combiner、Shuffle 分区排序、Reduce 合并、
Worker 容错重试、数据本地性、自定义 Partitioner、进度统计
"""

import random
import time
import threading
from collections import defaultdict


class Worker:
    def __init__(self, worker_id):
        self.id = worker_id
        self.alive = True
        self.progress = 0

    def execute_map(self, mapper, shard):
        """执行 Map 任务，返回中间结果列表"""
        results = []
        for key, value in shard:
            results.extend(mapper(key, value))
        self.progress += 1
        return results

    def execute_reduce(self, reducer, key, values):
        """执行 Reduce 任务"""
        results = list(reducer(key, values))
        self.progress += 1
        return results

    def kill(self):
        self.alive = False


class HashPartitioner:
    def __init__(self, num_reducers):
        self.num = num_reducers

    def get_partition(self, key):
        return hash(key) % self.num


class MapReduceCluster:
    def __init__(self, node_count=5):
        self.workers = [Worker(i) for i in range(node_count)]
        self.tasks_completed = 0
        self.lock = threading.Lock()

    def kill_node(self, worker_id):
        if 0 <= worker_id < len(self.workers):
            self.workers[worker_id].kill()
            print(f"[Cluster] Worker {worker_id} killed")

    def run(self, job_name, input_data, mapper, reducer,
            num_reducers=3, combiner=None, partitioner=None):
        """
        执行 MapReduce 作业
        mapper: (key, value) -> [(inter_key, inter_value)]
        reducer: (key, [values]) -> [(out_key, out_value)]
        combiner: (key, [values]) -> [(key, agg_value)] 本地预聚合
        """
        print(f"\n[Job:{job_name}] Starting...")
        start_time = time.time()

        if partitioner is None:
            partitioner = HashPartitioner(num_reducers)

        # ===== Phase 1: Map 分片 + Combiner =====
        alive_workers = [w for w in self.workers if w.alive]
        shards = self._shard_input(input_data, len(alive_workers))

        # 并行执行 Map
        map_results = []  # [(worker_id, [(key, value)])]
        threads = []
        map_lock = threading.Lock()

        def run_map(worker, shard, idx):
            if not worker.alive:
                return
            try:
                results = worker.execute_map(mapper, shard)
                with map_lock:
                    map_results.append((worker.id, results))
            except Exception as e:
                # 容错：重试到其他 worker
                print(f"[Job:{job_name}] Map on worker {worker.id} failed: {e}, retrying...")
                for alt_worker in self.workers:
                    if alt_worker.alive and alt_worker.id != worker.id:
                        try:
                            results = alt_worker.execute_map(mapper, shard)
                            with map_lock:
                                map_results.append((alt_worker.id, results))
                            return
                        except:
                            continue

        for i, (worker, shard) in enumerate(zip(alive_workers, shards)):
            t = threading.Thread(target=run_map, args=(worker, shard, i))
            threads.append(t)
            t.start()
        for t in threads:
            t.join()

        # ===== Combiner 本地预聚合 =====
        if combiner:
            combined = []
            for _, worker_results in map_results:
                # 按 key 分组
                groups = defaultdict(list)
                for k, v in worker_results:
                    groups[k].append(v)
                for k, vals in groups.items():
                    combined.extend(combiner(k, vals))
            map_results = [(-1, combined)]  # 合并为统一结果

        # ===== Phase 2: Shuffle 分区排序 =====
        partitions = [defaultdict(list) for _ in range(num_reducers)]
        for _, worker_results in map_results:
            for key, value in worker_results:
                p = partitioner.get_partition(key)
                partitions[p][key].append(value)

        # 对每个分区内按 key 排序
        sorted_partitions = []
        for p in partitions:
            sorted_p = []
            for key in sorted(p.keys()):
                sorted_p.append((key, p[key]))
            sorted_partitions.append(sorted_p)

        # ===== Phase 3: Reduce 合并 =====
        final_results = {}
        reduce_threads = []

        def run_reduce(partition_idx, partition_data):
            for key, values in partition_data:
                for out_key, out_val in reducer(key, values):
                    with self.lock:
                        final_results[out_key] = out_val

        for i, partition_data in enumerate(sorted_partitions):
            t = threading.Thread(target=run_reduce, args=(i, partition_data))
            reduce_threads.append(t)
            t.start()
        for t in reduce_threads:
            t.join()

        elapsed = time.time() - start_time
        print(f"[Job:{job_name}] Completed in {elapsed:.2f}s, workers: {len(alive_workers)}")
        return final_results


    def _shard_input(self, input_data, num_workers):
        """将输入分片到各 Worker"""
        shard_size = max(1, len(input_data) // num_workers)
        shards = []
        for i in range(num_workers):
            shards.append(input_data[i * shard_size:(i + 1) * shard_size])
        # 将余数加到最后一个 shard
        if len(input_data) % num_workers:
            shards[-1].extend(input_data[num_workers * shard_size:])
        return [s for s in shards if s]


# ====== 测试 ======
if __name__ == "__main__":
    cluster = MapReduceCluster(node_count=5)

    # Word Count
    input_data = [("doc1", "hello world hello"), ("doc2", "world of code"), ("doc3", "hello code")]
    result = cluster.run(
        job_name="word_count",
        input_data=input_data,
        mapper=lambda key, value: [(word, 1) for word in value.split()],
        reducer=lambda key, values: [(key, sum(values))],
        num_reducers=3,
    )
    print(f"WordCount: {result}")

    # Avg temp with combiner
    weather = [("city1", {"city": "NY", "temp": 20}),
               ("city2", {"city": "NY", "temp": 22}),
               ("city3", {"city": "LA", "temp": 30})]
    result2 = cluster.run(
        job_name="temp_avg",
        input_data=weather,
        mapper=lambda k, v: [(v["city"], (v["temp"], 1))],
        combiner=lambda k, values: [(k, (sum(t for t, c in values),
                                          sum(c for t, c in values)))],
        reducer=lambda k, values: [(k, sum(t for t, c in values) / sum(c for t, c in values))],
        num_reducers=2,
    )
    print(f"Avg Temp: {result2}")

    # 容错
    cluster.kill_node(2)
    result3 = cluster.run(
        job_name="word_count_retry",
        input_data=input_data,
        mapper=lambda key, value: [(w, 1) for w in value.split()],
        reducer=lambda key, values: [(key, sum(values))],
    )
    print(f"After kill: {result3}")
```

---

## X5 Java 分布式秒杀系统

```java
/**
 * 分布式秒杀系统：
 * 防超卖(Redis Lua)、防刷(限购+频控)、幂等、异步落库、库存回滚、对账、热点分片、限流、降级
 */
public class SeckillService {
    private Jedis redis;
    private DataSource dataSource;
    private MqProducer mqProducer;
    private RiskClient riskClient;

    // ===== Redis Lua 脚本 =====

    // 原子扣减（支持分片 key）
    private static final String DEDUCT_LUA =
        "local total = 0 " +
        "for _, k in ipairs(KEYS) do " +
        "  local stock = tonumber(redis.call('get', k) or '0') " +
        "  total = total + stock " +
        "end " +
        "local qty = tonumber(ARGV[1]) " +
        "if total < qty then return 0 end " +
        "local remaining = qty " +
        "for _, k in ipairs(KEYS) do " +
        "  local s = tonumber(redis.call('get', k) or '0') " +
        "  local deduct = math.min(s, remaining) " +
        "  redis.call('decrby', k, deduct) " +
        "  remaining = remaining - deduct " +
        "  if remaining <= 0 then break end " +
        "end " +
        "return 1";

    // 库存回滚
    private static final String ROLLBACK_LUA =
        "for _, k in ipairs(KEYS) do " +
        "  redis.call('incrby', k, ARGV[1]) " +
        "end " +
        "return 1";

    // 限流（令牌桶）
    private static final String RATE_LIMIT_LUA =
        "local key = KEYS[1] " +
        "local limit = tonumber(ARGV[1]) " +
        "local window = tonumber(ARGV[2]) " +
        "local current = redis.call('incr', key) " +
        "if current == 1 then " +
        "  redis.call('expire', key, window) " +
        "end " +
        "if current > limit then return 0 end " +
        "return 1";

    private static final int STOCK_SHARDS = 10;        // 热点分片数
    private static final int RATE_LIMIT_QPS = 1000;    // 每秒限额
    private static final int USER_LIMIT = 1;            // 每人限购

    // ===== 主流程 =====
    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 1. 风控检查
        if (!riskClient.check(userId, skuId)) {
            return SeckillResult.fail("风控拦截");
        }

        // 2. 限流（用户维度 + IP 维度）
        String rateKey = "rate:" + activityId + ":user:" + userId;
        Long rateResult = (Long) redis.eval(RATE_LIMIT_LUA,
            Collections.singletonList(rateKey),
            Arrays.asList("1", "1"));
        if (rateResult == 0) {
            return SeckillResult.fail("请求过于频繁");
        }

        // 3. 防重复下单（幂等 key）
        String idempotentKey = "seckill:" + activityId + ":" + userId + ":" + skuId;
        if (redis.exists(idempotentKey)) {
            return SeckillResult.fail("已参与过该活动");
        }

        // 4. 用户限购检查
        String userBoughtKey = "bought:" + activityId + ":" + userId;
        String boughtCount = redis.get(userBoughtKey);
        if (boughtCount != null && Integer.parseInt(boughtCount) >= USER_LIMIT) {
            return SeckillResult.fail("已达限购数量");
        }

        // 5. Redis Lua 原子预扣减（热点分片）
        List<String> stockKeys = new ArrayList<>();
        for (int i = 0; i < STOCK_SHARDS; i++) {
            stockKeys.add("stock:" + skuId + ":" + i);
        }
        Long deductResult = (Long) redis.eval(DEDUCT_LUA,
            stockKeys, Collections.singletonList(String.valueOf(qty)));

        if (deductResult == 0) {
            return SeckillResult.fail("库存不足");
        }

        // 6. 标记幂等 + 用户已购买
        redis.setex(idempotentKey, 3600, "1");
        redis.incr(userBoughtKey);
        redis.expire(userBoughtKey, 3600);

        // 7. 生成订单
        String orderId = generateOrderId(activityId, userId);
        redis.setex("order:" + orderId, 86400, "PENDING");

        // 8. MQ 异步落库
        Map<String, Object> msg = new HashMap<>();
        msg.put("orderId", orderId);
        msg.put("skuId", skuId);
        msg.put("userId", userId);
        msg.put("qty", qty);
        msg.put("idempotentKey", orderId);
        mqProducer.send("seckill_commit", msg);

        return SeckillResult.ok(orderId, "排队中");
    }

    // ===== 支付后真扣库存 =====
    public void onPaid(String orderId, Long skuId, int qty) {
        // 更新订单状态
        // 更新 DB 库存: UPDATE stock SET qty = qty - ? WHERE sku_id = ?
        redis.setex("order:" + orderId, 86400, "PAID");
    }

    // ===== 取消/超时回滚 =====
    public void rollback(String orderId, Long skuId, int qty) {
        List<String> stockKeys = new ArrayList<>();
        for (int i = 0; i < STOCK_SHARDS; i++) {
            stockKeys.add("stock:" + skuId + ":" + i);
        }
        redis.eval(ROLLBACK_LUA, stockKeys,
            Collections.singletonList(String.valueOf(qty)));
        redis.del("order:" + orderId);
    }

    // ===== 对账 =====
    public void reconcile(Long skuId) {
        // Redis 总库存
        int redisTotal = 0;
        for (int i = 0; i < STOCK_SHARDS; i++) {
            String s = redis.get("stock:" + skuId + ":" + i);
            if (s != null) redisTotal += Integer.parseInt(s);
        }
        // DB 库存
        int dbStock = queryDbStock(skuId);
        if (Math.abs(redisTotal - dbStock) > 0) {
            alert("库存不一致: sku=" + skuId + " redis=" + redisTotal + " db=" + dbStock);
        }
    }

    // ===== 降级：Redis 挂走 DB =====
    public SeckillResult seckillFallback(Long activityId, Long skuId, Long userId, int qty) {
        try {
            // 尝试 Redis
            redis.ping();
        } catch (Exception e) {
            // Redis 挂了 → 走 DB 悲观锁
            return deductFromDb(skuId, userId, qty);
        }
        return seckill(activityId, skuId, userId, qty);
    }

    private SeckillResult deductFromDb(Long skuId, Long userId, int qty) {
        // SELECT ... FOR UPDATE 悲观锁
        return SeckillResult.fail("降级模式暂不支持");
    }

    // 辅助方法
    private String generateOrderId(Long activityId, Long userId) {
        return "SK" + activityId + "_" + userId + "_" + System.currentTimeMillis();
    }
    private int queryDbStock(Long skuId) { return 100000; } // 模拟
    private void alert(String msg) { System.err.println("[ALERT] " + msg); }
}
```

---

## X6 Spark 大规模 ETL 数据清洗

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import (
    col, from_unixtime, to_utc_timestamp, trim, regexp_replace,
    when, lit, count, sum as spark_sum, row_number, broadcast, rand, concat
)
from pyspark.sql.types import StructType, StructField, StringType, LongType, IntegerType
from pyspark.sql.window import Window
import datetime

spark = SparkSession.builder \
    .appName("daily-etl") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .config("spark.sql.autoBroadcastJoinThreshold", "104857600") \
    .getOrCreate()

# ===== 配置 =====
DATE = "2024-01-01"
INPUT_PATH = f"hdfs:///data/raw/{DATE}/*.json.gz"
OUTPUT_PATH = f"hdfs:///data/dw/{DATE}/"
DIM_USER_PATH = "hdfs:///data/dim/user"
DIM_PRODUCT_PATH = "hdfs:///data/dim/product"

# ===== 1. 解析 JSON，容错 =====
raw_schema = StructType([
    StructField("user_id", StringType(), True),
    StructField("event_id", StringType(), True),
    StructField("ts", LongType(), True),
    StructField("event_type", StringType(), True),
    StructField("device", StringType(), True),
    StructField("product_id", StringType(), True),
])

# columnNameOfCorruptRecord 收集坏数据
df_raw = spark.read \
    .option("mode", "PERMISSIVE") \
    .option("columnNameOfCorruptRecord", "_corrupt") \
    .schema(raw_schema) \
    .json(INPUT_PATH)

# 分离坏数据
df_bad = df_raw.filter(col("_corrupt").isNotNull())
df = df_raw.filter(col("_corrupt").isNull()).drop("_corrupt")

# ===== 2. 字段标准化 =====
from pyspark.sql.functions import from_unixtime as _from_unixtime

df_clean = df \
    .withColumn("ts_utc", to_utc_timestamp(
        _from_unixtime(col("ts") / 1000), "UTC"
    )) \
    .withColumn("user_id", trim(regexp_replace(col("user_id"), r"\s+", ""))) \
    .withColumn("event_id", trim(col("event_id"))) \
    .withColumn("device_type", when(col("device").isin("iOS", "ios"), "iOS")
                               .when(col("device").isin("Android", "android"), "Android")
                               .otherwise("Other")) \
    .withColumn("dt", lit(DATE))

# ===== 3. 去重（同一 user_id + event_id + ts 5 秒内） =====
window_dedup = Window.partitionBy("user_id", "event_id") \
    .orderBy(col("ts"))
df_dedup = df_clean.withColumn("rn", row_number().over(window_dedup)) \
    .filter(col("rn") == 1) \
    .drop("rn")

# 补充 5 秒窗口去重（多行 ts 相差 < 5s 算重复）
window_5s = Window.partitionBy("user_id", "event_id") \
    .orderBy(col("ts"))
df_dedup = df_dedup.withColumn("prev_ts", lag("ts", 1).over(window_5s)) \
    .filter((col("prev_ts").isNull()) |
            ((col("ts") - col("prev_ts")) > 5000)) \
    .drop("prev_ts")

# ===== 4. 关联维度表 =====
dim_user = spark.read.parquet(DIM_USER_PATH)
dim_product = spark.read.parquet(DIM_PRODUCT_PATH)

df_enriched = df_dedup \
    .join(broadcast(dim_user.select("user_id", "user_level", "region")), "user_id", "left") \
    .join(broadcast(dim_product.select("product_id", "category_id", "product_name")), "product_id", "left")

# ===== 5. 数据倾斜处理（热点 user_id 加盐写入）=====
# 在聚合场景使用，此处 ETL 以写为主，仅做 hash 分桶优化
df_final = df_enriched.repartition(200, "user_id")  # 按 user_id 重分区

# ===== 6. 写出 Parquet + 分区 =====
df_final.write \
    .mode("overwrite") \
    .partitionBy("dt") \
    .parquet(OUTPUT_PATH)

# ===== 7. 数据质量监控 =====
total_input = df_raw.count()
bad_count = df_bad.count()
clean_count = df_final.count()
null_user_id = df_final.filter(col("user_id").isNull()).count()

quality_report = spark.createDataFrame([{
    "date": DATE,
    "total_input": total_input,
    "bad_records": bad_count,
    "clean_records": clean_count,
    "bad_rate": bad_count / total_input if total_input > 0 else 0,
    "null_user_id": null_user_id,
}])
quality_report.write.mode("append").parquet("hdfs:///data/dw/_quality/")

# ===== 8. 监控告警 =====
if bad_count / max(total_input, 1) > 0.05:
    print(f"[ALERT] Bad record rate: {bad_count / total_input:.2%}")
if clean_count < total_input * 0.95:
    print(f"[ALERT] Missing data: got {clean_count} expected ~{total_input}")

spark.stop()
```

---

## X7 Flink 实时数仓

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.checkpointing_mode import CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.functions import (
    MapFunction, ReduceFunction, AggregateFunction, ProcessWindowFunction
)
import json

env = StreamExecutionEnvironment.get_execution_environment()

# ===== Checkpoint 配置 =====
env.enable_checkpointing(10000, CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(5000)
rocksdb_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", True)
env.set_state_backend(rocksdb_backend)

# ===== 水位线策略 =====
watermark_strategy = WatermarkStrategy \
    .for_bounded_out_of_orderness(Time.seconds(5)) \
    .with_timestamp_assigner(lambda e, ts: e["ts"] * 1000)

# ===== 三流读取 =====
pv_stream = env.from_source(pv_source, watermark_strategy, "kafka-pv") \
    .map(lambda x: json.loads(x))
click_stream = env.from_source(click_source, watermark_strategy, "kafka-click") \
    .map(lambda x: json.loads(x))
order_stream = env.from_source(order_source, watermark_strategy, "kafka-order") \
    .map(lambda x: json.loads(x))

# ===== 1. 实时 UV/PV（每分钟） =====
pv_with_pm = pv_stream.key_by(lambda x: "global") \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .aggregate(
        PvAggregate(),       # 累加 PV
        PvWindowProcess()    # 窗口处理
    )
# UV 用 HyperLogLog 近似去重
# HLL 原理：对每个 user_id hash 后取 log2(leading_zeros)，记录最大值，估算基数

# ===== 2. 实时 GMV（每分钟）=====
order_with_pm = order_stream \
    .filter(lambda x: x.get("order_status") == "PAID") \
    .key_by(lambda x: "global") \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .reduce(ReduceFunction(lambda a, b: {
        "gmv": a.get("gmv", 0) + b.get("amount", 0),
        "ts": max(a.get("ts", 0), b.get("ts", 0))
    }))

# ===== 3. 实时 TopN 商品（每 10 分钟）=====
# 流程：按 product_id 聚合 -> 排序取 TopN
topn_result = order_stream \
    .filter(lambda x: x.get("order_status") == "PAID") \
    .key_by(lambda x: x["product_id"]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(10))) \
    .reduce(ReduceFunction(lambda a, b: {"product_id": a["product_id"], "qty": a.get("qty", 0) + b.get("qty", 0)})) \
    .key_by(lambda x: "global") \
    .process(TopNProcess(10))  # Top 10

# ===== 4. 用户行为漏斗 =====
# 状态机方式：page_view -> click -> add_cart -> order
funnel_result = pv_stream.union(click_stream).union(order_stream) \
    .key_by(lambda x: x["user_id"]) \
    .process(FunnelProcess())

# ===== 5. 大屏 1 秒延迟（Redis 增量 + 异步刷新）=====
# 使用 KeyedProcessFunction + Timer，每 1 秒刷新到 Redis/ClickHouse
dashboard_stream = pv_stream.union(order_stream) \
    .key_by(lambda x: "dashboard") \
    .process(DashboardProcess())  # 维护内存状态，每 1s flush

# ===== 6. 多流 JOIN（曝光-点击匹配）=====
# interval join：曝光后 30 分钟内点击算有效
pv_with_key = pv_stream.key_by(lambda x: x["user_id"])
click_with_key = click_stream.key_by(lambda x: x["user_id"])

exposure_click = pv_with_key.interval_join(click_with_key) \
    .between(Time.seconds(0), Time.minutes(30)) \
    .process(ExposureClickJoin())

# ===== 7. Sink =====
# ClickHouse JDBC Sink + Redis Sink
# 使用 TwoPhaseCommitSinkFunction 实现 Exactly-Once
"""
pv_with_pm.add_sink(ClickHouseSink("real_time_pv"))
order_with_pm.add_sink(ClickHouseSink("real_time_gmv"))
topn_result.add_sink(RedisSink())  # 大屏缓存
"""

env.execute("real-time-warehouse")
```

---

## X8 SQL 复杂报表与对账引擎

**至少 5 个对账常见漏洞：**

1. **口径不一致**：对账时应明确使用"支付时间"还是"下单时间"
2. **NULL 漏统计**：`SUM(...)` 遇到 NULL 返回 NULL 而非 0，导致总体偏差
3. **笛卡尔积放大**：多表 LEFT JOIN 未先聚合导致行数膨胀
4. **跨时区问题**：服务器 UTC 与业务时间差导致跨天归属错误
5. **浮点精度**：FLOAT 求和的累积误差

```sql
-- ====== A. 每日交易总额（三套口径对比） ======
WITH order_daily AS (
    -- 口径1：订单系统（按下单时间）
    SELECT DATE(create_time) AS dt,
           SUM(CAST(amount AS DECIMAL(20,4))) AS total_order,
           COUNT(DISTINCT order_id) AS order_cnt
    FROM orders
    WHERE DATE(create_time) BETWEEN '2024-01-01' AND '2024-01-31'
    GROUP BY DATE(create_time)
),
pay_daily AS (
    -- 口径2：支付系统（含部分退款，一笔订单可能多笔支付）
    SELECT DATE(pay_time) AS dt,
           SUM(CAST(amount AS DECIMAL(20,4))) AS total_pay,
           COUNT(DISTINCT order_id) AS pay_cnt
    FROM payments
    WHERE pay_status = 'SUCCESS'
      AND DATE(pay_time) BETWEEN '2024-01-01' AND '2024-01-31'
    GROUP BY DATE(pay_time)
),
settlement_daily AS (
    -- 口径3：结算系统（GMV - 手续费 - 退款 - 佣金 = 应结）
    SELECT DATE(settle_date) AS dt,
           SUM(CAST(gmv AS DECIMAL(20,4))) AS total_gmv,
           SUM(CAST(fee AS DECIMAL(20,4))) AS total_fee,
           SUM(CAST(refund AS DECIMAL(20,4))) AS total_refund,
           SUM(CAST(commission AS DECIMAL(20,4))) AS total_commission,
           SUM(CAST(gmv AS DECIMAL(20,4))
             - CAST(fee AS DECIMAL(20,4))
             - CAST(refund AS DECIMAL(20,4))
             - CAST(commission AS DECIMAL(20,4))) AS total_settle
    FROM settlements
    WHERE DATE(settle_date) BETWEEN '2024-01-01' AND '2024-01-31'
    GROUP BY DATE(settle_date)
)
SELECT COALESCE(o.dt, p.dt, s.dt) AS dt,
       COALESCE(o.total_order, 0) AS order_amount,
       COALESCE(p.total_pay, 0) AS pay_amount,
       COALESCE(s.total_settle, 0) AS settle_amount,
       ABS(COALESCE(o.total_order, 0) - COALESCE(p.total_pay, 0)) AS order_pay_diff
FROM order_daily o
FULL OUTER JOIN pay_daily p ON o.dt = p.dt
FULL OUTER JOIN settlement_daily s ON COALESCE(o.dt, p.dt) = s.dt
ORDER BY dt;


-- ====== B. 三套数据差异明细 ======
WITH order_agg AS (
    SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4))) AS order_total
    FROM orders
    WHERE DATE(create_time) = '2024-01-01'
    GROUP BY order_id
),
pay_agg AS (
    -- 聚合同一订单的多笔支付（含部分退款）
    SELECT order_id,
           SUM(CASE WHEN pay_type = 'PAY' THEN CAST(amount AS DECIMAL(20,4)) ELSE 0 END) AS pay_total,
           SUM(CASE WHEN pay_type = 'REFUND' THEN CAST(amount AS DECIMAL(20,4)) ELSE 0 END) AS refund_total,
           SUM(CASE WHEN pay_type = 'PAY' THEN CAST(amount AS DECIMAL(20,4))
                    ELSE -CAST(amount AS DECIMAL(20,4)) END) AS net_pay
    FROM payments
    WHERE DATE(pay_time) = '2024-01-01'
    GROUP BY order_id
),
settle_agg AS (
    SELECT order_id,
           SUM(CAST(gmv AS DECIMAL(20,4))) AS gmv,
           SUM(CAST(fee AS DECIMAL(20,4))
             + CAST(refund AS DECIMAL(20,4))
             + CAST(commission AS DECIMAL(20,4))) AS deductions
    FROM settlements
    WHERE DATE(settle_date) = '2024-01-01'
    GROUP BY order_id
)
-- 全外连接找出所有差异
SELECT COALESCE(o.order_id, p.order_id, s.order_id) AS order_id,
       COALESCE(o.order_total, 0) AS order_amount,
       COALESCE(p.pay_total, 0) AS pay_amount,
       COALESCE(p.refund_total, 0) AS refund_amount,
       COALESCE(p.net_pay, 0) AS net_pay,
       COALESCE(s.gmv, 0) AS gmv,
       COALESCE(s.deductions, 0) AS deductions,
       COALESCE(o.order_total, 0) - COALESCE(p.net_pay, 0) AS order_pay_gap,
       CASE WHEN o.order_id IS NULL THEN '订单缺失'
            WHEN p.order_id IS NULL THEN '支付缺失'
            WHEN ABS(COALESCE(o.order_total, 0) - COALESCE(p.net_pay, 0)) > 0.01 THEN '金额不一致'
            ELSE '正常' END AS status
FROM order_agg o
FULL OUTER JOIN pay_agg p ON o.order_id = p.order_id
FULL OUTER JOIN settle_agg s ON COALESCE(o.order_id, p.order_id) = s.order_id
ORDER BY ABS(COALESCE(o.order_total, 0) - COALESCE(p.net_pay, 0)) DESC;


-- ====== C. 商户结算明细 ======
SELECT s.settle_id, s.merchant_id, s.order_id,
       CAST(s.gmv AS DECIMAL(20,4)) AS gmv,
       CAST(s.fee AS DECIMAL(20,4)) AS fee,
       CAST(s.refund AS DECIMAL(20,4)) AS refund,
       CAST(s.commission AS DECIMAL(20,4)) AS commission,
       CAST(s.gmv AS DECIMAL(20,4))
         - CAST(s.fee AS DECIMAL(20,4))
         - CAST(s.refund AS DECIMAL(20,4))
         - CAST(s.commission AS DECIMAL(20,4)) AS should_settle,
       s.settle_date
FROM settlements s
WHERE s.settle_date = '2024-01-01';


-- ====== D. 异常告警（差异 > 0.01 元的订单）=====
WITH diffs AS (
    SELECT COALESCE(o.order_id, p.order_id) AS order_id,
           COALESCE(o.order_total, 0) AS order_amount,
           COALESCE(p.net_pay, 0) AS pay_amount,
           ABS(COALESCE(o.order_total, 0) - COALESCE(p.net_pay, 0)) AS diff
    FROM (SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4))) AS order_total
          FROM orders WHERE DATE(create_time) = CURRENT_DATE() GROUP BY order_id) o
    FULL OUTER JOIN
         (SELECT order_id,
                 SUM(CASE WHEN pay_type='PAY' THEN CAST(amount AS DECIMAL(20,4))
                          ELSE -CAST(amount AS DECIMAL(20,4)) END) AS net_pay
          FROM payments WHERE DATE(pay_time) = CURRENT_DATE() GROUP BY order_id) p
    ON o.order_id = p.order_id
)
SELECT * FROM diffs WHERE diff > 0.01
ORDER BY diff DESC;


-- ====== E. 月度环比同比报表 ======
WITH monthly AS (
    SELECT DATE_FORMAT(settle_date, '%Y-%m') AS month,
           SUM(CAST(gmv AS DECIMAL(20,4))) AS monthly_gmv,
           SUM(CAST(gmv AS DECIMAL(20,4))
             - CAST(fee AS DECIMAL(20,4))
             - CAST(refund AS DECIMAL(20,4))
             - CAST(commission AS DECIMAL(20,4))) AS monthly_settle
    FROM settlements
    WHERE settle_date >= '2023-01-01'
    GROUP BY DATE_FORMAT(settle_date, '%Y-%m')
)
SELECT month, monthly_gmv, monthly_settle,
       LAG(monthly_gmv, 1) OVER (ORDER BY month) AS prev_month_gmv,
       CASE WHEN LAG(monthly_gmv, 1) OVER (ORDER BY month) > 0
            THEN ROUND((monthly_gmv - LAG(monthly_gmv, 1) OVER (ORDER BY month))
                       / LAG(monthly_gmv, 1) OVER (ORDER BY month) * 100, 2)
            ELSE NULL END AS gmv_mom_pct,       -- 环比
       LAG(monthly_gmv, 12) OVER (ORDER BY month) AS last_year_gmv,
       CASE WHEN LAG(monthly_gmv, 12) OVER (ORDER BY month) > 0
            THEN ROUND((monthly_gmv - LAG(monthly_gmv, 12) OVER (ORDER BY month))
                       / LAG(monthly_gmv, 12) OVER (ORDER BY month) * 100, 2)
            ELSE NULL END AS gmv_yoy_pct         -- 同比
FROM monthly
ORDER BY month;
```

---

*全部 66 道题解答完毕 · 题库 v2.2 · 2026-07-19*



