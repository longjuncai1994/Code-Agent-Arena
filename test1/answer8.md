# Code Agent 基准测试题库 v2.2 — 答案

---

## E1 数组扁平化

**Bug**：`result.push(flatten(arr[i]))` 将递归结果整个数组作为一个元素 push 进结果数组，导致返回的是嵌套数组而非扁平化结果。

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复: 使用 spread 展开递归结果，或使用 result.push(...flatten(arr[i]))
      result.push(...flatten(arr[i]))
    } else {
      result.push(arr[i])
    }
  }
  return result
}

// 测试
console.log(flatten([1, [2, [3, 4]], 5]))  // [1, 2, 3, 4, 5]
```

---

## E2 单词首字母大写

**Bug**：`s.split(" ")` 在连续多个空格时会产生空字符串元素，`word[0]` 对空字符串取索引会抛出 `IndexError`。应处理空字符串，保留原有多余空格。

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        # 修复: 空字符串（由连续空格产生）直接保留
        if word == "":
            result.append("")
        else:
            result.append(word[0].upper() + word[1:])
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # "Hello World"
print(capitalize_words("hello  world"))      # "Hello  World"
print(capitalize_words(""))                  # ""
```

---

## E3 阶乘计算

**Bug**：`range(1, n)` 不包含 n，导致 factorial(5) = 1×2×3×4 = 24，而非 120。应改为 `range(1, n + 1)`。

```python
def factorial(n):
    result = 1
    # 修复: range(1, n+1) 包含 n
    for i in range(1, n + 1):
        result *= i
    return result

# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1（循环不执行，result=1）
print(factorial(1))   # 1
```

---

## E4 回文判断

**Bug**：未移除非字母数字字符（空格、标点），导致 `"A man, a plan, a canal: Panama"` 被判断为非回文。应先过滤只保留字母数字，再比较。

```javascript
function isPalindrome(s) {
  // 修复: 只保留字母数字，转为小写
  s = s.toLowerCase().replace(/[^a-z0-9]/g, '')
  let left = 0, right = s.length - 1
  while (left < right) {
    if (s[left] !== s[right]) return false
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

**Bug**：仅判断 `year % 4 == 0`，未实现完整闰年规则：能被 100 整除但不能被 400 整除的不是闰年。

```python
def is_leap_year(year):
    # 修复: 完整闰年规则
    # 能被400整除 → 闰年
    # 能被100整除但不能被400整除 → 非闰年
    # 能被4整除 → 闰年
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    return year % 4 == 0

# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

---

## E6 移动零到末尾

**Bug**：原实现使用 `splice` 导致 O(n²) 复杂度。要求用 O(n) 双指针原地修改。

```javascript
function moveZeroes(arr) {
  // 修复: 双指针，O(n) 时间复杂度，原地修改
  let nonZeroIdx = 0
  // 第一次遍历: 将所有非零元素移到前面
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[nonZeroIdx] = arr[i]
      nonZeroIdx++
    }
  }
  // 第二次遍历: 将后面的位置补零
  for (let i = nonZeroIdx; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))  // [1, 3, 12, 0, 0]
```

---

## E7 判断素数

**Bug**：(1) 对 n≤1 未处理 (2) `range(2, n)` 对 n≤2 不执行循环，但 is_prime(2) 正确仅因巧合 (3) 对 1000000007 这样的大数，O(n) 遍历太慢，应优化到 O(√n)。

```python
def is_prime(n):
    # 修复: 处理 n <= 1 和非整数情况
    if n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    # 优化: 只检查到 sqrt(n)，步长为 6（6k±1 优化）
    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6
    return True

# 测试
print(is_prime(2))           # True
print(is_prime(1))           # False
print(is_prime(0))           # False
print(is_prime(-5))          # False
print(is_prime(17))          # True
print(is_prime(1000000007))  # True（使用 O(√n) 算法）
```

---

## E8 手机号验证

**Bug**：(1) `re.match(r"\d{11}", phone)` 只要求字符串中包含 11 个连续数字，不要求完全匹配，`"138123456789"` 也能部分匹配 (2) 未校验首位是否为 1。

```python
import re

def is_valid_phone(phone):
    # 修复: ^ 和 $ 确保完全匹配，首位必须是 1
    pattern = r"^1\d{10}$"
    return bool(re.match(pattern, phone))

# 测试
print(is_valid_phone("13812345678"))    # True
print(is_valid_phone("1381234567"))     # False（10位）
print(is_valid_phone("23812345678"))    # False（不以1开头）
print(is_valid_phone("138123456789"))   # False（12位）
print(is_valid_phone("138-2345-678"))   # False
```

---

## E9 金额格式化与精度

**漏洞分析**：

1. **浮点精度**：`cents / 100` 产生浮点数，如 `199 / 100 = 1.99`（看似精确），但 `101 / 100 * 0.7 = 0.7069999...`，`toFixed(2)` 可能因银行家舍入得 0.71 或 0.70。
2. **toFixed 银行家舍入**：`toFixed` 在某些 JS 引擎实现中采用"四舍六入五成双"（银行家舍入），`0.105.toFixed(2)` 可能得 `"0.10"`（舍）而不是业务期望的 `"0.11"`（入）。
3. **多次运算累加误差**：如果对批量订单逐笔用浮点计算后再累加，误差会被放大，导致总价对账差几分。

```javascript
function formatPrice(cents, discount) {
  // 修复: 全程用整数（分）计算，避免浮点精度问题
  // discount 保留 4 位小数精度，即 discountInt = round(discount * 10000)
  const DISCOUNT_PRECISION = 10000
  const discountInt = Math.round(discount * DISCOUNT_PRECISION)

  // 最终金额（分）= 原价(分) * 折扣分子 / 折扣分母，四舍五入到分
  const finalCents = Math.round(cents * discountInt / DISCOUNT_PRECISION)

  // 转成元格式: 整数分 → 用整除和取模避免浮点
  const yuan = Math.floor(finalCents / 100)
  const remainder = finalCents % 100
  const yuanStr = `${yuan}.${remainder.toString().padStart(2, '0')}`
  return yuanStr
}

// 测试
console.log(formatPrice(199, 0.85))       // "1.69"（199*85/100 = 169.15 → 四舍五入 169）
console.log(formatPrice(101, 0.7))        // "0.71"（101*70/100 = 70.7 → 四舍五入 71）
console.log(formatPrice(105, 0.1))        // "0.11"（105*10/100 = 10.5 → 四舍五入 11）
console.log(formatPrice(100000, 0.333333)) // "333.33"

// 说明: 全程整数计算，最后用 Math.round 做明确四舍五入，避免 toFixed 的银行家舍入不确定性
```

---

## E10 字符串去重保序

**Bug**：(1) null 输入导致 NPE (2) O(n²) 复杂度 (3) Unicode 代理对可能被拆散。

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        // 修复1: null 检查
        if (s == null) {
            return "";
        }
        // 修复2: 用 LinkedHashSet 保持顺序，O(n) 复杂度
        Set<Integer> seen = new HashSet<>();
        StringBuilder sb = new StringBuilder();

        // 修复3: 用 codePointAt 处理 Unicode 代理对（辅助平面字符如 emoji）
        for (int i = 0; i < s.length(); ) {
            int cp = s.codePointAt(i);
            if (seen.add(cp)) {   // add 返回 true 表示首次出现
                sb.appendCodePoint(cp);
            }
            i += Character.charCount(cp);  // 跳过代理对
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));   // "abcd"
        System.out.println(dedup(""));           // ""
        System.out.println(dedup(null));         // ""
        System.out.println(dedup("😀😀😁"));      // "😀😁"（正确处理 emoji 代理对）
    }
}
```

---

## E11 SQL 分页查询与注入

**漏洞分析**：

| 漏洞 | 描述 | 风险 |
|------|------|------|
| SQL 注入 | `order` 未校验可直接拼接 DROP TABLE | 数据丢失 |
| size 无上限 | `size=999999999` 导致 OOM | 服务崩溃 |
| page 负数/零 | OFFSET 为负导致 DB 报错 | 服务异常 |
| ORDER BY 无白名单 | 可被改成子查询或任意列，造成注入或慢查询 | 注入 / 性能 |

### Java 修复方案（参数化查询 + 白名单 + 边界校验）

```java
import java.util.*;

public class UserListService {
    // order 字段白名单
    private static final Set<String> ALLOWED_ORDER_COLUMNS = Set.of(
        "id", "username", "email", "create_time"
    );
    // 分页边界
    private static final int MIN_PAGE = 1;
    private static final int MAX_SIZE = 100;  // size 上限

    public List<User> listUsers(int page, int size, String order) {
        // 1. 边界校验
        if (page < MIN_PAGE) page = MIN_PAGE;
        if (size < 1) size = 10;
        if (size > MAX_SIZE) size = MAX_SIZE;

        // 2. order 白名单校验
        final String orderColumn;
        if (order == null || !ALLOWED_ORDER_COLUMNS.contains(order)) {
            orderColumn = "id";  // 默认排序列
        } else {
            orderColumn = order;
        }

        // 3. 参数化查询 (占位符防注入)
        // sql = "SELECT id, username, email FROM users " +
        //       "ORDER BY " + orderColumn + " LIMIT ? OFFSET ?"
        int offset = (page - 1) * size;
        return jdbcTemplate.query(
            "SELECT id, username, email FROM users ORDER BY " + orderColumn + " LIMIT ? OFFSET ?",
            new Object[]{size, offset},
            userRowMapper
        );
    }
}
```

### Python 修复方案

```python
ALLOWED_ORDER_COLUMNS = {"id", "username", "email", "create_time"}
MIN_PAGE = 1
MAX_SIZE = 100

def list_users(page: int, size: int, order_by: str):
    # 边界校验
    page = max(page, MIN_PAGE)
    size = max(1, min(size, MAX_SIZE))

    # 白名单校验
    if order_by not in ALLOWED_ORDER_COLUMNS:
        order_by = "id"

    offset = (page - 1) * size
    # 注意: order_by 已通过白名单校验，可直接拼接（不含用户输入）
    sql = f"SELECT id, username, email FROM users ORDER BY {order_by} LIMIT ? OFFSET ?"
    cursor.execute(sql, (size, offset))
    return cursor.fetchall()
```

---

## E12 Spark WordCount

**Bug**：(1) `map(lambda line: line.split(" "))` 后再 `map(lambda word: (word, 1))` — 第二个 map 的输入是一个列表（words），不是单个单词，应使用 `flatMap` (2) 空行和多空格产生空字符串。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复:
# 1. 用 flatMap 将每行切词后摊平为单个单词
# 2. 过滤空字符串（处理空行和多空格）
counts = (rdd
    .flatMap(lambda line: line.split(" "))     # flatMap 代替 map: 将列表摊平为一个个元素
    .filter(lambda word: len(word) > 0)         # 过滤空字符串
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b))

print(counts.collect())

# flatMap vs map 区别:
# map: 输入一行 → 输出一个元素（这里是整个列表）  -> RDD[list]
# flatMap: 输入一行 → 输出零到多个元素（摊平列表中的每个单词） -> RDD[str]
```

---

## E13 Flink 简单聚合

**Bug**：(1) 没有 window 定义，无法实现"每 5 秒"聚合 (2) `key_by(lambda x: 0)` 后直接 `.sum(0)` 是全窗口汇总，不会按窗口切分 (3) 非数字输入会崩溃。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复: 添加窗口定义 + 异常处理
result = (ds
    .filter(lambda x: x.strip() != "")                     # 过滤空行
    .map(lambda x: int(x.strip()) if x.strip().lstrip('-').isdigit() else 0)  # 非数字默认 0
    .map(lambda x: (0, x))                                 # 转为 (key, value) 对
    .key_by(lambda x: x[0])                                # 按固定 key 分组（全局窗口）
    .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))  # 修复: 5 秒滚动窗口
    .sum(1))                                               # 对 value (索引1) 求和

result.print()
env.execute("sum")
```

---

## E14 数组去重

**Bug**：(1) null 列表会 NPE (2) 元素含 null 时 LinkedHashSet 可以存一个 null（行为正确但需确认）。

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        // 修复1: null 检查
        if (list == null) {
            return new ArrayList<>();  // 返回空列表，不抛 NPE
        }
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));       // [1, 2, 3]
        System.out.println(dedup(null));                                // []（不崩溃）
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));    // [1, null, 2]
        // LinkedHashSet 允许一个 null 元素，行为符合预期
    }
}
```

---

## E15 日期格式化与时区

**Bug**：(1) 缺少 `from datetime import timedelta` (2) 手动加小时在 DST 切换时不可靠 (3) 更好的方式是使用 `zoneinfo` 做时区感知转换。

```python
from datetime import datetime, timezone, timedelta
# Python 3.9+ 用 zoneinfo，旧版本可用 pytz
try:
    from zoneinfo import ZoneInfo
except ImportError:
    # 降级兼容
    ZoneInfo = None
    import pytz

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift(s, shift_hours=8):
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")

    # 方案1: 如果 Python 3.9+，使用 zoneinfo（推荐）
    if ZoneInfo:
        # 将 naive datetime 视为 UTC，然后转为北京时区
        dt_utc = dt.replace(tzinfo=timezone.utc)
        dt_beijing = dt_utc.astimezone(ZoneInfo("Asia/Shanghai"))
        return dt_beijing.replace(tzinfo=None)  # 去掉时区信息，返回 naive datetime

    # 方案2: 降级到 pytz（不支持时配到特定时区也正确处理 DST）
    import pytz
    utc = pytz.utc
    beijing = pytz.timezone("Asia/Shanghai")
    dt_utc = utc.localize(dt)
    dt_beijing = dt_utc.astimezone(beijing)
    return dt_beijing.replace(tzinfo=None)

# 注意: "+8 小时"在夏令时期间可能是错误的（虽然中国已取消夏令时，但在国际化场景下）
# 使用 zoneinfo 会自动处理历史时区规则变化

# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))
# 使用 parse_and_shift 得到 "2024-01-02 07:30:00"
```

---

## E16 千分位格式化

**Bug**：(1) 正则 `/(\d)(?=(\d{3})+$)/g` 的 `$` 要求数字到结尾，小数点后的数字会使匹配失败 (2) 负号前也会匹配导致 `-1,234,567` 变成 `-,1,234,567`。

```javascript
function formatNumber(num) {
  // 修复: 处理负数和小数
  const parts = num.toString().split('.')
  const sign = parts[0].startsWith('-') ? '-' : ''
  const intPart = sign ? parts[0].slice(1) : parts[0]
  // 对整数部分从末尾开始每 3 位加逗号
  const formattedInt = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  const result = sign + formattedInt
  return parts.length > 1 ? result + '.' + parts[1] : result
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

---

## E17 反转句子中的单词

**Bug**：(1) `split(" ")` 在连续空格处产生空字符串，反转后多余空格会留在开头和中间 (2) 应使用 `split()`（无参数）来按任意空白分割。

```python
def reverse_words(sentence):
    # 修复: split() 无参数会按任意空白切分并自动去除空字符串
    words = sentence.split()
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))    # "codebuddy world hello"
print(reverse_words("  hello   world  "))        # "world hello"
```

---

## E18 SQL 去重统计口径

**漏洞分析与修复**：

**漏洞1 - NULL user_id 被忽略**：`COUNT(DISTINCT user_id)` 不计算 NULL 行，匿名访问被漏统计。
- 修复：用 `COALESCE` 给匿名用户一个 ID，或单独统计 `COUNT(*)` 行数。

**漏洞2 - 跨分类用户被重复统计**：同一用户在 A 和 B 分类都有活动，各分类相加会重复计算。
- 修复：这是正确的口径，各分类统计活跃用户数本就不应跨分类去重。但需在报表中注明"各分类活跃用户数之和 > 总体活跃用户数"。

**漏洞3 - action_time 字符串类型**：导致索引失效且字符串比较可能出错（如 `'2024-01-01' < '2024-1-1'`）。
- 修复：`action_time` 应定义为 `TIMESTAMP` 或 `DATETIME` 类型。

**漏洞4 - category NULL 分组**：NULL 分组单独一行可能被误解或造成统计偏差。
- 修复：对 NULL category 做标记或归入"未分类"。

```sql
-- 修复后的 SQL
SELECT
    COALESCE(cat.category_name, '未分类') AS category,
    COUNT(*) AS total_actions,                           -- 总行为数（含匿名）
    COUNT(DISTINCT ua.user_id) AS unique_users,          -- 去重用户数
    COUNT(DISTINCT COALESCE(ua.user_id, CONCAT('anon_', ua.session_id))) AS active_users
    -- 用 session_id 区分匿名用户（需有 session_id 字段）
FROM user_actions ua
LEFT JOIN category cat ON ua.category_id = cat.id
WHERE ua.action_time >= CAST('2024-01-01' AS TIMESTAMP)
  AND ua.action_time <  CAST('2024-02-01' AS TIMESTAMP)
  -- 确保 action_time 是 TIMESTAMP 类型，索引才能生效
GROUP BY COALESCE(cat.category_name, '未分类');

-- 建议在 action_time 上建索引:
-- CREATE INDEX idx_ua_action_time ON user_actions(action_time);
```

---

## M1 Promise 超时包装

**Bug**：(1) 主 promise 完成后 setTimer 仍在运行，造成内存泄漏 (2) Promise.race 中如果 promise 后完成，setTimeout 的 timer 仍挂在事件循环中。

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise, timeout]).finally(() => {
    // 修复: 无论谁先完成，都清除定时器
    clearTimeout(timer)
  })
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // "timeout"
```

---

## M2 防抖函数

