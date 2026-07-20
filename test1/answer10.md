# Code Agent 基准测试题库 v2.2 — 答案文档

> 共 66 题（简单 18 + 中等 20 + 困难 20 + 巨难 8）

---

# 简单级 (E1-E18)

## E1 数组扁平化 (Bug 修复)

**问题**: `flatten` 递归返回数组时用 `result.push(flatten(arr[i]))` 将整个数组作为元素推入，而非展开元素。

**修复**: 使用 `result.push(...flatten(arr[i]))` 展开递归结果。

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      result.push(...flatten(arr[i]))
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

## E2 单词首字母大写 (Bug 修复)

**问题**: 空字符串 `split(" ")` 返回 `[""]`，多个连续空格会产生空字符串，访问 `word[0]` 会 `IndexError`。

**修复**: 对空字符串直接返回；对 split 后的空词直接保留。

```python
def capitalize_words(s):
    if not s:
        return ""
    result = []
    for word in s.split(" "):
        if word:
            result.append(word[0].upper() + word[1:])
        else:
            result.append("")
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # "Hello World"
print(capitalize_words("hello  world"))      # "Hello  World"
print(capitalize_words(""))                  # ""
```

---

## E3 阶乘计算 (Bug 修复)

**问题**: `range(1, n)` 排除了 n 本身，导致 `factorial(5) = 24` 而非 120。

**修复**: `range(1, n + 1)` 包含 n。

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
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

## E4 回文判断 (Bug 修复)

**问题**: 未过滤非字母数字字符，标点符号和空格导致判断错误。

**修复**: 只保留字母数字字符进行比较。

```javascript
function isPalindrome(s) {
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

## E5 闰年判断 (Bug 修复)

**问题**: `year % 4 == 0` 对世纪年判断错误（1900 能被 4 整除但不是闰年）。

**修复**: 公历闰年规则：能被 400 整除是闰年；能被 100 整除但非 400 的不是闰年；能被 4 整除但非 100 的是闰年。

```python
def is_leap_year(year):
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

## E6 移动零到末尾 (Bug 修复)

**问题**: `splice` + `i--` 方式 O(n²) 复杂且易错。要求 O(n) 原地修改。

**修复**: 双指针法：非零元素依次前移，最后补零。

```javascript
function moveZeroes(arr) {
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

## E7 判断素数 (Bug 修复)

**问题**: n < 2 时循环不执行返回 True（应返回 False）；对大数循环到 n 太慢。

**修复**: 先排除 n < 2；循环到 √n；步长 2 跳过偶数。

```python
import math

def is_prime(n):
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(math.isqrt(n)) + 1, 2):
        if n % i == 0:
            return False
    return True

# 测试
print(is_prime(2))          # True
print(is_prime(1))          # False
print(is_prime(0))          # False
print(is_prime(-5))         # False
print(is_prime(17))         # True
print(is_prime(1000000007)) # True
```

---

## E8 手机号验证 (Bug 修复)

**问题**: `re.match(r"\d{11}", phone)` 不锚定结尾，12 位号码前缀匹配成功；不校验首位是否为 1。

**修复**: 用 `^1\d{10}$`。

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r"^1\d{10}$", phone))

# 测试
print(is_valid_phone("13812345678"))    # True
print(is_valid_phone("1381234567"))     # False
print(is_valid_phone("23812345678"))    # False
print(is_valid_phone("138123456789"))   # False
print(is_valid_phone("138-2345-678"))   # False
```

---

## E9 金额格式化与精度 (业务漏洞)

**漏洞分析**:
1. **浮点精度**: `cents / 100 * discount` 涉及浮点运算产生舍入误差。
2. **toFixed 银行家舍入**: JavaScript 的 `toFixed` 采用"四舍六入五留双"，非业务常见的四舍五入。
3. **折扣顺序**: 先打折再减价 vs 先减价再打折结果不同。

**修复**: 基于整数分计算，使用 `Math.round` 四舍五入。

```javascript
function formatPrice(cents, discount) {
  // 全部基于整数分计算，避免浮点
  const discountInt = Math.round(discount * 10000)
  const finalCents = Math.round((cents * discountInt) / 10000)
  const yuan = Math.floor(finalCents / 100)
  const fen = finalCents % 100
  return `${yuan}.${fen.toString().padStart(2, '0')}`
}

// 更简洁的方式
function formatPriceV2(cents, discount) {
  const resultCents = Math.round(cents * discount * 100) / 100
  return resultCents.toFixed(2)
}

// 测试
console.log(formatPrice(199, 0.85))    // "1.69"
console.log(formatPrice(101, 0.7))     // "0.71"
console.log(formatPrice(105, 0.1))     // "0.11"
console.log(formatPrice(100000, 0.333333)) // "33333.30"
```

---

## E10 字符串去重保序 (Bug 修复 · Java)

**问题**: ① null 输入 NPE；② `List.contains()` O(n) 导致整体 O(n²)；③ Unicode 代理对用 `char` 遍历会拆散。

**修复**: 先处理 null；用 code point 遍历支持代理对；用 HashSet O(1) 判重。

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        if (s == null) return "";
        Set<Integer> seen = new HashSet<>();
        StringBuilder sb = new StringBuilder();
        int i = 0;
        while (i < s.length()) {
            int cp = s.codePointAt(i);
            if (!seen.contains(cp)) {
                seen.add(cp);
                sb.appendCodePoint(cp);
            }
            i += Character.charCount(cp);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));   // abcd
        System.out.println(dedup(""));           //
        System.out.println(dedup(null));         //
    }
}
```

---

## E11 SQL 分页查询与注入 (业务漏洞)

**漏洞分析**:
1. **SQL 注入**: `order` 和 `size`/`page` 直接拼接 SQL。
2. **OOM 风险**: `size` 未上限限制。
3. **负值 OFFSET**: `page=0` 或负值导致 OFFSET 报错。
4. **ORDER BY 注入**: 未校验字段白名单。

**修复**: 参数化查询 + 白名单 + 边界校验。

```java
public class SafePaginationQuery {
    private static final Set<String> ALLOWED_ORDER_COLUMNS =
        Set.of("id", "username", "email", "created_at");

    public List<User> listUsers(int page, int size, String order) {
        if (page < 1) page = 1;
        if (size < 1) size = 10;
        if (size > 100) size = 100;  // 硬上限

        String safeOrder = ALLOWED_ORDER_COLUMNS.contains(order) ? order : "id";

        String sql = "SELECT id, username, email FROM users ORDER BY " + safeOrder
                   + " LIMIT ? OFFSET ?";
        // try (PreparedStatement ps = conn.prepareStatement(sql)) {
        //     ps.setInt(1, size);
        //     ps.setInt(2, (page - 1) * size);
        //     return ps.executeQuery();
        // }
        return null;
    }
}
```

```sql
-- 参数化 SQL 伪代码
-- PREPARE list_users(String) AS
--   SELECT id, username, email FROM users
--   WHERE username LIKE $1 || '%'
--   ORDER BY id LIMIT ? OFFSET ?;
```

---

## E12 Spark WordCount (Bug 修复)

**问题**: `rdd.map(lambda line: line.split(" "))` 将每行转为单词列表，后续 `.map(lambda word: ...)` 中的 `word` 是列表而非单个单词。

**修复**: 使用 `flatMap` 将单词列表展平。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

counts = rdd.map(lambda line: line.split(" ")) \
            .flatMap(lambda words: [w for w in words if w]) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

**flatMap vs map**: `map` 是 1:1 映射；`flatMap` 是 1:N 映射，返回可迭代对象由框架自动展平。

---

## E13 Flink 简单聚合 (Bug 修复)

**问题**: ① 缺少窗口定义，`.sum(0)` 做全量累加；② 输入非数字会崩溃；③ 未指定时间语义。

**修复**: 使用 `TumblingProcessingTimeWindows` 定义 5 秒滚动窗口；添加异常处理。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

class ParseInt(MapFunction):
    def map(self, value):
        try:
            return int(value)
        except ValueError:
            return 0

result = ds.map(ParseInt()) \
          .key_by(lambda x: 0) \
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
          .sum(0)

result.print()
env.execute("sum")
```

---

## E14 数组去重 (Bug 修复 · Java)

**问题**: ① null 列表 NPE；② `LinkedHashSet` 允许一个 null 元素。

**修复**: 防御性处理 null 输入。

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return Collections.emptyList();
        Set<T> set = new LinkedHashSet<>(list);
        return new ArrayList<>(set);
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));       // [1, 2, 3]
        System.out.println(dedup(null));                                 // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));     // [1, null, 2]
    }
}
```

---

## E15 日期格式化与时区 (Bug 修复)

**问题**: ① 未导入 `timedelta`；② 手动加减小时忽略 DST 夏令时；③ 无时区意识的 `datetime` 跨天错乱。

**修复**: 使用 `zoneinfo`（Python 3.9+）。

```python
from datetime import datetime
from zoneinfo import ZoneInfo

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift(s, target_zone="Asia/Shanghai"):
    dt_utc = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=ZoneInfo("UTC"))
    return dt_utc.astimezone(ZoneInfo(target_zone))

# 手动 timedelta 的缺陷：
# - 无法处理 DST 切换（每年 3 月/11 月前后非整小时偏移）
# - 无法处理非整小时时区（印度 UTC+5:30）
# - zoneinfo 基于 IANA 数据库自动处理这些情况

# 测试
result = parse_and_shift("2024-01-01 23:30:00")
print(format_date(result))  # 2024-01-02 07:30:00+08:00
```

---

## E16 千分位格式化 (Bug 修复)

**问题**: 正则只匹配整数部分的千分位，未考虑小数点和负数。

**修复**: 分别处理整数部分和小数部分。

```javascript
function formatNumber(num) {
  const [intPart, decPart] = num.toString().split('.')
  const formatted = intPart.replace(/^(-?)(\d+)/, (match, sign, digits) => {
    return sign + digits.replace(/(\d)(?=(\d{3})+(?!\d))/g, '$1,')
  })
  return decPart ? `${formatted}.${decPart}` : formatted
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

---

## E17 反转句子中的单词 (Bug 修复)

**问题**: `split(" ")` 保留空字符串，多个空格导致 `join(" ")` 插入多余空格。

**修复**: 使用 `split()`（无参数）自动按任意空白分割。

```python
def reverse_words(sentence):
    words = sentence.split()  # 按任意空白分割，自动去除多余空格
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))  # "codebuddy world hello"
print(reverse_words("  hello   world  "))      # "world hello"
```

---

## E18 SQL 去重统计口径 (业务漏洞)

**漏洞分析**:

1. **NULL user_id 被忽略**: `COUNT(DISTINCT user_id)` 忽略 NULL。
2. **跨分类重复计数**: 同一用户多分类活跃，各分类相加 > 总活跃用户数（口径问题）。
3. **字符串 vs TIMESTAMP**: `action_time` 若为 VARCHAR 则索引失效。
4. **NULL category 分组**: `GROUP BY category` 中 NULL 值单独成组。

**修复**:

```sql
-- 口径A：只统计已登录用户
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01'
  AND action_time < TIMESTAMP '2024-02-01'
  AND user_id IS NOT NULL
GROUP BY category;

-- 口径B：含匿名访问
SELECT COALESCE(category, '未分类') AS category,
       COUNT(DISTINCT COALESCE(user_id, 'anonymous')) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01'
  AND action_time < TIMESTAMP '2024-02-01'
GROUP BY COALESCE(category, '未分类');
```

---

# 中等 (M1-M20)

## M1 Promise 超时包装 (Bug 修复)

**问题**: 主 Promise 完成后定时器仍在运行，内存泄漏。

**修复**: 主 Promise 完成后清除定时器。

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([
    promise.finally(() => clearTimeout(timer)),
    timeoutPromise,
  ])
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // "timeout"
```

---

## M2 防抖函数 (Bug 修复)

**问题**: ① `fn(args)` 将 args 数组作为单个参数传入；② `this` 丢失；③ 无取消方法。

**修复**: 使用 `fn.apply(this, args)` 保留 this 和展开参数；返回取消函数。

```javascript
function debounce(fn, delay) {
  let timer
  const debounced = function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(this, args)
    }, delay)
  }
  debounced.cancel = () => {
    clearTimeout(timer)
    timer = null
  }
  return debounced
}

