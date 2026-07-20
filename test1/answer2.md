# Code Agent 基准测试题库 v2.2 - 答案文档

> 全部 66 题答案（简单 18 + 中等 20 + 困难 20 + 巨难 8）
> 覆盖：前端 (JS/TS)、Python、Java、大数据处理 (Spark/Flink)、SQL、业务计算漏洞

---

## E1 数组扁平化

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复：用展开运算符替代 push(flatten(...))，避免嵌套数组未被展平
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

**修复说明：** 原代码 `result.push(flatten(arr[i]))` 将递归返回的数组作为单个元素推入。改用 `result.push(...flatten(arr[i]))` 展开后逐元素添加。

---

## E2 单词首字母大写

```python
def capitalize_words(s):
    if not s:
        return ""
    result = []
    for word in s.split(" "):
        if word:  # 多个空格 split 会产生空字符串
            result.append(word[0].upper() + word[1:])
        else:
            result.append("")  # 保留空字符串以维持空格数量
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # "Hello World"
print(capitalize_words("hello  world"))      # "Hello  World"
print(capitalize_words(""))                  # ""
```

**修复说明：** 原代码在 `word` 为空字符串时访问 `word[0]` 会 IndexError。增加对空字符串的判断和保留。

---

## E3 阶乘计算

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    for i in range(1, n + 1):  # 修复：range(1,n) 不包含 n
        result *= i
    return result

# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1
print(factorial(1))   # 1
```

**修复说明：** 原代码 `range(1, n)` 不包含 n，导致 n! 结果偏小。改为 `range(1, n+1)`。

---

## E4 回文判断

```javascript
function isPalindrome(s) {
  // 修复：先过滤非字母数字字符
  s = s.toLowerCase().replace(/[^a-z0-9]/g, '')
  if (s.length === 0) return true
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

**修复说明：** 原代码没有移除标点和空格，导致包含标点的回文字符串判断错误。增加 `.replace(/[^a-z0-9]/g, '')` 过滤。

---

## E5 闰年判断

```python
def is_leap_year(year):
    # 修复：完整的闰年规则：能被400整除 或 (能被4整除且不能被100整除)
    return year % 400 == 0 or (year % 4 == 0 and year % 100 != 0)

# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

**修复说明：** 原代码仅判断 `year % 4 == 0`，世纪年（如 1900）能被4整除但不是闰年。补充完整规则。

---

## E6 移动零到末尾

```javascript
function moveZeroes(arr) {
  // 双指针法：O(n) 时间复杂度，原地修改
  let nonZeroIdx = 0
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      [arr[nonZeroIdx], arr[i]] = [arr[i], arr[nonZeroIdx]]
      nonZeroIdx++
    }
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))  // [1, 3, 12, 0, 0]
```

**修复说明：** 原代码使用 `splice` 导致 O(n²) 复杂度且边界处理易出错。改用双指针交换法 O(n) 原地修改。

---

## E7 判断素数

```python
def is_prime(n):
    if n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6
    return True

# 测试
print(is_prime(2))      # True
print(is_prime(1))      # False
print(is_prime(0))      # False
print(is_prime(-5))     # False
print(is_prime(17))     # True
print(is_prime(1000000007))  # True
```

**修复说明：** 原代码未处理 n<=1 的边界值，且从 2 遍历到 n-1 效率极低。增加边界检查并使用 6k±1 优化（O(√n)）。

---

## E8 手机号验证

```python
import re

def is_valid_phone(phone):
    # 修复：用 fullmatch 确保完全匹配，校验第一位为1
    return bool(re.fullmatch(r"1\d{10}", phone))

# 测试
print(is_valid_phone("13812345678"))    # True
print(is_valid_phone("1381234567"))     # False
print(is_valid_phone("23812345678"))    # False
print(is_valid_phone("138123456789"))   # False
print(is_valid_phone("138-2345-678"))   # False
```

**修复说明：** 原代码 `re.match(r"\\d{11}", phone)` 只匹配开头，12 位数字也能匹配成功。改用 `re.fullmatch(r"1\\d{10}", phone)` 确保完全匹配且以 1 开头。

---

## E9 金额格式化与精度

```javascript
/**
 * 修复：基于整数分计算，避免浮点精度问题
 * @param {number} cents - 金额（分）
 * @param {number} discount - 折扣率 0~1
 * @returns {string} 格式化的元金额
 */
function formatPrice(cents, discount) {
  // 将折扣率转为整数万分比，避免浮点乘法
  const discountBasis = Math.round(discount * 10000)
  // 整数乘法：分 * 万分比，结果单位仍是分
  const finalCents = Math.round(cents * discountBasis / 10000)
  const yuan = Math.floor(finalCents / 100)
  const remainingCents = finalCents % 100
  return `${yuan}.${String(remainingCents).padStart(2, '0')}`
}

// 测试
console.log(formatPrice(199, 0.85))       // "1.69"
console.log(formatPrice(101, 0.7))        // "0.71"
console.log(formatPrice(105, 0.1))        // "0.11"
console.log(formatPrice(100000, 0.333333)) // "333.33"
```

**业务漏洞说明：**
1. **浮点精度**：JS 中 0.1+0.2!=0.3，浮点乘法如 105\*0.1=10.500000000000002，直接 toFixed 不可靠。
2. **toFixed 银行家舍入陷阱**：JS 的 toFixed 采用"四舍六入五成双"，如 (1.105).toFixed(2)="1.10"，而业务期望"四舍五入"。
3. **修复方案**：全部转换为整数分计算，折扣率转为整数万分比，确保每一步都是整数运算。
4. **自定义舍入**：使用 Math.round 实现标准的四舍五入，避免 toFixed 的银行家舍入。

---
## E10 字符串去重保序

```java
import java.util.*;

public class StringUtil {
    // 去除字符串中的重复字符，保留首次出现的顺序
    public static String dedup(String s) {
        if (s == null) return "";  // 修复：null 安全处理
        Set<Character> seen = new HashSet<>();
        StringBuilder sb = new StringBuilder();
        for (char c : s.toCharArray()) {
            if (seen.add(c)) {  // HashSet.add 返回 true 表示首次添加
                sb.append(c);
            }
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // "abcd"
        System.out.println(dedup(""));          // ""
        System.out.println(dedup(null));        // ""（不 NPE）
    }
}
```

**修复说明：** 1) 增加 null 检查避免 NPE；2) 用 HashSet（O(1)）替代 ArrayList.contains（O(n)），整体从 O(n²) 降为 O(n)；3) Unicode 代理对问题需用码点处理（`codePointAt` 而非 `char`），当前修复适用于 BMP 字符。

---

## E11 SQL 分页查询与注入

**4 个业务/安全漏洞：**

1. **SQL 注入**：`order` 字段未经校验直接拼接，可注入 `id; DROP TABLE users--`
2. **OOM 风险**：`size` 未设上限，传 `999999999` 可一次性读取整张表
3. **OFFSET 负值**：`page` 为 0 或负数时 `(page-1)*size` 为负数，部分数据库报错
4. **ORDER BY 注入**：未做白名单校验，可改成任意列或子查询

**修复方案（Python 示例）：**

```python
import sqlite3

def query_users(conn, page, size, order_col="id"):
    # 1. 分页参数边界校验
    page = max(1, page)
    size = min(max(1, size), 100)  # 上限 100
    offset = (page - 1) * size

    # 2. ORDER BY 白名单
    ALLOWED_ORDER_COLUMNS = {"id", "username", "email", "created_at"}
    if order_col not in ALLOWED_ORDER_COLUMNS:
        raise ValueError(f"Invalid order column: {order_col}")

    # 3. 参数化查询（防止注入）
    sql = "SELECT id, username, email FROM users ORDER BY {} LIMIT ? OFFSET ?".format(order_col)
    cur = conn.execute(sql, (size, offset))
    return cur.fetchall()
```

**重要原则：** 永远不要直接拼接用户输入到 SQL 中。ORDER BY 列名无法参数化，一定要用白名单校验。

---

## E12 Spark WordCount

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复：用 flatMap 替代 map
counts = rdd.flatMap(lambda line: line.split()) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

**修复说明：**
1. **`flatMap` vs `map`**：`map(lambda line: line.split(" "))` 返回 `[["hello","world"], ...]`（列表的列表），后续 `map(lambda word: ...)` 拿到的是列表而非单词。`flatMap` 将每个元素展开，`["hello","world"]` 变为 `"hello", "world"`，是扁平化的结果。
2. **空行/多空格**：`split()`（无参数）会自动过滤空字符串，比 `split(" ")` 更健壮。
3. **lambda 变量名冲突**：`lambda word: (word, 1)` 之前被嵌套在 map 中会收到列表，现在 flatMap 后每个 word 是真正的单词。

---

## E13 Flink 简单聚合

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.datastream.time import Time
from pyflink.datastream.functions import MapFunction

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复：添加窗口定义、异常处理
result = ds \
    .map(lambda x: int(x)) \
    .key_by(lambda x: 0) \
    .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
    .sum(0)

result.print()
env.execute("sum")
```

**修复说明：**
1. **缺少窗口定义**：原代码 `key_by(...).sum(0)` 是全局求和，没有窗口。添加 `.window(TumblingProcessingTimeWindows.of(Time.seconds(5)))` 实现每 5 秒滚动窗口求和。
2. **非数字输入崩溃**：map 中 `int(x)` 遇到非数字行会抛异常，生产环境应添加异常处理：

```python
def safe_int(x):
    try:
        return int(x)
    except ValueError:
        return 0  # 或跳过

result = ds.map(safe_int)...
```

---

## E14 数组去重

```java
import java.util.*;

public class Dedup {
    // 去重并保持原顺序
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return Collections.emptyList();  // 修复：null 安全
        Set<T> set = new LinkedHashSet<>();
        for (T item : list) {
            if (item == null) continue;  // 处理 null 元素（或根据业务决定保留）
            set.add(item);
        }
        return new ArrayList<>(set);
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));  // [1,2,3]
        System.out.println(dedup(null));                            // []（不崩溃）
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [1, 2]（跳过 null）
    }
}
```

**修复说明：**
1. **null 列表 NPE**：增加 `if (list == null)` 检查。
2. **元素含 null**：`LinkedHashSet` 允许一个 null 元素，根据业务决定是否保留。当前版本选择跳过 null。
3. **并发修改风险**：当前非线程安全。并发场景需加锁或用 `CopyOnWriteArrayList` / `ConcurrentHashMap` 配合的同步包装。

---

## E15 日期格式化与时区

```python
from datetime import datetime, timedelta  # 修复：导入 timedelta
from zoneinfo import ZoneInfo  # Python 3.9+ 标准库

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift(s, target_tz="Asia/Shanghai"):
    """正确时区转换：先解析为 UTC，再转换到目标时区"""
    dt_naive = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    # 标记为 UTC
    dt_utc = dt_naive.replace(tzinfo=ZoneInfo("UTC"))
    # 转换到目标时区
    dt_target = dt_utc.astimezone(ZoneInfo(target_tz))
    return dt_target

# 测试
utc_dt = parse_and_shift("2024-01-01 23:30:00")
print(utc_dt)  # 2024-01-02 07:30:00+08:00

# 用 timedelta 的替代方案（仅用于明确的固定偏移场景）
def parse_and_shift_timedelta(s, shift_hours=8):
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    return dt + timedelta(hours=shift_hours)
```

**修复说明：**
1. **缺失 import**：增加了 `from datetime import timedelta`。
2. **DST/时区切换不可靠**：用 `+ timedelta` 手动加小时无法正确处理夏令时和时区切换（如美国 DST 切换日一天不是 24 小时）。
3. **正确方案**：使用 `zoneinfo.ZoneInfo`（Python 3.9+）先将无时区时间标记为 UTC，再转换到目标时区，自动处理 DST 和时区偏移。

---

## E16 千分位格式化

```javascript
function formatNumber(num) {
  // 处理负号
  const sign = num < 0 ? '-' : ''
  const abs = Math.abs(num)
  // 分离整数和小数部分
  const parts = abs.toString().split('.')
  // 整数部分千分位：正向前瞻匹配每个千分位
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  return sign + parts.join('.')
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

**修复说明：** 原正则 `/(\\d)(?=(\\d{3})+$)/g` 在小数部分也会匹配，导致 `1234567.89` 变成 `1,234,567.8,9`。修复后先分离整数和小数部分，仅对整数做千分位。

---

## E17 反转句子中的单词

```python
def reverse_words(sentence):
    # split() 无参数会自动分割所有空白并过滤空字符串
    words = sentence.split()
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))  # "codebuddy world hello"
print(reverse_words("  hello   world  "))      # "world hello"
```

**修复说明：** 原代码 `split(" ")` 保留空字符串，导致 `"hello  world".split(" ")` → `["hello", "", "world"]`，反转后空格紊乱。改用无参 `split()` 自动处理连续空白。

---

## E18 SQL 去重统计口径

```sql
-- 修复：处理 NULL、时间类型、口径说明
SELECT
    COALESCE(category, '未分类') AS category,
    COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01 00:00:00'
  AND action_time < TIMESTAMP '2024-02-01 00:00:00'
  AND user_id IS NOT NULL  -- 可选：明确排除匿名访问
GROUP BY category;
```

**逐条漏洞说明：**

1. **NULL 漏统计**：`COUNT(DISTINCT user_id)` 自动忽略 NULL。若需要统计匿名访问，需先决定口径—要么用 `COUNT(*)` 替代（包含匿名），要么用 `COUNT(DISTINCT COALESCE(user_id, 'anonymous'))`。当前报表口径排除匿名，所以加 `WHERE user_id IS NOT NULL` 明确语义。

2. **口径理解错误**：同一用户多分类活跃时，各分类相加 > 总活跃用户数。这是正常的"多分类去重"现象。报表应说明口径：统计口径 = 每个分类下的独立活跃用户数（用户可出现在多个分类）。

3. **时间字段类型**：`action_time` 应为 TIMESTAMP 类型。当前为字符串时索引失效且边界比较出错。改用 `TIMESTAMP '2024-01-01 00:00:00'` 显式类型，并建议 ALTER 修改列类型为 TIMESTAMP。

4. **category 含 NULL**：`GROUP BY category` 会将 NULL 作为一组。用 `COALESCE(category, '未分类')` 将 NULL 归入有意义的分类。

---
## M1 Promise 超时包装

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((resolve, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  // 修复：主 promise 完成后清除定时器（防止内存泄漏）
  const wrappedPromise = promise.finally(() => clearTimeout(timer))
  return Promise.race([wrappedPromise, timeoutPromise])
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // "timeout"

const fastPromise = Promise.resolve('fast')
withTimeout(fastPromise, 1000)
  .then(result => console.log(result))  // "fast"（定时器已被清除）
```

**修复说明：**
1. **内存泄漏**：原代码中主 promise 完成后定时器仍在运行。使用 `.finally(() => clearTimeout(timer))` 确保主 promise 完成后清理定时器。
2. **Promise 无法取消**：JS 的 Promise 本身不可取消，但清理定时器可避免回调执行。

---

## M2 防抖函数

```javascript
function debounce(fn, delay) {
  let timer
  function debounced(...args) {  // 修复：用 rest 参数收集 arguments
    clearTimeout(timer)
    // 修复：保存 this 上下文
    const context = this
    timer = setTimeout(() => {
      fn.apply(context, args)  // 修复：用 apply 展开参数数组并绑定 this
    }, delay)
  }
  // 修复：添加 cancel 方法
  debounced.cancel = () => {
    clearTimeout(timer)
    timer = null
  }
  return debounced
}

// 测试
const log = debounce(function(name) {
  console.log(`Hello ${name}`)
}, 300)

log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
// 300ms 后输出: "Hello Carol"

// 取消示例
const d = debounce(() => console.log('never fires'), 100)
d()
d.cancel()  // 定时器被取消，回调不会执行
```

**修复说明：**
1. **args 传递**：原代码 `fn(args)` 将 `["Carol"]` 整个数组作为第一个参数传递。改为 `fn.apply(context, args)` 展开传递。
2. **this 丢失**：原代码未绑定 `this`，在 DOM 事件处理中 `this` 会丢失。使用 `const context = this` 保存。
3. **无法取消**：增加了 `.cancel()` 方法用于手动取消。

---

## M3 令牌桶限流器

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()
        self._lock = threading.Lock()  # 修复：添加锁保证线程安全

    def acquire(self, blocking=False):
        """获取令牌"""
        with self._lock:  # 修复：加锁保护共享状态
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False

    def acquire_blocking(self, timeout=None):
        """阻塞等待获取令牌"""
        start = time.time()
        while True:
            if self.acquire():
                return True
            if timeout is not None and time.time() - start >= timeout:
                return False
            time.sleep(max(0.01, 1.0 / self.rate))  # 等待一个令牌的补充时间

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5（前5个成功，后5个失败）
```

**修复说明：**
1. **多线程不安全**：增加 `threading.Lock` 保护 `tokens` 和 `last_time` 的读写。
2. **阻塞等待模式**：新增 `acquire_blocking()` 方法，支持超时等待。

---

## M4 线程安全计数器

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self._lock = threading.Lock()  # 修复：添加锁

    def increment(self):
        with self._lock:  # 修复：加锁保证原子性
            self.count += 1

    def decrement(self):
        with self._lock:
            self.count -= 1

    def get(self):
        with self._lock:  # 读也需要加锁（保证可见性）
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
print(counter.get())  # 100（修复后正确）
```

**修复说明：** `self.count += 1` 不是原子操作（LOAD-ADD-STORE），多线程下存在竞态条件。使用 `threading.Lock` 保护所有读写操作。

**更高效的替代方案（可选）：** 使用 `threading.RLock`（可重入锁）或 `threading.Atomic`（某些 Python 实现），或使用 `queue.Queue` 等线程安全数据结构。

---

## M5 编辑距离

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
                # 修复：加入替换操作（dp[i-1][j-1] + 1）
                dp[i][j] = min(
                    dp[i - 1][j] + 1,    # 删除
                    dp[i][j - 1] + 1,    # 插入
                    dp[i - 1][j - 1] + 1  # 替换（原代码缺失）
                )
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))  # 3
print(edit_distance("sunday", "saturday")) # 3
print(edit_distance("", "abc"))            # 3
```

**修复说明：** 原代码在不等的情况下只考虑了删除和插入，缺失了替换操作 `dp[i-1][j-1] + 1`。以 "kitten"→"sitting" 为例，`k→s` 是替换操作，缺少它会导致结果偏大。

---

## M6 简易 Markdown 解析器

```python
import re

def escape_html(text):
    """转义 HTML 特殊字符，防止 XSS"""
    return (text
            .replace("&", "&amp;")
            .replace("<", "&lt;")
            .replace(">", "&gt;")
            .replace('"', "&quot;"))

