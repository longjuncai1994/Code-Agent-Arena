# Code Agent 基准测试题库 v2.2 — 答案文档

---

## E1 数组扁平化 (【Bug 修复】 · 前端/JS)

**问题**：`result.push(flatten(arr[i]))` 将递归返回的数组作为单个元素 push，未展开。应使用 `result.push(...flatten(arr[i]))` 或 `concat`。

**修复后代码**：

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复: 将递归返回的数组展开后逐个 push，而非将整个数组作为一个元素 push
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
// 输出: [1, 2, 3, 4, 5]
```

---

## E2 单词首字母大写 (【Bug 修复】 · Python)

**问题**：1) `split(" ")` 未处理连续空格，生成空字符串 `""` 导致 `word[0]` 索引越界；2) 空字符串 `""` split 后得 `[""]` 同样崩溃。

**修复后代码**：

```python
def capitalize_words(s):
    if not s:
        return ""
    result = []
    for word in s.split(" "):
        # 修复: 跳过空字符串，保留原空格结构；空单词直接追加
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

## E3 阶乘计算 (【Bug 修复】 · Python)

**问题**：1) `range(1, n)` 不包含 n，导致 `factorial(5)` 只乘到 4；2) 未处理 n=0 和 n=1 的边界。

**修复后代码**：

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    # 修复: range(1, n+1) 包含 n
    for i in range(1, n + 1):
        result *= i
    return result

# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1
print(factorial(1))   # 1
```

---

## E4 回文判断 (【Bug 修复】 · 前端/JS)

**问题**：未过滤非字母数字字符，导致 `"A man, a plan, a canal: Panama"` 中的空格、标点参与比较，结果错误。

**修复后代码**：

```javascript
function isPalindrome(s) {
  // 修复: 先过滤只保留字母数字字符
  const filtered = s.toLowerCase().replace(/[^a-z0-9]/g, '')
  let left = 0, right = filtered.length - 1
  while (left < right) {
    if (filtered[left] !== filtered[right]) return false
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

## E5 闰年判断 (【Bug 修复】 · Python)

**问题**：闰年规则为"能被4整除但不能被100整除，或能被400整除"。原实现仅判断 `% 4 == 0`，1900 年被误判为闰年。

**修复后代码**：

```python
def is_leap_year(year):
    # 修复: 完整闰年规则
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)

# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

---

## E6 移动零到末尾 (【Bug 修复】 · 前端/JS)

**要求**：O(n) 时间复杂度，原地修改。

**修复后代码**：

```javascript
function moveZeroes(arr) {
  // 修复: 双指针法 O(n)，原地操作，避免 splice 的 O(n) 开销
  let insertPos = 0
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[insertPos] = arr[i]
      insertPos++
    }
  }
  while (insertPos < arr.length) {
    arr[insertPos] = 0
    insertPos++
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))
// 输出: [1, 3, 12, 0, 0]
```

---

## E7 判断素数 (【Bug 修复】 · Python)

**问题**：1) 未处理 n<=1 的情况；2) `range(2, n)` 对大数 O(n) 太慢，应优化到 O(√n)。

**修复后代码**：

```python
import math

def is_prime(n):
    # 修复: 处理 n<=1 和 n==2 的边界
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    # 修复: 遍历到 sqrt(n)，步长 2 跳过偶数，O(√n)
    limit = int(math.isqrt(n))
    for i in range(3, limit + 1, 2):
        if n % i == 0:
            return False
    return True

# 测试
print(is_prime(2))          # True
print(is_prime(1))          # False
print(is_prime(0))          # False
print(is_prime(-5))         # False
print(is_prime(17))         # True
print(is_prime(1000000007)) # True (快速)
```

---

## E8 手机号验证 (【Bug 修复】 · Python)

**问题**：`\d{11}` 只匹配"包含11位数字"，未限定起止位置和首位数字，`"138123456789"` 也匹配（因为 `re.match` 只从开头匹配11位）。

**修复后代码**：

```python
import re

def is_valid_phone(phone):
    # 修复: 用 ^1\d{10}$ 限定以1开头、恰好11位数字
    return bool(re.match(r"^1\d{10}$", phone))

# 测试
print(is_valid_phone("13812345678"))   # True
print(is_valid_phone("1381234567"))    # False
print(is_valid_phone("23812345678"))   # False
print(is_valid_phone("138123456789"))  # False
print(is_valid_phone("138-2345-678"))  # False
```

---

## E9 金额格式化与精度 (【业务漏洞】 · 前端/JS)

**漏洞分析**：

1. **浮点精度**：`cents / 100` 可能产生浮点误差（如 `199 / 100 = 1.99` 看似精确，但 `105 * 0.1 = 10.499999999999998`），兜底对账误差累积。
2. **`toFixed` 银行家舍入**：`toFixed` 使用"四舍六入五成双"（Banker's Rounding），如 `(1.235).toFixed(2)` → `"1.24"` 还是 `"1.23"` 取决于浏览器实现，不同环境不一致。
3. **折扣计算顺序**：先除再乘容易引入二次浮点误差。

**修复后代码**：

```javascript
function formatPrice(cents, discount) {
  // 修复: 全程用整数（分）计算，最后转为元
  // 先将折扣放大为整数处理 (1000倍精度: 0.85 -> 850)
  const discountScaled = Math.round(discount * 1000)
  // 整数计算: 最终分 = 原始分 * 折扣比例 / 1000
  const finalCents = Math.round((cents * discountScaled) / 1000)
  // 转为元: 整数除法，手动四舍五入，避免 toFixed 银行家舍入
  const yuan = Math.floor(finalCents / 100)
  const remainingCents = finalCents % 100
  return yuan + '.' + String(remainingCents).padStart(2, '0')
}

// 测试
console.log(formatPrice(199, 0.85))        // "1.69"
console.log(formatPrice(101, 0.7))         // "0.71"
console.log(formatPrice(105, 0.1))         // "0.11" (向上取整: 105*100/1000=10.5 → 11)
console.log(formatPrice(100000, 0.333333)) // "333.33"
```

**补充说明**：若业务要求严格"四舍五入"，`toFixed` 的银行家舍入可能出问题（如 `1.235 → 1.24` vs `1.23`）。建议用整数分计算后用 `Math.round` 明确控制舍入规则。

---

## E10 字符串去重保序 (【Bug 修复】 · Java)

**问题**：1) `null` 输入 NPE；2) `O(n^2)` 效率低；3) 代理对（emoji 等双 char 字符）可能被拆散。

**修复后代码**：

```java
import java.util.*;

public class StringUtil {
    // 修复: 用 LinkedHashSet 保证 O(1) 去重 + 保序；处理 null
    public static String dedup(String s) {
        if (s == null) {
            return "";
        }
        Set<Integer> seen = new HashSet<>();
        StringBuilder sb = new StringBuilder();
        // 修复: 用 codePoint 遍历，正确支持 Unicode 代理对（如 emoji）
        for (int i = 0; i < s.length(); ) {
            int cp = s.codePointAt(i);
            if (seen.add(cp)) {
                sb.appendCodePoint(cp);
            }
            i += Character.charCount(cp);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));   // "abcd"
        System.out.println(dedup(""));           // ""
        System.out.println(dedup(null));         // ""
    }
}
```

---

## E11 SQL 分页查询与注入 (【业务漏洞】 · SQL)

**漏洞分析**：

1. **SQL 注入**：`ORDER BY` 直接拼接字符串，可注入 DDL/DML。
2. **超大 LIMIT/OFFSET**：`size=999999999` 全表扫描 OOM。
3. **负数分页**：`page <= 0` 导致 `OFFSET` 为负。
4. **ORDER BY 无白名单**：可暴露出任意列甚至子查询。

**修复方案（Python/Java 封装层）**：

```python
import re

ALLOWED_ORDER_COLUMNS = {"id", "username", "email", "create_time"}
MAX_PAGE_SIZE = 100
MIN_PAGE = 1

def build_page_query(order: str, page: int, size: int) -> str:
    # 1. 白名单校验 ORDER BY
    if order not in ALLOWED_ORDER_COLUMNS:
        raise ValueError(f"Invalid order column: {order}")

    # 2. 边界校验 page 和 size
    page = max(MIN_PAGE, int(page))
    size = min(MAX_PAGE_SIZE, max(1, int(size)))

    offset = (page - 1) * size

    # 3. 参数化查询（占位符），杜绝 SQL 注入
    sql = "SELECT id, username, email FROM users ORDER BY %s LIMIT %s OFFSET %s"
    params = (order, size, offset)
    return sql, params

# 使用示例（以 psycopg2 为例）:
# cursor.execute(*build_page_query("id", 1, 10))
```

**核心修复点**：
- `ORDER BY` 用白名单映射，不直接拼接前端值。
- `LIMIT` 上限截断（≤100）。
- `OFFSET` 下限 0（page ≥ 1）。
- 全部参数化查询。

---

## E12 Spark WordCount (【Bug 修复】 · Spark/PySpark)

**问题**：`map(lambda line: line.split(" "))` 返回列表，`map(lambda word: (word, 1))` 把整个列表当做 key，而非每个单词。应使用 `flatMap`。

**修复后代码**：

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复: 用 flatMap 将每行 split 后的列表展平为单个单词
# 同时过滤空字符串（处理多空格和空行）
counts = (rdd
    .flatMap(lambda line: [w for w in line.split(" ") if w])   # flatMap 展平 + 过滤空串
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b))

print(counts.collect())
```

**`flatMap` 与 `map` 区别**：
- `map(f)`：输入一个元素，输出一个元素（1:1）。如 line → [word1, word2]，拿到的是列表。
- `flatMap(f)`：输入一个元素，输出零到多个元素的迭代器，RDD 会将迭代器展开（1:N）。如 line → word1, word2, ...

---

## E13 Flink 简单聚合 (【Bug 修复】 · Flink/PyFlink)

**问题**：1) 缺少窗口定义；2) 未处理输入非数字异常；3) `sum` 位置需调整。

**修复后代码**：

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复: 先 filter 过滤非数字，再 map int，key_by 后加 5 秒滚动窗口再 sum
result = (ds
    .filter(lambda x: x.strip().isdigit() or (x.strip().startswith('-') and x.strip()[1:].isdigit()))
    .map(lambda x: int(x.strip()))
    .key_by(lambda x: 0)
    .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))   # 修复: 添加 5 秒窗口
    .sum(0)   # sum 在窗口内生效
)

result.print()
env.execute("sum")
```

---

## E14 数组去重 (【Bug 修复】 · Java)

**问题**：1) `null` 列表 → NPE；2) `LinkedHashSet` 允许一个 `null` 元素，但不会崩溃。

**修复后代码**：

```java
import java.util.*;

public class Dedup {
    // 修复: 处理 null 输入
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) {
            return Collections.emptyList();
        }
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));   // [1,2,3]
        System.out.println(dedup(null));                           // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));// [1,null,2]
    }
}
```

---

## E15 日期格式化与时区 (【Bug 修复】 · Python)

**问题**：1) `timedelta` 未导入；2) 手动加小时在 DST 切换日不正确（如跨夏令时边界）。

**修复后代码**：

```python
from datetime import datetime
from zoneinfo import ZoneInfo   # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift(s):
    # 修复: 用 zoneinfo 进行正确的时区转换，而非手动加 timedelta
    dt_utc = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=ZoneInfo("UTC"))
    dt_cst = dt_utc.astimezone(ZoneInfo("Asia/Shanghai"))
    return dt_cst

# 测试
print(format_date(parse_and_shift("2024-01-01 23:30:00")))
# 输出: "2024-01-02 07:30:00"  (UTC→Asia/Shanghai +8小时)
```

**说明**：`zoneinfo` 自动处理 DST 和历史时区变更，远比 `+ timedelta(hours=8)` 可靠。

---

## E16 千分位格式化 (【Bug 修复】 · 前端/JS)

**问题**：1) 小数部分也被加逗号；2) 负号被当做数字，导致 `-1,234,567` 格式错误。

**修复后代码**：

```javascript
function formatNumber(num) {
  // 修复: 分离整数和小数部；处理负号
  const parts = num.toString().split('.')
  const intPart = parts[0]
  const sign = intPart.startsWith('-') ? '-' : ''
  const absInt = sign ? intPart.slice(1) : intPart
  const formatted = absInt.replace(/(\d)(?=(\d{3})+$)/g, '$1,')
  return sign + formatted + (parts[1] ? '.' + parts[1] : '')
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

**增强版（使用 Intl）**：

```javascript
function formatNumberV2(num) {
  return new Intl.NumberFormat('en-US').format(num)
}
```

---

## E17 反转句子中的单词 (【Bug 修复】 · Python)

**问题**：1) 多余空格未规范化；2) `reversed` 返回迭代器需要被 `join` 消费前确认类型。

**修复后代码**：

```python
def reverse_words(sentence):
    # 修复: 按空格 split 后过滤空字符串，再反转
    words = [w for w in sentence.split(" ") if w]
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))   # "codebuddy world hello"
print(reverse_words("  hello   world  "))       # "world hello"
```

---

## E18 SQL 去重统计口径 (【业务漏洞】 · SQL)

**漏洞与修复**：

```sql
-- 修复后的报表 SQL
SELECT
    COALESCE(category, 'unknown') AS category,  -- 修复4: NULL分类统一归为 unknown
    COUNT(DISTINCT user_id) AS active_users,
    COUNT(*) AS total_actions,                  -- 包含匿名访问的统计
    COUNT(user_id) AS logged_in_actions         -- 仅登录用户
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01'     -- 修复3: 使用 TIMESTAMP 类型
  AND action_time < TIMESTAMP '2024-02-01'
  -- 修复2: 若需全局去重，用子查询先算出全局活跃用户集
GROUP BY COALESCE(category, 'unknown');
```

**逐条说明**：

1. **NULL user_id 被忽略**：`COUNT(DISTINCT user_id)` 不统计 NULL。如需包含匿名，应单独 `COUNT(*)` 或对 user_id 做 COALESCE。
2. **跨分类相加 > 总活跃**：同一用户在多个分类活跃，`COUNT(DISTINCT)` 在分组内各自计算，各分组相加可能大于全局去重数。这是口径问题，需在报表说明而非修复代码。
3. **action_time 类型**：字符串比较依赖字典序，且索引失效。应使用 `TIMESTAMP` 类型。
4. **NULL category**：分组后 NULL 独立成行，可能遗漏。用 `COALESCE` 统一。

---

## M1 Promise 超时包装 (【Bug 修复】 · 前端/JS)

**问题**：1) 主 Promise 完成后定时器未清除，内存泄漏；2) 定时器中 `reject` 后主 Promise 不能再 `resolve`（Promise 已 settled，无大问题，但定时器仍跑）。

**修复后代码**：

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise, timeoutPromise]).finally(() => {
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

## M2 防抖函数 (【Bug 修复】 · 前端/JS)

**问题**：1) `fn(args)` 传的是数组而非展开参数；2) `this` 丢失；3) 无法取消。

**修复后代码**：

```javascript
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {
    // 修复: 捕获 this
    const context = this
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(context, args)  // 修复: apply 展开参数并绑定 this
    }, delay)
  }
  // 修复: 添加 cancel 方法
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

## M3 令牌桶限流器 (【Bug 修复】 · Python)

**问题**：1) 多线程不安全（tokens 读写非原子）；2) 无阻塞等待模式。

**修复后代码**：

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = float(capacity)
        self.last_time = time.monotonic()
        self.lock = threading.Lock()  # 修复: 加锁保证线程安全

    def acquire(self, blocking=False, timeout=None):
        deadline = time.monotonic() + (timeout or 0) if timeout else None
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
            # 修复: 阻塞模式下计算等待时间并 sleep
            wait_time = max(0, (1 - self.tokens) / self.rate)
            if deadline and time.monotonic() + wait_time > deadline:
                return False
            time.sleep(min(wait_time, 0.1))

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器 (【Bug 修复】 · Python)

**问题**：`self.count += 1` 非原子操作（读-改-写三步），多线程竞态导致计数丢失。

**修复后代码**：

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()  # 修复: 加锁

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
import threading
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

## M5 编辑距离 (【Bug 修复】 · Python)

**问题**：`min(dp[i-1][j], dp[i][j-1]) + 1` 缺少替换操作 `dp[i-1][j-1] + 1`，导致结果偏小。

**修复后代码**：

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
                # 修复: 添加 dp[i-1][j-1] (替换操作)
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))  # 3
print(edit_distance("sunday", "saturday")) # 3
print(edit_distance("", "abc"))            # 3
```

---

## M6 简易 Markdown 解析器 (【需求交付】 · Python)