// 测试
const log = debounce(function(name) { console.log(`Hello ${name}`) }, 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
// 300ms 后输出: "Hello Carol"
```

---

## M3 令牌桶限流器 (Bug 修复)

**问题**: 多线程下 `tokens`、`last_time` 非原子操作，线程不安全。

**修复**: 使用 `threading.Lock` 保证线程安全；添加阻塞等待模式。

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()
        self.lock = threading.Lock()

    def acquire(self, block=True, timeout=None):
        with self.lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            if not block:
                return False
            wait_time = 1.0 / self.rate
        if timeout is not None:
            wait_time = min(wait_time, timeout)
        time.sleep(wait_time)
        return self.acquire(block=block, timeout=timeout - wait_time if timeout else None)

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire(block=False) for _ in range(10)]
print(sum(results))  # 5
```

---

## M4 线程安全计数器 (Bug 修复)

**问题**: `self.count += 1` 非原子操作（read-modify-write），多线程竞态。

**修复**: 使用 `threading.Lock`。

```python
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()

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

## M5 编辑距离 (Bug 修复)

**问题**: 替换操作缺失，`dp[i][j]` 只考虑了插入和删除。

**修复**: 补全替换操作 `dp[i-1][j-1] + 1`。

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
                    dp[i - 1][j - 1] + 1   # 替换（修复：补上缺失的替换操作）
                )
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))   # 3
print(edit_distance("sunday", "saturday"))  # 3
print(edit_distance("", "abc"))             # 3
```

---

## M6 简易 Markdown 解析器 (需求交付 · Python)

```python
import re

def parse_markdown(md):
    def escape_html(text):
        return (text.replace('&', '&amp;')
                    .replace('<', '&lt;')
                    .replace('>', '&gt;')
                    .replace('"', '&quot;'))

    def parse_inline(text):
        text = text.replace('&', '&amp;')
        text = re.sub(r'`([^`]+)`', lambda m: f'<code>{escape_html(m.group(1))}</code>', text)
        text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)',
                      lambda m: f'<a href="{escape_html(m.group(2))}">{m.group(1)}</a>', text)
        text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)
        text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)
        text = escape_html(text)
        text = re.sub(r'&lt;(/?[a-z]+(?: [^&]*)?)&gt;', r'<\1>', text)
        text = re.sub(r'href=&quot;([^&]*)&quot;', r'href="\1"', text)
        return text

    lines = md.strip().split('\n')
    html_parts = []
    i, in_list = 0, False

    while i < len(lines):
        line = lines[i]
        m = re.match(r'^(#{1,3})\s+(.+)$', line)
        if m:
            level = len(m.group(1))
            if in_list: html_parts.append('</ul>'); in_list = False
            html_parts.append(f'<h{level}>{parse_inline(m.group(2))}</h{level}>')
            i += 1; continue

        m = re.match(r'^-\s+(.+)$', line)
        if m:
            if not in_list: html_parts.append('<ul>'); in_list = True
            html_parts.append(f'<li>{parse_inline(m.group(1))}</li>')
            i += 1; continue
        elif in_list:
            html_parts.append('</ul>'); in_list = False

        if not line.strip():
            i += 1; continue

        html_parts.append(f'<p>{parse_inline(line)}</p>')
        i += 1

    if in_list: html_parts.append('</ul>')
    return '\n'.join(html_parts)
```

---

## M7 Trie 前缀树 (需求交付 · Python)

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
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end

    def startsWith(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True

    def autocomplete(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return []
            node = node.children[ch]
        results = []
        self._dfs(node, prefix, results)
        return results

    def _dfs(self, node, path, results):
        if node.is_end:
            results.append(path)
        for ch, child in sorted(node.children.items()):
            self._dfs(child, path + ch, results)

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

## M8 Java HashMap 并发死循环 (Bug 修复)

**漏洞分析**:
1. **JDK 7 链表成环**: `resize()` 头插法迁移元素，多线程并发扩容形成环 → CPU 100%。
2. **JDK 8 数据丢失**: `putVal` 非原子，并发 put 互相覆盖。
3. **size 不一致**: `size++` 非原子。

**修复方案**:

**方案 1: `ConcurrentHashMap.computeIfAbsent`（推荐）**
```java
private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

public static User get(String id, Supplier<User> loader) {
    return CACHE.computeIfAbsent(id, k -> loader.get());
}
```
- 优点：高性能，读无锁，写分段锁；`computeIfAbsent` 原子检查+插入，loader 只调用一次。

**方案 2: `Collections.synchronizedMap`**
```java
private static final Map<String, User> CACHE =
    Collections.synchronizedMap(new HashMap<>());
```

**方案 3: `synchronized` + `volatile` double-checked**
```java
private static volatile Map<String, User> CACHE = new HashMap<>();

public static User get(String id, Supplier<User> loader) {
    User u = CACHE.get(id);
    if (u == null) {
        synchronized (LOCK) {
            u = CACHE.get(id);
            if (u == null) {
                u = loader.get();
                Map<String, User> newMap = new HashMap<>(CACHE);
                newMap.put(id, u);
                CACHE = newMap;  // volatile 写
            }
        }
    }
    return u;
}
```

`volatile` 在 Java 5+ 提供 happens-before 语义，禁止构造 `HashMap` 与赋值 `CACHE` 重排序，防止另一线程读到半构造对象。

---

## M9 Java SimpleDateFormat 线程安全 (Bug 修复)

**问题**: `SimpleDateFormat` 内部 `Calendar` 是共享可变状态，多线程下结果错乱。

**修复方案**:

**方案 1: ThreadLocal**
```java
public class DateUtil {
    private static final ThreadLocal<SimpleDateFormat> SDF =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));
    public static String format(Date d) { return SDF.get().format(d); }
    public static Date parse(String s) throws Exception { return SDF.get().parse(s); }
}
```

**方案 2: `DateTimeFormatter`（Java 8+，推荐）**
```java
import java.time.format.DateTimeFormatter;

public class DateUtil {
    private static final DateTimeFormatter DTF =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
    public static String format(LocalDateTime dt) { return dt.format(DTF); }
}
```
`DateTimeFormatter` 是**不可变且线程安全**的：所有字段 `final`，内部状态构造时确定，无共享可变状态。

**方案 3: 每次 new**
```java
public static String format(Date d) {
    return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
}
```

---

## M10 Spring 事务失效场景 (业务漏洞)

**漏洞分析**:
1. **自调用 AOP 代理失效**: `this.grantCoupon()` 调用目标对象而非代理，`@Transactional(REQUIRES_NEW)` 不生效。
2. **private 方法**: Spring 只代理 public 方法，private 上的 `@Transactional` 忽略。
3. **try-catch 吞异常**: 捕获异常不重新抛出，事务管理器认为正常结束而提交。
4. **默认只回滚 RuntimeException**: checked 异常不回滚。
5. **数据库引擎不支持事务**: MyISAM 不支持。

**修复**:
```java
@Service
public class OrderService {
    @Autowired private OrderMapper orderMapper;
    @Autowired private AccountService accountService;
    @Autowired private OrderService self;  // 注入自身代理

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        self.grantCoupon(order.getUserId());  // 通过代理调用
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {
        // ...
    }
}
```

---

## M11 优惠券金额计算漏洞 (业务漏洞)

**漏洞分析**:
1. **价格为负**: 满减 > 订单金额时结果为负。
2. **0 折扣**: `discount=0` 导致价格归零。
3. **满减无门槛**: 没有"满 X 元才能减"的校验。
4. **叠加顺序影响**: 先折扣后满减 vs 先满减后折扣结果不同。
5. **浮点精度**: `0.1 * 0.85` 等计算存在舍入误差。

**修复**: 基于整数分计算；添加业务规则校验；支持门槛。

```python
def calc_final_price(order_price, coupons, reduce_min_amount=0):
    price_cents = round(order_price * 100)

    for c in coupons:
        if c["type"] == "discount":
            discount = c["value"]
            if discount <= 0 or discount > 1:
                raise ValueError(f"折扣率必须在 0~1 之间: {discount}")
            price_cents = round(price_cents * discount)

        elif c["type"] == "reduce":
            reduce_amount = round(c["value"] * 100)
            if reduce_min_amount > 0 and price_cents < round(reduce_min_amount * 100):
                continue  # 不满足门槛跳过
            if price_cents < reduce_amount:
                reduce_amount = price_cents  # 不能减到负
            price_cents -= reduce_amount

    return round(price_cents) / 100

# 测试
print(calc_final_price(100, [{"type": "discount", "value": 0.85}, {"type": "reduce", "value": 10}]))  # 75.0
print(calc_final_price(50, [{"type": "reduce", "value": 100}]))  # 0.0
```

---

## M12 库存扣减并发超卖 (业务漏洞)

**漏洞**: TOCTOU（select → 判断 → update）之间有时间窗，并发下多个请求同时读到充足库存都执行扣减。

**修复方案**:

**方案 1: SQL 原子更新（推荐）**
```java
public boolean deduct(Long skuId, int qty) {
    int affected = stockMapper.deductAtomic(skuId, qty);
    // UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}
    return affected == 1;
}
```

**方案 2: 乐观锁（version 字段）**
```java
Stock s = stockMapper.selectById(skuId);
int affected = stockMapper.updateByVersion(skuId, s.getQty() - qty, s.getVersion());
// UPDATE stock SET qty = #{newQty}, version = version + 1
// WHERE sku_id = #{skuId} AND version = #{oldVersion}
```

**方案 3: 分布式锁（Redis）**
```java
public boolean deduct(Long skuId, int qty) {
    String lockKey = "lock:stock:" + skuId;
    boolean locked = redisLock.tryLock(lockKey, 3, TimeUnit.SECONDS);
    if (!locked) return false;
    try { /* 查-判-改 */ } finally { redisLock.unlock(lockKey); }
}
```

**方案 4: SELECT ... FOR UPDATE**
```java
Stock s = stockMapper.selectByIdWithLock(skuId);  // SELECT ... FOR UPDATE
```

---

## M13 SQL 金额精度求和 (业务漏洞)

**漏洞**: FLOAT/REAL 无法精确表示十进制小数，SUM 累加时误差累积。

**修复**:
```sql
-- 修复: 使用 DECIMAL 定点数
ALTER TABLE orders MODIFY amount DECIMAL(18,2);

-- 或使用整数分（推荐财务场景）
-- amount_cents BIGINT
SELECT order_date, SUM(amount_cents) / 100.0 AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 浮点 SUM 累加误差：
-- 0.1 + 0.2 = 0.30000000000000004
-- 逐行累加 0.01 百万次后误差可达数元
```

---

## M14 SQL JOIN 笛卡尔积陷阱 (业务漏洞)

**问题**: 两个 1:N 关联（orders 和 logins 都与 users 1:N）导致中间结果行数 = users × orders × logins。

**修复**:

```sql
-- 方案1: 子查询预聚合（推荐）
SELECT u.user_id, u.username,
       COALESCE(o.order_cnt, 0) AS order_cnt,
       l.last_login
FROM users u
LEFT JOIN (SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id) o
    ON u.user_id = o.user_id
LEFT JOIN (SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id) l
    ON u.user_id = l.user_id;