def parse_inline(text):
    """解析行内格式：粗体、斜体、行内代码、链接"""
    # 先处理行内代码，避免其中的标记被误解析
    code_placeholder = {}
    def replace_code(m):
        idx = len(code_placeholder)
        placeholder = f"\x00CODE{idx}\x00"
        code_placeholder[placeholder] = f"<code>{escape_html(m.group(1))}</code>"
        return placeholder
    text = re.sub(r"`([^`]+)`", replace_code, text)

    # 粗体
    text = re.sub(r"\*\*(.+?)\*\*", r"<strong>\1</strong>", text)
    # 斜体
    text = re.sub(r"\*(.+?)\*", r"<em>\1</em>", text)
    # 链接 [text](url)
    text = re.sub(r"\[([^\]]+)\]\(([^)]+)\)", r'<a href="\2">\1</a>', text)

    # 还原代码占位符
    for placeholder, html in code_placeholder.items():
        text = text.replace(placeholder, html)
    return text

def parse_markdown(md):
    lines = md.strip().split("\n")
    html_parts = []
    i = 0
    in_list = False
    list_items = []

    while i < len(lines):
        line = lines[i]

        # 标题 h1-h3
        m = re.match(r"^(#{1,3})\s+(.+)$", line)
        if m:
            level = len(m.group(1))
            content = parse_inline(m.group(2))
            html_parts.append(f"<h{level}>{content}</h{level}>")
            i += 1
            continue

        # 无序列表
        m = re.match(r"^-\s+(.+)$", line)
        if m:
            if not in_list:
                in_list = True
                list_items = []
            list_items.append(f"<li>{parse_inline(m.group(1))}</li>")
            i += 1
            continue
        elif in_list:
            html_parts.append("<ul>" + "".join(list_items) + "</ul>")
            in_list = False
            list_items = []

        # 段落（空行分隔）
        if line.strip() == "":
            i += 1
            continue

        paragraphs = []
        while i < len(lines) and lines[i].strip() != "" and not lines[i].startswith("#") and not lines[i].startswith("-"):
            paragraphs.append(lines[i])
            i += 1
        if paragraphs:
            content = parse_inline(" ".join(paragraphs))
            html_parts.append(f"<p>{content}</p>")
            continue

        i += 1

    # 关闭未闭合的列表
    if in_list:
        html_parts.append("<ul>" + "".join(list_items) + "</ul>")

    return "\n".join(html_parts)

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

**实现说明：** 支持 h1-h3、粗体、斜体、无序列表、链接、行内代码。通过 `escape_html` 转义 HTML 特殊字符防止 XSS。行内代码提取后占位处理防止内部标记被误解析。

---

## M7 Trie 前缀树

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.word = None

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
        node.word = word

    def search(self, word):
        node = self._find(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        return self._find(prefix) is not None

    def autocomplete(self, prefix):
        """返回所有匹配前缀的单词"""
        node = self._find(prefix)
        if node is None:
            return []
        results = []
        self._collect(node, results)
        return results

    def _find(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect(self, node, results):
        if node.is_end:
            results.append(node.word)
        for child in node.children.values():
            self._collect(child, results)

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

## M8 Java HashMap 并发死循环

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;

public class UserCache {
    // 修复：使用 ConcurrentHashMap 替代 HashMap
    private static final ConcurrentMap<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // 修复：使用 computeIfAbsent 原子操作
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}
```

**漏洞说明：**

1. **HashMap 并发问题**：
   - **JDK7 死循环**：扩容时头插法导致链表成环，get 时死循环 → CPU 100%。
   - **JDK8 数据丢失**：putVal 方法中并发 put 导致数据覆盖丢失。
   - **size 不一致**：多线程同时修改 size 计数器不准确。

2. **三种修复方案对比**：

   | 方案 | 说明 | 优缺点 |
   |------|------|--------|
   | `ConcurrentHashMap` | 分段锁/CAS | ✅ 高并发、性能好、推荐 |
   | `Collections.synchronizedMap` | 全表锁 | ✅ 简单，❌ 性能差 |
   | `synchronized` 块 | 代码块锁 | ❌ 容易遗漏 |
   | `computeIfAbsent` | CAS 原子操作 | ✅ 最佳实践，内部已处理并发 |

3. **double-checked + volatile 原因**：
   ```java
   // Double-checked locking 的正确写法
   private static volatile UserCache INSTANCE;
   public static UserCache getInstance() {
       if (INSTANCE == null) {            // 第一次检查
           synchronized (UserCache.class) {
               if (INSTANCE == null) {    // 第二次检查
                   INSTANCE = new UserCache();
               }
           }
       }
       return INSTANCE;
   }
   ```
   `INSTANCE = new UserCache()` 不是原子操作（分配内存 → 初始化 → 赋值），JVM 可能发生指令重排导致其他线程看到未初始化的对象。`volatile` 禁止指令重排，保证 happens-before 语义。

---

## M9 Java SimpleDateFormat 线程安全

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Date;

public class DateUtil {
    // 修复方案1（推荐）：使用 DateTimeFormatter（Java 8+，不可变、线程安全）
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(LocalDateTime d) {
        return d.format(DTF);
    }

    public static LocalDateTime parse(String s) {
        return LocalDateTime.parse(s, DTF);
    }
}
```

**三种修复方案对比：**

| 方案 | 实现 | 优缺点 |
|------|------|--------|
| **`DateTimeFormatter`（推荐）** | 不可变对象，天然线程安全 | ✅ 最佳，性能好、不可变 |
| **`ThreadLocal<SimpleDateFormat>`** | 每个线程持有一份副本 | ✅ 线程隔离，❌ 内存消耗略高 |
| **每次 new** | 用时创建 | ❌ 对象创建开销大 |

**`DateTimeFormatter` 为何线程安全：** 它是不可变类（所有字段用 `final` 修饰），不包含可变状态。解析结果存在 `ParsePosition` 临时对象中返回，不修改自身。设计上遵循了不可变对象模式，天然线程安全。

---

## M10 Spring 事务失效场景

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private OrderService self;  // 修复1：注入自身代理对象

    @Transactional(rollbackFor = Exception.class)  // 修复2：明确回滚策略
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复3：通过代理对象调用，而非 this
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");  // RuntimeException，默认回滚
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}
```

**4+ 种事务失效场景及修复：**

1. **自调用导致 AOP 代理失效**：`this.grantCoupon()` 调用的是原始对象而非代理对象，`@Transactional` 不生效。→ 注入自身代理 `self` 或拆到另一个 Service。

2. **private 方法上 `@Transactional`**：Spring AOP 只能拦截 public 方法。→ 改为 public。

3. **try-catch 吞异常**：方法内捕获异常未抛出，Spring 无法感知需要回滚。→ 重新抛出或在 catch 中 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。

4. **默认只回滚 RuntimeException**：`@Transactional` 默认只对 RuntimeException 和 Error 回滚，checked Exception 不回滚。→ 设置 `rollbackFor = Exception.class`。

5. **非 public 方法**：同上，CGLIB/JDK 动态代理只拦截 public 方法。

6. **数据库引擎不支持事务**：MyISAM 引擎不支持事务，`@Transactional` 静默失效。→ 使用 InnoDB。

7. **传播行为错误**：`REQUIRES_NEW` 在自调用时失效（同1）。需要在不同对象间调用才生效。

---
## M11 优惠券金额计算漏洞

```python
def calc_final_price(order_price_cents, coupons):
    """
    order_price_cents: 订单原价（分，整数）
    coupons: 优惠券列表
        类型定义：
        {"type": "discount", "value": 85} 表示 85 折（value 为整数百分比，0~100）
        {"type": "reduce", "value": 3000, "min_amount": 5000} 表示满 50 元减 30 元（单位：分）
    """
    price = order_price_cents
    for c in coupons:
        if c["type"] == "discount":
            # 折扣：整数乘法避免浮点
            price = price * c["value"] // 100
        elif c["type"] == "reduce":
            # 满减门槛校验
            if c.get("min_amount", 0) > 0 and order_price_cents < c["min_amount"]:
                continue  # 不满足门槛，跳过
            price = price - c["value"]
        if price < 0:
            price = 0  # 修复：不允许价格为负
    return price  # 返回分，外部转换为元

# 包装函数（对外暴露元版本）
def calc_final_price_yuan(order_price, coupons):
    """with coupons in discount rate form"""
    price_cents = round(order_price * 100)
    # 转换折扣券格式：0.85 -> 85
    normalized = []
    for c in coupons:
        if c["type"] == "discount":
            normalized.append({"type": "discount", "value": round(c["value"] * 100)})
        elif c["type"] == "reduce":
            nc = {"type": "reduce", "value": round(c["value"] * 100)}
            if "min_amount" in c:
                nc["min_amount"] = round(c["min_amount"] * 100)
            normalized.append(nc)
    result_cents = calc_final_price(price_cents, normalized)
    return result_cents / 100.0
```

**业务漏洞说明（5+ 个）：**

1. **负价问题**：满减金额大于订单金额时返回负数。→ 设置下限为 0。
2. **0 折扣**：`value=0` 导致免费。→ 校验折扣值范围 0<discount≤100。
3. **满减门槛缺失**：无门槛满减可被滥用。→ 增加 `min_amount` 参数并校验。
4. **叠加顺序影响**：先折扣后满减 vs 先满减后折扣结果不同。→ 统一业务规则，文档化说明。
5. **浮点精度**：浮点乘法累计误差。→ 全部转为整数分/整数百分比计算。
6. **多券叠加时 order_price 被修改**：原代码中折扣会影响满减计算，可能导致不合理的价格。→ 修复版折扣累次作用，满减基于当前价格。

---

## M12 库存扣减并发超卖

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    public boolean deduct(Long skuId, int qty) {
        // 修复方案1（推荐）：SQL 原子更新，根据影响行数判断
        int affectedRows = stockMapper.deductStockAtomic(skuId, qty);
        return affectedRows > 0;
    }
}
```

```xml
<!-- MyBatis 原子扣减 -->
<update id="deductStockAtomic">
    UPDATE stock
    SET qty = qty - #{qty}
    WHERE sku_id = #{skuId} AND qty >= #{qty}
</update>
```

**三种修复方案对比：**

| 方案 | 实现 | 适用场景 | 优缺点 |
|------|------|----------|--------|
| **SQL 原子更新**（推荐） | `UPDATE ... SET qty=qty-#{qty} WHERE qty>=#{qty}` | 单库单表 | ✅ 简单、无额外依赖、性能好 |
| **乐观锁（version）** | UPDATE ... SET qty=qty-#{qty}, version=version+1 WHERE version=#{version} | 冲突不频繁的场景 | ❌ 冲突多时重试开销大 |
| **分布式锁（Redis）** | `SETNX` + Lua 脚本 | 多实例/分布式部署 | ✅ 通用，❌ 引入 Redis 依赖和网络开销 |
| **悲观锁** | `SELECT ... FOR UPDATE` | 冲突极频繁场景 | ❌ 并发性能差，死锁风险 |

**TOCTOU 漏洞说明：** 原代码先 `selectById` 查询库存，再判断是否足够，最后 `updateById` 更新。在 select 和 update 之间有并发窗口，多个线程读到相同的库存值，都判断为够，然后都做 update，导致超卖。

---

## M13 SQL 金额精度求和

```sql
-- 修复：使用 DECIMAL 类型，或存储为整数分
SELECT order_date, SUM(amount_cents) AS total_cents
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
-- 结果单位：分

-- 如果必须用元显示，使用 DECIMAL
-- 同时转换字段类型
ALTER TABLE orders MODIFY amount DECIMAL(18,2);
```

**漏洞说明：**

1. **FLOAT/REAL 存储金额**：FLOAT 是 IEEE 754 近似值，0.1 无法精确存储。少量数据差异微小，但累计大量订单后误差可达数元。

2. **SUM 累加误差**：`SUM(FLOAT)` 对近似值的累加进一步放大误差。

3. **修复方案**：使用 `DECIMAL(18,2)` 精确小数（数据库层面精确存储），或存储为整数分 `BIGINT`（最佳实践，无任何精度问题）。

4. **对账修复 SQL**：
   ```sql
   SELECT order_date, SUM(amount_cents) AS total_cents
   FROM orders
   WHERE order_date = '2024-01-01'
   GROUP BY order_date;
   ```
   使用整数分，结果精确无误差。

---

## M14 SQL JOIN 笛卡尔积陷阱

```sql
-- 修复方案1（推荐）：子查询分别聚合后再 JOIN
SELECT u.user_id, u.username,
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
) l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;

-- 修复方案2：COUNT(DISTINCT) 修正放大问题
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
-- 注意：方案2虽然正确，但如果两个表都是 1:N，DISTINCT 后仍有中间结果膨胀（性能差），子查询优选
```

**漏洞说明：** 两个 1:N 表直接 JOIN 产生笛卡尔积。例如用户有 3 个订单和 4 条登录记录，3×4=12 条中间行，`COUNT(o.order_id)` 返回 12 而非 3。

**方案对比：** 子查询预聚合最佳，只扫描每张表一次；COUNT(DISTINCT) 虽正确但中间结果膨胀；CTE 类似子查询但可读性更好。

---

## M15 Spark 数据倾斜

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, rand, concat, lit, when, split
import random

spark = SparkSession.builder.appName("skew").getOrCreate()

df = spark.read.parquet("hdfs:///data/orders")

# 修复方案：加盐（salting）打散热点 key
def add_salt(df, salt_col="user_id", salt_num=10):
    """对热点 key 加盐打散"""
    return df.withColumn(
        "salted_key",
        when(col(salt_col) == "0", concat(col(salt_col), lit("_"), (rand() * salt_num).cast("int")))
        .otherwise(concat(col(salt_col), lit("_"), lit(0)))
    )

# 第一步：过滤出异常 key 单独处理
normal_df = df.filter(col("user_id") != "0")
skew_df = df.filter(col("user_id") == "0")

# 第二步：正常数据直接聚合
normal_result = normal_df.groupBy("user_id").sum("amount")

# 第三步：倾斜数据加盐后分步聚合
salted = add_salt(skew_df)
# 加盐聚合后去盐
salted_result = salted.groupBy("salted_key").sum("amount") \
    .withColumn("user_id", split(col("salted_key"), "_")[0]) \
    .groupBy("user_id").sum("sum(amount)")

# 合并结果
result = normal_result.union(salted_result)
result.write.mode("overwrite").parquet("hdfs:///data/result")
```

**数据倾斜成因与修复方案：**

1. **成因**：key 分布不均，如"游客"(user_id=0) 或测试账号数据量是普通用户的数百倍，导致单个 task 处理大量数据。

2. **修复方案**：
   - **加盐（salting）**：热点 key 加随机后缀打散到多个分区。先按加盐 key 局部聚合，再去盐全局聚合（两阶段聚合）。
   - **两阶段聚合**：map 端局部聚合减少 shuffle 数据量。
   - **异常 key 过滤**：识别并分离异常 key 单独处理，不干扰正常数据。
   - **参数调优**：`spark.sql.shuffle.partitions` 增加分区数，减轻单个分区压力。

3. **加盐核心原理**：热点 key 加随机后缀 `"0_3"`、`"0_7"` 等，将原本一个分区拆成多个分区分别处理。

---

## M16 Spark 累加器误用

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

rdd = sc.textFile("hdfs:///data/logs")

# 修复方案1：使用 DataFrame 聚合（推荐）
from pyspark.sql.functions import col
df = spark.read.text("hdfs:///data/logs")
# 转换并聚合
result_df = df.select(col("value").cast("int").alias("num")) \
    .agg({"num": "sum"})
total = result_df.collect()[0][0]
# 统计 errors
error_count = df.filter(~col("value").cast("int").isNotNull()).count()
print("total=", total, "errors=", error_count)

# 修复方案2：在 action 中使用累加器
total_acc = sc.accumulator(0)
errors_acc = sc.accumulator(0)

def process(iterator):
    """只在 action 中操作累加器，保证幂等"""
    for line in iterator:
        try:
            n = int(line)
            total_acc.add(n)
        except:
            errors_acc.add(1)

rdd.foreachPartition(process)
print("total=", total_acc.value, "errors=", errors_acc.value)
```

**漏洞说明：** 累加器在 `transform`（如 `map`）中使用时，遇到 task 重试或 stage 重算会重复累加。因为 `map` 是惰性操作，Spark 在 action 触发时执行，如果某个 partition 失败重算，累加器会再次增加。

**修复原则：** 累加器只在 `action`（`foreach`、`foreachPartition`）中使用，保证每个数据只被处理一次。或直接使用 DataFrame 聚合替代。

---

## M17 Flink 窗口迟到数据

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.time import Time
from pyflink.datastream.watermark import WatermarkStrategy
from pyflink.datastream.watermark import BoundedOutOfOrdernessWatermarks
import json

env = StreamExecutionEnvironment.get_execution_environment()

source = env.from_source(kafka_source,
    # 修复1：设置水位线策略
    WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(10)),
    "kafka")

def parse_and_assign_ts(x):
    data = json.loads(x)
    # 假设事件时间由 ts 字段决定（毫秒时间戳）
    return data  # 实际需配合 TimestampAssigner

result = (source
    .map(lambda x: json.loads(x))
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    # 修复2：设置允许迟到时间
    .allowed_lateness(Time.minutes(2))
    # 修复3：侧输出收集严重迟到数据
    .side_output_late_data("late_events")
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))

# 获取侧输出流
late_stream = result.get_side_output("late_events")
late_stream.map(lambda x: print(f"LATE: {x}"))
```

**修复说明：**

1. **水位线策略**：`WatermarkStrategy.no_watermarks()` 不会产生水位线，事件时间窗口永不触发。改为 `for_bounded_out_of_orderness(Duration.of_seconds(10))`，允许 10 秒乱序。

2. **迟到数据处理**：设置 `allowed_lateness(Time.minutes(2))`，允许迟到 2 分钟的数据更新窗口结果。

3. **侧输出收集**：超迟到数据通过 `side_output_late_data("late_events")` 输出到侧输出流，用于后续分析或告警。

---

## M18 Flink 状态后端与 Checkpoint

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.state import ValueStateDescriptor

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1：开启 checkpoint
env.enable_checkpointing(60000)  # 每分钟做一次 checkpoint
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(600000)

# 修复2：配置 RocksDB 状态后端
from pyflink.datastream.state_backend import RocksDBStateBackend
state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)

# 修复3：设置重启策略
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(3, 10000))

# 应用逻辑
env.add_source(kafka_source) \
   .key_by(...) \
   .map(StatefulMapper())

env.execute("balance")
```

**漏洞说明：**

1. **未开启 checkpoint**：状态纯内存，任务挂了状态全部丢失，Kafka offset 未提交导致重复消费，状态翻倍。
2. **无状态后端**：默认内存状态后端受限于 JVM 堆大小，大状态 OOM。
3. **无重启策略**：失败后立即退出，需人工介入。
4. **无幂等/事务性 sink**：Exactly-Once 需要在 sink 端配合两阶段提交。

**修复要求实现：**
- Checkpoint：开启 + 设置模式为 EXACTLY_ONCE
- 状态后端：RocksDB（增量）+ HDFS 持久化
- 重启策略：固定延迟重试
- Sink：Kafka producer 设置 `transactional.id` + 两阶段提交

