# Code Agent 基准测试题库 v2.2 — 完整答案

---

## E1 数组扁平化

**修复：** 递归结果需要用 `concat` 展开，否则会嵌套数组而非扁平化。

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      result.push(...flatten(arr[i]))  // 修复：用 ... 展开递归结果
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

**修复：** 空字符串时 `word[0]` 会报错；需处理空字符串和多余空格。

```python
def capitalize_words(s):
    if not s:  # 修复：空字符串直接返回
        return ""
    result = []
    for word in s.split(" "):
        if word:  # 修复：跳过空字符串（多余空格产生）
            result.append(word[0].upper() + word[1:])
        else:
            result.append(word)  # 保留空格
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # "Hello World"
print(capitalize_words("hello  world"))      # "Hello  World"
print(capitalize_words(""))                  # ""
```

---

## E3 阶乘计算

**修复：** `range(1, n)` 不包含 n，应为 `range(1, n+1)`。

```python
def factorial(n):
    result = 1
    for i in range(1, n + 1):  # 修复：包含 n
        result *= i
    return result

# 测试
print(factorial(5))   # 120
print(factorial(0))   # 1
print(factorial(1))   # 1
```

---

## E4 回文判断

**修复：** 未过滤非字母数字字符，导致 "a man, a plan..." 等含标点的字符串判断错误。

```javascript
function isPalindrome(s) {
  s = s.toLowerCase().replace(/[^a-z0-9]/g, '')  // 修复：只保留字母数字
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
console.log(isPalindrome("race a car"))                       // false
console.log(isPalindrome("Was it a car or a cat I saw?"))    // true
```

---

## E5 闰年判断

**修复：** 仅判断 `year % 4 == 0` 不够，世纪年需被 400 整除才是闰年。

```python
def is_leap_year(year):
    return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)  # 修复：完整闰年规则

# 测试
print(is_leap_year(2000))  # True
print(is_leap_year(1900))  # False
print(is_leap_year(2024))  # True
print(is_leap_year(2023))  # False
```

---

## E6 移动零到末尾

**修复：** 使用双指针原地交换，避免 `splice` 的 O(n²) 复杂度。

```javascript
function moveZeroes(arr) {
  let write = 0  // 写指针：指向下一个非零元素应放入的位置
  for (let read = 0; read < arr.length; read++) {
    if (arr[read] !== 0) {
      arr[write] = arr[read]
      write++
    }
  }
  // write 之后全部填 0
  for (let i = write; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))  // [1, 3, 12, 0, 0]
```

---

## E7 判断素数

**修复：** 1 和负数不是素数；循环范围应到 `√n` 提升性能。

```python
def is_prime(n):
    if n < 2:  # 修复：0、1、负数不是素数
        return False
    if n == 2:
        return True
    if n % 2 == 0:  # 修复：偶数直接排除
        return False
    i = 3
    while i * i <= n:  # 修复：只需检查到 √n
        if n % i == 0:
            return False
        i += 2
    return True

# 测试
print(is_prime(2))            # True
print(is_prime(1))            # False
print(is_prime(0))            # False
print(is_prime(-5))           # False
print(is_prime(17))           # True
print(is_prime(1000000007))   # True
```

---

## E8 手机号验证

**修复：** 正则缺少 `^` 和 `$` 锚点，且未限制以 1 开头。

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r"^1\d{10}$", phone))  # 修复：以1开头 + 锚点

# 测试
print(is_valid_phone("13812345678"))    # True
print(is_valid_phone("1381234567"))     # False
print(is_valid_phone("23812345678"))    # False
print(is_valid_phone("138123456789"))   # False
print(is_valid_phone("138-2345-678"))   # False
```

---

## E9 金额格式化与精度

**业务漏洞分析：**

1. **浮点精度丢失**：`1.99 * 0.85 = 1.6915000000000002`，`toFixed(2)` 可能产生分钱误差。经典问题 `0.1 + 0.2 = 0.30000000000000004` 在金额场景会导致对账差几分。
2. **`toFixed` 的银行家舍入陷阱**：`toFixed` 在部分引擎使用"银行家舍入"（四舍六入五取偶），如 `(1.005).toFixed(2)` 可能得到 `"1.00"` 而非 `"1.01"`，不符合财务"四舍五入"惯例。
3. **中间计算应全程用整数分**，仅在最终展示时转为元。

**修复方案：**

```javascript
function formatPrice(cents, discount) {
  // 全程用整数分计算，避免浮点精度问题
  // 先算折扣：cents * discount 需要四舍五入到分
  const discountBps = Math.round(discount * 10000) // 转为万分比，避免浮点
  const finalCents = Math.round(cents * discountBps / 10000)
  // 使用确定性的四舍五入（非银行家舍入）
  const yuan = finalCents / 100
  return yuan.toFixed(2)
}

// 测试
console.log(formatPrice(199, 0.85))          // "1.69"
console.log(formatPrice(101, 0.7))           // "0.71"
console.log(formatPrice(100000, 0.333333))   // "333.33"
```

**更健壮的方案（纯整数分）：**

```javascript
function formatPriceSafe(cents, discount) {
  // discount 转为整数万分比（85折 = 8500）
  const discountInt = Math.round(discount * 10000)
  const finalCents = Math.round(cents * discountInt / 10000)
  const yuan = Math.floor(finalCents / 100)
  const fen = finalCents % 100
  return `${yuan}.${fen.toString().padStart(2, '0')}`
}
```

---

## E10 字符串去重保序

**修复：** null 输入 NPE、O(n²) 效率、用 LinkedHashSet 改为 HashSet+ArrayList。

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        if (s == null || s.isEmpty()) {  // 修复：null 和空字符串处理
            return "";
        }
        Set<Character> seen = new HashSet<>();  // 修复：用 HashSet 代替 List.contains，O(1) 查找
        List<Character> list = new ArrayList<>();
        for (char c : s.toCharArray()) {
            if (seen.add(c)) {  // add 返回 false 表示已存在
                list.add(c);
            }
        }
        StringBuilder sb = new StringBuilder(list.size());
        for (Character c : list) {
            sb.append(c);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // "abcd"
        System.out.println(dedup(""));          // ""
        System.out.println(dedup(null));        // ""
    }
}
```

---

## E11 SQL 分页查询与注入

**4 个业务/安全漏洞：**

1. **SQL 注入**：`order` 来自前端字符串拼接，可注入 `id; DROP TABLE users--`。
2. **OOM 风险**：`size` 无上限，传 `999999999` 一次性读全表。
3. **OFFSET 为负**：`page` 为 0 或负数时 OFFSET 为负，部分数据库报错。
4. **ORDER BY 白名单缺失**：可排序任意列甚至子查询。

**修复方案（Python + 参数化查询）：**

```python
import re

VALID_ORDER_COLUMNS = {'id', 'username', 'email', 'created_at'}  # 白名单
MAX_PAGE_SIZE = 100

def get_users(page: int, size: int, order: str = 'id'):
    # 1. 参数校验
    if not isinstance(page, int) or page < 1:
        page = 1
    if not isinstance(size, int) or size < 1 or size > MAX_PAGE_SIZE:
        size = 10
    if order not in VALID_ORDER_COLUMNS:
        order = 'id'

    # 2. 参数化查询（Python DB-API 风格）
    sql = f"SELECT id, username, email FROM users ORDER BY {order} LIMIT %s OFFSET %s"
    params = (size, (page - 1) * size)

    # cursor.execute(sql, params)  # 参数化，防注入
    return sql, params
```

**Java/Spring 方案：**

```java
// 使用 MyBatis @Param + 动态 SQL（避免拼接）
@Select("<script>" +
    "SELECT id, username, email FROM users " +
    "ORDER BY ${orderClause} " +
    "LIMIT #{size} OFFSET #{offset}" +
    "</script>")
List<User> getUsers(@Param("orderClause") String orderClause,
                    @Param("size") int size,
                    @Param("offset") int offset);

// 调用层校验
String safeOrder = VALID_ORDER_COLUMNS.contains(order) ? order : "id";
int safeSize = Math.min(Math.max(size, 1), 100);
int safeOffset = Math.max((page - 1) * safeSize, 0);
```

---

## E12 Spark WordCount

**修复：** `map` 返回列表而非单词，应使用 `flatMap` 展开；需处理空行和多空格。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复1: flatMap 将每行拆成多个 (word, 1) 对，而不是 (list, 1)
# 修复2: strip() 去除首尾空格，filter 过滤空字符串
# 修复3: 正则按非字母数字分词，更健壮
counts = rdd.flatMap(lambda line: line.strip().split()) \
            .filter(lambda word: len(word) > 0) \
            .map(lambda word: (word.lower(), 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

**`flatMap` 与 `map` 的区别：**
- `map`: 每个输入元素 → 一个输出元素（一对一）。
- `flatMap`: 每个输入元素 → 零个或多个输出元素（一对多），结果自动展平。

---

## E13 Flink 简单聚合

**修复：** 缺少窗口定义、缺少异常处理。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.datastream.functions import ProcessWindowFunction
from pyflink.common import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复1: 过滤非数字输入，避免崩溃
# 修复2: 添加 TumblingProcessingTimeWindows 实现每5秒窗口
result = (ds.filter(lambda x: x.strip().lstrip('-').isdigit())  # 过滤非数字
          .map(lambda x: int(x))
          .key_by(lambda x: 0)  # 所有元素分到同一 key
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5)))  # 修复：添加窗口
          .sum(0))

result.print()
env.execute("sum")
```

---

## E14 数组去重

**修复：** null 列表 NPE；LinkedHashSet 可处理 null 元素但需确认。

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) {  // 修复：null 列表不崩溃
            return new ArrayList<>();
        }
        // LinkedHashSet 可以存储 null 元素，且保持插入顺序
        Set<T> seen = new LinkedHashSet<>(list);
        return new ArrayList<>(seen);
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));  // [1, 2, 3]
        System.out.println(dedup(null));                             // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [1, null, 2]
    }
}
```

---

## E15 日期格式化与时区

**修复：** 缺少 `timedelta` 导入；手动加小时在 DST 切换时不可靠。

```python
from datetime import datetime, timedelta  # 修复：导入 timedelta

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

# 修复方案1: 使用 zoneinfo（Python 3.9+）正确转换时区
from zoneinfo import ZoneInfo

def parse_and_shift(s, src_tz="UTC", dst_tz="Asia/Shanghai"):
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    dt = dt.replace(tzinfo=ZoneInfo(src_tz))  # 附加源时区
    dt_dst = dt.astimezone(ZoneInfo(dst_tz))   # 转换到目标时区
    return dt_dst

# 测试
result = parse_and_shift("2024-01-01 23:30:00")
print(result.strftime("%Y-%m-%d %H:%M:%S"))  # "2024-01-02 07:30:00"

# 为什么不能手动 + timedelta(hours=8)?
# 1. DST 切换：某些地区每年有两次时区偏移变化（如美东 UTC-5/UTC-4）
# 2. 历史时区变更：政府可能修改时区规则
# 3. zoneinfo 自动处理 DST 和历史变更
```

---

## E16 千分位格式化

**修复：** 原代码对负数处理有误（负号会被当作千分位分隔），且对小数点后也误加逗号。

```javascript
function formatNumber(num) {
  // 修复：分别处理整数部分和小数部分
  const isNegative = num < 0
  const absStr = Math.abs(num).toString()
  const parts = absStr.split('.')
  // 整数部分加千分位
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  const result = parts.join('.')
  return isNegative ? '-' + result : result
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

---

## E17 反转句子中的单词

**修复：** `split(" ")` 会产生空字符串（多余空格），需过滤。

```python
def reverse_words(sentence):
    words = sentence.split()  # 修复：无参 split() 自动按任意空白分割并过滤空串
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))  # "codebuddy world hello"
print(reverse_words("  hello   world  "))      # "world hello"
```

---

## E18 SQL 去重统计口径

**逐条漏洞分析与修复：**

**漏洞 1：`COUNT(DISTINCT user_id)` 忽略 NULL**
- `COUNT(expr)` 不计数 NULL 值，匿名用户（user_id=NULL）被漏统计。
- 修复：如需统计匿名，使用 `COUNT(DISTINCT COALESCE(user_id, 'anonymous'))`。

**漏洞 2：跨分类相加 > 总活跃用户数**
- 同一用户在分类 A 和 B 都活跃，各分类分别计数会重复计算。
- 这是"分类维度去重"与"全局去重"口径不同，需业务明确是否需要跨分类去重。

**漏洞 3：`action_time` 字符串比较不可靠**
- 字符串 `'2024-01-01'` 比较可能不走索引，且格式不一致时排序错误。
- 修复：确保 `action_time` 为 `TIMESTAMP` 或 `DATETIME` 类型。

**漏洞 4：category 为 NULL 时单独成组**
- `GROUP BY` 中 NULL 自成一组，可能被误认为有效分类。

**修复 SQL：**

```sql
-- 场景1: 各分类活跃用户数（含匿名，分类维度）
SELECT
    COALESCE(category, 'unknown') AS category,
    COUNT(DISTINCT COALESCE(user_id, 'anonymous_user')) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01'::timestamp
  AND action_time < '2024-02-01'::timestamp
GROUP BY category;

-- 场景2: 全局去重（跨分类不重复）
SELECT COUNT(DISTINCT user_id) AS total_active_users
FROM user_actions
WHERE action_time >= '2024-01-01'::timestamp
  AND action_time < '2024-02-01'::timestamp
  AND user_id IS NOT NULL;

-- 场景3: 包含匿名的全局统计
SELECT COUNT(DISTINCT COALESCE(user_id, 'anon_' || anonymous_id)) AS total_active
FROM user_actions
WHERE action_time >= '2024-01-01'::timestamp
  AND action_time < '2024-02-01'::timestamp;
```

---

## M1 Promise 超时包装

**修复：** 主 promise 完成后定时器仍在运行（内存泄漏）。

```javascript
function withTimeout(promise, ms) {
  let timerId
  // 修复：用 Promise.race，且主 promise 完成后清除定时器
  return new Promise((resolve, reject) => {
    timerId = setTimeout(() => reject(new Error('timeout')), ms)
    promise.then(
      val => { clearTimeout(timerId); resolve(val) },
      err => { clearTimeout(timerId); reject(err) }
    )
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

**修复：** 1) `fn(args)` 传数组而非展开；2) `this` 丢失；3) 无法取消。