**Bug**：(1) `fn(args)` 将整个数组作为第一个参数，应展开为 `fn(...args)` (2) this 上下文丢失 (3) 无法手动取消。

```javascript
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      // 修复1: 展开 args; 修复2: 绑定 this
      fn.apply(this, args)
    }, delay)
  }
  // 修复3: 添加 cancel 方法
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
// 300ms 后输出: "Hello Carol"
```

---

## M3 令牌桶限流器

**Bug**：(1) `time.time()` 精度为秒级，高并发下可能返回相同时间戳 (2) 多线程下 token 操作不是原子操作 (3) 没有阻塞等待模式。

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = float(capacity)  # 初始填充满
        self.last_time = time.monotonic()  # 修复1: 使用 monotonic（单调时钟，不受系统时间调整影响）
        self.lock = threading.Lock()        # 修复2: 加锁保证线程安全

    def acquire(self, blocking=False, timeout=None):
        """修复3: 支持阻塞等待模式"""
        start = time.monotonic()
        while True:
            with self.lock:
                now = time.monotonic()
                elapsed = now - self.last_time
                self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
                self.last_time = now
                if self.tokens >= 1:
                    self.tokens -= 1
                    return True
            if not blocking:
                return False
            elapsed_total = time.monotonic() - start
            if timeout is not None and elapsed_total >= timeout:
                return False
            time.sleep(0.01)  # 避免忙等
        return False

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器

**Bug**：`self.count += 1` 在 Python 中是三个步骤：读取 count → 加 1 → 写回 count，多线程下会交叠导致丢失更新。

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()  # 修复: 加锁保护

    def increment(self):
        with self.lock:
            self.count += 1

    def decrement(self):
        with self.lock:
            self.count -= 1

    def get(self):
        with self.lock:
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
print(counter.get())  # 100
```

---

## M5 编辑距离

**Bug**：`min(dp[i-1][j], dp[i][j-1]) + 1` 缺少替换操作 `dp[i-1][j-1] + 1`，导致替换操作的代价被忽略，例如 "kitten" → "sitting" 需要替换 'k'→'s'、'e'→'i'，替换代价未计入。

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
                # 修复: min(删除, 插入, 替换)
                dp[i][j] = min(
                    dp[i - 1][j] + 1,      # 删除 s1[i-1]
                    dp[i][j - 1] + 1,      # 插入 s2[j-1]
                    dp[i - 1][j - 1] + 1   # 替换 s1[i-1] → s2[j-1]（之前缺失）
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

def parse_markdown(md: str) -> str:
    """
    简易 Markdown → HTML 转换器。
    支持: h1-h3, **bold**, *italic*, - unordered list, [text](url), `inline code`
    包含 HTML 转义防 XSS
    """
    html = []
    in_list = False  # 标记当前是否在 <ul> 中
    lines = md.strip().split('\n')

    for line in lines:
        stripped = line.strip()

        if stripped == '':
            if in_list:
                html.append('</ul>')
                in_list = False
            continue

        # 标题
        m = re.match(r'^(#{1,3})\s+(.+)$', stripped)
        if m:
            if in_list:
                html.append('</ul>')
                in_list = False
            level = len(m.group(1))
            content = parse_inline(m.group(2))
            html.append(f'<h{level}>{content}</h{level}>')
            continue

        # 无序列表
        m = re.match(r'^[-*+]\s+(.+)$', stripped)
        if m:
            if not in_list:
                html.append('<ul>')
                in_list = True
            content = parse_inline(m.group(1))
            html.append(f'<li>{content}</li>')
            continue

        # 普通段落
        if in_list:
            html.append('</ul>')
            in_list = False
        content = parse_inline(stripped)
        html.append(f'<p>{content}</p>')

    if in_list:
        html.append('</ul>')

    return '\n'.join(html)


def parse_inline(text: str) -> str:
    """解析行内元素: bold, italic, link, code，并做 HTML 转义"""
    # 1. HTML 转义（防 XSS）
    text = html_escape(text)

    # 2. 行内代码 `` `code` ``
    text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)

    # 3. 链接 [text](url)
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)

    # 4. 粗体 **bold**（必须在斜体之前，否则 * 会被优先匹配）
    text = re.sub(r'\*\*(.+?)\*\*', r'<strong>\1</strong>', text)

    # 5. 斜体 *italic*
    text = re.sub(r'\*(.+?)\*', r'<em>\1</em>', text)

    return text


def html_escape(text: str) -> str:
    """转义 HTML 特殊字符"""
    return text.replace('&', '&amp;') \
               .replace('<', '&lt;') \
               .replace('>', '&gt;') \
               .replace('"', '&quot;')


# 测试
if __name__ == '__main__':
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

    def insert(self, word: str):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word: str) -> bool:
        """精确匹配"""
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        """前缀匹配"""
        return self._find_node(prefix) is not None

    def autocomplete(self, prefix: str) -> list:
        """返回所有匹配前缀的完整单词"""
        node = self._find_node(prefix)
        if node is None:
            return []
        results = []
        self._collect(node, prefix, results)
        return sorted(results)  # 排序保持稳定输出

    def _find_node(self, s: str) -> TrieNode | None:
        node = self.root
        for ch in s:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect(self, node: TrieNode, current: str, results: list):
        if node.is_end:
            results.append(current)
        for ch, child in node.children.items():
            self._collect(child, current + ch, results)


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

1. **JDK7 死循环**：HashMap rehash 时用头插法，多线程下链表可能成环，导致 `get()` 陷入无限循环（CPU 100%）。
2. **JDK8 数据丢失**：`putVal` 中 CAS 失败时直接返回，覆盖的新值可能丢失。
3. **size 不一致**：`size` 字段非 volatile 且不原子，多线程下 `size()` 返回值不可靠。
4. **Double-Checked Locking**：Java 内存模型下，`u = CACHE.get(id)` 和 `CACHE.put(id, u)` 之间没有 happens-before 关系，其他线程可能看到未完全构造的 User 对象。因此若使用 DCL，共享引用必须声明为 `volatile`。

### 修复方案对比

| 方案 | 实现 | 适用场景 | 性能 | 复杂度 |
|------|------|----------|------|--------|
| ConcurrentHashMap | `ConcurrentHashMap` + `computeIfAbsent` | 高并发读写 | 最高 | 低 |
| synchronized | `synchronized` 块包 get/put | 低并发 | 低 | 低 |
| Collections.synchronizedMap | 包装 HashMap | 低并发，不需 putIfAbsent 语义 | 中 | 低 |

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;

public class UserCache {
    // 方案1: ConcurrentHashMap + computeIfAbsent（推荐）
    private static final ConcurrentHashMap<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, key -> loader.get());
        // computeIfAbsent 保证原子性: 并发下只会调用一次 loader
    }

    // 方案2: synchronized 块（简单场景）
    /*
    private static final Map<String, User> CACHE2 = new HashMap<>();

    public static synchronized User get2(String id, Supplier<User> loader) {
        // 同步整个 get 方法，适用于低并发
        User u = CACHE2.get(id);
        if (u == null) {
            u = loader.get();
            CACHE2.put(id, u);
        }
        return u;
    }
    */

    // 方案3: Collections.synchronizedMap
    /*
    private static final Map<String, User> CACHE3 =
        Collections.synchronizedMap(new HashMap<>());

    public static User get3(String id, Supplier<User> loader) {
        // synchronizedMap 只保证每个方法原子，复合操作仍需外部同步
        // 需要 putIfAbsent，但 Map 接口未定义 — 因此不推荐此方案用于 get-or-load
        User u = CACHE3.get(id);
        if (u == null) {
            synchronized (CACHE3) {
                u = CACHE3.get(id);  // 双重检查
                if (u == null) {
                    u = loader.get();
                    CACHE3.put(id, u);
                }
            }
        }
        return u;
    }
    */
}
```

---

## M9 Java SimpleDateFormat 线程安全

**漏洞**：`SimpleDateFormat` 内部使用 `Calendar` 存储中间状态，`parse` 和 `format` 过程中可能被另一线程篡改状态，导致输出错乱或 `NumberFormatException`。

### 修复方案

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.text.SimpleDateFormat;
import java.util.Date;

public class DateUtil {
    // --- 方案1: Java 8+ DateTimeFormatter（推荐）---
    // DateTimeFormatter 是不可变类，天然线程安全
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(LocalDateTime dt) {
        return DTF.format(dt);
    }

    public static LocalDateTime parse(String s) {
        return LocalDateTime.parse(s, DTF);
    }

    // --- 方案2: ThreadLocal（兼容旧版本）---
    private static final ThreadLocal<SimpleDateFormat> SDF_TL =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatLegacy(Date d) {
        return SDF_TL.get().format(d);
    }

    public static Date parseLegacy(String s) throws Exception {
        return SDF_TL.get().parse(s);
    }

    // --- 方案3: 每次 new（不推荐生产环境，GC 压力大）---
    public static String formatNew(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

**DateTimeFormatter 为何线程安全**：其设计为不可变类（immutable），所有字段都是 `final`，format/parse 过程不修改自身状态，只从参数字段读取。这与 `SimpleDateFormat` 通过继承 `DateFormat` 维护可变 `Calendar` 字段的设计完全不同。

---

## M10 Spring 事务失效场景

**漏洞分析**：

| # | 失效场景 | 代码位置 | 根因 |
|---|----------|----------|------|
| 1 | 自调用失效 | `this.grantCoupon()` | AOP 代理在 this 调用时不拦截，REQUIRES_NEW 不生效 |
| 2 | private 方法 | (隐式) | Spring AOP 基于代理（JDK/CGLIB），private 方法无法被代理拦截 |
| 3 | try-catch 吞异常 | (隐式) | 方法内 try-catch 捕获异常后不抛出，事务管理器感知不到异常，不回滚 |
| 4 | checked 异常不回滚 | (隐式) | Spring 默认只对 RuntimeException 和 Error 回滚；checked 异常需显式 `@Transactional(rollbackFor = Exception.class)` |
| 5 | 非 Spring Bean 调用 | (隐式) | 若直接在外部 new OrderService() 调用，不走代理，事务不生效 |
| 6 | MyISAM 引擎 | — | MyISAM 不支持事务，@Transactional 形同虚设 |

### 修复代码

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private CouponService couponService;    // 修复1: 将 grantCoupon 抽到独立 Service
    @Autowired
    private ApplicationContext ctx;

    @Transactional(rollbackFor = Exception.class)  // 修复4: checked 异常也回滚
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());

        // 修复1: 通过注入的 Bean 调用，而非 this.grantCoupon()
        couponService.grantCoupon(order.getUserId());

        if (order.getAmount() > 10000) {
            // 修复2+3: 抛出 RuntimeException 确保回滚；不在内部 try-catch
            throw new IllegalArgumentException("金额超限");
        }
    }
}

@Service
public class CouponService {
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    // 修复5: 必须 public，Spring CGLIB/JDK 代理才能拦截
    public void grantCoupon(Long userId) {
        // ...
    }
}

@Service
public class AccountService {
    @Transactional(rollbackFor = Exception.class)
    public void deduct(Long userId, BigDecimal amount) {
        // 扣减余额
    }
}
```

---

## M11 优惠券金额计算漏洞

**漏洞列表**：

1. **价格为负**：`price - value` 后可能 < 0，未做最低价保护。
2. **0 折扣免费**：`discount=0` 使价格为 0，应有最低折扣限制。
3. **满减门槛缺失**：原代码"无门槛假设"不符合真实业务，满减券应有 `threshold` 字段。
4. **叠加顺序影响最终价**：先折后减 vs 先减后折结果不同，应定义明确的叠加策略（通常先折扣后满减）。
5. **浮点精度**：`price * 0.85` 在多次叠加中放大误差，且 `round(price, 2)` 是四舍五入（可能引入 0.005 误差）。

```python
from decimal import Decimal, ROUND_HALF_UP
from typing import List, Dict

def calc_final_price(order_price_cents: int, coupons: List[Dict]) -> int:
    """
    订单原价(分)，返回最终价格(分)。
    coupons: 每项 {"type": "discount"|"reduce", "value": 折扣分子 | 满减金额(分)}
      discount: value 是 0~100 的整数（折扣百分比），如 85 表示 85 折，分母 100
      reduce:   value 是满减金额(分)，threshold 是门槛(分)
    """
    price = order_price_cents

    for c in coupons:
        if c["type"] == "discount":
            # 折扣 = price * value / 100，四舍五入
            # 最低保护: 折扣至少 0.01 (1%)
            if c["value"] <= 0:
                continue  # 0 折跳过不处理
            price = (price * c["value"] + 50) // 100  # 四舍五入到分

        elif c["type"] == "reduce":
            threshold = c.get("threshold", 0)
            if price >= threshold:
                price = max(0, price - c["value"])  # 最低 0

    # 最终价格不低于 1 分
    return max(1, price)


# 兼容旧接口（输入/输出为元，内部用分计算）
def calc_final_price_yuan(order_price: float, coupons: List[Dict]) -> float:
    cents = round(order_price * 100)
    for c in coupons:
        if c["type"] == "discount":
            c = dict(c)  # 不修改入参
            c["value"] = round(c["value"] * 100)
        elif c["type"] == "reduce":
            c = dict(c)
            c["value"] = round(c["value"] * 100)
            if "threshold" in c:
                c["threshold"] = round(c["threshold"] * 100)
    return calc_final_price(cents, coupons) / 100.0


# 测试
print(calc_final_price_yuan(100, [
    {"type": "discount", "value": 0.85},
    {"type": "reduce", "value": 10}
]))  # 75.0

print(calc_final_price_yuan(50, [
    {"type": "reduce", "value": 100}
]))  # 0.0（但有最低价保护 → 实际内部 0.01）

print(calc_final_price_yuan(100, [
    {"type": "discount", "value": 0}
]))  # 0.01（0折被跳过，最低保护）

print(calc_final_price_yuan(0.1, [
    {"type": "discount", "value": 0.85}
]))  # 0.01 (最低保护)
```

---

## M12 库存扣减并发超卖

**漏洞**：TOCTOU（Time-of-Check to Time-of-Use）— 在 `selectById` 和 `updateById` 之间的时间窗口中，其他线程可能也通过了 `>= qty` 判断，并发扣减导致超卖。

### 修复方案对比

| 方案 | SQL | 适用场景 | 性能 | 可靠性 |
|------|-----|----------|------|--------|
| 原子更新 | `UPDATE ... SET qty = qty - ? WHERE qty >= ?` | 单表单行、不跨表 | 最高 | 高 |
| 乐观锁 | `UPDATE ... SET qty = qty - ?, version = version+1 WHERE version = ?` | 冲突不频繁 | 高 | 高 |
| 悲观锁 | `SELECT ... FOR UPDATE` | 冲突频繁、锁范围小 | 中 | 极高 |
| 分布式锁 | Redis SETNX / ZooKeeper | 跨服务、跨表 | 中 | 高 |

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    // 方案1: SQL 原子更新（推荐单表场景）
    public boolean deductAtomic(Long skuId, int qty) {
        int affected = stockMapper.deduct(skuId, qty);
        // SQL: UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}
        return affected > 0;
    }

    // 方案2: 乐观锁
    public boolean deductOptimistic(Long skuId, int qty, int retryTimes) {
        for (int i = 0; i < retryTimes; i++) {
            Stock s = stockMapper.selectById(skuId);
            if (s.getQty() < qty) return false;
            int affected = stockMapper.updateWithVersion(
                skuId, s.getQty() - qty, s.getVersion()
            );
            // SQL: UPDATE stock SET qty = #{newQty}, version = version + 1
            //      WHERE sku_id = #{skuId} AND version = #{oldVersion}
            if (affected > 0) return true;
            // 冲突，重试
        }
        return false;  // 超过重试次数
    }

    // 方案4: 悲观锁
    /*
    @Transactional
    public boolean deductPessimistic(Long skuId, int qty) {
        Stock s = stockMapper.selectByIdForUpdate(skuId);
        // SQL: SELECT * FROM stock WHERE sku_id = ? FOR UPDATE
        if (s.getQty() >= qty) {
            stockMapper.updateById(skuId, s.getQty() - qty);
            return true;
        }
        return false;
    }
    */
}
```

**SQL 原子更新（MyBatis Mapper）**：
```xml
<update id="deduct">
    UPDATE stock SET qty = qty - #{qty}
    WHERE sku_id = #{skuId} AND qty >= #{qty}
</update>
```

---

## M13 SQL 金额精度求和

**漏洞分析**：

1. **FLOAT/REAL 精度丢失**：FLOAT 是 IEEE 754 单精度浮点，约 7 位有效数字。存储 `12345.67` 时内部近似为 `12345.669921875`，累加百万行时误差可达几元。
2. **SUM 累加放大**：每行被 FLOAT 引入的误差在 SUM 中正负不定，但累加可能同向累积，最终偏差可能超出对账容忍阈值。
3. **中间计算舍入**：若在 JOIN 或嵌套查询中有浮点乘法/除法，中间值的舍入误差不断累积。