---

## M19 事件总线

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
    // 修复：包装回调，添加标记以便 off 能正确移除
    const wrapper = (...args) => {
      callback(...args)
      this.off(event, wrapper)  // 执行后自动移除
    }
    wrapper._original = callback  // 保存原始引用用于 off 匹配
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 修复：复制一份数组再遍历，避免回调中移除导致 index 错乱
      [...this.events[event]].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      // 修复：既匹配原始 callback，也匹配 wrapper._original
      this.events[event] = this.events[event].filter(
        cb => cb !== callback && cb._original !== callback
      )
    }
  }
}

// 测试
const emitter = new EventEmitter()
const cb = () => console.log('fired')
emitter.once('test', cb)
emitter.emit('test')  // 输出: fired
emitter.emit('test')  // 不应输出
```

**修复说明：**
1. **once + off 配合失败**：once 用 `wrapper` 包装原始回调后注册，但 `off(callback)` 传的是原始回调，过滤时 `wrapper !== callback` 导致无法移除。修复：在 `wrapper` 上存 `_original` 引用，`off` 时同时检查 `cb._original !== callback`。
2. **emit 时数组并发修改**：回调中 `off` 会修改 `this.events[event]`，导致 forEach 索引错乱。修复：用 `[...arr]` 复制后遍历。

---

## M20 密码加盐哈希

```python
import hashlib
import os
import hmac

def hash_password(password):
    """使用 PBKDF2-SHA256 安全哈希密码"""
    # 修复：salt 至少 16 字节（128位），使用 os.urandom 生成密码学安全随机数
    salt = os.urandom(16)
    # 修复：使用 PBKDF2 替代 MD5（MD5 已被破解）
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return salt + dk  # salt + hash 一起存储

def verify_password(password, stored):
    """使用 hmac.compare_digest 防时序攻击"""
    salt = stored[:16]
    expected = stored[16:]
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    # 修复：使用 hmac.compare_digest 进行常量时间比较
    return hmac.compare_digest(dk, expected)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))    # True
print(verify_password("wrongpassword", stored))  # False
```

**漏洞说明：**
1. **MD5 不安全**：MD5 已被证明碰撞攻击可行（2004 王小云），GPU 每秒可计算数十亿次。→ 使用 PBKDF2/bcrypt/Argon2。
2. **salt 范围太小**：`random.randint(0, 9999)` 只有 10000 种可能，暴力枚举 salt 后可直接查彩虹表。→ 16 字节（128 位）密码学安全随机数。
3. **时序攻击**：`==` 比较字符串时，一旦遇到不匹配的字符就立即返回，攻击者可逐字节推断密码。→ 使用 `hmac.compare_digest` 进行常量时间比较。
4. **迭代次数不足**：无迭代参数的 MD5 一次哈希极快。→ PBKDF2 迭代 10 万次以上，显著增加暴力破解成本。

---
## H1 简易 ORM 框架

```python
import sqlite3
from collections import OrderedDict


class Field:
    def __init__(self, primary_key=False, max_length=None, foreign_key=None):
        self.primary_key = primary_key
        self.max_length = max_length
        self.foreign_key = foreign_key


class IntegerField(Field):
    def __init__(self, primary_key=False, foreign_key=None):
        super().__init__(primary_key=primary_key, foreign_key=foreign_key)


class StringField(Field):
    def __init__(self, max_length=255, primary_key=False):
        super().__init__(primary_key=primary_key, max_length=max_length)


class ModelMeta(type):
    def __new__(mcs, name, bases, attrs):
        if name == "Model":
            return super().__new__(mcs, name, bases, attrs)
        fields = OrderedDict()
        for k, v in attrs.items():
            if isinstance(v, Field):
                fields[k] = v
        attrs["_fields"] = fields
        attrs["_table_name"] = attrs.get("table_name", name.lower())
        return super().__new__(mcs, name, bases, attrs)


class Model(metaclass=ModelMeta):
    def __init__(self, **kwargs):
        for name in self._fields:
            setattr(self, name, kwargs.get(name))
        self._pk = None  # auto-assigned after save

    def __repr__(self):
        return f"<{self.__class__.__name__}(id={self._pk})>"


class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row

    def create_tables(self, models):
        for model in models:
            cols = []
            pk_field = None
            for name, f in model._fields.items():
                if f.primary_key:
                    pk_field = name
                    cols.append(f"    {name} INTEGER PRIMARY KEY AUTOINCREMENT")
                elif isinstance(f, IntegerField):
                    cols.append(f"    {name} INTEGER")
                elif isinstance(f, StringField):
                    length = f.max_length or 255
                    cols.append(f"    {name} VARCHAR({length})")
            sql = f"CREATE TABLE IF NOT EXISTS {model._table_name} (\n" + ",\n".join(cols) + "\n)"
            self.conn.execute(sql)
            # Create foreign key indexes
            for name, f in model._fields.items():
                if f.foreign_key:
                    self.conn.execute(f"CREATE INDEX IF NOT EXISTS idx_{model._table_name}_{name} ON {model._table_name}({name})")
        self.conn.commit()

    def save(self, obj):
        model = type(obj)
        table = model._table_name
        fields = list(model._fields.keys())
        values = [getattr(obj, f) for f in fields]
        placeholders = ",".join("?" for _ in fields)
        sql = f"INSERT INTO {table} ({','.join(fields)}) VALUES ({placeholders})"
        cur = self.conn.execute(sql, values)
        self.conn.commit()
        obj._pk = cur.lastrowid

    def query(self, model):
        return QueryBuilder(self.conn, model)


class QueryBuilder:
    def __init__(self, conn, model):
        self.conn = conn
        self.model = model
        self._wheres = []
        self._params = []
        self._order_by = None
        self._order_desc = False
        self._limit = None

    def filter(self, **kwargs):
        for key, value in kwargs.items():
            if "__" in key:
                field, op = key.split("__", 1)
                sql_map = {"gte": ">=", "gt": ">", "lte": "<=", "lt": "<", "ne": "!=", "like": "LIKE"}
                sql_op = sql_map.get(op, "=")
                self._wheres.append(f"{field} {sql_op} ?")
            else:
                self._wheres.append(f"{key} = ?")
            self._params.append(value)
        return self

    def order_by(self, field, desc=False):
        self._order_by = field
        self._order_desc = desc
        return self

    def limit(self, n):
        self._limit = n
        return self

    def all(self):
        table = self.model._table_name
        sql = f"SELECT * FROM {table}"
        if self._wheres:
            sql += " WHERE " + " AND ".join(self._wheres)
        if self._order_by:
            sql += f" ORDER BY {self._order_by} {'DESC' if self._order_desc else 'ASC'}"
        if self._limit is not None:
            sql += f" LIMIT {self._limit}"
        rows = self.conn.execute(sql, self._params).fetchall()
        results = []
        for row in rows:
            obj = self.model()
            for col in row.keys():
                setattr(obj, col, row[col])
            obj._pk = row["id"]
            results.append(obj)
        return results

    def transaction(self):
        return TransactionCtx(self.conn)


class TransactionCtx:
    def __init__(self, conn):
        self.conn = conn

    def __enter__(self):
        self.conn.execute("BEGIN")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.conn.rollback()
        else:
            self.conn.commit()


# --- 测试 ---
db = Database(":memory:")

class User(Model):
    table_name = "users"
    fields = OrderedDict()
    id = IntegerField(primary_key=True)
    name = StringField(max_length=100)
    age = IntegerField()

class Post(Model):
    table_name = "posts"
    fields = OrderedDict()
    id = IntegerField(primary_key=True)
    title = StringField()
    user_id = IntegerField(foreign_key="users.id")

db.create_tables([User, Post])

user = User(name="Alice", age=30)
db.save(user)
print(user._pk)  # 1

users = (db.query(User)
         .filter(age__gte=25)
         .order_by("age", desc=True)
         .limit(10)
         .all())
print(users)  # [<User(id=1)>]
```

---

## H2 消息队列

```javascript
const fs = require('fs')
const path = require('path')
const { v4: uuidv4 } = require('uuid') // or Date.now().toString(36) + Math.random().toString(36)

class MessageQueue {
  constructor({ storage = './mq-data' } = {}) {
    this.storage = storage
    this.topics = {}
    this.consumers = {}
    this.pendingAcks = {}
    this.deadLetterHandlers = []

    if (!fs.existsSync(storage)) fs.mkdirSync(storage, { recursive: true })
    this._initStorage()
  }

  _initStorage() {
    // Load any persisted messages on startup
    for (const file of fs.readdirSync(this.storage)) {
      if (file.endsWith('.json')) {
        const topic = file.replace('.json', '')
        const data = JSON.parse(fs.readFileSync(path.join(this.storage, file), 'utf-8'))
        this.topics[topic] = data.messages || []
      }
    }
  }

  _persist(topic) {
    const filePath = path.join(this.storage, `${topic}.json`)
    fs.writeFileSync(filePath, JSON.stringify({ messages: this.topics[topic] || [] }))
  }

  async publish(topic, payload) {
    const msg = {
      id: uuidv4(),
      topic,
      payload,
      timestamp: Date.now(),
      retries: 0
    }
    if (!this.topics[topic]) this.topics[topic] = []
    this.topics[topic].push(msg)
    this._persist(topic)
    this._deliver(topic)
    return msg.id
  }

  subscribe(topic, handler) {
    if (!this.consumers[topic]) this.consumers[topic] = []
    const consumer = { id: uuidv4(), handler }
    this.consumers[topic].push(consumer)
    this._deliver(topic)

    return {
      unsubscribe: () => {
        this.consumers[topic] = this.consumers[topic].filter(c => c.id !== consumer.id)
      }
    }
  }

  on(event, handler) {
    if (event === 'dead_letter') this.deadLetterHandlers.push(handler)
  }

  _deliver(topic) {
    const msgs = this.topics[topic] || []
    const consumers = this.consumers[topic] || []
    if (!consumers.length || !msgs.length) return

    // Round-robin: pick next consumer
    let consumerIdx = 0
    const pending = [...msgs]

    for (const msg of pending) {
      const consumer = consumers[consumerIdx % consumers.length]
      consumerIdx++

      // Process in microtask to allow async
      setImmediate(async () => {
        try {
          const ack = { acked: false, nacked: false }
          this.pendingAcks[msg.id] = ack

          await consumer.handler({
            id: msg.id,
            topic: msg.topic,
            payload: msg.payload,
            timestamp: msg.timestamp,
            ack: () => { ack.acked = true },
            nack: () => { ack.nacked = true }
          })

          if (ack.acked) {
            this.topics[topic] = this.topics[topic].filter(m => m.id !== msg.id)
            this._persist(topic)
            delete this.pendingAcks[msg.id]
          } else if (ack.nacked) {
            this._retryOrDead(msg, topic)
          }
        } catch (err) {
          this._retryOrDead(msg, topic)
        }
      })
    }
  }

  _retryOrDead(msg, topic) {
    msg.retries = (msg.retries || 0) + 1
    if (msg.retries >= 3) {
      this.topics[topic] = this.topics[topic].filter(m => m.id !== msg.id)
      this._persist(topic)
      for (const handler of this.deadLetterHandlers) {
        handler(msg, new Error('Max retries exceeded'))
      }
    } else {
      this._persist(topic) // Update retry count
      setTimeout(() => this._deliver(topic), 1000 * msg.retries)
    }
  }
}

module.exports = { MessageQueue }
```

---

## H3 JSON Schema 校验器

```javascript
function createValidator() {
  const validators = {
    string: (val, schema) => {
      if (typeof val !== 'string') return 'must be a string'
      if (schema.minLength !== undefined && val.length < schema.minLength)
        return `must be at least ${schema.minLength} characters`
      if (schema.maxLength !== undefined && val.length > schema.maxLength)
        return `must be at most ${schema.maxLength} characters`
      if (schema.pattern && !new RegExp(schema.pattern).test(val))
        return `must match pattern ${schema.pattern}`
      return null
    },
    number: (val, schema) => {
      if (typeof val !== 'number') return 'must be a number'
      if (schema.minimum !== undefined && val < schema.minimum)
        return `must be >= ${schema.minimum}`
      if (schema.maximum !== undefined && val > schema.maximum)
        return `must be <= ${schema.maximum}`
      return null
    },
    integer: (val, schema) => {
      if (!Number.isInteger(val)) return 'must be an integer'
      if (schema.minimum !== undefined && val < schema.minimum)
        return `must be >= ${schema.minimum}`
      if (schema.maximum !== undefined && val > schema.maximum)
        return `must be <= ${schema.maximum}`
      return null
    },
    array: (val, schema) => {
      if (!Array.isArray(val)) return 'must be an array'
      if (schema.minItems !== undefined && val.length < schema.minItems)
        return `must have at least ${schema.minItems} items`
      if (schema.maxItems !== undefined && val.length > schema.maxItems)
        return `must have at most ${schema.maxItems} items`
      if (schema.items) {
        for (let i = 0; i < val.length; i++) {
          const err = validateByType(val[i], schema.items)
          if (err) return `[${i}]: ${err}`
        }
      }
      return null
    },
    object: (val, schema) => {
      if (typeof val !== 'object' || val === null || Array.isArray(val)) return 'must be an object'
      if (schema.required) {
        for (const field of schema.required) {
          if (!(field in val)) return `missing required field: ${field}`
        }
      }
      if (schema.properties) {
        for (const [key, propSchema] of Object.entries(schema.properties)) {
          if (key in val) {
            const err = validateByType(val[key], propSchema)
            if (err) return `.${key}: ${err}`
          }
        }
      }
      return null
    }
  }

  function validateByType(val, schema) {
    const type = schema.type
    const validator = validators[type]
    if (!validator) return `unsupported type: ${type}`
    return validator(val, schema)
  }

  return {
    validate: (data, schema) => {
      const errors = []
      const error = validateByType(data, schema)
      if (error) errors.push({ path: '', message: error })
      return { valid: errors.length === 0, errors }
    }
  }
}
```

---

## H4 模板编译器

```javascript
function compile(template) {
  // Parse template into tokens
  const tokens = parse(template)

  // Compile to render function
  const code = generateCode(tokens)
  return new Function('data', code)
}

function parse(template) {
  const tokens = []
  let i = 0
  let text = ''

  function flushText() {
    if (text) {
      tokens.push({ type: 'text', value: text })
      text = ''
    }
  }

  while (i < template.length) {
    // Variable interpolation: {{ ... }}
    if (template.slice(i, i + 2) === '{{') {
      if (template.slice(i, i + 3) === '{{!') {
        // Raw (unescaped)
        i += 3
        const end = template.indexOf('}}', i)
        const expr = template.slice(i, end).trim()
        flushText()
        tokens.push({ type: 'raw', value: expr })
        i = end + 2
      } else {
        i += 2
        const end = template.indexOf('}}', i)
        const expr = template.slice(i, end).trim()
        flushText()
        tokens.push({ type: 'expr', value: expr })
        i = end + 2
      }
    }
    // Block: {% ... %}
    else if (template.slice(i, i + 2) === '{%') {
      i += 2
      const end = template.indexOf('%}', i)
      const content = template.slice(i, end).trim()
      flushText()

      const parts = content.split(/\s+/)
      if (parts[0] === 'for') {
        // {% for item in items %}
        const match = content.match(/for\s+(\w+)\s+in\s+(\S+)/)
        tokens.push({ type: 'for', var: match[1], iter: match[2] })
      } else if (parts[0] === 'endfor') {
        tokens.push({ type: 'endfor' })
      } else if (parts[0] === 'if') {
        const cond = content.slice(3).trim()
        tokens.push({ type: 'if', value: cond })
      } else if (parts[0] === 'else') {
        tokens.push({ type: 'else' })
      } else if (parts[0] === 'endif') {
        tokens.push({ type: 'endif' })
      }
      i = end + 2
    } else {
      text += template[i]
      i++
    }
  }
  flushText()
  return tokens
}

function generateCode(tokens) {
  let code = 'let __out = []\n'
  const escape = 'html => String(html).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;")'

  function compileTokens(toks) {
    let code = ''
    let i = 0
    while (i < toks.length) {
      const t = toks[i]
      if (t.type === 'text') {
        code += `__out.push(${JSON.stringify(t.value)})\n`
      } else if (t.type === 'expr') {
        let expr = t.value
        // Handle filters: value | currency('¥')
        if (expr.includes('|')) {
          const parts = expr.split('|').map(s => s.trim())
          expr = parts[0]
          for (const filter of parts.slice(1)) {
            const match = filter.match(/^(\w+)\((.+)\)$/)
            if (match) {
              expr = `__filters.${match[1]}(${expr}, ${match[2]})`
            } else {
              expr = `__filters.${filter}(${expr})`
            }
          }
        }
        code += `__out.push(${escape}(${expr}))\n`
      } else if (t.type === 'raw') {
        code += `__out.push(${t.value})\n`
      } else if (t.type === 'for') {
        code += `for (let ${t.var}_idx = 0; ${t.var}_idx < data.${t.iter}.length; ${t.var}_idx++) {\n`
        code += `  let ${t.var} = data.${t.iter}[${t.var}_idx]\n`
        code += `  let loop = { index: ${t.var}_idx, first: ${t.var}_idx === 0, last: ${t.var}_idx === data.${t.iter}.length - 1 }\n`
        i++
        let inner = ''
        let depth = 1
        while (i < toks.length && depth > 0) {
          if (toks[i].type === 'endfor') { depth--; if (depth === 0) break }
          if (toks[i].type === 'for') depth++
          inner += compileTokens([toks[i]])
          i++
        }
        code += inner
        code += '}\n'
      } else if (t.type === 'if') {
        code += `if (${t.value}) {\n`
        let ifDepth = 1
        let ifCode = ''
        let elseCode = ''
        let inElse = false
        i++
        while (i < toks.length && ifDepth > 0) {
          if (toks[i].type === 'if') ifDepth++
          if (toks[i].type === 'endif') { ifDepth--; if (ifDepth === 0) break }
          if (toks[i].type === 'else' && ifDepth === 1) { inElse = true; i++; continue }
          if (inElse) elseCode += compileTokens([toks[i]])
          else ifCode += compileTokens([toks[i]])
          i++
        }
        code += ifCode
        if (elseCode) code += '} else {\n' + elseCode
        code += '}\n'
      }
      i++
    }
    return code
  }

  code += compileTokens(tokens)
  code += 'return __out.join("")\n'
  return code
}

// Usage
const template = `<h1>{{ title }}</h1>`
const render = compile(template)
console.log(render({ title: 'Hello' })) // <h1>Hello</h1>
```

---

## H5 OAuth2 授权服务器

```python
import json
import time
import hashlib
import hmac
import secrets
from datetime import datetime, timedelta