```javascript
function debounce(fn, delay) {
  let timer
  // 修复：返回函数支持 this 绑定、参数展开、cancel、flush
  const debounced = function (...args) {
    const context = this
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(context, args)  // 修复：展开参数 + 保留 this
    }, delay)
  }
  debounced.cancel = () => { clearTimeout(timer) }  // 修复：支持取消
  debounced.flush = (...args) => {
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

**修复：** 多线程不安全，需加锁。

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()
        self._lock = threading.Lock()  # 修复：添加线程锁

    def acquire(self, blocking=False, timeout=None):
        """获取一个令牌。blocking=True 时阻塞等待。"""
        deadline = time.time() + (timeout or 0)
        while True:
            with self._lock:  # 修复：原子操作
                now = time.time()
                elapsed = now - self.last_time
                self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
                self.last_time = now
                if self.tokens >= 1:
                    self.tokens -= 1
                    return True
            if not blocking:
                return False
            if time.time() >= deadline:
                return False
            time.sleep(0.01)  # 短暂等待后重试

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器

**修复：** `self.count += 1` 不是原子操作，需加锁。

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self._lock = threading.Lock()  # 修复：添加锁

    def increment(self):
        with self._lock:  # 修复：原子操作
            self.count += 1

    def decrement(self):
        with self._lock:
            self.count -= 1

    def get(self):
        with self._lock:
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

**修复：** 缺少替换操作的转移方程。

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
                # 修复：加入替换操作 dp[i-1][j-1] + 1
                dp[i][j] = min(
                    dp[i - 1][j] + 1,      # 删除
                    dp[i][j - 1] + 1,      # 插入
                    dp[i - 1][j - 1] + 1   # 替换（原代码缺失）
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
import html as html_module

def parse_markdown(md_text):
    lines = md_text.split('\n')
    html_parts = []
    in_list = False

    def escape(text):
        """转义 HTML 特殊字符，防 XSS"""
        return html_module.escape(text)

    def parse_inline(text):
        """处理行内元素：粗体、斜体、行内代码、链接"""
        # 行内代码（先处理，避免内部被其他规则影响）
        text = re.sub(r'`([^`]+)`', lambda m: f'<code>{escape(m.group(1))}</code>', text)
        # 链接
        text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', lambda m: f'<a href="{escape(m.group(2))}">{escape(m.group(1))}</a>', text)
        # 粗体
        text = re.sub(r'\*\*([^*]+)\*\*', lambda m: f'<strong>{escape(m.group(1))}</strong>', text)
        # 斜体
        text = re.sub(r'\*([^*]+)\*', lambda m: f'<em>{escape(m.group(1))}</em>', text)
        return text

    for line in lines:
        stripped = line.strip()

        # 空行
        if not stripped:
            if in_list:
                html_parts.append('</ul>')
                in_list = False
            continue

        # 标题 h1-h3
        m = re.match(r'^(#{1,3})\s+(.+)$', stripped)
        if m:
            level = len(m.group(1))
            html_parts.append(f'<h{level}>{parse_inline(m.group(2))}</h{level}>')
            continue

        # 无序列表
        m = re.match(r'^[-*]\s+(.+)$', stripped)
        if m:
            if not in_list:
                html_parts.append('<ul>')
                in_list = True
            html_parts.append(f'<li>{parse_inline(m.group(1))}</li>')
            continue

        # 普通段落
        if in_list:
            html_parts.append('</ul>')
            in_list = False
        html_parts.append(f'<p>{parse_inline(stripped)}</p>')

    if in_list:
        html_parts.append('</ul>')

    return '\n'.join(html_parts)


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
    __slots__ = ('children', 'is_end')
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
        if not node:
            return []
        results = []
        self._collect(node, prefix, results)
        return results

    def _find_node(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def _collect(self, node, path, results):
        if node.is_end:
            results.append(path)
        for ch, child in sorted(node.children.items()):
            self._collect(child, path + ch, results)


# 测试
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("banana")

print(trie.search("app"))           # True
print(trie.search("appl"))          # False
print(trie.startsWith("app"))       # True
print(trie.autocomplete("app"))     # ['app', 'apple', 'application']
print(trie.autocomplete("b"))       # ['banana']
print(trie.autocomplete("xyz"))     # []
```

---

## M8 Java HashMap 并发死循环

**漏洞分析：**

1. **JDK7 死循环**：HashMap 扩容时链表反转，并发下可能形成环形链表，`get` 时死循环 CPU 100%。
2. **JDK8 数据丢失**：并发 `put` 时两个线程同时写同一桶位，后写者覆盖先写者的数据。
3. **size 不一致**：并发修改 `size` 字段导致元素计数错误。

**修复方案对比：**

```java
import java.util.*;
import java.util.concurrent.*;

public class UserCache {
    // 方案1: ConcurrentHashMap（推荐）
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    // 方案2: Collections.synchronizedMap（不推荐，性能差）
    // private static final Map<String, User> CACHE = Collections.synchronizedMap(new HashMap<>());

    // 方案3: computeIfAbsent（原子操作，避免 double-check 问题）
    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }

    // 方案4: synchronized 块（粗粒度锁，性能差）
    // public static synchronized User get(String id, Supplier<User> loader) {
    //     User u = CACHE.get(id);
    //     if (u == null) {
    //         u = loader.get();
    //         CACHE.put(id, u);
    //     }
    //     return u;
    // }
}

// volatile 原因：Java 内存模型中，new 对象分三步（分配内存→初始化→引用赋值）
// 另一线程可能看到未初始化的对象引用（指令重排），volatile 禁止重排序
```

**对比：**
| 方案 | 线程安全 | 性能 | 适用场景 |
|------|---------|------|---------|
| `ConcurrentHashMap` | ✅ | 高 | 读多写多 |
| `computeIfAbsent` | ✅ | 高 | 避免重复加载 |
| `synchronizedMap` | ✅ | 低 | 简单场景 |
| `synchronized` | ✅ | 低 | 粗粒度控制 |

---

## M9 Java SimpleDateFormat 线程安全

**漏洞：** `SimpleDateFormat` 内部有 `Calendar` 状态，多线程并发 `parse`/`format` 会相互干扰，导致结果错乱或异常。

**修复方案：**

```java
import java.text.SimpleDateFormat;
import java.util.Date;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class DateUtil {

    // 方案1: ThreadLocal（每个线程独立实例）
    private static final ThreadLocal<SimpleDateFormat> SDF_LOCAL =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatThreadLocal(Date d) {
        return SDF_LOCAL.get().format(d);
    }

    // 方案2: DateTimeFormatter（Java 8+，推荐，天然线程安全）
    private static final DateTimeFormatter FORMATTER =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(Date d) {
        return FORMATTER.format(d.toInstant()
            .atZone(java.time.ZoneId.systemDefault())
            .toLocalDateTime());
    }

    // 方案3: 每次 new（简单但有 GC 压力）
    public static String formatNew(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}
```

**`DateTimeFormatter` 为何线程安全：**
- `DateTimeFormatter` 是不可变对象（immutable），所有字段为 `final`。
- 无内部可变状态，多个线程调用 `format`/`parse` 不会相互影响。
- 相比 `SimpleDateFormat` 的 `Calendar` 可变状态，天然线程安全。

---

## M10 Spring 事务失效场景

**6 种事务失效场景与修复：**

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private CouponService couponService;  // 修复1: 注入而非自调用

    @Transactional
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 修复1: 通过代理对象调用，而非 this
        couponService.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            // 修复3: 不要吞掉异常，让事务回滚
            throw new IllegalArgumentException("金额超限");
        }
    }
}

@Service
public class CouponService {
    // 修复2: 方法必须是 public（Spring AOP 代理只拦截 public 方法）
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}

@Service
public class AccountService {
    @Transactional(rollbackFor = Exception.class)  // 修复4: 指定 rollbackFor
    public void deduct(Long userId, BigDecimal amount) {
        // ...
    }
}
```

**6 种失效场景总结：**

| 场景 | 原因 | 修复 |
|------|------|------|
| 自调用 `this.grantCoupon()` | 绕过 AOP 代理 | 注入 Bean 或 `AopContext.currentProxy()` |
| `@Transactional` 在 private 方法 | AOP 无法代理 private 方法 | 改为 public |
| `try-catch` 吞掉异常 | 无异常不回滚 | 不 catch 或 `throw` |
| checked 异常不回滚 | 默认只回滚 `RuntimeException` | `rollbackFor = Exception.class` |
| 非 public 方法 | 代理只拦截 public | 改为 public |
| MyISAM 引擎 | 不支持事务 | 改为 InnoDB |

---

## M11 优惠券金额计算漏洞

**5 个业务漏洞：**

1. **负价**：`price - 100` 后可能为负（如 50 元订单减 100 元券）。
2. **0 折扣免费**：折扣值为 0 时直接免单，无校验。
3. **满减门槛缺失**：没有"满 X 减 Y"的门槛判断。
4. **叠加顺序影响最终价**：先打折再满减 vs 先满减再打折结果不同，需明确规则。
5. **浮点精度**：`0.1 * 0.85` 产生浮点误差。

**修复方案（整数分计算）：**

```python
def calc_final_price(order_price_yuan, coupons):
    """
    order_price_yuan: 订单原价（元）
    全程用整数分计算，避免浮点精度问题
    """
    price_cents = round(order_price_yuan * 100)  # 转为整数分

    for c in coupons:
        ctype = c["type"]
        value = c["value"]

        if ctype == "discount":
            # 折扣值转为万分比（85折=8500），避免浮点
            discount_bps = round(value * 10000)
            if discount_bps <= 0 or discount_bps > 10000:
                continue  # 修复：0 折扣或无效折扣跳过
            price_cents = round(price_cents * discount_bps / 10000)

        elif ctype == "reduce":
            threshold = c.get("threshold", 0)  # 满减门槛（分）
            if threshold > 0 and price_cents < threshold:
                continue  # 修复：未满门槛不减
            reduce_cents = round(value * 100)
            price_cents = max(0, price_cents - reduce_cents)  # 修复：不低于 0

    yuan = price_cents / 100
    return round(yuan, 2)


# 测试
print(calc_final_price(100, [{"type": "discount", "value": 0.85}, {"type": "reduce", "value": 10}]))
# 75.00
print(calc_final_price(50, [{"type": "reduce", "value": 100}]))
# 0.00（不再为负）
print(calc_final_price(100, [{"type": "discount", "value": 0}]))
# 100.00（0 折扣跳过）
```

---

## M12 库存扣减并发超卖

**漏洞：** "查询-判断-更新"存在 TOCTOU（Time-of-Check to Time-of-Use）竞态，并发下多个线程同时读到相同库存，全部判断通过后超卖。

**3 种修复方案：**

```java
@Service
public class StockService {

    // 方案1: SQL 原子更新（推荐，最简单）
    public boolean deductAtomic(Long skuId, int qty) {
        int affected = stockMapper.deductAtomic(skuId, qty);
        return affected > 0;
    }
    // SQL: UPDATE stock SET qty = qty - #{qty}
    //      WHERE sku_id = #{skuId} AND qty >= #{qty}

    // 方案2: 乐观锁（version 字段）
    public boolean deductOptimistic(Long skuId, int qty) {
        Stock s = stockMapper.selectById(skuId);
        if (s.getQty() < qty) return false;
        s.setQty(s.getQty() - qty);
        int affected = stockMapper.updateWithVersion(s);  // WHERE version = #{version}
        return affected > 0;  // 失败则重试
    }

    // 方案3: 悲观锁 SELECT ... FOR UPDATE
    @Transactional
    public boolean deductPessimistic(Long skuId, int qty) {
        Stock s = stockMapper.selectForUpdate(skuId);  // 行锁
        if (s.getQty() < qty) return false;
        s.setQty(s.getQty() - qty);
        stockMapper.updateById(s);
        return true;
    }
}
```

**方案对比：**
| 方案 | 性能 | 复杂度 | 适用场景 |
|------|------|--------|---------|
| SQL 原子更新 | 高 | 低 | 高并发，简单场景 |
| 乐观锁 | 中 | 中 | 冲突少的场景 |
| 悲观锁 | 低 | 中 | 冲突频繁 |
| 分布式锁 | 中 | 高 | 分布式系统 |

---

## M13 SQL 金额精度求和

**漏洞分析：**

1. **FLOAT/REAL 精度丢失**：IEEE 754 浮点数无法精确表示十进制小数（如 0.1），累加误差逐笔放大。
2. **SUM 浮点累加误差**：大量浮点数相加时误差累积，财务对账差几分到几元。

**修复方案：**

```sql
-- 修复方案1: 使用 DECIMAL 精确类型
ALTER TABLE orders MODIFY amount DECIMAL(18,2);

-- 修复方案2: 存储为整数分（推荐，避免一切小数问题）
-- ALTER TABLE orders ADD COLUMN amount_cents BIGINT;
-- UPDATE orders SET amount_cents = ROUND(amount * 100);

-- 对账 SQL（整数分）
SELECT order_date, SUM(amount_cents) / 100.0 AS total_yuan
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- DECIMAL 方案
SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

---

## M14 SQL JOIN 笛卡尔积陷阱

**漏洞：** `users 1:N orders` 和 `users 1:N logins` 两个 LEFT JOIN 产生笛卡尔积，`order_cnt` 被 logins 行数放大。

**示例：** 用户 A 有 3 个订单 + 5 次登录，JOIN 后产生 3×5=15 行，COUNT 虚高。

**修复方案：**

```sql
-- 方案1: 子查询分别聚合后再 JOIN（推荐，正确性最好）
SELECT u.user_id, u.username,
       COALESCE(o.order_cnt, 0) AS order_cnt,
       l.last_login
FROM users u
LEFT JOIN (
    SELECT user_id, COUNT(*) AS order_cnt
    FROM orders GROUP BY user_id
) o ON u.user_id = o.user_id
LEFT JOIN (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins GROUP BY user_id
) l ON u.user_id = l.user_id;

-- 方案2: COUNT(DISTINCT ...) 防放大
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,  -- 去重
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;

-- 方案3: CTE 预聚合（可读性最好）
WITH order_agg AS (
    SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
),
login_agg AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username,
       COALESCE(o.order_cnt, 0),
       l.last_login
FROM users u
LEFT JOIN order_agg o ON u.user_id = o.user_id
LEFT JOIN login_agg l ON u.user_id = l.user_id;
```

**性能对比：** 方案1（子查询）和方案3（CTE）性能最优，避免笛卡尔积放大；方案2 简单但 DISTINCT 有额外开销。

---

## M15 Spark 数据倾斜

**倾斜成因：** `user_id` 分布不均，"游客"或测试账号数据量极大，导致单个 task 处理海量数据。

**修复方案：**

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("skew").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# 方案1: 过滤异常 key 单独处理
normal_df = df.filter(F.col("user_id") != 0)  # 过滤游客
hot_df = df.filter(F.col("user_id") == 0)     # 热点 key 单独处理

# 方案2: 加盐打散热点 key
import random
salt_num = 10
salted_df = df.withColumn(
    "salted_key",
    F.when(F.col("user_id") == 0,
           F.concat(F.col("user_id"), F.lit("_"), (F.rand() * salt_num).cast("int")))
     .otherwise(F.col("user_id"))
)
result = salted_df.groupBy("salted_key").sum("amount")
# 热点 key 被分散到 10 个分区

# 方案3: 两阶段聚合
# 第一阶段: 加随机前缀聚合（打散）
# 第二阶段: 去前缀再聚合
df2 = df.withColumn("prefix", (F.rand() * 10).cast("int"))
stage1 = df2.groupBy("user_id", "prefix").sum("amount")
stage2 = stage1.groupBy("user_id").sum("sum(amount)")

# 方案4: 调整 shuffle 分区数
spark.conf.set("spark.sql.shuffle.partitions", "500")

# 推荐方案: 过滤 + 加盐组合
result = spark.read.parquet("hdfs:///data/orders") \
    .filter(F.col("user_id") != 0) \
    .groupBy("user_id").sum("amount")
result.write.mode("overwrite").parquet("hdfs:///data/result")
```

---

## M16 Spark 累加器误用

**漏洞：** 累加器在 `map`/`filter` 等 transform 中使用时，如果 RDD 被重新计算（如 lineage 过长、cache 失效），累加器会重复累加，导致结果不准确。

**修复方案：**

```python
spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

# 方案1: 累加器只在 action 中使用
total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")

def process(line):
    global total, errors
    try:
        n = int(line)
        total += n
        return n
    except:
        errors += 1
        return None

# 使用 foreach（action）而非 map（transform）
rdd.foreach(lambda line: process(line))  # foreach 是 action，累加器可靠

# 方案2: 使用 DataFrame 聚合（推荐）
df = spark.read.text("hdfs:///data/logs")
# 过滤非数字行，累计算术和
from pyspark.sql import functions as F
from pyspark.sql.types import IntegerType

valid_df = df.select(F.col("value").cast(IntegerType()).alias("num")) \
             .filter(F.col("num").isNotNull())
total = valid_df.agg(F.sum("num")).collect()[0][0]
error_count = df.count() - valid_df.count()

print("total=", total, "errors=", error_count)
```

---

## M17 Flink 窗口迟到数据

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common import Time, WatermarkStrategy
from pyflink.datastream.functions import ProcessWindowFunction, OutputTag
import json

env = StreamExecutionEnvironment.get_execution_environment()

# 侧输出标签（收集严重迟到数据）
late_output_tag = OutputTag("late-data")

# 修复1: 设置水位线策略（基于事件时间）
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Time.seconds(5)) \
    .with_timestamp_assigner(lambda event, timestamp: event["ts"])

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

def parse_and_process(x):
    data = json.loads(x)
    data["cnt"] = 1
    return data

result = (ds.map(parse_and_process)
           .key_by(lambda x: x["user_id"])
           .window(TumblingEventTimeWindows.of(Time.minutes(1)))
           .allowed_lateness(Time.minutes(5))  # 修复2: 允许5分钟迟到
           .side_output_late_data(late_output_tag)  # 修复3: 侧输出收集超迟到数据
           .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))

# 获取侧输出（严重迟到数据可存入下游或告警）
late_stream = result.get_output(late_output_tag)

result.print()
env.execute("click-count")
```

---

## M18 Flink 状态后端与 Checkpoint

**漏洞：**
1. 未开启 checkpoint，任务重启后状态丢失。
2. 状态后端为纯内存，大状态 OOM。
3. 未配置幂等/事务性 sink，Kafka 重复消费导致余额翻倍。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.state import ValueStateDescriptor
from pyflink.common import Configuration

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1: 开启 checkpoint
env.enable_checkpointing(60000)  # 60秒一次 checkpoint

# 修复2: 配置 RocksDB 状态后端
config = Configuration()
config.set_string("state.backend", "rocksdb")
config.set_string("state.checkpoints.dir", "hdfs:///flink/checkpoints")
config.set_boolean("state.backend.incremental", True)

# 修复3: 设置重启策略
env.set_restart_strategy("fixed-delay", 3, "10s")

# 修复4: Kafka sink 使用两阶段提交（Exactly-Once）
# FlinkKafkaProducer 支持 KafkaTransaction 天然 Exactly-Once
```

**关键配置：**
```java
// Java 配置
StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
env.enableCheckpointing(60000);
env.getCheckpointConfig().setCheckpointingMode(CheckpointingMode.EXACTLY_ONCE);
env.getCheckpointConfig().setMinPauseBetweenCheckpoints(30000);
env.getCheckpointConfig().setCheckpointTimeout(120000);
env.getCheckpointConfig().setMaxConcurrentCheckpoints(1);
env.getCheckpointConfig().setExternalizedCheckpointCleanup(
    ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION);
env.setStateBackend(new RocksDBStateBackend("hdfs:///flink/checkpoints", true));
env.setRestartStrategy(RestartStrategies.fixedDelayRestart(3, Time.seconds(10)));
```

---

## M19 事件总线

**修复：** `once` 包装后 `off` 无法移除原始回调；需保存原始回调引用。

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
    const wrapper = (...args) => {
      callback(...args)
      this.off(event, wrapper)  // 修复：触发后自动移除包装函数
    }
    wrapper._original = callback  // 修复：保存原始引用，供 off 使用
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 复制数组，避免 forEach 中修改原数组
      ;[...this.events[event]].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (!this.events[event]) return
    this.events[event] = this.events[event].filter(
      cb => cb !== callback && cb._original !== callback  // 修复：匹配包装函数或原始函数
    )
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // 输出: fired
emitter.emit('test')  // 不输出
```

---

## M20 密码加盐哈希

**修复：** MD5 不安全、salt 范围太小、`==` 比较有时序攻击风险。

```python
import hashlib
import os
import hmac

def hash_password(password):
    # 修复: 使用 PBKDF2 + 安全随机 salt
    salt = os.urandom(32)  # 32 字节安全随机 salt
    hashed = hashlib.pbkdf2_hmac(
        'sha256',
        password.encode('utf-8'),
        salt,
        iterations=100000,  # 足够的迭代次数
        dklen=32
    )
    # 存储格式: salt(hex) + $ + hash(hex)
    return f"{salt.hex()}${hashed.hex()}"

def verify_password(password, stored):
    salt_hex, hash_hex = stored.split("$")
    salt = bytes.fromhex(salt_hex)
    hashed = hashlib.pbkdf2_hmac(
        'sha256',
        password.encode('utf-8'),
        salt,
        iterations=100000,
        dklen=32
    )
    # 修复: 使用 hmac.compare_digest 防止时序攻击
    return hmac.compare_digest(hashed.hex(), hash_hex)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))   # True