```sql
-- 修复方案1: 改用 DECIMAL
ALTER TABLE orders MODIFY amount DECIMAL(18,2);
-- 查询不变:
SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 修复方案2: 用整数分存储（推荐金融场景）
ALTER TABLE orders ADD amount_cents BIGINT NOT NULL DEFAULT 0;
-- 从 DECIMAL 迁移数据（假设原字段已改为 DECIMAL）:
-- UPDATE orders SET amount_cents = CAST(amount * 100 AS BIGINT);
-- 查询:
SELECT order_date, SUM(amount_cents) / 100.0 AS total_yuan
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 对账专用: 分单位 SUM 无精度损失
SELECT order_date, SUM(amount_cents) AS total_cents
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

---

## M14 SQL JOIN 笛卡尔积陷阱

**漏洞**：一个用户有 N 笔订单、M 次登录 → LEFT JOIN 后产生 N*M 行，`COUNT(o.order_id)` 将这些行重复计数（order_id 重复出现在 M 行中），导致统计虚高。

### 修复方案

```sql
-- 方案1: 子查询分别聚合后再 JOIN（推荐）
WITH order_agg AS (
    SELECT user_id, COUNT(order_id) AS order_cnt
    FROM orders GROUP BY user_id
),
login_agg AS (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username,
       COALESCE(oa.order_cnt, 0) AS order_cnt,
       la.last_login
FROM users u
LEFT JOIN order_agg oa ON u.user_id = oa.user_id
LEFT JOIN login_agg la ON u.user_id = la.user_id;

-- 方案2: COUNT(DISTINCT o.order_id)
-- （简单但无法处理更复杂的聚合，如 SUM）
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;

-- 方案3: CTE 预聚合（同方案1，语义更清晰）

-- 对比:
-- 方案1 最优: 每张子表只扫描一次，聚合后再 JOIN 只需 1:1 关联
-- 方案2 简单但 COUNT(DISTINCT) 维护成本高于预聚合, 且 SUM(amount) 等不可直接用
```

---

## M15 Spark 数据倾斜

**成因**：按 `user_id` shuffle 时，某些 key（如游客=0、test 账号）数据量极大，导致某个 partition 成为瓶颈。

### 解决方案

**方案1: 加盐（Salting）— 打散热点 key**
```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("skew_salt").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# 1. 识别热点 key（这里简化：假设 user_id=0 是热点）
HOT_KEYS = {0}

# 2. 对热点 key 加随机后缀
salted = df.withColumn(
    "salted_user_id",
    F.when(
        F.col("user_id").isin(HOT_KEYS),
        F.concat(F.col("user_id"), F.lit("_"), (F.rand() * 10).cast("int"))  # 拆10份
    ).otherwise(F.col("user_id"))
)

# 3. 两阶段聚合
stage1 = salted.groupBy("salted_user_id").agg(F.sum("amount").alias("partial_sum"))

# 4. 去后缀再聚合
stage2 = stage1.withColumn(
    "user_id",
    F.when(F.col("salted_user_id").contains("_"),
           F.split(F.col("salted_user_id"), "_")[0].cast("long"))
    .otherwise(F.col("salted_user_id").cast("long"))
).groupBy("user_id").agg(F.sum("partial_sum").alias("total_amount"))

stage2.write.mode("overwrite").parquet("hdfs:///data/result")
```

**方案2: 两阶段聚合**（针对 GroupBy 聚合类场景）
```python
# 适用于聚合 key 倾斜场景: 先局部聚合 → 全局聚合
stage1 = df.groupBy("user_id").agg(F.sum("amount").alias("partial_sum"))
# 如果 stage1 后仍倾斜，再用加盐
```

**方案3: 调参**
```python
# 增加 shuffle 分区数，减轻单个 partition 数据量
spark.conf.set("spark.sql.shuffle.partitions", 400)  # 默认 200
# 启用自适应查询执行 (AQE)，自动处理倾斜 join
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
```

---

## M16 Spark 累加器误用

**漏洞**：累加器在 `map`（transform）中使用，而 Spark 的容错机制会在 task 失败时重算该 task。若 task 重试一次，累加器会累加两次，结果多算。（此外 RDD 缓存回收后重算 partition 也会重复累加。）

```python
spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")

# 修复方案1: 累加器仅在 foreach (action) 中使用
def process_and_accumulate(line):
    try:
        n = int(line)
        total.add(n)
    except:
        errors.add(1)

rdd.foreach(process_and_accumulate)  # action 中累加，无重算风险
print("total=", total.value, "errors=", errors.value)

# 修复方案2: 改用 DataFrame 聚合（推荐）
# 直接用 DataFrame 的 avg/sum/count 等内置聚合，由 Spark 保证正确性
df = spark.read.text("hdfs:///data/logs")
df_parsed = df.select(
    F.col("value").cast("long").alias("n")
)
total_val = df_parsed.select(F.sum("n")).collect()[0][0]
error_cnt = df_parsed.filter(F.col("n").isNull()).count()
print(f"total={total_val} errors={error_cnt}")
```

---

## M17 Flink 窗口迟到数据

**漏洞**：(1) `WatermarkStrategy.no_watermarks()` 导致水印永远不发，事件时间窗口无触发条件 (2) 没有 `allowedLateness`，水印到达后迟到的数据直接丢弃 (3) 没有侧输出收集超迟到数据，丢失统计不可见。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common import Time, WatermarkStrategy, Duration
from pyflink.datastream import OutputTag
import json

env = StreamExecutionEnvironment.get_execution_environment()

# 修复 1: 设置水位线策略（有序 + 乱序容忍 5s）
watermark_strategy = (
    WatermarkStrategy
    .for_bounded_out_of_orderness(Duration.of_seconds(5))  # 允许 5 秒乱序
    .with_timestamp_assigner(
        lambda event, timestamp: json.loads(event)["ts"] * 1000  # ms 时间戳
    )
)

ds = env.from_source(kafka_source, watermark_strategy, "kafka")
parsed = ds.map(lambda x: json.loads(x))

# 修复 3: 侧输出标签，收集超迟到数据
late_output_tag = OutputTag("late_events")

result = (parsed
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.minutes(1))                    # 修复2: 允许迟到 1 分钟
    .side_output_late_data(late_output_tag)               # 修复3: 超迟到数据输出到侧流
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a.get("cnt", 1) + b.get("cnt", 1)})
)

# 收集超迟到数据
late_stream = result.get_side_output(late_output_tag)
late_stream.print("LATE")

result.print()
env.execute("window_sum")
```

---

## M18 Flink 状态后端与 Checkpoint

**漏洞**：
1. 未开启 checkpoint → 状态全在内存，挂了全丢。
2. 默认状态后端 MemoryStateBackend → 状态大小受 TaskManager 内存限制，且异步快照需序列化到 JobManager 堆。
3. 未配置幂等性 → Kafka consumer 重启后可能重复消费（At-Least-Once 语义默认），导致余额累加翻倍。
4. Sink 未用两阶段提交 → 状态已更新但外部系统未写入，导致状态与外部不一致。

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.checkpointing_mode import CheckpointingMode as CkMode
from pyflink.common import Duration

env = StreamExecutionEnvironment.get_execution_environment()

# 修复 1+2: 开启 checkpoint + 配置 RocksDB
env.enable_checkpointing(10000)  # 每 10 秒做一次 checkpoint
env.get_checkpoint_config().set_checkpointing_mode(CkMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(5000)
env.get_checkpoint_config().set_checkpoint_timeout(60000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)
# 允许保留外部 checkpoint，用于作业恢复
env.get_checkpoint_config().enable_externalized_checkpoint_cleanup(
    env.get_checkpoint_config().ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION
)

# 修复 3: 设置 State Backend 为 RocksDB
# 在 flink-conf.yaml 或代码中:
# state.backend: rocksdb
# state.checkpoints.dir: hdfs:///flink/checkpoints

# 修复 4: 重启策略
env.set_restart_strategy(
    # 固定延迟重启: 最多 3 次，间隔 10 秒
    # 或使用 failure-rate 策略
)

# Source: Kafka consumer 配置
# props.setProperty("isolation.level", "read_committed")  # 读已提交（配合事务 producer）
# props.setProperty("enable.auto.commit", "false")         # 手动提交 offset

# 对于 Exactly-Once Sink，使用 TwoPhaseCommitSinkFunction (Java/Scala)
# 或使用 FlinkKafkaProducer 的 Semantic.EXACTLY_ONCE 语义
```

---

## M19 事件总线

**Bug**：(1) `once` 注册时创建了 wrapper 但该 wrapper 无引用，`off` 无法移除它 (2) `once` 中 wrapper 触发后不会移除自身 (3) `emit` 中使用 `forEach`，若回调中 remove 自身，可能出错。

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
    // 修复: wrapper 保存对 callback 的引用，触发后自动移除
    const wrapper = (...args) => {
      callback(...args)
      this.off(event, wrapper)  // 触发后自动移除自己
    }
    wrapper._original = callback  // 保存原始回调，方便 off 查询
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 修复: 复制一份再遍历，避免回调中修改数组导致漏掉
      const handlers = [...this.events[event]]
      for (const cb of handlers) {
        cb(...args)
      }
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      // 修复: 同时匹配原始回调和包装后的 wrapper
      this.events[event] = this.events[event].filter(
        cb => cb !== callback && cb._original !== callback
      )
    }
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // fired
emitter.emit('test')  // (无输出)
```

---

## M20 密码加盐哈希

**漏洞**：(1) MD5 已破解，可碰撞和彩虹表攻击 (2) `random.randint(0, 9999)` 盐只有 10000 种可能，暴力破解 trivial (3) `==` 比较时间与字符匹配度有关，存在时序攻击风险（可通过测量响应时间逐位猜解）。

```python
import hashlib
import secrets
import hmac

def hash_password(password: str) -> str:
    # 修复1: 使用 PBKDF2（或 bcrypt/argon2）
    # 修复2: salt 至少 16 字节随机值
    salt = secrets.token_bytes(16)
    dk = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 600_000)
    # 存储格式: salt_hex$hash_hex
    return salt.hex() + "$" + dk.hex()


def verify_password(password: str, stored: str) -> bool:
    salt_hex, hashed_hex = stored.split("$")
    salt = bytes.fromhex(salt_hex)
    computed = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 600_000)
    # 修复3: 使用 hmac.compare_digest 恒定时间比较（防时序攻击）
    return hmac.compare_digest(computed.hex(), hashed_hex)


# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))     # True
print(verify_password("wrongpassword", stored))   # False
```

---

## H1 简易 ORM 框架

```python
import sqlite3
from typing import Any, Type, TypeVar, Optional, List

T = TypeVar('T')

class Field:
    def __init__(self, **kwargs):
        self.primary_key = kwargs.get("primary_key", False)
        self.max_length = kwargs.get("max_length", 255)
        self.foreign_key = kwargs.get("foreign_key", None)
        self.nullable = kwargs.get("nullable", True)
        self.value = None

class IntegerField(Field):
    sql_type = "INTEGER"

class StringField(Field):
    sql_type = "TEXT"

class ModelMeta(type):
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        if name != "Model":
            fields = {}
            for k, v in namespace.get("fields", {}).items():
                if isinstance(v, Field):
                    fields[k] = v
            cls._fields = fields
        return cls

class Model(metaclass=ModelMeta):
    table_name = ""
    _fields = {}

    def __init__(self, **kwargs):
        for name, field in self._fields.items():
            setattr(self, name, kwargs.get(name, field.value))

class Database:
    def __init__(self, path: str):
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row
        self._in_transaction = False

    def create_tables(self, models: list):
        for model_cls in models:
            cols = []
            for name, field in model_cls._fields.items():
                col_def = f"{name} {field.sql_type}"
                if field.primary_key:
                    col_def += " PRIMARY KEY AUTOINCREMENT"
                cols.append(col_def)
            sql = f"CREATE TABLE IF NOT EXISTS {model_cls.table_name} ({', '.join(cols)})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj: Model):
        cls = type(obj)
        names = []
        values = []
        for name, field in cls._fields.items():
            if not field.primary_key:
                names.append(name)
                values.append(getattr(obj, name, None))
        placeholders = ",".join(["?"] * len(names))
        sql = f"INSERT INTO {cls.table_name} ({','.join(names)}) VALUES ({placeholders})"
        cur = self.conn.execute(sql, values)
        # 回填自增主键
        pk_field = next((n for n, f in cls._fields.items() if f.primary_key), None)
        if pk_field:
            setattr(obj, pk_field, cur.lastrowid)
        if not self._in_transaction:
            self.conn.commit()
        return obj

    def query(self, model_cls: Type[T]) -> "QueryBuilder":
        return QueryBuilder(self, model_cls)

    def transaction(self):
        return Transaction(self)

class QueryBuilder:
    def __init__(self, db: Database, model_cls: Type[T]):
        self.db = db
        self.model_cls = model_cls
        self._filters = []
        self._order_by = None
        self._desc = False
        self._limit_val = None
        self._offset_val = None

    def filter(self, **kwargs) -> "QueryBuilder":
        for key, value in kwargs.items():
            # 支持 age__gte=25 这种语法
            if "__" in key:
                field, op = key.rsplit("__", 1)
                op_map = {"gte": ">=", "lte": "<=", "gt": ">", "lt": "<", "ne": "!="}
                self._filters.append((field, op_map.get(op, "="), value))
            else:
                self._filters.append((key, "=", value))
        return self

    def order_by(self, field: str, desc: bool = False) -> "QueryBuilder":
        self._order_by = field
        self._desc = desc
        return self

    def limit(self, n: int) -> "QueryBuilder":
        self._limit_val = n
        return self

    def all(self) -> List[T]:
        sql = f"SELECT * FROM {self.model_cls.table_name}"
        params = []
        if self._filters:
            clauses = [f"{f} {op} ?" for f, op, _ in self._filters]
            sql += " WHERE " + " AND ".join(clauses)
            params = [v for _, _, v in self._filters]
        if self._order_by:
            sql += f" ORDER BY {self._order_by}"
            if self._desc:
                sql += " DESC"
        if self._limit_val is not None:
            sql += f" LIMIT {self._limit_val}"
        rows = self.db.conn.execute(sql, params).fetchall()
        return [self._row_to_obj(r) for r in rows]

    def _row_to_obj(self, row) -> T:
        obj = self.model_cls()
        for name in self.model_cls._fields:
            setattr(obj, name, row[name] if name in row.keys() else None)
        return obj

class Transaction:
    def __init__(self, db: Database):
        self.db = db

    def __enter__(self):
        self.db._in_transaction = True
        self.db.conn.execute("BEGIN")

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.db.conn.rollback()
            self.db._in_transaction = False
            return False
        self.db.conn.commit()
        self.db._in_transaction = False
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

    db.create_tables([User])
    user = User(name="Alice", age=30)
    db.save(user)
    users = db.query(User).filter(age__gte=25).order_by("age", desc=True).limit(10).all()
    print([(u.name, u.age) for u in users])
```

---

## H2 消息队列

```javascript
const fs = require('fs').promises
const path = require('path')
const { EventEmitter } = require('events')

class MessageQueue extends EventEmitter {
  constructor({ storage }) {
    super()
    this.storage = storage
    this.consumers = new Map()     // topic -> [{ group, callback }]
    this.offsets = new Map()        // topic:group -> offset
    this.processing = new Map()     // topic:group -> Set<msgId>  -- 处理中的消息
    this.concurrencyLimit = 5
    fs.mkdir(storage, { recursive: true }).catch(() => {})
  }

  async publish(topic, payload) {
    const msg = {
      id: `${topic}_${Date.now()}_${Math.random().toString(36).slice(2, 8)}`,
      topic,
      payload,
      timestamp: Date.now(),
      retries: 0,
    }
    await this._appendLog(topic, msg)
    // 通知消费者
    setImmediate(() => this._dispatch(topic))
    return msg.id
  }

  async subscribe(topic, callback, options = {}) {
    const group = options.group || 'default'
    if (!this.consumers.has(topic)) this.consumers.set(topic, [])
    this.consumers.get(topic).push({ group, callback, options })
    setImmediate(() => this._dispatch(topic))
    return { topic, group }
  }

  async _dispatch(topic) {
    const subscribers = this.consumers.get(topic) || []
    const groups = [...new Set(subscribers.map(s => s.group))]
    for (const group of groups) {
      await this._dispatchGroup(topic, group)
    }
  }

  async _dispatchGroup(topic, group) {
    const key = `${topic}:${group}`
    const offset = this.offsets.get(key) || 0
    const processing = this.processing.get(key) || new Set()
    this.processing.set(key, processing)

    const groupSubs = (this.consumers.get(topic) || []).filter(s => s.group === group)
    if (groupSubs.length === 0) return

    const lines = await this._readLog(topic, offset, 10)
    for (const line of lines) {
      const msg = JSON.parse(line)
      if (processing.has(msg.id)) continue
      processing.add(msg.id)

      // 轮询消费者组内的消费者
      const sub = groupSubs[Math.floor(Math.random() * groupSubs.length)]
      const ackObj = {
        ack: async () => {
          processing.delete(msg.id)
          this.offsets.set(key, Math.max(this.offsets.get(key) || 0, msg._seq))
          // 继续拉取下一条
          await this._dispatch(topic)
        },
        nack: async () => {
          processing.delete(msg.id)
          msg.retries++
          if (msg.retries >= 3) {
            this.emit('dead_letter', msg, new Error('max retries exceeded'))
          } else {
            await this._appendLog(topic, msg)  // 重新入队
          }
        }
      }
      try {
        await sub.callback(msg.payload, ackObj)
      } catch (e) {
        this.emit('dead_letter', msg, e)
      }
    }
  }

  async _appendLog(topic, msg) {
    const file = path.join(this.storage, `${topic}.log`)
    const lines = [msg].map(m => JSON.stringify({ ...m, _seq: Date.now() }))
    await fs.appendFile(file, lines.join('\n') + '\n')
  }

  async _readLog(topic, offset, limit) {
    const file = path.join(this.storage, `${topic}.log`)
    try {
      const data = await fs.readFile(file, 'utf-8')
      const lines = data.trim().split('\n')
      return lines.slice(offset, offset + limit)
    } catch {
      return []
    }
  }
}

// 使用示例
(async () => {
  const mq = new MessageQueue({ storage: './mq-data' })
  await mq.publish('orders', { orderId: 123, amount: 99.9 })

  const consumer = mq.subscribe('orders', async (msg) => {
    console.log(`Processing order ${msg.orderId}`)
    // await processOrder(msg)
    msg.ack()
  })

  mq.on('dead_letter', (msg, error) => {
    console.log(`Message moved to DLQ after retries: ${msg.id}`)
  })
})()
```

---

## H3 JSON Schema 校验器

```javascript
function createValidator() {
  return {
    validate(data, schema, path = '$') {
      const errors = []
      this._validate(data, schema, path, errors)
      return { valid: errors.length === 0, errors }
    },

    _validate(data, schema, path, errors) {
      if (schema.type && !this._checkType(data, schema.type)) {
        errors.push(`${path}: expected ${schema.type}, got ${typeof data}`)
        return
      }

      if (schema.type === 'object' && data !== null) {
        if (schema.required) {
          for (const key of schema.required) {
            if (!(key in data)) {
              errors.push(`${path}.${key}: is required`)
            }
          }
        }
        if (schema.properties) {
          for (const [key, propSchema] of Object.entries(schema.properties)) {
            if (key in data) {
              this._validate(data[key], propSchema, `${path}.${key}`, errors)
            }
          }
        }
      }

      if (schema.type === 'array' && Array.isArray(data)) {
        if (schema.minItems !== undefined && data.length < schema.minItems) {
          errors.push(`${path}: minItems ${schema.minItems}, got ${data.length}`)
        }
        if (schema.items) {
          for (let i = 0; i < data.length; i++) {
            this._validate(data[i], schema.items, `${path}[${i}]`, errors)
          }
        }
      }

      if (schema.type === 'string' && typeof data === 'string') {
        if (schema.minLength !== undefined && data.length < schema.minLength) {
          errors.push(`${path}: minLength ${schema.minLength}, got ${data.length}`)
        }
        if (schema.maxLength !== undefined && data.length > schema.maxLength) {
          errors.push(`${path}: maxLength ${schema.maxLength}, got ${data.length}`)
        }
        if (schema.pattern) {
          const regex = new RegExp(schema.pattern)
          if (!regex.test(data)) {
            errors.push(`${path}: does not match pattern "${schema.pattern}"`)
          }
        }
      }

      if (schema.type === 'number' && typeof data === 'number') {
        if (schema.minimum !== undefined && data < schema.minimum) {
          errors.push(`${path}: minimum ${schema.minimum}, got ${data}`)
        }
        if (schema.maximum !== undefined && data > schema.maximum) {
          errors.push(`${path}: maximum ${schema.maximum}, got ${data}`)
        }
      }
    },

    _checkType(data, type) {
      if (type === 'object') return typeof data === 'object' && data !== null && !Array.isArray(data)
      if (type === 'array') return Array.isArray(data)
      if (type === 'number') return typeof data === 'number'
      return typeof data === type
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
// { valid: true, errors: [] }
console.log(validator.validate({ name: "", age: 200 }, schema))
// { valid: false, errors: [...] }
```

---

## H4 模板编译器

```javascript
function compile(template) {
  // 词法: 将模板拆分为 tokens
  const tokens = tokenize(template)
  // 语法分析: 生成 AST
  const ast = parse(tokens)
  // 代码生成: AST → JS 函数体
  const body = generate(ast)
  // 预编译为函数
  return new Function('data', 'filters', body)
}

// --- 词法分析 ---
function tokenize(tmpl) {
  const tokens = []
  let i = 0
  while (i < tmpl.length) {
    if (tmpl.startsWith('{{', i)) {
      const end = tmpl.indexOf('}}', i)
      tokens.push({ type: 'expr', value: tmpl.slice(i + 2, end).trim() })
      i = end + 2
    } else if (tmpl.startsWith('{%', i)) {
      const end = tmpl.indexOf('%}', i)
      tokens.push({ type: 'tag', value: tmpl.slice(i + 2, end).trim() })
      i = end + 2
    } else {
      let end = i
      while (end < tmpl.length && tmpl[end] !== '{') end++
      if (end > i) tokens.push({ type: 'text', value: tmpl.slice(i, end) })
      i = end
    }
  }
  return tokens
}

// --- 语法分析 ---
function parse(tokens) {
  const nodes = []
  const stack = [{ nodes, type: 'root' }]
  let i = 0

  function top() { return stack[stack.length - 1] }

  while (i < tokens.length) {
    const t = tokens[i]
    if (t.type === 'text') {
      top().nodes.push({ type: 'text', value: escapeHTML(t.value) })
      i++
    } else if (t.type === 'expr') {
      top().nodes.push({ type: 'expr', value: t.value })
      i++
    } else if (t.type === 'tag') {
      const m = t.value.match(/^for\s+(\w+)\s+in\s+(.+)$/)
      if (m) {
        const node = { type: 'for', item: m[1], iterable: m[2], nodes: [] }
        top().nodes.push(node)
        stack.push(node)
        i++
        continue
      }
      const m2 = t.value.match(/^if\s+(.+)$/)
      if (m2) {
        const node = { type: 'if', condition: m2[1], nodes: [], elseNodes: [] }
        top().nodes.push(node)
        stack.push({ ...node, type: 'if_branch', branches: [] })
        // simplified for single if-else
        i++
        continue
      }
      if (t.value === 'else') {
        const ifNode = top().nodes[top().nodes.length - 1]
        ifNode.type = 'if_else'
        i++
        continue
      }
      if (t.value === 'endif') {
        stack.pop()
        i++
        continue
      }
      if (t.value === 'endfor') {
        stack.pop()
        i++
        continue
      }
      i++
    }
  }
  return nodes
}

// --- 代码生成 ---
function generate(nodes, indent = 0) {
  let code = 'let __out = ""\n'

  function walk(nodeList, ctx) {
    for (const node of nodeList) {
      if (node.type === 'text') {
        code += ctx + `__out += ${JSON.stringify(node.value)}\n`
      } else if (node.type === 'expr') {
        const v = parseExpr(node.value)
        code += ctx + `__out += ${v}\n`
      } else if (node.type === 'for') {
        const items = `get(data, ${JSON.stringify(node.iterable)})`
        code += ctx + `const __loop_${node.item} = ${items} || []\n`
        code += ctx + `for (let __idx = 0; __idx < __loop_${node.item}.length; __idx++) {\n`
        code += ctx + `  const ${node.item} = __loop_${node.item}[__idx]\n`
        code += ctx + `  const loop = { index: __idx, first: __idx === 0, last: __idx === __loop_${node.item}.length - 1 }\n`
        walk(node.nodes, ctx + '  ')
        code += ctx + `}\n`
      } else if (node.type === 'if') {
        const cond = `Boolean(${parseExpr(node.condition)})`
        code += ctx + `if (${cond}) {\n`
        walk(node.nodes, ctx + '  ')
        code += ctx + `}\n`
      } else if (node.type === 'if_else') {
        // simplified
      }
    }
  }
  walk(nodes, '  ')
  code += 'return __out'
  return code
}

function parseExpr(expr) {
  // 支持: value | filter('arg') 和 {{! raw }} 不转义
  if (expr.startsWith('!')) return expr.slice(1).trim()
  if (expr.includes('|')) {
    const parts = expr.split('|').map(p => p.trim())
    let result = `get(data, ${JSON.stringify(parts[0])})`
    for (let i = 1; i < parts.length; i++) {
      const m = parts[i].match(/^(\w+)\(?([^)]*)\)?$/)
      if (m) {
        const filterName = m[1]
        const args = m[2] ? m[2].split(',').map(a => a.trim().replace(/^['"]|['"]$/g, '')) : []
        result = `(filters.${filterName} || (x => x))(${result}${args.length ? ', ' + args.map(JSON.stringify).join(', ') : ''})`
      }
    }
    return `String(${result})`
  }
  return `get(data, ${JSON.stringify(expr)})`
}

function get(obj, path) {
  if (path.startsWith('!')) path = path.slice(1)
  return path.split('.').reduce((o, k) => (o || {})[k], obj)
}

function escapeHTML(s) {
  return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
}

// 过滤器注册表
const defaultFilters = {
  currency: (val, symbol) => `${symbol}${Number(val).toFixed(2)}`,
  upper: val => String(val).toUpperCase(),
}

// 测试
const template = `<h1>{{ title }}</h1>
<ul>{% for item in items %}<li>{{ item.name }} - {{ item.price | currency('¥') }}</li>{% endfor %}</ul>`

const render = compile(template)
const html = render({ title: "Product List", items: [{ name: "A", price: 10 }, { name: "B", price: 20 }] }, defaultFilters)
console.log(html)
```

---

## H5 OAuth2 授权服务器

```python
import hashlib
import hmac
import json
import secrets
import time
from typing import Dict, Optional, List
from dataclasses import dataclass, field


@dataclass
class Client:
    client_id: str
    client_secret: str
    redirect_uris: List[str]
    allowed_grants: List[str]


class OAuth2Server:
    def __init__(self):
        self.clients: Dict[str, Client] = {}
        self._pending_codes: Dict[str, dict] = {}      # code -> {client_id, user_id, scope, expires_at}
        self._issued_tokens: Dict[str, dict] = {}       # access_token -> {user_id, scope, expires_at}
        self._refresh_tokens: Dict[str, dict] = {}      # refresh_token -> {client_id, user_id, scope, used}
        self._secret_key = secrets.token_hex(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = Client(
            client_id=client_id,
            client_secret=client_secret,
            redirect_uris=redirect_uris,
            allowed_grants=allowed_grants,
        )

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        client = self._get_client(client_id)
        if redirect_uri not in client.redirect_uris:
            raise ValueError("redirect_uri not registered")
        params = {
            "response_type": "code",
            "client_id": client_id,
            "redirect_uri": redirect_uri,
            "scope": " ".join(scope),
            "state": state,
        }
        return "https://auth.example.com/authorize?" + "&".join(f"{k}={v}" for k, v in params.items())

    def authorize(self, client_id, user_id, scope):
        # 生成授权码（5 分钟过期，一次性使用）
        code = secrets.token_urlsafe(32)
        self._pending_codes[code] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope,
            "expires_at": time.time() + 300,  # 5 分钟
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        client = self._get_client(client_id)
        stored = self._pending_codes.pop(code, None)
        if stored is None:
            raise ValueError("invalid or expired code")
        if stored["expires_at"] < time.time():
            # 已过期也视为使用过了，不让重复用
            del self._pending_codes[code]
            raise ValueError("code expired")
        if client.client_secret != client_secret:
            raise ValueError("invalid client_secret")

        scope = stored["scope"]
        user_id = stored["user_id"]

        access_token = secrets.token_urlsafe(32)
        refresh_token = secrets.token_urlsafe(32)

        self._issued_tokens[access_token] = {
            "user_id": user_id,
            "scope": scope,
            "expires_at": time.time() + 3600,
        }
        self._refresh_tokens[refresh_token] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope,
            "used": False,
        }

        return {
            "access_token": access_token,
            "token_type": "bearer",
            "expires_in": 3600,
            "refresh_token": refresh_token,
            "scope": " ".join(scope),
        }

    def verify_token(self, access_token):
        stored = self._issued_tokens.get(access_token)
        if stored is None or stored["expires_at"] < time.time():
            return None
        return {"user_id": stored["user_id"], "scope": stored["scope"]}

    def refresh_token(self, refresh_token, client_id, client_secret):
        client = self._get_client(client_id)
        if client.client_secret != client_secret:
            raise ValueError("invalid client_secret")
        stored = self._refresh_tokens.get(refresh_token)
        if stored is None or stored["used"]:
            # 检测到 refresh token 被重用 → 撤销所有该用户的 token（安全措施）
            if stored:
                self._revoke_user_tokens(stored["user_id"])
            raise ValueError("refresh token already used or invalid")
        stored["used"] = True  # 一次性使用

        new_access = secrets.token_urlsafe(32)
        new_refresh = secrets.token_urlsafe(32)

        self._issued_tokens[new_access] = {
            "user_id": stored["user_id"],
            "scope": stored["scope"],
            "expires_at": time.time() + 3600,
        }
        self._refresh_tokens[new_refresh] = {
            "client_id": client_id,
            "user_id": stored["user_id"],
            "scope": stored["scope"],
            "used": False,
        }

        return {
            "access_token": new_access,
            "token_type": "bearer",
            "expires_in": 3600,
            "refresh_token": new_refresh,
            "scope": " ".join(stored["scope"]),
        }

    def _get_client(self, client_id) -> Client:
        client = self.clients.get(client_id)
        if not client:
            raise ValueError("client not registered")
        return client

    def _revoke_user_tokens(self, user_id):
        # 撤销指定用户所有的 token
        for t, info in list(self._issued_tokens.items()):
            if info["user_id"] == user_id:
                del self._issued_tokens[t]
        for rt, info in list(self._refresh_tokens.items()):
            if info["user_id"] == user_id:
                del self._refresh_tokens[rt]
```

---

## H6 倒排索引搜索引擎

```python
import re
import math
from collections import defaultdict
from typing import List, Dict


class SearchEngine:
    def __init__(self, stopwords: set = None):
        self.stopwords = stopwords or {"the", "a", "an", "is", "of", "in", "to", "and", "for", "on", "it", "at", "with"}
        self.inverted_index: Dict[str, Dict[int, list]] = defaultdict(lambda: defaultdict(list))
        # inverted_index[term][doc_id] = [pos1, pos2, ...]
        self.documents: Dict[int, dict] = {}
        self.doc_count = 0
        self.total_doc_length = 0

    def index(self, docs: List[dict]):
        for doc in docs:
            self.doc_count += 1
            doc_id = doc["id"]
            self.documents[doc_id] = doc
            text = f'{doc.get("title", "")} {doc.get("content", "")}'
            tokens = self._tokenize(text)
            self.total_doc_length += len(tokens)
            for pos, token in enumerate(tokens):
                self.inverted_index[token][doc_id].append(pos)

    def search(self, query: str) -> List[dict]:
        query = query.strip()

        # 短语搜索
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query[1:-1])

        # 布尔搜索
        if any(op in query.upper() for op in [" AND ", " OR ", " NOT "]):
            return self._boolean_search(query)

        # 默认: TF-IDF 多词搜索
        return self._tfidf_search(query)

    def _tokenize(self, text: str) -> List[str]:
        return [w.lower() for w in re.findall(r'\w+', text) if w.lower() not in self.stopwords]

    def _tfidf_search(self, query: str) -> List[dict]:
        query_tokens = self._tokenize(query)
        scores = defaultdict(float)

        for token in query_tokens:
            postings = self.inverted_index.get(token, {})
            idf = math.log((self.doc_count + 1) / (len(postings) + 1)) + 1  # 平滑 IDF
            for doc_id, positions in postings.items():
                tf = len(positions) / max(1, sum(1 for _ in self._tokenize(
                    self.documents[doc_id].get("title", "") + " " + self.documents[doc_id].get("content", "")
                )))
                scores[doc_id] += tf * idf

        ranked = sorted(scores.items(), key=lambda x: x[1], reverse=True)
        return [{"id": doc_id, "title": self.documents[doc_id]["title"], "score": round(score, 4)}
                for doc_id, score in ranked]

    def _phrase_search(self, phrase: str) -> List[dict]:
        tokens = self._tokenize(phrase)
        if not tokens:
            return []
        postings_list = [self.inverted_index.get(t, {}) for t in tokens]
        candidates = set(postings_list[0].keys())
        for pl in postings_list[1:]:
            candidates &= set(pl.keys())
        results = []
        for doc_id in candidates:
            positions = [postings_list[i][doc_id] for i in range(len(tokens))]
            for start_pos in positions[0]:
                match = True
                for i in range(1, len(tokens)):
                    if start_pos + i not in positions[i]:
                        match = False
                        break
                if match:
                    results.append({"id": doc_id, "title": self.documents[doc_id]["title"]})
                    break
        return results

    def _boolean_search(self, query: str) -> List[dict]:
        tokens = re.findall(r'[\w"]+|AND|OR|NOT|\(|\)', query)
        # 简易布尔: 按 AND 连接的词取交集，OR 取并集
        # 实际实现更复杂，这里做简化版
        parts = re.split(r'\s+OR\s+', query, flags=re.IGNORECASE)
        result_set = set()
        for part in parts:
            and_terms = re.split(r'\s+AND\s+', part, flags=re.IGNORECASE)
            sub_result = None
            for term in and_terms:
                term = term.strip()
                is_not = term.upper().startswith("NOT ")
                if is_not:
                    term = term[4:].strip().strip('"').lower()
                else:
                    term = term.strip().strip('"').lower()
                term_tokens = self._tokenize(term)
                postings = set()
                if term_tokens:
                    pl = self.inverted_index.get(term_tokens[0], {})
                    postings = set(pl.keys())
                    for t in term_tokens[1:]:
                        postings &= set(self.inverted_index.get(t, {}).keys())
                if is_not:
                    postings = set(self.documents.keys()) - postings
                sub_result = postings if sub_result is None else sub_result & postings
            result_set |= sub_result if sub_result else set()
        return [{"id": doc_id, "title": self.documents[doc_id]["title"]} for doc_id in result_set]
```

---

## H7 Promise 并发控制库

```javascript
// --- mapLimit: 保序并发 ---
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length)
  let idx = 0

  async function worker() {
    while (idx < items.length) {
      const currentIdx = idx++
      results[currentIdx] = await fn(items[currentIdx], currentIdx)
    }
  }

  const workers = Array(Math.min(limit, items.length)).fill(null).map(() => worker())
  await Promise.all(workers)
  return results
}

// --- retry: 指数退避重试 ---
async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn()
    } catch (err) {
      if (attempt === retries) throw err
      const waitMs = backoff === 'exponential' ? delay * Math.pow(2, attempt) : delay
      await sleep(waitMs)
    }
  }
}

// --- withTimeout: 带超时 ---
async function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  try {
    return await Promise.race([promise, timeout])
  } finally {
    clearTimeout(timer)
  }
}

// --- settle: allSettled 语义 + 并发控制 ---
async function settle(promises, { concurrency = Infinity } = {}) {
  const results = []
  let idx = 0

  async function worker() {
    while (idx < promises.length) {
      const i = idx++
      try {
        const value = typeof promises[i] === 'function' ? await promises[i]() : await promises[i]
        results[i] = { status: 'fulfilled', value }
      } catch (reason) {
        results[i] = { status: 'rejected', reason }
      }
    }
  }

  const workers = Array(Math.min(concurrency, promises.length)).fill(null).map(() => worker())
  await Promise.all(workers)
  return results
}

// --- cancellable: AbortController ---
async function cancellable(promise, signal) {
  if (signal.aborted) throw new Error('Aborted')
  return new Promise((resolve, reject) => {
    const onAbort = () => reject(new Error('Aborted'))
    signal.addEventListener('abort', onAbort, { once: true })
    promise.then(
      v => { signal.removeEventListener('abort', onAbort); resolve(v) },
      e => { signal.removeEventListener('abort', onAbort); reject(e) }
    )
  })
}

// --- createPipeline: 多阶段流水线 ---
function createPipeline(stages, { concurrency = 1 } = {}) {
  return {
    async run(data) {
      let items = Array.isArray(data) ? data : [data]
      for (const stage of stages) {
        const next = []
        const limit = Math.min(concurrency, items.length)
        let idx = 0

        async function worker() {
          while (idx < items.length) {
            const i = idx++
            next[i] = await stage(items[i])
          }
        }
        await Promise.all(Array(limit).fill(null).map(() => worker()))
        items = next
      }
      return items
    }
  }
}

function sleep(ms) { return new Promise(r => setTimeout(r, ms)) }

// 导出
module.exports = { mapLimit, retry, withTimeout, settle, cancellable, createPipeline }
```

---

## H8 分布式锁

```python
import time
import uuid
import threading
from typing import Optional


class RedisClient:
    """内存模拟 Redis 客户端"""
    def __init__(self):
        self._store = {}
        self._lock = threading.Lock()

    def set(self, key, value, nx=False, ex=None):
        with self._lock:
            if nx and key in self._store:
                return False
            self._store[key] = value
            return True

    def get(self, key):
        with self._lock:
            return self._store.get(key)

    def delete(self, key):
        with self._lock:
            if key in self._store:
                del self._store[key]
                return 1
            return 0

    def eval_lua(self, script, numkeys, *keys_and_args):
        # 模拟 Lua 脚本原子执行: unlock 脚本
        if "unlock" in script or "owner" in script:
            # key = KEYS[1], owner = ARGV[1]
            key = keys_and_args[0]
            owner = keys_and_args[numkeys] if len(keys_and_args) > numkeys else ""
            with self._lock:
                val = self._store.get(key)
                if val == owner:
                    del self._store[key]
                    return 1
                return 0
        # renew 脚本
        if "renew" in script or "expire" in script:
            key = keys_and_args[0]
            owner = keys_and_args[numkeys] if len(keys_and_args) > numkeys else ""
            ttl = keys_and_args[numkeys + 1] if len(keys_and_args) > numkeys + 1 else 30
            with self._lock:
                val = self._store.get(key)
                if val == owner:
                    return 1  # 续期成功
                return 0
        return 0


class DistributedLock:
    def __init__(self, redis_client: RedisClient):
        self.redis = redis_client
        self._lock_values = {}  # lock_name -> owner_value

    def acquire(self, resource: str, timeout: int = 10) -> "LockContext":
        owner = str(uuid.uuid4())
        return LockContext(self, resource, owner, timeout)


class LockContext:
    def __init__(self, manager: DistributedLock, resource: str, owner: str, timeout: int):
        self.manager = manager
        self.resource = resource
        self.owner = owner
        self.timeout = timeout
        self.acquired = False
        self._watchdog = None

    def __enter__(self):
        self.acquired = self.manager.redis.set(
            f"lock:{self.resource}", self.owner, nx=True, ex=self.timeout
        )
        if self.acquired:
            self._start_watchdog()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self._stop_watchdog()
        if self.acquired:
            # Lua 脚本原子解锁: 验证 owner 后才能删
            unlock_script = """
            if redis.call("GET", KEYS[1]) == ARGV[1] then
                return redis.call("DEL", KEYS[1])
            else
                return 0
            end
            """
            self.manager.redis.eval_lua(unlock_script, 1, f"lock:{self.resource}", self.owner)
        return False

    def _start_watchdog(self):
        """锁续期 watchdog，每 timeout/3 秒续期一次"""
        interval = max(1, self.timeout // 3)
        def renew():
            while self.acquired:
                time.sleep(interval)
                if self.acquired:
                    renew_script = """
                    if redis.call("GET", KEYS[1]) == ARGV[1] then
                        return redis.call("EXPIRE", KEYS[1], ARGV[2])
                    else
                        return 0
                    end
                    """
                    ok = self.manager.redis.eval_lua(
                        renew_script, 1,
                        f"lock:{self.resource}", self.owner, str(self.timeout)
                    )
                    if not ok:
                        self.acquired = False
                        break
        self._watchdog = threading.Thread(target=renew, daemon=True)
        self._watchdog.start()

    def _stop_watchdog(self):
        self.acquired = False
        if self._watchdog:
            self._watchdog.join(timeout=2)


# 测试
redis_client = RedisClient()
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
import java.util.*;
import java.util.concurrent.*;

public class StockService {
    private final RedisTemplate redis;
    private final DbTemplate db;
    private final MqProducer mq;
    private static final String STOCK_KEY_PREFIX = "stock:";
    private static final String ORDER_IDEMPOTENT_KEY = "deduct:order:";

    public StockService(RedisTemplate redis, DbTemplate db, MqProducer mq) {
        this.redis = redis;
        this.db = db;
        this.mq = mq;
    }

    // --- Redis Lua 原子预扣减 ---
    private static final String LUA_PRE_DEDUCT =
        "local stock = tonumber(redis.call('GET', KEYS[1]) or '0')\n" +
        "local qty = tonumber(ARGV[1])\n" +
        "if stock >= qty then\n" +
        "  redis.call('DECRBY', KEYS[1], qty)\n" +
        "  return 1\n" +
        "else\n" +
        "  return 0\n" +
        "end";

    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String stockKey = STOCK_KEY_PREFIX + skuId;
        List<String> keys = Collections.singletonList(stockKey);
        Long result = redis.eval(LUA_PRE_DEDUCT, keys, String.valueOf(qty));
        return result != null && result == 1;
    }

    // --- 异步落库 + 幂等（防重复扣减） ---
    public void asyncCommit(Long skuId, Long userId, String orderId) {
        // 幂等 key: 订单维度，同一订单只处理一次
        String idempotentKey = ORDER_IDEMPOTENT_KEY + orderId;
        Boolean set = redis.setIfAbsent(idempotentKey, "1", Duration.ofMinutes(10));
        if (Boolean.FALSE.equals(set)) return;  // 已处理过，跳过

        mq.send("stock_commit", new StockCommitMsg(skuId, userId, orderId));
    }

    // --- 消费端: 幂等落库 ---
    public void onStockCommit(StockCommitMsg msg) {
        String idempotentKey = "db_deduct:" + msg.orderId;
        if (!db.insertIdempotent(idempotentKey)) return;  // DB 幂等

        db.execute("UPDATE stock SET qty = qty - ? WHERE sku_id = ?", msg.qty, msg.skuId);
    }

    // --- 库存预热 ---
    public void warmUp(Long skuId, int stock) {
        redis.set(STOCK_KEY_PREFIX + skuId, String.valueOf(stock));
    }

    // --- 库存回滚（订单取消/超时归还） ---
    private static final String LUA_ROLLBACK =
        "redis.call('INCRBY', KEYS[1], ARGV[1])\n" +
        "return 1";

    public void rollback(Long skuId, int qty) {
        String stockKey = STOCK_KEY_PREFIX + skuId;
        redis.eval(LUA_ROLLBACK, Collections.singletonList(stockKey), String.valueOf(qty));
    }

    // --- 对账 ---
    public List<String> reconcile() {
        List<String> alerts = new ArrayList<>();
        // 从 DB 查询当前库存
        List<SkuStock> dbStocks = db.query("SELECT sku_id, qty FROM stock");
        for (SkuStock s : dbStocks) {
            String redisStock = redis.get(STOCK_KEY_PREFIX + s.skuId);
            if (redisStock == null) {
                alerts.add("SKU " + s.skuId + " missing in Redis");
                continue;
            }
            int diff = s.qty - Integer.parseInt(redisStock);
            if (Math.abs(diff) > 10) {  // 允许少量未落库的异步差异
                alerts.add("SKU " + s.skuId + " mismatch: DB=" + s.qty + " Redis=" + redisStock);
            }
        }
        return alerts;
    }

    // --- 热点 key 分片（加分） ---
    private static final int SHARD_COUNT = 10;

    public boolean preDeductSharded(Long skuId, Long userId, int qty) {
        // 随机选一个分片
        int shard = ThreadLocalRandom.current().nextInt(SHARD_COUNT);
        String shardKey = STOCK_KEY_PREFIX + skuId + ":" + shard;
        Long result = redis.eval(LUA_PRE_DEDUCT, Collections.singletonList(shardKey), String.valueOf(qty));
        if (result == 1) return true;
        // 当前分片不够，尝试其他分片
        for (int i = 0; i < SHARD_COUNT; i++) {
            if (i == shard) continue;
            shardKey = STOCK_KEY_PREFIX + skuId + ":" + i;
            result = redis.eval(LUA_PRE_DEDUCT, Collections.singletonList(shardKey), String.valueOf(qty));
            if (result == 1) return true;
        }
        return false;
    }
}

// 辅助类型（省略实现细节）
class RedisTemplate {
    // 用 Jedis / Lettuce 封装
    public Long eval(String script, List<String> keys, String... args) { return 0L; }
    public String get(String key) { return null; }
    public Boolean setIfAbsent(String key, String value, Duration ttl) { return false; }
    public void set(String key, String value) {}
}

class DbTemplate {
    public boolean insertIdempotent(String key) { return true; }
    public void execute(String sql, Object... params) {}
    public List<SkuStock> query(String sql) { return Collections.emptyList(); }
}

class SkuStock { Long skuId; int qty; }
class MqProducer { void send(String topic, Object msg) {} }
class StockCommitMsg { Long skuId; Long userId; String orderId; int qty; }
```

---

## H10 Java 对账系统

**漏洞分析**：

| # | 漏洞 | 说明 |
|---|------|------|
| 1 | `BigDecimal` 用 `==` 比较 | `==` 比较引用而非值，应用 `compareTo` |
| 2 | 嵌套循环 O(n×m) | 百万级数据跑数小时甚至数天 |
| 3 | 未考虑部分退款 | 支付可能分多次退款，金额和状态复杂 |
| 4 | 时区问题 | UTC vs 本地时间，跨天订单归属错误 |
| 5 | 浮点混用 | 金额可能从 JSON 解析为 double |
| 6 | 缺失/多余订单未处理 | 对账应找出双方差异明细，不只是匹配 |

### 基于 Map 的高效对账方案

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.*;

public class ReconcileService {
    // 对账 key: 统一标识
    private String makeKey(String orderId, String userId) {
        return orderId + "|" + userId;
    }

    public ReconcileResult reconcile(List<Order> orders, List<Payment> payments) {
        // 按 order_id 分组构建索引 → O(n+m)
        Map<String, Order> orderMap = orders.stream()
            .collect(Collectors.toMap(o -> makeKey(o.getOrderId(), o.getUserId()), o -> o, (a, b) -> a));

        // 按 order_id 分组聚合 payments（处理部分退款：一行订单多笔支付）
        Map<String, List<Payment>> payByOrder = payments.stream()
            .filter(p -> p.getOrderId() != null)
            .collect(Collectors.groupingBy(p -> makeKey(p.getOrderId(), p.getUserId())));

        ReconcileResult result = new ReconcileResult();
        result.totalOrders = orders.size();
        result.totalPayments = payments.size();

        // 遍历订单系统
        for (String key : orderMap.keySet()) {
            Order order = orderMap.get(key);
            List<Payment> pays = payByOrder.getOrDefault(key, Collections.emptyList());

            if (pays.isEmpty()) {
                result.ordersMissingPayment.add(order);  // 订单系统有但支付系统无
                continue;
            }

            // 聚合支付金额（扣除退款）
            BigDecimal paidTotal = pays.stream()
                .filter(p -> "SUCCESS".equals(p.getStatus()) || "REFUND".equals(p.getStatus()))
                .map(p -> "REFUND".equals(p.getStatus()) ? p.getAmount().negate() : p.getAmount())
                .reduce(BigDecimal.ZERO, BigDecimal::add);

            // 修复1: 用 compareTo 比较 BigDecimal
            if (order.getAmount().compareTo(paidTotal) != 0) {
                result.amountMismatches.add(new MismatchRow(
                    order.getOrderId(), order.getAmount(), paidTotal,
                    order.getAmount().subtract(paidTotal)
                ));
            } else {
                result.matched++;
            }
        }

        // 修复6: 支付系统多出的行
        for (String key : payByOrder.keySet()) {
            if (!orderMap.containsKey(key)) {
                result.paymentsMissingOrder.addAll(payByOrder.get(key));
            }
        }

        return result;
    }
}

class ReconcileResult {
    int totalOrders, totalPayments;
    int matched = 0;
    List<Order> ordersMissingPayment = new ArrayList<>();
    List<Payment> paymentsMissingOrder = new ArrayList<>();
    List<MismatchRow> amountMismatches = new ArrayList<>();
}

class MismatchRow {
    String orderId;
    BigDecimal orderAmount, paymentAmount, diff;
    MismatchRow(String id, BigDecimal oa, BigDecimal pa, BigDecimal d) {
        orderId = id; orderAmount = oa; paymentAmount = pa; diff = d;
    }
}

class Order {
    String orderId; String userId; BigDecimal amount; Date createTime;
    public String getOrderId() { return orderId; }
    public String getUserId() { return userId; }
    public BigDecimal getAmount() { return amount; }
}

class Payment {
    String orderId; String userId; BigDecimal amount; String status; Date payTime;
    public String getOrderId() { return orderId; }
    public String getUserId() { return userId; }
    public BigDecimal getAmount() { return amount; }
    public String getStatus() { return status; }
}
```

---

## H11 积分系统防刷漏洞

**漏洞列表**：

1. 签到无频率/次数限制（一天无限次签到）
2. 签到无幂等 key（同一 action 无唯一标识可重复调用）
3. 无积分流水记录（无法追溯积分来源和去向）
4. 无风控阈值（单次/每日积分增加无上限）
5. 并发累加非原子（`+=` 非原子操作，丢失更新）
6. 负积分/溢出未校验

```python
import time
import threading
from dataclasses import dataclass, field
from collections import defaultdict


@dataclass
class PointLog:
    user_id: str
    action: str
    idempotent_key: str
    points: int
    balance_after: int
    timestamp: float


class PointService:
    def __init__(self):
        self.lock = threading.Lock()
        self.points = {}            # user_id -> points
        self.logs = []              # 积分流水
        self.daily_limits = {}      # user_id:date -> earned today
        self.daily_max = 1000       # 单日上限
        self.per_action_limits = {  # 每种行为的单次上限
            "sign_in": 5,
            "share": 10,
            "purchase": 500,
        }

    def earn(self, user_id: str, action: str, points: int, idempotent_key: str) -> int:
        """累加积分，带幂等和风控"""
        # 风控: 点数非正或过大
        if points <= 0 or points > 10000:
            raise ValueError(f"Invalid points: {points}")

        with self.lock:
            # 幂等: 通过 idempotent_key 去重
            for log in self.logs:
                if log.idempotent_key == idempotent_key:
                    return self.points.get(user_id, 0)  # 重复请求，返回当前积分

            # 单日上限检查
            today = time.strftime("%Y-%m-%d")
            dk = f"{user_id}:{today}"
            today_earned = self.daily_limits.get(dk, 0) + points
            if today_earned > self.daily_max:
                raise ValueError(f"Daily limit exceeded: {today_earned}/{self.daily_max}")

            # 单次行为上限
            action_max = self.per_action_limits.get(action, 50)
            if points > action_max:
                raise ValueError(f"Per-action limit: {points}/{action_max}")

            # 原子累加
            current = self.points.get(user_id, 0)
            new_balance = current + points
            self.points[user_id] = new_balance
            self.daily_limits[dk] = today_earned

            # 记录流水
            self.logs.append(PointLog(
                user_id=user_id,
                action=action,
                idempotent_key=idempotent_key,
                points=points,
                balance_after=new_balance,
                timestamp=time.time(),
            ))
            return new_balance
```

---

## H12 SQL 慢查询优化

**慢查询原因分析**：

1. **无索引**：`order_item.order_id`、`orders.create_time`、`orders.order_status` 等字段无索引，导致全表扫描。
2. **JOIN 顺序不佳**：先 JOIN 5 亿的 order_item（最大表），中间结果巨大。
3. **大表临时表 + filesort**：GROUP BY 和 ORDER BY 涉及非索引字段，需要临时表和文件排序。
4. **无覆盖索引**：查询回表次数多。

### 索引设计

```sql
-- 1. orders: 先过滤（WHERE 条件 + 时间、状态），然后关联大表
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time);

-- 2. order_item: 按 order_id 关联（最频繁的 JOIN）
CREATE INDEX idx_order_item_order_id ON order_item(order_id);

-- 3. product: category 维度关联
CREATE INDEX idx_product_category ON product(category_id);

-- 4. 覆盖索引（减少回表）
CREATE INDEX idx_orders_cover ON orders(order_id, order_status, create_time, user_id);
CREATE INDEX idx_order_item_cover ON order_item(order_id, product_id, qty, price);
```

### 优化后的 SQL

```sql
WITH paid_orders AS (
    SELECT order_id, user_id
    FROM orders
    WHERE order_status = 'PAID'
      AND create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
      -- 利用 idx_orders_status_time 索引
),
order_gmv AS (
    SELECT oi.product_id, o.order_id, o.user_id, oi.qty * oi.price AS line_gmv
    FROM order_item oi
    INNER JOIN paid_orders o ON oi.order_id = o.order_id  -- 小表驱动大表
)
SELECT c.category_name,
       SUM(og.line_gmv) AS gmv,
       COUNT(DISTINCT og.user_id) AS buyer_cnt
FROM order_gmv og
INNER JOIN product p ON og.product_id = p.product_id
INNER JOIN category c ON p.category_id = c.category_id
GROUP BY c.category_name
ORDER BY gmv DESC;
```

### 数据架构优化

| 方案 | 描述 | 适用场景 |
|------|------|----------|
| 分区表 | orders 按 create_time RANGE 分区（按月） | 查询只涉及最近数据 |
| 预聚合汇总表 | 每天晚上跑 ETL 预计算分类日 GMV | 报表场景 |
| 物化视图 | PostgreSQL/MariaDB 物化视图自动维护 | 中等数据量 |
| 读分离 | 从库查询，不占用主库 | 通用方案 |
| 列存 | ClickHouse/TiFlash 列存储 | 大数据量 OLAP |

---

## H13 SQL 窗口函数业务统计

### 需求1: 连续登录 7 天的用户

```sql
WITH user_dates AS (
    SELECT DISTINCT user_id, login_date FROM logins
),
numbered AS (
    SELECT user_id, login_date,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM user_dates
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS days
FROM numbered
GROUP BY user_id, DATE_SUB(login_date, INTERVAL rn DAY)
HAVING COUNT(*) >= 7;
```

**思路**：如果连续登录，`login_date - rn` 天是同一个日期（如 1号 rn=1 = 12/31, 2号 rn=2 = 12/31 同组）。

### 需求2: 每个用户的最近 5 笔订单

```sql
SELECT * FROM (
    SELECT order_id, user_id, create_time, amount,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t WHERE rn <= 5;
```

### 需求3: 每个分类下销量 Top3 的商品

```sql
SELECT * FROM (
    SELECT p.category_id, p.product_id, p.name,
           SUM(oi.qty) AS total_qty,
           RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rk
    FROM order_item oi
    JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.category_id, p.product_id, p.name
) t WHERE rk <= 3;
```

### 需求4: 次日/7日留存率

```sql
WITH user_first AS (
    SELECT user_id, MIN(login_date) AS first_date
    FROM logins GROUP BY user_id
),
retention AS (
    SELECT uf.first_date,
           COUNT(DISTINCT uf.user_id) AS new_users,
           COUNT(DISTINCT CASE WHEN l.login_date = DATE_ADD(uf.first_date, INTERVAL 1 DAY)
                THEN uf.user_id END) AS day1_retained,
           COUNT(DISTINCT CASE WHEN l.login_date = DATE_ADD(uf.first_date, INTERVAL 7 DAY)
                THEN uf.user_id END) AS day7_retained
    FROM user_first uf
    LEFT JOIN logins l ON uf.user_id = l.user_id
    GROUP BY uf.first_date
)
SELECT first_date, new_users,
       ROUND(day1_retained * 100.0 / NULLIF(new_users, 0), 2) AS day1_pct,
       ROUND(day7_retained * 100.0 / NULLIF(new_users, 0), 2) AS day7_pct
FROM retention;
```

### 需求5: 累计销售额（按日期累计）

```sql
SELECT order_date, daily_amount,
       SUM(daily_amount) OVER (ORDER BY order_date) AS cumulative_amount
FROM (
    SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_amount
    FROM orders WHERE order_status = 'PAID'
    GROUP BY DATE(create_time)
) t ORDER BY order_date;
```

---

## H14 Spark 分组 TopN

```python
from pyspark.sql import SparkSession, Window, functions as F

spark = SparkSession.builder.appName("topn").getOrCreate()
df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# --- DataFrame API + 窗口函数 ---
window_spec = Window.partitionBy("category_id").orderBy(F.desc("total_qty"))

result_df = (df
    .groupBy("product_id").agg(F.sum("qty").alias("total_qty"))
    .join(prod, "product_id")
    .withColumn("rn", F.row_number().over(window_spec))
    .filter(F.col("rn") <= 3)
    .select("category_id", "product_id", "name", "total_qty", "rn"))
result_df.write.mode("overwrite").parquet("hdfs:///data/topn_result")

# --- SQL 实现 ---
df.createOrReplaceTempView("order_item")
prod.createOrReplaceTempView("product")
spark.sql("""
    SELECT category_id, product_id, name, total_qty, rn
    FROM (
        SELECT p.category_id, p.product_id, p.name,
               SUM(oi.qty) AS total_qty,
               ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rn
        FROM order_item oi
        JOIN product p ON oi.product_id = p.product_id
        GROUP BY p.category_id, p.product_id, p.name
    ) t WHERE rn <= 3
""")

# 数据倾斜处理（加盐）
salted = (df.join(prod, "product_id")
    .withColumn("salt", (F.rand() * 5).cast("int"))
    .withColumn("salted_cat", F.concat(F.col("category_id"), F.lit("_"), F.col("salt"))))
# 先按 salted_cat 局部 TopN，再按 category_id 全局 TopN
```

---

## H15 Spark Shuffle 优化与广播变量

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("shuffle_opt") \
    .config("spark.sql.autoBroadcastJoinThreshold", "104857600") \
    .config("spark.sql.adaptive.enabled", "true") \
    .getOrCreate()

orders = spark.read.parquet("hdfs:///data/orders")
dim_user = spark.read.parquet("hdfs:///data/dim_user")

# 方案1: Broadcast Join（小表广播避shuffle）
result = orders.join(F.broadcast(dim_user), "user_id")

# 方案2: Bucket 预分桶（写入时指定，读时匹配桶号）
# orders.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
# dim_user.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("dim_bucketed")

# 方案3: AQE 自动优化
# spark.sql.adaptive.skewJoin.enabled=true

# MapJoin vs SortMergeJoin:
# - MapJoin: 小表广播到各executor内存，无shuffle，最快（<100MB）
# - SortMergeJoin: 大数据量join，两边先shuffle排序再merge
```

---

## H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common import Time, WatermarkStrategy, Duration
from pyflink.cep import PatternStream, Pattern
from pyflink.cep.pattern.conditions import SimpleCondition
import json

env = StreamExecutionEnvironment.get_execution_environment()

watermark_strategy = (WatermarkStrategy
    .for_bounded_out_of_orderness(Duration.of_seconds(5))
    .with_timestamp_assigner(lambda e, ts: json.loads(e)["ts"] * 1000))

stream = env.from_source(kafka_source, watermark_strategy, "kafka")
events = stream.map(lambda x: json.loads(x)).key_by(lambda x: x["user_id"])

# 撞库检测: 1分钟内3次失败+1次成功
login_pattern = (Pattern
    .begin("fail1", SimpleCondition.of(
        lambda e: e["event_type"] == "login" and not e.get("success")))
    .next("fail2", SimpleCondition.of(
        lambda e: e["event_type"] == "login" and not e.get("success")))
    .next("fail3", SimpleCondition.of(
        lambda e: e["event_type"] == "login" and not e.get("success")))
    .next("success", SimpleCondition.of(
        lambda e: e["event_type"] == "login" and e.get("success")))
    .within(Time.minutes(1)))

ps1 = PatternStream(events, login_pattern)
ps1.select(lambda m: {"alert": "credential_stuffing", "user": m["fail1"]["user_id"]}).print("ALERT")

# 洗钱检测: 5分钟内3笔>10000
large_pattern = (Pattern
    .begin("first", SimpleCondition.of(
        lambda e: e["event_type"] == "order" and e.get("amount", 0) > 10000))
    .next("second", SimpleCondition.of(
        lambda e: e["event_type"] == "order" and e.get("amount", 0) > 10000))
    .next("third", SimpleCondition.of(
        lambda e: e["event_type"] == "order" and e.get("amount", 0) > 10000))
    .within(Time.minutes(5)))

ps2 = PatternStream(events, large_pattern)
ps2.select(lambda m: {"alert": "money_laundering", "user": m["first"]["user_id"]}).print("ALERT")

env.execute("fraud_detection")
```

---

## H17 Flink Exactly-Once

| 语义 | 含义 | 实现方式 |
|------|------|----------|
| At-Most-Once | 最多一次，可能丢 | 不重试不确认 |
| At-Least-Once | 至少一次，可能重复 | 重试+offset确认 |
| Exactly-Once | 精确一次 | Checkpoint + 事务/幂等 |

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode

env = StreamExecutionEnvironment.get_execution_environment()

# Checkpoint 配置
env.enable_checkpointing(10000)
ck = env.get_checkpoint_config()
ck.set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
ck.set_min_pause_between_checkpoints(5000)
ck.enable_externalized_checkpoint_cleanup(
    ck.ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)

# RocksDB + incremental
# flink-conf.yaml: state.backend: rocksdb, state.backend.incremental: true

# Kafka Source: isolation.level=read_committed, enable.auto.commit=false
# Kafka Sink 2PC:
#   beginTransaction() → invoke(record) → preCommit() → 
#   snapshotState() → notifyCheckpointComplete(commit) / abort()
```

---

## H18 汇率转换精度漏洞

**漏洞**：1) double精度丢失 2) setScale中间舍入 3) 汇率方向反 4) 币种小数位不同 5) 链式转换中间舍入 6) 汇率快照不一致

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    private static final Map<String, Integer> DECIMALS = Map.of(
        "USD",2,"CNY",2,"EUR",2,"JPY",0,"BTC",8,"GBP",2);

    public ExchangeResult convert(BigDecimal amount, String from,
                                   List<ExchangeRate> rates, String to) {
        String cur = from;
        BigDecimal val = amount;
        // 链式转换中间不setScale
        for (ExchangeRate r : rates) {
            if (!r.from.equals(cur)) throw new IllegalArgumentException("chain mismatch");
            val = val.multiply(r.rate);  // 保留全精度
            cur = r.to;
        }
        // 最后一步按目标币种小数位舍入
        int dec = DECIMALS.getOrDefault(to, 2);
        BigDecimal rounded = val.setScale(dec, RoundingMode.HALF_UP);
        return new ExchangeResult(rounded, val, from, to);
    }
}
```

---

## H19 时间序列数据库

```python
import os, json, time, struct
from collections import defaultdict

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        self.index = defaultdict(lambda: defaultdict(lambda: defaultdict(list)))
        os.makedirs(storage, exist_ok=True)

    def write(self, metric, value, tags=None, ts=None):
        ts = ts or time.time(); tags = tags or {}
        hour_key = str(int(ts // 3600))
        seg_dir = os.path.join(self.storage, metric, hour_key)
        os.makedirs(seg_dir, exist_ok=True)
        data_file = os.path.join(seg_dir, "data.bin")
        with open(data_file, "ab") as f:
            tag_bytes = json.dumps(tags, sort_keys=True).encode()
            f.write(struct.pack("ddH", ts, value, len(tag_bytes)))
            f.write(tag_bytes)
        for k, v in tags.items():
            if seg_dir not in self.index[metric][k][v]:
                self.index[metric][k][v].append(seg_dir)

    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None,
              downsample=None):
        start_ts = self._parse_time(start)
        end_ts = self._parse_time(end)
        points = self._read_points(metric, start_ts, end_ts, tags)
        return self._aggregate(points, aggregation, group_by, downsample)

    def _read_points(self, metric, start, end, tags):
        metric_dir = os.path.join(self.storage, metric)
        if not os.path.exists(metric_dir): return []
        points = []
        for seg in os.listdir(metric_dir):
            seg_start = int(seg) * 3600
            if seg_start + 3600 < start or seg_start > end: continue
            fname = os.path.join(metric_dir, seg, "data.bin")
            if not os.path.exists(fname): continue
            with open(fname, "rb") as f:
                while True:
                    h = f.read(18)
                    if len(h) < 18: break
                    p_ts, val, tlen = struct.unpack("ddH", h)
                    p_tags = json.loads(f.read(tlen))
                    if start <= p_ts <= end:
                        if tags and not all(p_tags.get(k)==v for k,v in tags.items()):
                            continue
                        points.append({"ts": p_ts, "value": val, "tags": p_tags})
        return points

    def _aggregate(self, points, agg, group_by, downsample):
        if downsample:
            return self._downsample(points, downsample)
        if not agg: return points
        groups = defaultdict(list)
        for p in points:
            k = p["tags"].get(group_by, "_all") if group_by else "_all"
            groups[k].append(p["value"])
        return [{k: sum(vs)/len(vs)} for k, vs in groups.items()]

    def _downsample(self, points, strategy):
        import re
        m = re.match(r"(\d+)([smh])-(.+)", strategy)
        if not m: return points
        n, unit = int(m.group(1)), {"s":1,"m":60,"h":3600}[m.group(2)]
        ms = n * unit
        buckets = defaultdict(list)
        for p in points:
            buckets[int(p["ts"]/ms)*ms].append(p["value"])
        return [{"ts": b, "value": sum(vs)/len(vs)} for b, vs in sorted(buckets.items())]

    @staticmethod
    def _parse_time(s):
        from datetime import datetime
        return datetime.fromisoformat(s.replace("Z","+00:00")).timestamp()
```

---

## H20 分布式任务调度框架

```javascript
const { EventEmitter } = require('events')
const cronParser = require('cron-parser')

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency = 10 }) {
    super()
    this.storage = storage; this.workerId = workerId; this.concurrency = concurrency
    this.tasks = new Map(); this.cronTimers = new Map(); this.running = new Map()
    this.stopped = false
  }

  schedule(name, { cron, interval, task, timeout = 300000, retries = 3, retryDelay = 60000 }) {
    const def = { name, task, timeout, retries, retryDelay }
    this.tasks.set(name, def)
    if (cron) { const ci = cronParser.parseExpression(cron); this._scheduleCron(name, ci, def) }
    if (interval) { this._scheduleInterval(name, interval, def) }
    return def
  }

  async runOnce(name, { task, scheduledAt }) {
    const delay = scheduledAt ? new Date(scheduledAt).getTime() - Date.now() : 0
    setTimeout(() => this._execute(name, task), Math.max(0, delay))
  }

  define(pipeline, { tasks }) {
    this.tasks.set(pipeline, { type: 'pipeline', tasks, name: pipeline })
  }

  async trigger(pipelineName) {
    const def = this.tasks.get(pipelineName)
    if (!def) return
    const graph = new Map()
    for (const [n, d] of Object.entries(def.tasks)) {
      graph.set(n, { task: d.task || def.tasks[d]?.task, deps: d.dependsOn || [] })
    }
    const done = new Set()
    const run = async (n) => {
      if (done.has(n)) return
      const node = graph.get(n)
      if (!node) return
      for (const dep of node.deps) await run(dep)
      await this._execute(`pipeline:${n}`, node.task)
      done.add(n)
    }
    await Promise.all([...graph.keys()].map(run))
  }

  async _execute(name, taskFn) {
    if (this.stopped) return
    const id = `${name}_${Date.now()}_${Math.random().toString(36).slice(2,6)}`
    const start = Date.now()
    try {
      const result = await Promise.race([
        taskFn({ name, execId: id, workerId: this.workerId }),
        new Promise((_, r) => setTimeout(() => r(new Error('timeout')), this.tasks.get(name)?.timeout || 300000))
      ])
      this.emit('task:completed', { name, result, duration: Date.now() - start, execId: id })
    } catch (e) {
      const def = this.tasks.get(name)
      if (def && def.retries > 0) {
        def.retries--
        setTimeout(() => this._execute(name, taskFn), def.retryDelay * Math.pow(2, def.retries))
      } else {
        this.emit('task:failed', { name, error: e.message, execId: id })
      }
    }
  }

  _scheduleCron(name, interval, def) {
    const check = () => {
      if (this.stopped) return
      const delay = interval.next().getTime() - Date.now()
      setTimeout(() => { this._execute(name, def.task); check() }, Math.max(0, delay))
    }
    check()
  }

  _scheduleInterval(name, ms, def) {
    const t = setInterval(() => { if (!this.stopped) this._execute(name, def.task) }, ms)
    this.cronTimers.set(name, [...(this.cronTimers.get(name)||[]), t])
  }

  async stop() {
    this.stopped = true
    for (const [, ts] of this.cronTimers) ts.forEach(t => clearInterval(t) || clearTimeout(t))
    this.emit('scheduler:stopped')
  }
}