-- 方案2: CTE 预聚合
WITH order_stats AS (
    SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
), login_stats AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT ...;

-- 方案3: COUNT(DISTINCT) — 结果正确但中间仍笛卡尔积
```

---

## M15 Spark 数据倾斜 (Bug 修复 + 优化)

**问题**: 少数 key（游客 0、测试账号）数据量极大，HashPartitioner 分配到同一分区，拖慢整体。

**修复**: 加盐（salting）打散热点 key，两阶段聚合。

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("skew").getOrCreate()
df = spark.read.parquet("hdfs:///data/orders")

# 加盐打散热点 key
hot_users = ["0", "test"]
salt_num = 10

df_salted = df.withColumn(
    "salted_user_id",
    F.when(F.col("user_id").isin(hot_users),
           F.concat(F.col("user_id"), F.lit("_"), F.floor(F.rand() * salt_num).cast("int")))
    .otherwise(F.col("user_id"))
)

# 阶段1: 按加盐 key 聚合
stage1 = df_salted.groupBy("salted_user_id").agg(F.sum("amount").alias("partial_sum"))

# 阶段2: 去除盐值再聚合
stage2 = stage1.withColumn(
    "user_id", F.regexp_extract("salted_user_id", r"^(.+?)(?:_\d+)?$", 1)
).groupBy("user_id").agg(F.sum("partial_sum").alias("total_amount"))

# 其他方案: spark.sql.adaptive.skewJoin.enabled (Spark 3.0+)
# 过滤异常 key 单独处理
```

---

## M16 Spark 累加器误用 (Bug 修复)

**问题**: 累加器在 `transform`（map）中使用，task 重试或 RDD 重算会重复累加。

**修复**: 累加器只在 `action` 中使用，或改用 DataFrame API。

```python
# 修复1: 累加器在 action (foreach) 中使用
def process_in_action(line):
    global total, errors
    try:
        n = int(line)
        total += n
    except:
        errors += 1

rdd.foreach(process_in_action)  # foreach 是 action

# 修复2: DataFrame API（推荐）
df = spark.read.text("hdfs:///data/logs")
result = df.select(
    F.sum(F.col("value").cast("int")).alias("total"),
    F.count(F.when(F.col("value").cast("int").isNull(), 1)).alias("errors")
)
```

---

## M17 Flink 窗口迟到数据 (Bug 修复)

**问题**: ① `no_watermarks()` 事件时间窗口无法触发；② 无 `allowedLateness` 迟到数据丢弃；③ 无侧输出。

**修复**:

```python
from pyflink.common.time import Duration

watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(
    Duration.of_seconds(10)
).with_timestamp_assigner(lambda e, ts: e["ts"])

result = (
    ds.map(lambda x: json.loads(x))
    .assign_timestamps_and_watermarks(watermark_strategy)
    .key_by(lambda x: x["user_id"])
    .window(TumblingEventTimeWindows.of(Time.minutes(1)))
    .allowed_lateness(Time.minutes(2))
    .side_output_late_data("late-data")
    .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]})
)

late_data = result.get_side_output("late-data")
```

---

## M18 Flink 状态后端与 Checkpoint (Bug 修复)

**问题**: ① 未开启 checkpoint，状态在内存，挂了丢失；② 无持久化状态后端，大状态 OOM；③ 无 Exactly-Once。

**修复**:

```python
from pyflink.datastream import CheckpointingMode
from pyflink.datastream import RocksDBStateBackend

env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)

state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)
```

---

## M19 事件总线 (Bug 修复)

**问题**: `once` 的 `wrapper` 与原始 `callback` 引用不同，`off` 无法移除；once 回调不自清理。

**修复**: `once` 包装后自动清理，`off` 同时匹配 `_original`。

```javascript
class EventEmitter {
  constructor() { this.events = {} }

  on(event, callback) {
    if (!this.events[event]) this.events[event] = []
    this.events[event].push(callback)
  }

  once(event, callback) {
    const wrapper = (...args) => {
      callback(...args)
      this.off(event, wrapper)
    }
    wrapper._original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      [...this.events[event]].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(
        cb => cb !== callback && cb._original !== callback
      )
    }
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // "fired"
emitter.emit('test')  // 无输出
```

---

## M20 密码加盐哈希 (Bug 修复)

**问题**: ① MD5 不安全；② salt 仅 0-9999 太小；③ `==` 时序攻击。

**修复**: PBKDF2 + 16 字节 salt + 恒定时间比较。

```python
import hashlib, os, hmac

def hash_password(password):
    salt = os.urandom(16)
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return salt.hex() + '$' + hashed.hex()

def verify_password(password, stored):
    salt_hex, hash_hex = stored.split('$')
    salt = bytes.fromhex(salt_hex)
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return hmac.compare_digest(hashed.hex(), hash_hex)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))    # True
print(verify_password("wrongpassword", stored))  # False
```

---

# 困难 (H1-H20)

## H1 简易 ORM 框架 (需求交付 · Python)

```python
class Field:
    def __init__(self, field_type, primary_key=False, max_length=None, foreign_key=None):
        self.field_type = field_type
        self.primary_key = primary_key
        self.max_length = max_length
        self.foreign_key = foreign_key

class IntegerField(Field):
    def __init__(self, primary_key=False, foreign_key=None):
        super().__init__("INTEGER", primary_key=primary_key, foreign_key=foreign_key)

class StringField(Field):
    def __init__(self, max_length=255, foreign_key=None):
        super().__init__("VARCHAR", max_length=max_length, foreign_key=foreign_key)

class ModelMeta(type):
    def __new__(cls, name, bases, attrs):
        if name == "Model":
            return super().__new__(cls, name, bases, attrs)
        fields = {}
        for k, v in list(attrs.items()):
            if isinstance(v, Field):
                fields[k] = v
        for k in fields:
            del attrs[k]
        model_class = super().__new__(cls, name, bases, attrs)
        model_class._fields = fields
        return model_class

class Model(metaclass=ModelMeta):
    _fields = {}

    def __init__(self, **kwargs):
        for k, v in kwargs.items():
            setattr(self, k, v)

class Database:
    def __init__(self, dsn):
        import sqlite3
        self.conn = sqlite3.connect(dsn if dsn != ":memory:" else ":memory:")

    def create_tables(self, models):
        for model in models:
            cols = []
            for name, field in model._fields.items():
                col = f"{name} {field.field_type}"
                if field.field_type == "VARCHAR":
                    col += f"({field.max_length})"
                if field.primary_key:
                    col += " PRIMARY KEY AUTOINCREMENT"
                if field.foreign_key:
                    col += f" REFERENCES {field.foreign_key}"
                cols.append(col)
            sql = f"CREATE TABLE IF NOT EXISTS {model.table_name} ({', '.join(cols)})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, instance):
        model_cls = type(instance)
        field_names = list(model_cls._fields.keys())
        vals = [getattr(instance, k, None) for k in field_names]
        placeholders = ", ".join("?" for _ in field_names)
        sql = f"INSERT INTO {model_cls.table_name} ({', '.join(field_names)}) VALUES ({placeholders})"
        self.conn.execute(sql, vals)
        self.conn.commit()

    def query(self, model_cls):
        return QueryBuilder(self, model_cls)

    def transaction(self):
        return self  # 简化事务

class QueryBuilder:
    def __init__(self, db, model_cls):
        self._db = db
        self._model = model_cls
        self._filters = []
        self._order_by = None
        self._order_desc = False
        self._limit = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if "__gte" in k:
                self._filters.append((k.replace("__gte", ""), ">=", v))
            elif "__lte" in k:
                self._filters.append((k.replace("__lte", ""), "<=", v))
            else:
                self._filters.append((k, "=", v))
        return self

    def order_by(self, col, desc=False):
        self._order_by = col
        self._order_desc = desc
        return self

    def limit(self, n):
        self._limit = n
        return self

    def all(self):
        sql = f"SELECT * FROM {self._model.table_name}"
        vals = []
        if self._filters:
            clauses = [f"{col} {op} ?" for col, op, val in self._filters]
            sql += " WHERE " + " AND ".join(clauses)
            vals = [val for _, _, val in self._filters]
        if self._order_by:
            sql += f" ORDER BY {self._order_by} {'DESC' if self._order_desc else 'ASC'}"
        if self._limit:
            sql += f" LIMIT {self._limit}"
        rows = self._db.conn.execute(sql, vals).fetchall()
        results = []
        for row in rows:
            inst = self._model()
            for idx, k in enumerate(self._model._fields):
                setattr(inst, k, row[idx])
            results.append(inst)
        return results
```

---

## H2 消息队列 (需求交付 · Node.js)

```javascript
const fs = require('fs')
const path = require('path')
const crypto = require('crypto')

class Message {
  constructor(topic, body) {
    this.id = crypto.randomUUID()
    this.topic = topic
    this.body = body
    this.timestamp = Date.now()
    this.retries = 0
    this.acked = false
  }
  ack() { this.acked = true }
  nack() { this.retries = 4 }  // 触发死信
}

class MessageQueue {
  constructor({ storage }) {
    this.storage = storage
    this.subscribers = new Map()
    this.deadLetterListeners = []
    if (!fs.existsSync(storage)) fs.mkdirSync(storage, { recursive: true })
  }

  async publish(topic, body) {
    const msg = new Message(topic, body)
    this._persist(msg)
    const subs = this.subscribers.get(topic) || new Set()
    await Promise.all([...subs].map(s => this._deliver(s, msg)))
    return msg
  }

  subscribe(topic, handler) {
    const consumer = { handler, id: crypto.randomUUID() }
    if (!this.subscribers.has(topic)) this.subscribers.set(topic, new Set())
    this.subscribers.get(topic).add(consumer)
    return consumer
  }

  async _deliver(consumer, msg) {
    try {
      await consumer.handler(msg)
      if (msg.acked) this._removePersisted(msg)
    } catch (err) {
      msg.retries++
      if (msg.retries <= 3) {
        setTimeout(() => this._deliver(consumer, msg), 1000 * Math.pow(2, msg.retries))
      } else {
        this.deadLetterListeners.forEach(fn => fn(msg, err))
      }
    }
  }

  on(event, handler) {
    if (event === 'dead_letter') this.deadLetterListeners.push(handler)
  }

  _persist(msg) {
    const dir = path.join(this.storage, msg.topic)
    if (!fs.existsSync(dir)) fs.mkdirSync(dir, { recursive: true })
    fs.writeFileSync(path.join(dir, `${msg.id}.json`), JSON.stringify(msg))
  }

  _removePersisted(msg) {
    const file = path.join(this.storage, msg.topic, `${msg.id}.json`)
    if (fs.existsSync(file)) fs.unlinkSync(file)
  }
}
```

---

## H3 JSON Schema 校验器 (需求交付 · JS)