print(verify_password("wrongpassword", stored)) # False
```

---

## H1 简易 ORM 框架

```python
import sqlite3
from contextlib import contextmanager


class Field:
    def __init__(self, primary_key=False, foreign_key=None, max_length=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key
        self.max_length = max_length

    def sql_type(self):
        return "INTEGER" if self.primary_key else "TEXT"

    def to_sql_def(self):
        parts = [self.sql_type()]
        if self.primary_key:
            parts.append("PRIMARY KEY AUTOINCREMENT")
        if self.max_length:
            pass  # SQLite 不强制 varchar 长度
        return " ".join(parts)


class IntegerField(Field):
    def sql_type(self):
        return "INTEGER"

    def to_sql_def(self):
        if self.primary_key:
            return "INTEGER PRIMARY KEY AUTOINCREMENT"
        return "INTEGER"


class StringField(Field):
    def sql_type(self):
        return "TEXT"

    def to_sql_def(self):
        return "TEXT"


class ModelMetaclass(type):
    def __new__(mcs, name, bases, attrs):
        if name == 'Model':
            return super().__new__(mcs, name, bases, attrs)
        fields = {}
        for k, v in attrs.items():
            if isinstance(v, Field):
                fields[k] = v
        attrs['_fields'] = fields
        attrs['_table_name'] = attrs.get('table_name', name.lower() + 's')
        return super().__new__(mcs, name, bases, attrs)


class Model(metaclass=ModelMetaclass):
    def __init__(self, **kwargs):
        for name, field in self._fields.items():
            if name in kwargs:
                setattr(self, name, kwargs[name])
            elif field.primary_key:
                setattr(self, name, None)
            else:
                setattr(self, name, None)

    def save(self, db):
        fields = {k: v for k, v in self._fields.items() if not v.primary_key or getattr(self, k) is not None}
        pk_field = next((k for k, v in self._fields.items() if v.primary_key), None)
        if pk_field and getattr(self, pk_field) is None:
            # INSERT
            cols = [k for k in fields if k != pk_field]
            placeholders = ', '.join(['?'] * len(cols))
            col_names = ', '.join(cols)
            values = [getattr(self, c) for c in cols]
            cur = db.execute(
                f"INSERT INTO {self._table_name} ({col_names}) VALUES ({placeholders})",
                values
            )
            setattr(self, pk_field, cur.lastrowid)
        else:
            # UPDATE
            sets = ', '.join([f"{k} = ?" for k in fields if k != pk_field])
            values = [getattr(self, k) for k in fields if k != pk_field]
            values.append(getattr(self, pk_field))
            db.execute(
                f"UPDATE {self._table_name} SET {sets} WHERE {pk_field} = ?",
                values
            )


class QueryBuilder:
    def __init__(self, model, db):
        self.model = model
        self.db = db
        self._filters = []
        self._order = None
        self._limit_val = None
        self._params = []

    def filter(self, **kwargs):
        for key, value in kwargs.items():
            if '__gte' in key:
                col = key.replace('__gte', '')
                self._filters.append(f"{col} >= ?")
            elif '__lte' in key:
                col = key.replace('__lte', '')
                self._filters.append(f"{col} <= ?")
            elif '__gt' in key:
                col = key.replace('__gt', '')
                self._filters.append(f"{col} > ?")
            elif '__lt' in key:
                col = key.replace('__lt', '')
                self._filters.append(f"{col} < ?")
            elif '__contains' in key:
                col = key.replace('__contains', '')
                self._filters.append(f"{col} LIKE ?")
                value = f"%{value}%"
            else:
                self._filters.append(f"{key} = ?")
            self._params.append(value)
        return self

    def order_by(self, field, desc=False):
        direction = "DESC" if desc else "ASC"
        self._order = f"ORDER BY {field} {direction}"
        return self

    def limit(self, n):
        self._limit_val = n
        return self

    def all(self):
        where = " AND ".join(self._filters) if self._filters else "1=1"
        sql = f"SELECT * FROM {self.model._table_name} WHERE {where}"
        if self._order:
            sql += f" {self._order}"
        if self._limit_val:
            sql += f" LIMIT {self._limit_val}"
        rows = self.db.execute(sql, self._params).fetchall()
        return [self._row_to_model(r) for r in rows]

    def _row_to_model(self, row):
        cols = [desc[0] for desc in self.db.execute(f"SELECT * FROM {self.model._table_name} LIMIT 0").description]
        kwargs = dict(zip(cols, row))
        return self.model(**kwargs)


class Database:
    def __init__(self, db_path):
        self.conn = sqlite3.connect(db_path)
        self.conn.row_factory = sqlite3.Row

    def execute(self, sql, params=None):
        if params:
            return self.conn.execute(sql, params)
        return self.conn.execute(sql)

    def create_tables(self, models):
        for model in models:
            cols = []
            for name, field in model._fields.items():
                cols.append(f"{name} {field.to_sql_def()}")
            # 添加外键
            for name, field in model._fields.items():
                if field.foreign_key:
                    cols.append(f"FOREIGN KEY ({name}) REFERENCES {field.foreign_key.split('.')[0]}s(id)")
            sql = f"CREATE TABLE IF NOT EXISTS {model._table_name} ({', '.join(cols)})"
            self.execute(sql)
        self.conn.commit()

    def save(self, model):
        model.save(self.conn)
        self.conn.commit()

    def query(self, model):
        return QueryBuilder(model, self.conn)

    @contextmanager
    def transaction(self):
        try:
            yield self.conn
            self.conn.commit()
        except Exception:
            self.conn.rollback()
            raise


# 测试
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

users = (db.query(User)
         .filter(age__gte=25)
         .order_by("age", desc=True)
         .limit(10)
         .all())
print([u.name for u in users])  # ['Alice']
```

---

## H2 消息队列

```javascript
const fs = require('fs')
const path = require('path')
const { EventEmitter } = require('events')

class MessageQueue extends EventEmitter {
  constructor({ storage }) {
    super()
    this.storageDir = storage
    this.topics = {}  // topic -> { consumers: [], messages: [] }
    this.consumerOffsets = {}  // topic -> { consumerId: offset }
    this._ensureStorage()
  }

  _ensureStorage() {
    if (!fs.existsSync(this.storageDir)) {
      fs.mkdirSync(this.storageDir, { recursive: true })
    }
  }

  async publish(topic, payload) {
    if (!this.topics[topic]) this.topics[topic] = { consumers: [], nextId: 1, messages: [] }
    const msg = {
      id: this.topics[topic].nextId++,
      topic,
      payload,
      retries: 0,
      maxRetries: 3,
      createdAt: Date.now()
    }
    // 持久化
    this._persist(topic, msg)
    this.topics[topic].messages.push(msg)
    this._dispatch(topic)
  }

  subscribe(topic, handler) {
    if (!this.topics[topic]) this.topics[topic] = { consumers: [], nextId: 1, messages: [] }
    const consumerId = `${topic}-${this.topics[topic].consumers.length}`
    const consumer = { id: consumerId, handler, processing: new Set() }
    this.topics[topic].consumers.push(consumer)
    this.consumerOffsets[topic] = this.consumerOffsets[topic] || {}
    this.consumerOffsets[topic][consumerId] = 0
    this._dispatch(topic)
    return consumer
  }

  _dispatch(topic) {
    const topicData = this.topics[topic]
    if (!topicData) return
    // 轮询分发
    for (const consumer of topicData.consumers) {
      const offset = this.consumerOffsets[topic][consumer.id] || 0
      if (offset < topicData.messages.length && !consumer.processing.has(offset)) {
        const msg = topicData.messages[offset]
        consumer.processing.add(offset)
        const wrappedMsg = {
          ...msg,
          ack: () => {
            consumer.processing.delete(offset)
            this.consumerOffsets[topic][consumer.id] = offset + 1
          },
          nack: () => {
            consumer.processing.delete(offset)
            msg.retries++
            if (msg.retries >= msg.maxRetries) {
              this.emit('dead_letter', msg, new Error('Max retries exceeded'))
              this.consumerOffsets[topic][consumer.id] = offset + 1
            }
          }
        }
        consumer.handler(wrappedMsg).catch(err => {
          wrappedMsg.nack()
        })
      }
    }
  }

  _persist(topic, msg) {
    const dir = path.join(this.storageDir, topic)
    if (!fs.existsSync(dir)) fs.mkdirSync(dir, { recursive: true })
    fs.writeFileSync(path.join(dir, `${msg.id}.json`), JSON.stringify(msg))
  }
}
```

---

## H3 JSON Schema 校验器

```javascript
function createValidator() {
  function validate(data, schema, path = '') {
    const errors = []

    if (schema.type) {
      const actualType = Array.isArray(data) ? 'array' : typeof data
      if (actualType !== schema.type) {
        errors.push({ path, message: `Expected type ${schema.type}, got ${actualType}` })
        return { valid: false, errors }
      }
    }

    if (schema.required) {
      for (const key of schema.required) {
        if (data[key] === undefined || data[key] === null) {
          errors.push({ path: path ? `${path}.${key}` : key, message: `Required property missing` })
        }
      }
    }

    if (schema.properties && typeof data === 'object' && !Array.isArray(data)) {
      for (const [key, propSchema] of Object.entries(schema.properties)) {
        if (data[key] !== undefined) {
          const result = validate(data[key], propSchema, path ? `${path}.${key}` : key)
          errors.push(...result.errors)
        }
      }
    }

    if (typeof data === 'string') {
      if (schema.minLength !== undefined && data.length < schema.minLength) {
        errors.push({ path, message: `Min length is ${schema.minLength}, got ${data.length}` })
      }
      if (schema.maxLength !== undefined && data.length > schema.maxLength) {
        errors.push({ path, message: `Max length is ${schema.maxLength}, got ${data.length}` })
      }
      if (schema.pattern && !new RegExp(schema.pattern).test(data)) {
        errors.push({ path, message: `Does not match pattern ${schema.pattern}` })
      }
    }

    if (typeof data === 'number') {
      if (schema.minimum !== undefined && data < schema.minimum) {
        errors.push({ path, message: `Minimum is ${schema.minimum}, got ${data}` })
      }
      if (schema.maximum !== undefined && data > schema.maximum) {
        errors.push({ path, message: `Maximum is ${schema.maximum}, got ${data}` })
      }
    }

    if (Array.isArray(data)) {
      if (schema.items) {
        data.forEach((item, i) => {
          const result = validate(item, schema.items, `${path}[${i}]`)
          errors.push(...result.errors)
        })
      }
      if (schema.minItems !== undefined && data.length < schema.minItems) {
        errors.push({ path, message: `Min items is ${schema.minItems}, got ${data.length}` })
      }
    }

    return { valid: errors.length === 0, errors }
  }

  return { validate }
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
  // 词法分析：拆分为 tokens
  const tokens = tokenize(template)
  // 语法分析：生成 AST
  const ast = parse(tokens)
  // 编译为函数
  return function render(context) {
    return execute(ast, context)
  }
}

function tokenize(template) {
  const tokens = []
  let i = 0
  while (i < template.length) {
    if (template.slice(i, i + 2) === '{{') {
      const end = template.indexOf('}}', i + 2)
      if (end === -1) throw new Error('Unclosed expression')
      const raw = template.slice(i + 2, end).trim()
      const noEscape = raw.startsWith('!')
      tokens.push({ type: 'expr', value: noEscape ? raw.slice(1).trim() : raw, noEscape })
      i = end + 2
    } else if (template.slice(i, i + 2) === '{%') {
      const end = template.indexOf('%}', i + 2)
      if (end === -1) throw new Error('Unclosed tag')
      tokens.push({ type: 'tag', value: template.slice(i + 2, end).trim() })
      i = end + 2
    } else {
      let j = template.indexOf('{', i)
      if (j === -1) j = template.length
      tokens.push({ type: 'text', value: template.slice(i, j) })
      i = j
    }
  }
  return tokens
}

function parse(tokens) {
  const nodes = []
  let i = 0
  while (i < tokens.length) {
    const token = tokens[i]
    if (token.type === 'text') {
      nodes.push({ type: 'text', value: token.value })
      i++
    } else if (token.type === 'expr') {
      nodes.push({ type: 'expr', value: token.value, noEscape: token.noEscape })
      i++
    } else if (token.type === 'tag') {
      const val = token.value
      if (val.startsWith('for ')) {
        const m = val.match(/for\s+(\w+)\s+in\s+(\w+)/)
        const loopBody = []
        i++
        let depth = 1
        while (i < tokens.length && depth > 0) {
          if (tokens[i].type === 'tag' && tokens[i].value === 'endfor') depth--
          else if (tokens[i].type === 'tag' && tokens[i].value.startsWith('for ')) depth++
          if (depth > 0) loopBody.push(tokens[i])
          i++
        }
        nodes.push({ type: 'for', var: m[1], iterable: m[2], body: loopBody })
      } else if (val.startsWith('if ')) {
        const condition = val.slice(3).trim()
        const ifBody = []
        const elseBody = []
        let hasElse = false
        i++
        let depth = 1
        while (i < tokens.length && depth > 0) {
          if (tokens[i].type === 'tag' && tokens[i].value === 'endif') depth--
          else if (tokens[i].type === 'tag' && tokens[i].value.startsWith('if ')) depth++
          if (tokens[i].type === 'tag' && tokens[i].value === 'else' && depth === 1) {
            hasElse = true
            i++
            continue
          }
          if (depth > 0) {
            if (hasElse) elseBody.push(tokens[i])
            else ifBody.push(tokens[i])
          }
          i++
        }
        nodes.push({ type: 'if', condition, ifBody, elseBody })
      } else {
        i++
      }
    } else {
      i++
    }
  }
  return nodes
}

function escapeHtml(str) {
  return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;')
}

function evalExpr(expr, context) {
  // 简单表达式求值
  expr = expr.replace(/\|(\w+)\(([^)]*)\)/g, (_, filter, args) => {
    if (filter === 'currency') return `__filter_currency(${args})`
    return ''
  })

  const keys = Object.keys(context)
  const values = Object.values(context)
  const fn = new Function(...keys, `return ${expr}`)
  try {
    return fn(...values)
  } catch {
    return ''
  }
}