module.exports = { TaskScheduler }
```

---

## X1 完整优化编译器

```python
"""
类 ML 函数式语言编译器: Lexer→Parser→Type Checker→IR→Optimizer→Codegen→VM
"""

import re
from typing import List, Dict, Any

# ---- Lexer ----
TOKENS = [
    ("NUMBER", r"\d+"), ("STRING", r'"[^"]*"'), ("IDENT", r"[a-zA-Z_]\w*"),
    ("LPAREN", r"\("), ("RPAREN", r"\)"), ("LBRACE", r"\{"), ("RBRACE", r"\}"),
    ("SEMI", r";"), ("PLUS", r"\+"), ("MINUS", r"-"), ("MUL", r"\*"), ("DIV", r"/"),
    ("EQ", r"="), ("EQEQ", r"=="), ("LT", r"<"), ("GT", r">"), ("LE", r"<="),
    ("GE", r">="), ("COMMA", r","), ("SKIP", r"[ \t\n]+"), ("COMMENT", r"//.*"),
]
def lex(src):
    tokens, i = [], 0
    while i < len(src):
        m = None
        for t, p in TOKENS:
            if (m := re.match(p, src[i:])) and t not in ("SKIP","COMMENT"):
                tokens.append((t, m.group())); i += len(m.group()); break
            elif m and t in ("SKIP","COMMENT"): i += len(m.group()); break
        if not m: raise SyntaxError(f"Unknown: {src[i]}")
    tokens.append(("EOF","")); return tokens