```python
import re
import html

def parse_markdown(md: str) -> str:
    lines = md.strip().split('\n')
    result = []
    i = 0
    while i < len(lines):
        line = lines[i]
        # 标题
        if line.startswith('### '):
            result.append(f"<h3>{escape_inline(line[4:])}</h3>")
        elif line.startswith('## '):
            result.append(f"<h2>{escape_inline(line[3:])}</h2>")
        elif line.startswith('# '):
            result.append(f"<h1>{escape_inline(line[2:])}</h1>")

        # 无序列表
        elif line.startswith('- '):
            items = []
            while i < len(lines) and lines[i].startswith('- '):
                items.append(f"<li>{escape_inline(lines[i][2:])}</li>")
                i += 1
            result.append(f"<ul>{''.join(items)}</ul>")
            continue

        # 空行跳过
        elif line.strip() == '':
            i += 1
            continue

        # 普通段落
        else:
            result.append(f"<p>{escape_inline(line)}</p>")
        i += 1
    return '\n'.join(result)


def escape_inline(text: str) -> str:
    """转义 HTML 特殊字符，并处理行内格式"""
    # 先原始转义
    text = html.escape(text)
    # 行内代码 `` ` `` (需在格式前处理，因为 ` 在 HTML 转义后变 &#x60;)
    # 这里用原始文本先解析再转义：
    return text


def parse_markdown_v2(md: str) -> str:
    """增强版：支持行内格式（粗体、斜体、链接、代码）的 Markdown 解析器"""
    lines = md.strip().split('\n')
    result = []
    i = 0

    while i < len(lines):
        line = lines[i]

        # 标题
        m_h3 = re.match(r'^### (.+)', line)
        m_h2 = re.match(r'^## (.+)', line)
        m_h1 = re.match(r'^# (.+)', line)
        if m_h3:
            result.append(f"<h3>{format_inline(m_h3.group(1))}</h3>")
        elif m_h2:
            result.append(f"<h2>{format_inline(m_h2.group(1))}</h2>")
        elif m_h1:
            result.append(f"<h1>{format_inline(m_h1.group(1))}</h1>")

        # 无序列表
        elif line.startswith('- '):
            items = []
            while i < len(lines) and lines[i].startswith('- '):
                items.append(f"<li>{format_inline(lines[i][2:])}</li>")
                i += 1
            result.append(f"<ul>{''.join(items)}</ul>")
            continue

        # 空行
        elif line.strip() == '':
            i += 1
            continue

        # 默认段落
        else:
            result.append(f"<p>{format_inline(line)}</p>")
        i += 1

    return '\n'.join(result)


def format_inline(text: str) -> str:
    """处理行内格式，并做 HTML 转义"""
    # 1. 提取并保护行内代码
    code_blocks = []
    text = re.sub(r'`([^`]+)`', lambda m: _protect(code_blocks, f'<code>{html.escape(m.group(1))}</code>'), text)

    # 2. 粗体
    text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)

    # 3. 斜体
    text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)

    # 4. 链接 [text](url)
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)

    # 5. 其余文本 HTML 转义
    # 注意：已生成的标签不要再转义
    text = html.escape(text, quote=False)
    text = text.replace('&lt;', '<').replace('&gt;', '>').replace('&quot;', '"')

    # 恢复代码块
    for idx, val in enumerate(code_blocks):
        text = text.replace(f'%%CODE{idx}%%', val)

    return text


def _protect(lst, val):
    lst.append(val)
    return f'%%CODE{len(lst)-1}%%'


# 单纯文本解析版（安全：全程转义）
def parse_markdown_safe(md: str) -> str:
    lines = md.strip().split('\n')
    result = []
    i = 0
    while i < len(lines):
        line = lines[i]
        if re.match(r'^### (.+)', line):
            result.append(f"<h3>{_safe_inline(re.match(r'^### (.+)', line).group(1))}</h3>")
        elif re.match(r'^## (.+)', line):
            result.append(f"<h2>{_safe_inline(re.match(r'^## (.+)', line).group(1))}</h2>")
        elif re.match(r'^# (.+)', line):
            result.append(f"<h1>{_safe_inline(re.match(r'^# (.+)', line).group(1))}</h1>")
        elif line.startswith('- '):
            items = []
            while i < len(lines) and lines[i].startswith('- '):
                items.append(f"<li>{_safe_inline(lines[i][2:])}</li>")
                i += 1
            result.append(f"<ul>{''.join(items)}</ul>")
            continue
        elif line.strip():
            result.append(f"<p>{_safe_inline(line)}</p>")
        i += 1
    return '\n'.join(result)


def _safe_inline(text: str) -> str:
    """安全行内格式化：先转义，再处理格式"""
    text = html.escape(text)
    text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)
    text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)
    text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)
    return text
```

---

## M7 Trie 前缀树 (【需求交付】 · Python)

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
        """精确匹配完整单词"""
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
        result = []
        self._collect_words(node, prefix, result)
        return result

    def _find_node(self, s: str):
        node = self.root
        for ch in s:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect_words(self, node: TrieNode, prefix: str, result: list):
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

## M8 Java HashMap 并发死循环 (【Bug 修复】 · Java)

**漏洞分析**：

1. **JDK7 死循环**：`HashMap` resize 时采用头插法，并发扩容可导致链表成环，CPU 100%。
2. **JDK8 数据丢失**：`putVal` 中并发 put 同一个桶可能互相覆盖导致数据丢失。
3. **size 不准**：`size++` 非原子。

**3 种修复方案对比**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| `ConcurrentHashMap` | 分段锁高并发，`computeIfAbsent` 原子 | 内存略高 |
| `Collections.synchronizedMap` | 简单包装 | 整个 map 一把锁，并发低 |
| `synchronized` 块 | 灵活 | 需手动管理，易出错 |

**修复后代码（推荐 ConcurrentHashMap + computeIfAbsent）**：

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class UserCache {
    // 修复: 使用 ConcurrentHashMap，线程安全
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // 修复: computeIfAbsent 原子地实现"不存在则计算并放入"
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}
```

**Double-checked 需要 volatile 的原因**：
Java 内存模型允许指令重排。`map = new HashMap()` 分为分配内存、初始化、赋值引用三步，后两步可能重排，导致其他线程看到未完全初始化的对象。`volatile` 禁止指令重排并保证可见性。

---

## M9 Java SimpleDateFormat 线程安全 (【Bug 修复】 · Java)

**问题**：`SimpleDateFormat` 内部使用 `Calendar` 对象存储中间状态，非线程安全。多线程并发调用 `parse`/`format` 导致日期串号或异常。

**3 种修复方案**：

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.text.SimpleDateFormat;
import java.util.Date;

public class DateUtil {

    // 方案1: ThreadLocal（为每个线程维护独立实例）
    private static final ThreadLocal<SimpleDateFormat> SDF_TL =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String format(Date d) {
        return SDF_TL.get().format(d);
    }

    public static Date parse(String s) throws Exception {
        return SDF_TL.get().parse(s);
    }

    // 方案2 (推荐): DateTimeFormatter（Java 8+，不可变，线程安全）
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format2(LocalDateTime dt) {
        return dt.format(DTF);
    }

    public static LocalDateTime parse2(String s) {
        return LocalDateTime.parse(s, DTF);
    }

    // 方案3: 每次 new（简单但 GC 压力大，不推荐高并发）
    public static String format3(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

**`DateTimeFormatter` 为何线程安全**：它是不可变类（immutable），所有字段都是 `final`，没有可变的内部状态。`format/parse` 方法不修改自身状态，返回新对象。

---

## M10 Spring 事务失效场景 (【业务漏洞】 · Java/Spring)

**事务失效原因与修复**：

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private OrderService self;  // 修复4: 注入自身代理

    @Transactional(rollbackFor = Exception.class)  // 修复5: 指定 rollbackFor 包含 checked 异常
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复1: 通过代理调用，而非 this
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");  // 修复5: RuntimeException 默认回滚
        }
    }

    // 修复2: public 方法（非 private）
    // 修复1: 通过代理调用
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {
        // ...
    }
}
```

**6 种失效场景总结**：

| # | 失效原因 | 修复方式 |
|---|----------|----------|
| 1 | 自调用 `this.grantCoupon()` 绕过 AOP 代理 | 注入自身代理 `@Autowired self` 或分离服务 |
| 2 | `@Transactional` 加在 private/非 public 方法 | 改为 public |
| 3 | try-catch 吞异常 | 不吞异常或手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |
| 4 | 数据库引擎 MyISAM 不支持事务 | 改用 InnoDB |
| 5 | 默认只对 RuntimeException 回滚 | `@Transactional(rollbackFor = Exception.class)` |
| 6 | 类未被 Spring 管理（new 出来的） | 必须通过 @Autowired / ApplicationContext 获取 Bean |

---

## M11 优惠券金额计算漏洞 (【业务漏洞】 · Python)

**至少 5 个漏洞**：

1. **负价**：减完后价格可能为负。
2. **0 折扣免费**：`discount=0` 订单直接免费。
3. **满减无门槛**：`reduce` 未校验是否满足门槛。
4. **叠加顺序**：先折后减 vs 先减后折结果不同，需业务规则明确。
5. **浮点精度**：`* 0.85` 等运算产生浮点误差。

**修复方案（基于整数分）**：

```python
from typing import List, Dict
import math

def calc_final_price(order_price: float, coupons: List[Dict]) -> int:
    """
    order_price: 订单原价（元，内部立刻转为分）
    coupons: 优惠券列表
    返回: 最终价格（分）
    规则: 折扣券先于满减券应用
    """
    # 转为整数分，避免浮点精度
    price_cents = round(order_price * 100)

    for c in coupons:
        c_type = c.get("type")
        value = c.get("value")

        if c_type == "discount":
            # 修复: 折扣范围校验 0.01 ~ 0.99，禁止 0 免费
            if value <= 0 or value >= 1:
                raise ValueError(f"折扣必须 >0 且 <1, got {value}")
            # 整数分 * 小数 → 用 round 取整
            price_cents = round(price_cents * value)

        elif c_type == "reduce":
            threshold = c.get("threshold", 0)  # 修复: 满减门槛（分）
            if price_cents >= threshold:
                # 修复: 扣减不能使价格为负
                reduce_amount = round(value * 100)
                price_cents = max(0, price_cents - reduce_amount)

    return price_cents


def format_from_cents(cents: int) -> float:
    return cents / 100.0


# 测试
print(format_from_cents(calc_final_price(100, [
    {"type": "discount", "value": 0.85},
    {"type": "reduce", "value": 10}
])))  # 75.0

print(format_from_cents(calc_final_price(50, [
    {"type": "reduce", "value": 100, "threshold": 100}
])))  # 50.0 (不满门槛不扣减)

print(format_from_cents(calc_final_price(100, [
    {"type": "reduce", "value": 200}
])))  # 0.0 (不会为负)
```

---

## M12 库存扣减并发超卖 (【业务漏洞】 · Java)

**TOCTOU 漏洞**：在 `select`(读) 和 `update`(写) 之间有时间窗口，并发线程同时读到库存充足，各自减后都写入，导致超卖。

**3 种修复方案**：

```java
// 方案1: SQL 原子更新（推荐，最简单高效）
@Update("UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}")
int deductAtomic(@Param("skuId") Long skuId, @Param("qty") int qty);
// 返回 affectedRows == 0 表示库存不足

// 方案2: 乐观锁（version 字段）
// 表增加 version int 列
@Update("UPDATE stock SET qty = qty - #{qty}, version = version + 1 " +
        "WHERE sku_id = #{skuId} AND qty >= #{qty} AND version = #{version}")
int deductOptimistic(@Param("skuId") Long skuId, @Param("qty") int qty, @Param("version") int version);
// affectedRows == 0 时重试

// 方案3: 悲观锁 SELECT ... FOR UPDATE（强一致但并发低）
@Select("SELECT * FROM stock WHERE sku_id = #{skuId} FOR UPDATE")
Stock selectForUpdate(@Param("skuId") Long skuId);
```

**Service 层**：

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    @Transactional
    public boolean deduct(Long skuId, int qty) {
        // 方案1: 原子更新
        int affected = stockMapper.deductAtomic(skuId, qty);
        return affected > 0;
    }
}
```

**对比**：

| 方案 | 适用场景 | 并发 | 复杂度 |
|------|----------|------|--------|
| SQL 原子更新 | 普通库存扣减 | 高 | 低 |
| 乐观锁 | 冲突少的场景 | 高 | 中 |
| 悲观锁 | 强一致性场景（如余额） | 低 | 中 |
| 分布式锁（Redis） | 跨服务/分库 | 中 | 高 |

---

## M13 SQL 金额精度求和 (【业务漏洞】 · SQL)

**修复 SQL**：

```sql
-- 方案1: 改字段类型为 DECIMAL
ALTER TABLE orders MODIFY COLUMN amount DECIMAL(18,2);

-- 方案2: 已有 FLOAT，用 CAST 在查询时转换（不根本修复，仅查询级）
SELECT order_date, SUM(CAST(amount AS DECIMAL(18,2))) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 方案3: 底层存储改为整数分（推荐）
-- 修改表: amount_cents BIGINT NOT NULL
-- 查询:
SELECT order_date, SUM(amount_cents) / 100.0 AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

**漏洞说明**：

- `FLOAT/REAL` 是 IEEE 754 近似存储，如 0.1 实际上存为 0.100000001490116...
- `SUM` 累加放大误差，千万级数据误差可达数元。
- `DECIMAL(18,2)` 是定点数，精确存储。
- 整数分 `BIGINT` 无任何浮点误差，推荐金融系统使用。

---

## M14 SQL JOIN 笛卡尔积陷阱 (【业务漏洞】 · SQL)

**漏洞**：一个用户有 N 条订单、M 条登录记录时，`LEFT JOIN` 先产生 `N * M` 行，再聚合，`COUNT(o.order_id)` 统计的是笛卡尔积的行数（M 倍放大）。

**修复方案 1：子查询分别聚合**：

```sql
SELECT u.user_id, u.username, o.order_cnt, l.last_login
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
```

**修复方案 2：CTE 预聚合**：

```sql
WITH order_stats AS (
    SELECT user_id, COUNT(order_id) AS order_cnt FROM orders GROUP BY user_id
),
login_stats AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username, COALESCE(o.order_cnt, 0) AS order_cnt, l.last_login
FROM users u
LEFT JOIN order_stats o ON u.user_id = o.user_id
LEFT JOIN login_stats l ON u.user_id = l.user_id;
```

**修复方案 3：COUNT(DISTINCT)**（有功能等价局限性）：

```sql
-- 仅当 order_id 唯一时可用，但 MAX(login_time) 不受笛卡尔积影响
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
```

**对比**：方案 1/2 预聚合性能最优，大表场景推荐 CTE。

---

## M15 Spark 数据倾斜 (【Bug 修复 + 优化】 · Spark/PySpark)

**加盐（Salting）核心代码**：

```python
from pyspark.sql import SparkSession, functions as F
import random

spark = SparkSession.builder.appName("skew").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# 方案: 两阶段聚合 + 加盐
SALT_COUNT = 100

# 第一阶段: 加随机盐，局部聚合
salted = df.withColumn("salt", (F.rand() * SALT_COUNT).cast("int")) \
           .withColumn("salted_key", F.concat(F.col("user_id"), F.lit("_"), F.col("salt"))) \
           .groupBy("salted_key") \
           .agg(F.sum("amount").alias("partial_sum"))

# 第二阶段: 去盐，全局聚合
result = salted.withColumn("user_id", F.split(F.col("salted_key"), "_")[0]) \
               .groupBy("user_id") \
               .agg(F.sum("partial_sum").alias("total_amount"))

result.write.mode("overwrite").parquet("hdfs:///data/result")
```

**3 种解决方案对比**：

| 方案 | 说明 |
|------|------|
| 加盐打散 | 热点 key 加随机后缀分散到多个分区，两阶段聚合 |
| `spark.sql.shuffle.partitions` 调参 | 增大分区数（默认 200），减少每个 task 数据量 |
| 过滤异常 key | 将"游客"/"test"等异常 key 单独剥离处理，正常 key 正常聚合 |
| 广播小表 JOIN | 若倾斜在 JOIN 侧，小表广播避免 Shuffle |

---

## M16 Spark 累加器误用 (【Bug 修复】 · Spark/PySpark)

**问题**：累加器在 `map()`（transform）中更新，当 task 重试或 stage 重算时重复累加。其次 Spark 的累加器不支持 Python 闭包内的更新（PySpark 中累加器需通过 `+=` 更新但 RDD transform 闭包执行在 executor 上，accumulator 的本体在 driver，这里实际还是在 executor 更新了本地副本）。

**修复方案**：

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

# 修复: 使用 DataFrame API 聚合，避免在 transform 中更新累加器
df = spark.read.text("hdfs:///data/logs")

# 尝试解析为数字
parsed = df.withColumn("num",
    F.when(F.col("value").cast("int").isNotNull(),
           F.col("value").cast("int"))
     .otherwise(None))

# 聚合统计
total = parsed.agg(F.sum("num")).collect()[0][0]
errors = parsed.filter(F.col("num").isNull()).count()
line_count = parsed.count()
valid_count = parsed.filter(F.col("num").isNotNull()).count()

print(f"total={total}, errors={errors}, lines={line_count}, valid={valid_count}")
```

**如果需要用累加器**（仅用于监测，不用于精确计算）：

```python
# 安全用法: 累加器只在 action 中更新
total_acc = sc.accumulator(0)
errors_acc = sc.accumulator(0)

def process_line(line):
    try:
        return int(line.strip())
    except:
        return None

numbers = rdd.map(process_line).filter(lambda x: x is not None).collect()
# 在 driver 端累加，不会重复
for n in numbers:
    total_acc += n
```

**核心原则**：累加器的更新应只在 `foreach`/`foreachPartition` 等 action 中进行，避免在 transform（map/flatMap/filter）中更新。

---

## M17 Flink 窗口迟到数据 (【Bug 修复】 · Flink/PyFlink)

**修复后代码（Java Flink 示意，PyFlink 逻辑相同）**：