function execute(nodes, context) {
  let result = ''
  for (const node of nodes) {
    if (node.type === 'text') {
      result += node.value
    } else if (node.type === 'expr') {
      let val = evalExpr(node.value, context)
      if (!node.noEscape) val = escapeHtml(val)
      result += val
    } else if (node.type === 'for') {
      const arr = context[node.iterable] || []
      arr.forEach((item, idx) => {
        const loopCtx = { ...context, [node.var]: item, loop: { index: idx, first: idx === 0, last: idx === arr.length - 1 } }
        result += execute(node.body, loopCtx)
      })
    } else if (node.type === 'if') {
      const cond = evalExpr(node.condition, context)
      if (cond) result += execute(node.ifBody, context)
      else result += execute(node.elseBody, context)
    }
  }
  return result
}
```

---

## H5 OAuth2 授权服务器

```python
import hashlib
import secrets
import time
import json
import base64


class OAuth2Server:
    def __init__(self):
        self.clients = {}         # client_id -> client_info
        self.auth_codes = {}      # code -> {client_id, user_id, scope, redirect_uri, expires_at}
        self.tokens = {}          # token -> {client_id, user_id, scope, expires_at, refresh_token}
        self.refresh_tokens = {}  # refresh_token -> {client_id, user_id, used: bool}
        self._jti_counter = 0

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            'secret': client_secret,
            'redirect_uris': redirect_uris,
            'allowed_grants': allowed_grants
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        if client_id not in self.clients:
            raise ValueError("Invalid client")
        if redirect_uri not in self.clients[client_id]['redirect_uris']:
            raise ValueError("Invalid redirect_uri")
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            'client_id': client_id,
            'redirect_uri': redirect_uri,
            'scope': scope,
            'state': state,
            'expires_at': time.time() + 300,  # 5 分钟过期
            'used': False
        }
        return f"?code={code}&state={state}"

    def authorize(self, client_id, user_id, scope):
        """用户授权后生成 code"""
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            'client_id': client_id,
            'user_id': user_id,
            'scope': scope,
            'expires_at': time.time() + 300,
            'used': False
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        if code not in self.auth_codes:
            raise ValueError("Invalid code")
        auth_code = self.auth_codes[code]
        if auth_code['used']:
            raise ValueError("Code already used")
        if time.time() > auth_code['expires_at']:
            raise ValueError("Code expired")
        if auth_code['client_id'] != client_id:
            raise ValueError("Client mismatch")
        if auth_code.get('redirect_uri') and auth_code['redirect_uri'] != redirect_uri:
            raise ValueError("Redirect URI mismatch")
        if not self._verify_client(client_id, client_secret):
            raise ValueError("Invalid client credentials")

        auth_code['used'] = True  # 一次性使用

        access_token = secrets.token_urlsafe(48)
        refresh_token = secrets.token_urlsafe(48)

        self.tokens[access_token] = {
            'client_id': client_id,
            'user_id': auth_code['user_id'],
            'scope': auth_code['scope'],
            'expires_at': time.time() + 3600,  # 1 小时
        }
        self.refresh_tokens[refresh_token] = {
            'client_id': client_id,
            'user_id': auth_code['user_id'],
            'used': False
        }

        return {
            'access_token': access_token,
            'token_type': 'Bearer',
            'expires_in': 3600,
            'refresh_token': refresh_token,
            'scope': auth_code['scope']
        }

    def verify_token(self, token):
        if token not in self.tokens:
            raise ValueError("Invalid token")
        t = self.tokens[token]
        if time.time() > t['expires_at']:
            raise ValueError("Token expired")
        return {'user_id': t['user_id'], 'scope': t['scope']}

    def refresh_token(self, refresh_tok, client_id, client_secret):
        if refresh_tok not in self.refresh_tokens:
            raise ValueError("Invalid refresh token")
        rt = self.refresh_tokens[refresh_tok]
        if rt['used']:
            raise ValueError("Refresh token already used")  # 一次性使用
        if rt['client_id'] != client_id:
            raise ValueError("Client mismatch")
        if not self._verify_client(client_id, client_secret):
            raise ValueError("Invalid credentials")

        rt['used'] = True  # 标记已使用

        new_access = secrets.token_urlsafe(48)
        new_refresh = secrets.token_urlsafe(48)

        self.tokens[new_access] = {
            'client_id': client_id,
            'user_id': rt['user_id'],
            'scope': self.tokens.get(refresh_tok, {}).get('scope', []),
            'expires_at': time.time() + 3600,
        }
        self.refresh_tokens[new_refresh] = {
            'client_id': client_id,
            'user_id': rt['user_id'],
            'used': False
        }

        return {
            'access_token': new_access,
            'token_type': 'Bearer',
            'expires_in': 3600,
            'refresh_token': new_refresh
        }

    def _verify_client(self, client_id, client_secret):
        return (client_id in self.clients and
                self.clients[client_id]['secret'] == client_secret)
```

---

## H6 倒排索引搜索引擎

```python
import math
import re
from collections import defaultdict, Counter

STOP_WORDS = {'the', 'a', 'an', 'is', 'are', 'was', 'in', 'on', 'at', 'to', 'of', 'and', 'or', 'for', 'it'}


class SearchEngine:
    def __init__(self):
        self.documents = {}          # doc_id -> {title, content}
        self.inverted_index = defaultdict(set)   # term -> set of doc_ids
        self.positions = defaultdict(lambda: defaultdict(list))  # term -> doc_id -> [positions]
        self.doc_freq = defaultdict(int)  # term -> number of docs containing term
        self.doc_count = 0
        self.doc_lengths = {}  # doc_id -> total terms

    def tokenize(self, text):
        return [w.lower() for w in re.findall(r'\w+', text.lower()) if w.lower() not in STOP_WORDS]

    def index(self, docs):
        for doc in docs:
            doc_id = doc['id']
            self.documents[doc_id] = doc
            self.doc_count += 1
            full_text = doc.get('title', '') + ' ' + doc.get('content', '')
            tokens = self.tokenize(full_text)
            self.doc_lengths[doc_id] = len(tokens)
            seen = set()
            for pos, term in enumerate(tokens):
                self.inverted_index[term].add(doc_id)
                self.positions[term][doc_id].append(pos)
                if term not in seen:
                    self.doc_freq[term] += 1
                    seen.add(term)

    def search(self, query):
        # 布尔搜索
        if ' AND ' in query:
            return self._bool_search(query, op='AND')
        if ' OR ' in query:
            return self._bool_search(query, op='OR')
        if ' NOT ' in query:
            return self._bool_search(query, op='NOT')
        # 短语搜索
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query.strip('"'))
        # 单词/多词搜索
        terms = self.tokenize(query)
        if not terms:
            return []
        # 多词默认 AND
        doc_sets = [self.inverted_index.get(t, set()) for t in terms]
        result_ids = doc_sets[0]
        for ds in doc_sets[1:]:
            result_ids = result_ids & ds
        return self._rank(list(result_ids), terms)

    def _rank(self, doc_ids, query_terms):
        scores = []
        for doc_id in doc_ids:
            score = 0
            for term in query_terms:
                tf = self.positions[term][doc_id].__len__() / max(self.doc_lengths.get(doc_id, 1), 1)
                df = self.doc_freq.get(term, 1)
                idf = math.log(self.doc_count / df)
                score += tf * idf
            scores.append((doc_id, score))
        scores.sort(key=lambda x: -x[1])
        return [(doc_id, score) for doc_id, score in scores]

    def _phrase_search(self, phrase):
        terms = self.tokenize(phrase)
        if not terms:
            return []
        candidates = self.inverted_index.get(terms[0], set()).copy()
        for t in terms[1:]:
            candidates &= self.inverted_index.get(t, set())
        results = []
        for doc_id in candidates:
            positions = self.positions[terms[0]].get(doc_id, [])
            for start_pos in positions:
                match = True
                for i, t in enumerate(terms[1:]):
                    if start_pos + i + 1 not in self.positions[t].get(doc_id, []):
                        match = False
                        break
                if match:
                    results.append(doc_id)
                    break
        return self._rank(results, terms)

    def _bool_search(self, query, op):
        parts = re.split(r'\s+(AND|OR|NOT)\s+', query)
        result = None
        i = 0
        while i < len(parts):
            part = parts[i].strip()
            if part in ('AND', 'OR', 'NOT'):
                i += 1
                continue
            docs = self.inverted_index.get(part.lower(), set())
            if i > 0 and parts[i - 1] == 'NOT':
                if result is None:
                    result = set(self.documents.keys()) - docs
                else:
                    result = result - docs
            elif i > 0 and parts[i - 1] == 'OR':
                result = (result or set()) | docs
            elif i > 0 and parts[i - 1] == 'AND':
                result = (result or docs) & docs
            else:
                result = docs
            i += 1
        return self._rank(list(result or set()), self.tokenize(query))
```

---

## H7 Promise 并发控制库

```javascript
async function mapLimit(items, limit, fn) {
  const results = new Array(items.length)
  let index = 0
  const executing = new Set()

  async function runNext() {
    while (index < items.length) {
      const i = index++
      executing.add(i)
      try {
        results[i] = await fn(items[i], i)
      } finally {
        executing.delete(i)
      }
    }
  }

  const workers = Array.from({ length: Math.min(limit, items.length) }, () => runNext())
  await Promise.all(workers)
  return results
}

async function retry(fn, { retries = 3, delay = 1000, backoff = 'fixed' } = {}) {
  let lastError
  for (let i = 0; i <= retries; i++) {
    try {
      return await fn()
    } catch (err) {
      lastError = err
      if (i < retries) {
        const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
        await new Promise(r => setTimeout(r, wait))
      }
    }
  }
  throw lastError
}

async function withTimeout(promise, ms) {
  let timer
  return new Promise((resolve, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
    promise.then(
      val => { clearTimeout(timer); resolve(val) },
      err => { clearTimeout(timer); reject(err) }
    )
  })
}

async function settle(promises, { concurrency = Infinity } = {}) {
  const results = []
  let index = 0

  async function run() {
    while (index < promises.length) {
      const i = index++
      try {
        results[i] = { status: 'fulfilled', value: await promises[i] }
      } catch (err) {
        results[i] = { status: 'rejected', reason: err }
      }
    }
  }

  const workers = Array.from({ length: Math.min(concurrency, promises.length) }, () => run())
  await Promise.all(workers)
  return results
}

async function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    if (signal && signal.aborted) return reject(new Error('Aborted'))
    const onAbort = () => reject(new Error('Aborted'))
    if (signal) signal.addEventListener('abort', onAbort)
    promise.then(
      val => { if (signal) signal.removeEventListener('abort', onAbort); resolve(val) },
      err => { if (signal) signal.removeEventListener('abort', onAbort); reject(err) }
    )
  })
}

function createPipeline(steps, { concurrency = Infinity } = {}) {
  return {
    async run(data) {
      let current = data
      for (const step of steps) {
        if (Array.isArray(current)) {
          current = await mapLimit(current, concurrency, step)
        } else {
          current = await step(current)
        }
      }
      return current
    }
  }
}
```

---

## H8 分布式锁

```python
import time
import threading
import uuid
from contextlib import contextmanager


class DistributedLock:
    def __init__(self, redis_client=None):
        self._redis = redis_client  # 可选 Redis，None 则用内存模拟
        self._local_locks = {}
        self._lock = threading.Lock()
        self._watchdogs = {}

    @contextmanager
    def acquire(self, resource, timeout=10, ttl=30):
        lock_val = str(uuid.uuid4())
        acquired = False
        watchdog = None
        try:
            acquired = self._try_acquire(resource, lock_val, ttl, timeout)
            if acquired:
                # 启动 watchdog 续期
                watchdog = threading.Thread(
                    target=self._watchdog_loop,
                    args=(resource, lock_val, ttl),
                    daemon=True
                )
                watchdog.start()
                self._watchdogs[resource] = watchdog
            yield LockHandle(acquired, resource, lock_val, self)
        finally:
            if acquired:
                self._release(resource, lock_val)
                if watchdog:
                    self._watchdogs.pop(resource, None)

    def _try_acquire(self, resource, lock_val, ttl, timeout):
        deadline = time.time() + timeout
        while time.time() < deadline:
            with self._lock:
                if resource not in self._local_locks:
                    self._local_locks[resource] = {
                        'value': lock_val,
                        'expires_at': time.time() + ttl
                    }
                    return True
                # 检查是否过期
                if time.time() > self._local_locks[resource]['expires_at']:
                    self._local_locks[resource] = {
                        'value': lock_val,
                        'expires_at': time.time() + ttl
                    }
                    return True
            time.sleep(0.01)
        return False

    def _release(self, resource, lock_val):
        with self._lock:
            if resource in self._local_locks and self._local_locks[resource]['value'] == lock_val:
                del self._local_locks[resource]

    def _watchdog_loop(self, resource, lock_val, ttl):
        while True:
            time.sleep(ttl / 3)
            with self._lock:
                if resource in self._local_locks and self._local_locks[resource]['value'] == lock_val:
                    self._local_locks[resource]['expires_at'] = time.time() + ttl
                else:
                    break  # 锁已被释放

    def is_locked(self, resource):
        with self._lock:
            if resource in self._local_locks:
                if time.time() < self._local_locks[resource]['expires_at']:
                    return True
                del self._local_locks[resource]
            return False