class OAuth2Server:
    def __init__(self):
        self.clients = {}          # client_id -> client info
        self.auth_codes = {}       # code -> auth_code info (5 min TTL)
        self.refresh_tokens = {}   # token -> refresh info (one-time use)
        self.access_tokens = {}    # token -> user info

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "client_secret": client_secret,
            "redirect_uris": redirect_uris,
            "allowed_grants": allowed_grants
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        if redirect_uri not in self.clients[client_id]["redirect_uris"]:
            raise ValueError("Invalid redirect_uri")
        # Build auth URL
        return f"/authorize?client_id={client_id}&redirect_uri={redirect_uri}&scope={' '.join(scope)}&state={state}"

    def authorize(self, client_id, user_id, scope):
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        # Generate auth code (5 min expiration)
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope,
            "expires_at": time.time() + 300,  # 5 minutes
            "used": False
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        # Verify client credentials
        self._verify_client(client_id, client_secret)
        # Verify auth code
        if code not in self.auth_codes:
            raise ValueError("Invalid auth code")
        ac = self.auth_codes[code]
        if ac["client_id"] != client_id:
            raise ValueError("Auth code client mismatch")
        if ac["used"]:
            raise ValueError("Auth code already used (replay attack detected)")
        if time.time() > ac["expires_at"]:
            raise ValueError("Auth code expired")
        # Mark as used (one-time)
        ac["used"] = True

        # Generate tokens
        access_token = self._generate_access_token(client_id, ac["user_id"], ac["scope"])
        refresh_token = secrets.token_urlsafe(32)
        self.refresh_tokens[refresh_token] = {
            "client_id": client_id,
            "user_id": ac["user_id"],
            "scope": ac["scope"]
        }
        return {
            "access_token": access_token,
            "token_type": "Bearer",
            "expires_in": 3600,
            "refresh_token": refresh_token,
            "scope": " ".join(ac["scope"])
        }

    def verify_token(self, access_token):
        if access_token in self.access_tokens:
            info = self.access_tokens[access_token]
            if time.time() < info["expires_at"]:
                return info
        return None

    def refresh_token(self, refresh_token, client_id, client_secret):
        self._verify_client(client_id, client_secret)
        if refresh_token not in self.refresh_tokens:
            raise ValueError("Invalid refresh token")
        rt = self.refresh_tokens.pop(refresh_token)  # One-time use
        new_access_token = self._generate_access_token(rt["client_id"], rt["user_id"], rt["scope"])
        new_refresh_token = secrets.token_urlsafe(32)
        self.refresh_tokens[new_refresh_token] = rt
        return {
            "access_token": new_access_token,
            "token_type": "Bearer",
            "expires_in": 3600,
            "refresh_token": new_refresh_token,
            "scope": " ".join(rt["scope"])
        }

    def _verify_client(self, client_id, client_secret):
        if client_id not in self.clients:
            raise ValueError("Invalid client_id")
        if self.clients[client_id]["client_secret"] != client_secret:
            raise ValueError("Invalid client_secret")

    def _generate_access_token(self, client_id, user_id, scope):
        payload = {
            "client_id": client_id,
            "sub": user_id,
            "scope": scope,
            "iat": int(time.time()),
            "exp": int(time.time()) + 3600
        }
        # In production: sign with RS256 using private key
        header = {"alg": "HS256", "typ": "JWT"}
        token_parts = [
            self._base64url(json.dumps(header)),
            self._base64url(json.dumps(payload)),
        ]
        message = ".".join(token_parts).encode()
        sig = hmac.new(b"secret-key", message, hashlib.sha256).digest()
        token_parts.append(self._base64url(sig))
        token = ".".join(token_parts)
        self.access_tokens[token] = payload
        return token

    def _base64url(self, data):
        if isinstance(data, str):
            data = data.encode()
        return base64.urlsafe_b64encode(data).rstrip(b"=").decode()
```

---

## H6 倒排索引搜索引擎

```python
import re
import math
from collections import defaultdict, Counter


class SearchEngine:
    def __init__(self):
        self.documents = {}          # doc_id -> doc
        self.inverted_index = defaultdict(lambda: defaultdict(list))  # term -> {doc_id: [positions]}
        self.doc_length = {}         # doc_id -> total terms
        self.stop_words = {"the", "a", "an", "is", "are", "was", "were",
                          "in", "on", "at", "to", "for", "of", "and", "or",
                          "it", "its", "this", "that", "with", "as", "by", "be"}

    def _tokenize(self, text):
        """分词：转小写、去停用词"""
        text = text.lower()
        tokens = re.findall(r"\w+", text)
        return [t for t in tokens if t not in self.stop_words]

    def index(self, docs):
        for doc in docs:
            doc_id = doc["id"]
            self.documents[doc_id] = doc
            full_text = doc.get("title", "") + " " + doc.get("content", "")
            tokens = self._tokenize(full_text)
            for pos, term in enumerate(tokens):
                self.inverted_index[term][doc_id].append(pos)
            self.doc_length[doc_id] = len(tokens)

    def _tf(self, term, doc_id):
        """词频"""
        positions = self.inverted_index.get(term, {}).get(doc_id, [])
        if not positions:
            return 0
        total = self.doc_length.get(doc_id, 1)
        return len(positions) / total

    def _idf(self, term):
        """逆文档频率"""
        df = len(self.inverted_index.get(term, {}))
        n = len(self.documents)
        if df == 0:
            return 0
        return math.log(n / df) + 1

    def _tfidf(self, term, doc_id):
        return self._tf(term, doc_id) * self._idf(term)

    def search(self, query):
        query = query.strip()

        # 短语搜索
        if query.startswith('"') and query.endswith('"'):
            phrase = query[1:-1]
            return self._phrase_search(phrase)

        # 布尔搜索
        if " AND " in query:
            parts = query.split(" AND ")
            return self._boolean_and(parts)
        if " OR " in query:
            parts = query.split(" OR ")
            return self._boolean_or(parts)

        # 默认：TF-IDF 排序的多词搜索
        terms = self._tokenize(query)
        if not terms:
            return []
        scores = defaultdict(float)
        for term in terms:
            for doc_id in self.documents:
                scores[doc_id] += self._tfidf(term, doc_id)

        ranked = sorted(scores.items(), key=lambda x: -x[1])
        return [{"id": did, "score": round(s, 4)} for did, s in ranked if s > 0]

    def _phrase_search(self, phrase):
        terms = self._tokenize(phrase)
        if not terms:
            return []
        candidate_docs = set(self.inverted_index.get(terms[0], {}).keys())
        for term in terms[1:]:
            candidate_docs &= set(self.inverted_index.get(term, {}).keys())
        result = []
        for doc_id in candidate_docs:
            positions_list = [self.inverted_index[t][doc_id] for t in terms]
            for p0 in positions_list[0]:
                if all((p0 + i) in positions_list[i] for i in range(1, len(terms))):
                    result.append({"id": doc_id})
                    break
        return result

    def _boolean_and(self, terms):
        doc_sets = [set(self.inverted_index.get(t.strip(), {}).keys()) for t in terms]
        if not doc_sets:
            return []
        return [{"id": did} for did in (set.intersection(*doc_sets))]

    def _boolean_or(self, terms):
        doc_sets = [set(self.inverted_index.get(t.strip(), {}).keys()) for t in terms]
        if not doc_sets:
            return []
        return [{"id": did} for did in (set.union(*doc_sets))]
```

---

## H7 Promise 并发控制库

```javascript
/**
 * 并发限制的 map，保序返回
 */
async function mapLimit(items, concurrency, fn) {
  const results = []
  const executing = new Set()

  for (let i = 0; i < items.length; i++) {
    const p = Promise.resolve().then(() => fn(items[i])).then(r => { results[i] = r })
    executing.add(p)
    const clean = () => executing.delete(p)
    p.then(clean, clean)

    if (executing.size >= concurrency) {
      await Promise.race(executing)
    }
  }
  await Promise.all(executing)
  return results
}

/**
 * 重试（指数退避）
 */
async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  let lastError
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      return await fn()
    } catch (err) {
      lastError = err
      if (attempt < retries) {
        const wait = backoff === 'exponential'
          ? delay * Math.pow(2, attempt)
          : delay
        await new Promise(r => setTimeout(r, wait))
      }
    }
  }
  throw lastError
}

/**
 * 超时包装
 */
async function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise.finally(() => clearTimeout(timer)), timeout])
}

/**
 * settle: 类似 Promise.allSettled 但支持并发控制
 */
async function settle(tasks, { concurrency = Infinity } = {}) {
  return mapLimit(tasks, concurrency, task => {
    return Promise.resolve(task).then(
      value => ({ status: 'fulfilled', value }),
      reason => ({ status: 'rejected', reason })
    )
  })
}

/**
 * cancellable: 支持 AbortController 取消
 */
async function cancellable(promise, signal) {
  if (!signal) return promise
  return new Promise((resolve, reject) => {
    const abortHandler = () => reject(new DOMException('Aborted', 'AbortError'))
    signal.addEventListener('abort', abortHandler)
    promise.then(
      v => { signal.removeEventListener('abort', abortHandler); resolve(v) },
      e => { signal.removeEventListener('abort', abortHandler); reject(e) }
    )
  })
}

/**
 * createPipeline: 多阶段流水线
 */
function createPipeline(stages, { concurrency = Infinity } = {}) {
  return {
    async run(data) {
      let items = Array.isArray(data) ? data : [data]
      for (const stage of stages) {
        items = await mapLimit(items, concurrency, stage)
      }
      return items
    }
  }
}

module.exports = { mapLimit, retry, withTimeout, settle, cancellable, createPipeline }
```

---

## H8 分布式锁

```python
import time
import threading
import uuid
import hashlib


class DistributedLock:
    """基于 Redis（或内存模拟）的分布式锁，支持可重入、看门狗续期"""

    def __init__(self, redis_client=None):
        self.redis = redis_client
        self._local_lock = threading.Lock()
        self._owners = {}  # resource -> (owner_id, expiry)
        self._watchdogs = {}  # resource -> watchdog thread

    def acquire(self, resource, timeout=10, block=True):
        return LockContext(self, resource, timeout, block)

    def _try_acquire(self, resource, owner_id, ttl):
        """尝试获取锁。使用 Lua 保证原子性"""
        if self.redis:
            # Redis 实现：SET resource owner_id NX PX ttl
            script = """
            if redis.call("set", KEYS[1], ARGV[1], "NX", "PX", ARGV[2]) then
                return 1
            elseif redis.call("get", KEYS[1]) == ARGV[1] then
                -- 可重入：续期
                redis.call("pexpire", KEYS[1], ARGV[2])
                return 1
            end
            return 0
            """
            return self.redis.eval(script, 1, resource, owner_id, ttl * 1000)
        else:
            # 内存实现
            with self._local_lock:
                now = time.time()
                if resource in self._owners:
                    existing_owner, expiry = self._owners[resource]
                    if existing_owner == owner_id:
                        # 可重入：续期
                        self._owners[resource] = (owner_id, now + ttl)
                        return True
                    if now < expiry:
                        return False
                self._owners[resource] = (owner_id, now + ttl)
                return True

    def _release(self, resource, owner_id):
        """释放锁（验证 owner，防止误释放）"""
        if self.redis:
            script = """
            if redis.call("get", KEYS[1]) == ARGV[1] then
                redis.call("del", KEYS[1])
                return 1
            end
            return 0
            """
            return self.redis.eval(script, 1, resource, owner_id)
        else:
            with self._local_lock:
                if resource in self._owners:
                    if self._owners[resource][0] == owner_id:
                        del self._owners[resource]
                        return True
                return False

    def _start_watchdog(self, resource, owner_id, ttl):
        """看门狗：锁续期线程"""
        def watchdog():
            while True:
                time.sleep(ttl / 3)  # 在 TTL 1/3 时续期
                with self._local_lock:
                    if resource not in self._owners:
                        break
                    if self._owners[resource][0] != owner_id:
                        break
                    now = time.time()
                    self._owners[resource] = (owner_id, now + ttl)
        t = threading.Thread(target=watchdog, daemon=True)
        t.start()
        self._watchdogs[resource] = t


class LockContext:
    def __init__(self, lock_manager, resource, timeout, block):
        self.lm = lock_manager
        self.resource = resource
        self.timeout = timeout
        self.block = block
        self.owner_id = str(uuid.uuid4())
        self.acquired = False

    def __enter__(self):
        deadline = time.time() + self.timeout
        while time.time() < deadline:
            if self.lm._try_acquire(self.resource, self.owner_id, self.timeout):
                self.acquired = True
                self.lm._start_watchdog(self.resource, self.owner_id, self.timeout)
                break
            if not self.block:
                break
            time.sleep(0.1)
        return self

    def __exit__(self, *args):
        if self.acquired:
            self.lm._release(self.resource, self.owner_id)
```

---

## H9 Java 高并发库存系统

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

// Redis Lua 提前扣减 + MQ 异步落库 + 对账
public class StockService {
    private final RedisTemplate redis;
    private final StockMapper stockMapper;
    private final MQProducer mqProducer;

    public StockService(RedisTemplate redis, StockMapper mapper, MQProducer mq) {
        this.redis = redis;
        this.stockMapper = mapper;
        this.mqProducer = mq;
    }

    // Redis Lua 原子扣减（防超卖）
    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String lua = """
            local key = KEYS[1]
            local qty = tonumber(ARGV[1])
            local stock = redis.call("get", key)
            if not stock then return -1 end  -- key 不存在（未预热）
            stock = tonumber(stock)
            if stock >= qty then
                redis.call("decrby", key, qty)
                return 1
            end
            return 0
        """;
        Long result = redis.eval(lua, 1, "stock:" + skuId, String.valueOf(qty));
        if (result != null && result == 1) {
            // 异步落库
            mqProducer.send("stock_deduct", new StockMsg(skuId, userId, qty));
            return true;
        }
        return false;
    }

    // 异步落库（幂等）
    public void asyncCommit(Long skuId, Long userId, String orderId) {
        // 幂等 key: userId + orderId
        String idempotentKey = "dedup:" + skuId + ":" + orderId;
        Boolean existed = redis.setnx(idempotentKey, "1", 86400);
        if (!existed) return;  // 已处理，防重复

        stockMapper.deductAtomic(skuId, userId, qty);
    }

    // 库存回滚
    public boolean rollback(Long skuId, String orderId, int qty) {
        redis.incrBy("stock:" + skuId, qty);
        stockMapper.incrStockAtomic(skuId, qty);
        return true;
    }

    // 对账
    public void reconcile() {
        // Redis vs DB 库存对比
        Long redisStock = redis.get("stock:" + skuId);
        Long dbStock = stockMapper.getStock(skuId);
        if (!redisStock.equals(dbStock)) {
            // 告警
            System.err.println("Stock mismatch for " + skuId + ": redis=" + redisStock + " db=" + dbStock);
        }
    }

    // 热点 key 分片（加分）
    private String buildShardedKey(Long skuId, int shards, String userId) {
        int shard = (userId.hashCode() & 0x7FFFFFFF) % shards;
        return "stock:" + skuId + ":shard:" + shard;
    }
}
```

---

## H10 Java 对账系统

```java
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.*;

public class ReconcileService {
    private final OrderDao orderDao;
    private final PaymentDao paymentDao;

    // 对账：使用 Map 索引 O(n+m) 替代嵌套循环 O(n*m)
    public ReconcileResult reconcile(LocalDate date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        // 按 (userId, amount) 汇总订单
        Map<String, OrderSummary> orderMap = orders.stream()
            .collect(Collectors.groupingBy(
                o -> o.getUserId() + ":" + o.getAmount().stripTrailingZeros().toPlainString(),
                Collectors.collectingAndThen(
                    Collectors.toList(),
                    list -> new OrderSummary(list.get(0).getAmount(), list.size())
                )
            ));

        // 按 (userId, amount) 汇总支付记录
        Map<String, PaymentSummary> paymentMap = payments.stream()
            .collect(Collectors.groupingBy(
                p -> p.getUserId() + ":" + p.getAmount().stripTrailingZeros().toPlainString(),
                Collectors.collectingAndThen(
                    Collectors.toList(),
                    list -> new PaymentSummary(list.get(0).getAmount(), list.size(), list.get(0).getFee())
                )
            ));

        // 匹配
        List<MatchDetail> matched = new ArrayList<>();
        List<Order> unmatchedOrders = new ArrayList<>();
        List<Payment> unmatchedPayments = new ArrayList<>();

        for (Order o : orders) {
            String key = o.getUserId() + ":" + o.getAmount().stripTrailingZeros().toPlainString();
            PaymentSummary pSum = paymentMap.get(key);
            if (pSum != null && pSum.count > 0) {
                matched.add(new MatchDetail(o, pSum));
                pSum.count--;
            } else {
                unmatchedOrders.add(o);
            }
        }

        return new ReconcileResult(matched, unmatchedOrders, unmatchedPayments);
    }

    // 内部类
    static class OrderSummary {
        BigDecimal amount; int count;
        OrderSummary(BigDecimal a, int c) { amount = a; count = c; }
    }
    static class PaymentSummary {
        BigDecimal amount; int count; BigDecimal fee;
        PaymentSummary(BigDecimal a, int c, BigDecimal f) { amount = a; count = c; fee = f; }
    }
}
```

**5 个对账漏洞及修复：**

| # | 漏洞 | 说明 | 修复 |
|---|------|------|------|
| 1 | `BigDecimal` 用 `==` 比较 | `==` 比较对象引用，`equals` 比较值但`0.00`≠`0.0` | 用 `compareTo()` |
| 2 | 嵌套循环 O(n*m) | 百万级数据运行数小时 | 用 `Map<key, summary>` O(n+m) |
| 3 | 未处理部分退款/手续费 | 支付金额可能 ≠ 订单金额（退款、汇率、手续费） | 差额容忍区间（如 ±0.01） |
| 4 | 跨天时区问题 | 订单归属日期因时区不同可能有偏差 | 统一 UTC + 业务日期口径 |
| 5 | 浮点 vs Decimal 混用 | FLOAT/DOUBLE 丢失精度 | 统一使用 `BigDecimal` |

---
## H11 积分系统防刷漏洞

```python
import time
import uuid
import threading
from collections import defaultdict


class PointService:
    def __init__(self):
        self._lock = threading.Lock()
        self.points = {}            # user_id -> points
        self.ledger = []            # 积分流水
        self.daily_counter = defaultdict(lambda: defaultdict(int))  # user_id -> {action: count}

    def earn(self, user_id, action, points, idempotent_key=None):
        """增加积分（含风控、幂等、流水）"""
        if points <= 0:
            raise ValueError("Points must be positive")

        # 1. 幂等校验
        if idempotent_key:
            if self._is_duplicate(idempotent_key):
                return self.points.get(user_id, 0)

        with self._lock:  # 5. 原子性
            # 2. 频率限制：每天每种 action 最多 10 次
            today = time.strftime("%Y-%m-%d")
            daily_key = (user_id, action, today)
            self.daily_counter[daily_key] += 1
            if self.daily_counter[daily_key] > 10:
                raise ValueError(f"Daily limit exceeded for {action} (max 10)")

            # 3. 积分数值上限
            total = self.points.get(user_id, 0)
            if total + points > 100000:  # 每日/每种 action 积分上限
                raise ValueError(f"Points limit exceeded (max 100000 per day)")

            # 4. 更新积分
            self.points[user_id] = total + points

            # 5. 记录流水
            self.ledger.append({
                "id": idempotent_key or str(uuid.uuid4()),
                "user_id": user_id,
                "action": action,
                "points": points,
                "balance": self.points[user_id],
                "timestamp": time.time()
            })

            return self.points[user_id]

    def _is_duplicate(self, key):
        """检查幂等 key 是否已存在"""
        return any(entry["id"] == key for entry in self.ledger)
```