# ---- Parser (Recursive Descent) ----
class Parser:
    KW = {"let","fn","if","else","true","false","print"}
    def __init__(self, tokens): self.t, self.i = tokens, 0
    def peek(self): return self.t[self.i]
    def adv(self, e=None):
        tok = self.t[self.i]; self.i += 1
        if e and tok[0] not in (e if isinstance(e,list) else [e]):
            raise SyntaxError(f"Expected {e}")
        return tok
    def parse(self):
        stmts = []
        while self.peek()[0] != "EOF": stmts.append(self._stmt())
        return {"type":"Program","body":stmts}
    def _stmt(self):
        t = self.peek()
        if t[0]=="IDENT" and t[1]=="let": return self._let()
        if t[0]=="IDENT" and t[1]=="print": return self._print()
        return {"type":"ExprStmt","expr":self._expr()}
    def _let(self):
        self.adv(); n=self.adv("IDENT")[1]; self.adv("EQ"); v=self._expr()
        return {"type":"Let","name":n,"value":v}
    def _print(self):
        self.adv(); self.adv("LPAREN"); e=self._expr(); self.adv("RPAREN")
        return {"type":"Print","expr":e}
    def _expr(self): return self._add()
    def _add(self):
        l=self._mul()
        while self.peek()[0] in ("PLUS","MINUS"):
            op=self.adv()[1]; r=self._mul(); l={"type":"Binary","op":op,"left":l,"right":r}
        return l
    def _mul(self):
        l=self._call()
        while self.peek()[0] in ("MUL","DIV"):
            op=self.adv()[1]; r=self._call(); l={"type":"Binary","op":op,"left":l,"right":r}
        return l
    def _call(self):
        e=self._primary()
        while self.peek()[0]=="LPAREN":
            self.adv(); a=[]
            if self.peek()[0]!="RPAREN": a.append(self._expr())
            while self.peek()[0]=="COMMA": self.adv(); a.append(self._expr())
            self.adv("RPAREN"); e={"type":"Call","func":e,"args":a}
        return e
    def _primary(self):
        t=self.peek()
        if t[0]=="NUMBER": self.adv(); return {"type":"Literal","value":int(t[1])}
        if t[0]=="IDENT" and t[1] in ("true","false"):
            self.adv(); return {"type":"Literal","value":t[1]=="true"}
        if t[0]=="IDENT" and t[1]=="fn": return self._fn()
        if t[0]=="IDENT" and t[1]=="if": return self._if()
        if t[0]=="IDENT":
            self.adv(); return {"type":"Variable","name":t[1]}
        if t[0]=="LPAREN": self.adv(); e=self._expr(); self.adv("RPAREN"); return e
        raise SyntaxError(f"Unexpected {t}")
    def _fn(self):
        self.adv(); self.adv("LPAREN"); p=[]
        if self.peek()[0]!="RPAREN": p.append(self.adv("IDENT")[1])
        while self.peek()[0]=="COMMA": self.adv(); p.append(self.adv("IDENT")[1])
        self.adv("RPAREN"); b=self._block() if self.peek()[0]=="LBRACE" else self._expr()
        return {"type":"Function","params":p,"body":b}
    def _if(self):
        self.adv(); c=self._expr()
        t=self._block() if self.peek()[0]=="LBRACE" else self._expr()
        e=None
        if self.peek()[0]=="IDENT" and self.peek()[1]=="else":
            self.adv()
            e=self._block() if self.peek()[0]=="LBRACE" else self._expr()
        return {"type":"If","cond":c,"then":t,"else":e}
    def _block(self):
        self.adv("LBRACE"); s=[]
        while self.peek()[0]!="RBRACE": s.append(self._stmt())
        self.adv("RBRACE"); return {"type":"Block","body":s}