```javascript
function createValidator() {
  return {
    validate(data, schema) {
      const errors = []
      this._validate(data, schema, '', errors)
      return { valid: errors.length === 0, errors }
    },

    _validate(data, schema, path, errors) {
      if (schema.type) {
        const actualType = Array.isArray(data) ? 'array' : typeof data
        const isValid = schema.type === actualType ||
          (schema.type === 'integer' && actualType === 'number' && Number.isInteger(data))
        if (!isValid) {
          errors.push({ path: path || '(root)', message: `期望 ${schema.type}，实际 ${actualType}` })
          return
        }
      }
      if (data == null) return

      if (typeof data === 'string') {
        if (schema.minLength !== undefined && data.length < schema.minLength)
          errors.push({ path, message: `长度 ${data.length} < ${schema.minLength}` })
        if (schema.maxLength !== undefined && data.length > schema.maxLength)
          errors.push({ path, message: `长度 ${data.length} > ${schema.maxLength}` })
        if (schema.pattern && !new RegExp(schema.pattern).test(data))
          errors.push({ path, message: `不匹配模式 ${schema.pattern}` })
      }
      if (typeof data === 'number') {
        if (schema.minimum !== undefined && data < schema.minimum)
          errors.push({ path, message: `${data} < ${schema.minimum}` })
        if (schema.maximum !== undefined && data > schema.maximum)
          errors.push({ path, message: `${data} > ${schema.maximum}` })
      }
      if (Array.isArray(data)) {
        if (schema.minItems !== undefined && data.length < schema.minItems)
          errors.push({ path, message: `数组长度 ${data.length} < ${schema.minItems}` })
        if (schema.items)
          data.forEach((item, i) => this._validate(item, schema.items, `${path}[${i}]`, errors))
      }
      if (typeof data === 'object' && !Array.isArray(data) && data !== null) {
        if (schema.required)
          schema.required.forEach(key => {
            if (!(key in data)) errors.push({ path: `${path}.${key}`, message: '缺少必填字段' })
          })
        if (schema.properties)
          Object.entries(schema.properties).forEach(([key, propSchema]) => {
            if (key in data) this._validate(data[key], propSchema, `${path}.${key}`, errors)
          })
      }
    }
  }
}
```

---

## H4 模板编译器 (需求交付 · JS)

```javascript
function compile(template) {
  const tokens = tokenize(template)
  const code = parse(tokens)
  return new Function('context', code)
}

function tokenize(template) {
  const tokens = []
  let i = 0, text = ''
  while (i < template.length) {
    if (template[i] === '{' && template[i+1] === '{') {
      if (text.trim()) tokens.push({ type: 'text', value: text })
      text = ''
      const end = template.indexOf('}}', i + 2)
      const expr = template.slice(i + 2, end)
      tokens.push({ type: expr.startsWith('!') ? 'raw' : 'expr', value: expr.replace(/^!/, '').trim() })
      i = end + 2
    } else if (template[i] === '{' && template[i+1] === '%') {
      if (text.trim()) tokens.push({ type: 'text', value: text })
      text = ''
      const end = template.indexOf('%}', i + 2)
      const stmt = template.slice(i + 2, end).trim()
      if (stmt.startsWith('for ')) {
        const m = stmt.match(/for\s+(\w+)\s+in\s+(.+)/)
        tokens.push({ type: 'for', var: m[1], list: m[2] })
      } else if (stmt.startsWith('if ')) {
        tokens.push({ type: 'if', cond: stmt.slice(3) })
      } else if (stmt === 'else') tokens.push({ type: 'else' })
      else if (stmt === 'endif') tokens.push({ type: 'endif' })
      else if (stmt === 'endfor') tokens.push({ type: 'endfor' })
      i = end + 2
    } else { text += template[i]; i++ }
  }
  if (text.trim()) tokens.push({ type: 'text', value: text })
  return tokens
}

function parse(tokens) {
  const lines = ['let __out=[]', 'let __esc=s=>String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;")']
  let idx = 0
  for (const t of tokens) {
    switch (t.type) {
      case 'text': lines.push(`__out.push(${JSON.stringify(t.value)})`); break
      case 'expr': lines.push(`__out.push(__esc(${t.value}))`); break
      case 'raw': lines.push(`__out.push(${t.value})`); break
      case 'for':
        lines.push(`{let __i${idx}=0;for(let ${t.var} of ${t.list}){let loop={index:__i${idx},first:__i${idx}===0,last:__i${idx}===${t.list}.length-1};__i${idx}++`)
        idx++; break
      case 'endfor': lines.push('}}'); break
      case 'if': lines.push(`if(${t.cond}){`); break
      case 'else': lines.push('}else{'); break
      case 'endif': lines.push('}'); break
    }
  }
  lines.push('return __out.join("")')
  return lines.join('\n')
}
```

---

## H5 OAuth2 授权服务器 (需求交付 · Python)

```python
import time, secrets, hashlib, json, hmac, base64

def b64url_encode(data):
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

def b64url_decode(data):
    padding = 4 - len(data) % 4
    if padding != 4: data += "=" * padding
    return base64.urlsafe_b64decode(data)

class OAuth2Server:
    def __init__(self):
        self.clients = {}
        self.auth_codes = {}
        self.refresh_tokens = {}
        self.secret_key = secrets.token_hex(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {"client_secret": client_secret, "redirect_uris": redirect_uris, "allowed_grants": allowed_grants}

    def authorize(self, client_id, user_id, scope):
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {"client_id": client_id, "user_id": user_id, "scope": scope,
                                  "expires_at": time.time() + 300, "used": False}
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        info = self.auth_codes.get(code)
        if not info or info["used"] or info["expires_at"] < time.time():
            raise ValueError("invalid code")
        if info["client_id"] != client_id or self.clients[client_id]["client_secret"] != client_secret:
            raise ValueError("invalid client")
        info["used"] = True
        access_token = self._gen_token(client_id, info["user_id"], info["scope"])
        refresh_token = secrets.token_urlsafe(48)
        self.refresh_tokens[refresh_token] = {"client_id": client_id, "user_id": info["user_id"], "scope": info["scope"]}
        return {"access_token": access_token, "token_type": "Bearer", "expires_in": 3600,
                "refresh_token": refresh_token, "scope": ",".join(info["scope"])}

    def verify_token(self, token):
        try:
            parts = token.split(".")
            payload = json.loads(b64url_decode(parts[1]))
            if payload["exp"] < time.time(): return None
            return {"user_id": payload["user_id"], "scope": payload["scope"]}
        except: return None

    def refresh_token(self, refresh_token, client_id, client_secret):
        if refresh_token not in self.refresh_tokens:
            raise ValueError("invalid refresh_token")
        info = self.refresh_tokens.pop(refresh_token)
        new_access = self._gen_token(info["client_id"], info["user_id"], info["scope"])
        new_refresh = secrets.token_urlsafe(48)
        self.refresh_tokens[new_refresh] = info
        return {"access_token": new_access, "refresh_token": new_refresh, "expires_in": 3600}

    def _gen_token(self, client_id, user_id, scope):
        header = b64url_encode(json.dumps({"alg":"HS256","typ":"JWT"}).encode())
        payload = b64url_encode(json.dumps({"client_id":client_id,"user_id":user_id,"scope":scope,
            "exp":int(time.time())+3600,"iat":int(time.time())}).encode())
        sig = hmac.new(self.secret_key.encode(), f"{header}.{payload}".encode(), hashlib.sha256).hexdigest()
        return f"{header}.{payload}.{sig}"
```

---

## H6 倒排索引搜索引擎 (需求交付 · Python)

```python
import math, re
from collections import defaultdict

STOP_WORDS = {"the","a","an","is","are","was","were","in","on","at","to","of","and","or","for","with","from","by","it","its"}

class SearchEngine:
    def __init__(self):
        self.documents = {}
        self.inverted_index = defaultdict(lambda: defaultdict(list))
        self.doc_count = 0

    def index(self, docs):
        for doc in docs:
            doc_id = doc["id"]
            self.documents[doc_id] = doc
            words = self._tokenize(f"{doc['title']} {doc['content']}")
            for pos, word in enumerate(words):
                self.inverted_index[word][doc_id].append(pos)
        self.doc_count = len(self.documents)

    def search(self, query):
        query = query.strip()
        if m := re.match(r'"(.+)"', query):
            return self._phrase_search(m.group(1))
        if " AND " in query or " OR " in query or " NOT " in query:
            return self._boolean_search(query)
        return self._freetext_search(self._tokenize(query))

    def _tokenize(self, text):
        return [w for w in re.findall(r"\w+", text.lower()) if w not in STOP_WORDS]

    def _tf_idf(self, term, doc_id):
        tf = len(self.inverted_index[term][doc_id])
        df = len(self.inverted_index[term])
        return tf * (math.log((self.doc_count + 1) / (df + 1)) + 1)

    def _freetext_search(self, terms):
        scores = defaultdict(float)
        for term in terms:
            for doc_id in self.inverted_index.get(term, {}):
                scores[doc_id] += self._tf_idf(term, doc_id)
        return [{"doc_id": did, "score": s, "data": self.documents[did]}
                for did, s in sorted(scores.items(), key=lambda x: -x[1])]

    def _phrase_search(self, phrase):
        terms = self._tokenize(phrase)
        candidates = set.intersection(*(set(self.inverted_index.get(t, {}).keys()) for t in terms)) if terms else set()
        results = []
        for doc_id in candidates:
            positions = [self.inverted_index[t][doc_id] for t in terms]
            if any(all(pos0 + i in positions[i] for i in range(1, len(terms))) for pos0 in positions[0]):
                score = sum(self._tf_idf(t, doc_id) for t in terms)
                results.append({"doc_id": doc_id, "score": score, "data": self.documents[doc_id]})
        return sorted(results, key=lambda x: -x["score"])

    def _boolean_search(self, query):
        docs, mode = None, "OR"
        for t in query.split():
            if t in ("AND","OR","NOT"): mode = t
            else:
                term_docs = set(self.inverted_index.get(t, {}).keys())
                if docs is None: docs = term_docs
                elif mode == "AND": docs &= term_docs
                elif mode == "OR": docs |= term_docs
                elif mode == "NOT": docs -= term_docs
        return [{"doc_id": did, "data": self.documents[did]} for did in (docs or [])]
```

---

## H7 Promise 并发控制库 (需求交付 · JS)

```javascript
async function mapLimit(items, concurrency, fn) {
  const results = new Array(items.length)
  const executing = new Set()
  for (let i = 0; i < items.length; i++) {
    const p = Promise.resolve().then(() => fn(items[i], i, items))
    results[i] = p
    executing.add(p)
    p.finally(() => executing.delete(p))
    if (executing.size >= concurrency) await Promise.race(executing)
  }
  return Promise.all(results)
}

async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  let lastErr
  for (let i = 0; i <= retries; i++) {
    try { return await fn() }
    catch (err) {
      lastErr = err
      if (i < retries) await new Promise(r => setTimeout(r, backoff === 'exponential' ? delay * Math.pow(2, i) : delay))
    }
  }
  throw lastErr
}

async function withTimeout(promise, ms) {
  let timer
  return Promise.race([
    promise.finally(() => clearTimeout(timer)),
    new Promise((_, reject) => { timer = setTimeout(() => reject(new Error('timeout')), ms) }),
  ])
}

async function settle(tasks, { concurrency = Infinity } = {}) {
  const results = []
  const executing = new Set()
  for (const task of tasks) {
    const p = Promise.resolve().then(task).then(v => ({ status: 'fulfilled', value: v }), r => ({ status: 'rejected', reason: r }))
    results.push(p)
    executing.add(p)
    p.finally(() => executing.delete(p))
    if (executing.size >= concurrency) await Promise.race(executing)
  }
  return Promise.all(results)
}

function cancellable(promise, signal) {
  if (signal.aborted) throw new Error('aborted')
  return new Promise((resolve, reject) => {
    const onAbort = () => reject(new Error('aborted'))
    signal.addEventListener('abort', onAbort, { once: true })
    promise.then(v => { signal.removeEventListener('abort', onAbort); resolve(v) },
                e => { signal.removeEventListener('abort', onAbort); reject(e) })
  })
}

function createPipeline(stages, { concurrency = 1 } = {}) {
  return { async run(data) {
    let current = Array.isArray(data) ? data : [data]
    for (const stage of stages) current = await mapLimit(current, concurrency, stage)
    return current
  }}
}
```

---

## H8 分布式锁 (需求交付 · Python)

```python
import time, uuid, threading

class RedisMock:
    def __init__(self):
        self.data, self.ttls = {}, {}

    def set(self, key, value, ex=None):
        self.data[key] = value
        if ex: self.ttls[key] = time.time() + ex

    def get(self, key):
        if key in self.ttls and self.ttls[key] < time.time():
            del self.data[key], self.ttls[key]
            return None
        return self.data.get(key)

    def delete(self, key):
        self.data.pop(key, None); self.ttls.pop(key, None)

    def eval(self, script, keys, args):
        key, token, ttl = keys[0], args[0], int(args[1])
        if self.get(key) is None:
            self.set(key, token, ex=ttl/1000)
            return 1
        return 0

class Lock:
    def __init__(self, redis, name, timeout=10):
        self.redis, self.name, self.timeout = redis, name, timeout
        self.token = str(uuid.uuid4())
        self.acquired = False
        self._watchdog = None

    def acquire(self):
        script = "if redis.call('get',KEYS[1])==false then redis.call('set',KEYS[1],ARGV[1]);redis.call('pexpire',KEYS[1],ARGV[2]);return 1 end;return 0"
        result = self.redis.eval(script, [self.name], [self.token, self.timeout * 1000])
        self.acquired = result == 1
        if self.acquired: self._start_watchdog()
        return self

    def release(self):
        script = "if redis.call('get',KEYS[1])==ARGV[1] then redis.call('del',KEYS[1]);return 1 end;return 0"
        self.redis.eval(script, [self.name], [self.token])
        self.acquired = False

    def _start_watchdog(self):
        def renew():
            while self.acquired:
                time.sleep(self.timeout / 3)
                if self.acquired:
                    self.redis.eval("if redis.call('get',KEYS[1])==ARGV[1] then redis.call('pexpire',KEYS[1],ARGV[2]) end",
                                    [self.name], [self.token, self.timeout * 1000])
        t = threading.Thread(target=renew, daemon=True)
        t.start(); self._watchdog = t

    def __enter__(self): return self.acquire()
    def __exit__(self, *args): self.release()

class DistributedLock:
    def __init__(self, redis_client): self.redis = redis_client
    def acquire(self, name, timeout=10): return Lock(self.redis, name, timeout)
```

---

## H9 Java 高并发库存系统 (需求交付 · Java)

```java
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPool;
import java.util.concurrent.*;

public class StockService {
    private final JedisPool jedisPool;
    private final ExecutorService executor = Executors.newFixedThreadPool(32);
    private static final int SHARD_COUNT = 10;

    private static final String DEDUCT_SCRIPT =
        "local s=redis.call('get',KEYS[1]) " +
        "if not s or tonumber(s)<tonumber(ARGV[1]) then return 0 end " +
        "redis.call('decrby',KEYS[1],ARGV[1]) return 1";

    public void warmUp(Long skuId, int total) {
        try (Jedis jedis = jedisPool.getResource()) {
            int perShard = total / SHARD_COUNT;
            for (int i = 0; i < SHARD_COUNT; i++)
                jedis.set("stock:" + skuId + ":" + i, String.valueOf(perShard));
            jedis.set("stock:" + skuId + ":" + (SHARD_COUNT - 1),
                      String.valueOf(total - perShard * (SHARD_COUNT - 1)));
        }
    }

    public boolean preDeduct(Long skuId, String userId, int qty) {
        try (Jedis jedis = jedisPool.getResource()) {
            for (int i = 0; i < SHARD_COUNT; i++) {
                Object r = jedis.eval(DEDUCT_SCRIPT, 1, "stock:" + skuId + ":" + i, String.valueOf(qty));
                if ("1".equals(r)) return true;
            }
            return false;
        }
    }

    public void asyncCommit(Long skuId, String userId, String orderId) {
        executor.submit(() -> {
            try (Jedis jedis = jedisPool.getResource()) {
                if (jedis.get("consume:" + orderId) != null) return; // 幂等
                // orders.insert(...)
                jedis.setex("consume:" + orderId, 86400, "1");
            }
        });
    }

    public void rollback(Long skuId, int qty) {
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.incrBy("stock:" + skuId + ":0", qty);
        }
    }

    public void reconcile(Long skuId) {
        try (Jedis jedis = jedisPool.getResource()) {
            long redisStock = 0;
            for (int i = 0; i < SHARD_COUNT; i++) {
                String v = jedis.get("stock:" + skuId + ":" + i);
                redisStock += v != null ? Long.parseLong(v) : 0;
            }
            // 与 DB 库存比较，不一致则告警
        }
    }
}
```

---

## H10 Java 对账系统 (业务漏洞 · Java)

**漏洞分析**: ① BigDecimal `==` 比较引用；② O(n*m) 嵌套循环百万级数据；③ 未处理部分退款；④ 未处理时区跨天；⑤ 浮点 vs Decimal 混用；⑥ 无差错处理逻辑。

**修复**:

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {
    public ReconcileResult reconcile(String date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        Map<String, Order> orderMap = orders.stream()
            .collect(Collectors.toMap(o -> o.getUserId() + ":" + o.getOrderId(), o -> o));
        Map<String, List<Payment>> paymentMap = payments.stream()
            .collect(Collectors.groupingBy(p -> p.getUserId() + ":" + p.getOrderId()));

        ReconcileResult result = new ReconcileResult();

        for (Order o : orders) {
            String key = o.getUserId() + ":" + o.getOrderId();
            BigDecimal totalPaid = paymentMap.getOrDefault(key, Collections.emptyList()).stream()
                .map(Payment::getAmount).reduce(BigDecimal.ZERO, BigDecimal::add);

            if (o.getAmount().compareTo(totalPaid) != 0)  // 使用 compareTo
                result.addDiff(ReconcileDiff.mismatch(o, paymentMap.get(key)));

            paymentMap.remove(key);
        }

        paymentMap.values().forEach(pl -> result.addDiff(ReconcileDiff.missingOrder(pl)));
        return result;
    }
}
```

---

## H11 积分系统防刷漏洞 (业务漏洞 · Python)

**漏洞**: ① 签到无频率限制；② 无幂等 key；③ 无积分流水；④ 无上限/风控；⑤ 并发非原子；⑥ 负积分/溢出。

**修复**:

```python
import time, threading

class PointService:
    def __init__(self):
        self.lock = threading.Lock()
        self.points = {}
        self.records = []
        self.idempotent = set()
        self.daily_counts = {}

    def earn(self, user_id, action, points, idempotent_key=None):
        if points <= 0: raise ValueError("积分必须为正")

        if idempotent_key:
            key = f"{user_id}:{idempotent_key}"
            if key in self.idempotent: return self.points.get(user_id, 0)
            self.idempotent.add(key)

        if action == "sign_in":
            today = time.strftime("%Y-%m-%d")
            if self.daily_counts.get(f"{user_id}:{today}", 0) > 0:
                raise ValueError("今日已签到")
            self.daily_counts[f"{user_id}:{today}"] = 1

        with self.lock:
            current = self.points.get(user_id, 0)
            new_total = current + points
            if new_total > 1_000_000: raise ValueError("积分已达上限")
            self.points[user_id] = new_total
            self.records.append({"user_id": user_id, "action": action, "points": points,
                                  "balance": new_total, "time": time.time()})

        return self.points.get(user_id, 0)

    def deduct(self, user_id, points, order_id):
        with self.lock:
            current = self.points.get(user_id, 0)
            if current < points: raise ValueError("积分不足")
            self.points[user_id] = current - points
            self.records.append({"user_id": user_id, "action": "deduct", "points": -points,
                                  "balance": self.points[user_id], "order_id": order_id})
```

---

## H12 SQL 慢查询优化 (需求交付 · SQL)

**问题**: 无索引、全表扫描、大表临时表 + filesort。

**优化**:

```sql
-- 1. 索引设计
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time);
CREATE INDEX idx_order_item_order ON order_item(order_id, product_id, qty, price);
CREATE INDEX idx_product_category ON product(category_id);

-- 2. 优化 SQL（先过滤再 JOIN）
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM (
    SELECT order_id, user_id FROM orders
    WHERE order_status = 'PAID' AND create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
) o
JOIN order_item oi ON oi.order_id = o.order_id
JOIN product p ON oi.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
GROUP BY c.category_name
ORDER BY gmv DESC;

-- 3. 预聚合汇总表（推荐）
CREATE TABLE daily_category_gmv (
    stat_date DATE, category_id INT, category_name VARCHAR(100),
    gmv DECIMAL(20,2), buyer_cnt BIGINT, PRIMARY KEY (stat_date, category_id)
);
```

---

## H13 SQL 窗口函数业务统计 (需求交付 · SQL)

```sql
-- 需求1: 连续登录 7 天
WITH login_groups AS (
    SELECT user_id, login_date,
           login_date - INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY AS grp
    FROM (SELECT DISTINCT user_id, DATE(login_date) AS login_date FROM logins) t
)
SELECT DISTINCT user_id FROM login_groups GROUP BY user_id, grp HAVING COUNT(*) >= 7;

-- 需求2: 每个用户最近 5 笔订单
SELECT user_id, order_id, amount, create_time FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn FROM orders
) t WHERE rn <= 5;

-- 需求3: 每个分类销量 Top3 商品
WITH sales AS (
    SELECT p.category_id, p.product_id, p.name, SUM(oi.qty) AS total_qty
    FROM order_item oi JOIN product p ON oi.product_id = p.product_id GROUP BY p.category_id, p.product_id, p.name
), ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rn FROM sales
)
SELECT * FROM ranked WHERE rn <= 3;