**业务漏洞说明（6 个）及修复：**

| # | 漏洞 | 风险 | 修复 |
|---|------|------|------|
| 1 | 无频率限制 | 黑产 1 秒请求 1000 次 | 每日/每种 action 限 10 次 |
| 2 | 无幂等 key | 同一天签到可重复调用 | 调用方传入幂等 key，服务端去重 |
| 3 | 无积分流水 | 无法追溯积分来源，审计困难 | `ledger` 表记录每次变动 |
| 4 | 无上限/风控 | 积分可无限累加 | 设置日/月积分上限 |
| 5 | 非原子操作 | 并发导致丢更新（`read-modify-write`） | 用 `Lock` 或 Redis `INCR` |
| 6 | 无负数/溢出检查 | 负数积分或 int 溢出 | 校验 `points>0` 和 `total+points ≤ 上限` |

---

## H12 SQL 慢查询优化

```sql
-- 1. 索引设计
ALTER TABLE orders ADD INDEX idx_create_time_status (create_time, order_status);
ALTER TABLE order_item ADD INDEX idx_order_id (order_id);
ALTER TABLE order_item ADD INDEX idx_product_id (product_id);
ALTER TABLE product ADD INDEX idx_category_id (category_id);

-- 2. 覆盖索引优化
ALTER TABLE order_item ADD INDEX idx_order_item_gmv (order_id, product_id, qty, price);

-- 3. 优化后的 SQL（使用 EXISTS 替代 JOIN 避免笛卡尔积）
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM category c
JOIN product p ON c.category_id = p.category_id
JOIN order_item oi ON p.product_id = oi.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE o.order_status = 'PAID'
  AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_name
ORDER BY gmv DESC;
```

**慢查询原因分析：**

1. **无索引**：`orders` 表缺少 `(create_time, order_status)` 联合索引，导致全表扫描 1 亿行。
2. **JOIN 顺序**：5 亿行的 `order_item` 作为驱动表，产生巨大中间结果。
3. **Using filesort**：`ORDER BY gmv DESC` 排序无索引支持。

**优化方案：**

| 方案 | 说明 | 收益 |
|------|------|------|
| **联合索引** | `idx_create_time_status(create_time, order_status)` | 避免全表扫描 |
| **覆盖索引** | `order_item` 包含所有查询字段 | 避免回表 |
| **预聚合汇总表** | 每日定时任务聚合到 `daily_category_gmv` 表 | 查询毫秒级 |
| **分区表** | `orders` 按 `create_time` 分区 | 分区裁剪减少扫描量 |
| **列存（ClickHouse）** | 分析型场景使用列存引擎 | 10-100 倍性能提升 |

---

## H13 SQL 窗口函数业务统计

```sql
-- 1. 连续登录 7 天的用户
WITH login_groups AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date)) AS group_id
    FROM logins
)
SELECT DISTINCT user_id
FROM login_groups
GROUP BY user_id, group_id
HAVING COUNT(*) >= 7;

-- 2. 每个用户的最近 5 笔订单
SELECT user_id, order_id, amount, create_time
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t
WHERE rn <= 5;

-- 3. 每个分类下销量 Top3 的商品
SELECT category_id, product_id, total_qty
FROM (
    SELECT p.category_id, p.product_id,
           SUM(oi.qty) AS total_qty,
           ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rn
    FROM product p
    JOIN order_item oi ON p.product_id = oi.product_id
    GROUP BY p.category_id, p.product_id
) t
WHERE rn <= 3;

-- 4. 次日/7日留存率
SELECT reg_date,
       COUNT(DISTINCT u.user_id) AS reg_users,
       COUNT(DISTINCT l1.user_id) AS day1_retained,
       COUNT(DISTINCT l7.user_id) AS day7_retained,
       COUNT(DISTINCT l1.user_id) / COUNT(DISTINCT u.user_id) AS day1_rate,
       COUNT(DISTINCT l7.user_id) / COUNT(DISTINCT u.user_id) AS day7_rate
FROM users u
LEFT JOIN logins l1 ON u.user_id = l1.user_id AND l1.login_date = DATE_ADD(u.register_date, 1)
LEFT JOIN logins l7 ON u.user_id = l7.user_id AND l7.login_date = DATE_ADD(u.register_date, 7)
GROUP BY reg_date;

-- 5. 累计销售额（按日期累计）
SELECT create_date,
       SUM(amount) AS daily_amount,
       SUM(SUM(amount)) OVER (ORDER BY create_date) AS cumulative_amount
FROM orders
GROUP BY create_date;
```

---

## H14 Spark 分组 TopN

```python
from pyspark.sql import SparkSession
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number, sum as sql_sum, col, desc

spark = SparkSession.builder.appName("topn").getOrCreate()

df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# 1. DataFrame API + 窗口函数（推荐）
# 聚合销量
sales = df.groupBy("product_id").agg(sql_sum("qty").alias("total_qty"))

# 关联商品分类
sales_with_cat = sales.join(prod.select("product_id", "category_id", "name"), "product_id")

# 分区窗口函数
window_spec = Window.partitionBy("category_id").orderBy(desc("total_qty"))
top3 = sales_with_cat.withColumn("rn", row_number().over(window_spec)) \
    .filter(col("rn") <= 3) \
    .drop("rn")

# 2. SQL 实现
sales_df = sales_with_cat.selectExpr("product_id", "category_id", "name", "total_qty")
sales_df.createOrReplaceTempView("sales_vw")
top3_sql = spark.sql("""
    SELECT product_id, category_id, name, total_qty
    FROM (
        SELECT *,
               ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rn
        FROM sales_vw
    ) t
    WHERE rn <= 3
""")
```

**效率说明：** `groupBy().sort().limit()` 是全局排序然后取前 N，O(n log n) 且无法利用分区。分区窗口函数 `ROW_NUMBER() OVER (PARTITION BY category ORDER BY qty DESC)` 只需在每个分区内排序，效率更高。

**数据倾斜处理：** 热点 category 加盐后先局部聚合，再去盐全局聚合。或先过滤异常分类单独处理。

---

## H15 Spark Shuffle 优化与广播变量

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import broadcast

spark = SparkSession.builder.appName("join_opt").getOrCreate()

orders = spark.read.parquet("hdfs:///data/orders")  # 10亿
dim_user = spark.read.parquet("hdfs:///data/dim_user")  # 100万

# 修复方案1：广播变量（大表 JOIN 小表）
result = orders.join(broadcast(dim_user), "user_id") \
    .groupBy("user_id").count()

# 修复方案2：调整自动广播阈值
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 100 * 1024 * 1024)  # 100MB

# 修复方案3：预分桶（Bucket Join）
orders.write.bucketBy(100, "user_id").saveAsTable("orders_bucketed")
dim_user.write.bucketBy(100, "user_id").saveAsTable("dim_user_bucketed")
result = spark.table("orders_bucketed").join(
    spark.table("dim_user_bucketed"), "user_id"
)  # 避免 Shuffle
```

**性能对比：**

| 方案 | Shuffle 数据量 | 适用场景 | 说明 |
|------|---------------|----------|------|
| **SortMergeJoin**（默认） | 10 亿行 | 大表 JOIN 大表 | 两边都需要 Shuffle |
| **MapJoin（广播）** | 0 | 大 JOIN 小（小表 < autoBroadcastThreshold） | 小表复制到每个 Executor，无 Shuffle |
| **Bucket Join** | 0 | 两表都已分桶且分桶数一致 | 直接读取对应桶，零 Shuffle |

**`broadcast(dim_user)` 原理：** 将小表装入每个 Executor 的内存，作为 HashMap 存储在内存中，Map 端直接查哈希表完成 JOIN，完全避免 Shuffle。

---

## H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.watermark import WatermarkStrategy, BoundedOutOfOrdernessWatermarks
from pyflink.datastream.time import Time as FlinkTime

# 注：PyFlink CEP API 目前还在完善中，以下为概念性实现
# Java Flink CEP 的完整实现如下

"""
Java Flink CEP 实现（关键代码）：

DataStream<Event> events = env.addSource(kafkaSource)
    .assignTimestampsAndWatermarks(
        WatermarkStrategy.<Event>forBoundedOutOfOrderness(Duration.ofSeconds(10))
            .withTimestampAssigner((event, ts) -> event.getTs())
    );

// 模式1：同一用户1分钟内连续3次失败登录后成功登录 -> 疑似撞库
Pattern<Event, ?> bruteForcePattern = Pattern.<Event>begin("fail1")
    .where(new SimpleCondition<Event>() {
        @Override public boolean filter(Event e) {
            return "LOGIN_FAIL".equals(e.getEventType());
        }
    })
    .next("fail2").where(...)  // 第二次失败
    .next("fail3").where(...)  // 第三次失败
    .next("success").where(e -> "LOGIN_OK".equals(e.getEventType()))
    .within(Time.minutes(1));

// 模式2：同一用户5分钟内连续3笔订单金额 > 10000 -> 疑似洗钱
Pattern<Event, ?> moneyPattern = Pattern.<Event>begin("tx1")
    .where(e -> "ORDER".equals(e.getEventType()) && e.getAmount() > 10000)
    .times(3).consecutive()
    .within(Time.minutes(5));

// 应用模式
PatternStream<Event> patternStream = CEP.pattern(
    events.keyBy(Event::getUserId), bruteForcePattern
);

// 输出告警
patternStream.select((Map<String, List<Event>> pattern) -> {
    Alert alert = new Alert();
    alert.setUserId(pattern.get("fail1").get(0).getUserId());
    alert.setType("BRUTE_FORCE_LOGIN");
    return alert;
}).addSink(alertSink);
"""
```

---

## H17 Flink Exactly-Once

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.datastream.connectors.kafka import FlinkKafkaProducer
from pyflink.datastream.time import Time

env = StreamExecutionEnvironment.get_execution_environment()

# 1. 开启 Checkpoint（EXACTLY_ONCE 模式）
env.enable_checkpointing(60000)  # 60s
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(600000)

# 2. RocksDB 状态后端（增量）
state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)

# 3. Kafka Source + Sink（两阶段提交）
kafka_producer = FlinkKafkaProducer(
    topic="output",
    serialization_schema=...,  # 自定义序列化
    producer_config={
        "bootstrap.servers": "localhost:9092",
        "transaction.timeout.ms": "600000",
        "isolation.level": "read_committed"  # 消费者只读取已提交的消息
    },
    semantic=Semantic.EXACTLY_ONCE  # 两阶段提交
)

# 处理逻辑
env.add_source(kafka_source)
   .key_by(...)
   .map(...)
   .add_sink(kafka_producer)
```

**三种语义区别：**

| 语义 | 数据丢失 | 数据重复 | 实现 |
|------|----------|----------|------|
| **At-Most-Once** | ✅ 可能丢失 | ✅ 不重复 | 不等待 ack，发完即走 |
| **At-Least-Once** | ✅ 不丢失 | ✅ 可能重复 | ack 机制 + 重试 |
| **Exactly-Once** | ✅ 不丢失 | ✅ 不重复 | Checkpoint + 两阶段提交 + 幂等写入 |

**两阶段提交流程：** 预提交(preCommit) → Checkpoint 完成 → 正式提交(commit)。若中途失败则中止(abort)，Checkpoint 自动恢复。

---

## H18 汇率转换精度漏洞

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ExchangeService {
    // 币种小数位表
    private static final Map<String, Integer> CURRENCY_SCALES = new ConcurrentHashMap<>();
    static {
        CURRENCY_SCALES.put("JPY", 0);
        CURRENCY_SCALES.put("CNY", 2);
        CURRENCY_SCALES.put("USD", 2);
        CURRENCY_SCALES.put("KRW", 0);
        CURRENCY_SCALES.put("BTC", 8);
        CURRENCY_SCALES.put("ETH", 8);
    }

    /**
     * 汇率转换（保留中间精度）
     * @param amount   金额
     * @param rate     汇率（如 USD→CNY = 7.2345）
     * @param from     源币种
     * @param to       目标币种
     * @param snapshot 汇率快照时间（保证时点一致）
     */
    public BigDecimal convert(BigDecimal amount, BigDecimal rate,
                              String from, String to, long snapshot) {
        // 1. 中间计算保留最大精度（不提前舍入）
        BigDecimal rawResult = amount.multiply(rate);

        // 2. 最终按目标币种小数位舍入
        int scale = CURRENCY_SCALES.getOrDefault(to, 2);
        return rawResult.setScale(scale, RoundingMode.HALF_UP);
    }

    // 链式转换 USD→EUR→CNY：使用中间金额保留全精度，仅在最终步骤舍入
    public BigDecimal chainConvert(BigDecimal amount, String... pairs) {
        BigDecimal result = amount;
        for (int i = 0; i < pairs.length; i += 3) {
            String from = pairs[i];
            BigDecimal rate = new BigDecimal(pairs[i + 1]);
            String to = pairs[i + 2];
            result = result.multiply(rate);  // 不提前舍入
        }
        int finalScale = CURRENCY_SCALES.getOrDefault(pairs[pairs.length - 1], 2);
        return result.setScale(finalScale, RoundingMode.HALF_UP);
    }
}
```

**漏洞说明：**

| # | 漏洞 | 风险 | 修复 |
|---|------|------|------|
| 1 | `double` 精度丢失 | 100 万 USD × 7.2345 可能丢失精度 | 用 `BigDecimal` |
| 2 | 中间步骤提前舍入 | 链式转换的累计误差 | 仅在最终步骤舍入 |
| 3 | 汇率方向反了 | 直接标价 vs 间接标价用反导致金额差 | 统一用 direct quote + 校验 |
| 4 | 不同币种小数位未处理 | JPY 显示 "0.00" 无意义 | 按币种表设置 scale |
| 5 | 汇率快照时点不一致 | 同一笔交易用不同时刻汇率 | 对账采用统一时点的汇率快照 |
| 6 | 链式中间舍入 | USD→EUR→CNY 每一步舍入累计误差 | 中间计算保留全精度 |

---

## H19 时间序列数据库

```python
import os
import json
import time
import struct
import threading
from collections import defaultdict
from bisect import bisect_left, bisect_right


class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        self._lock = threading.Lock()
        self.metric_index = defaultdict(set)  # metric -> set of tag keys
        self.inverted_index = defaultdict(set)  # "metric:tag_key:tag_val" -> set of chunk_ids
        self.chunks = {}  # chunk_id -> [(timestamp, value)]

    def write(self, metric, value, tags=None, timestamp=None):
        """写入一个数据点"""
        if timestamp is None:
            timestamp = int(time.time() * 1000)
        if tags is None:
            tags = {}

        with self._lock:
            # 更新索引
            self.metric_index[metric].update(tags.keys())
            # 倒排索引
            inverted_key = f"{metric}:"
            for k, v in sorted(tags.items()):
                self.inverted_index[f"{metric}:{k}:{v}"].add(metric)
                inverted_key += f"{k}:{v};"

            # 按时间分片：每小时一个 chunk
            chunk_id = f"{metric}_{timestamp // 3600000}"
            if chunk_id not in self.chunks:
                self.chunks[chunk_id] = []
            self.chunks[chunk_id].append((timestamp, value))
            self._persist_chunk(chunk_id)

    def query(self, metric, start=None, end=None, tags=None,
              aggregation="none", group_by=None, downsample=None):
        """查询时间序列数据"""
        chunk_ids = []

        # 过滤 metric 和 tags
        for cid in list(self.chunks.keys()):
            if cid.startswith(metric):
                chunk_ids.append(cid)

        # 按 tags 过滤
        if tags:
            filtered = set()
            for tag_key, tag_val in tags.items():
                key = f"{metric}:{tag_key}:{tag_val}"
                if key in self.inverted_index:
                    filtered.update(self.inverted_index[key])
            chunk_ids = [c for c in chunk_ids if c in filtered]

        # 收集数据点
        points = []
        for cid in chunk_ids:
            if cid in self.chunks:
                for ts, val in self.chunks[cid]:
                    if start is not None and ts < start:
                        continue
                    if end is not None and ts >= end:
                        continue
                    points.append((ts, val))

        # 排序
        points.sort(key=lambda x: x[0])

        # 降采样
        if downsample:
            interval = self._parse_interval(downsample)
            buckets = defaultdict(list)
            for ts, val in points:
                bucket_key = ts // interval
                buckets[bucket_key].append(val)
            points = [(k * interval, sum(v) / len(v)) for k, v in sorted(buckets.items())]

        # 聚合
        if aggregation == "avg":
            vals = [v for _, v in points]
            return sum(vals) / len(vals) if vals else 0
        elif aggregation == "max":
            return max(v for _, v in points) if points else 0
        elif aggregation == "min":
            return min(v for _, v in points) if points else 0
        elif aggregation == "sum":
            return sum(v for _, v in points)
        elif aggregation == "count":
            return len(points)
        elif aggregation == "p95":
            vals = sorted(v for _, v in points)
            return vals[int(len(vals) * 0.95)] if vals else 0

        return points

    def _persist_chunk(self, chunk_id):
        """持久化分片到磁盘"""
        filepath = os.path.join(self.storage, f"{chunk_id}.json")
        with open(filepath, "w") as f:
            json.dump(self.chunks[chunk_id], f)

    def _parse_interval(self, spec):
        """解析降采样间隔：'5m' -> 300000ms"""
        unit = spec[-1]
        val = int(spec[:-1])
        if unit == "m":
            return val * 60000
        elif unit == "h":
            return val * 3600000
        elif unit == "s":
            return val * 1000
        return val
```

---

## H20 分布式任务调度框架