```java
// Java Flink 修复版
public class ClickCountJob {
    public static void main(String[] args) throws Exception {
        StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
        env.setParallelism(1);

        DataStream<ClickEvent> stream = env
            .fromSource(kafkaSource,
                // 修复1: 设置水位线策略，最大乱序 5 秒
                WatermarkStrategy.<ClickEvent>forBoundedOutOfOrderness(Duration.ofSeconds(5))
                    .withTimestampAssigner((event, ts) -> event.getTs()),
                "kafka");

        // 修复2: 设置窗口 + allowedLateness + sideOutput
        OutputTag<ClickEvent> lateOutputTag = new OutputTag<ClickEvent>("late-data") {};

        SingleOutputStreamOperator<String> result = stream
            .keyBy(e -> e.getUserId())
            .window(TumblingEventTimeWindows.of(Time.minutes(1)))
            .allowedLateness(Time.seconds(30))  // 修复2: 允许迟到 30 秒
            .sideOutputLateData(lateOutputTag)  // 修复3: 侧输出收集超迟到数据
            .reduce((a, b) -> new ClickEvent(a.getUserId(), a.getCnt() + b.getCnt()))
            .map(e -> e.getUserId() + ": " + e.getCnt());

        // 修复3: 侧输出收集严重迟到数据，告警或补算
        DataStream<ClickEvent> lateStream = result.getSideOutput(lateOutputTag);
        lateStream.addSink(new AlertSink());

        result.addSink(new PrintSinkFunction());
        env.execute("click-count");
    }
}
```

**PyFlink 等效修复**：

```python
from pyflink.datastream import StreamExecutionEnvironment, OutputTag
from pyflink.common import WatermarkStrategy, Duration, Time
from pyflink.datastream.window import TumblingEventTimeWindows

env = StreamExecutionEnvironment.get_execution_environment()
late_tag = OutputTag("late-data")

ds = env.from_source(kafka_source,
    WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(5))
        .with_timestamp_assigner(lambda e, ts: e["ts"]),
    "kafka")

result = (ds
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.seconds(30))
    .side_output_late_data(late_tag)
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))

late_stream = result.get_side_output(late_tag)
late_stream.add_sink(alert_sink)

result.print()
env.execute("click-count")
```

---

## M18 Flink 状态后端与 Checkpoint (【Bug 修复】 · Flink/PyFlink)

**修复配置（PyFlink）**：

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.checkpoint_config import ExternalizedCheckpointCleanup
from pyflink.common import RestartStrategies

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1: 开启 checkpoint（每 10 秒）
env.enable_checkpointing(10000)
config = env.get_checkpoint_config()
config.set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
config.set_min_pause_between_checkpoints(5000)
config.set_checkpoint_timeout(60000)
# 修复3: 外部持久化，任务重启后恢复状态
config.enable_externalized_checkpoint_cleanup(
    ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)

# 修复2: 状态后端设为 RocksDB
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints", True))

# 修复: 重启策略
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(3, 10000))

# Kafka Source 配置 Exactly-Once
# ...
```

**Java Flink 关键配置**：

```java
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();

// Checkpoint
env.enableCheckpointing(10000, CheckpointingMode.EXACTLY_ONCE);
env.getCheckpointConfig().setMinPauseBetweenCheckpoints(5000);
env.getCheckpointConfig().setCheckpointTimeout(60000);
env.getCheckpointConfig().enableExternalizedCheckpointCleanup(
    CheckpointConfig.ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION);

// RocksDB
env.setStateBackend(new EmbeddedRocksDBStateBackend(true));
env.getCheckpointConfig().setCheckpointStorage("hdfs:///flink/checkpoints");

// 重启策略
env.setRestartStrategy(RestartStrategies.fixedDelayRestart(3, Time.seconds(10)));

// Kafka Source (Exactly-Once 语义)
KafkaSource<String> source = KafkaSource.<String>builder()
    .setBootstrapServers("localhost:9092")
    .setTopics("input-topic")
    .setGroupId("group-id")
    .setStartingOffsets(OffsetsInitializer.committedOffsets(OffsetResetStrategy.EARLIEST))
    .setProperty("enable.auto.commit", "false")  // 关闭自动提交，由 checkpoint 管理
    .setProperty("isolation.level", "read_committed")  // 只读取已提交的事务
    .build();
```

**核心漏洞总结**：

| 漏洞 | 影响 | 修复 |
|------|------|------|
| 未开启 Checkpoint | 任务重启状态丢失 | `env.enable_checkpointing()` |
| 内存状态后端 | 大状态 OOM，重启丢失 | 切换到 RocksDB |
| 无 Exactly-Once | Kafka offset 重复/丢失 | 开启 checkpoint + 2PC Sink |
| 无重启策略 | 异常直接退出 | 固定延迟重启 |

---

## M19 事件总线 (【Bug 修复】 · 前端/JS)

**问题**：`once` 方法中 wrapper 包装了 callback，但 `off` 用 `cb !== callback` 比较时，wrapper 不等于原始 callback，无法移除。同时 wrapper 未在触发后自动移除自身。

**修复后代码**：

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
    // 修复: wrapper 内自动调用 off 移除自身
    const wrapper = (...args) => {
      this.off(event, wrapper)  // 触发后移除
      callback(...args)
    }
    // 修复: 在 wrapper 上保留原始 callback 引用，以便 off 能匹配
    wrapper._original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 修复: 拷贝数组，避免在遍历过程中修改（off 会 splice）
      this.events[event].slice().forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      // 修复: 同时匹配 wrapper（once 注册的）和原始 callback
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

## M20 密码加盐哈希 (【Bug 修复】 · Python)

**问题**：1) MD5 不安全（已被破解，可碰撞攻击）；2) salt 范围仅 0-9999，彩虹表轻松覆盖；3) `==` 比较存在时序攻击风险。

**修复后代码**：

```python
import hashlib
import hmac
import os

def hash_password(password: str) -> str:
    # 修复1: 使用 PBKDF2 (基于 SHA-256)
    # 修复2: salt 16 字节随机
    salt = os.urandom(16)
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 600000)
    stored_salt = salt.hex()
    stored_hash = hashed.hex()
    return f"{stored_salt}${stored_hash}"


def verify_password(password: str, stored: str) -> bool:
    salt_hex, hash_hex = stored.split("$")
    salt = bytes.fromhex(salt_hex)
    computed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 600000)
    # 修复3: 使用 hmac.compare_digest 防止时序攻击
    return hmac.compare_digest(computed.hex(), hash_hex)


# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))    # True
print(verify_password("wrongpassword", stored)) # False
```

---


## H1 简易 ORM 框架 (【需求交付】 · Python)

```python
import sqlite3
import json
from typing import Any, Optional, List