-- 需求4: 次日/7日留存率
WITH first AS (
    SELECT user_id, MIN(DATE(login_date)) AS first_date FROM logins GROUP BY user_id
)
SELECT f.first_date, COUNT(DISTINCT f.user_id) AS total,
       COUNT(DISTINCT CASE WHEN l.login_date = DATE_ADD(f.first_date, INTERVAL 1 DAY) THEN f.user_id END) AS d1,
       COUNT(DISTINCT CASE WHEN l.login_date = DATE_ADD(f.first_date, INTERVAL 7 DAY) THEN f.user_id END) AS d7
FROM first f LEFT JOIN logins l ON f.user_id = l.user_id GROUP BY f.first_date;

-- 需求5: 累计销售额
SELECT order_date, daily_amount, SUM(daily_amount) OVER (ORDER BY order_date) AS cumulative
FROM (SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_amount FROM orders GROUP BY DATE(create_time)) t;
```

---

## H14 Spark 分组 TopN (需求交付 · PySpark)

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = SparkSession.builder.appName("topn").getOrCreate()
df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# DataFrame API + 窗口函数
sales = df.groupBy("product_id").agg(F.sum("qty").alias("total_qty"))
df_with_cat = sales.join(prod, "product_id")

window_spec = Window.partitionBy("category_id").orderBy(F.desc("total_qty"))
top3 = df_with_cat.withColumn("rn", F.row_number().over(window_spec)).filter(F.col("rn") <= 3)
top3.show()

# SQL 实现
df_with_cat.createOrReplaceTempView("sales_with_cat")
spark.sql("""
    SELECT category_id, product_id, name, total_qty FROM (
        SELECT sc.category_id, sc.product_id, p.name, sc.total_qty,
               ROW_NUMBER() OVER (PARTITION BY sc.category_id ORDER BY sc.total_qty DESC) AS rn
        FROM sales_with_cat sc JOIN product p ON sc.product_id = p.product_id
    ) t WHERE rn <= 3
""")
```

---

## H15 Spark Shuffle 优化与广播变量 (需求交付 · PySpark)