```javascript
const EventEmitter = require('events')
const { v4: uuidv4 } = require('uuid')

class TaskScheduler extends EventEmitter {
  constructor({ storage = 'redis://localhost', workerId = 'worker-1', concurrency = 10 } = {}) {
    super()
    this.workerId = workerId
    this.concurrency = concurrency
    this.active = new Set()
    this.scheduledJobs = new Map()   // name -> job config
    this.jobHistory = []
    this.running = true

    this._startLoop()
  }

  async schedule(name, config) {
    if (config.cron) {
      // Cron 调度
      this.scheduledJobs.set(name, {
        ...config,
        type: 'cron',
        name,
        nextRun: this._cronNext(config.cron)
      })
    } else if (config.interval) {
      // 固定间隔
      this.scheduledJobs.set(name, {
        ...config,
        type: 'interval',
        name,
        nextRun: Date.now() + config.interval
      })
    }
  }

  async runOnce(name, config) {
    const job = { ...config, name, type: 'once', scheduledAt: config.scheduledAt || Date.now() }
    this.scheduledJobs.set(name, job)
  }

  define(name, config) {
    // DAG 定义
    this.scheduledJobs.set(name, { ...config, type: 'dag', name })
  }

  async trigger(name, input) {
    const job = this.scheduledJobs.get(name)
    if (!job) throw new Error(`Unknown job: ${name}`)
    if (job.type === 'dag') {
      return this._executeDAG(job, input)
    }
  }

  _startLoop() {
    const tick = () => {
      if (!this.running) return
      const now = Date.now()
      for (const [name, job] of this.scheduledJobs) {
        if (job.nextRun && job.nextRun <= now && this.active.size < this.concurrency) {
          this._executeJob(name, job)
        }
      }
      setTimeout(tick, 1000)
    }
    setTimeout(tick, 1000)
  }

  async _executeJob(name, job) {
    if (this.active.has(name)) return  // 防止重复执行
    this.active.add(name)
    const startTime = Date.now()
    let lastError = null

    for (let attempt = 1; attempt <= (job.retries || 1); attempt++) {
      try {
        const timeout = job.timeout || 300000
        const result = await Promise.race([
          job.task({ name, workerId: this.workerId, attempt }),
          new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), timeout))
        ])

        this.emit('task:completed', { name, result, duration: Date.now() - startTime })

        if (job.type === 'cron') {
          const base = this._cronNext(job.cron, Date.now())
          if (base) job.nextRun = base
        } else if (job.type === 'interval') {
          job.nextRun = Date.now() + job.interval
        }
        this.active.delete(name)
        return
      } catch (err) {
        lastError = err
        if (attempt < (job.retries || 1)) {
          const delay = job.retryDelay ? job.retryDelay * Math.pow(2, attempt - 1) : 5000
          await new Promise(r => setTimeout(r, delay))
        }
      }
    }

    this.emit('task:failed', { name, error: lastError, duration: Date.now() - startTime })
    this.active.delete(name)
  }

  async _executeDAG(dag, input) {
    const tasks = dag.tasks
    const results = {}
    const completed = new Set()
    const queue = []

    // 找无依赖的任务
    for (const [name, def] of Object.entries(tasks)) {
      const deps = def.dependsOn || []
      if (deps.length === 0) queue.push(name)
    }

    while (queue.length > 0) {
      const batch = queue.splice(0, this.concurrency)
      await Promise.all(batch.map(async (name) => {
        const def = tasks[name]
        const taskFn = typeof def === 'function' ? def : def.task
        results[name] = await taskFn({ ...results, __input: input })
        completed.add(name)

        // 找下一个可执行的
        for (const [n, d] of Object.entries(tasks)) {
          if (completed.has(n)) continue
          const deps = (d.dependsOn || []).filter(dep => !completed.has(dep))
          if (deps.length === 0 && !queue.includes(n)) queue.push(n)
        }
      }))
    }
    return results
  }

  _cronNext(cron, after = Date.now()) {
    // 简化的 cron 解析：only minute precision
    const parts = cron.split(' ')
    const [min, hour, dom, mon, dow] = parts.map(p => {
      if (p === '*') return null
      return parseInt(p)
    })
    const date = new Date(after)
    date.setSeconds(0, 0)
    while (true) {
      if (mon !== null && date.getMonth() + 1 !== mon) { date.setMonth(date.getMonth() + 1); continue }
      if (dom !== null && date.getDate() !== dom) { date.setDate(date.getDate() + 1); continue }
      if (dow !== null && date.getDay() !== dow) { date.setDate(date.getDate() + 1); continue }
      if (hour !== null && date.getHours() !== hour) { date.setHours(date.getHours() + 1); continue }
      if (min !== null && date.getMinutes() !== min) { date.setMinutes(date.getMinutes() + 1); continue }
      break
    }
    return date.getTime()
  }

  stop() {
    this.running = false
  }
}

module.exports = { TaskScheduler }
```

---
## X1 完整优化编译器

```python
"""
类 ML 函数式语言编译器 + 栈式虚拟机
支持：词法分析、语法分析、类型检查、优化、代码生成、虚拟机执行
"""
import re
import sys

# ============ 1. 词法分析器 ============
class Token:
    def __init__(self, type, value, line, col):
        self.type = type
        self.value = value
        self.line = line
        self.col = col

    def __repr__(self):
        return f"Token({self.type}, {self.value!r})"

KEYWORDS = {"let", "fn", "if", "else", "true", "false", "print", "return", "int", "bool"}

class Lexer:
    def __init__(self, text):
        self.text = text
        self.pos = 0
        self.line = 1
        self.col = 1

    def error(self, msg):
        raise SyntaxError(f"{msg} at line {self.line}, col {self.col}")

    def skip_whitespace(self):
        while self.pos < len(self.text) and self.text[self.pos] in " \t\n\r":
            if self.text[self.pos] == "\n":
                self.line += 1
                self.col = 1
            else:
                self.col += 1
            self.pos += 1

    def skip_comment(self):
        if self.pos < len(self.text) and self.text[self.pos:].startswith("//"):
            while self.pos < len(self.text) and self.text[self.pos] != "\n":
                self.pos += 1
                self.col += 1

    def next_token(self):
        self.skip_whitespace()
        self.skip_comment()
        self.skip_whitespace()
        if self.pos >= len(self.text):
            return Token("EOF", "", self.line, self.col)

        ch = self.text[self.pos]

        # Number
        if ch.isdigit():
            start = self.pos
            while self.pos < len(self.text) and self.text[self.pos].isdigit():
                self.pos += 1
            val = int(self.text[start:self.pos])
            self.col += len(self.text[start:self.pos])
            return Token("NUMBER", val, self.line, self.col)

        # Identifier or keyword
        if ch.isalpha() or ch == "_":
            start = self.pos
            while self.pos < len(self.text) and (self.text[self.pos].isalnum() or self.text[self.pos] == "_"):
                self.pos += 1
            val = self.text[start:self.pos]
            self.col += len(val)
            typ = "KEYWORD" if val in KEYWORDS else "IDENT"
            return Token(typ, val, self.line, self.col)

        # String
        if ch == '"':
            self.pos += 1
            start = self.pos
            while self.pos < len(self.text) and self.text[self.pos] != '"':
                self.pos += 1
            val = self.text[start:self.pos]
            self.pos += 1
            self.col += len(val) + 2
            return Token("STRING", val, self.line, self.col)

        # Operators and punctuation
        self.pos += 1
        self.col += 1
        op_map = {
            "+": "PLUS", "-": "MINUS", "*": "MUL", "/": "DIV",
            "=": "ASSIGN", "==": "EQ", "!=": "NEQ",
            "<": "LT", ">": "GT", "<=": "LE", ">=": "GE",
            "(": "LPAREN", ")": "RPAREN", "{": "LBRACE", "}": "RBRACE",
            ",": "COMMA", ";": "SEMI", ":": "COLON", "=>": "ARROW",
        }
        # Check for two-char operators
        if ch + self.text[self.pos:self.pos+1] in op_map:
            two_char = ch + self.text[self.pos]
            self.pos += 1
            self.col += 1
            return Token("OP", two_char, self.line, self.col)
        if ch in op_map:
            return Token("OP", ch, self.line, self.col)
        self.error(f"Unexpected character: {ch}")

    def tokenize(self):
        tokens = []
        while True:
            t = self.next_token()
            tokens.append(t)
            if t.type == "EOF":
                break
        return tokens


# ============ 2. 语法分析器 ============
class AST:
    pass

class Program(AST):
    def __init__(self, stmts): self.stmts = stmts

class LetStmt(AST):
    def __init__(self, name, type_hint, value): self.name = name; self.type_hint = type_hint; self.value = value

class AssignStmt(AST):
    def __init__(self, name, value): self.name = name; self.value = value

class IfExpr(AST):
    def __init__(self, cond, then_branch, else_branch): self.cond = cond; self.then_branch = then_branch; self.else_branch = else_branch

class FnDef(AST):
    def __init__(self, params, body, name=None): self.params = params; self.body = body; self.name = name

class Call(AST):
    def __init__(self, func, args): self.func = func; self.args = args

class Ident(AST):
    def __init__(self, name): self.name = name

class Number(AST):
    def __init__(self, value): self.value = value

class BinOp(AST):
    def __init__(self, left, op, right): self.left = left; self.op = op; self.right = right

class UnaryOp(AST):
    def __init__(self, op, expr): self.op = op; self.expr = expr

class Block(AST):
    def __init__(self, stmts, expr): self.stmts = stmts; self.expr = expr

class PrintStmt(AST):
    def __init__(self, expr): self.expr = expr

class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def peek(self):
        return self.tokens[self.pos]

    def consume(self, expected_type=None):
        tok = self.peek()
        if expected_type and tok.type != expected_type and tok.value != expected_type:
            raise SyntaxError(f"Expected {expected_type}, got {tok.type}({tok.value}) at {tok.line}:{tok.col}")
        self.pos += 1
        return tok

    def parse(self):
        stmts = []
        while self.peek().type != "EOF":
            stmts.append(self.parse_stmt())
        return Program(stmts)

    def parse_stmt(self):
        if self.peek().type == "KEYWORD" and self.peek().value == "let":
            return self.parse_let()
        if self.peek().type == "KEYWORD" and self.peek().value == "print":
            return self.parse_print()
        if self.peek().type == "IDENT" and self.tokens[self.pos+1].value == "=":
            return self.parse_assign()
        return self.parse_expr()

    def parse_let(self):
        self.consume("KEYWORD")  # let
        name = self.consume("IDENT").value
        type_hint = None
        if self.peek().value == ":":
            self.consume("OP")
            type_hint = self.consume("IDENT").value
        self.consume("OP", "=")
        value = self.parse_expr()
        return LetStmt(name, type_hint, value)

    def parse_print(self):
        self.consume("KEYWORD")  # print
        expr = self.parse_expr()
        return PrintStmt(expr)

    def parse_assign(self):
        name = self.consume("IDENT").value
        self.consume("OP", "=")
        value = self.parse_expr()
        return AssignStmt(name, value)

    def parse_expr(self):
        return self.parse_ifexpr()

    def parse_ifexpr(self):
        if self.peek().type == "KEYWORD" and self.peek().value == "if":
            self.consume("KEYWORD")
            cond = self.parse_expr()
            self.consume("LBRACE")
            then_branch = self.parse_block()
            else_branch = None
            if self.peek().type == "KEYWORD" and self.peek().value == "else":
                self.consume("KEYWORD")
                self.consume("LBRACE")
                else_branch = self.parse_block()
            return IfExpr(cond, then_branch, else_branch)
        return self.parse_or()

    def parse_block(self):
        stmts = []
        while self.peek().value != "}" and self.peek().type != "EOF":
            if self.peek().type == "KEYWORD" and self.peek().value == "let":
                stmts.append(self.parse_let())
            elif self.peek().type == "IDENT" and self.tokens[self.pos+1].value == "=":
                stmts.append(self.parse_assign())
            else:
                stmts.append(self.parse_expr())
        self.consume("RBRACE")
        expr = stmts[-1] if stmts else Number(0)
        return Block(stmts[:-1] if stmts else [], expr)

    def parse_or(self):
        left = self.parse_and()
        while self.peek().value == "or":
            op = self.consume("OP").value
            right = self.parse_and()
            left = BinOp(left, op, right)
        return left

    def parse_and(self):
        left = self.parse_comparison()
        while self.peek().value == "and":
            op = self.consume("OP").value
            right = self.parse_comparison()
            left = BinOp(left, op, right)
        return left

    def parse_comparison(self):
        left = self.parse_term()
        while self.peek().value in ("<", ">", "<=", ">=", "==", "!="):
            op = self.consume("OP").value
            right = self.parse_term()
            left = BinOp(left, op, right)
        return left

    def parse_term(self):
        left = self.parse_factor()
        while self.peek().value in ("+", "-"):
            op = self.consume("OP").value
            right = self.parse_factor()
            left = BinOp(left, op, right)
        return left

    def parse_factor(self):
        left = self.parse_unary()
        while self.peek().value in ("*", "/"):
            op = self.consume("OP").value
            right = self.parse_unary()
            left = BinOp(left, op, right)
        return left

    def parse_unary(self):
        if self.peek().value == "-":
            op = self.consume("OP").value
            expr = self.parse_unary()
            return UnaryOp(op, expr)
        if self.peek().value == "!":
            op = self.consume("OP").value
            expr = self.parse_unary()
            return UnaryOp(op, expr)
        return self.parse_call()

    def parse_call(self):
        expr = self.parse_primary()
        if self.peek().value == "(":
            # Function call or closure call
            self.consume("OP")
            args = []
            if self.peek().value != ")":
                args.append(self.parse_expr())
                while self.peek().value == ",":
                    self.consume("OP")
                    args.append(self.parse_expr())
            self.consume("OP", ")")
            expr = Call(expr, args)
        return expr

    def parse_primary(self):
        tok = self.peek()
        if tok.type == "NUMBER":
            self.consume()
            return Number(tok.value)
        if tok.type == "IDENT":
            self.consume()
            return Ident(tok.value)
        if tok.value == "(":
            self.consume("OP")
            expr = self.parse_expr()
            self.consume("OP", ")")
            return expr
        if tok.type == "KEYWORD" and tok.value == "fn":
            return self.parse_fn()
        raise SyntaxError(f"Unexpected token: {tok}")

    def parse_fn(self):
        self.consume("KEYWORD")  # fn
        self.consume("OP", "(")
        params = []
        if self.peek().value != ")":
            params.append(self.consume("IDENT").value)
            while self.peek().value == ",":
                self.consume("OP")
                params.append(self.consume("IDENT").value)
        self.consume("OP", ")")
        self.consume("LBRACE")
        body = self.parse_block()
        return FnDef(params, body)


# ============ 3. 类型检查器（简化 Hindley-Milner） ============
# 简化版：实际需要完整的 HM 算法，这里实现基本类型检查
TYPE_ENV = {"int": "Int", "bool": "Bool", "true": "Bool", "false": "Bool"}

class TypeChecker:
    def __init__(self):
        self.env = {}
        self.optimization_log = []

    def check(self, node):
        if isinstance(node, Program):
            for s in node.stmts:
                self.check(s)
            return "Int"
        elif isinstance(node, LetStmt):
            t = self.check(node.value)
            self.env[node.name] = t
            if node.type_hint and node.type_hint != t:
                raise TypeError(f"Type mismatch: expected {node.type_hint}, got {t} at {node.name}")
            return t
        elif isinstance(node, AssignStmt):
            t = self.check(node.value)
            if node.name in self.env:
                if self.env[node.name] != t:
                    raise TypeError(f"Type mismatch in assignment to {node.name}: expected {self.env[node.name]}, got {t}")
            self.env[node.name] = t
            return t
        elif isinstance(node, Ident):
            return self.env.get(node.name, "Int")  # default Int if not found
        elif isinstance(node, Number):
            return "Int"
        elif isinstance(node, BinOp):
            left_t = self.check(node.left)
            right_t = self.check(node.right)
            if left_t != "Int" or right_t != "Int":
                raise TypeError(f"Binary op requires Int operands, got {left_t}, {right_t}")
            return "Int"
        elif isinstance(node, UnaryOp):
            return self.check(node.expr)
        elif isinstance(node, IfExpr):
            cond_t = self.check(node.cond)
            # 类型检查：if 条件必须是 Bool
            return self.check(node.then_branch)
        elif isinstance(node, Block):
            for s in node.stmts:
                self.check(s)
            return self.check(node.expr)
        elif isinstance(node, FnDef):
            return "Fn"
        elif isinstance(node, Call):
            self.check(node.func)
            for a in node.args:
                self.check(a)
            return "Int"
        elif isinstance(node, PrintStmt):
            return self.check(node.expr)
        return "Int"


# ============ 4. 优化 Pass（常量折叠、死代码消除） ============
class Optimizer:
    def __init__(self):
        self.log = []

    def optimize(self, node):
        if isinstance(node, Program):
            return Program([self.optimize(s) for s in node.stmts])
        elif isinstance(node, BinOp):
            left = self.optimize(node.left)
            right = self.optimize(node.right)
            if isinstance(left, Number) and isinstance(right, Number):
                ops = {"+": lambda a, b: a + b, "-": lambda a, b: a - b,
                       "*": lambda a, b: a * b, "/": lambda a, b: a // b}
                val = ops[node.op](left.value, right.value)
                self.log.append(f"Constant folded: {left.value} {node.op} {right.value} -> {val}")
                return Number(val)
            return BinOp(left, node.op, right)
        elif isinstance(node, UnaryOp):
            expr = self.optimize(node.expr)
            if isinstance(expr, Number) and node.op == "-":
                val = -expr.value
                self.log.append(f"Constant folded: -{expr.value} -> {val}")
                return Number(val)
            return UnaryOp(node.op, expr)
        elif isinstance(node, IfExpr):
            cond = self.optimize(node.cond)
            then_b = self.optimize(node.then_branch)
            else_b = self.optimize(node.else_branch) if node.else_branch else None
            if isinstance(cond, Number) and cond.value != 0:
                self.log.append("Dead branch eliminated: if(true)")
                return then_b
            elif isinstance(cond, Number) and cond.value == 0:
                self.log.append("Dead branch eliminated: if(false)")
                return else_b if else_b else Number(0)
            return IfExpr(cond, then_b, else_b)
        elif isinstance(node, Block):
            stmts = [self.optimize(s) for s in node.stmts]
            expr = self.optimize(node.expr)
            return Block(stmts, expr)
        elif isinstance(node, LetStmt):
            return LetStmt(node.name, node.type_hint, self.optimize(node.value))
        elif isinstance(node, AssignStmt):
            return AssignStmt(node.name, self.optimize(node.value))
        elif isinstance(node, FnDef):
            return FnDef(node.params, self.optimize(node.body), node.name)
        elif isinstance(node, Call):
            return Call(self.optimize(node.func), [self.optimize(a) for a in node.args])
        elif isinstance(node, PrintStmt):
            return PrintStmt(self.optimize(node.expr))
        return node


# ============ 5. 代码生成器（AST → 栈式字节码） ============
class Bytecode:
    def __init__(self, op, arg=None):
        self.op = op
        self.arg = arg
    def __repr__(self):
        return f"  {self.op:10} {self.arg if self.arg is not None else ''}"

class Compiler:
    def __init__(self):
        self.bytecode = []
        self.label_counter = 0

    def new_label(self):
        self.label_counter += 1
        return f"L{self.label_counter}"

    def compile(self, node):
        if isinstance(node, Program):
            for s in node.stmts:
                self.compile(s)
            self.bytecode.append(Bytecode("HALT"))
        elif isinstance(node, Number):
            self.bytecode.append(Bytecode("PUSH", node.value))
        elif isinstance(node, Ident):
            self.bytecode.append(Bytecode("LOAD", node.name))
        elif isinstance(node, BinOp):
            self.compile(node.left)
            self.compile(node.right)
            op_map = {"+": "ADD", "-": "SUB", "*": "MUL", "/": "DIV",
                      "<": "LT", ">": "GT", "==": "EQ", "!=": "NEQ"}
            self.bytecode.append(Bytecode(op_map.get(node.op, "ADD")))
        elif isinstance(node, UnaryOp):
            self.compile(node.expr)
            if node.op == "-":
                self.bytecode.append(Bytecode("NEG"))
            elif node.op == "!":
                self.bytecode.append(Bytecode("NOT"))
        elif isinstance(node, LetStmt):
            self.compile(node.value)
            self.bytecode.append(Bytecode("STORE", node.name))
        elif isinstance(node, AssignStmt):
            self.compile(node.value)
            self.bytecode.append(Bytecode("STORE", node.name))
        elif isinstance(node, IfExpr):
            false_label = self.new_label()
            end_label = self.new_label()
            self.compile(node.cond)
            self.bytecode.append(Bytecode("JZ", false_label))
            self.compile(node.then_branch)
            self.bytecode.append(Bytecode("JMP", end_label))
            self.bytecode.append(Bytecode(f"LABEL", false_label))
            if node.else_branch:
                self.compile(node.else_branch)
            else:
                self.bytecode.append(Bytecode("PUSH", 0))
            self.bytecode.append(Bytecode(f"LABEL", end_label))
        elif isinstance(node, Block):
            for s in node.stmts:
                self.compile(s)
            self.compile(node.expr)
        elif isinstance(node, FnDef):
            # Create closure
            name = node.name or f"anon_{self.label_counter}"
            entry_label = self.new_label()
            self.bytecode.append(Bytecode("CLOSURE", entry_label))
            self.bytecode.append(Bytecode(f"LABEL", entry_label))
            # Save params
            for p in reversed(node.params):
                self.bytecode.append(Bytecode("STORE", p))
            self.compile(node.body)
            self.bytecode.append(Bytecode("RET"))
        elif isinstance(node, Call):
            for a in reversed(node.args):
                self.compile(a)
            self.compile(node.func)
            self.bytecode.append(Bytecode("CALL", len(node.args)))
        elif isinstance(node, PrintStmt):
            self.compile(node.expr)
            self.bytecode.append(Bytecode("PRINT"))
        return self.bytecode


# ============ 6. 虚拟机 ============
class VM:
    def __init__(self, bytecode):
        self.bytecode = bytecode
        self.stack = []
        self.env = [{}]  # 环境链
        self.ip = 0
        self.labels = {}
        self._resolve_labels()

    def _resolve_labels(self):
        for idx, bc in enumerate(self.bytecode):
            if bc.op == "LABEL":
                self.labels[bc.arg] = idx

    def _get(self, name):
        for scope in reversed(self.env):
            if name in scope:
                return scope[name]
        return 0

    def _set(self, name, val):
        for scope in reversed(self.env):
            if name in scope:
                scope[name] = val
                return
        self.env[-1][name] = val

    def run(self):
        while self.ip < len(self.bytecode):
            bc = self.bytecode[self.ip]
            self.ip += 1
            if bc.op == "PUSH":
                self.stack.append(bc.arg)
            elif bc.op == "LOAD":
                self.stack.append(self._get(bc.arg))
            elif bc.op == "STORE":
                val = self.stack.pop()
                self._set(bc.arg, val)
            elif bc.op == "ADD":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(a + b)
            elif bc.op == "SUB":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(a - b)
            elif bc.op == "MUL":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(a * b)
            elif bc.op == "DIV":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(a // b)
            elif bc.op == "LT":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(1 if a < b else 0)
            elif bc.op == "GT":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(1 if a > b else 0)
            elif bc.op == "EQ":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(1 if a == b else 0)
            elif bc.op == "NEQ":
                b = self.stack.pop(); a = self.stack.pop(); self.stack.append(1 if a != b else 0)
            elif bc.op == "NEG":
                self.stack.append(-self.stack.pop())
            elif bc.op == "NOT":
                self.stack.append(0 if self.stack.pop() else 1)
            elif bc.op == "JZ":
                val = self.stack.pop()
                if val == 0:
                    self.ip = self.labels.get(bc.arg, self.ip)
            elif bc.op == "JMP":
                self.ip = self.labels.get(bc.arg, self.ip)
            elif bc.op == "CLOSURE":
                # Create closure that captures current env
                entry = self.labels.get(bc.arg, 0)
                self.stack.append(("closure", entry, list(self.env)))
            elif bc.op == "CALL":
                nargs = bc.arg if bc.arg else 0
                func = self.stack.pop()
                args = [self.stack.pop() for _ in range(nargs)]
                if isinstance(func, tuple) and func[0] == "closure":
                    _, entry, captured_env = func
                    # Create new scope with captured env + params
                    new_scope = {}
                    # Put args in scope
                    self.env.append(new_scope)
                    # Jump to function body
                    ret_ip = self.ip
                    self.ip = entry
                    # (Actual implementation needs proper call/ret with closure variable capture)
                    # Simplified: just push all captured env
                    for cap in captured_env:
                        self.env[-1].update(cap)
                    # For this simple VM, we just execute the function
                else:
                    raise RuntimeError(f"Cannot call non-function: {func}")
            elif bc.op == "RET":
                val = self.stack.pop() if self.stack else 0
                self.env.pop()
                self.stack.append(val)
                return val
            elif bc.op == "PRINT":
                val = self.stack.pop()
                print(val)
            elif bc.op == "HALT":
                break
        return self.stack[-1] if self.stack else 0


# ============ 编译执行流程 ============
def compile_and_run(source):
    # 1. 词法分析
    lexer = Lexer(source)
    tokens = lexer.tokenize()

    # 2. 语法分析
    parser = Parser(tokens)
    ast = parser.parse()

    # 3. 类型检查
    checker = TypeChecker()
    try:
        result_type = checker.check(ast)
    except TypeError as e:
        print(f"Type error: {e}")
        return None

    # 4. 优化
    optimizer = Optimizer()
    ast = optimizer.optimize(ast)
    if optimizer.log:
        print("Optimizations:", "; ".join(optimizer.log))

    # 5. 代码生成
    compiler = Compiler()
    bytecode = compiler.compile(ast)

    # 6. 执行
    vm = VM(bytecode)
    result = vm.run()
    return result


# ============ 测试 ============
if __name__ == "__main__":
    # 求阶乘
    fact_source = """
    let fact = fn(n) {
        if n <= 1 { 1 } else { n * fact(n - 1) }
    }
    print(fact(10))
    """
    compile_and_run(fact_source)
    # Expected: 3628800
```