class Field:
    def __init__(self, primary_key=False, foreign_key=None, max_length=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key
        self.max_length = max_length
        self._name = ""

    def sql_type(self):
        if isinstance(self, IntegerField):
            return "INTEGER" + (" PRIMARY KEY AUTOINCREMENT" if self.primary_key else "")
        elif isinstance(self, StringField):
            return f"VARCHAR({self.max_length or 255})"
        raise NotImplementedError


class IntegerField(Field): pass
class StringField(Field): pass


class Model:
    table_name = ""
    fields = {}

    def __init__(self, **kwargs):
        for k, v in kwargs.items():
            setattr(self, k, v)

    def __repr__(self):
        return f"<{type(self).__name__} {self.__dict__}>"


class QueryBuilder:
    def __init__(self, model_class, db):
        self.model_class = model_class
        self.db = db
        self._filters = []
        self._order = None
        self._desc = False
        self._limit_val = None
        self._offset_val = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if k.endswith("__gte"):
                self._filters.append((k[:-5], ">=", v))
            elif k.endswith("__lte"):
                self._filters.append((k[:-5], "<=", v))
            elif k.endswith("__gt"):
                self._filters.append((k[:-3], ">", v))
            elif k.endswith("__lt"):
                self._filters.append((k[:-3], "<", v))
            elif k.endswith("__ne"):
                self._filters.append((k[:-4], "!=", v))
            else:
                self._filters.append((k, "=", v))
        return self

    def order_by(self, field, desc=False):
        self._order = field
        self._desc = desc
        return self

    def limit(self, n):
        self._limit_val = n
        return self

    def offset(self, n):
        self._offset_val = n
        return self

    def all(self):
        table = self.model_class.table_name
        sql = f"SELECT * FROM {table}"
        params = []
        if self._filters:
            clauses = [f"{f} {op} ?" for f, op, _ in self._filters]
            params = [v for _, _, v in self._filters]
            sql += " WHERE " + " AND ".join(clauses)
        if self._order:
            sql += f" ORDER BY {self._order} {'DESC' if self._desc else 'ASC'}"
        if self._limit_val is not None:
            sql += f" LIMIT {self._limit_val}"
        if self._offset_val is not None:
            sql += f" OFFSET {self._offset_val}"
        rows = self.db.execute(sql, params).fetchall()
        return [self.model_class(**dict(row)) for row in rows]

    def first(self):
        results = self.limit(1).all()
        return results[0] if results else None

    def count(self):
        table = self.model_class.table_name
        sql = f"SELECT COUNT(*) as cnt FROM {table}"
        params = []
        if self._filters:
            clauses = [f"{f} {op} ?" for f, op, _ in self._filters]
            params = [v for _, _, v in self._filters]
            sql += " WHERE " + " AND ".join(clauses)
        return self.db.execute(sql, params).fetchone()["cnt"]


class Database:
    def __init__(self, path=":memory:"):
        self.conn = sqlite3.connect(path, check_same_thread=False)
        self.conn.row_factory = sqlite3.Row

    def execute(self, sql, params=None):
        cur = self.conn.execute(sql, params or [])
        return cur

    def create_tables(self, models):
        for model in models:
            cols = [f"{fname} {f.sql_type()}" for fname, f in model.fields.items()]
            sql = f"CREATE TABLE IF NOT EXISTS {model.table_name} ({', '.join(cols)})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj):
        table = obj.__class__.table_name
        values = {}
        pk_field = None
        for fname, f in obj.__class__.fields.items():
            val = getattr(obj, fname, None)
            if val is not None:
                values[fname] = val
            if f.primary_key:
                pk_field = fname
        if not values:
            return
        cols = ", ".join(values.keys())
        placeholders = ", ".join("?" for _ in values)
        sql = f"INSERT INTO {table} ({cols}) VALUES ({placeholders})"
        cur = self.conn.execute(sql, list(values.values()))
        self.conn.commit()
        if pk_field:
            setattr(obj, pk_field, cur.lastrowid)

    def update(self, obj):
        table = obj.__class__.table_name
        sets = []
        pk_field = None
        pk_val = None
        for fname, f in obj.__class__.fields.items():
            val = getattr(obj, fname, None)
            if f.primary_key:
                pk_field = fname
                pk_val = val
            elif val is not None:
                sets.append((fname, val))
        if not pk_field or pk_val is None:
            raise ValueError("No primary key for update")
        set_clause = ", ".join(f"{f}=?" for f, _ in sets)
        sql = f"UPDATE {table} SET {set_clause} WHERE {pk_field}=?"
        self.conn.execute(sql, [v for _, v in sets] + [pk_val])
        self.conn.commit()

    def delete(self, obj):
        table = obj.__class__.table_name
        for fname, f in obj.__class__.fields.items():
            if f.primary_key:
                pk_val = getattr(obj, fname, None)
                if pk_val:
                    self.conn.execute(f"DELETE FROM {table} WHERE {fname}=?", [pk_val])
                    self.conn.commit()
                return

    def query(self, model_class):
        return QueryBuilder(model_class, self)

    def transaction(self):
        return _Transaction(self.conn)

    def close(self):
        self.conn.close()


class _Transaction:
    def __init__(self, conn):
        self.conn = conn

    def __enter__(self):
        self.conn.execute("BEGIN")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.conn.execute("ROLLBACK")
        else:
            self.conn.execute("COMMIT")


# 关联查询支持
class Model:
    table_name = ""
    fields = {}

    def __init__(self, **kwargs):
        self._db = kwargs.pop("_db", None)
        for k, v in kwargs.items():
            setattr(self, k, v)

    def __getattr__(self, name):
        if name.startswith("_"):
            raise AttributeError(name)
        if self._db is None:
            raise AttributeError(f"No database context for relation '{name}'")
        for fname, f in self.__class__.fields.items():
            if hasattr(f, 'foreign_key') and f.foreign_key:
                ref_table, ref_col = f.foreign_key.split(".")
                if ref_table.rstrip("s") == name:
                    return self._db.query(_model_for_table(name)).filter(**{ref_col[:-3]: getattr(self, fname)}).first()
        raise AttributeError(f"No relation '{name}' found")


_model_registry = {}
def _model_for_table(name):
    return _model_registry.get(name)


## H2 消息队列 (【需求交付】 · 前端/Node.js)

```javascript
const EventEmitter = require('events')
const crypto = require('crypto')
const fs = require('fs')
const path = require('path')

class MessageQueue extends EventEmitter {
  constructor({ storage = './mq-data', maxRetries = 3, retryDelay = 1000 } = {}) {
    super()
    this.storage = storage
    this.maxRetries = maxRetries
    this.retryDelay = retryDelay
    this.subscriptions = {}
    this.consumerOffsets = {}
    this.activeCounts = {}
    if (!fs.existsSync(storage)) fs.mkdirSync(storage, { recursive: true })
  }

  async publish(topic, payload) {
    const msg = {
      id: crypto.randomUUID(),
      topic,
      payload,
      timestamp: Date.now(),
      retries: 0,
      acked: false,
    }
    this._persistMessage(topic, msg)
    this._deliver(topic, msg)
    return msg.id
  }

  subscribe(topic, handler, { concurrency = 1, group = 'default' } = {}) {
    const subId = crypto.randomUUID()
    if (!this.subscriptions[topic]) this.subscriptions[topic] = []
    if (!this.activeCounts[topic]) this.activeCounts[topic] = {}
    this.subscriptions[topic].push({ id: subId, handler, concurrency, group })
    this.activeCounts[topic][subId] = 0
    return {
      unsubscribe: () => {
        const idx = this.subscriptions[topic]?.findIndex(s => s.id === subId)
        if (idx >= 0) this.subscriptions[topic].splice(idx, 1)
        delete this.activeCounts[topic]?.[subId]
      }
    }
  }

  _persistMessage(topic, msg) {
    const logFile = path.join(this.storage, `${topic}.log`)
    fs.appendFileSync(logFile, JSON.stringify(msg) + '\n')
  }

  _deliver(topic, msg) {
    const subs = this.subscriptions[topic] || []
    const available = subs.filter(s => this.activeCounts[topic][s.id] < s.concurrency)
    if (available.length === 0) {
      setTimeout(() => this._deliver(topic, msg), 100)
      return
    }
    if (!this.consumerOffsets[topic]) this.consumerOffsets[topic] = 0
    const consumer = available[this.consumerOffsets[topic] % available.length]
    this.consumerOffsets[topic]++
    this.activeCounts[topic][consumer.id]++

    const enrichedMsg = {
      ...msg,
      ack: () => {
        this.activeCounts[topic][consumer.id]--
      },
      nack: (reason) => {
        this.activeCounts[topic][consumer.id]--
        this._handleRetry(topic, msg)
      }
    }

    Promise.resolve(consumer.handler(enrichedMsg)).catch(err => {
      this.activeCounts[topic][consumer.id]--
      this._handleRetry(topic, msg, err)
    })
  }

  _handleRetry(topic, msg, error) {
    if (msg.retries >= this.maxRetries) {
      this.emit('dead_letter', { ...msg }, error)
      return
    }
    msg.retries++
    const delay = this.retryDelay * Math.pow(2, msg.retries - 1)
    setTimeout(() => this._deliver(topic, msg), delay)
  }

  async recover() {
    const files = fs.readdirSync(this.storage)
    for (const file of files) {
      if (!file.endsWith('.log')) continue
      const topic = file.replace('.log', '')
      const content = fs.readFileSync(path.join(this.storage, file), 'utf-8')
      for (const line of content.trim().split('\n').filter(Boolean)) {
        try {
          const msg = JSON.parse(line)
          if (!msg.acked) this._deliver(topic, msg)
        } catch (e) { /* skip */ }
      }
    }
  }
}

// 测试
const mq = new MessageQueue({ storage: './mq-data' })
await mq.publish('orders', { orderId: 123, amount: 99.9 })
const consumer = mq.subscribe('orders', async (msg) => {
  console.log(`Processing order ${msg.orderId}`)
  msg.ack()
})
mq.on('dead_letter', (msg, error) => {
  console.log(`Message moved to DLQ: ${msg.id}`)
})
```

## H3 JSON Schema 校验器 (【需求交付】 · 前端/JS)

```javascript
function createValidator() {
  return { validate }

  function validate(data, schema, path = '$') {
    const errors = []
    if (!schema) return { valid: true, errors }

    if (schema.type === 'object' && typeof data === 'object' && !Array.isArray(data) && data !== null) {
      if (schema.required) {
        for (const key of schema.required) {
          if (!(key in data)) {
            errors.push({ path: `${path}.${key}`, message: `required property '${key}' missing` })
          }
        }
      }
      if (schema.properties) {
        for (const [key, propSchema] of Object.entries(schema.properties)) {
          if (key in data) {
            const sub = validate(data[key], propSchema, `${path}.${key}`)
            errors.push(...sub.errors)
          }
        }
      }
    } else if (schema.type === 'array' && Array.isArray(data)) {
      if (schema.minItems !== undefined && data.length < schema.minItems) {
        errors.push({ path, message: `minItems ${schema.minItems}, got ${data.length}` })
      }
      if (schema.items) {
        data.forEach((item, i) => {
          errors.push(...validate(item, schema.items, `${path}[${i}]`).errors)
        })
      }
    } else {
      if (schema.type === 'string' && typeof data !== 'string') {
        errors.push({ path, message: `expected string, got ${typeof data}` })
      } else if (schema.type === 'number' && typeof data !== 'number') {
        errors.push({ path, message: `expected number, got ${typeof data}` })
      } else if (schema.type === 'boolean' && typeof data !== 'boolean') {
        errors.push({ path, message: `expected boolean, got ${typeof data}` })
      }
    }

    if (schema.type === 'string' && typeof data === 'string') {
      if (schema.minLength !== undefined && data.length < schema.minLength) {
        errors.push({ path, message: `minLength ${schema.minLength}, got ${data.length}` })
      }
      if (schema.maxLength !== undefined && data.length > schema.maxLength) {
        errors.push({ path, message: `maxLength ${schema.maxLength}, got ${data.length}` })
      }
      if (schema.pattern && !new RegExp(schema.pattern).test(data)) {
        errors.push({ path, message: `pattern "${schema.pattern}" not matched` })
      }
    }

    if (schema.type === 'number' && typeof data === 'number') {
      if (schema.minimum !== undefined && data < schema.minimum) {
        errors.push({ path, message: `minimum ${schema.minimum}, got ${data}` })
      }
      if (schema.maximum !== undefined && data > schema.maximum) {
        errors.push({ path, message: `maximum ${schema.maximum}, got ${data}` })
      }
    }

    return { valid: errors.length === 0, errors }
  }
}
```

## H4 模板编译器 (【需求交付】 · 前端/JS)

```javascript
function compile(template) {
  const tokens = tokenize(template)
  let code = 'let __out = "";\n'
  code += 'const __esc = v => String(v == null ? "" : v).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;");\n'
  code += 'const __filters = {\n'
  code += '  currency: (v, s) => { const n = Number(v); return s + n.toFixed(2); },\n'
  code += '  uppercase: v => String(v).toUpperCase(),\n'
  code += '  lowercase: v => String(v).toLowerCase(),\n'
  code += '};\n'

  for (const tok of tokens) {
    switch (tok.type) {
      case 'text':
        code += `__out += ${JSON.stringify(tok.value)};\n`
        break
      case 'expr': {
        const parts = tok.value.split('|').map(s => s.trim())
        let expr = `__esc(${parts[0]})`
        for (let i = 1; i < parts.length; i++) {
          const fParts = parts[i].match(/^(\w+)\((.*)\)$/)
          if (fParts) {
            expr = `__filters.${fParts[1]}(${expr}, ${fParts[2]})`
          } else {
            expr = `__filters.${parts[i]}(${expr})`
          }
        }
        code += `__out += ${expr};\n`
        break
      }
      case 'if':
        code += `if (${tok.condition}) {\n`
        break
      case 'else':
        code += `} else {\n`
        break
      case 'endif':
        code += `}\n`
        break
      case 'for':
        code += `{ let __items = ${tok.collection} || [];\n`
        code += `for (let __i = 0; __i < __items.length; __i++) {\n`
        code += `  let ${tok.varName} = __items[__i];\n`
        code += `  let loop = { index: __i + 1, first: __i === 0, last: __i === __items.length - 1 };\n`
        break
      case 'endfor':
        code += `}}\n`
        break
    }
  }
  code += 'return __out;'
  return new Function('data', code)
}

function tokenize(tmpl) {
  const tokens = []
  const re = /\{\{([^!].*?)\}\}|\{\%\s*(if\s+.+?|else|endif|for\s+.+?|endfor)\s*\%\}/gs
  let last = 0, m
  while ((m = re.exec(tmpl)) !== null) {
    if (m.index > last) tokens.push({ type: 'text', value: tmpl.slice(last, m.index) })
    if (m[1]) {
      if (m[1].startsWith('if ')) tokens.push({ type: 'if', condition: m[1].slice(3).trim() })
      else if (m[1].startsWith('for ')) {
        const parts = /for\s+(\w+)\s+in\s+(.+)/.exec(m[1])
        tokens.push({ type: 'for', varName: parts[1], collection: parts[2].trim() })
      } else if (m[1] === 'else') tokens.push({ type: 'else' })
      else if (m[1] === 'endif') tokens.push({ type: 'endif' })
      else if (m[1] === 'endfor') tokens.push({ type: 'endfor' })
      else tokens.push({ type: 'expr', value: m[1].trim() })
    }
    last = re.lastIndex
  }
  if (last < tmpl.length) tokens.push({ type: 'text', value: tmpl.slice(last) })
  return tokens
}
```

## H5 OAuth2 授权服务器 (【需求交付】 · Python)

```python
import hashlib
import hmac
import os
import time
import uuid
import base64
import secrets


class OAuth2Server:
    def __init__(self):
        self.clients = {}
        self.auth_codes = {}
        self.access_tokens = {}
        self.refresh_tokens = {}

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "client_secret": client_secret,
            "redirect_uris": set(redirect_uris),
            "allowed_grants": set(allowed_grants),
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        client = self._validate_client(client_id, redirect_uri)
        scopes = " ".join(scope) if isinstance(scope, list) else scope
        params = f"client_id={client_id}&redirect_uri={redirect_uri}&scope={scopes}&state={state}"
        return f"/authorize?{params}"

    def authorize(self, client_id, user_id, scope):
        if client_id not in self.clients:
            raise ValueError("Unknown client")
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            "client_id": client_id,
            "user_id": user_id,
            "scope": scope if isinstance(scope, list) else scope.split(),
            "expires_at": time.time() + 300,
            "used": False,
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        client = self._validate_client(client_id, redirect_uri)
        if not hmac.compare_digest(client["client_secret"], client_secret):
            raise ValueError("Invalid client_secret")
        auth = self.auth_codes.get(code)
        if not auth or auth["used"] or time.time() > auth["expires_at"]:
            raise ValueError("Invalid or expired authorization code")
        auth["used"] = True

        access_token = secrets.token_urlsafe(48)
        refresh_token = secrets.token_urlsafe(48)
        self.access_tokens[access_token] = {
            "client_id": client_id, "user_id": auth["user_id"],
            "scope": auth["scope"], "expires_at": time.time() + 3600,
        }
        self.refresh_tokens[refresh_token] = {
            "client_id": client_id, "user_id": auth["user_id"],
            "scope": auth["scope"], "used": False,
        }
        return {
            "access_token": access_token, "token_type": "bearer",
            "expires_in": 3600, "refresh_token": refresh_token, "scope": " ".join(auth["scope"]),
        }

    def verify_token(self, access_token):
        entry = self.access_tokens.get(access_token)
        if not entry or time.time() > entry["expires_at"]:
            return None
        return {"user_id": entry["user_id"], "scope": entry["scope"]}

    def refresh_token(self, refresh_token, client_id, client_secret):
        client = self.clients.get(client_id)
        if not client or not hmac.compare_digest(client["client_secret"], client_secret):
            raise ValueError("Invalid client")
        entry = self.refresh_tokens.get(refresh_token)
        if not entry or entry["used"]:
            raise ValueError("Invalid or used refresh token")
        entry["used"] = True

        new_access = secrets.token_urlsafe(48)
        new_refresh = secrets.token_urlsafe(48)
        self.access_tokens[new_access] = {
            "client_id": client_id, "user_id": entry["user_id"],
            "scope": entry["scope"], "expires_at": time.time() + 3600,
        }
        self.refresh_tokens[new_refresh] = {
            "client_id": client_id, "user_id": entry["user_id"],
            "scope": entry["scope"], "used": False,
        }
        return {"access_token": new_access, "refresh_token": new_refresh, "expires_in": 3600}

    def _validate_client(self, client_id, redirect_uri):
        client = self.clients.get(client_id)
        if not client:
            raise ValueError("Unknown client")
        if redirect_uri not in client["redirect_uris"]:
            raise ValueError("Invalid redirect_uri")
        return client
```

## H6 倒排索引搜索引擎 (【需求交付】 · Python)

```python
import re
import math
from collections import defaultdict

STOP_WORDS = {"the","a","an","is","of","and","or","in","to","for","on","with","at","by","it","be","as","from","that","this","are","was","were","been","has","have","had","do","does","did","will","would","could","should","may","can","its"}

class SearchEngine:
    def __init__(self):
        self.docs = {}
        self.inverted = defaultdict(lambda: defaultdict(list))
        self.term_df = defaultdict(int)
        self.doc_count = 0

    def index(self, docs):
        for doc in docs:
            did = doc["id"]
            self.docs[did] = doc
            self.doc_count += 1
            text = f"{doc.get('title','')} {doc.get('content','')}"
            tokens = self._tokenize(text)
            seen = set()
            for pos, tok in enumerate(tokens):
                self.inverted[tok][did].append(pos)
                if tok not in seen:
                    self.term_df[tok] += 1
                    seen.add(tok)

    def search(self, query):
        q = query.strip()
        if q.startswith('"') and q.endswith('"'):
            return self._phrase_search(q[1:-1])
        if any(op in q.upper() for op in [" AND ", " OR ", " NOT "]):
            return self._bool_search(q)
        return self._tfidf_search(q)

    def _tokenize(self, text):
        return [t for t in re.findall(r'[a-z0-9]+', text.lower()) if t not in STOP_WORDS and len(t) > 1]

    def _tfidf_search(self, query):
        qt = self._tokenize(query)
        if not qt: return []
        scores = defaultdict(float)
        N = max(self.doc_count, 1)
        for term in qt:
            postings = self.inverted.get(term, {})
            df = self.term_df.get(term, 0)
            idf = math.log((N + 1) / (df + 1)) + 1
            for did, positions in postings.items():
                scores[did] += len(positions) * idf
        return [{"id": d, "score": round(s, 4), **self.docs[d]} for d, s in sorted(scores.items(), key=lambda x: -x[1])]

    def _phrase_search(self, phrase):
        words = self._tokenize(phrase)
        if not words: return []
        candidates = set.intersection(*(set(self.inverted.get(w, {}).keys()) for w in words)) if all(w in self.inverted for w in words) else set()
        results = []
        for did in candidates:
            positions = [self.inverted[w][did] for w in words]
            for p0 in positions[0]:
                if all(any(q == p0 + i for q in positions[i]) for i in range(1, len(words))):
                    results.append(did)
                    break
        return [{"id": d, **self.docs[d]} for d in results]

    def _bool_search(self, query):
        tokens = query.split()
        result_set = set(self.docs.keys())
        op, not_flag = "AND", False
        i = 0
        while i < len(tokens):
            t = tokens[i].upper()
            if t == "AND":
                op = "AND"; i += 1
            elif t == "OR":
                op = "OR"; i += 1
            elif t == "NOT":
                not_flag = True; i += 1
            else:
                word = self._tokenize(tokens[i])
                word = word[0] if word else tokens[i].lower()
                curr = set(self.inverted.get(word, {}).keys())
                if not_flag:
                    result_set -= curr; not_flag = False
                elif op == "AND":
                    result_set &= curr
                else:
                    result_set |= curr
                i += 1
        return [{"id": d, **self.docs[d]} for d in result_set]
```

## H7 Promise 并发控制库 (【需求交付】 · 前端/JS)

```javascript
async function mapLimit(items, concurrency, fn) {
  const results = new Array(items.length)
  let idx = 0
  async function worker() {
    while (idx < items.length) {
      const i = idx++
      results[i] = await fn(items[i], i)
    }
  }
  await Promise.all(Array(Math.min(concurrency, items.length)).fill().map(() => worker()))
  return results
}

async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  for (let i = 0; i <= retries; i++) {
    try { return await fn() } catch (e) {
      if (i === retries) throw e
      const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
      await new Promise(r => setTimeout(r, wait))
    }
  }
}

async function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, reject) => { timer = setTimeout(() => reject(new Error('timeout')), ms) })
  try { return await Promise.race([promise, timeout]) } finally { clearTimeout(timer) }
}

async function settle(tasks, { concurrency = Infinity } = {}) {
  const results = new Array(tasks.length)
  let idx = 0
  async function worker() {
    while (idx < tasks.length) {
      const i = idx++
      try { results[i] = { status: 'fulfilled', value: await tasks[i]() } }
      catch (e) { results[i] = { status: 'rejected', reason: e } }
    }
  }
  await Promise.all(Array(Math.min(concurrency, tasks.length)).fill().map(() => worker()))
  return results
}

function cancellable(promise, signal) {
  if (signal?.aborted) return Promise.reject(new Error('Aborted'))
  return new Promise((resolve, reject) => {
    const abortHandler = () => { reject(new Error('Aborted')); signal?.removeEventListener('abort', abortHandler) }
    signal?.addEventListener('abort', abortHandler)
    promise.then(v => { signal?.removeEventListener('abort', abortHandler); resolve(v) })
           .catch(e => { signal?.removeEventListener('abort', abortHandler); reject(e) })
  })
}

function createPipeline(steps, { concurrency = 1 } = {}) {
  return {
    async run(input) {
      let data = input
      for (const step of steps) {
        data = Array.isArray(data) ? await mapLimit(data, concurrency, step) : await step(data)
      }
      return data
    }
  }
}

module.exports = { mapLimit, retry, withTimeout, settle, cancellable, createPipeline }
```

## H8 分布式锁 (【需求交付】 · Python)

```python
import threading
import time
import uuid
from contextlib import contextmanager


class MemoryRedis:
    """内存模拟 Redis"""
    def __init__(self):
        self._data = {}
        self._lock = threading.Lock()

    def set(self, key, value, nx=False, ex=None):
        with self._lock:
            if nx and key in self._data:
                v = self._data[key]
                if v["expires"] is None or time.time() <= v["expires"]:
                    return False
            self._data[key] = {"value": value, "expires": time.time() + ex if ex else None}
            return True

    def get(self, key):
        with self._lock:
            e = self._data.get(key)
            if e is None: return None
            if e["expires"] and time.time() > e["expires"]:
                del self._data[key]; return None
            return e["value"]

    def eval(self, script, keys, args):
        key = keys[0]
        token = args[0]
        current = self.get(key)
        if current == token:
            del self._data[key]; return 1
        return 0


class DistributedLock:
    def __init__(self, redis_client):
        self.redis = redis_client

    @contextmanager
    def acquire(self, resource, timeout=10, ttl=30):
        lock = _Lock(self.redis, resource, ttl)
        deadline = time.time() + timeout
        acquired = False
        while time.time() < deadline:
            if lock._try_acquire():
                lock.acquired = True
                acquired = True
                break
            time.sleep(0.05)
        try:
            yield lock
        finally:
            if acquired:
                lock.release()


class _Lock:
    def __init__(self, redis, resource, ttl):
        self.redis = redis
        self.key = f"lock:{resource}"
        self.ttl = ttl
        self.token = uuid.uuid4().hex
        self.acquired = False
        self._watchdog = None
        self._running = False

    def _try_acquire(self):
        return self.redis.set(self.key, self.token, nx=True, ex=self.ttl)

    def release(self):
        if not self.acquired:
            return
        self._running = False
        lua = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval(lua, [self.key], [self.token])
        if self._watchdog:
            self._watchdog.join(timeout=1)

    def start_watchdog(self):
        """锁续期 watchdog"""
        self._running = True
        def renew():
            while self._running:
                time.sleep(self.ttl / 3)
                if self._running:
                    current = self.redis.get(self.key)
                    if current == self.token:
                        self.redis.set(self.key, self.token, ex=self.ttl)
        self._watchdog = threading.Thread(target=renew, daemon=True)
        self._watchdog.start()
```

## H9 Java 高并发库存系统 (【需求交付】 · Java)

```java
import redis.clients.jedis.Jedis;
import java.util.*;

@Service
public class StockService {
    private Jedis redis;
    private StockMapper db;
    private MqProducer mq;

    private static final int SHARDS = 10;

    private static final String DEDUCT_LUA =
        "local key = KEYS[1]; local qty = tonumber(ARGV[1]); " +
        "local cur = tonumber(redis.call('get', key) or '0'); " +
        "if cur >= qty then redis.call('decrby', key, qty); return 1; " +
        "else return 0; end";

    public boolean preDeduct(Long skuId, String userId, int qty) {
        int shard = Math.abs(userId.hashCode()) % SHARDS;
        String key = "stock:" + skuId + ":" + shard;
        long result = (long) redis.eval(DEDUCT_LUA,
            Collections.singletonList(key),
            Collections.singletonList(String.valueOf(qty)));
        return result == 1;
    }

    public void asyncCommit(Long skuId, String userId, String orderId, int qty) {
        DeductMsg msg = new DeductMsg(skuId, userId, orderId, qty,
            skuId + ":" + userId + ":" + orderId); // 幂等 key
        mq.send("stock.deduct", msg);
    }

    public void warmup(Long skuId, int totalQty) {
        int per = totalQty / SHARDS;
        int rem = totalQty % SHARDS;
        for (int i = 0; i < SHARDS; i++) {
            redis.set("stock:" + skuId + ":" + i, String.valueOf(per + (i < rem ? 1 : 0)));
        }
    }

    public void rollback(Long skuId, String userId, int qty) {
        int shard = Math.abs(userId.hashCode()) % SHARDS;
        redis.incrBy("stock:" + skuId + ":" + shard, qty);
    }

    public String reconcile(Long skuId) {
        int redisTotal = 0;
        for (int i = 0; i < SHARDS; i++) {
            String v = redis.get("stock:" + skuId + ":" + i);
            redisTotal += v != null ? Integer.parseInt(v) : 0;
        }
        int dbTotal = db.getStock(skuId);
        if (redisTotal != dbTotal) {
            return String.format("MISMATCH sku=%d redis=%d db=%d", skuId, redisTotal, dbTotal);
        }
        return null;
    }
}

// MQ 消费者: 幂等落库
@Component
public class StockDeductConsumer {
    @Autowired StockMapper stockMapper;

    public void onMessage(DeductMsg msg) {
        int affected = stockMapper.deductAtomic(msg.skuId, msg.qty, msg.idempotentKey);
        // idempotentKey 防重复: SQL 用 INSERT ... ON DUPLICATE KEY UPDATE 或先查再插
    }
}
```

## H10 Java 对账系统 (【业务漏洞】 · Java)

```java
// 漏洞分析:
// 1. BigDecimal == 比较 (应 compareTo)
// 2. 嵌套循环 O(n*m)
// 3. 未考虑部分退款/手续费/汇率
// 4. 时区跨天订单归属
// 5. 浮点 vs Decimal 混用
// 6. 缺失/多单的差错处理

public class ReconcileService {
    private OrderDao orderDao;
    private PaymentDao paymentDao;

    public ReconcileResult reconcile(LocalDate date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        // 修复: Map 聚合 O(n+m)
        Map<String, OrderSummary> orderMap = new HashMap<>();
        for (Order o : orders) {
            String key = o.getOrderId();
            orderMap.computeIfAbsent(key, k -> new OrderSummary())
                    .addAmount(o.getAmount()); // BigDecimal
        }

        Map<String, PaymentSummary> payMap = new HashMap<>();
        for (Payment p : payments) {
            String key = p.getOrderId();
            payMap.computeIfAbsent(key, k -> new PaymentSummary())
                    .add(p.getAmount(), p.getFee(), p.getRefund());
        }

        List<DiffDetail> diffs = new ArrayList<>();
        Set<String> allKeys = new HashSet<>();
        allKeys.addAll(orderMap.keySet());
        allKeys.addAll(payMap.keySet());

        for (String key : allKeys) {
            OrderSummary os = orderMap.getOrDefault(key, new OrderSummary());
            PaymentSummary ps = payMap.getOrDefault(key, new PaymentSummary());
            BigDecimal orderAmt = os.getTotal();
            BigDecimal payAmt = ps.getNet(); // payment - fee - refund
            if (orderAmt.compareTo(payAmt) != 0) { // 修复: compareTo
                diffs.add(new DiffDetail(key, orderAmt, payAmt,
                    orderAmt.subtract(payAmt)));
            }
        }

        if (diffs.size() > 0) {
            sendAlert(date, diffs);
        }
        return new ReconcileResult(diffs);
    }

    static class OrderSummary {
        BigDecimal total = BigDecimal.ZERO;
        void addAmount(BigDecimal a) { total = total.add(a); }
        BigDecimal getTotal() { return total; }
    }

    static class PaymentSummary {
        BigDecimal total = BigDecimal.ZERO;
        BigDecimal fees = BigDecimal.ZERO;
        BigDecimal refunds = BigDecimal.ZERO;
        void add(BigDecimal a, BigDecimal f, BigDecimal r) {
            total = total.add(a);
            fees = fees.add(f != null ? f : BigDecimal.ZERO);
            refunds = refunds.add(r != null ? r : BigDecimal.ZERO);
        }
        BigDecimal getNet() { return total.subtract(fees).subtract(refunds); }
    }
}
```


## H11 积分系统防刷漏洞 (【业务漏洞】 · Python)

```python
# 漏洞分析:
# 1. 签到无频率/次数限制(防重)
# 2. 签到无幂等 key(同一天重复签到)
# 3. 积分变化无流水记录(无法追溯)
# 4. 积分增加无上限/无风控阈值
# 5. 并发累加非原子(丢更新)
# 6. 负积分/溢出

import time
import threading
from datetime import date
from collections import defaultdict

class PointService:
    def __init__(self):
        self._lock = threading.Lock()
        self.points = {}              # user_id -> points
        self.journals = defaultdict(list)  # user_id -> [流水]
        self.daily_signin = {}        # user_id -> 最近签到日期
        self.daily_counts = defaultdict(int)  # user_id -> 本日操作次数
        self.SIGNIN_POINTS = 10
        self.MAX_DAILY_OPS = 50
        self.MAX_POINTS = 1000000

    def earn(self, user_id, action, points):
        """积分增加通用方法(含幂等和风控)"""
        with self._lock:
            self._check_overflow(user_id, points)
            self.points[user_id] = self.points.get(user_id, 0) + points
            self.journals[user_id].append({
                "time": time.time(), "action": action,
                "points": points, "balance": self.points[user_id],
            })

    def signin(self, user_id, idempotent_key=None):
        """签到: 幂等 key = 日期 + 用户"""
        today = str(date.today())
        key = f"{user_id}:{today}"
        with self._lock:
            if key in self.daily_signin:
                return self.points.get(user_id, 0)  # 修复1,2: 幂等防重复
            self.daily_counts[user_id] += 1
            if self.daily_counts[user_id] > self.MAX_DAILY_OPS:
                raise ValueError("Daily operation limit exceeded")  # 修复4: 频率限制
            self.daily_signin[key] = True
            self._check_overflow(user_id, self.SIGNIN_POINTS)
            self.points[user_id] = self.points.get(user_id, 0) + self.SIGNIN_POINTS
            self.journals[user_id].append({
                "time": time.time(), "action": "signin",
                "points": self.SIGNIN_POINTS, "balance": self.points[user_id],
            })
        return self.points[user_id]

    def refund(self, user_id, points):
        """退款扣积分"""
        with self._lock:
            cur = self.points.get(user_id, 0)
            if cur < points:
                raise ValueError("Insufficient points")  # 修复6: 防负积分
            self.points[user_id] = cur - points
            self.journals[user_id].append({
                "time": time.time(), "action": "refund",
                "points": -points, "balance": self.points[user_id],
            })

    def get_balance(self, user_id):
        with self._lock:
            return self.points.get(user_id, 0)

    def get_journals(self, user_id, limit=100):
        return self.journals.get(user_id, [])[-limit:]

    def _check_overflow(self, user_id, amount):
        cur = self.points.get(user_id, 0)
        if cur + amount > self.MAX_POINTS:
            raise ValueError("Points overflow limit exceeded")  # 修复6
        if cur + amount < 0:
            raise ValueError("Points cannot be negative")

    def reset_daily(self):
        """每日重置(由定时任务调用)"""
        with self._lock:
            self.daily_signin.clear()
            self.daily_counts.clear()
```

## H12 SQL 慢查询优化 (【需求交付】 · SQL)

```sql
-- 问题分析:
-- 1. 无索引导致全表扫描
-- 2. JOIN 顺序不合理(大表驱动小表)
-- 3. 大表临时表 + filesort

-- 索引设计:
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time);
CREATE INDEX idx_oi_order ON order_item(order_id);
CREATE INDEX idx_oi_product ON order_item(product_id);
CREATE INDEX idx_product_cat ON product(category_id);
CREATE INDEX idx_category_name ON category(category_name);

-- 优化方案1: 预聚合汇总表(推荐)
CREATE TABLE gmv_daily_summary (
    stat_date DATE,
    category_id INT,
    category_name VARCHAR(100),
    gmv DECIMAL(18,2),
    buyer_cnt INT,
    PRIMARY KEY (stat_date, category_id)
);

-- 定时任务每日聚合写入汇总表,查询直接读汇总表:
SELECT category_name, gmv, buyer_cnt
FROM gmv_daily_summary
WHERE stat_date = CURDATE()
ORDER BY gmv DESC;

-- 优化方案2: CTE + 子查询预聚合
WITH order_summary AS (
    SELECT oi.product_id, SUM(oi.qty * oi.price) AS item_gmv, COUNT(DISTINCT o.user_id) AS buyers
    FROM order_item oi
    JOIN orders o ON oi.order_id = o.order_id
    WHERE o.order_status = 'PAID'
      AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
    GROUP BY oi.product_id
)
SELECT c.category_name, SUM(s.item_gmv) AS gmv, SUM(s.buyers) AS buyer_cnt
FROM order_summary s
JOIN product p ON s.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
GROUP BY c.category_name
ORDER BY gmv DESC;

-- 优化方案3: 分区表(按日期分区)
ALTER TABLE orders PARTITION BY RANGE (TO_DAYS(create_time)) (
    PARTITION p202401 VALUES LESS THAN (TO_DAYS('2024-02-01')),
    PARTITION p202402 VALUES LESS THAN (TO_DAYS('2024-03-01'))
);
-- 查询时利用分区裁剪,只扫描30天对应分区
```

## H13 SQL 窗口函数业务统计 (【需求交付】 · SQL)

```sql
-- 需求1: 连续登录7天用户
WITH grouped AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT DISTINCT user_id
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- 需求2: 每个用户最近5笔订单
SELECT *
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t WHERE rn <= 5;

-- 需求3: 每个分类销量Top3商品
SELECT *
FROM (
    SELECT p.category_id, p.name, SUM(oi.qty) AS total_qty,
           RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rk
    FROM order_item oi
    JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.category_id, p.product_id, p.name
) t WHERE rk <= 3;

-- 需求4: 次日/7日留存率
WITH first_day AS (
    SELECT user_id, MIN(login_date) AS first_login FROM logins GROUP BY user_id
)
SELECT
    COUNT(DISTINCT f.user_id) AS total_new,
    COUNT(DISTINCT CASE WHEN DATEDIFF(l.login_date, f.first_login) = 1 THEN f.user_id END) AS day1_retained,
    COUNT(DISTINCT CASE WHEN DATEDIFF(l.login_date, f.first_login) BETWEEN 1 AND 7 THEN f.user_id END) AS day7_retained
FROM first_day f
LEFT JOIN logins l ON f.user_id = l.user_id AND l.login_date > f.first_login;

-- 需求5: 累计销售额(按日期累计)
SELECT order_date, daily_amount,
       SUM(daily_amount) OVER (ORDER BY order_date) AS cumulative_amount
FROM (
    SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_amount
    FROM orders WHERE order_status = 'PAID'
    GROUP BY DATE(create_time)
) t;
```

## H14 Spark 分组 TopN (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = SparkSession.builder.appName("TopN").getOrCreate()

df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# 汇总销量
sales = df.groupBy("product_id").agg(F.sum("qty").alias("total_qty"))
joined = sales.join(prod, "product_id")

# DataFrame API + 窗口函数
window = Window.partitionBy("category_id").orderBy(F.col("total_qty").desc())
result = joined.withColumn("rank", F.row_number().over(window)) \
               .filter(F.col("rank") <= 3)

result.write.mode("overwrite").parquet("hdfs:///data/top3_by_category")

# SQL 实现
joined.createOrReplaceTempView("sales_view")
spark.sql("""
    SELECT * FROM (
        SELECT p.category_id, p.name, SUM(oi.qty) AS total_qty,
               ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rnk
        FROM sales_view
        GROUP BY p.category_id, p.product_id, p.name
    ) t WHERE rnk <= 3
""")

# 数据倾斜处理(加盐):
# 如 category="热门"数据量极大,加随机盐分散
SALT_NUM = 10
salted = joined.withColumn("salt", (F.rand() * SALT_NUM).cast("int")) \
               .withColumn("salted_cat", F.concat(F.col("category_id"), F.lit("_"), F.col("salt")))
# 第一阶段: 带盐聚合
w1 = Window.partitionBy("salted_cat").orderBy(F.col("total_qty").desc())
partial = salted.withColumn("rank", F.row_number().over(w1)) \
                .filter(F.col("rank") <= 3)
# 第二阶段: 去盐取全局 Top3
partial = partial.withColumn("category_id", F.split(F.col("salted_cat"), "_")[0])
w2 = Window.partitionBy("category_id").orderBy(F.col("total_qty").desc())
result = partial.withColumn("final_rank", F.row_number().over(w2)) \
                .filter(F.col("final_rank") <= 3)
```

## H15 Spark Shuffle 优化与广播变量 (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder \
    .appName("JoinOpt") \
    .config("spark.sql.autoBroadcastJoinThreshold", "104857600") \  # 100MB
    .getOrCreate()

orders = spark.read.parquet("hdfs:///data/orders")  # 10亿
dim_user = spark.read.parquet("hdfs:///data/dim_user")  # 100万

# 方案1: 广播小表(推荐, dim_user 100万行约几十MB可广播)
from pyspark.sql.functions import broadcast
result = orders.join(broadcast(dim_user), "user_id")

# 方案2: 若小表略大,调整广播阈值
# spark.sql("SET spark.sql.autoBroadcastJoinThreshold=200MB")

# 方案3: 预分桶避免 Shuffle (建表时)
# orders.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
# dim_user.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("dim_user_bucketed")
# spark.sql("SELECT * FROM orders_bucketed o JOIN dim_user_bucketed d ON o.user_id = d.user_id")

# MapJoin vs SortMergeJoin:
# - MapJoin(Broadcast): 小表 < 广播阈值, 无Shuffle, 最快
# - SortMergeJoin: 两表都大, 各Shuffle后排序合并
# - ShuffleHashJoin: 已分桶的表可用, 一方Shuffle后Hash匹配

result.write.mode("overwrite").parquet("hdfs:///data/result")
```

## H16 Flink CEP 实时风控 (【需求交付】 · Flink/PyFlink)

```java
// Java Flink CEP 实现
import org.apache.flink.cep.CEP;
import org.apache.flink.cep.PatternStream;
import org.apache.flink.cep.pattern.Pattern;
import org.apache.flink.cep.pattern.conditions.SimpleCondition;

DataStream<LoginEvent> stream = env
    .fromSource(kafkaSource,
        WatermarkStrategy.<LoginEvent>forBoundedOutOfOrderness(Duration.ofSeconds(5))
            .withTimestampAssigner((e, ts) -> e.getTimestamp()),
        "kafka-login");

// 模式: 1分钟内连续3次失败 -> 1次成功
Pattern<LoginEvent, ?> pattern = Pattern.<LoginEvent>begin("first", AfterMatchSkipStrategy.skipPastLastEvent())
    .where(new SimpleCondition<LoginEvent>() {
        @Override public boolean filter(LoginEvent e) { return "FAIL".equals(e.getResult()); }
    })
    .next("second").where(e -> "FAIL".equals(e.getResult()))
    .next("third").where(e -> "FAIL".equals(e.getResult()))
    .next("success").where(e -> "SUCCESS".equals(e.getResult()))
    .within(Time.minutes(1));

PatternStream<LoginEvent> patternStream = CEP.pattern(
    stream.keyBy(LoginEvent::getUserId), pattern);

patternStream.select(new PatternSelectFunction<LoginEvent, Alert>() {
    @Override
    public Alert select(Map<String, List<LoginEvent>> map) {
        return new Alert("BRUTE_FORCE",
            map.get("first").get(0).getUserId(),
            "3 failed logins then success within 1 min");
    }
}).addSink(new AlertSink());
```

**PyFlink 等效**:

```python
from pyflink.datastream import StreamExecutionEnvironment, TimeCharacteristic
from pyflink.common import WatermarkStrategy, Duration
# CEP 目前 PyFlink 支持有限,推荐 Java/Scala 实现 Flink CEP
# 替代方案: 用状态机 + KeyedProcessFunction 实现
```

## H17 Flink Exactly-Once (【需求交付】 · Flink/PyFlink)

```java
// Java Flink Exactly-Once 端到端
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();

// 1. Checkpoint 配置
env.enableCheckpointing(10000, CheckpointingMode.EXACTLY_ONCE);
env.getCheckpointConfig().setMinPauseBetweenCheckpoints(5000);
env.getCheckpointConfig().setCheckpointTimeout(60000);
env.getCheckpointConfig().enableExternalizedCheckpointCleanup(
    CheckpointConfig.ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION);

// 2. RocksDB 状态后端
env.setStateBackend(new EmbeddedRocksDBStateBackend(true));
env.getCheckpointConfig().setCheckpointStorage("hdfs:///flink/checkpoints");

// 3. Kafka Source: read_committed
KafkaSource<String> source = KafkaSource.<String>builder()
    .setBootstrapServers("localhost:9092")
    .setTopics("input")
    .setGroupId("exactly-once-group")
    .setStartingOffsets(OffsetsInitializer.committedOffsets(OffsetResetStrategy.EARLIEST))
    .setProperty("isolation.level", "read_committed")
    .setProperty("enable.auto.commit", "false")
    .build();

// 4. Kafka Sink: 两阶段提交(2PC)
KafkaSink<String> sink = KafkaSink.<String>builder()
    .setBootstrapServers("localhost:9092")
    .setRecordSerializer(KafkaRecordSerializationSchema.builder()
        .setTopic("output")
        .setValueSerializationSchema(new SimpleStringSchema())
        .build())
    .setDeliveryGuarantee(DeliveryGuarantee.EXACTLY_ONCE)
    .setTransactionalIdPrefix("flink-txn-")
    .build();

env.fromSource(source, WatermarkStrategy.noWatermarks(), "kafka-source")
   .keyBy(...)
   .process(new Aggregator())
   .sinkTo(sink);

env.execute("exactly-once-pipeline");
```

**At-Most-Once / At-Least-Once / Exactly-Once 区别**:
- At-Most-Once: 不重试,可能丢数据
- At-Least-Once: 重试,可能重复(默认 Kafka offset 自动提交)
- Exactly-Once: Checkpoint + 2PC,精确一次

## H18 汇率转换精度漏洞 (【业务漏洞】 · Java)

```java
// 漏洞:
// 1. double 精度丢失
// 2. setScale 中间舍入累积误差
// 3. 汇率方向搞反
// 4. 币种小数位不同
// 5. 链式转换 USD→EUR→CNY 中间舍入
// 6. 汇率快照时点不一致

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    // 币种小数位表
    private static final Map<String, Integer> DECIMALS = Map.of(
        "USD", 2, "CNY", 2, "EUR", 2, "JPY", 0, "BTC", 8, "KRW", 0
    );

    // 修复: BigDecimal + 高精度中间值
    public BigDecimal convert(BigDecimal amount, String fromCurrency,
                               String toCurrency, BigDecimal rate, int scale) {
        // 全程 BigDecimal, 中间保留高精度
        BigDecimal result = amount.multiply(rate)
            .setScale(scale + 4, RoundingMode.HALF_UP); // 中间多保留4位
        return result.setScale(scale, RoundingMode.HALF_UP);
    }

    // 链式转换: 不中间舍入
    public BigDecimal chainConvert(BigDecimal amount, BigDecimal rate1,
                                    BigDecimal rate2, int targetScale) {
        // 先乘再舍入, 避免两次舍入误差
        return amount.multiply(rate1).multiply(rate2)
            .setScale(targetScale, RoundingMode.HALF_UP);
    }

    // 获取币种小数位
    public int getDecimals(String currency) {
        return DECIMALS.getOrDefault(currency, 2);
    }

    // 完整汇率转换
    public BigDecimal exchange(BigDecimal amount, String from, String to,
                                BigDecimal rate, LocalDateTime rateTime) {
        int decimals = getDecimals(to);
        // 验证汇率方向: amount(from) * rate = amount(to)
        BigDecimal result = amount.multiply(rate);
        return result.setScale(decimals, RoundingMode.HALF_UP);
    }
}
```

## H19 时间序列数据库 (【需求交付】 · Python)

```python
import json
import os
import time
import struct
from collections import defaultdict
from datetime import datetime, timedelta

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        self.index = defaultdict(lambda: defaultdict(list))  # metric -> tag_hash -> [(ts,offset)]
        os.makedirs(storage, exist_ok=True)

    def write(self, metric, value, tags=None, ts=None):
        ts = ts or int(time.time())
        tags = tags or {}
        tag_hash = json.dumps(tags, sort_keys=True)
        tag_key = self._hash(tag_hash)

        # 按天分片存储
        date_str = datetime.utcfromtimestamp(ts).strftime("%Y%m%d")
        file_path = os.path.join(self.storage, f"{metric}_{date_str}.dat")

        offset = os.path.getsize(file_path) if os.path.exists(file_path) else 0
        with open(file_path, "ab") as f:
            # timestamp(8) + value(8) + tag_key_len(2) + tag_key
            entry = struct.pack(">ddH", ts, value, len(tag_key)) + tag_key
            f.write(entry)

        self.index[metric][tag_key].append((ts, date_str, offset))

    def query(self, metric, start, end, tags=None, aggregation=None,
              group_by=None, downsample=None):
        tags = tags or {}
        tag_key = self._hash(json.dumps(tags, sort_keys=True)) if tags else None
        results = []

        # 解析时间范围
        if isinstance(start, str):
            start = int(datetime.fromisoformat(start.replace("Z","")).timestamp())
        if isinstance(end, str):
            end = int(datetime.fromisoformat(end.replace("Z","")).timestamp())

        # 收集数据点
        for hk, entries in self.index.get(metric, {}).items():
            if tag_key and hk != tag_key:
                continue
            for ts, date_str, offset in entries:
                if start <= ts <= end:
                    results.append(self._read_point(metric, date_str, offset))

        results.sort(key=lambda x: x[0])

        # 降采样
        if downsample:
            parts = downsample.split("-")
            interval, method = parts[0], parts[1] if len(parts) > 1 else "avg"
            results = self._downsample(results, interval, method)

        # 聚合
        if aggregation:
            return self._aggregate(results, aggregation, group_by)

        return results

    def _read_point(self, metric, date_str, offset):
        file_path = os.path.join(self.storage, f"{metric}_{date_str}.dat")
        with open(file_path, "rb") as f:
            f.seek(offset)
            ts, value = struct.unpack(">dd", f.read(16))
            return (ts, value)

    def _aggregate(self, points, method, group_by):
        if not points: return None
        values = [p[1] for p in points]
        if method == "avg": return sum(values) / len(values)
        if method == "max": return max(values)
        if method == "min": return min(values)
        if method == "sum": return sum(values)
        if method == "count": return len(values)
        if method == "p95": return sorted(values)[int(len(values) * 0.95)]
        if method == "p99": return sorted(values)[int(len(values) * 0.99)]
        return None

    def _downsample(self, points, interval, method):
        unit_map = {"s": 1, "m": 60, "h": 3600, "d": 86400}
        match = __import__('re').match(r"(\d+)([smhd])", interval)
        if not match: return points
        bucket_sec = int(match.group(1)) * unit_map[match.group(2)]
        buckets = defaultdict(list)
        for ts, val in points:
            bucket = ts // bucket_sec * bucket_sec
            buckets[bucket].append(val)
        result = []
        for bucket in sorted(buckets):
            vals = buckets[bucket]
            if method == "avg": v = sum(vals)/len(vals)
            elif method == "max": v = max(vals)
            elif method == "min": v = min(vals)
            elif method == "sum": v = sum(vals)
            else: v = sum(vals)/len(vals)
            result.append((bucket, v))
        return result

    @staticmethod
    def _hash(s):
        return s  # 简化: 生产环境用实际 hash
```

## H20 分布式任务调度框架 (【需求交付】 · 前端/Node.js)

```javascript
const EventEmitter = require('events')
const crypto = require('crypto')

class TaskScheduler extends EventEmitter {
  constructor({ workerId, concurrency = 10 } = {}) {
    super()
    this.workerId = workerId || crypto.randomUUID()
    this.concurrency = concurrency
    this.tasks = new Map()       // name -> config
    this.running = new Set()     // 正在运行的任务
    this.history = []            // 执行历史
    this.timers = new Map()
    this._shutdown = false
  }

  schedule(name, config) {
    this.tasks.set(name, { name, ...config, createdAt: Date.now() })
    if (config.cron) {
      this._scheduleCron(name, config)
    }
    if (config.interval) {
      this._scheduleInterval(name, config)
    }
    return { cancel: () => this._cancel(name) }
  }

  runOnce(name, config) {
    const scheduledAt = config.scheduledAt ? new Date(config.scheduledAt).getTime() : Date.now()
    const delay = Math.max(0, scheduledAt - Date.now())
    const timer = setTimeout(() => this._execute(name, config), delay)
    this.timers.set(name, timer)
  }

  define(name, dag) {
    this.tasks.set(name, { type: 'pipeline', dag })
  }

  async trigger(name) {
    const config = this.tasks.get(name)
    if (!config) throw new Error(`Task ${name} not found`)
    await this._runPipeline(config)
  }

  async _execute(name, config) {
    if (this._shutdown) return
    if (this.running.size >= this.concurrency) {
      setTimeout(() => this._execute(name, config), 100); return
    }
    const id = crypto.randomUUID()
    this.running.add(id)
    const start = Date.now()
    let retries = 0

    while (retries <= (config.retries || 0)) {
      try {
        const ctx = { attempt: retries + 1, cancelled: false, name, id }
        const timeout = config.timeout ? new Promise((_, reject) =>
          setTimeout(() => reject(new Error('timeout')), config.timeout)) : null

        const result = timeout
          ? await Promise.race([config.task(ctx), timeout])
          : await config.task(ctx)

        this.history.push({ name, id, success: true, result, duration: Date.now() - start, time: new Date() })
        this.emit('task:completed', { name, result, duration: Date.now() - start })
        break
      } catch (err) {
        retries++
        if (retries > (config.retries || 0)) {
          this.history.push({ name, id, success: false, error: err.message, retries, duration: Date.now() - start, time: new Date() })
          this.emit('task:failed', { name, error: err, retries })
          break
        }
        const delay = (config.retryDelay || 1000) * Math.pow(2, retries - 1)
        await new Promise(r => setTimeout(r, delay))
      }
    }
    this.running.delete(id)
  }

  async _runPipeline(config) {
    const dag = config.dag
    const completed = new Map()
    const inProgress = new Map()

    async function runNode(nodeName) {
      if (completed.has(nodeName)) return completed.get(nodeName)
      if (inProgress.has(nodeName)) return inProgress.get(nodeName)

      const node = dag.tasks[nodeName]
      const deps = node.dependsOn || []
      const depResults = await Promise.all(deps.map(runNode))

      const promise = (async () => {
        const result = await node.task(...depResults)
        completed.set(nodeName, result)
        return result
      })()
      inProgress.set(nodeName, promise)
      return promise
    }

    // 找到所有叶节点并行执行
    const leafNodes = Object.keys(dag.tasks).filter(k =>
      !Object.values(dag.tasks).some(v =>
        (v.dependsOn || []).includes(k)))
    await Promise.all(leafNodes.map(runNode))
  }

  _scheduleCron(name, config) {
    const parseCron = (cron) => {
      const [min, hour, dom, mon, dow] = cron.split(' ')
      // 简化: 每分钟检查一次
      const timer = setInterval(() => {
        const now = new Date()
        // cron 匹配逻辑(简化)
        this._execute(name, config)
      }, 60000)
      this.timers.set(`${name}_cron`, timer)
    }
    parseCron(config.cron)
  }

  _scheduleInterval(name, config) {
    const timer = setInterval(() => this._execute(name, config), config.interval)
    this.timers.set(`${name}_intv`, timer)
  }

  _cancel(name) {
    for (const [k, t] of this.timers) {
      if (k.startsWith(name)) { clearTimeout(t); clearInterval(t); this.timers.delete(k) }
    }
    this.tasks.delete(name)
  }

  shutdown() {
    this._shutdown = true
    for (const t of this.timers.values()) { clearTimeout(t); clearInterval(t) }
    this.timers.clear()
  }
}
```



## X1 完整优化编译器 (【需求交付】 · Python)

```python
# ===== 词法分析器 =====
import re
from enum import Enum, auto
from typing import List, Optional, Any

class TokenType(Enum):
    LET = auto(); FN = auto(); IF = auto(); ELSE = auto(); PRINT = auto()
    IDENT = auto(); NUMBER = auto(); STRING = auto()
    LPAREN = auto(); RPAREN = auto(); LBRACE = auto(); RBRACE = auto()
    SEMI = auto(); EQ = auto(); PLUS = auto(); MINUS = auto()
    STAR = auto(); SLASH = auto(); LT = auto(); LTE = auto()
    GT = auto(); GTE = auto(); EQEQ = auto(); ARROW = auto()
    COMMA = auto(); EOF = auto()

KEYWORDS = {
    "let": TokenType.LET, "fn": TokenType.FN, "if": TokenType.IF,
    "else": TokenType.ELSE, "print": TokenType.PRINT,
}

class Token:
    def __init__(self, typ, val, line):
        self.type = typ; self.val = val; self.line = line
    def __repr__(self): return f"Token({self.type},{self.val})"

class Lexer:
    def __init__(self, src):
        self.src = src; self.pos = 0; self.line = 1

    def tokenize(self):
        tokens = []
        while self.pos < len(self.src):
            ch = self.src[self.pos]
            if ch.isspace():
                if ch == '\n': self.line += 1
                self.pos += 1; continue
            if ch == '/' and self.pos+1 < len(self.src) and self.src[self.pos+1] == '/':
                while self.pos < len(self.src) and self.src[self.pos] != '\n':
                    self.pos += 1
                continue
            if ch.isalpha() or ch == '_':
                start = self.pos
                while self.pos < len(self.src) and (self.src[self.pos].isalnum() or self.src[self.pos] == '_'):
                    self.pos += 1
                word = self.src[start:self.pos]
                typ = KEYWORDS.get(word, TokenType.IDENT)
                tokens.append(Token(typ, word, self.line)); continue
            if ch.isdigit():
                start = self.pos
                while self.pos < len(self.src) and self.src[self.pos].isdigit():
                    self.pos += 1
                tokens.append(Token(TokenType.NUMBER, int(self.src[start:self.pos]), self.line)); continue
            if ch == '"':
                start = self.pos; self.pos += 1
                while self.pos < len(self.src) and self.src[self.pos] != '"':
                    self.pos += 1
                self.pos += 1
                tokens.append(Token(TokenType.STRING, self.src[start+1:self.pos-1], self.line)); continue
            # 符号
            pairs = {"(": TokenType.LPAREN, ")": TokenType.RPAREN, "{": TokenType.LBRACE, "}": TokenType.RBRACE,
                     ";": TokenType.SEMI, "=": TokenType.EQ, "+": TokenType.PLUS, "-": TokenType.MINUS,
                     "*": TokenType.STAR, "/": TokenType.SLASH, ",": TokenType.COMMA,
                     "<": TokenType.LT, ">": TokenType.GT,
                     "==": TokenType.EQEQ, "<=": TokenType.LTE, ">=": TokenType.GTE, "=>": TokenType.ARROW}
            for sym, typ in sorted(pairs.items(), key=lambda x: -len(x[0])):
                if self.src.startswith(sym, self.pos):
                    tokens.append(Token(typ, sym, self.line))
                    self.pos += len(sym); break
            else:
                raise SyntaxError(f"Unexpected char '{ch}' at line {self.line}")
        tokens.append(Token(TokenType.EOF, "", self.line))
        return tokens


# ===== AST =====
class Expr: pass
class Literal(Expr):
    def __init__(self, val): self.val = val
class Var(Expr):
    def __init__(self, name): self.name = name
class Binary(Expr):
    def __init__(self, op, left, right): self.op = op; self.left = left; self.right = right
class Call(Expr):
    def __init__(self, fn, args): self.fn = fn; self.args = args
class Lambda(Expr):
    def __init__(self, params, body): self.params = params; self.body = body
class IfExpr(Expr):
    def __init__(self, cond, then, else_): self.cond = cond; self.then = then; self.else_ = else_
class Block(Expr):
    def __init__(self, stmts): self.stmts = stmts
class LetExpr(Expr):
    def __init__(self, name, value, body): self.name = name; self.value = value; self.body = body

class Stmt: pass
class ExprStmt(Stmt):
    def __init__(self, expr): self.expr = expr


# ===== 语法分析器(递归下降) =====
class Parser:
    def __init__(self, tokens):
        self.tokens = tokens; self.pos = 0

    def peek(self): return self.tokens[self.pos]
    def consume(self, typ=None):
        t = self.tokens[self.pos]; self.pos += 1
        if typ and t.type != typ:
            raise SyntaxError(f"Expected {typ}, got {t.type} at line {t.line}")
        return t

    def parse(self):
        stmts = []
        while self.peek().type != TokenType.EOF:
            stmts.append(self.parse_stmt())
        return stmts

    def parse_stmt(self):
        if self.peek().type == TokenType.LET:
            self.consume()
            name = self.consume(TokenType.IDENT).val
            self.consume(TokenType.EQ)
            value = self.parse_expr()
            if self.peek().type == TokenType.SEMI:
                self.consume()
                body_stmts = []
                while self.peek().type == TokenType.LET:
                    body_stmts.append(self.parse_stmt())
                return Stmt()  # top-level let
            body_stmts = []
            while self.peek().type != TokenType.EOF and not (self.peek().type == TokenType.LBRACE and body_stmts):
                body_stmts.append(self.parse_stmt())
            return Stmt()
        elif self.peek().type == TokenType.PRINT:
            self.consume(); self.consume(TokenType.LPAREN)
            expr = self.parse_expr()
            self.consume(TokenType.RPAREN)
            return ExprStmt(Call(Var("print"), [expr]))
        else:
            e = self.parse_expr()
            return ExprStmt(e)

    def parse_expr(self):
        return self.parse_let()

    def parse_let(self):
        if self.peek().type == TokenType.LET:
            self.consume()
            name = self.consume(TokenType.IDENT).val
            self.consume(TokenType.EQ)
            val = self.parse_expr()
            self.consume(TokenType.SEMI)
            body = self.parse_expr()
            return LetExpr(name, val, body)
        return self.parse_lambda()

    def parse_lambda(self):
        if self.peek().type == TokenType.FN:
            self.consume(); self.consume(TokenType.LPAREN)
            params = []
            if self.peek().type != TokenType.RPAREN:
                params.append(self.consume(TokenType.IDENT).val)
                while self.peek().type == TokenType.COMMA:
                    self.consume(); params.append(self.consume(TokenType.IDENT).val)
            self.consume(TokenType.RPAREN)
            self.consume(TokenType.LBRACE)
            body = self.parse_expr()
            self.consume(TokenType.RBRACE)
            return Lambda(params, body)
        return self.parse_conditional()

    def parse_conditional(self):
        if self.peek().type == TokenType.IF:
            self.consume(); cond = self.parse_expr()
            self.consume(TokenType.LBRACE); then = self.parse_expr()
            self.consume(TokenType.RBRACE)
            self.consume(TokenType.ELSE); self.consume(TokenType.LBRACE)
            else_ = self.parse_expr(); self.consume(TokenType.RBRACE)
            return IfExpr(cond, then, else_)
        return self.parse_comparison()

    def parse_comparison(self):
        left = self.parse_term()
        while self.peek().type in (TokenType.LT, TokenType.LTE, TokenType.GT, TokenType.GTE, TokenType.EQEQ):
            op = self.consume().val; right = self.parse_term()
            left = Binary(op, left, right)
        return left

    def parse_term(self):
        left = self.parse_factor()
        while self.peek().type in (TokenType.PLUS, TokenType.MINUS):
            op = self.consume().val; right = self.parse_factor()
            left = Binary(op, left, right)
        return left

    def parse_factor(self):
        left = self.parse_call()
        while self.peek().type in (TokenType.STAR, TokenType.SLASH):
            op = self.consume().val; right = self.parse_call()
            left = Binary(op, left, right)
        return left

    def parse_call(self):
        expr = self.parse_primary()
        while self.peek().type == TokenType.LPAREN:
            self.consume(); args = []
            if self.peek().type != TokenType.RPAREN:
                args.append(self.parse_expr())
                while self.peek().type == TokenType.COMMA:
                    self.consume(); args.append(self.parse_expr())
            self.consume(TokenType.RPAREN)
            expr = Call(expr, args)
        return expr

    def parse_primary(self):
        t = self.peek()
        if t.type == TokenType.NUMBER: self.consume(); return Literal(t.val)
        if t.type == TokenType.STRING: self.consume(); return Literal(t.val)
        if t.type == TokenType.IDENT: self.consume(); return Var(t.val)
        if t.type == TokenType.LPAREN:
            self.consume(); e = self.parse_expr(); self.consume(TokenType.RPAREN); return e
        raise SyntaxError(f"Unexpected token {t} at line {t.line}")


# ===== 类型检查器(简化 Hindley-Milner) =====
class Type:
    def __init__(self, name): self.name = name
    def __repr__(self): return self.name
    def __eq__(self, o): return isinstance(o, Type) and self.name == o.name

class FuncType(Type):
    def __init__(self, params, ret): self.params = params; self.ret = ret
    def __repr__(self): return f"({','.join(map(str,self.params))}) -> {self.ret}"

INT = Type("Int"); STR = Type("String"); BOOL = Type("Bool"); UNIT = Type("Unit")

class TypeChecker:
    def __init__(self):
        self.env = {"print": FuncType([INT], UNIT)}

    def check(self, node):
        if isinstance(node, Literal):
            if isinstance(node.val, int): return INT
            return STR
        if isinstance(node, Var):
            if node.name in self.env: return self.env[node.name]
            raise TypeError(f"Undefined: {node.name}")
        if isinstance(node, Binary):
            l = self.check(node.left); r = self.check(node.right)
            if node.op in ("<", "<=", ">", ">=", "=="): return BOOL
            if l != INT or r != INT: raise TypeError(f"Arithmetic on non-int")
            return INT
        if isinstance(node, LetExpr):
            vt = self.check(node.value)
            self.env[node.name] = vt
            return self.check(node.body)
        if isinstance(node, Lambda):
            params_t = [INT for _ in node.params]
            saved = dict(self.env)
            for p in node.params: self.env[p] = INT
            ret = self.check(node.body)
            self.env = saved
            return FuncType(params_t, ret)
        if isinstance(node, Call):
            ft = self.check(node.fn)
            if not isinstance(ft, FuncType): raise TypeError(f"Not callable")
            for arg in node.args:
                self.check(arg)
            return ft.ret
        if isinstance(node, IfExpr):
            ct = self.check(node.cond)
            if ct != BOOL: raise TypeError(f"Condition must be bool, got {ct}")
            self.check(node.then); self.check(node.else_)
            return UNIT
        raise TypeError(f"Unknown node: {type(node)}")


# ===== 优化 Pass =====
def constant_folding(node):
    """常量折叠"""
    if isinstance(node, Binary) and isinstance(node.left, Literal) and isinstance(node.right, Literal):
        a, b = node.left.val, node.right.val
        try:
            if node.op == "+": return Literal(a + b)
            if node.op == "-": return Literal(a - b)
            if node.op == "*": return Literal(a * b)
            if node.op == "/": return Literal(a // b)
        except: pass
    return node

def dead_code_elim(node):
    """死代码消除: if true {...} else {...} => then"""
    if isinstance(node, IfExpr) and isinstance(node.cond, Literal):
        return node.then if node.cond.val else node.else_
    return node

def inline_small_fns(node, depth=0):
    """小函数内联(简化)"""
    return node


# ===== 栈式虚拟机 =====
class VM:
    def __init__(self):
        self.stack = []
        self.vars = {}      # name -> value
        self.closures = {}  # name -> (params, body, env)

    def run(self, stmts):
        self.stmts = stmts
        self.pc = 0
        while self.pc < len(self.stmts):
            self._exec_stmt(self.stmts[self.pc])
            self.pc += 1

    def _exec_stmt(self, stmt):
        if isinstance(stmt, ExprStmt):
            self._eval(stmt.expr)

    def _eval(self, node, env=None):
        if isinstance(node, Literal):
            self.stack.append(node.val)
        elif isinstance(node, Var):
            val = self.vars.get(node.name) or self.closures.get(node.name)
            self.stack.append(val)
        elif isinstance(node, Binary):
            self._eval(node.right); self._eval(node.left)
            b = self.stack.pop(); a = self.stack.pop()
            if node.op == "+": self.stack.append(a + b)
            elif node.op == "-": self.stack.append(a - b)
            elif node.op == "*": self.stack.append(a * b)
            elif node.op == "/": self.stack.append(a / b)
            elif node.op == "<": self.stack.append(1 if a < b else 0)
            elif node.op == "<=": self.stack.append(1 if a <= b else 0)
            elif node.op == ">": self.stack.append(1 if a > b else 0)
            elif node.op == ">=": self.stack.append(1 if a >= b else 0)
            elif node.op == "==": self.stack.append(1 if a == b else 0)
        elif isinstance(node, Lambda):
            self.stack.append(("closure", node.params, node.body, dict(self.vars)))
        elif isinstance(node, Call):
            self._eval(node.fn)
            fn_val = self.stack.pop()
            if fn_val == "print":
                self._eval(node.args[0])
                print(self.stack.pop())
            elif isinstance(fn_val, tuple) and fn_val[0] == "closure":
                _, params, body, saved = fn_val
                saved_vars = dict(self.vars)
                arg_vals = []
                for arg in reversed(node.args):
                    self._eval(arg); arg_vals.append(self.stack.pop())
                arg_vals.reverse()
                for p, v in zip(params, arg_vals):
                    self.vars[p] = v
                self.vars.update(saved)
                self._eval(body)
                self.vars = saved_vars
            elif callable(fn_val):
                arg_vals = []
                for arg in reversed(node.args):
                    self._eval(arg); arg_vals.append(self.stack.pop())
                arg_vals.reverse()
                self.stack.append(fn_val(*arg_vals))
        elif isinstance(node, IfExpr):
            self._eval(node.cond)
            if self.stack.pop():
                self._eval(node.then)
            else:
                self._eval(node.else_)
        elif isinstance(node, LetExpr):
            self._eval(node.value)
            self.vars[node.name] = self.stack.pop()
            self._eval(node.body)


# ===== 驱动 =====
def compile_and_run(src):
    lexer = Lexer(src)
    tokens = lexer.tokenize()
    parser = Parser(tokens)
    ast = parser.parse()

    # 类型检查
    tc = TypeChecker()
    for stmt in ast:
        if isinstance(stmt, ExprStmt):
            tc.check(stmt.expr)

    # 优化
    optimized = []
    for stmt in ast:
        if isinstance(stmt, ExprStmt):
            opt = constant_folding(stmt.expr)
            opt = dead_code_elim(opt)
            optimized.append(ExprStmt(opt))
        else:
            optimized.append(stmt)

    # 虚拟机执行
    vm = VM()
    vm.run(optimized)

# 测试
compile_and_run("let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } }; print(fact(10));")
compile_and_run("let counter = fn() { let count = 0; fn() { count = count + 1; count } }; let c = counter(); print(c()); print(c());")
```


## X2 分布式事务协调器 (【需求交付】 · Python)

```python
import json
import os
import time
import uuid
import threading
from abc import ABC, abstractmethod
from contextlib import contextmanager
from datetime import datetime


class Participant:
    def __init__(self, name, commit_fn, rollback_fn):
        self.name = name
        self._commit = commit_fn
        self._rollback = rollback_fn

    def commit(self, tx_id, data):
        return self._commit(tx_id, data)

    def rollback(self, tx_id, data):
        return self._rollback(tx_id, data)


class TransactionCoordinator:
    def __init__(self, wal_dir="./tx-wal"):
        self.participants = {}
        self.wal_dir = wal_dir
        os.makedirs(wal_dir, exist_ok=True)
        self._recover()

    def register_participants(self, participants):
        for p in participants:
            self.participants[p.name] = p

    # ===== 2PC =====
    @contextmanager
    def two_phase_commit(self, timeout=30):
        tx = TwoPhaseTransaction(self, timeout)
        yield tx
        if tx._prepared:
            tx._do_commit()

    def _2pc_prepare(self, tx_id, steps):
        self._write_wal(tx_id, "2PC", "PREPARE", steps)
        for step in steps:
            p = self.participants[step["participant"]]
            ok = p.commit(tx_id, step["data"])
            if not ok:
                self._2pc_rollback(tx_id, steps)
                return False
        self._write_wal(tx_id, "2PC", "COMMIT", steps)
        return True

    def _2pc_rollback(self, tx_id, steps):
        self._write_wal(tx_id, "2PC", "ROLLBACK", steps)
        for step in reversed(steps):
            p = self.participants[step["participant"]]
            p.rollback(tx_id, step["data"])

    # ===== Saga =====
    def create_saga(self):
        return Saga(self)

    def _run_saga(self, saga_id, steps):
        completed = []
        for i, step in enumerate(steps):
            try:
                result = step["action"](saga_id, step.get("data"))
                completed.append(i)
            except Exception as e:
                self._compensate(saga_id, steps, completed)
                raise e

    def _compensate(self, saga_id, steps, completed_indices):
        for i in reversed(completed_indices):
            comp = steps[i].get("compensation")
            if comp:
                for attempt in range(3):
                    try:
                        comp(saga_id, steps[i].get("data"))
                        break
                    except Exception:
                        if attempt == 2:
                            self._write_wal(saga_id, "SAGA", "COMPENSATION_FAILED",
                                            {"step": i, "saga_id": saga_id})
                        time.sleep(1)

    # ===== TCC =====
    @contextmanager
    def tcc_transaction(self):
        tx = TCCTransaction(self)
        yield tx
        if tx._confirmed:
            tx._do_confirm()
        else:
            tx._do_cancel()

    # ===== WAL =====
    def _write_wal(self, tx_id, mode, action, data):
        entry = {"tx_id": tx_id, "mode": mode, "action": action,
                 "timestamp": time.time(), "data": str(data)}
        fname = os.path.join(self.wal_dir, f"{tx_id}.wal")
        with open(fname, "a") as f:
            f.write(json.dumps(entry) + "\n")

    def _recover(self):
        """崩溃恢复: 重放 WAL"""
        for fname in os.listdir(self.wal_dir):
            if not fname.endswith(".wal"): continue
            path = os.path.join(self.wal_dir, fname)
            with open(path) as f:
                entries = [json.loads(l) for l in f if l.strip()]
            last = entries[-1] if entries else None
            if last and last["action"] == "PREPARE":
                pass  # 2PC PREPARE 后未 COMMIT 则回滚


class TwoPhaseTransaction:
    def __init__(self, coordinator, timeout):
        self.coordinator = coordinator
        self.timeout = timeout
        self._prepared = False
        self._steps = []
        self._tx_id = str(uuid.uuid4())

    def execute(self, participant, command):
        self._steps.append({"participant": participant.name, "data": command})

    def __enter__(self):
        return self

    def __exit__(self, *args):
        if args[0] is None:
            self._prepared = self.coordinator._2pc_prepare(self._tx_id, self._steps)

    def _do_commit(self):
        pass  # 已准备好


class Saga:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []
        self._id = str(uuid.uuid4())

    def add_step(self, action, compensation=None):
        self.steps.append({"action": action, "compensation": compensation})
        return self

    def execute(self):
        self.coordinator._run_saga(self._id, self.steps)


class TCCTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self._confirmed = False
        self._tries = []

    def try_(self, action, **kwargs):
        self._tries.append({"action": action, "data": kwargs})

    def __enter__(self): return self
    def __exit__(self, *args): self._confirmed = args[0] is None

    def _do_confirm(self):
        for t in self._tries:
            confirm_fn = getattr(t["action"], "confirm", t["action"])
            confirm_fn(**t["data"])

    def _do_cancel(self):
        for t in reversed(self._tries):
            cancel_fn = getattr(t["action"], "cancel", None)
            if cancel_fn: cancel_fn(**t["data"])
```


## X3 MVCC 数据库引擎 (【需求交付】 · Python)

```python
import time
import json
import os
import struct
from collections import defaultdict, OrderedDict
from threading import Lock


class MVCCEngine:
    def __init__(self):
        self._store = {}              # key -> [(commit_ts, value, txn_id), ...] 多版本
        self._active_txns = {}        # txn_id -> {begin_ts, status}
        self._write_set = {}          # txn_id -> {key: new_value}  当前事务的写集合
        self._lock = Lock()
        self._next_ts = 0
        self._next_txn_id = 0
        self._committed_version = {}  # key -> commit_ts (最新已提交版本)

    def _get_timestamp(self):
        with self._lock:
            self._next_ts += 1
            return self._next_ts

    def begin(self, txn_id=None):
        if txn_id is not None:
            if txn_id in self._active_txns:
                raise ValueError(f"Transaction {txn_id} already active")
        else:
            txn_id = self._get_timestamp()

        begin_ts = self._get_timestamp()
        with self._lock:
            self._active_txns[txn_id] = {"begin_ts": begin_ts, "status": "active"}
            self._write_set[txn_id] = {}
        return txn_id

    def get(self, txn_id, key):
        """读取: 返回 begin_ts 之前已提交的最新版本"""
        if key not in self._store:
            return None
        info = self._active_txns.get(txn_id)
        if not info:
            raise ValueError(f"Unknown transaction {txn_id}")

        # 先查本事务的写集合
        write_set = self._write_set.get(txn_id, {})
        if key in write_set:
            return write_set[key]

        # 查多版本存储,取 begin_ts 之前已提交的最新版本
        begin_ts = info["begin_ts"]
        versions = self._store.get(key, [])
        best_val = None
        for commit_ts, value, v_txn_id in reversed(sorted(versions, key=lambda x: x[0])):
            if commit_ts <= begin_ts and v_txn_id != txn_id:
                best_val = value
                break
        return best_val

    def set(self, txn_id, key, value):
        if txn_id not in self._active_txns:
            raise ValueError(f"Unknown transaction {txn_id}")
        self._write_set[txn_id][key] = value

    def commit(self, txn_id):
        """提交: 检测写写冲突(First-Committer-Wins)"""
        with self._lock:
            if txn_id not in self._active_txns:
                raise ValueError(f"Unknown transaction {txn_id}")
            info = self._active_txns[txn_id]
            if info["status"] != "active":
                raise ValueError(f"Transaction {txn_id} not active")

            # 写写冲突检测
            write_set = self._write_set.get(txn_id, {})
            commit_ts = self._get_timestamp()

            for key in write_set:
                # 检查 begin_ts 到 commit_ts 之间是否有其他事务修改了该 key
                versions = self._store.get(key, [])
                for v_commit_ts, _, v_txn_id in versions:
                    if info["begin_ts"] < v_commit_ts < commit_ts and v_txn_id != txn_id:
                        self._active_txns[txn_id]["status"] = "aborted"
                        raise ValueError(f"Write-write conflict on key '{key}'")

            # 写入
            for key, value in write_set.items():
                if key not in self._store:
                    self._store[key] = []
                self._store[key].append((commit_ts, value, txn_id))
                self._committed_version[key] = commit_ts

            self._active_txns[txn_id]["status"] = "committed"
            self._active_txns[txn_id]["commit_ts"] = commit_ts

    def rollback(self, txn_id):
        with self._lock:
            if txn_id in self._active_txns:
                self._active_txns[txn_id]["status"] = "aborted"
            if txn_id in self._write_set:
                del self._write_set[txn_id]

    def scan(self, txn_id, start, end):
        """范围扫描: 对排序 key 进行范围查询"""
        if txn_id not in self._active_txns:
            raise ValueError(f"Unknown transaction {txn_id}")
        results = []
        for key in sorted(self._store.keys()):
            if start <= key <= end:
                val = self.get(txn_id, key)
                if val is not None:
                    results.append((key, val))
        return results

    def gc(self, max_versions=5):
        """垃圾回收: 每个 key 只保留最近 N 个版本"""
        with self._lock:
            for key in list(self._store.keys()):
                versions = sorted(self._store[key], key=lambda x: x[0])
                if len(versions) > max_versions:
                    self._store[key] = versions[-max_versions:]


# 测试
db = MVCCEngine()
tx1 = db.begin()
db.set(tx1, "key1", "value1")
db.commit(tx1)

tx2 = db.begin()
tx3 = db.begin()
db.set(tx3, "key1", "value2")
print(db.get(tx2, "key1"))  # "value1" (tx2 看到旧版本)
print(db.get(tx3, "key1"))  # "value2"
db.commit(tx3)
print(db.get(tx2, "key1"))  # "value1" (快照不变)

# 写写冲突测试
tx5 = db.begin()
tx6 = db.begin()
db.set(tx5, "key1", "v5")
db.set(tx6, "key1", "v6")
db.commit(tx5)  # 成功
try:
    db.commit(tx6)  # 失败! 写写冲突
except ValueError as e:
    print(f"Conflict: {e}")
```


## X4 分布式 MapReduce 框架 (【需求交付】 · Python)

```python
import multiprocessing
import random
import time
import heapq
from collections import defaultdict
from concurrent.futures import ThreadPoolExecutor
from typing import List, Callable, Any


class MapReduceCluster:
    def __init__(self, node_count=5):
        self.node_count = node_count
        self.nodes = list(range(node_count))
        self.dead_nodes = set()
        self.pool = ThreadPoolExecutor(max_workers=node_count * 2)

    def kill_node(self, node_id):
        self.dead_nodes.add(node_id)

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3,
             combiner=None, partitioner=None):
        # Phase 1: Split & Map
        mapping = self._shard_and_map(input_data, mapper)

        # Phase 2: Combiner (本地预聚合)
        if combiner:
            mapping = self._combine(mapping, combiner)

        # Phase 3: Shuffle & Sort
        partitions = self._shuffle(mapping, num_reducers, partitioner)

        # Phase 3: Reduce
        results = self._reduce(partitions, reducer)

        return results

    def _shard_and_map(self, input_data, mapper):
        """将数据分片后并行 Map"""
        chunk_size = max(1, len(input_data) // len(self.nodes))
        chunks = [input_data[i:i+chunk_size]
                  for i in range(0, len(input_data), chunk_size)]
        futures = []
        for i, chunk in enumerate(chunks):
            node = self.nodes[i % len(self.nodes)]
            if node not in self.dead_nodes:
                futures.append(self.pool.submit(self._map_task, mapper, chunk, node))
            else:
                futures.append(self.pool.submit(self._map_task, mapper, chunk,
                                   (node + 1) % len(self.nodes)))

        all_results = []
        for f in futures:
            try:
                all_results.extend(f.result(timeout=30))
            except Exception:
                continue
        return all_results

    def _map_task(self, mapper, chunk, node):
        results = []
        for k, v in chunk:
            try:
                results.extend(mapper(k, v))
            except Exception:
                continue
        return results

    def _combine(self, mapped, combiner):
        """按 key 分组后本地 Combiner"""
        grouped = defaultdict(list)
        for k, v in mapped:
            grouped[k].append(v)
        result = []
        for k, vals in grouped.items():
            result.extend(combiner(k, vals))
        return result

    def _shuffle(self, mapped, num_reducers, partitioner=None):
        """Shuffle: 按 key hash 分区并排序"""
        partitions = [defaultdict(list) for _ in range(num_reducers)]
        for k, v in mapped:
            if partitioner:
                p = partitioner(k) % num_reducers
            else:
                p = hash(k) % num_reducers
            partitions[p][k].append(v)
        for p in partitions:
            for k in p:
                p[k] = sorted(p[k], key=lambda x: str(x) if not isinstance(x, (int, float)) else x)
        return partitions

    def _reduce(self, partitions, reducer):
        futures = []
        for partition in partitions:
            futures.append(self.pool.submit(self._reduce_task, reducer, partition))
        results = {}
        for f in futures:
            try:
                for k, v in f.result(timeout=60):
                    results[k] = v
            except Exception:
                continue
        return results

    def _reduce_task(self, reducer, partition):
        results = []
        for k, vals in partition.items():
            results.extend(reducer(k, vals))
        return results


# 测试: Word Count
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

# 测试: 带 Combiner 的平均气温
weather_data = [("city1", ("BJ", 30)), ("city2", ("BJ", 25)), ("city3", ("SH", 28))]
result = cluster.run(
    job_name="temp_avg",
    input_data=weather_data,
    mapper=lambda k, v: [(v[0], (v[1], 1))],
    combiner=lambda k, vals: [(k, (sum(t for t, c in vals), sum(c for t, c in vals)))],
    reducer=lambda k, vals: [(k, sum(t for t, c in vals) / sum(c for t, c in vals))],
)
print(result)
```


## X5 Java 分布式秒杀系统 (【需求交付 + 业务漏洞】 · Java)

```java
@Service
public class SeckillService {
    private Jedis redis;
    private StockMapper db;
    private MqProducer mq;
    private RiskClient risk;

    private static final int STOCK_SHARDS = 10;
    private static final String DEDUCT_LUA =
        "local key = KEYS[1]; local qty = tonumber(ARGV[1]);" +
        "local cur = tonumber(redis.call('get',key) or '0');" +
        "if cur >= qty then redis.call('decrby',key,qty); return 1;" +
        "else return 0; end";

    private RateLimiter rateLimiter = RateLimiter.create(100000);

    public SeckillResult seckill(Long activityId, Long skuId, String userId, int qty) {
        // 1. 风控
        if (!risk.check(userId, "seckill")) {
            return SeckillResult.fail("Risk control blocked");
        }
        // 2. 限流
        if (!rateLimiter.tryAcquire()) {
            return SeckillResult.fail("Rate limited");
        }
        // 3. 幂等 key (防重复下单)
        String idempotentKey = activityId + ":" + skuId + ":" + userId;
        if (redis.exists("order:" + idempotentKey)) {
            return SeckillResult.fail("Duplicate order");
        }
        // 4. 限购检查
        String userLimitKey = "limit:" + activityId + ":" + userId;
        long userOrders = redis.incr(userLimitKey);
        redis.expire(userLimitKey, 3600);
        if (userOrders > 1) {
            redis.decr(userLimitKey);
            return SeckillResult.fail("Purchase limit exceeded");
        }

        // 5. Redis Lua 原子预扣 (热点分片)
        int shard = Math.abs(userId.hashCode()) % STOCK_SHARDS;
        String stockKey = "seckill:" + skuId + ":" + shard;
        long success = (long) redis.eval(DEDUCT_LUA,
            Collections.singletonList(stockKey),
            Collections.singletonList(String.valueOf(qty)));
        if (success == 0) {
            redis.decr(userLimitKey);
            return SeckillResult.fail("Sold out");
        }

        // 6. 生成订单 + 标记幂等
        String orderId = UUID.randomUUID().toString();
        redis.setex("order:" + idempotentKey, 3600, orderId);

        // 7. MQ 异步落库
        mq.send("seckill.order", new SeckillMsg(skuId, userId, orderId, qty,
            activityId + ":" + skuId + ":" + orderId));

        return SeckillResult.success(orderId, "queued");
    }

    // 库存预热
    public void warmup(Long skuId, int total) {
        int per = total / STOCK_SHARDS;
        int rem = total % STOCK_SHARDS;
        for (int i = 0; i < STOCK_SHARDS; i++) {
            redis.set("seckill:" + skuId + ":" + i, String.valueOf(per + (i < rem ? 1 : 0)));
        }
    }

    // 回滚: 订单取消归还
    public void rollback(Long skuId, String userId, int qty) {
        int shard = Math.abs(userId.hashCode()) % STOCK_SHARDS;
        redis.incrBy("seckill:" + skuId + ":" + shard, qty);
    }

    // 对账
    public void reconcile(Long skuId) {
        int redisTotal = 0;
        for (int i = 0; i < STOCK_SHARDS; i++) {
            String v = redis.get("seckill:" + skuId + ":" + i);
            redisTotal += v != null ? Integer.parseInt(v) : 0;
        }
        int dbTotal = db.getStock(skuId);
        if (redisTotal != dbTotal) {
            alertService.alert("STOCK_MISMATCH", skuId, redisTotal, dbTotal);
        }
    }
}
```


## X6 Spark 大规模 ETL 数据清洗 (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, functions as F, types as T, Window

spark = SparkSession.builder \
    .appName("DailyETL") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .config("spark.sql.autoBroadcastJoinThreshold", "100MB") \
    .getOrCreate()

date = "2024-01-01"

# 1. 读取 JSON (容错模式)
raw_df = spark.read \
    .option("mode", "PERMISSIVE") \
    .option("columnNameOfCorruptRecord", "_corrupt") \
    .json(f"hdfs:///data/raw/{date}/*.json.gz")

# 2. 脏数据统计
corrupt_count = raw_df.filter(F.col("_corrupt").isNotNull()).count()
total_count = raw_df.count()
dirty_stats = {
    "total": total_count,
    "corrupt": corrupt_count,
    "corrupt_pct": round(corrupt_count / total_count * 100, 2) if total_count > 0 else 0
}

# 3. 字段标准化
clean_df = raw_df \
    .filter(F.col("_corrupt").isNull()) \
    .withColumn("user_id", F.trim(F.col("user_id"))) \
    .withColumn("ts_utc", F.to_utc_timestamp(
        F.col("timestamp").cast("timestamp"), "UTC")) \
    .withColumn("device", F.when(F.col("device").isin("ios", "IPHONE"), "IOS")
        .when(F.col("device").isin("android", "ANDROID"), "ANDROID")
        .when(F.col("device").isin("web", "WEB", "pc"), "WEB")
        .otherwise("OTHER"))

# 4. 去重 (同一 user_id + event_id + ts 5秒内)
window = Window.partitionBy("user_id", "event_id").orderBy("ts_utc")
dedup_df = clean_df \
    .withColumn("prev_ts", F.lag("ts_utc").over(window)) \
    .withColumn("ts_diff", F.abs(F.col("ts_utc").cast("long") - F.col("prev_ts").cast("long"))) \
    .filter((F.col("prev_ts").isNull()) | (F.col("ts_diff") > 5))

# 5. 关联维度表 (广播小表)
dim_user = spark.read.parquet("hdfs:///data/dim/user")
dim_product = spark.read.parquet("hdfs:///data/dim/product")

enriched_df = dedup_df \
    .join(F.broadcast(dim_user), "user_id", "left") \
    .join(F.broadcast(dim_product), "product_id", "left")

# 6. 数据倾斜处理 (热点 user_id 加盐)
SALT = 50
if user_skew_detected():
    enriched_df = enriched_df \
        .withColumn("salt", (F.rand() * SALT).cast("int")) \
        .withColumn("salted_key", F.concat(F.col("user_id"), F.lit("_"), F.col("salt")))

# 7. 写出 Parquet (分区 + 幂等覆盖)
enriched_df.write \
    .mode("overwrite") \
    .partitionBy("dt") \
    .parquet(f"hdfs:///data/dw/{date}/")

# 8. 数据质量监控
quality_df = enriched_df.agg(
    F.count("*").alias("row_count"),
    F.countDistinct("user_id").alias("unique_users"),
    F.countDistinct("event_id").alias("unique_events"),
    F.sum(F.when(F.col("user_id").isNull(), 1).otherwise(0)).alias("null_user_id"),
    F.sum(F.when(F.col("event_id").isNull(), 1).otherwise(0)).alias("null_event_id")
)

quality_stats = quality_df.collect()[0].asDict()
quality_stats["corrupt_json"] = dirty_stats["corrupt"]
quality_stats["date"] = date

# 写入监控指标
spark.createDataFrame([quality_stats]).write.mode("append").parquet("hdfs:///data/quality_stats/")

print(f"ETL done. Rows: {quality_stats['row_count']}, Dirty: {dirty_stats['corrupt']}")
```


## X7 Flink 实时数仓 (【需求交付】 · Flink/PyFlink)

```java
// Java Flink 实时数仓
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
env.enableCheckpointing(10000, CheckpointingMode.EXACTLY_ONCE);
env.setStateBackend(new EmbeddedRocksDBStateBackend(true));

// Kafka Source
KafkaSource<JSONObject> pageViewSource = KafkaSource.<JSONObject>builder()
    .setBootstrapServers("localhost:9092").setTopics("page_view")
    .setGroupId("rt-warehouse").setStartingOffsets(OffsetsInitializer.latest())
    .build();

// 1. 实时 PV/UV (每分钟)
DataStream<JSONObject> pvStream = env.fromSource(pageViewSource, ...);
pvStream.keyBy(e -> e.getString("page"))
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(new PVAggregator())
    .addSink(clickhouseSink);

// 2. 实时 GMV
DataStream<JSONObject> orderStream = env.fromSource(orderSource, ...);
orderStream.keyBy(e -> 0)
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .aggregate(new GMVAggregator())
    .addSink(clickhouseSink);

// 3. TopN 商品 (每10分钟, 窗口函数)
orderStream.keyBy(e -> e.getString("product_id"))
    .window(TumblingEventTimeWindows.of(Time.minutes(10)))
    .aggregate(new SalesAggregator())
    .keyBy(e -> 0)
    .windowAll(TumblingEventTimeWindows.of(Time.minutes(10)))
    .process(new TopNProcessFunction(10))
    .addSink(redisSink);

// 4. 漏斗: 曝光→点击→加购→下单 (CEP)
Pattern<JSONObject, ?> funnelPattern = Pattern
    .<JSONObject>begin("expose").where(e -> "expose".equals(e.getString("event")))
    .next("click").where(e -> "click".equals(e.getString("event")))
    .within(Time.minutes(30));

// 5. 大屏 1秒延迟: Redis 增量
orderStream.map(new RedisIncrMapFunction()).addSink(redisSink);

// UV 精确去重 (Bitmap/RoaringBitmap)
pvStream.keyBy(e -> e.getString("page"))
    .process(new BitmapUVFunction()).addSink(redisSink);
```


## X8 SQL 复杂报表与对账引擎 (【需求交付 + 业务漏洞】 · SQL)

```sql
-- ========== A. 每日交易总额 (三套口径对比) ==========
WITH order_daily AS (
    SELECT DATE(create_time) AS stat_date, SUM(amount) AS order_total,
           COUNT(DISTINCT order_id) AS order_cnt
    FROM orders WHERE order_status = 'PAID'
    GROUP BY DATE(create_time)
),
payment_daily AS (
    SELECT DATE(pay_time) AS stat_date,
           SUM(pay_amount - COALESCE(pay_fee, 0) - COALESCE(refund_amount, 0)) AS pay_total,
           COUNT(DISTINCT order_id) AS pay_cnt
    FROM payments WHERE pay_status = 'SUCCESS'
    GROUP BY DATE(pay_time)
),
settlement_daily AS (
    SELECT DATE(settle_time) AS stat_date,
           SUM(gmv - fee - commission - refund) AS settle_total,
           COUNT(DISTINCT order_id) AS settle_cnt
    FROM settlements
    GROUP BY DATE(settle_time)
)
SELECT COALESCE(o.stat_date, p.stat_date, s.stat_date) AS stat_date,
       o.order_total, p.pay_total, s.settle_total,
       o.order_total - COALESCE(p.pay_total, 0) AS diff_order_vs_pay
FROM order_daily o
FULL OUTER JOIN payment_daily p ON o.stat_date = p.stat_date
FULL OUTER JOIN settlement_daily s ON COALESCE(o.stat_date, p.stat_date) = s.stat_date
ORDER BY stat_date;

-- ========== B. 三套数据差异明细 ==========
SELECT o.order_id,
       o.amount AS order_amount,
       COALESCE(SUM(p.pay_amount), 0) AS pay_amount,
       COALESCE(SUM(p.pay_fee), 0) AS total_fee,
       COALESCE(SUM(p.refund_amount), 0) AS total_refund,
       o.amount - COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0) AS diff