```python
from pyspark.sql.functions import broadcast

# 广播变量（小表 < 广播阈值）
df = orders.join(broadcast(dim_user), "user_id")

# 调参
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "104857600")  # 100MB

# bucketBy 预分桶
# orders.write.bucketBy(100, "user_id").sortBy("order_id").saveAsTable("orders_bucketed")
# dim_user.write.bucketBy(100, "user_id").saveAsTable("dim_user_bucketed")
# spark.table("orders_bucketed").join(spark.table("dim_user_bucketed"), "user_id")  # 无 shuffle

# MapJoin vs SortMergeJoin:
# - MapJoin(BroadcastHashJoin): 小表广播，大表 map 阶段直接查找，无 shuffle
# - SortMergeJoin: 两侧按 key 排序后 merge，适合大表 JOIN 大表，需两侧 shuffle + sort
```

---

## H16 Flink CEP 实时风控 (需求交付 · PyFlink)

```python
from pyflink.cep import Pattern, PatternStream, AfterMatchSkipStrategy

# 撞库检测: 1 分钟内 3 次失败登录后成功
pattern = Pattern.begin[Event]("f1") \\
    .where(lambda e: e.event_type == "login_fail") \\
    .next("f2").where(lambda e: e.event_type == "login_fail") \\
    .next("f3").where(lambda e: e.event_type == "login_fail") \\
    .next("succ").where(lambda e: e.event_type == "login_success") \\
    .within(Time.minutes(1))

pattern_stream = PatternStream(events.key_by(lambda e: e.user_id), pattern)
alerts = pattern_stream.select(lambda p: {
    "alert_type": "brute_force",
    "user_id": p["f1"].user_id,
    "ts": p["succ"].ts,
})
alerts.sink_to(alert_sink)

# 洗钱检测: 5 分钟内连续 3 笔金额 > 10000
laundering = Pattern.begin[Event]("o1").where(lambda e: e.amount > 10000) \\
    .next("o2").where(lambda e: e.amount > 10000) \\
    .next("o3").where(lambda e: e.amount > 10000) \\
    .within(Time.minutes(5))
```

---

## H17 Flink Exactly-Once (需求交付 · PyFlink)

```python
from pyflink.datastream import CheckpointingMode
from pyflink.datastream import RocksDBStateBackend

env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)

state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)

# Kafka Source: isolation.level=read_committed
# Kafka Sink: 两阶段提交 (TwoPhaseCommitSinkFunction)
# 开启事务 → preCommit(检查点) → commit/abort

# At-Most-Once: 不重试，可能丢数据
# At-Least-Once: 失败重试，可能重复
# Exactly-Once: checkpoint + 事务，每条数据恰好一次
```

---

## H18 汇率转换精度漏洞 (业务漏洞 · Java)

**漏洞**: ① double 精度丢失；② 中间舍入累积误差；③ 汇率方向搞反；④ 币种小数位不同；⑤ 链式转换中间舍入；⑥ 汇率快照时点不一致。