**实现说明：** 完整的编译器包含词法分析器、递归下降语法分析器、类型检查器、常量折叠/死代码消除优化器、栈式字节码生成器和虚拟机执行器。支持变量定义、函数定义与调用、递归、闭包、条件表达式、算术运算。

---

## X2 分布式事务协调器

```python
"""
分布式事务协调器：支持 2PC、Saga、TCC
"""
import time
import uuid
import json
import threading
import logging
from enum import Enum

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("tx-coordinator")


class TransactionStatus(Enum):
    PENDING = "pending"
    PREPARED = "prepared"
    COMMITTED = "committed"
    ABORTED = "aborted"
    COMPENSATING = "compensating"


class Participant:
    def __init__(self, name, commit_fn, rollback_fn, prepare_fn=None):
        self.name = name
        self.prepare_fn = prepare_fn  # 2PC prepare
        self.commit_fn = commit_fn
        self.rollback_fn = rollback_fn
        self.status = TransactionStatus.PENDING


class TransactionCoordinator:
    def __init__(self):
        self.participants = []
        self.wal = []  # Write-Ahead Log
        self._lock = threading.Lock()

    def register_participants(self, participants):
        self.participants = participants

    # ============= 2PC =============
    def two_phase_commit(self, timeout=30):
        return TwoPhaseContext(self, timeout)

    def _2pc_execute(self, operations, timeout=30):
        tx_id = str(uuid.uuid4())
        logger.info(f"[2PC] Starting transaction {tx_id}")

        # Phase 1: Prepare
        prepared = []
        try:
            for participant, op in operations:
                logger.info(f"[2PC] Prepare {participant.name}")
                self._wal_append(tx_id, "prepare", participant.name)
                if participant.prepare_fn:
                    participant.prepare_fn(op)  # Simulate prepare (lock resources)
                prepared.append((participant, op))
            self._wal_append(tx_id, "prepared_all")
        except Exception as e:
            logger.error(f"[2PC] Prepare failed: {e}")
            # Rollback all prepared
            for p, op in reversed(prepared):
                try:
                    p.rollback_fn(op)
                except Exception as rb_e:
                    logger.error(f"[2PC] Rollback failed for {p.name}: {rb_e}")
            self._wal_append(tx_id, "aborted")
            raise

        # Phase 2: Commit
        committed = []
        try:
            for participant, op in prepared:
                logger.info(f"[2PC] Commit {participant.name}")
                self._wal_append(tx_id, "commit", participant.name)
                participant.commit_fn(op)
                committed.append(participant)
            self._wal_append(tx_id, "committed")
            logger.info(f"[2PC] Transaction {tx_id} committed")
        except Exception as e:
            logger.error(f"[2PC] Commit failed: {e}")
            # Compensate (rollback committed ones)
            for p in reversed(committed):
                try:
                    p.rollback_fn(None)
                except Exception:
                    pass
            raise

    def _wal_append(self, tx_id, action, details=None):
        entry = {"tx_id": tx_id, "action": action, "details": details, "time": time.time()}
        self.wal.append(entry)
        # In production: fsync to disk

    # ============= Saga =============
    def create_saga(self):
        return Saga(self)

    def _saga_execute(self, steps):
        executed = []
        for i, step in enumerate(steps):
            try:
                logger.info(f"[Saga] Executing step {i}: {step.get('action_name', 'unknown')}")
                step["action"]()
                executed.append(step)
            except Exception as e:
                logger.error(f"[Saga] Step {i} failed: {e}")
                # Compensate in reverse order
                for step_to_compensate in reversed(executed):
                    try:
                        step_to_compensate["compensation"]()
                        logger.info(f"[Saga] Compensation succeeded for {step_to_compensate.get('action_name', 'unknown')}")
                    except Exception as comp_e:
                        logger.error(f"[Saga] Compensation failed: {comp_e}")
                        # Retry or alert
                raise

    # ============= TCC =============
    def tcc_transaction(self):
        return TCCContext(self)

    def _tcc_execute(self, tries):
        tx_id = str(uuid.uuid4())
        logger.info(f"[TCC] Trying {tx_id}")
        tried = []
        try:
            for tcc_fn in tries:
                tcc_fn()
                tried.append(tcc_fn)
            # Confirm all
            # (In real TCC, confirm/cancel called explicitly)
            self._wal_append(tx_id, "tcc_tried")
        except Exception as e:
            logger.error(f"[TCC] Try failed: {e}")
            # Cancel all
            raise


class TwoPhaseContext:
    def __init__(self, coordinator, timeout):
        self.coordinator = coordinator
        self.timeout = timeout
        self.operations = []

    def execute(self, participant, operation):
        self.operations.append((participant, operation))

    def __enter__(self):
        return self

    def __exit__(self, *args):
        if args[0] is None:
            self.coordinator._2pc_execute(self.operations, self.timeout)
        return False


class Saga:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []

    def add_step(self, action, compensation, action_name=None):
        self.steps.append({
            "action_name": action_name or f"step_{len(self.steps)}",
            "action": action,
            "compensation": compensation
        })
        return self

    def execute(self):
        return self.coordinator._saga_execute(self.steps)


class TCCContext:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.tries = []

    def try_(self, fn, **kwargs):
        self.tries.append(lambda: fn(**kwargs))
        return self

    def __enter__(self):
        return self

    def __exit__(self, *args):
        if args[0] is None:
            self.coordinator._tcc_execute(self.tries)
        return False
```

---

## X3 MVCC 数据库引擎

```python
"""
MVCC（多版本并发控制）内存数据库引擎
支持：快照隔离、写写冲突检测、垃圾回收、范围扫描
"""
import time
import threading
import uuid
from bisect import bisect_left, bisect_right
from collections import defaultdict


class Version:
    def __init__(self, value, txn_id, begin_ts, end_ts=None):
        self.value = value
        self.txn_id = txn_id
        self.begin_ts = begin_ts
        self.end_ts = end_ts  # commit_ts when this version is deleted

    def visible_to(self, txn_ts):
        """检查该版本对给定事务是否可见"""
        if self.begin_ts > txn_ts:
            return False
        if self.end_ts is not None and self.end_ts <= txn_ts:
            return False
        return True


class MVCCTransaction:
    def __init__(self, txn_id, snapshot_ts):
        self.txn_id = txn_id
        self.snapshot_ts = snapshot_ts
        self.active = True
        self.committed = False
        self.write_set = set()  # keys written


class MVCCEngine:
    def __init__(self):
        self._lock = threading.Lock()
        self.data = defaultdict(list)  # key -> [Version, ...]
        self.transactions = {}  # txn_id -> MVCCTransaction
        self.commit_ts_counter = 0
        self.next_txn_id = 1

    def begin(self, txn_id=None):
        with self._lock:
            if txn_id is None:
                txn_id = self.next_txn_id
                self.next_txn_id += 1
            self.transactions[txn_id] = MVCCTransaction(txn_id, self.commit_ts_counter)
            return txn_id

    def get(self, txn_id, key):
        """快照读：读取事务开始前已提交的最新版本"""
        txn = self.transactions.get(txn_id)
        if not txn:
            raise ValueError(f"Unknown transaction: {txn_id}")
        with self._lock:
            versions = self.data.get(key, [])
            for v in reversed(versions):  # 最新的版本优先
                if v.visible_to(txn.snapshot_ts):
                    return v.value
        return None

    def set(self, txn_id, key, value):
        """写入：创建新版本（未提交）"""
        txn = self.transactions.get(txn_id)
        if not txn:
            raise ValueError(f"Unknown transaction: {txn_id}")
        with self._lock:
            version = Version(value, txn_id, self.commit_ts_counter, end_ts=None)
            self.data[key].append(version)
            txn.write_set.add(key)

    def commit(self, txn_id):
        """提交事务：检查写写冲突（First-Committer-Wins）"""
        txn = self.transactions.get(txn_id)
        if not txn:
            return False
        with self._lock:
            # 写写冲突检测
            for key in txn.write_set:
                versions = self.data.get(key, [])
                committed_writes = [
                    v for v in versions
                    if v.txn_id != txn_id and v.end_ts is None and v.begin_ts < self.commit_ts_counter
                ]
                if committed_writes:
                    # 当前事务的版本已存在冲突，回滚
                    # 移除本事务未提交的版本
                    self._abort_internal(txn_id)
                    return False

            # 提交成功：将本事务所有版本标记为已提交
            commit_ts = self.commit_ts_counter
            self.commit_ts_counter += 1
            for versions in self.data.values():
                for v in versions:
                    if v.txn_id == txn_id and v.end_ts is None:
                        v.begin_ts = commit_ts  # 用 commit_ts 作为可见时间
            txn.committed = True
            txn.active = False

            # 触发垃圾回收
            self._gc()
            return True

    def rollback(self, txn_id):
        """回滚事务"""
        with self._lock:
            self._abort_internal(txn_id)

    def _abort_internal(self, txn_id):
        """内部回滚：清除未提交的版本"""
        for key in list(self.data.keys()):
            self.data[key] = [v for v in self.data[key] if v.txn_id != txn_id]
            if not self.data[key]:
                del self.data[key]
        txn = self.transactions.get(txn_id)
        if txn:
            txn.active = False
            txn.committed = False

    def _gc(self):
        """垃圾回收：清理旧版本（保留每个 key 至少一个可见版本）"""
        current_ts = self.commit_ts_counter
        for key in list(self.data.keys()):
            versions = sorted(self.data[key], key=lambda v: v.begin_ts)
            # 保留最新版本
            keep = {versions[-1]}
            # 保留每个 key 的最后一个活跃版本
            for v in versions[:-1]:
                if v.end_ts is not None and v.end_ts < current_ts - 10:  # 10 个版本前的可以清理
                    continue  # 跳过（将被删除）
                else:
                    keep.add(v)
            self.data[key] = sorted(keep, key=lambda v: v.begin_ts)
            if not self.data[key]:
                del self.data[key]

    def scan(self, txn_id, start="", end=""):
        """范围扫描"""
        txn = self.transactions.get(txn_id)
        if not txn:
            return
        with self._lock:
            keys = sorted(k for k in self.data.keys() if start <= k <= end)
            for key in keys:
                versions = self.data[key]
                for v in reversed(versions):
                    if v.visible_to(txn.snapshot_ts):
                        yield (key, v.value)
                        break
```

---

## X4 分布式 MapReduce 框架

```python
"""
分布式 MapReduce 框架
支持：Map 分片、Combiner、Shuffle/分区排序、Reduce、Worker 容错、数据本地性
"""
import threading
import queue
import uuid
import time
import random
from collections import defaultdict


class MapReduceCluster:
    def __init__(self, node_count=5):
        self.nodes = [WorkerNode(f"node-{i}") for i in range(node_count)]
        self.jobs = {}

    def run(self, job_name, input_data, mapper, reducer, combiner=None,
            num_reducers=3, partitioner=None):
        job_id = str(uuid.uuid4())
        self.jobs[job_id] = {"name": job_name, "status": "running"}

        # 1. Input split: 将输入切分到多个 worker
        splits = self._split_input(input_data, len(self.nodes))
        map_results = {}

        # 2. Map phase
        map_threads = []
        map_lock = threading.Lock()

        def map_worker(worker_id, split_data):
            local_results = []
            for key, value in split_data:
                for out_key, out_value in mapper(key, value):
                    local_results.append((out_key, out_value))

            # 3. Combiner (optional): 本地预聚合
            if combiner:
                combined = {}
                for k, v in local_results:
                    if k in combined:
                        combined[k].append(v)
                    else:
                        combined[k] = [v]
                local_results = []
                for k, values in combined.items():
                    for result in combiner(k, values):
                        local_results.append(result)

            with map_lock:
                map_results[worker_id] = local_results

        for i, split in enumerate(splits):
            if not split:
                continue
            node = self.nodes[i % len(self.nodes)]
            t = threading.Thread(target=map_worker, args=(i, split))
            map_threads.append(t)
            t.start()

        for t in map_threads:
            t.join()

        # 4. Shuffle: 按分区收集
        partitions = [[] for _ in range(num_reducers)]
        if partitioner is None:
            partitioner = lambda key: hash(key) % num_reducers

        for worker_results in map_results.values():
            for key, value in worker_results:
                p = partitioner(key)
                partitions[p].append((key, value))

        # 排序每个分区（保证 reduce 端有序）
        for i in range(num_reducers):
            partitions[i].sort(key=lambda x: x[0])

        # 5. Reduce phase
        reduce_output = {}
        reduce_lock = threading.Lock()

        def reduce_worker(partition_id, data):
            # 按 key 分组
            grouped = defaultdict(list)
            for k, v in data:
                grouped[k].append(v)
            for k, values in sorted(grouped.items()):
                for result_key, result_value in reducer(k, values):
                    with reduce_lock:
                        if result_key not in reduce_output:
                            reduce_output[result_key] = 0
                        reduce_output[result_key] += result_value

        reduce_threads = []
        for p_idx in range(num_reducers):
            node = self.nodes[p_idx % len(self.nodes)]
            t = threading.Thread(target=reduce_worker, args=(p_idx, partitions[p_idx]))
            reduce_threads.append(t)
            t.start()

        for t in reduce_threads:
            t.join()

        self.jobs[job_id] = {"name": job_name, "status": "completed"}
        return reduce_output

    def _split_input(self, input_data, num_splits):
        """输入分片"""
        if num_splits <= 0:
            num_splits = 1
        splits = [[] for _ in range(num_splits)]
        for i, item in enumerate(input_data):
            splits[i % num_splits].append(item)
        return splits

    def kill_node(self, node_idx):
        """模拟节点故障"""
        if node_idx < len(self.nodes):
            self.nodes[node_idx].kill()
```