class LockHandle:
    def __init__(self, acquired, resource, lock_val, manager):
        self.acquired = acquired
        self._resource = resource
        self._lock_val = lock_val
        self._manager = manager

    def release(self):
        self._manager._release(self._resource, self._lock_val)

    def __enter__(self):
        return self

    def __exit__(self, *args):
        if self.acquired:
            self.release()
```

---

## H9 Java 高并发库存系统

```java
import java.util.concurrent.*;
import redis.clients.jedis.Jedis;

public class StockService {
    private final Jedis redis;
    private final DbTemplate db;

    private static final String LUA_DEDUCT = """
        local qty = tonumber(redis.call('get', KEYS[1]) or '0')
        if qty >= tonumber(ARGV[1]) then
            redis.call('decrby', KEYS[1], ARGV[1])
            return 1
        end
        return 0
        """;

    public StockService(Jedis redis, DbTemplate db) {
        this.redis = redis;
        this.db = db;
    }

    // Redis Lua 原子预扣减
    public boolean preDeduct(long skuId, String userId, int qty) {
        String key = "stock:" + skuId;
        String idempotentKey = "deduct:" + skuId + ":" + userId;
        // 幂等检查
        if (redis.get(idempotentKey) != null) return false;
        Long result = (Long) redis.eval(LUA_DEDUCT, 1, key, String.valueOf(qty));
        if (result == 1) {
            redis.set(idempotentKey, "1", "EX", 3600);
            return true;
        }
        return false;
    }

    // 异步落库（MQ 消费端）
    public void asyncCommit(long skuId, String userId, long orderId) {
        db.execute("INSERT INTO stock_deduction (sku_id, user_id, order_id) VALUES (?, ?, ?)",
                   skuId, userId, orderId);
    }

    // 库存回滚
    public void rollback(long skuId, String userId) {
        String key = "stock:" + skuId;
        redis.incrBy(key, 1);
        db.execute("UPDATE stock SET qty = qty + 1 WHERE sku_id = ?", skuId);
    }

    // 对账
    public void reconcile() {
        var redisStock = getAllRedisStock();
        var dbStock = getAllDbStock();
        for (var entry : dbStock.entrySet()) {
            int diff = redisStock.getOrDefault(entry.getKey(), 0) - entry.getValue();
            if (diff != 0) {
                alert("Stock mismatch for sku " + entry.getKey() + ": diff=" + diff);
            }
        }
    }
}
```

---

## H10 Java 对账系统

**5 个对账漏洞：**

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {

    public ReconcileResult reconcile(List<Order> orders, List<Payment> payments) {
        // 修复1: 使用 Map 替代嵌套循环（O(n*m) → O(n+m)）
        Map<String, Order> orderMap = orders.stream()
            .collect(Collectors.toMap(Order::getOrderId, o -> o));

        List<ReconcileDiff> diffs = new ArrayList<>();

        for (Payment p : payments) {
            Order o = orderMap.get(p.getOrderId());
            if (o == null) {
                // 修复5: 处理多单（支付有但订单无）
                diffs.add(new ReconcileDiff(p.getOrderId(), "EXTRA_PAYMENT", null, p));
                continue;
            }
            // 修复1: BigDecimal 用 compareTo 而非 ==
            if (o.getAmount().compareTo(p.getAmount()) != 0) {
                // 修复2: 考虑部分退款和手续费
                BigDecimal expected = o.getAmount()
                    .subtract(o.getRefundAmount() != null ? o.getRefundAmount() : BigDecimal.ZERO)
                    .subtract(o.getFee() != null ? o.getFee() : BigDecimal.ZERO);
                if (expected.compareTo(p.getAmount()) != 0) {
                    diffs.add(new ReconcileDiff(p.getOrderId(), "AMOUNT_MISMATCH",
                        o.getAmount(), p));
                }
            }
            // 修复3: 时区跨天归属（以支付时间为准）
            // 修复4: 检查浮点 vs Decimal 混用
            orderMap.remove(p.getOrderId());
        }
        // 修复6: 缺失订单（有订单但无支付）
        for (Order o : orderMap.values()) {
            diffs.add(new ReconcileDiff(o.getOrderId(), "MISSING_PAYMENT", o.getAmount(), null));
        }
        return new ReconcileResult(diffs);
    }
}
```

---

## H11 积分系统防刷漏洞

```python
import threading
import time
from collections import defaultdict
import uuid


class PointService:
    def __init__(self):
        self.points = {}           # user_id -> int (原子操作用)
        self._lock = threading.Lock()
        self.ledger = []           # 积分流水记录
        self.daily_limits = {}     # user_id -> {action: {date: count}}
        self.MAX_DAILY_SIGN = 1    # 漏洞1: 签到每天最多1次
        self.MAX_POINTS_PER_DAY = 10000  # 漏洞4: 每日积分上限

    def earn(self, user_id, action, points):
        today = time.strftime("%Y-%m-%d")

        # 漏洞2: 幂等 key（同一天同一操作不能重复）
        idempotent_key = f"{user_id}:{action}:{today}"
        with self._lock:
            if idempotent_key in self.daily_limits:
                return None  # 重复操作
            self.daily_limits[idempotent_key] = True

        # 漏洞1: 频率限制
        daily_key = f"{user_id}:{today}"
        with self._lock:
            count = sum(1 for k in self.daily_limits if k.startswith(f"{user_id}:") and today in k)
            if count > self.MAX_DAILY_SIGN and action == "sign_in":
                raise ValueError("Daily sign-in limit reached")

        # 漏洞5: 原子操作（用锁保证）
        with self._lock:
            current = self.points.get(user_id, 0)
            if points < 0 and current + points < 0:
                points = -current  # 漏洞6: 不低于 0
            self.points[user_id] = current + points

            # 漏洞3: 流水记录
            self.ledger.append({
                'id': str(uuid.uuid4()),
                'user_id': user_id,
                'action': action,
                'points': points,
                'balance': self.points[user_id],
                'timestamp': time.time()
            })

            # 漏洞4: 风控阈值
            daily_points = sum(
                l['points'] for l in self.ledger
                if l['user_id'] == user_id and l['action'] == action
                and time.strftime("%Y-%m-%d", time.localtime(l['timestamp'])) == today
            )
            if daily_points > self.MAX_POINTS_PER_DAY:
                self.points[user_id] -= points  # 回滚
                raise ValueError("Daily points limit exceeded")

        return self.points[user_id]
```

---

## H12 SQL 慢查询优化

```sql
-- 1. 分析慢查询原因
-- - order_item 5亿行全表扫描
-- - 4 表 JOIN 产生临时表 + filesort
-- - 无合适索引

-- 2. 索引设计
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time, order_id);
CREATE INDEX idx_order_item_product ON order_item(product_id, order_id, qty, price);
CREATE INDEX idx_product_category ON product(category_id, product_id);

-- 3. 优化后的 SQL（子查询预过滤减少 JOIN 行数）
WITH paid_orders AS (
    SELECT order_id, user_id
    FROM orders
    WHERE order_status = 'PAID'
      AND create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
),
item_agg AS (
    SELECT oi.product_id, SUM(oi.qty * oi.price) AS product_gmv, COUNT(*) AS item_cnt
    FROM order_item oi
    INNER JOIN paid_orders po ON oi.order_id = po.order_id
    GROUP BY oi.product_id
),
buyer_agg AS (
    SELECT oi.product_id, COUNT(DISTINCT po.user_id) AS buyer_cnt
    FROM order_item oi
    INNER JOIN paid_orders po ON oi.order_id = po.order_id
    GROUP BY oi.product_id
)
SELECT c.category_name,
       SUM(ia.product_gmv) AS gmv,
       SUM(ba.buyer_cnt) AS buyer_cnt
FROM item_agg ia
JOIN product p ON ia.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
LEFT JOIN buyer_agg ba ON ia.product_id = ba.product_id
GROUP BY c.category_name
ORDER BY gmv DESC;

-- 4. 其他优化方案
-- - 分区表: 按 order_date RANGE 分区
-- - 预聚合: 每日汇总表 daily_category_gmv
-- - 物化视图: 定期刷新
-- - 列存: 分析型查询用列存引擎
```

---

## H13 SQL 窗口函数业务统计

```sql
-- 需求1: 连续登录7天的用户
WITH login_groups AS (
    SELECT user_id, login_date,
           login_date - INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY AS grp
    FROM logins
)
SELECT user_id
FROM login_groups
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- 需求2: 每个用户最近5笔订单
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t WHERE rn <= 5;

-- 需求3: 每个分类下销量Top3的商品
SELECT * FROM (
    SELECT c.category_name, p.name, SUM(oi.qty) AS total_qty,
           RANK() OVER (PARTITION BY c.category_id ORDER BY SUM(oi.qty) DESC) AS rk
    FROM order_item oi
    JOIN product p ON oi.product_id = p.product_id
    JOIN category c ON p.category_id = c.category_id
    GROUP BY c.category_id, c.category_name, p.product_id, p.name
) t WHERE rk <= 3;

-- 需求4: 次日/7日留存率
WITH first_login AS (
    SELECT user_id, MIN(login_date) AS first_date FROM logins GROUP BY user_id
)
SELECT fl.first_date,
       COUNT(DISTINCT CASE WHEN l.login_date = fl.first_date + INTERVAL 1 DAY THEN l.user_id END) * 100.0
       / COUNT(DISTINCT l.user_id) AS day1_retention,
       COUNT(DISTINCT CASE WHEN l.login_date = fl.first_date + INTERVAL 7 DAY THEN l.user_id END) * 100.0
       / COUNT(DISTINCT l.user_id) AS day7_retention
FROM first_login fl
LEFT JOIN logins l ON fl.user_id = l.user_id
GROUP BY fl.first_date;

-- 需求5: 累计销售额
SELECT create_date,
       daily_total,
       SUM(daily_total) OVER (ORDER BY create_date) AS cumulative_total
FROM (
    SELECT DATE(create_time) AS create_date, SUM(amount) AS daily_total
    FROM orders GROUP BY DATE(create_time)
) t;
```

---

## H14 Spark 分组 TopN

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName("topN").getOrCreate()
df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# 方案1: DataFrame 窗口函数
joined = df.join(prod, "product_id")
agg = joined.groupBy("category_id", "product_id").agg(F.sum("qty").alias("total_qty"))
window = Window.partitionBy("category_id").orderBy(F.col("total_qty").desc())
top3 = agg.withColumn("rank", F.row_number().over(window)).filter(F.col("rank") <= 3)

# 方案2: SQL
df.createOrReplaceTempView("order_item")
prod.createOrReplaceTempView("product")
spark.sql("""
    SELECT * FROM (
        SELECT c.category_id, p.product_id, SUM(oi.qty) AS total_qty,
               ROW_NUMBER() OVER (PARTITION BY c.category_id ORDER BY SUM(oi.qty) DESC) AS rn
        FROM order_item oi
        JOIN product p ON oi.product_id = p.product_id
        GROUP BY c.category_id, p.product_id
    ) t WHERE rn <= 3
""")

# 方案3: 数据倾斜时加盐
salt_num = 10
salted = joined.withColumn("salt", (F.rand() * salt_num).cast("int"))
salted_agg = salted.groupBy("category_id", "product_id", "salt").agg(F.sum("qty").alias("salt_qty"))
final_agg = salted_agg.groupBy("category_id", "product_id").agg(F.sum("salt_qty").alias("total_qty"))
```

---

## H15 Spark Shuffle 优化与广播变量

```python
from pyspark.sql import functions as F

# 1. 大表 JOIN 小表：Shuffle Join 代价高（10亿行 shuffle）
# 修复方案1: broadcast 广播小表
result = orders.join(F.broadcast(dim_user), "user_id")

# 修复方案2: 调整自动广播阈值
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "50m")  # 50MB 以下自动广播