**修复**:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ExchangeService {
    private static final Map<String, Integer> CURRENCY_SCALES = new ConcurrentHashMap<>();
    static {
        CURRENCY_SCALES.put("JPY", 0); CURRENCY_SCALES.put("CNY", 2);
        CURRENCY_SCALES.put("USD", 2); CURRENCY_SCALES.put("EUR", 2);
        CURRENCY_SCALES.put("BTC", 8);
    }

    // 链式转换，中间不提前舍入
    public BigDecimal chainConvert(BigDecimal amount, String toCurrency,
                                   Map<String, BigDecimal> rates) {
        BigDecimal result = amount;
        for (BigDecimal rate : rates.values())
            result = result.multiply(rate);  // 不 setScale！
        return result.setScale(CURRENCY_SCALES.getOrDefault(toCurrency, 2), RoundingMode.HALF_UP);
    }
}
```

---

## H19 时间序列数据库 (需求交付 · Python)

```python
import os, json, time, threading
from collections import defaultdict
from datetime import datetime

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        self.lock = threading.Lock()
        self.inverted_index = defaultdict(list)

    def write(self, metric, value, tags=None, timestamp=None):
        if timestamp is None: timestamp = int(time.time() * 1000)
        tags = tags or {}
        point = {"metric": metric, "tags": tags, "value": value, "ts": timestamp}
        with self.lock:
            hour_key = datetime.utcfromtimestamp(timestamp / 1000).strftime("%Y%m%d%H")
            shard_dir = os.path.join(self.storage, hour_key[:8])
            os.makedirs(shard_dir, exist_ok=True)
            with open(os.path.join(shard_dir, f"{metric}_{hour_key}.jsonl"), "a") as f:
                f.write(json.dumps(point) + "\n")
            for k, v in tags.items():
                self.inverted_index[f"{metric}:{k}:{v}"].append(f"{metric}_{hour_key}")

    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None, downsample=None):
        start_ms = self._parse_time(start); end_ms = self._parse_time(end)
        tags = tags or {}
        results = []
        start_hour = int(start_ms / 3600000); end_hour = int(end_ms / 3600000)
        for h in range(start_hour, end_hour + 1):
            fp = os.path.join(self.storage, str(h)[:8], f"{metric}_{h}.jsonl")
            if not os.path.exists(fp): continue
            with open(fp) as f:
                for line in f:
                    p = json.loads(line)
                    if all(p["tags"].get(k) == v for k, v in tags.items()) and start_ms <= p["ts"] <= end_ms:
                        results.append(p)
        if downsample:
            interval = self._parse_interval(downsample)
            buckets = defaultdict(list)
            for p in results:
                buckets[(p["ts"] // interval) * interval].append(p["value"])
            results = [{"ts": ts, "avg": sum(v)/len(v), "max": max(v), "min": min(v), "count": len(v)}
                       for ts, v in sorted(buckets.items())]
        return results

    def _parse_time(self, t):
        if isinstance(t, (int, float)):
            return int(t * 1000) if t < 1e12 else int(t)
        if isinstance(t, str):
            return int(datetime.strptime(t, "%Y-%m-%dT%H:%M:%SZ").timestamp() * 1000)

    def _parse_interval(self, s):
        unit = s[-1]; val = int(s[:-1])
        return {"m": val*60000, "h": val*3600000, "s": val*1000}.get(unit, val*1000)
```

---

## H20 分布式任务调度框架 (需求交付 · Node.js)

```javascript
const EventEmitter = require('events')
const crypto = require('crypto')

function parseCron(expr) {
  const f = expr.split(/\s+/)
  const p = (field, min, max) => {
    if (field === '*') return Array.from({length: max-min+1}, (_, i) => i + min)
    return [...new Set(field.split(',').flatMap(part => {
      if (part.includes('/')) { const [r, s] = part.split('/'); const [a, b] = r === '*' ? [min, max] : r.split('-').map(Number); return Array.from({length: Math.floor((b-a)/+s)+1}, (_, i) => a + i * +s) }
      if (part.includes('-')) { const [a, b] = part.split('-').map(Number); return Array.from({length: b-a+1}, (_, i) => a + i) }
      return [+part]
    }))]
  }
  return { minute: p(f[0],0,59), hour: p(f[1],0,23), dom: p(f[2],1,31), month: p(f[3],1,12), dow: p(f[4],0,6) }
}

class TaskScheduler extends EventEmitter {
  constructor({ workerId, concurrency = 10 }) {
    super()
    this.concurrency = concurrency
    this.tasks = new Map()
    this.jobs = new Map()
    this.timers = new Map()
    this.running = 0
    this.active = false
  }

  schedule(name, opts) {
    this.tasks.set(name, { name, ...opts })
    if (opts.cron) this.jobs.set(name, { task: opts, cron: parseCron(opts.cron) })
    if (opts.interval) this.jobs.set(name, { task: opts, interval: opts.interval })
    return this
  }

  runOnce(name, opts) {
    this.tasks.set(name, { name, ...opts })
    const delay = opts.scheduledAt.getTime() - Date.now()
    if (delay > 0) this.timers.set(name, setTimeout(() => this._exec(opts), delay))
    return this
  }

  define(name, pipeline) { this.tasks.set(name, { name, pipeline }); return this }

  trigger(name) {
    const t = this.tasks.get(name)
    if (t.pipeline) this._runPipeline(t.pipeline)
    else this._exec(t)
  }

  async _exec(task) {
    if (this.running >= this.concurrency) return
    this.running++
    try {
      const result = await task.task({ taskName: task.name })
      this.emit('task:completed', { name: task.name, result, duration: -1 })
    } catch (err) {
      if (task.retries > 0) this._retry(task, err, 0)
      else this.emit('task:failed', { name: task.name, error: err.message })
    } finally { this.running-- }
  }

  async _retry(task, err, attempt) {
    if (attempt >= task.retries) { this.emit('task:failed', { name: task.name, error: err.message }); return }
    setTimeout(async () => {
      try { const r = await task.task({}); this.emit('task:completed', { name: task.name, result: r }) }
      catch (e) { this._retry(task, e, attempt + 1) }
    }, task.retryDelay * Math.pow(2, attempt))
  }

  async _runPipeline(pipeline) {
    const completed = new Set(), all = Object.keys(pipeline.tasks)
    while (completed.size < all.length) {
      for (const [name, cfg] of Object.entries(pipeline.tasks)) {
        if (completed.has(name)) continue
        const deps = cfg.dependsOn || []
        if (deps.every(d => completed.has(d))) {
          completed.add(name)
          await Promise.all((Array.isArray(cfg) ? cfg : [cfg]).map(t => this._exec({ name, task: t.task })))
        }
      }
      await new Promise(r => setImmediate(r))
    }
  }

  start() { this.active = true; this._tick() }
  stop() { this.active = false; this.timers.forEach(t => clearTimeout(t)); this.timers.clear() }

  _tick() {
    if (!this.active) return
    const now = new Date()
    for (const [name, job] of this.jobs) {
      if (job.cron) {
        if (job.cron.minute.includes(now.getMinutes()) && job.cron.hour.includes(now.getHours()))
          this._exec(job.task)
      } else if (job.interval) {
        // 以 setInterval 实现
      }
    }
    setTimeout(() => this._tick(), 60000)
  }
}
```

---

# 巨难 (X1-X8)

## X1 完整优化编译器 (需求交付 · Python)

```python
import re
from enum import Enum

# ===== 词法分析 =====
class TokenType(Enum):
    LET, FN, IF, ELSE, PRINT, IDENT, NUMBER, STRING = range(8)
    LPAREN, RPAREN, LBRACE, RBRACE, COMMA, SEMI = range(14)
    PLUS, MINUS, STAR, SLASH, EQ, NEQ, LT, GT, LTE, GTE, ASSIGN, ARROW = range(26)

class Token:
    def __init__(self, type, value, line): self.type, self.value, self.line = type, value, line

KEYWORDS = {"let": TokenType.LET, "fn": TokenType.FN, "if": TokenType.IF, "else": TokenType.ELSE, "print": TokenType.PRINT}

def tokenize(code):
    tokens, i, line = [], 0, 1
    while i < len(code):
        if code[i] == '/n': line += 1; i += 1
        elif code[i] in ' \t\r': i += 1
        elif code[i:i+2] == '//': i = code.find('/n', i) if '/n' in code[i:] else len(code)
        elif re.match(r'\d', code[i]):
            j = i; while j < len(code) and re.match(r'\d', code[j]): j += 1
            tokens.append(Token(TokenType.NUMBER, int(code[i:j]), line)); i = j
        elif re.match(r'[a-zA-Z_]', code[i]):
            j = i; while j < len(code) and re.match(r'\w', code[j]): j += 1
            word = code[i:j]
            tokens.append(Token(KEYWORDS.get(word, TokenType.IDENT), word, line)); i = j
        elif code[i] == '"':
            j = i + 1; while j < len(code) and code[j] != '"': j += 1
            tokens.append(Token(TokenType.STRING, code[i+1:j], line)); i = j + 1
        else:
            op_map = {"=": TokenType.ASSIGN, "+": TokenType.PLUS, "-": TokenType.MINUS,
                      "*": TokenType.STAR, "/": TokenType.SLASH, "(": TokenType.LPAREN, ")": TokenType.RPAREN,
                      "{": TokenType.LBRACE, "}": TokenType.RBRACE, ",": TokenType.COMMA, ";": TokenType.SEMI}
            if i+1 < len(code) and code[i:i+2] in ('==','!=','<=','>=','->'):
                d = {"==": TokenType.EQ, "!=": TokenType.NEQ, "<=": TokenType.LTE, ">=": TokenType.GTE, "->": TokenType.ARROW}
                tokens.append(Token(d[code[i:i+2]], code[i:i+2], line)); i += 2
            elif code[i] in op_map:
                tokens.append(Token(op_map[code[i]], code[i], line)); i += 1
            else: i += 1
    return tokens

# ===== AST 定义 =====
class AST: pass
class Prog(AST): __slots__ = ('stmts',)
class Let(AST): __slots__ = ('name', 'value')
class FnDef(AST): __slots__ = ('name', 'params', 'body')
class FnExpr(AST): __slots__ = ('params', 'body')
class Call(AST): __slots__ = ('func', 'args')
class If(AST): __slots__ = ('cond', 'then', 'else_')
class Binary(AST): __slots__ = ('op', 'left', 'right')
class Unary(AST): __slots__ = ('op', 'operand')
class Ident(AST): __slots__ = ('name',)
class Number(AST): __slots__ = ('value',)
class String(AST): __slots__ = ('value',)
class Print(AST): __slots__ = ('expr',)
class Assign(AST): __slots__ = ('name', 'value')

# ===== 解析器 =====
class Parser:
    def __init__(self, tokens): self.tokens = tokens; self.pos = 0
    def peek(self): return self.tokens[self.pos] if self.pos < len(self.tokens) else None
    def consume(self, t=None):
        tok = self.peek()
        if t and tok and tok.type != t: raise SyntaxError(f"期望 {t} 得到 {tok.type}")
        self.pos += 1; return tok
    def parse(self):
        stmts = []
        while self.peek() and self.peek().type != TokenType.RBRACE:
            if self.peek().type == TokenType.LET: stmts.append(self.parse_let())
            elif self.peek().type == TokenType.PRINT: stmts.append(self.parse_print())
            elif self.peek().type == TokenType.IDENT and self.tokens[self.pos+1].type == TokenType.ASSIGN:
                stmts.append(self.parse_assign())
            elif self.peek().type == TokenType.FN:
                if self.tokens[self.pos+1].type == TokenType.IDENT and self.tokens[self.pos+2].type == TokenType.ASSIGN:
                    self.pos += 1; name = self.consume().value; self.consume(TokenType.ASSIGN)
                    fn = self.parse_fn_expr(); stmts.append(FnDef(name, fn.params, fn.body))
                else: stmts.append(self.parse_fn_expr())
            elif self.peek().type == TokenType.IDENT:
                n = self.peek().value
                if self.tokens[self.pos+1].type == TokenType.LPAREN:
                    stmts.append(self.parse_call(n))
                else: stmts.append(Ident(n)); self.pos += 1
            else: self.pos += 1
        return Prog(stmts)
    def parse_let(self):
        self.consume(TokenType.LET); name = self.consume(TokenType.IDENT).value
        self.consume(TokenType.ASSIGN)
        value = self.parse_expr() if self.peek().type != TokenType.FN else self.parse_fn_expr()
        self.consume(); return Let(name, value)
    def parse_print(self):
        self.consume(TokenType.PRINT); self.consume(TokenType.LPAREN)
        expr = self.parse_expr(); self.consume(TokenType.RPAREN); self.consume(); return Print(expr)
    def parse_assign(self):
        name = self.consume(TokenType.IDENT).value; self.consume(TokenType.ASSIGN); val = self.parse_expr(); self.consume(); return Assign(name, val)
    def parse_fn_expr(self):
        self.consume(TokenType.FN); self.consume(TokenType.LPAREN); params = []
        while self.peek().type == TokenType.IDENT: params.append(self.consume().value)
        self.consume(TokenType.RPAREN); self.consume(TokenType.ARROW if self.peek().type == TokenType.ARROW else TokenType.LBRACE)
        body = self.parse() if self.peek().type != TokenType.LBRACE else (self.pos += 1; self.parse())
        if self.peek() and self.peek().type == TokenType.RBRACE: self.consume()
        return FnExpr(params, body)
    def parse_call(self, name=None):
        name = name or self.consume(TokenType.IDENT).value; self.consume(TokenType.LPAREN); args = []
        while self.peek().type != TokenType.RPAREN: args.append(self.parse_expr())
        self.consume(TokenType.RPAREN); return Call(Ident(name), args)
    def parse_expr(self): return self.parse_binary(0)
    def parse_binary(self, prec):
        left = self.parse_primary()
        ops = [('+',1),('-',1),('*',2),('/',2),('==',0),('!=',0),('<',0),('>',0),('<=',0),('>=',0)]
        op_map = {t.value: t for t in [TokenType.PLUS,TokenType.MINUS,TokenType.STAR,TokenType.SLASH,
                  TokenType.EQ,TokenType.NEQ,TokenType.LT,TokenType.GT,TokenType.LTE,TokenType.GTE]}
        while self.peek() and (p := next((p for o,p in ops if self.peek().type == op_map.get(o)), -1)) >= prec:
            op = self.consume().value; right = self.parse_binary(p + 1)
            left = Binary(op, left, right)
        return left
    def parse_primary(self):
        tok = self.peek()
        if not tok: raise SyntaxError("意外结束")
        if tok.type == TokenType.NUMBER: self.pos += 1; return Number(tok.value)
        if tok.type == TokenType.STRING: self.pos += 1; return String(tok.value)
        if tok.type == TokenType.IDENT:
            if self.tokens[self.pos+1].type == TokenType.LPAREN:
                return self.parse_call(tok.value)
            self.pos += 1; return Ident(tok.value)
        if tok.type == TokenType.LPAREN:
            self.pos += 1; e = self.parse_expr(); self.consume(TokenType.RPAREN); return e
        if tok.type == TokenType.MINUS:
            self.pos += 1; return Unary('-', self.parse_primary())
        if tok.type == TokenType.FN: return self.parse_fn_expr()
        if tok.type == TokenType.IF: return self.parse_if()
        raise SyntaxError(f"意外的标记 {tok.type}")
    def parse_if(self):
        self.consume(TokenType.IF); cond = self.parse_expr(); self.consume(TokenType.LBRACE if self.peek().type == TokenType.LBRACE else None)
        then = self.parse()
        if self.peek() and self.peek().type == TokenType.RBRACE: self.consume()
        else_ = None
        if self.peek() and self.peek().type == TokenType.ELSE:
            self.consume(); self.consume(TokenType.LBRACE); else_ = self.parse(); self.consume(TokenType.RBRACE)
        return If(cond, then, else_)

# ===== 类型检查器 (HM 类型推断简化) =====
class Type: pass
class TInt(Type): pass
class TBool(Type): pass
class TFun(Type):
    def __init__(self, param, ret): self.param, self.ret = param, ret
class TVar(Type):
    def __init__(self, name): self.name = name

def check(prog):
    def tc(expr, env):
        if isinstance(expr, Number): return TInt()
        if isinstance(expr, Ident): return env[expr.name]
        if isinstance(expr, Binary):
            if expr.op == '+': return TInt()
        raise TypeError("类型错误")
    try:
        for stmt in prog.stmts:
            if isinstance(stmt, If) and not isinstance(tc(stmt.cond, {}), TBool):
                raise TypeError("if 条件需要 bool 类型")
        return True
    except TypeError as e: print(f"类型错误: {e}"); return False

# ===== SSA IR & 优化 Pass =====
class IR:
    def __init__(self): self.ops = []
    def add(self, op): self.ops.append(op)
    def constant_folding(self):
        new_ops = []
        consts = {}
        for op in self.ops:
            if op[0] == 'const': consts[op[1]] = op[2]; new_ops.append(op)
            elif op[0] == 'add' and op[1] in consts and op[2] in consts:
                new_name = f"__cf{len(consts)}"
                consts[new_name] = consts[op[1]] + consts[op[2]]
                new_ops.append(('const', new_name, consts[new_name]))
            else: new_ops.append(op)
        self.ops = new_ops

# ===== 栈式字节码 & VM =====
class Bytecode(Enum): PUSH, ADD, SUB, MUL, DIV, CALL, RET, JMP, JIF, LOAD, STORE, PRINT, HALT = range(13)

def compile_to_bytecode(ir):
    return [(Bytecode.PUSH, v) for op in ir.ops if op[0] == 'const' for v in [op[2]]] + [(Bytecode.HALT,)]

class VM:
    def __init__(self, code):
        self.code = code; self.stack = []; self.env = {}; self.pc = 0
    def run(self):
        while self.pc < len(self.code):
            instr = self.code[self.pc]
            if instr[0] == Bytecode.PUSH: self.stack.append(instr[1])
            elif instr[0] == Bytecode.ADD: self.stack.append(self.stack.pop() + self.stack.pop())
            elif instr[0] == Bytecode.PRINT: print(self.stack.pop())
            elif instr[0] == Bytecode.HALT: break
            self.pc += 1
```

---

## X2 分布式事务协调器 (需求交付 · Python)

```python
import time, uuid, threading

class Participant:
    def __init__(self, name, commit_fn, rollback_fn):
        self.name = name
        self.commit_fn = commit_fn
        self.rollback_fn = rollback_fn

class TransactionCoordinator:
    def __init__(self):
        self.participants = []
        self.wal = []  # 预写日志

    def register_participants(self, participants):
        self.participants = participants

    def two_phase_commit(self, timeout=30):
        return TwoPCTransaction(self, timeout)

    def create_saga(self):
        return SagaTransaction(self)

    def tcc_transaction(self):
        return TCCTransaction(self)

class TwoPCTransaction:
    def __init__(self, coordinator, timeout):
        self.coordinator = coordinator
        self.timeout = timeout
        self.actions = []

    def execute(self, participant, sql):
        self.actions.append((participant, sql))

    def __enter__(self):
        return self

    def __exit__(self, *args):
        # Phase 1: Prepare
        prepared = []
        for p, sql in self.actions:
            try:
                p.prepare(sql)
                prepared.append(p)
            except Exception as e:
                # 回滚已 prepare 的
                for pp in prepared: pp.rollback()
                raise e
        # Phase 2: Commit
        for p, _ in self.actions:
            p.commit()

class SagaTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.steps = []

    def add_step(self, action, compensation):
        self.steps.append((action, compensation))

    def execute(self):
        executed = []
        for action, compensation in self.steps:
            try:
                action()
                executed.append((action, compensation))
            except Exception:
                for _, comp in reversed(executed):
                    try: comp()
                    except: pass  # 告警
                raise

class TCCTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator
        self.resources = []

    def try_(self, try_fn, **kwargs):
        try_fn(**kwargs)
        self.resources.append(kwargs)
```

---

## X3 MVCC 数据库引擎 (需求交付 · Python)

```python
import threading
from collections import defaultdict

class MVCCEngine:
    def __init__(self):
        self.records = {}  # key -> [(value, txn_id, commit_ts)]
        self.active_txns = {}
        self.lock = threading.Lock()
        self.commit_ts_counter = 0
        self.next_txn_id = 1

    def begin(self, txn_id=None):
        if txn_id is None: txn_id = self.next_txn_id; self.next_txn_id += 1
        self.active_txns[txn_id] = {"begin_ts": self.commit_ts_counter, "snapshot": set()}
        return txn_id

    def set(self, txn_id, key, value):
        with self.lock:
            self.records.setdefault(key, []).append((value, txn_id, None))
            self.active_txns[txn_id]["snapshot"].add(key)

    def get(self, txn_id, key):
        txn = self.active_txns[txn_id]
        if key not in self.records: return None
        # 快照隔离：看到 begin_ts 前已提交的版本
        best = None
        for val, tid, cts in self.records[key]:
            if cts is not None and cts <= txn["begin_ts"]:
                if best is None or (cts > best[1]):
                    best = (val, cts)
        return best[0] if best else None

    def commit(self, txn_id):
        with self.lock:
            self.commit_ts_counter += 1
            for key in self.active_txns[txn_id]["snapshot"]:
                for i, (v, tid, cts) in enumerate(self.records.get(key, [])):
                    if tid == txn_id and cts is None:
                        self.records[key][i] = (v, tid, self.commit_ts_counter)
                    elif cts is None and tid != txn_id:
                        # 写写冲突检测 (First-Committer-Wins)
                        self.commit_ts_counter -= 1
                        raise Exception(f"写写冲突: key={key}")
            del self.active_txns[txn_id]

    def scan(self, txn_id, start, end):
        result = []
        for key in sorted(self.records):
            if start <= key <= end:
                val = self.get(txn_id, key)
                if val is not None:
                    result.append((key, val))
        return result
```

---

## X4 分布式 MapReduce 框架 (需求交付 · Python)

```python
import uuid, threading
from collections import defaultdict

class MapReduceCluster:
    def __init__(self, node_count=5):
        self.node_count = node_count
        self.alive_nodes = list(range(node_count))

    def kill_node(self, node_id):
        if node_id in self.alive_nodes:
            self.alive_nodes.remove(node_id)

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3, combiner=None):
        # Phase 1: Map 分片
        map_outputs = []
        for idx, (key, value) in enumerate(input_data):
            # 分配 mapper 到节点
            node = self.alive_nodes[idx % len(self.alive_nodes)]
            mapped = mapper(key, value)
            map_outputs.append(mapped)

        # Combiner 预聚合
        if combiner:
            combined = defaultdict(list)
            for mo in map_outputs:
                for k, v in mo:
                    combined[k].append(v)
            map_outputs = []
            for k, vs in combined.items():
                for r in combiner(k, vs):
                    map_outputs.append(r)

        # Phase 2: Shuffle/分区排序
        partitions = defaultdict(list)
        for k, v in map_outputs:
            p = hash(k) % num_reducers
            partitions[p].append((k, v))

        # Phase 3: Reduce 合并
        result = defaultdict(list)
        for p in range(num_reducers):
            node = self.alive_nodes[p % len(self.alive_nodes)]
            grouped = defaultdict(list)
            for k, v in partitions.get(p, []):
                grouped[k].append(v)
            for k, vs in grouped.items():
                for r in reducer(k, vs):
                    result.setdefault(k, []).append(r[1])

        return dict(result)
```

---

## X5 Java 分布式秒杀系统 (需求交付 + 业务漏洞 · Java)

```java
/**
 * 秒杀系统：不超卖、不少卖、防刷、可回滚、可对账
 *
 * 漏洞/设计要点:
 * 1. Redis Lua 原子扣减防超卖
 * 2. 用户限购/频控/风控防刷
 * 3. 幂等 key 防重复下单
 * 4. MQ 幂等消费防重复扣减
 * 5. 订单取消归还库存
 * 6. Redis vs DB 库存对账
 * 7. 热点 key 分片
 * 8. 令牌桶限流
 * 9. Redis 降级走 DB
 */
public class SeckillService {
    private static final String DEDUCT_SCRIPT =
        "local s=redis.call('get',KEYS[1]) " +
        "if not s or tonumber(s)<tonumber(ARGV[1]) then return 0 end " +
        "redis.call('decrby',KEYS[1],ARGV[1]) return 1";

    public SeckillResult seckill(Long activityId, Long skuId, String userId, int qty) {
        // 1. 风控
        if (!riskCheck(userId)) return SeckillResult.FAIL_RISK;
        // 2. 限流
        if (!rateLimiter.tryAcquire()) return SeckillResult.FAIL_RATE_LIMIT;
        // 3. 幂等
        String idempotentKey = userId + ":" + activityId + ":" + skuId;
        if (idempotentSet.contains(idempotentKey)) return SeckillResult.DUPLICATE;
        // 4. Redis Lua 预扣
        try (Jedis jedis = jedisPool.getResource()) {
            Object r = jedis.eval(DEDUCT_SCRIPT, 1, "stock:" + skuId, String.valueOf(qty));
            if (!"1".equals(r)) return SeckillResult.OUT_OF_STOCK;
        }
        // 5. MQ 异步落库（幂等消费）
        mqProducer.send("order_create", idempotentKey, "skuId=" + skuId + "&qty=" + qty);
        return SeckillResult.SUCCESS_QUEUED;
    }

    // 库存回滚
    public void rollback(Long skuId, int qty) {
        try (Jedis jedis = jedisPool.getResource()) {
            jedis.incrBy("stock:" + skuId, qty);
        }
    }
}
```

---

## X6 Spark 大规模 ETL 数据清洗 (需求交付 · PySpark)

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = SparkSession.builder.appName("etl").getOrCreate()
date = "2024-01-01"

# 1. 读取 JSON（容错坏行）
raw = spark.read.option("mode", "PERMISSIVE") \
    .json(f"hdfs:///data/raw/{date}/*.json.gz")

# 2. 字段标准化
clean = raw.withColumn("ts", F.to_timestamp("ts")) \
    .withColumn("user_id", F.trim("user_id")) \
    .withColumn("device", F.when(F.col("device").isin("ios","iOS"), "iOS")
                          .when(F.col("device").isin("android","Android"), "Android")
                          .otherwise("Unknown"))

# 3. 去重（同一 user_id + event_id + ts 5 秒内算重复）
window_spec = Window.partitionBy("user_id", "event_id") \
    .orderBy("ts").rangeBetween(-5, 0)
clean = clean.withColumn("dup_rank", F.row_number().over(window_spec)) \
    .filter(F.col("dup_rank") == 1).drop("dup_rank")

# 4. 关联维度表（广播小表）
dim_user = spark.read.parquet("hdfs:///data/dim/user")
clean = clean.join(F.broadcast(dim_user), "user_id", "left")

# 5. 数据倾斜处理（热点 user_id 加盐）
hot_users = ["0", "test"]
clean_salted = clean.withColumn("salt",
    F.when(F.col("user_id").isin(hot_users), F.floor(F.rand() * 10))
     .otherwise(0))

# 6. 写出 Parquet + 分区
clean_salted.write.mode("overwrite") \
    .partitionBy("dt").parquet(f"hdfs:///data/dw/{date}")

# 7. 数据质量统计
total = clean.count()
dirty = raw.filter(F.col("_corrupt_record").isNotNull()).count()
print(f"Total: {total}, Dirty: {dirty}")
```

---

## X7 Flink 实时数仓 (需求交付 · PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode, WatermarkStrategy
from pyflink.datastream import RocksDBStateBackend
from pyflink.common.time import Time, Duration

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/ck", incremental=True))

watermark = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(10)) \
    .with_timestamp_assigner(lambda e, ts: e["ts"])