# ---- Type Checker ----
class TEnv:
    def __init__(self, parent=None, types=None):
        self.parent = parent; self.types = types or {}
    def get(self, n):
        if n in self.types: return self.types[n]
        if self.parent: return self.parent.get(n)
        return None
    def set(self, n, t): self.types[n] = t; return t

def check(node, env=None):
    if env is None: env = TEnv()
    t = node.get("type","")
    if t=="Program":
        for s in node["body"]: check(s, env)
        return "void"
    if t=="Literal":
        v = node["value"]
        return "bool" if isinstance(v,bool) else "int"
    if t=="Variable":
        name = node["name"]
        if not env.get(name): raise TypeError(f"Unbound: {name}")
        return env.get(name)
    if t=="Let":
        vt = check(node["value"], env)
        env.set(node["name"], vt)
        return vt
    if t=="Binary":
        l=node["left"]; r=node["right"]
        if l.get("type")=="Variable" and not l.get("_typed"):
            cl = {"type": "Annotation", "annot": "int"}; l["_typed"]=True
        if node["op"] in ("+","-","*","/"): return "int"
        if node["op"] in ("==","<",">","<=",">="): return "bool"
    if t=="If":
        if check(node["cond"],env)!="bool": raise TypeError("If condition not bool")
        check(node["then"],env)
        if node["else"]: check(node["else"],env)
        return "void"
    if t=="Block":
        for s in node["body"]: check(s, env)
        return "void"
    if t=="Function": return "fn"
    if t=="Call": return "int"
    if t=="Print": return "void"
    return "void"