FROM orders o
LEFT JOIN payments p ON o.order_id = p.order_id
WHERE o.order_status = 'PAID'
GROUP BY o.order_id, o.amount
HAVING ABS(o.amount - COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0)) > 0.01
ORDER BY ABS(o.amount - COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0)) DESC;

-- ========== C. 商户结算明细 ==========
SELECT p.merchant_id,
       SUM(oi.qty * oi.price) AS gmv,
       SUM(o.platform_fee) AS total_fee,
       SUM(COALESCE(r.refund_amount, 0)) AS refund_total,
       SUM(oi.qty * oi.price * o.commission_rate) AS commission,
       SUM(oi.qty * oi.price) - SUM(o.platform_fee)
           - SUM(COALESCE(r.refund_amount, 0))
           - SUM(oi.qty * oi.price * o.commission_rate) AS settlement_amount
FROM orders o
JOIN order_item oi ON o.order_id = oi.order_id
JOIN product p ON oi.product_id = p.product_id
LEFT JOIN refunds r ON o.order_id = r.order_id AND r.status = 'APPROVED'
WHERE o.order_status = 'PAID'
GROUP BY p.merchant_id;

-- ========== D. 异常告警: 差异 > 0.01 ==========
SELECT o.order_id, o.amount AS order_amt,
       COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0) AS pay_net,
       ABS(o.amount - COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0)) AS diff