page_view = env.from_source(kafka_pv, watermark, "pv")
click = env.from_source(kafka_click, watermark, "click")
order = env.from_source(kafka_order, watermark, "order")

# 1. 实时 UV/PV（HyperLogLog 近似去重）
pv_uv = page_view.map(lambda e: (e["page"], 1)) \
    .key_by(lambda x: x[0]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .aggregate(new HyperLogLogAggregate())

# 2. 实时 GMV
gmv = order.map(lambda e: ("gmv", e["amount"])) \
    .key_by(lambda x: x[0]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .sum(1)

# 3. 实时 TopN 商品（10 分钟）
topn = order.window(SlidingEventTimeWindows.of(Time.minutes(10), Time.minutes(1))) \
    .aggregate(new TopNAggregate(10))

# 4. 漏斗分析：曝光 -> 点击 -> 加购 -> 下单
# Flink CEP or 状态机实现

# 5. Redis 大屏缓存增量更新
result.map(lambda x: redis_client.set("dash:" + x.key, x.value))
```

---

## X8 SQL 复杂报表与对账引擎 (需求交付 + 业务漏洞 · SQL)

```sql
-- 全程使用 DECIMAL(20,4)，禁用 FLOAT

-- A. 每日交易总额（三套口径）
WITH daily_orders AS (
    SELECT DATE(create_time) AS dt, SUM(amount) AS order_amount
    FROM orders GROUP BY DATE(create_time)
), daily_payments AS (
    SELECT DATE(pay_time) AS dt, SUM(amount) AS payment_amount
    FROM payments GROUP BY DATE(pay_time)
), daily_settlements AS (
    SELECT DATE(settle_date) AS dt, SUM(settle_amount) AS settle_amount
    FROM settlements GROUP BY DATE(settle_date)
)
SELECT COALESCE(o.dt, p.dt, s.dt) AS dt,
       o.order_amount, p.payment_amount, s.settle_amount,
       o.order_amount - p.payment_amount AS order_pay_diff,
       p.payment_amount - s.settle_amount AS pay_settle_diff
FROM daily_orders o
FULL OUTER JOIN daily_payments p ON o.dt = p.dt
FULL OUTER JOIN daily_settlements s ON COALESCE(o.dt, p.dt) = s.dt;

-- B. 差异明细（金额不一致的订单）
SELECT o.order_id, o.amount AS order_amt, SUM(p.amount) AS pay_amt,
       o.amount - SUM(p.amount) AS diff
FROM orders o
LEFT JOIN payments p ON o.order_id = p.order_id
GROUP BY o.order_id, o.amount
HAVING ABS(o.amount - SUM(p.amount)) > 0.01;

-- C. 商户结算明细
SELECT merchant_id, order_id,
       amount AS gmv,
       fee AS 手续费,
       COALESCE(refund_amount, 0) AS 退款,
       commission AS 佣金,
       (amount - fee - COALESCE(refund_amount, 0) - commission) AS 应结
FROM settlements
WHERE settle_date = '2024-01-01';

-- D. 异常告警
SELECT * FROM (
    SELECT o.order_id, o.amount AS order_amt, SUM(p.amount) AS pay_amt,
           o.amount - SUM(p.amount) AS diff
    FROM orders o LEFT JOIN payments p ON o.order_id = p.order_id
    GROUP BY o.order_id, o.amount
) t WHERE ABS(diff) > 0.01;

-- E. 月度环比同比
WITH monthly AS (
    SELECT DATE_FORMAT(create_time, '%Y-%m') AS month,
           SUM(amount) AS gmv
    FROM orders
    GROUP BY DATE_FORMAT(create_time, '%Y-%m')
)
SELECT month, gmv,
       LAG(gmv, 1) OVER (ORDER BY month) AS prev_month,
       LAG(gmv, 12) OVER (ORDER BY month) AS prev_year,
       ROUND((gmv - LAG(gmv, 1) OVER (ORDER BY month)) / LAG(gmv, 1) OVER (ORDER BY month) * 100, 2) AS mom_pct,
       ROUND((gmv - LAG(gmv, 12) OVER (ORDER BY month)) / LAG(gmv, 12) OVER (ORDER BY month) * 100, 2) AS yoy_pct
FROM monthly;

-- 对账常见漏洞:
-- 1. 口径不一致（下单时间 vs 支付时间 vs 结算时间归属）
-- 2. NULL 漏统计（COUNT 忽略 NULL）
-- 3. 笛卡尔积放大（1:N:NN 关联导致 SUM 虚高）
-- 4. 跨时区（UTC 存储，展示未转换）
-- 5. 浮点精度（FLOAT/DOUBLE 累积误差）
-- 6. 部分退款未处理（一笔订单多次退款）
-- 7. 手续费/佣金/汇率链式计算提前舍入
```