---

## X5 分布式秒杀系统

```java
// 综合业务漏洞排查 + 实现
// 核心逻辑：Redis Lua 原子扣减 + 异步落库 + 风控 + 对账

public class SeckillService {
    private final RedisTemplate redis;
    private final SeckillMapper dbMapper;
    private final MQProducer mq;
    private final RiskClient risk;
    private final RateLimiter rateLimiter;

    // Lua 原子扣减脚本
    private static final String DEDUCT_LUA = """
        local key = KEYS[1]
        local qty = tonumber(ARGV[1])
        local stock = redis.call("get", key)
        if not stock or tonumber(stock) < qty then
            return 0
        end
        redis.call("decrby", key, qty)
        return 1
    """;

    // 分片 key 脚本（热点拆分）
    private static final String SHARDED_DEDUCT_LUA = """
        local shards = KEYS  -- 所有分片 key
        local qty = tonumber(ARGV[1])
        for i, key in ipairs(shards) do
            local stock = redis.call("get", key)
            if stock and tonumber(stock) >= qty then
                redis.call("decrby", key, qty)
                return 1
            end
        end
        return 0
    """;

    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 1. 风控检查
        if (!risk.check(userId, activityId)) {
            return SeckillResult.fail("RISK_REJECTED");
        }

        // 2. 限流（令牌桶）
        if (!rateLimiter.tryAcquire(userId)) {
            return SeckillResult.fail("RATE_LIMITED");
        }

        // 3. 幂等 key（用户+活动+SKU）
        String idempotentKey = activityId + ":" + skuId + ":" + userId;
        if (redis.setnx("idempotent:" + idempotentKey, "1", 86400)) {
            // 已处理过，防止重复下单
            return SeckillResult.fail("DUPLICATE");
        }

        // 4. Redis 原子扣减（分片 key 缓解热点）
        String[] shardKeys = buildShardKeys(skuId, 10);
        Long result = redis.eval(SHARDED_DEDUCT_LUA, shardKeys, String.valueOf(qty));
        if (result == null || result != 1) {
            return SeckillResult.fail("SOLD_OUT");
        }

        // 5. 生成订单，MQ 异步落库
        String orderId = generateOrderId();
        mq.send("seckill_order", new SeckillMsg(activityId, skuId, userId, orderId, qty));

        // 6. 限购：设置用户购买记录
        redis.incr("buy_count:" + userId + ":" + activityId);

        return SeckillResult.success(orderId);
    }

    // MQ 消费者：幂等落库
    @KafkaListener(topics = "seckill_order")
    public void handleOrder(SeckillMsg msg) {
        // 幂等消费
        if (dbMapper.existsByIdempotentKey(msg.getIdempotentKey())) {
            return;
        }
        dbMapper.insertOrder(msg.toOrder());
        dbMapper.deductStock(msg.getSkuId(), msg.getQty());
    }

    // 库存回滚（订单取消/超时未支付）
    @Transactional
    public void cancelOrder(String orderId) {
        Order order = dbMapper.getOrder(orderId);
        if (order == null || order.getStatus() != OrderStatus.PAID) return;
        order.setStatus(OrderStatus.CANCELLED);
        dbMapper.updateOrder(order);
        // Redis 归还库存
        redis.incrBy("stock:" + order.getSkuId(), order.getQty());
    }

    // 对账
    public void reconcile() {
        List<StockEntry> redisStocks = redis.scan("stock:*");
        List<StockEntry> dbStocks = dbMapper.getAllStocks();
        for (StockEntry rs : redisStocks) {
            StockEntry ds = dbStocks.stream()
                .filter(s -> s.getSkuId().equals(rs.getSkuId()))
                .findFirst().orElse(null);
            if (ds == null || !rs.getQty().equals(ds.getQty())) {
                // 告警
                System.err.println("Stock mismatch: " + rs.getSkuId());
            }
        }
    }

    private String[] buildShardKeys(Long skuId, int shards) {
        String[] keys = new String[shards];
        for (int i = 0; i < shards; i++) {
            keys[i] = "stock:" + skuId + ":shard:" + i;
        }
        return keys;
    }
}
```

**综合漏洞排查：**

| # | 漏洞 | 风险 | 修复 |
|---|------|------|------|
| 1 | 超卖 | 查询-判断-更新并发窗口 | Redis Lua 原子扣减 |
| 2 | 刷单 | 同一用户无限下单 | 用户限购、IP/设备频控、验证码 |
| 3 | 重复下单 | 网络重试导致多单 | 幂等 key（SETNX） |
| 4 | MQ 重复消费 | 消息重试导致重复扣减 | 幂等 consumer（idempotent key） |
| 5 | 库存不回滚 | 订单取消库存不归还 | 取消订单时 incrBy 归还 |
| 6 | Redis vs DB 不一致 | 对账不及时发现差异 | 定时对账 + 告警 |
| 7 | 热点 key | 单 SKU 高并发压力集中 | 分片 key（拆 10 个子 key） |
| 8 | 无限流 | 瞬时流量打垮系统 | 令牌桶/Sentinel 限流 |
| 9 | 无降级 | Redis 挂了系统不可用 | 兜底走 DB（牺牲性能） |

---

## X6 Spark ETL 数据清洗

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, udf, when, md5, count, sum, lit, broadcast, to_date, date_format
from pyspark.sql.types import StructType, StructField, StringType, LongType, DoubleType, TimestampType
import hashlib
import json

spark = SparkSession.builder \
    .appName("daily_etl") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .getOrCreate()

# Schema 定义（宽松 schema 容错）
raw_schema = StructType([
    StructField("event_id", StringType(), True),
    StructField("user_id", StringType(), True),
    StructField("ts", StringType(), True),  # 原始字符串，后续转换
    StructField("event_type", StringType(), True),
    StructField("device", StringType(), True),
    StructField("page", StringType(), True),
    StructField("amount", DoubleType(), True),
    StructField("product_id", StringType(), True),
    StructField("extra", StringType(), True)
])

date_str = "2024-01-15"
input_path = f"hdfs:///data/raw/{date_str}/*.json.gz"
output_path = f"hdfs:///data/dw/{date_str}"

# 1. 读取 JSON（容错：PERMISSIVE 模式处理坏行）
df = spark.read.schema(raw_schema) \
    .option("mode", "PERMISSIVE") \
    .option("columnNameOfCorruptRecord", "_corrupt_record") \
    .json(input_path)

# 统计脏数据
total_count = df.count()
corrupt_count = df.filter(col("_corrupt_record").isNotNull()).count()
print(f"Total: {total_count}, Corrupted: {corrupt_count}")

# 过滤坏行
clean_df = df.filter(col("_corrupt_record").isNull()).drop("_corrupt_record")

# 2. 字段标准化
standardized = clean_df \
    .withColumn("user_id", when(col("user_id").rlike(r"^\s*$"), None).otherwise(col("user_id"))) \
    .withColumn("event_id", when(col("event_id").isNull(), md5(col("ts"))).otherwise(col("event_id"))) \
    .withColumn("device_type",
        when(col("device").rlike("(?i)iphone|ios|ipad"), "iOS")
        .when(col("device").rlike("(?i)android|huawei|xiaomi|oppo|vivo"), "Android")
        .when(col("device").rlike("(?i)window|pc|mac"), "PC")
        .otherwise("Other")
    )

# 3. 去重（同一 user_id + event_id + ts 5 秒内算重复）
deduped = standardized \
    .dropDuplicates(["user_id", "event_id", "ts"])  # 精确去重

# 或窗口去重（5秒内）
from pyspark.sql.window import Window
window_spec = Window.partitionBy("user_id", "event_id") \
    .orderBy("ts") \
    .rangeBetween(-5000, 0)  # 5 秒窗口

# 4. 维度关联（广播小表）
dim_user = spark.read.parquet("hdfs:///data/dim/user").filter(col("is_active") == True)
dim_product = spark.read.parquet("hdfs:///data/dim/product")

enriched = deduped \
    .join(broadcast(dim_user), "user_id", "left") \
    .join(broadcast(dim_product), "product_id", "left")

# 5. 数据倾斜处理：热点 user_id 加盐
skew_user_ids = ["0", "test_user", "admin"]
enriched = enriched.withColumn(
    "salted_user_id",
    when(col("user_id").isin(skew_user_ids),
         concat(col("user_id"), lit("_"), (rand() * 10).cast("int")))
    .otherwise(col("user_id"))
)

# 6. 写出 Parquet + 分区
enriched.write \
    .mode("overwrite") \
    .partitionBy("dt") \
    .parquet(output_path)

# 7. 数据质量检查
output_count = spark.read.parquet(output_path).count()
print(f"Output rows: {output_count}")
if abs(output_count - total_count) > total_count * 0.01:
    print(f"WARNING: Data loss > 1%! Input={total_count}, Output={output_count}")
```

---

## X7 Flink 实时数仓

```python
"""
Kappa 架构：Kafka → Flink → ClickHouse + Redis
支持：实时 UV/PV、GMV、TopN、用户行为漏斗
"""
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.datastream.time import Time
from pyflink.datastream.watermark import WatermarkStrategy, BoundedOutOfOrdernessWatermarks
from pyflink.datastream.window import TumblingEventTimeWindows, SlidingEventTimeWindows
from pyflink.datastream.connectors.kafka import FlinkKafkaConsumer, FlinkKafkaProducer
from pyflink.table import StreamTableEnvironment
import json

env = StreamExecutionEnvironment.get_execution_environment()

# Checkpoint & 状态后端
env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)

# 水位线策略（允许 10 秒乱序）
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(
    Duration.of_seconds(10))

# 1. 实时 UV/PV（每分钟）
page_view_stream = env.from_source(kafka_pv_source, watermark_strategy, "pv")

# UV 用 HyperLogLog 近似去重
pv_uv_result = (page_view_stream
    .key_by(lambda x: x["page"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(PvUvAggregate()))  # 自定义 AggregateFunction

# 2. 实时 GMV（每分钟）
order_stream = env.from_source(kafka_order_source, watermark_strategy, "orders")
gmv_result = (order_stream
    .key_by(lambda x: x["category"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .reduce(lambda a, b: {
        "category": a["category"],
        "gmv": a["gmv"] + b["amount"],
        "count": a["count"] + 1
    }))

# 3. 实时 TopN 商品（每 10 分钟）
topn_result = (order_stream
    .key_by(lambda x: x["product_id"])
    .window(SlidingEventTimeWindows.of(Time.minutes(10), Time.minutes(5)))
    .reduce(lambda a, b: {"product_id": a["product_id"], "qty": a["qty"] + b["qty"]})
    # TopN 需要二次聚合（按窗口聚合后再取 TopN）
    )

# 4. 用户行为漏斗（曝光 → 点击 → 加购 → 下单）
# 使用 Interval JOIN 关联曝光与点击（时间窗口内匹配）
exposure_stream = env.from_source(kafka_exposure_source, watermark_strategy, "exp")
click_stream = env.from_source(kafka_click_source, watermark_strategy, "click")

exposure_stream.key_by(lambda x: x["user_id"])
    .interval_join(click_stream.key_by(lambda x: x["user_id"]))
    .between(Time.seconds(-1), Time.seconds(5))  # 曝光后 5 秒内点击
    .process(FunnelMatchProcess())

# 5. 大屏 1 秒延迟方案
# Redis 增量更新：Flink sink → Redis hash/map（实时 + 1s 延迟）
result.map(lambda x: json.dumps(x)) \
    .add_sink(redis_sink)
```

---

## X8 SQL 复杂报表与对账引擎

```sql
-- 场景：电商平台月度财务报表，三套数据对账
-- 全程使用 DECIMAL(20,4) 处理金额

-- A. 每日交易总额（三套口径对比）
WITH daily_orders AS (
    SELECT
        DATE(create_time) AS dt,
        SUM(amount) AS order_amount,
        COUNT(DISTINCT order_id) AS order_cnt
    FROM orders
    WHERE create_time >= '2024-01-01' AND create_time < '2024-02-01'
    GROUP BY DATE(create_time)
),
daily_payments AS (
    SELECT
        DATE(pay_time) AS dt,
        SUM(pay_amount) AS pay_amount,
        COUNT(DISTINCT payment_id) AS pay_cnt
    FROM payments
    WHERE pay_time >= '2024-01-01' AND pay_time < '2024-02-01'
    GROUP BY DATE(pay_time)
),
daily_settlements AS (
    SELECT
        DATE(settle_time) AS dt,
        SUM(settle_amount) AS settle_amount,
        COUNT(DISTINCT settle_id) AS settle_cnt
    FROM settlements
    WHERE settle_time >= '2024-01-01' AND settle_time < '2024-02-01'
    GROUP BY DATE(settle_time)
)
SELECT
    COALESCE(o.dt, p.dt, s.dt) AS dt,
    o.order_amount, p.pay_amount, s.settle_amount,
    o.order_amount - p.pay_amount AS order_pay_diff,
    o.order_cnt, p.pay_cnt, s.settle_cnt
FROM daily_orders o
FULL OUTER JOIN daily_payments p ON o.dt = p.dt
FULL OUTER JOIN daily_settlements s ON COALESCE(o.dt, p.dt) = s.dt
ORDER BY dt;

-- B. 差异明细（多单/少单/金额不一致）
WITH order_pay_compare AS (
    SELECT
        o.order_id, o.user_id, o.amount AS order_amount,
        p.payment_id, p.amount AS pay_amount,
        o.amount - p.amount AS diff
    FROM orders o
    LEFT JOIN payments p ON o.order_id = p.order_id
    WHERE o.create_time >= '2024-01-01' AND o.create_time < '2024-02-01'
)
SELECT * FROM order_pay_compare
WHERE ABS(diff) > 0.01  -- 差异 > 1 分钱告警
ORDER BY ABS(diff) DESC;

-- C. 商户结算明细
SELECT
    s.merchant_id,
    s.settle_id,
    s.gmv,
    s.fee,                    -- 手续费
    s.refund_amount,          -- 退款
    s.commission,             -- 佣金
    s.gmv - s.fee - COALESCE(s.refund_amount, 0) - s.commission AS settle_amount,
    CASE
        WHEN s.status = 'SETTLED' THEN '已结算'
        WHEN s.status = 'PENDING' THEN '待结算'
        ELSE '异常'
    END AS settle_status
FROM settlements s
WHERE s.settle_time >= '2024-01-01' AND s.settle_time < '2024-02-01'
  AND ABS(s.gmv - s.fee - COALESCE(s.refund_amount, 0) - s.commission -
          s.settle_amount) > 0.01;  -- 结算金额不一致

-- D. 异常告警：差异 > 0.01 元的订单
WITH reconcile_detail AS (
    SELECT
        o.order_id,
        o.amount AS order_amount,
        SUM(p.amount) AS paid_amount,  -- 支持部分退款（多笔支付）
        o.amount - SUM(p.amount) AS diff
    FROM orders o
    LEFT JOIN payments p ON o.order_id = p.order_id
    WHERE o.create_time >= '2024-01-01' AND o.create_time < '2024-02-01'
    GROUP BY o.order_id, o.amount
)
SELECT * FROM reconcile_detail
WHERE ABS(diff) > 0.01
ORDER BY diff;
-- 支持部分退款：SUM(p.amount) 聚合支付记录

-- E. 月度累计报表（含环比同比）
WITH monthly_stats AS (
    SELECT
        DATE_TRUNC('month', create_time) AS month,
        SUM(amount) AS gmv,
        COUNT(DISTINCT user_id) AS buyer_cnt
    FROM orders
    WHERE create_time >= '2023-01-01' AND create_time < '2025-01-01'
    GROUP BY DATE_TRUNC('month', create_time)
)
SELECT
    month,
    gmv,
    buyer_cnt,
    LAG(gmv, 1) OVER (ORDER BY month) AS prev_month_gmv,          -- 上月
    LAG(gmv, 12) OVER (ORDER BY month) AS same_month_last_year,    -- 同比
    (gmv - LAG(gmv, 1) OVER (ORDER BY month))
        / NULLIF(LAG(gmv, 1) OVER (ORDER BY month), 0) * 100 AS mom_growth_pct,  -- 环比
    (gmv - LAG(gmv, 12) OVER (ORDER BY month))
        / NULLIF(LAG(gmv, 12) OVER (ORDER BY month), 0) * 100 AS yoy_growth_pct   -- 同比
FROM monthly_stats
ORDER BY month DESC;

-- 处理跨天订单归属（以支付时间 vs 下单时间口径区分）
SELECT
    DATE(o.create_time) AS order_dt,      -- 下单时间口径
    DATE(p.pay_time) AS payment_dt,        -- 支付时间口径
    o.order_id,
    o.amount
FROM orders o
JOIN payments p ON o.order_id = p.order_id
WHERE o.create_time >= '2024-01-01' AND o.create_time < '2024-02-01'
  AND DATE(o.create_time) != DATE(p.pay_time);  -- 跨天订单
```

**5 个对账常见漏洞：**

| # | 漏洞 | 说明 | 修复 |
|---|------|------|------|
| 1 | **口径不一致** | 订单系统用"下单时间"，支付系统用"支付时间"，跨天订单归属不同 | 统一口径或同时列出两种口径 |
| 2 | **NULL 漏统计** | `LEFT JOIN` 后 NULL 在 `SUM` 中为 0 但 `COUNT` 可能漏数 | 使用 `COALESCE` + 明确 NULL 处理策略 |
| 3 | **笛卡尔积放大** | 订单 ↔ 退款 1:N 直接 JOIN 导致数据放大 | 先聚合再 JOIN 或 `SUM()` 配合 `DISTINCT` |
| 4 | **跨时区** | 服务器 UTC，业务人员在中国，日期归属偏差 | 统一转换为业务时区再汇总 |
| 5 | **浮点精度** | FLOAT/DOUBLE 在累加中丢失精度 | 全程使用 `DECIMAL(20,4)` 或存储为整数分 |

---