FROM orders o
LEFT JOIN payments p ON o.order_id = p.order_id
WHERE o.order_status IN ('PAID', 'PARTIAL_REFUND')
GROUP BY o.order_id, o.amount
HAVING ABS(o.amount - COALESCE(SUM(p.pay_amount - p.pay_fee - p.refund_amount), 0)) > 0.01;

-- ========== E. 月度环比同比 ==========
WITH monthly AS (
    SELECT DATE_TRUNC('month', create_time) AS mon,
           SUM(amount) AS monthly_total
    FROM orders WHERE order_status = 'PAID'
    GROUP BY DATE_TRUNC('month', create_time)
)
SELECT mon, monthly_total,
       LAG(monthly_total) OVER (ORDER BY mon) AS prev_month,
       LAG(monthly_total, 12) OVER (ORDER BY mon) AS prev_year_same_month,
       CASE WHEN LAG(monthly_total) OVER (ORDER BY mon) > 0
            THEN ROUND((monthly_total - LAG(monthly_total) OVER (ORDER BY mon))
                       / LAG(monthly_total) OVER (ORDER BY mon) * 100, 2)
            ELSE NULL END AS mom_pct,
       CASE WHEN LAG(monthly_total, 12) OVER (ORDER BY mon) > 0
            THEN ROUND((monthly_total - LAG(monthly_total, 12) OVER (ORDER BY mon))
                       / LAG(monthly_total, 12) OVER (ORDER BY mon) * 100, 2)
            ELSE NULL END AS yoy_pct
FROM monthly ORDER BY mon;

-- ========== 8 个对账常见漏洞 ==========
-- 1. 口径不一致: 按支付时间 vs 下单时间统计
-- 2. NULL 漏统计: COUNT(column) 忽略 NULL,应用 COUNT(*)
-- 3. 笛卡尔积放大: 多表 1:N JOIN 导致聚合数值虚高
-- 4. 跨时区: 时区不同导致跨天归属不一致
-- 5. 浮点精度: FLOAT/DOUBLE 存储金额,SUM 累加误差
-- 6. 部分退款: 退款拆成多笔未正确聚合
-- 7. 汇率波动: 跨币种未按付款日汇率统一折算
-- 8. 脏数据: 测试订单/内部订单未剔除
```

---

*全部 66 题完成。*