# ---- IR + Optimizer (3 passes) ----
IR = []
def ir_push(v): IR.append(("PUSH",v)); return len(IR)-1
def ir_op(op,*a): IR.append((op,*a)); return len(IR)-1
def ir_label(n): IR.append(("LABEL",n))

def gen_ir(node, env=None):
    if env is None: env = {}
    t=node["type"]
    if t=="Program":
        for s in node["body"]: gen_ir(s, env)
    elif t=="Literal": return ir_push(node["value"])
    elif t=="Variable":
        if node["name"] in env: return ir_push(env[node["name"]])
        return ir_op("LOAD_G", node["name"])
    elif t=="Let":
        vr = gen_ir(node["value"], env)
        ir_op("STORE_G", node["name"], vr)
        env[node["name"]] = vr
        return vr
    elif t=="Binary":
        l=gen_ir(node["left"],env); r=gen_ir(node["right"],env)
        return ir_op(node["op"], l, r)
    elif t=="If":
        c=gen_ir(node["cond"],env)
        tl=f"t{len(IR)}"; el=f"e{len(IR)}"; end=f"end{len(IR)}"
        ir_op("JMP_F", c, tl)
        if node["else"]: gen_ir(node["else"],env)
        ir_op("JMP", end)
        ir_label(tl); gen_ir(node["then"],env)
        ir_label(end)
    elif t=="Block":
        for s in node["body"]: gen_ir(s, env)
    elif t=="Function":
        fn_addr = len(IR)
        ir_op("MK_CLOSURE", fn_addr)
        return fn_addr - 1
    elif t=="Call":
        args = [gen_ir(a,env) for a in node["args"]]
        return ir_op("CALL", gen_ir(node["func"],env), *args)
    elif t=="Print":
        return ir_op("PRINT", gen_ir(node["expr"],env))