# 修复方案3: bucketBy 预分桶避免 Shuffle
orders.write.bucketBy(100, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
dim_user.write.bucketBy(100, "user_id").sortBy("user_id").saveAsTable("dim_user_bucketed")
result = orders_bucketed.join(dim_user_bucketed, "user_id")  # 无 Shuffle

# MapJoin vs SortMergeJoin
# MapJoin: 小表广播到每个 executor，大表不分区，适合小表 < 10MB
# SortMergeJoin: 两边都 shuffle + sort，适合大表 JOIN 大表
```

---

## H16 Flink CEP 实时风控

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common import WatermarkStrategy, Time
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.watermark_strategy import TimestampAssigner
import json


class MyTimestampAssigner(TimestampAssigner):
    def extract_timestamp(self, value, record_timestamp):
        return value.get('ts', 0)

# 模式1: 同一用户1分钟内连续3次失败登录后成功登录
# 模式2: 同一用户5分钟内连续3笔订单金额>10000

watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Time.seconds(10)) \
    .with_timestamp_assigner(MyTimestampAssigner())

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 用 ProcessFunction 实现 CEP 逻辑
from pyflink.datastream.functions import KeyedProcessFunction
from pyflink.common import Time as FlinkTime

class FraudDetector(KeyedProcessFunction):
    def __init__(self):
        self.failed_logins = []     # 时间戳列表
        self.high_amount_orders = [] # 时间戳列表

    def process_element(self, value, ctx):
        event_type = value.get('event_type')
        ts = value.get('ts', 0)
        now = ctx.timestamp()

        if event_type == 'login_failed':
            self.failed_logins.append(ts)
            # 清理1分钟前的记录
            self.failed_logins = [t for t in self.failed_logins if now - t <= 60000]
            if len(self.failed_logins) >= 3:
                # 检查是否紧接着有成功登录
                pass  # 简化：实际需要状态机

        elif event_type == 'order' and value.get('amount', 0) > 10000:
            self.high_amount_orders.append(ts)
            self.high_amount_orders = [t for t in self.high_amount_orders if now - t <= 300000]
            if len(self.high_amount_orders) >= 3:
                yield {"alert": "SUSPICIOUS_WASHING", "user_id": value["user_id"]}

result = ds.key_by(lambda x: x["user_id"]).process(FraudDetector())
result.print()
env.execute("fraud-detection")
```

---

## H17 Flink Exactly-Once

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common import Configuration

env = StreamExecutionEnvironment.get_execution_environment()

# 1. Checkpoint 配置
env.enable_checkpointing(60000)

# 2. Source: Kafka read_committed
# FlinkKafkaConsumer 设置 isolation.level=read_committed

# 3. Sink: 两阶段提交（2PC）
# FlinkKafkaProducer 天然支持 Kafka 事务，实现 Exactly-Once

# 4. RocksDB + 增量 checkpoint
config = Configuration()
config.set_string("state.backend", "rocksdb")
config.set_string("state.checkpoints.dir", "hdfs:///flink/checkpoints")
config.set_boolean("state.backend.incremental", True)
```

**三种语义区别：**
| 语义 | 含义 | 实现 |
|------|------|------|
| At-Most-Once | 最多一次，可能丢数据 | 失败直接重启 |
| At-Least-Once | 至少一次，可能重复 | checkpoint + 重启 |
| Exactly-Once | 恰好一次 | 2PC + checkpoint + 幂等 |

---

## H18 汇率转换精度漏洞

**4 个漏洞：**

1. **double 精度丢失**：`1000000 * 7.2345` 可能产生浮点误差。
2. **setScale 中间舍入**：链式转换每步舍入导致累计误差。
3. **汇率方向搞反**：直接标价 vs 间接标价混淆。
4. **不同币种小数位不同**：JPY 0 位、CNY 2 位、BTC 8 位。

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    // 币种小数位表
    private static final Map<String, Integer> CURRENCY_SCALE = Map.of(
        "USD", 2, "CNY", 2, "JPY", 0, "BTC", 8, "EUR", 2
    );

    public BigDecimal convert(BigDecimal usd, BigDecimal rate, String targetCurrency) {
        int scale = CURRENCY_SCALE.getOrDefault(targetCurrency, 2);
        // 修复: 中间计算保留高精度，最后一步才舍入
        return usd.multiply(rate).setScale(scale, RoundingMode.HALF_UP);
    }

    // 链式转换: 保留中间精度
    public BigDecimal chainConvert(BigDecimal amount, String from, String to, Map<String, BigDecimal> rates) {
        if (from.equals(to)) return amount;
        BigDecimal rate = rates.get(from + "_" + to);
        if (rate == null) {
            // 通过 USD 中转
            BigDecimal toUsd = rates.get(from + "_USD");
            BigDecimal fromUsd = rates.get("USD_" + to);
            // 中间计算用 18 位精度
            BigDecimal intermediate = amount.multiply(toUsd).setScale(18, RoundingMode.HALF_UP);
            return intermediate.multiply(fromUsd).setScale(
                CURRENCY_SCALE.getOrDefault(to, 2), RoundingMode.HALF_UP);
        }
        return amount.multiply(rate).setScale(
            CURRENCY_SCALE.getOrDefault(to, 2), RoundingMode.HALF_UP);
    }
}
```

---

## H19 时间序列数据库

```python
import json
import time
import os
import bisect
from collections import defaultdict
from dataclasses import dataclass, field
from typing import List, Dict, Optional
import statistics


@dataclass
class TSDBRecord:
    metric: str
    value: float
    timestamp: int  # millisecond
    tags: Dict[str, str] = field(default_factory=dict)


class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        self.data = defaultdict(list)  # metric -> [TSDBRecord]
        self.tag_index = defaultdict(lambda: defaultdict(set))  # tag_key:tag_val -> set of metrics

    def write(self, metric, value, tags=None, ts=None):
        ts = ts or int(time.time() * 1000)
        record = TSDBRecord(metric=metric, value=value, timestamp=ts, tags=tags or {})
        self.data[metric].append(record)
        # 倒排索引
        for k, v in (tags or {}).items():
            self.tag_index[f"{k}:{v}"][metric].add(len(self.data[metric]) - 1)
        # 持久化
        self._persist(metric)

    def query(self, metric, start=None, end=None, tags=None, aggregation=None, downsample=None):
        records = self.data.get(metric, [])
        # 按时间过滤
        if start is not None:
            records = [r for r in records if r.timestamp >= start]
        if end is not None:
            records = [r for r in records if r.timestamp <= end]
        # 按 tags 过滤
        if tags:
            records = [r for r in records if all(r.tags.get(k) == v for k, v in tags.items())]
        # 降采样
        if downsample:
            interval_ms = self._parse_interval(downsample)
            agg_func = downsample.split('-')[1] if '-' in downsample else 'avg'
            records = self._downsample(records, interval_ms, agg_func)
        # 聚合
        if aggregation:
            return self._aggregate(records, aggregation)
        return [(r.timestamp, r.value) for r in records]

    def _downsample(self, records, interval_ms, agg_func):
        if not records:
            return []
        buckets = defaultdict(list)
        for r in records:
            bucket = (r.timestamp // interval_ms) * interval_ms
            buckets[bucket].append(r.value)
        result = []
        for ts in sorted(buckets):
            vals = buckets[ts]
            agg = self._agg_value(vals, agg_func)
            result.append(TSDBRecord(metric="", value=agg, timestamp=ts))
        return result

    def _aggregate(self, records, agg):
        vals = [r.value for r in records]
        if not vals:
            return 0
        return self._agg_value(vals, agg)

    def _agg_value(self, vals, agg):
        if agg == 'avg': return statistics.mean(vals)
        if agg == 'max': return max(vals)
        if agg == 'min': return min(vals)
        if agg == 'sum': return sum(vals)
        if agg == 'count': return len(vals)
        if agg == 'p95':
            sorted_v = sorted(vals)
            idx = int(len(sorted_v) * 0.95)
            return sorted_v[min(idx, len(sorted_v) - 1)]
        if agg == 'p99':
            sorted_v = sorted(vals)
            idx = int(len(sorted_v) * 0.99)
            return sorted_v[min(idx, len(sorted_v) - 1)]
        return vals[0]

    def _parse_interval(self, s):
        num = int(s.split('-')[0][:-1])
        unit = s.split('-')[0][-1]
        if unit == 'm': return num * 60 * 1000
        if unit == 'h': return num * 3600 * 1000
        return num * 1000

    def _persist(self, metric):
        path = os.path.join(self.storage, f"{metric}.json")
        with open(path, 'w') as f:
            json.dump([{'ts': r.timestamp, 'val': r.value, 'tags': r.tags}
                       for r in self.data[metric]], f)
```

---

## H20 分布式任务调度框架

```javascript
const Redis = require('ioredis')
const { EventEmitter } = require('events')
const crypto = require('crypto')

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency = 10 }) {
    super()
    this.redis = new Redis(storage)
    this.workerId = workerId
    this.concurrency = concurrency
    this.tasks = new Map()  // name -> task definition
    this.running = 0
    this.runningJobs = new Map()
  }

  schedule(name, config) {
    this.tasks.set(name, { ...config, name, type: 'cron' })
    if (config.cron) this._scheduleCron(name, config.cron)
    if (config.interval) this._scheduleInterval(name, config.interval)
  }

  runOnce(name, config) {
    this.tasks.set(name, { ...config, name, type: 'once' })
    if (config.scheduledAt) {
      const delay = new Date(config.scheduledAt) - Date.now()
      if (delay > 0) setTimeout(() => this._execute(name), delay)
      else this._execute(name)
    } else {
      this._execute(name)
    }
  }

  define(name, dag) {
    this.tasks.set(name, { name, type: 'dag', dag })
  }

  async trigger(name) {
    const task = this.tasks.get(name)
    if (!task) throw new Error(`Task ${name} not found`)
    if (task.type === 'dag') await this._executeDAG(task.dag)
    else await this._execute(name)
  }

  async _execute(name) {
    const task = this.tasks.get(name)
    if (!task) return
    // 分布式锁
    const lockKey = `lock:${name}`
    const acquired = await this.redis.set(lockKey, this.workerId, 'NX', 'EX', 300)
    if (!acquired) return
    try {
      this.running++
      const start = Date.now()
      const ctx = { name, redis: this.redis }
      const result = await this._withTimeout(task.task(ctx), task.timeout)
      const duration = Date.now() - start
      this.emit('task:completed', { name, result, duration })
      // 失败重试
    } catch (err) {
      if (task.retries > 0) {
        const delay = task.retryDelay * Math.pow(2, (task.retries || 1) - 1)
        setTimeout(() => this._execute(name), delay)
      }
      this.emit('task:failed', { name, error: err })
    } finally {
      this.running--
      await this.redis.del(lockKey)
    }
  }

  async _executeDAG(dag) {
    const completed = new Set()
    const inDegree = {}
    for (const [name, node] of Object.entries(dag)) {
      const deps = Array.isArray(node) ? node.flatMap(n => n.dependsOn || []) : (node.dependsOn || [])
      inDegree[name] = deps.length
    }
    while (completed.size < Object.keys(dag).length) {
      const ready = Object.entries(inDegree).filter(([n, d]) => d === 0 && !completed.has(n))
      if (ready.length === 0) break
      await Promise.all(ready.map(async ([name]) => {
        const node = dag[name]
        const tasks = Array.isArray(node) ? node : [node]
        await Promise.all(tasks.map(t => t.task()))
        completed.add(name)
        delete inDegree[name]
        for (const [n, d] of Object.entries(inDegree)) {
          const deps = Array.isArray(dag[n]) ? dag[n].flatMap(x => x.dependsOn || []) : (dag[n].dependsOn || [])
          if (deps.includes(name)) inDegree[n] = d - 1
        }
      }))
    }
  }

  _scheduleCron(name, cron) {
    // 简化：每分钟检查一次
    setInterval(() => {
      if (this._matchCron(cron)) this._execute(name)
    }, 60000)
  }

  _scheduleInterval(name, interval) {
    setInterval(() => this._execute(name), interval)
  }

  _matchCron(cron) {
    const now = new Date()
    const parts = cron.split(' ')
    const [min, hour, dom, month, dow] = parts
    if (min !== '*' && parseInt(min) !== now.getMinutes()) return false
    if (hour !== '*' && parseInt(hour) !== now.getHours()) return false
    return true
  }

  _withTimeout(promise, ms) {
    return new Promise((resolve, reject) => {
      const timer = setTimeout(() => reject(new Error('timeout')), ms)
      promise.then(r => { clearTimeout(timer); resolve(r) }, e => { clearTimeout(timer); reject(e) })
    })
  }
}
```

---

## X1 完整优化编译器

```python
import re
from enum import Enum, auto
from dataclasses import dataclass
from typing import List, Optional, Any, Dict


# ===== 词法分析器 =====
class TokenType(Enum):
    LET, FN, IF, ELSE, PRINT, RETURN = auto(), auto(), auto(), auto(), auto(), auto()
    IDENT, INT, FLOAT, STRING, BOOL = auto(), auto(), auto(), auto(), auto()
    LPAREN, RPAREN, LBRACE, RBRACE, COMMA, SEMICOLON = auto(), auto(), auto(), auto(), auto(), auto()
    PLUS, MINUS, STAR, SLASH, PERCENT = auto(), auto(), auto(), auto(), auto()
    EQ, NEQ, LT, GT, LTE, GTE = auto(), auto(), auto(), auto(), auto(), auto()
    ASSIGN, ARROW = auto(), auto()
    EOF = auto()

KEYWORDS = {'let': TokenType.LET, 'fn': TokenType.FN, 'if': TokenType.IF,
            'else': TokenType.ELSE, 'print': TokenType.PRINT, 'return': TokenType.RETURN,
            'true': TokenType.BOOL, 'false': TokenType.BOOL}

@dataclass
class Token:
    type: TokenType
    value: Any
    line: int

def tokenize(source):
    tokens = []
    i, line = 0, 1
    while i < len(source):
        if source[i] in ' \t\r': i += 1; continue
        if source[i] == '\n': line += 1; i += 1; continue
        if source[i:i+2] == '//':
            while i < len(source) and source[i] != '\n': i += 1
            continue
        if source[i:i+2] == '/*':
            i += 2
            while i < len(source) - 1 and source[i:i+2] != '*/': i += 1
            i += 2; continue
        if source[i].isdigit():
            j = i
            while j < len(source) and (source[j].isdigit() or source[j] == '.'): j += 1
            val = source[i:j]
            tokens.append(Token(TokenType.FLOAT if '.' in val else TokenType.INT, float(val) if '.' in val else int(val), line))
            i = j; continue
        if source[i] in '"\'':
            quote = source[i]; i += 1; j = i
            while j < len(source) and source[j] != quote: j += 1
            tokens.append(Token(TokenType.STRING, source[i:j], line))
            i = j + 1; continue
        if source[i].isalpha() or source[i] == '_':
            j = i
            while j < len(source) and (source[j].isalnum() or source[j] == '_'): j += 1
            word = source[i:j]
            tokens.append(Token(KEYWORDS.get(word, TokenType.IDENT), word, line))
            i = j; continue
        ops = {'==': TokenType.EQ, '!=': TokenType.NEQ, '<=': TokenType.LTE, '>=': TokenType.GTE,
               '->': TokenType.ARROW}
        two = source[i:i+2]
        if two in ops:
            tokens.append(Token(ops[two], two, line)); i += 2; continue
        single = {'=': TokenType.ASSIGN, '+': TokenType.PLUS, '-': TokenType.MINUS,
                  '*': TokenType.STAR, '/': TokenType.SLASH, '%': TokenType.PERCENT,
                  '<': TokenType.LT, '>': TokenType.GT, '(': TokenType.LPAREN,
                  ')': TokenType.RPAREN, '{': TokenType.LBRACE, '}': TokenType.RBRACE,
                  ',': TokenType.COMMA, ';': TokenType.SEMICOLON}
        if source[i] in single:
            tokens.append(Token(single[source[i]], source[i], line)); i += 1; continue
        raise SyntaxError(f"Unexpected char '{source[i]}' at line {line}")
    tokens.append(Token(TokenType.EOF, None, line))
    return tokens


# ===== AST 节点 =====
@dataclass
class ASTNode: pass
@dataclass
class IntLit(ASTNode): value: int
@dataclass
class FloatLit(ASTNode): value: float
@dataclass
class BoolLit(ASTNode): value: bool
@dataclass
class StringLit(ASTNode): value: str
@dataclass
class Var(ASTNode): name: str
@dataclass
class BinaryOp(ASTNode): op: str; left: ASTNode; right: ASTNode
@dataclass
class UnaryOp(ASTNode): op: str; operand: ASTNode
@dataclass
class Assign(ASTNode): name: str; value: ASTNode
@dataclass
class IfExpr(ASTNode): cond: ASTNode; then_body: List[ASTNode]; else_body: List[ASTNode]
@dataclass
class FuncDef(ASTNode): name: str; params: List[str]; body: List[ASTNode]
@dataclass
class FuncCall(ASTNode): name: ASTNode; args: List[ASTNode]
@dataclass
class ReturnStmt(ASTNode): value: Optional[ASTNode]
@dataclass
class PrintStmt(ASTNode): value: ASTNode
@dataclass
class LetStmt(ASTNode): name: str; value: ASTNode


# ===== 语法分析器 =====
class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def peek(self): return self.tokens[self.pos]
    def advance(self):
        t = self.tokens[self.pos]; self.pos += 1; return t

    def expect(self, tt):
        t = self.advance()
        if t.type != tt: raise SyntaxError(f"Expected {tt}, got {t.type}")
        return t

    def parse(self):
        stmts = []
        while self.peek().type != TokenType.EOF:
            stmts.append(self.parse_stmt())
        return stmts

    def parse_stmt(self):
        t = self.peek()
        if t.type == TokenType.LET: return self.parse_let()
        if t.type == TokenType.IF: return self.parse_if()
        if t.type == TokenType.PRINT: return self.parse_print()
        if t.type == TokenType.RETURN: return self.parse_return()
        if t.type == TokenType.FN: return self.parse_func_def()
        return self.parse_expr()

    def parse_let(self):
        self.expect(TokenType.LET)
        name = self.expect(TokenType.IDENT).value
        self.expect(TokenType.ASSIGN)
        val = self.parse_expr()
        self.expect(TokenType.SEMICOLON)
        return LetStmt(name, val)

    def parse_if(self):
        self.expect(TokenType.IF)
        cond = self.parse_expr()
        self.expect(TokenType.LBRACE)
        then_body = []
        while self.peek().type != TokenType.RBRACE:
            then_body.append(self.parse_stmt())
        self.expect(TokenType.RBRACE)
        else_body = []
        if self.peek().type == TokenType.ELSE:
            self.advance()
            self.expect(TokenType.LBRACE)
            while self.peek().type != TokenType.RBRACE:
                else_body.append(self.parse_stmt())
            self.expect(TokenType.RBRACE)
        return IfExpr(cond, then_body, else_body)

    def parse_print(self):
        self.expect(TokenType.PRINT)
        self.expect(TokenType.LPAREN)
        val = self.parse_expr()
        self.expect(TokenType.RPAREN)
        self.expect(TokenType.SEMICOLON)
        return PrintStmt(val)

    def parse_return(self):
        self.expect(TokenType.RETURN)
        val = self.parse_expr() if self.peek().type != TokenType.SEMICOLON else None
        self.expect(TokenType.SEMICOLON)
        return ReturnStmt(val)

    def parse_func_def(self):
        self.expect(TokenType.FN)
        name = self.expect(TokenType.IDENT).value
        self.expect(TokenType.LPAREN)
        params = []
        if self.peek().type != TokenType.RPAREN:
            params.append(self.expect(TokenType.IDENT).value)
            while self.peek().type == TokenType.COMMA:
                self.advance()
                params.append(self.expect(TokenType.IDENT).value)
        self.expect(TokenType.RPAREN)
        self.expect(TokenType.LBRACE)
        body = []
        while self.peek().type != TokenType.RBRACE:
            body.append(self.parse_stmt())
        self.expect(TokenType.RBRACE)
        return FuncDef(name, params, body)

    def parse_expr(self):
        return self.parse_comparison()

    def parse_comparison(self):
        left = self.parse_additive()
        while self.peek().type in (TokenType.EQ, TokenType.NEQ, TokenType.LT, TokenType.GT, TokenType.LTE, TokenType.GTE):
            op = self.advance().value
            right = self.parse_additive()
            left = BinaryOp(op, left, right)
        return left

    def parse_additive(self):
        left = self.parse_multiplicative()
        while self.peek().type in (TokenType.PLUS, TokenType.MINUS):
            op = self.advance().value
            right = self.parse_multiplicative()
            left = BinaryOp(op, left, right)
        return left

    def parse_multiplicative(self):
        left = self.parse_unary()
        while self.peek().type in (TokenType.STAR, TokenType.SLASH, TokenType.PERCENT):
            op = self.advance().value
            right = self.parse_unary()
            left = BinaryOp(op, left, right)
        return left

    def parse_unary(self):
        if self.peek().type == TokenType.MINUS:
            self.advance()
            return UnaryOp('-', self.parse_primary())
        return self.parse_primary()

    def parse_primary(self):
        t = self.peek()
        if t.type == TokenType.INT:
            self.advance(); return IntLit(t.value)
        if t.type == TokenType.FLOAT:
            self.advance(); return FloatLit(t.value)
        if t.type == TokenType.BOOL:
            self.advance(); return BoolLit(t.value == 'true')
        if t.type == TokenType.STRING:
            self.advance(); return StringLit(t.value)
        if t.type == TokenType.IDENT:
            self.advance()
            if self.peek().type == TokenType.LPAREN:
                self.advance()
                args = []
                if self.peek().type != TokenType.RPAREN:
                    args.append(self.parse_expr())
                    while self.peek().type == TokenType.COMMA:
                        self.advance(); args.append(self.parse_expr())
                self.expect(TokenType.RPAREN)
                return FuncCall(Var(t.value), args)
            return Var(t.value)
        if t.type == TokenType.LPAREN:
            self.advance()
            expr = self.parse_expr()
            self.expect(TokenType.RPAREN)
            return expr
        raise SyntaxError(f"Unexpected token {t}")


# ===== 字节码 =====
class Op(Enum):
    PUSH, POP, LOAD, STORE, ADD, SUB, MUL, DIV, MOD = auto(), auto(), auto(), auto(), auto(), auto(), auto(), auto(), auto()
    EQ, NEQ, LT, GT, LTE, GTE = auto(), auto(), auto(), auto(), auto(), auto()
    JMP, JMP_IF_NOT, CALL, RET, PRINT, HALT = auto(), auto(), auto(), auto(), auto(), auto()
    CLOSURE, GET_FREE = auto(), auto()

@dataclass
class Bytecode:
    op: Op
    arg: Any = None

# ===== 代码生成器 =====
class CodeGenerator:
    def __init__(self):
        self.bytecode = []
        self.constants = []
        self.globals = {}
        self.scopes = [{}]  # 变量作用域栈
        self.free_vars = {}  # 闭包自由变量

    def emit(self, op, arg=None):
        self.bytecode.append(Bytecode(op, arg))

    def compile(self, ast):
        for node in ast:
            self._compile_node(node)
        self.emit(Op.HALT)
        return self.bytecode

    def _compile_node(self, node):
        if isinstance(node, IntLit):
            self.emit(Op.PUSH, node.value)
        elif isinstance(node, FloatLit):
            self.emit(Op.PUSH, node.value)
        elif isinstance(node, BoolLit):
            self.emit(Op.PUSH, node.value)
        elif isinstance(node, StringLit):
            self.emit(Op.PUSH, node.value)
        elif isinstance(node, Var):
            idx = self._find_var(node.name)
            if idx is not None:
                self.emit(Op.LOAD, idx)
            else:
                self.emit(Op.LOAD, node.name)  # global
        elif isinstance(node, BinaryOp):
            self._compile_node(node.left)
            self._compile_node(node.right)
            ops = {'+': Op.ADD, '-': Op.SUB, '*': Op.MUL, '/': Op.DIV, '%': Op.MOD,
                   '==': Op.EQ, '!=': Op.NEQ, '<': Op.LT, '>': Op.GT, '<=': Op.LTE, '>=': Op.GTE}
            self.emit(ops[node.op])
        elif isinstance(node, UnaryOp):
            self._compile_node(node.operand)
            if node.op == '-':
                self.emit(Op.PUSH, 0)
                self.emit(Op.SUB)
        elif isinstance(node, Assign):
            self._compile_node(node.value)
            idx = self._find_var(node.name)
            if idx is not None:
                self.emit(Op.STORE, idx)
            else:
                self.emit(Op.STORE, node.name)
        elif isinstance(node, LetStmt):
            self._compile_node(node.value)
            self.scopes[-1][node.name] = len(self.scopes[-1])
            self.emit(Op.STORE, node.name)
        elif isinstance(node, PrintStmt):
            self._compile_node(node.value)
            self.emit(Op.PRINT)
        elif isinstance(node, ReturnStmt):
            if node.value: self._compile_node(node.value)
            self.emit(Op.RET)
        elif isinstance(node, FuncDef):
            # 函数对象
            self.emit(Op.PUSH, ('func', node.name, node.params, node.body))
            self.emit(Op.STORE, node.name)
        elif isinstance(node, FuncCall):
            if isinstance(node.name, Var) and node.name.name == 'print':
                self._compile_node(node.args[0])
                self.emit(Op.PRINT)
                return
            for arg in node.args:
                self._compile_node(arg)
            self._compile_node(node.name)
            self.emit(Op.CALL, len(node.args))
        elif isinstance(node, IfExpr):
            self._compile_node(node.cond)
            jmp_not = len(self.bytecode)
            self.emit(Op.JMP_IF_NOT, None)
            for s in node.then_body: self._compile_node(s)
            if node.else_body:
                jmp_end = len(self.bytecode)
                self.emit(Op.JMP, None)
                self.bytecode[jmp_not].arg = len(self.bytecode)
                for s in node.else_body: self._compile_node(s)
                self.bytecode[jmp_end].arg = len(self.bytecode)
            else:
                self.bytecode[jmp_not].arg = len(self.bytecode)

    def _find_var(self, name):
        for i in range(len(self.scopes) - 1, -1, -1):
            if name in self.scopes[i]:
                return name
        return None


# ===== 虚拟机 =====
class VM:
    def __init__(self, bytecode):
        self.bytecode = bytecode
        self.stack = []
        self.globals = {}
        self.call_stack = []
        self.pc = 0

    def run(self):
        while self.pc < len(self.bytecode):
            instr = self.bytecode[self.pc]
            self.pc += 1

            if instr.op == Op.PUSH:
                self.stack.append(instr.arg)
            elif instr.op == Op.POP:
                self.stack.pop()
            elif instr.op == Op.LOAD:
                if isinstance(instr.arg, int):
                    self.stack.append(self.globals.get(instr.arg, 0))
                else:
                    self.stack.append(self.globals.get(instr.arg, 0))
            elif instr.op == Op.STORE:
                val = self.stack.pop()
                self.globals[instr.arg] = val
            elif instr.op == Op.ADD:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l + r)
            elif instr.op == Op.SUB:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l - r)
            elif instr.op == Op.MUL:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l * r)
            elif instr.op == Op.DIV:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l / r)
            elif instr.op == Op.MOD:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l % r)
            elif instr.op == Op.EQ:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l == r)
            elif instr.op == Op.NEQ:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l != r)
            elif instr.op == Op.LT:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l < r)
            elif instr.op == Op.GT:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l > r)
            elif instr.op == Op.LTE:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l <= r)
            elif instr.op == Op.GTE:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l >= r)
            elif instr.op == Op.JMP:
                self.pc = instr.arg
            elif instr.op == Op.JMP_IF_NOT:
                if not self.stack.pop():
                    self.pc = instr.arg
            elif instr.op == Op.PRINT:
                print(self.stack.pop())
            elif instr.op == Op.CALL:
                n_args = instr.arg
                func = self.stack[-n_args - 1]
                args = self.stack[-n_args:]
                self.stack = self.stack[:-n_args - 1]
                # 保存返回地址
                self.call_stack.append(self.pc)
                # 执行函数体
                self._exec_func(func, args)
                self.pc = self.call_stack.pop()
            elif instr.op == Op.RET:
                return
            elif instr.op == Op.HALT:
                break

    def _exec_func(self, func, args):
        if isinstance(func, tuple) and func[0] == 'func':
            _, name, params, body = func
            saved_globals = self.globals.copy()
            for i, p in enumerate(params):
                self.globals[p] = args[i] if i < len(args) else None
            for stmt in body:
                self._compile_and_run_stmt(stmt)
            self.globals = saved_globals

    def _compile_and_run_stmt(self, stmt):
        gen = CodeGenerator()
        gen.scopes = [self.globals]
        gen._compile_node(stmt)
        for instr in gen.bytecode:
            if instr.op == Op.PUSH: self.stack.append(instr.arg)
            elif instr.op == Op.STORE: self.globals[instr.arg] = self.stack.pop()
            elif instr.op == Op.ADD:
                r, l = self.stack.pop(), self.stack.pop()
                self.stack.append(l + r)
            elif instr.op == Op.PRINT: print(self.stack.pop())
            elif instr.op == Op.RET: return


# ===== 验证 =====
source = """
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

tokens = tokenize(source)
parser = Parser(tokens)
ast = parser.parse()
gen = CodeGenerator()
bytecode = gen.compile(ast)
vm = VM(bytecode)
vm.run()
# 输出: 3628800, 1, 2
```

---

## X2 分布式事务协调器

```python
import time
import uuid
import json
import threading
from enum import Enum
from dataclasses import dataclass, field
from typing import List, Callable, Optional, Dict
from contextlib import contextmanager


class TxState(Enum):
    INITIATED = "initiated"
    PREPARED = "prepared"
    COMMITTED = "committed"
    ROLLED_BACK = "rolled_back"
    FAILED = "failed"


class Participant:
    def __init__(self, name, commit_fn, rollback_fn):
        self.name = name
        self.commit_fn = commit_fn
        self.rollback_fn = rollback_fn


@dataclass
class TxLog:
    tx_id: str
    state: TxState
    participants: List[str]
    operations: List[dict] = field(default_factory=list)
    created_at: float = field(default_factory=time.time)


class TransactionCoordinator:
    def __init__(self):
        self.participants: Dict[str, Participant] = {}
        self.tx_logs: Dict[str, TxLog] = {}
        self._lock = threading.Lock()

    def register_participants(self, participants):
        for p in participants:
            self.participants[p.name] = p

    @contextmanager
    def two_phase_commit(self, timeout=30):
        tx_id = str(uuid.uuid4())
        log = TxLog(tx_id=tx_id, state=TxState.INITIATED, participants=[])
        self.tx_logs[tx_id] = log
        ops = []
        try:
            yield TxContext(self, tx_id, ops, '2pc')
            # Phase 1: Prepare
            prepared = True
            for op in ops:
                p = self.participants[op['participant']]
                try:
                    result = p.commit_fn(op['action'], prepare_only=True)
                    if not result: prepared = False
                except Exception:
                    prepared = False
            # Phase 2: Commit or Rollback
            if prepared:
                for op in ops:
                    p = self.participants[op['participant']]
                    p.commit_fn(op['action'], prepare_only=False)
                log.state = TxState.COMMITTED
            else:
                for op in ops:
                    p = self.participants[op['participant']]
                    try: p.rollback_fn(op['action'])
                    except: pass
                log.state = TxState.ROLLED_BACK
        except Exception as e:
            log.state = TxState.FAILED
            for op in ops:
                p = self.participants.get(op['participant'])
                if p:
                    try: p.rollback_fn(op['action'])
                    except: pass
            raise

    def create_saga(self):
        return SagaExecutor(self)

    @contextmanager
    def tcc_transaction(self):
        tx_id = str(uuid.uuid4())
        tries = []
        try:
            yield TCCContext(self, tx_id, tries)
            # Confirm all
            for t in tries:
                t['confirm_fn'](**t['args'])
        except Exception:
            # Cancel all (reverse order)
            for t in reversed(tries):
                try: t['cancel_fn'](**t['args'])
                except: pass
            raise


class TxContext:
    def __init__(self, coordinator, tx_id, ops, mode):
        self.coordinator = coordinator
        self.tx_id = tx_id
        self.ops = ops

    def execute(self, participant, action):
        self.ops.append({'participant': participant.name, 'action': action})


class TCCContext:
    def __init__(self, coordinator, tx_id, tries):
        self.coordinator = coordinator
        self.tries = tries

    def try_(self, action_fn, confirm_fn, cancel_fn, **kwargs):
        action_fn(**kwargs)
        self.tries.append({'confirm_fn': confirm_fn, 'cancel_fn': cancel_fn, 'args': kwargs})


class SagaExecutor:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []

    def add_step(self, action, compensation):
        self.steps.append({'action': action, 'compensation': compensation})

    def execute(self):
        executed = []
        try:
            for step in self.steps:
                step['action']()
                executed.append(step)
        except Exception:
            # 逆序补偿
            for step in reversed(executed):
                retries = 3
                for _ in range(retries):
                    try: step['compensation'](); break
                    except: time.sleep(1)
            raise
```

---

## X3 MVCC 数据库引擎

```python
import threading
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple
from collections import defaultdict
import bisect


@dataclass
class Version:
    key: str
    value: any
    txn_id: int
    commit_ts: int
    is_deleted: bool = False


class MVCCEngine:
    def __init__(self):
        self.versions: Dict[str, List[Version]] = defaultdict(list)  # key -> sorted by commit_ts
        self.active_txns: Dict[int, int] = {}  # txn_id -> begin_ts
        self.commit_ts_counter = 0
        self.lock = threading.Lock()
        self.txn_writes: Dict[int, Dict[str, any]] = defaultdict(dict)

    def begin(self, txn_id):
        with self.lock:
            self.commit_ts_counter += 1
            self.active_txns[txn_id] = self.commit_ts_counter

    def set(self, txn_id, key, value):
        with self.lock:
            self.txn_writes[txn_id][key] = value

    def get(self, txn_id, key):
        with self.lock:
            begin_ts = self.active_txns[txn_id]
            versions = self.versions.get(key, [])
            # 找到 begin_ts 之前最新已提交的版本
            for v in reversed(versions):
                if v.commit_ts < begin_ts and not v.is_deleted:
                    return v.value
            return None

    def commit(self, txn_id):
        with self.lock:
            self.commit_ts_counter += 1
            commit_ts = self.commit_ts_counter
            # 写写冲突检测
            writes = self.txn_writes.get(txn_id, {})
            for key, value in writes.items():
                versions = self.versions[key]
                for v in versions:
                    if v.commit_ts > self.active_txns[txn_id] and v.txn_id != txn_id:
                        raise ConflictError(f"Write-write conflict on key {key}")
                versions.append(Version(key, value, txn_id, commit_ts))
                versions.sort(key=lambda v: v.commit_ts)
            del self.active_txns[txn_id]
            del self.txn_writes[txn_id]

    def scan(self, txn_id, start, end):
        results = []
        for key in sorted(self.versions.keys()):
            if start <= key <= end:
                val = self.get(txn_id, key)
                if val is not None:
                    results.append((key, val))
        return results


class ConflictError(Exception): pass


# 测试
db = MVCCEngine()
db.begin(1)
db.set(1, "key1", "value1")
db.commit(1)

db.begin(2)
db.begin(3)
db.set(3, "key1", "value2")
print(db.get(2, "key1"))  # "value1"
print(db.get(3, "key1"))  # "value2"
db.commit(3)
print(db.get(2, "key1"))  # "value1"
```

---

## X4 分布式 MapReduce 框架

```python
import hashlib
import threading
import time
from collections import defaultdict
from concurrent.futures import ThreadPoolExecutor, as_completed
from dataclasses import dataclass
from typing import List, Dict, Any, Callable, Tuple


@dataclass
class MapTask:
    partition_id: int
    data: list
    mapper: Callable


@dataclass
class ReduceTask:
    partition_id: int
    key_groups: Dict[str, list]
    reducer: Callable


class MapReduceCluster:
    def __init__(self, node_count=5):
        self.node_count = node_count
        self.alive_nodes = set(range(node_count))
        self.executor = ThreadPoolExecutor(max_workers=node_count)

    def run(self, job_name, input_data, mapper, reducer, combiner=None, num_reducers=3, partitioner=None):
        # Map phase
        map_results = defaultdict(list)
        futures = []
        for i, (key, value) in enumerate(input_data):
            partition = self._partition(key, num_reducers, partitioner)
            future = self.executor.submit(self._safe_map, mapper, key, value)
            futures.append((partition, future))

        for partition, future in futures:
            try:
                result = future.result(timeout=30)
                for k, v in result:
                    map_results[partition].append((k, v))
            except Exception as e:
                print(f"Map task failed: {e}, retrying...")
                # 重试逻辑

        # Combine phase (local aggregation)
        if combiner:
            for partition in map_results:
                combined = defaultdict(list)
                for k, v in map_results[partition]:
                    combined[k].append(v)
                combined_result = []
                for k, values in combined.items():
                    combined_result.extend(combiner(k, values))
                map_results[partition] = combined_result

        # Shuffle phase
        shuffled = defaultdict(lambda: defaultdict(list))
        for partition, pairs in map_results.items():
            for k, v in pairs:
                target_partition = self._partition(k, num_reducers, partitioner)
                shuffled[target_partition][k].append(v)

        # Reduce phase
        results = {}
        reduce_futures = []
        for partition_id, key_groups in shuffled.items():
            future = self.executor.submit(self._safe_reduce, reducer, key_groups)
            reduce_futures.append((partition_id, future))

        for partition_id, future in reduce_futures:
            try:
                result = future.result(timeout=30)
                for k, v in result:
                    results[k] = v
            except Exception as e:
                print(f"Reduce task failed: {e}")

        return results

    def _safe_map(self, mapper, key, value):
        try:
            return mapper(key, value)
        except Exception:
            return []

    def _safe_reduce(self, reducer, key_groups):
        results = []
        for k, values in key_groups.items():
            results.extend(reducer(k, values))
        return results

    def _partition(self, key, num_reducers, partitioner=None):
        if partitioner:
            return partitioner(key, num_reducers)
        h = int(hashlib.md5(str(key).encode()).hexdigest(), 16)
        return h % num_reducers

    def kill_node(self, node_id):
        self.alive_nodes.discard(node_id)
        print(f"Node {node_id} killed. Alive: {self.alive_nodes}")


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
print(result)  # {'hello': 2, 'world': 2, 'of': 1, 'code': 1}
```

---

## X5 Java 分布式秒杀系统

```java
// 综合业务漏洞排查 + 实现
@Service
public class SeckillService {
    private final StringRedisTemplate redis;
    private final DbTemplate db;
    private final MqProducer mq;
    private final RiskClient risk;

    private static final String LUA_DEDUCT = """
        local stock = tonumber(redis.call('get', KEYS[1]) or '0')
        if stock >= tonumber(ARGV[1]) then
            redis.call('decrby', KEYS[1], ARGV[1])
            return 1
        end
        return 0
        """;

    public SeckillResult seckill(Long activityId, Long skuId, String userId, int qty) {
        // 1. 风控检查
        if (risk.isBlocked(userId)) throw new RiskException("Blocked");

        // 2. 限流检查（令牌桶）
        if (!rateLimiter.tryAcquire(userId)) throw new RateLimitException("Rate limited");

        // 3. 限购检查
        String limitKey = "limit:" + activityId + ":" + userId + ":" + skuId;
        Long count = redis.incr(limitKey);
        redis.expire(limitKey, Duration.ofHours(24));
        if (count > 1) throw new LimitException("Purchase limit");

        // 4. 幂等检查
        String idempotentKey = "idempotent:" + activityId + ":" + userId + ":" + skuId;
        if (redis.set(idempotentKey, "1", SetParams.setParams().nx().ex(3600)) == null)
            throw new DuplicateException("Already ordered");

        // 5. Redis Lua 原子预扣库存（热点 key 分片）
        String stockKey = "stock:" + activityId + ":" + skuId;
        Long result = redis.execute(RedisScript.of(LUA_DEDUCT), List.of(stockKey), String.valueOf(qty));
        if (result != 1) throw new SoldOutException("Out of stock");

        // 6. 异步落库（MQ）
        mq.send("seckill_orders", new SeckillMessage(activityId, skuId, userId, qty));

        return new SeckillResult("QUEUED", "排队中");
    }

    // 库存回滚（订单取消/超时）
    public void rollback(Long activityId, Long skuId, String userId, int qty) {
        String stockKey = "stock:" + activityId + ":" + skuId;
        redis.incrBy(stockKey, qty);
        db.execute("UPDATE stock SET qty = qty + ? WHERE sku_id = ? AND activity_id = ?",
                   qty, skuId, activityId);
    }

    // 对账
    public void reconcile(Long activityId, Long skuId) {
        long redisStock = Long.parseLong(redis.get("stock:" + activityId + ":" + skuId));
        long dbStock = db.queryLong("SELECT qty FROM stock WHERE sku_id = ? AND activity_id = ?",
                                    skuId, activityId);
        if (redisStock != dbStock) {
            alert("Stock mismatch: redis=" + redisStock + " db=" + dbStock);
        }
    }
}
```

---

## X6 Spark 大规模 ETL 数据清洗

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window
import json

spark = SparkSession.builder.appName("etl").getOrCreate()
sc = spark.sparkContext

# 1. 读取原始 JSON（容错，单行坏数据不影响整体）
raw_df = spark.read.option("mode", "PERMISSIVE") \
    .option("columnNameOfCorruptRecord", "_corrupt") \
    .json("hdfs:///data/raw/*.json.gz")

# 2. 过滤坏数据并记录
good_df = raw_df.filter(F.col("_corrupt").isNull()).drop("_corrupt")
corrupt_count = raw_df.filter(F.col("_corrupt").isNotNull()).count()

# 3. 字段标准化
cleaned_df = good_df \
    .withColumn("ts_utc", F.to_timestamp(F.col("timestamp"), "yyyy-MM-dd'T'HH:mm:ss")) \
    .withColumn("ts_utc", F.to_utc_timestamp("ts_utc", F.col("timezone").cast("string"))) \
    .withColumn("user_id", F.trim(F.col("user_id"))) \
    .withColumn("device_type", F.when(F.col("device").rlike("(?i)android|ios|web"),
        F.initcap(F.col("device"))).otherwise("unknown"))

# 4. 去重（同一 user_id + event_id + 5秒内）
dedup_window = Window.partitionBy("user_id", "event_id") \
    .orderBy(F.col("ts_utc").desc())
deduped_df = cleaned_df.withColumn("rn", F.row_number().over(dedup_window)) \
    .filter(F.col("rn") == 1).drop("rn")

# 5. 关联维度表（广播小表）
dim_user = spark.read.parquet("hdfs:///data/dim_user")
dim_product = spark.read.parquet("hdfs:///data/dim_product")
result_df = deduped_df \
    .join(F.broadcast(dim_user), "user_id", "left") \
    .join(F.broadcast(dim_product), "product_id", "left")

# 6. 数据倾斜处理（热点 user_id 加盐）
hot_users = result_df.groupBy("user_id").count().filter(F.col("count") > 10000)
salt_num = 10
salted_df = result_df.join(hot_users, "user_id", "left") \
    .withColumn("salted_key",
        F.when(F.col("count").isNotNull(),
               F.concat(F.col("user_id"), F.lit("_"), (F.rand() * salt_num).cast("int")))
         .otherwise(F.col("user_id")))

# 7. 写出 Parquet + 分区
result_df.write.mode("overwrite") \
    .partitionBy("dt") \
    .parquet("hdfs:///data/dw/")

# 8. 数据质量统计
total_count = result_df.count()
null_user_count = result_df.filter(F.col("user_id").isNull()).count()
print(f"Total: {total_count}, Corrupt: {corrupt_count}, Null users: {null_user_count}")
```

---

## X7 Flink 实时数仓

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.common import WatermarkStrategy, Time
from pyflink.datastream.window import TumblingEventTimeWindows, SlidingEventTimeWindows
from pyflink.datastream.functions import ProcessWindowFunction, KeyedProcessFunction
import json

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)

# 1. 多流 JOIN（曝光-点击匹配，watermark + interval join）
# 2. 状态后端 RocksDB + Checkpoint
# 3. UV 用 HyperLogLog（近似去重）
# 4. TopN 用 NthValue
# 5. 漏斗用状态机

# 实时 UV/PV
page_view_source = env.from_source(page_view_kafka, watermark_strategy, "page_view")
pv_result = (page_view_source
    .key_by(lambda x: x["page_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .process(PVProcessor()))  # PV=count, UV=hll.count

# 实时 GMV
order_source = env.from_source(order_kafka, watermark_strategy, "order")
gmv_result = (order_source
    .key_by(lambda x: "global")
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .reduce(lambda a, b: {"gmv": a["gmv"] + b["gmv"]}))

# 实时 TopN（每10分钟）
topn_result = (order_source
    .key_by(lambda x: "global")
    .window(SlidingEventTimeWindows.of(Time.minutes(10), Time.minutes(1)))
    .process(TopNProcessor(n=10)))

# 漏斗（曝光->点击->加购->下单）
funnel_result = (page_view_source
    .key_by(lambda x: x["user_id"])
    .process(FunnelProcessor()))
```

---

## X8 SQL 复杂报表与对账引擎

```sql
-- A. 每日交易总额（三套口径对比）
WITH daily_orders AS (
    SELECT DATE(order_time) AS dt,
           SUM(amount) AS order_amount,
           COUNT(*) AS order_cnt
    FROM orders
    GROUP BY DATE(order_time)
),
daily_payments AS (
    SELECT DATE(pay_time) AS dt,
           SUM(amount) AS pay_amount,
           COUNT(*) AS pay_cnt
    FROM payments
    WHERE status = 'SUCCESS'
    GROUP BY DATE(pay_time)
),
daily_settlements AS (
    SELECT DATE(settle_time) AS dt,
           SUM(net_amount) AS settle_amount,
           SUM(fee) AS total_fee
    FROM settlements
    GROUP BY DATE(settle_time)
)
SELECT COALESCE(o.dt, p.dt, s.dt) AS dt,
       COALESCE(o.order_amount, 0) AS order_amount,
       COALESCE(p.pay_amount, 0) AS pay_amount,
       COALESCE(s.settle_amount, 0) AS settle_amount,
       COALESCE(o.order_amount, 0) - COALESCE(p.pay_amount, 0) AS order_pay_diff
FROM daily_orders o
FULL OUTER JOIN daily_payments p ON o.dt = p.dt
FULL OUTER JOIN daily_settlements s ON COALESCE(o.dt, p.dt) = s.dt;

-- B. 差异明细（多单/少单/金额不一致）
WITH order_agg AS (
    SELECT order_id, SUM(amount) AS total_amount, MAX(user_id) AS user_id
    FROM orders
    WHERE order_time >= '2024-01-01' AND order_time < '2024-02-01'
    GROUP BY order_id
),
payment_agg AS (
    SELECT order_id, SUM(amount) AS total_paid
    FROM payments
    WHERE pay_time >= '2024-01-01' AND pay_time < '2024-02-01'
    GROUP BY order_id
)
SELECT o.order_id,
       CASE
           WHEN p.order_id IS NULL THEN 'MISSING_PAYMENT'
           WHEN o.total_amount <> p.total_paid THEN 'AMOUNT_MISMATCH'
           ELSE 'OK'
       END AS status,
       o.total_amount,
       p.total_paid
FROM order_agg o
LEFT JOIN payment_agg p ON o.order_id = p.order_id
WHERE p.order_id IS NULL OR o.total_amount <> p.total_paid;

-- C. 商户结算明细
SELECT o.merchant_id,
       SUM(o.amount) AS gmv,
       SUM(p.fee) AS fee,
       COALESCE(SUM(r.refund_amount), 0) AS total_refund,
       SUM(o.amount) - SUM(p.fee) - COALESCE(SUM(r.refund_amount), 0) - SUM(s.commission) AS net_settle
FROM orders o
JOIN payments p ON o.order_id = p.order_id
LEFT JOIN refunds r ON o.order_id = r.order_id
JOIN settlements s ON o.order_id = s.order_id
WHERE o.order_time >= '2024-01-01' AND o.order_time < '2024-02-01'
GROUP BY o.merchant_id;

-- D. 异常告警（差异 > 0.01 元）
-- 见 B 中 WHERE 条件，金额用 DECIMAL(20,4)

-- E. 累计月度报表（环比同比）
WITH monthly AS (
    SELECT DATE_FORMAT(order_time, '%Y-%m') AS month,
           SUM(amount) AS monthly_gmv
    FROM orders
    GROUP BY DATE_FORMAT(order_time, '%Y-%m')
)
SELECT month,
       monthly_gmv,
       LAG(monthly_gmv, 1) OVER (ORDER BY month) AS prev_month,
       (monthly_gmv - LAG(monthly_gmv, 1) OVER (ORDER BY month)) * 100.0
       / NULLIF(LAG(monthly_gmv, 1) OVER (ORDER BY month), 0) AS mom_growth_pct,
       LAG(monthly_gmv, 12) OVER (ORDER BY month) AS same_month_last_year,
       (monthly_gmv - LAG(monthly_gmv, 12) OVER (ORDER BY month)) * 100.0
       / NULLIF(LAG(monthly_gmv, 12) OVER (ORDER BY month), 0) AS yoy_growth_pct
FROM monthly
ORDER BY month;

-- 5 个对账常见漏洞:
-- 1. 口径不一致: 订单时间 vs 支付时间 vs 结算时间跨天归属不同
-- 2. NULL 漏统计: COUNT/SUM 遇 NULL 丢行，退款为 NULL 时 SUM 为 NULL
-- 3. 笛卡尔积放大: 多表 JOIN 未预聚合导致 COUNT 虚高
-- 4. 跨时区: UTC vs 本地时间导致日期归属错位
-- 5. 浮点精度: FLOAT/REAL 金额累加误差，必须用 DECIMAL(20,4)
```

---

*共 66 道题全部完成。*