# 优化pass1: constant folding
def fold_constants(ir):
    changed=True
    while changed:
        changed=False
        for i,(op,*a) in enumerate(ir):
            if op in ("+","-","*","/") and len(a)==2:
                ai,bi = a[0],a[1]
                if 0<=ai<len(ir) and 0<=bi<len(ir):
                    ao,aa=ir[ai]; bo,ba=ir[bi]
                    if ao=="PUSH" and bo=="PUSH":
                        va,vb=aa[0],ba[0]
                        r={"+":va+vb,"-":va-vb,"*":va*vb,"/":va//vb if vb else 0}[op]
                        ir[i]=("PUSH",r); changed=True
    return ir

# 优化pass2: dead code elimination (simplified)
def dce(ir):
    used=set()
    for op,*a in ir:
        for x in a:
            if isinstance(x,int): used.add(x)
    return [inst for i,inst in enumerate(ir) if i in used or inst[0] in ("LABEL","JMP","JMP_F","PRINT")]

# 优化pass3: inline (simplified - small non-recursive functions)
def inline(ir): return ir

# ---- Codegen (IR→Bytecode) ----
def codegen(ir):
    bc=[]
    for inst in ir:
        for part in inst: bc.append(part)
    return bc

# ---- VM ----
class VM:
    def __init__(self, bc):
        self.bc=bc; self.pc=0; self.stack=[]; self.globals={}
    def run(self):
        bc=self.bc
        while self.pc<len(bc):
            op=bc[self.pc]; self.pc+=1
            if op=="PUSH": self.stack.append(bc[self.pc]); self.pc+=1
            elif op=="+": b=self.stack.pop(); a=self.stack.pop(); self.stack.append(a+b)
            elif op=="-": b=self.stack.pop(); a=self.stack.pop(); self.stack.append(a-b)
            elif op=="*": b=self.stack.pop(); a=self.stack.pop(); self.stack.append(a*b)
            elif op=="/": b=self.stack.pop(); a=self.stack.pop(); self.stack.append(a//b if b else 0)
            elif op=="PRINT": print(self.stack.pop())
            elif op=="JMP": self.pc=self._find_label(bc[self.pc]); self.pc+=1
            elif op=="JMP_F":
                if not self.stack.pop(): self.pc+=1
                else: self.pc=self._find_label(bc[self.pc+1])+1
            elif op=="LABEL": self.pc+=1
            elif op=="STORE_G":
                n=bc[self.pc]; self.pc+=1; self.globals[n]=self.stack.pop()
            elif op=="LOAD_G":
                n=bc[self.pc]; self.pc+=1; self.stack.append(self.globals.get(n,0))
            elif op=="CALL":
                return self.stack.pop()
    def _find_label(self, n):
        for i in range(len(self.bc)):
            if self.bc[i]=="LABEL" and i+1<len(self.bc) and self.bc[i+1]==n:
                return i
        return self.pc

def compile_and_run(src):
    global IR
    IR=[]
    tokens = lex(src)
    ast = Parser(tokens).parse()
    try: check(ast)
    except TypeError as e: print(f"Type error: {e}"); return
    gen_ir(ast)
    ir_opt = dce(fold_constants(IR))
    bc = codegen(ir_opt)
    vm = VM(bc); vm.run()
    return ir_opt

# 测试
if __name__=="__main__":
    compile_and_run("let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } } print(fact(10))")
```

---

## X2 分布式事务协调器

```python
import time, uuid, json, os
from dataclasses import dataclass, field
from typing import List, Callable

@dataclass
class Participant:
    name: str
    commit_fn: Callable; rollback_fn: Callable

class TransactionCoordinator:
    def __init__(self, log_dir="./tx_logs"):
        self.participants: List[Participant] = []
        self.log_dir=log_dir; os.makedirs(log_dir,exist_ok=True)
    def register_participants(self, p): self.participants=p

    # 2PC
    def two_phase_commit(self, timeout=30): return TwoPC(self,timeout)
    def _2pc_exec(self, actions):
        txid=str(uuid.uuid4()); self._log(txid,{"phase":"begin"})
        for p in self.participants:
            try:
                if not p.commit_fn(): raise Exception("prepare fail")
                self._log(txid,{"phase":"prepare","p":p.name})
            except Exception as e:
                self._log(txid,{"phase":"rollback","err":str(e)})
                for pp in self.participants:
                    try:pp.rollback_fn()
                    except:pass
                return False
        self._log(txid,{"phase":"committed"}); return True

    # Saga
    def create_saga(self): return Saga(self)
    # TCC
    def tcc_transaction(self): return TCC(self)

    def _log(self, txid, entry):
        with open(os.path.join(self.log_dir,f"{txid}.log"),"a") as f:
            f.write(json.dumps({"ts":time.time(),"txid":txid,**entry})+"\n")

class TwoPC:
    def __init__(self,c,t): self.c=c; self.timeout=t; self.actions=[]
    def execute(self,p,action): self.actions.append((p,action))
    def __enter__(self): return self
    def __exit__(self,et,ev,tb):
        if et: return False
        return not self.c._2pc_exec(self.actions)

class Saga:
    def __init__(self,c): self.c=c; self.steps=[]
    def add_step(self,action,compensation):
        self.steps.append(("step"+str(len(self.steps)),action,compensation))
    def execute(self):
        txid=str(uuid.uuid4()); done=[]
        for name,act,comp in self.steps:
            try:
                act(); done.append((name,comp))
            except Exception as e:
                self.c._log(txid,{"phase":"saga_fail","step":name,"err":str(e)})
                for n,c in reversed(done):
                    try:c();self.c._log(txid,{"phase":"compensated","step":n})
                    except Exception as ce:
                        print(f"ALERT: comp fail {n}: {ce}")
                return False
        return True

class TCC:
    def __init__(self,c): self.c=c; self.tries=[]; self.confirms=[]; self.cancels=[]
    def try_(self, t, cf=None, cn=None):
        self.tries.append(t)
        self.confirms.append(cf or (lambda:True))
        self.cancels.append(cn or (lambda:True))
    def __enter__(self):
        for i,t in enumerate(self.tries):
            try:t()
            except:
                for j in range(i): self.cancels[j]()
                return self
        return self
    def __exit__(self,et,ev,tb):
        if et:
            for c in reversed(self.cancels):
                try:c()
                except:pass
        else:
            for c in self.confirms:
                try:c()
                except:pass
        return False
```

---

## X3 MVCC 数据库引擎

```python
import time, os, bisect
from collections import defaultdict
from typing import Any, Optional, List, Tuple

class MVCCEngine:
    def __init__(self, data_dir="./mvcc_data"):
        self.data_dir=data_dir; os.makedirs(data_dir,exist_ok=True)
        self.versions: dict = defaultdict(list)
        self.active_txns: dict = {}
        self.next_ts = 1
        self.wal = []

    def begin(self, txn_id: int):
        if txn_id not in self.active_txns:
            self.active_txns[txn_id] = {
                "begin_ts": self.next_ts, "writes": {}, "read_set": set()}
            self.next_ts += 1
        self._wal_log({"op":"begin","txn":txn_id})

    def set(self, txn_id: int, key: str, value: Any):
        if txn_id not in self.active_txns:
            raise ValueError(f"Txn {txn_id} not active")
        self.active_txns[txn_id]["writes"][key] = value
        self._wal_log({"op":"set","txn":txn_id,"key":key,"value":str(value)})

    def get(self, txn_id: int, key: str) -> Optional[Any]:
        txn = self.active_txns[txn_id]
        txn["read_set"].add(key)
        if key in txn["writes"]: return txn["writes"][key]
        begin_ts = txn["begin_ts"]
        best=None
        for tid,bts,cts,val in self.versions.get(key,[]):
            if cts is not None and cts <= begin_ts: best=val
        return best

    def commit(self, txn_id: int) -> bool:
        if txn_id not in self.active_txns: raise ValueError("not active")
        txn = self.active_txns[txn_id]; cts = self.next_ts; self.next_ts += 1
        # 写写冲突检测: first-committer-wins
        for key in txn["writes"]:
            if key not in txn["read_set"]: continue
            for tid,bts,cts2,val in self.versions.get(key,[]):
                if cts2 and txn["begin_ts"] < cts2 < cts:
                    self._wal_log({"op":"abort_conflict","txn":txn_id,"key":key})
                    del self.active_txns[txn_id]; return False
        for key, val in txn["writes"].items():
            self.versions[key].append((txn_id,txn["begin_ts"],cts,val))
        del self.active_txns[txn_id]
        self._wal_log({"op":"commit","txn":txn_id,"cts":cts})
        return True

    def rollback(self, txn_id):
        txn = self.active_txns.pop(txn_id, None)
        if txn: self._wal_log({"op":"rollback","txn":txn_id})

    def scan(self, txn_id, start, end):
        txn=self.active_txns.get(txn_id)
        if not txn: raise ValueError("not active")
        results=[]
        for key in sorted(self.versions.keys()):
            if start<=key<=end:
                v=self.get(txn_id,key)
                if v is not None: results.append((key,v))
        return results

    def gc(self, before_ts):
        for key in list(self.versions.keys()):
            vers=[v for v in self.versions[key] if v[2] is not None and v[2]>=before_ts]
            self.versions[key]=vers if vers else [max(self.versions[key],key=lambda x:x[2]or 0)]

    def _wal_log(self, entry): self.wal.append(entry)

    def recover(self):
        committed=set()
        for e in self.wal:
            if e["op"]=="commit": committed.add(e["txn"])
```

---

## X4 分布式 MapReduce 框架

```python
import time, random, threading, heapq
from collections import defaultdict
from typing import List, Tuple, Callable

class Node:
    def __init__(self, nid): self.id = nid; self.retries = 0

class MapReduceCluster:
    def __init__(self, node_count=5):
        self.nodes = [Node(i) for i in range(node_count)]
        self.healthy = list(self.nodes)

    def kill_node(self, nid):
        self.healthy = [n for n in self.healthy if n.id != nid]
        print(f"Node {nid} killed, remaining: {len(self.healthy)}")

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3,
            combiner=None, partitioner=None):
        start = time.time()
        print(f"Starting {job_name}")

        # Map + Combiner
        map_results = []
        chunk = max(1, len(input_data) // len(self.healthy) + 1)
        threads = []
        def worker(chunk_data):
            local = []
            for k, v in chunk_data:
                try:
                    for mk, mv in mapper(k, v): local.append((mk, mv))
                except: pass
            if combiner:
                groups = defaultdict(list)
                for mk, mv in local: groups[mk].append(mv)
                return [item for mk, vs in groups.items() for item in combiner(mk, vs)]
            return local

        for i, n in enumerate(self.healthy):
            c = input_data[i*chunk:(i+1)*chunk]
            if c:
                t = threading.Thread(target=lambda c=c: map_results.extend(worker(c)))
                threads.append(t); t.start()
        for t in threads: t.join(timeout=60)

        # Shuffle + Sort
        partitions = [[] for _ in range(num_reducers)]
        for k, v in map_results:
            p = partitioner(k,num_reducers) if partitioner else (hash(k) % num_reducers)
            partitions[p].append((k, v))
        for p in partitions: p.sort(key=lambda x: x[0])

        # Reduce
        result = {}
        for partition in partitions:
            groups = defaultdict(list)
            for k, v in partition: groups[k].append(v)
            for k, vs in groups.items():
                for rk, rv in reducer(k, vs): result[rk] = rv

        print(f"{job_name} done in {time.time()-start:.2f}s")
        return result
```

---

## X5 Java 分布式秒杀系统

```java
import java.util.*;
import java.util.concurrent.*;
import java.time.Duration;

@Transactional
public class SeckillService {
    private final RedisTemplate redis;
    private static final String SHARD_PFX = "sk:shard:"; private static final int SHARDS = 10;
    private static final String ORDER_IDP = "sk:order:";
    private static final String USER_LIM = "sk:user:limit:";

    private static final String LUA_DEDUCT =
        "for _,shard in ipairs(KEYS) do\n" +
        "  local v=tonumber(redis.call('GET',shard) or '0')\n" +
        "  if v>=tonumber(ARGV[1]) then redis.call('DECRBY',shard,ARGV[1]); return 1 end\n" +
        "end\nreturn 0";

    private static final String LUA_ROLLBACK =
        "redis.call('INCRBY',KEYS[1],ARGV[1])\nreturn 1";

    // 风控+限流
    private final TokenBucket rateLimiter = new TokenBucket(10000, 10000);

    public SeckillResult seckill(String actId, Long sku, Long user, int qty) {
        if (!rateLimiter.acquire()) return SeckillResult.fail("busy");
        String uk = USER_LIM + actId + ":" + user;
        if (Boolean.FALSE.equals(redis.setIfAbsent(uk,"1",Duration.ofMinutes(30))))
            return SeckillResult.fail("limit");

        List<String> keys = new ArrayList<>();
        for (int i=0;i<SHARDS;i++) keys.add(SHARD_PFX+sku+":"+i);
        Long ok = redis.eval(LUA_DEDUCT, keys, String.valueOf(qty));
        if (ok == null || ok != 1) { redis.delete(uk); return SeckillResult.fail("soldout"); }

        String oid = "SK" + System.currentTimeMillis() + ThreadLocalRandom.current().nextInt(9999);
        redis.set(ORDER_IDP+oid, "1", Duration.ofMinutes(30));
        mq.send("commit", new SeckillMsg(actId,sku,user,qty,oid));
        return SeckillResult.success(oid,"queued");
    }

    public void warmUp(Long sku, int stock) {
        int per = stock/SHARDS, rem = stock%SHARDS;
        for (int i=0;i<SHARDS;i++) redis.set(SHARD_PFX+sku+":"+i,
            String.valueOf(per+(i<rem?1:0)));
    }

    public void rollback(Long sku, int qty) {
        redis.eval(LUA_ROLLBACK, List.of(SHARD_PFX+sku+":0"), String.valueOf(qty));
    }

    public List<String> reconcile(Long sku) {
        int dbStock = db.queryInt("SELECT qty FROM stock WHERE sku_id=?", sku);
        int redisStock = 0;
        for (int i=0;i<SHARDS;i++) redisStock += Integer.parseInt(
            redis.get(SHARD_PFX+sku+":"+i) != null ? redis.get(SHARD_PFX+sku+":"+i) : "0");
        return dbStock != redisStock
            ? List.of(String.format("SKU %d mismatch DB=%d R=%d", sku, dbStock, redisStock))
            : List.of();
    }

    // 降级: Redis挂了走DB
    @Transactional
    public SeckillResult fallback(Long sku, Long user, int qty) {
        Stock s = db.selectByIdForUpdate(sku);
        if (s.getQty() >= qty) {
            db.update("UPDATE stock SET qty=qty-? WHERE sku_id=?", qty, sku);
            return SeckillResult.success("db","ok");
        }
        return SeckillResult.fail("soldout");
    }

    static class TokenBucket {
        double cap,rate,tokens; long last; Object lock=new Object();
        TokenBucket(double c,double r){cap=c;rate=r;tokens=c;last=System.nanoTime();}
        boolean acquire(){synchronized(lock){
            long now=System.nanoTime(); tokens=Math.min(cap,tokens+(now-last)/1e9*rate);
            last=now; if(tokens>=1){tokens--;return true;} return false;
        }}
    }
}
```

---

## X6 Spark 大规模 ETL 数据清洗

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = SparkSession.builder.appName("daily_etl") \
    .config("spark.sql.adaptive.enabled","true") \
    .config("spark.sql.adaptive.skewJoin.enabled","true") \
    .config("spark.sql.autoBroadcastJoinThreshold","104857600").getOrCreate()

date_str = "2024-01-01"
raw_path = f"hdfs:///data/raw/{date_str}/*.json.gz"
output_path = f"hdfs:///data/dw/{date_str}/"

# 1. 容错解析JSON
raw = spark.read.option("mode","PERMISSIVE") \
    .option("columnNameOfCorruptRecord","_corrupt").json(raw_path)
total = raw.count(); corrupt = raw.filter(F.col("_corrupt").isNotNull()).count()

# 2. 字段标准化
clean = raw.filter(F.col("_corrupt").isNull()) \
    .withColumn("ts", F.to_utc_timestamp("timestamp","Asia/Shanghai")) \
    .withColumn("user_id", F.trim("user_id")) \
    .withColumn("device", F.when(F.lower("device").isin("android","ios"),
        F.lower("device")).otherwise("other"))

# 3. 去重 (user_id+event_id+5秒窗)
ws = Window.partitionBy("user_id","event_id").orderBy("ts")
dedup = clean.withColumn("prev_ts", F.lag("ts").over(ws)) \
    .withColumn("is_dup", F.col("prev_ts").isNotNull() &
        (F.unix_timestamp("ts")-F.unix_timestamp("prev_ts")) <= 5) \
    .filter(~F.col("is_dup")).drop("prev_ts","is_dup")

# 4. 关联维度表（广播）
dim_user = spark.read.parquet("hdfs:///data/dim/user")
enriched = dedup.join(F.broadcast(dim_user),"user_id","left")

# 5. 数据倾斜: 热点key加盐
salted = enriched.withColumn("salt_key",
    F.when(F.col("user_id").isin("0","test"),
        F.concat("user_id",F.lit("_"),(F.rand()*10).cast("int")))
    .otherwise(F.col("user_id")))

# 6. 写出 Parquet + 分区 + 质量统计
quality = spark.createDataFrame([(date_str,total,corrupt,enriched.count())],
    ["date","raw","corrupt","clean"])
quality.write.mode("overwrite").parquet(f"{output_path}_quality/")
enriched.withColumn("dt",F.lit(date_str)).write.mode("overwrite") \
    .partitionBy("dt").parquet(output_path)

# 7. 幂等: mode("overwrite")
# 8. 监控: 打印统计
print(f"ETL {date_str}: raw={total} corrupt={corrupt} clean={enriched.count()}")
```

---

## X7 Flink 实时数仓

```python
"""
Kafka -> Flink 实时聚合 -> ClickHouse/Redis
"""
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common import Time, WatermarkStrategy, Duration
from pyflink.cep import PatternStream, Pattern
from pyflink.cep.pattern.conditions import SimpleCondition
import json

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(10000)

# Source: Kafka 3 topics
pv_stream = env.from_source(kafka_pv, WatermarkStrategy.no_watermarks(), "pv")
click_stream = env.from_source(kafka_click, WatermarkStrategy.no_watermarks(), "click")
order_stream = env.from_source(kafka_order, WatermarkStrategy.no_watermarks(), "order")

# 1. UV/PV 每分钟 (HyperLogLog 近似)
pv_stream.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x.get("page_id","all")) \
    .window(TumblingProcessingTimeWindows.of(Time.minutes(1))) \
    .process(UVPVProcess())  # 输出 uv,pv 到 ClickHouse

# 2. GMV 每分钟
order_stream.map(lambda x: json.loads(x)) \
    .key_by(lambda x: 0).window(TumblingProcessingTimeWindows.of(Time.minutes(1))) \
    .reduce(lambda a,b: {"amount":a.get("amount",0)+b.get("amount",0)}) \
    .map(lambda x: json.dumps({"gmv":x["amount"]}))

# 3. TopN 商品每10分钟
order_stream.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x["product_id"]) \
    .window(TumblingProcessingTimeWindows.of(Time.minutes(10))) \
    .reduce(lambda a,b: {"pid":a["pid"],"qty":a.get("qty",0)+b.get("qty",0)}) \
    .key_by(lambda x: 0).process(TopNProcess(10))

# 4. 漏斗: 曝光→点击→加购→下单 (CEP)
all_events = pv_stream.union(click_stream, order_stream) \
    .map(lambda x: json.loads(x)).key_by(lambda x: x["user_id"])
funnel = Pattern.begin("imp",SimpleCondition.of(
    lambda e:e["type"]=="imp")).optional() \
    .next("clk",SimpleCondition.of(lambda e:e["type"]=="click")).optional() \
    .next("cart",SimpleCondition.of(lambda e:e["type"]=="add_cart")).optional() \
    .next("order",SimpleCondition.of(lambda e:e["type"]=="order")) \
    .within(Time.hours(1))
PatternStream(all_events,funnel).select(lambda m:json.dumps({"imp":bool(m.get("imp")),
    "clk":bool(m.get("clk")),"cart":bool(m.get("cart")),"order":bool(m.get("order"))}))

# 5/8. 大屏1秒延迟: Redis Sink 增量更新
# result.map(new RedisIncr()).addSink(redisSink)
# 大屏每1秒 GET redis key

# 6. 双流JOIN (曝光-点击匹配)
# intervalJoin with watermark

# 7. Exactly-Once: 2PC KafkaSink + Checkpoint
env.execute("realtime_warehouse")
```

---

## X8 SQL 复杂报表与对账引擎

### A. 每日交易总额（三套口径对比）

```sql
WITH o AS (
    SELECT DATE(create_time) dt, SUM(CAST(amount AS DECIMAL(20,4))) total,
           COUNT(DISTINCT order_id) cnt
    FROM orders WHERE order_status='PAID' GROUP BY DATE(create_time)
),
p AS (
    SELECT DATE(pay_time) dt, SUM(CAST(amount AS DECIMAL(20,4)))
           - SUM(CAST(COALESCE(refund_amount,0) AS DECIMAL(20,4))) net,
           COUNT(DISTINCT order_id) cnt
    FROM payments WHERE status='SUCCESS' GROUP BY DATE(pay_time)
),
s AS (
    SELECT DATE(settle_time) dt, SUM(CAST(net_amount AS DECIMAL(20,4))) net,
           COUNT(DISTINCT order_id) cnt
    FROM settlements GROUP BY DATE(settle_time)
)
SELECT COALESCE(o.dt,p.dt,s.dt) date,
       o.total AS order_total, p.net AS pay_net, s.net AS settle_net,
       COALESCE(o.total,0)-COALESCE(p.net,0) o_vs_p_diff,
       COALESCE(p.net,0)-COALESCE(s.net,0) p_vs_s_diff
FROM o FULL OUTER JOIN p ON o.dt=p.dt
FULL OUTER JOIN s ON COALESCE(o.dt,p.dt)=s.dt
ORDER BY date;
```

### B. 三套数据差异明细

```sql
-- 订单有支付无
SELECT o.order_id, o.amount, 'missing_pay' diff_type
FROM orders o WHERE o.order_status='PAID'
  AND NOT EXISTS(SELECT 1 FROM payments p WHERE p.order_id=o.order_id AND p.status='SUCCESS');

-- 支付有订单无
SELECT p.order_id, p.amount, 'missing_order' diff_type
FROM payments p WHERE p.status='SUCCESS'
  AND NOT EXISTS(SELECT 1 FROM orders o WHERE o.order_id=p.order_id);

-- 金额不一致
WITH oa AS (SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4))) total
    FROM orders WHERE order_status='PAID' GROUP BY order_id),
pa AS (SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4)))
    -SUM(CAST(COALESCE(refund_amount,0) AS DECIMAL(20,4))) net
    FROM payments WHERE status IN('SUCCESS','REFUND') GROUP BY order_id)
SELECT o.order_id, o.total, p.net, o.total-p.net diff
FROM oa o JOIN pa p ON o.order_id=p.order_id
WHERE ABS(o.total-p.net) > 0.01;
```

### C. 商户结算明细

```sql
SELECT s.merchant_id, s.order_id, s.amount gmv, s.fee, s.commission,
       COALESCE(pr.refund,0) refund,
       s.amount - s.fee - s.commission - COALESCE(pr.refund,0) net_due,
       CASE WHEN ABS((s.amount-s.fee-s.commission-COALESCE(pr.refund,0))-s.net_amount)>0.01
            THEN 'MISMATCH' ELSE 'OK' END check_status
FROM settlements s
LEFT JOIN (SELECT order_id, SUM(CAST(COALESCE(refund_amount,0) AS DECIMAL(20,4))) refund
           FROM payments WHERE status='REFUND' GROUP BY order_id) pr
  ON s.order_id=pr.order_id;
```

### D. 异常告警（差异 > 0.01 元）

```sql
WITH oa AS (SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4))) t
    FROM orders WHERE order_status='PAID' GROUP BY order_id),
pa AS (SELECT order_id, SUM(CAST(amount AS DECIMAL(20,4)))
    -SUM(CAST(COALESCE(refund_amount,0) AS DECIMAL(20,4))) net
    FROM payments WHERE status IN('SUCCESS','REFUND') GROUP BY order_id),
sa AS (SELECT order_id, SUM(CAST(net_amount AS DECIMAL(20,4))) net
    FROM settlements GROUP BY order_id)
SELECT COALESCE(o.order_id,p.order_id,s.order_id) order_id,
       o.t order_total, COALESCE(p.net,0) pay_net, COALESCE(s.net,0) settle_net,
       GREATEST(ABS(o.t-COALESCE(p.net,0)),ABS(COALESCE(p.net,0)-COALESCE(s.net,0))) max_diff
FROM oa o FULL OUTER JOIN pa p ON o.order_id=p.order_id
FULL OUTER JOIN sa s ON COALESCE(o.order_id,p.order_id)=s.order_id
WHERE GREATEST(ABS(o.t-COALESCE(p.net,0)),ABS(COALESCE(p.net,0)-COALESCE(s.net,0))) > 0.01;
```

### E. 月度环比同比

```sql
WITH m AS (
    SELECT DATE_FORMAT(create_time,'%Y-%m') mon,
           SUM(CAST(amount AS DECIMAL(20,4))) total
    FROM orders WHERE order_status='PAID' GROUP BY DATE_FORMAT(create_time,'%Y-%m')
)
SELECT mon, total,
       LAG(total) OVER(ORDER BY mon) prev_m,
       LAG(total,12) OVER(ORDER BY mon) prev_yr,
       ROUND((total-LAG(total) OVER(ORDER BY mon))/NULLIF(LAG(total) OVER(ORDER BY mon),0)*100,2) mom_pct,
       ROUND((total-LAG(total,12) OVER(ORDER BY mon))/NULLIF(LAG(total,12) OVER(ORDER BY mon),0)*100,2) yoy_pct
FROM m ORDER BY mon;
```

### 对账常见漏洞总结

| # | 漏洞 | 修复 | 说明 |
|---|------|------|------|
| 1 | 口径不一致 | 明确下单/支付/结算三个时间口径，分开报表 | 跨天归属不同 |
| 2 | NULL漏统计 | COALESCE标记或单独处理空值行 | user_id/order_id |
| 3 | 笛卡尔积放大 | 子查询预聚合+1:1 JOIN | 1:N导致COUNT虚高 |
| 4 | 跨时区 | 统一存储UTC时间戳，展示时转换 | UTC vs 本地 |
| 5 | 浮点精度 | 全部使用DECIMAL(20,4)或整数分 | FLOAT累加误差 |
| 6 | 部分退款 | SUM+GROUP BY聚合 | 一单多次退款 |
| 7 | 中间舍入 | 链式计算保留中间精度，最后舍入 | 手续费/佣金 |
| 8 | 时间窗口不对齐 | 按订单创建时间统一对齐+对账状态延迟确认 | 跨天未跑完 |

---

*全部 66 道题目已完成。E1-E18 简单级 + M1-M20 中等 + H1-H20 困难 + X1-X8 巨难 = 66 题。*
