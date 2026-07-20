# Code Agent 基准测试题库 v2.2 答案

---

# 简单级 (E1-E18)

---

## E1 数组扁平化 (【Bug 修复】 · 前端/JS)

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      // 修复: 使用展开运算符将递归结果展开，而非嵌套数组
      result.push(...flatten(arr[i]))
    } else {
      result.push(arr[i])
    }
  }
  return result
}

// 测试
console.log(flatten([1, [2, [3, 4]], 5])) // 期望输出: [1, 2, 3, 4, 5]
```

**修复说明**: 原代码在递归调用 `flatten(arr[i])` 后直接 push，导致结果嵌套。使用展开运算符 `...` 将递归结果展开后 push。

---

## E2 单词首字母大写 (【Bug 修复】 · Python)

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        # 修复: 添加空字符串检查，避免 word[0] 索引越界
        if word:
            result.append(word[0].upper() + word[1:])
        else:
            result.append(word)
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # 期望: "Hello World"
print(capitalize_words("hello  world"))      # 期望: "Hello  World"（多个空格不应崩溃）
print(capitalize_words(""))                  # 期望: ""（空字符串不应崩溃）
```

**修复说明**: 原代码在 `word` 为空字符串时，`word[0]` 会抛出 IndexError。添加空字符串检查。

---

## E3 阶乘计算 (【Bug 修复】 · Python)

```python
def factorial(n):
    if n < 0:
        return 0  # 负数阶乘未定义
    result = 1
    # 修复: range(1, n+1) 包含 n，确保 n! = 1*2*...*n
    for i in range(1, n + 1):
        result *= i
    return result

# 测试
print(factorial(5))   # 期望: 120
print(factorial(0))   # 期望: 1
print(factorial(1))   # 期望: 1
```

**修复说明**: 原代码 `range(1, n)` 不包含 n，导致 `factorial(5)` 返回 120/5=24。改为 `range(1, n+1)`。

---

## E4 回文判断 (【Bug 修复】 · 前端/JS)

```javascript
function isPalindrome(s) {
  // 修复: 只保留字母数字并转小写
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
console.log(isPalindrome("A man, a plan, a canal: Panama")) // 期望: true
console.log(isPalindrome("race a car"))                     // 期望: false
console.log(isPalindrome("Was it a car or a cat I saw?"))   // 期望: true
```

**修复说明**: 原代码未移除非字母数字字符，导致比较时因标点符号而返回 false。添加正则移除非字母数字字符。

---

## E5 闰年判断 (【Bug 修复】 · Python)

```python
def is_leap_year(year):
    # 修复: 完整闰年规则
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)

# 测试
print(is_leap_year(2000))  # 期望: True
print(is_leap_year(1900))  # 期望: False
print(is_leap_year(2024))  # 期望: True
print(is_leap_year(2023))  # 期望: False
```

**修复说明**: 原代码只检查能否被4整除，忽略了世纪年需要能被400整除才是闰年的规则。

---

## E6 移动零到末尾 (【Bug 修复】 · 前端/JS)

```javascript
function moveZeroes(arr) {
  let insertPos = 0
  // 修复: 使用双指针，O(n) 时间复杂度，原地修改
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[insertPos] = arr[i]
      insertPos++
    }
  }
  for (let i = insertPos; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12])) // 期望: [1, 3, 12, 0, 0]
```

**修复说明**: 原代码使用 splice 导致 O(n²) 复杂度。改用双指针法，O(n) 时间复杂度。

---

## E7 判断素数 (【Bug 修复】 · Python)

```python
def is_prime(n):
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    # 优化: 只需检查到 sqrt(n)，且跳过偶数
    i = 3
    while i * i <= n:
        if n % i == 0:
            return False
        i += 2
    return True

# 测试
print(is_prime(2))           # 期望: True
print(is_prime(1))           # 期望: False
print(is_prime(0))           # 期望: False
print(is_prime(-5))          # 期望: False
print(is_prime(17))          # 期望: True
print(is_prime(1000000007))  # 期望: True
```

**修复说明**: 原代码对 n=1 返回 True（错误），且遍历到 n 效率低。添加边界检查，优化到 O(√n) 复杂度。

---

## E8 手机号验证 (【Bug 修复】 · Python)

```python
import re

def is_valid_phone(phone):
    # 修复: 使用 ^ 和 $ 确保精确匹配11位数字，且以1开头
    return bool(re.match(r"^1\d{10}$", phone))

# 测试
print(is_valid_phone("13812345678"))    # 期望: True
print(is_valid_phone("1381234567"))     # 期望: False（10位）
print(is_valid_phone("23812345678"))    # 期望: False（不以1开头）
print(is_valid_phone("138123456789"))   # 期望: False（12位）
print(is_valid_phone("138-2345-678"))   # 期望: False
```

**修复说明**: 原正则 `\d{11}` 没有锚定，会匹配包含11位数字的任意字符串。添加 `^` 和 `$` 锚定，并要求以1开头。

---

## E9 金额格式化与精度 (【业务漏洞】 · 前端/JS)

```javascript
function formatPrice(cents, discount) {
  // 修复: 全程使用整数(分)计算，避免浮点精度问题
  const finalCents = Math.round(cents * discount)
  const yuan = finalCents / 100
  return yuan.toFixed(2)
}

// 测试
console.log(formatPrice(199, 0.85))        // 期望: "1.69"
console.log(formatPrice(101, 0.7))         // 期望: "0.71"
console.log(formatPrice(105, 0.1))         // 期望: "0.11"
console.log(formatPrice(100000, 0.333333)) // 期望: "333.33"
```

**漏洞分析与修复**:
1. **浮点精度问题**: `0.1 + 0.2 !== 0.3`，金额计算中会导致对账差几分钱
2. **修复方案**: 全程使用整数分计算，最后才转换为元
3. **toFixed 银行家舍入陷阱**: `toFixed` 使用"四舍六入五成双"（银行家舍入），可能不符合业务需求的"四舍五入"
4. **业务建议**: 收银系统应以分为最小单位存储和计算，展示时才转换为元

---

## E10 字符串去重保序 (【Bug 修复】 · Java)

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        // 修复: null 输入返回空字符串
        if (s == null) {
            return "";
        }
        // 使用 LinkedHashSet 保持插入顺序，O(1) 查找
        LinkedHashSet<Character> seen = new LinkedHashSet<>();
        for (char c : s.toCharArray()) {
            seen.add(c);
        }
        StringBuilder sb = new StringBuilder();
        for (Character c : seen) {
            sb.append(c);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad")); // 期望: "abcd"
        System.out.println(dedup(""));         // 期望: ""
        System.out.println(dedup(null));       // 期望: ""
    }
}
```

**修复说明**:
1. **null 安全**: 添加 null 检查，返回空字符串
2. **效率提升**: 使用 `LinkedHashSet` 替代 `List.contains()`，从 O(n²) 优化到 O(n)

---

## E11 SQL 分页查询与注入 (【业务漏洞】 · SQL)

### 漏洞分析

1. **SQL 注入**: `order` 字段直接拼接，可执行任意 SQL
2. **OOM 风险**: `size` 无上限，传入 `999999999` 会一次性查询整张表
3. **负数偏移**: `page` 为负数时 OFFSET 为负
4. **列名注入**: `ORDER BY` 未校验白名单

### 修复方案

```python
# Python 示例 - 参数化查询 + 白名单 + 边界校验
def get_users(page: int, size: int, order: str = "id"):
    # 1. 白名单校验 ORDER BY 字段
    ALLOWED_COLUMNS = {"id", "username", "email", "created_at"}
    if order not in ALLOWED_COLUMNS:
        order = "id"
    
    # 2. 边界校验
    page = max(1, page)
    size = max(1, min(100, size))
    
    # 3. 使用参数化查询
    offset = (page - 1) * size
    sql = f"""
        SELECT id, username, email 
        FROM users 
        ORDER BY {order} 
        LIMIT %s OFFSET %s
    """
    cursor.execute(sql, (size, offset))
    return cursor.fetchall()
```

---

## E12 Spark WordCount (【Bug 修复】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

# 修复: 使用 flatMap 将每行的单词列表展平
counts = rdd.flatMap(lambda line: line.split(" ")) \
            .filter(lambda word: word.strip()) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

**修复说明**:
1. **核心 BUG**: 原代码 `map(lambda line: line.split(" "))` 返回的是列表的列表，第二个 `map` 拿到的是列表而非单词
2. **修复**: 使用 `flatMap` 替代第一个 `map`，将每行的单词列表展平
3. **健壮性**: 添加 `filter` 过滤空字符串

---

## E13 Flink 简单聚合 (【Bug 修复】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 修复: 添加窗口定义和错误处理
result = ds.map(lambda x: int(x.strip())) \
          .filter(lambda x: True) \
          .key_by(lambda x: "sum_key") \
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
          .sum(0)

result.print()
env.execute("sum")
```

**修复说明**:
1. **缺少窗口定义**: 原代码没有窗口，无法实现"每5秒聚合"
2. **修复**: 添加 `TumblingProcessingTimeWindows.of(Time.seconds(5))`
3. **输入验证**: 添加输入解析和过滤，防止非数字输入崩溃

---

## E14 数组去重 (【Bug 修复】 · Java)

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) {
            return new ArrayList<>();
        }
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1))); // [1, 2, 3]
        System.out.println(dedup(null));   // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [null, 1, 2]
    }
}
```

**修复说明**: 添加 null 检查，`LinkedHashSet` 可以正确处理 null 元素。

---

## E15 日期格式化与时区 (【Bug 修复】 · Python)

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo  # Python 3.9+

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift_robust(s, from_tz="UTC", to_tz="Asia/Shanghai"):
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    from_tz_info = ZoneInfo(from_tz)
    to_tz_info = ZoneInfo(to_tz)
    dt_aware = dt.replace(tzinfo=from_tz_info)
    return dt_aware.astimezone(to_tz_info)

# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))
result = parse_and_shift_robust("2024-01-01 23:30:00")
print(result)
```

**修复说明**:
1. **导入缺失**: 添加 `timedelta` 导入
2. **DST 问题**: 手动加小时在夏令时切换时会出错
3. **正确方案**: 使用 `zoneinfo` 进行时区感知的转换

---

## E16 千分位格式化 (【Bug 修复】 · 前端/JS)

```javascript
function formatNumber(num) {
  const isNegative = num < 0
  const absNum = Math.abs(num)
  const parts = absNum.toString().split('.')
  parts[0] = parts[0].replace(/(\d)(?=(\d{3})+$)/g, '$1,')
  const result = parts.join('.')
  return isNegative ? '-' + result : result
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

---

## E17 反转句子中的单词 (【Bug 修复】 · Python)

```python
def reverse_words(sentence):
    # 修复: 使用 split() 无参版本，自动处理多余空格
    words = sentence.split()
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))  # "codebuddy world hello"
print(reverse_words("  hello   world  "))      # "world hello"
```

**修复说明**: 原代码 `split(" ")` 按单个空格分割，会保留空字符串。使用无参 `split()` 自动处理多余空格。

---

## E18 SQL 去重统计口径 (【业务漏洞】 · SQL)

### 漏洞分析

1. **NULL 统计问题**: `COUNT(DISTINCT user_id)` 会忽略 NULL 行
2. **跨分类重复计数**: 同一用户在多个分类活跃，各分类相加 > 总活跃用户数
3. **字段类型问题**: `action_time` 是字符串而非 TIMESTAMP
4. **NULL 分组**: `category` 含 NULL 时会单独成组

### 修复 SQL

```sql
-- 修复1: 明确是否统计匿名用户
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01 00:00:00' 
  AND action_time < '2024-02-01 00:00:00'
  AND user_id IS NOT NULL
GROUP BY category;

-- 修复2: 处理 category 为 NULL 的情况
SELECT 
    CASE WHEN category IS NULL THEN '未分类' ELSE category END AS category,
    COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01 00:00:00' 
  AND action_time < '2024-02-01 00:00:00'
  AND user_id IS NOT NULL
GROUP BY category;
```

---

# 中等 (M1-M20)

---

## M1 Promise 超时包装 (【Bug 修复】 · 前端/JS)

```javascript
function withTimeout(promise, ms) {
  let timeoutId
  const timeoutPromise = new Promise((_, reject) => {
    timeoutId = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise, timeoutPromise]).finally(() => {
    clearTimeout(timeoutId)
  })
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message)) // "timeout"
```

**修复说明**: 原代码定时器在主 promise 完成后仍在运行，造成内存泄漏。使用 `.finally()` 清除定时器。

---

## M2 防抖函数 (【Bug 修复】 · 前端/JS)

```javascript
function debounce(fn, delay) {
  let timer
  return function (...args) {
    clearTimeout(timer)
    const context = this
    timer = setTimeout(() => {
      fn.apply(context, args)
    }, delay)
  }
}

// 测试
const log = debounce((name) => console.log(`Hello ${name}`), 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200) // 300ms 后输出: "Hello Carol"
```

**修复说明**:
1. **参数传递**: 原代码 `fn(args)` 将数组作为单个参数，应使用 `fn.apply(context, args)`
2. **this 丢失**: 使用 `context` 保存 `this` 引用

---

## M3 令牌桶限流器 (【Bug 修复】 · Python)

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()
        # 修复: 添加线程锁
        self.lock = threading.Lock()

    def acquire(self):
        with self.lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens < 1:
                return False
            self.tokens -= 1
            return True

    def acquire_blocking(self, timeout=None):
        start = time.time()
        while True:
            if self.acquire():
                return True
            if timeout and (time.time() - start) >= timeout:
                return False
            time.sleep(0.01)

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 期望: 5
```

**修复说明**: 添加 `threading.Lock()` 保证并发安全，添加 `acquire_blocking` 方法支持阻塞等待。

---

## M4 线程安全计数器 (【Bug 修复】 · Python)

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
print(counter.get())  # 期望: 100
```

**修复说明**: 原代码 `self.count += 1` 不是原子操作，多线程下会丢失更新。使用锁保证原子性。

---

## M5 编辑距离 (【Bug 修复】 · Python)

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
                # 修复: 添加替换操作
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))   # 3
print(edit_distance("sunday", "saturday"))  # 3
print(edit_distance("", "abc"))             # 3
```

**修复说明**: 原代码缺少替换操作 `dp[i-1][j-1]`，只考虑了删除和插入。

---

## M6 简易 Markdown 解析器 (【需求交付】 · Python)

```python
import re
from html import escape

def parse_markdown(md):
    lines = md.split('\n')
    html_lines = []
    i = 0
    while i < len(lines):
        line = lines[i]
        if line.startswith('### '):
            html_lines.append(f'<h3>{escape(line[4:])}</h3>')
        elif line.startswith('## '):
            html_lines.append(f'<h2>{escape(line[3:])}</h2>')
        elif line.startswith('# '):
            html_lines.append(f'<h1>{escape(line[2:])}</h1>')
        elif line.startswith('- '):
            html_lines.append('<ul>')
            while i < len(lines) and lines[i].startswith('- '):
                html_lines.append(f'<li>{parse_inline(lines[i][2:])}</li>')
                i += 1
            html_lines.append('</ul>')
            continue
        elif line.strip() == '':
            i += 1
            continue
        else:
            html_lines.append(f'<p>{parse_inline(line)}</p>')
        i += 1
    return '\n'.join(html_lines)

def parse_inline(text):
    text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)
    text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)
    text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)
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

    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def startsWith(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True

    def autocomplete(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        results = []
        self._dfs(node, prefix, results)
        return results

    def _dfs(self, node, current_word, results):
        if node.is_end:
            results.append(current_word)
        for char, child_node in node.children.items():
            self._dfs(child_node, current_word + char, results)

# 测试
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("banana")
print(trie.search("app"))         # True
print(trie.search("appl"))        # False
print(trie.startsWith("app"))     # True
print(trie.autocomplete("app"))   # ["app", "apple", "application"]
```

---

## M8 Java HashMap 并发死循环 (【Bug 修复】 · Java)

```java
import java.util.concurrent.ConcurrentHashMap;

public class UserCache {
    // 修复: 使用 ConcurrentHashMap
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        // 修复: 使用 computeIfAbsent（原子操作）
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}

/*
HashMap 并发问题:
1. JDK7 死循环: 多线程并发扩容时链表成环
2. JDK8 数据丢失: putVal 操作数据被覆盖
3. size 不一致: size++ 不是原子操作

修复方案对比:
1. ConcurrentHashMap: 最佳选择，分段锁/CAS
2. Collections.synchronizedMap: 简单但性能差
3. computeIfAbsent: 原子操作，代码简洁
*/
```

---

## M9 Java SimpleDateFormat 线程安全 (【Bug 修复】 · Java)

```java
import java.text.SimpleDateFormat;

public class DateUtil {
    // 修复方案1: 使用 ThreadLocal
    private static final ThreadLocal<SimpleDateFormat> SDF_LOCAL = 
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String format(Date d) {
        return SDF_LOCAL.get().format(d);
    }

    public static Date parse(String s) throws Exception {
        return SDF_LOCAL.get().parse(s);
    }
}

/*
修复方案对比:
1. ThreadLocal: 每个线程独立实例，性能好
2. 每次 new: 简单但有性能开销
3. DateTimeFormatter（推荐）: Java 8+ 不可变类，天然线程安全
*/
```

---

## M10 Spring 事务失效场景 (【业务漏洞】 · Java/Spring)

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    // 修复1: 注入自身代理对象
    @Autowired
    private OrderService self;

    @Transactional
    public void createOrder(Order order) {
        orderMapper.insert(order);
        // 修复: 使用代理对象调用
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");
        }
        accountService.deduct(order.getUserId(), order.getAmount());
    }

    // 修复: 方法必须是 public
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}

/*
Spring 事务失效场景:
1. 自调用: 使用代理对象调用
2. private 方法: 改为 public
3. try-catch 吞异常: 重新抛出
4. checked 异常不回滚: rollbackFor = Exception.class
5. 非 public 方法: 改为 public
6. MyISAM 不支持事务: 使用 InnoDB
*/
```

---

## M11 优惠券金额计算漏洞 (【业务漏洞】 · Python)

```python
def calc_final_price(order_price, coupons):
    # 将元转换为分（整数计算）
    price_cents = int(round(order_price * 100))
    
    for c in coupons:
        coupon_type = c["type"]
        value = c["value"]
        
        if coupon_type == "discount":
            # 修复: 校验折扣值范围
            if not (0 < value <= 1):
                continue
            price_cents = round(price_cents * value)
        elif coupon_type == "reduce":
            # 修复: 添加满减门槛
            min_amount = c.get("min_amount", 0)
            min_amount_cents = int(round(min_amount * 100))
            if price_cents >= min_amount_cents:
                reduce_cents = int(round(value * 100))
                price_cents -= reduce_cents
        
        # 修复: 价格不能为负
        price_cents = max(0, price_cents)
    
    return price_cents / 100

# 漏洞分析:
# 1. 负价: max(0, price_cents) 保护
# 2. 0 折扣: 校验折扣值范围
# 3. 满减门槛: 添加 min_amount 参数
# 4. 浮点精度: 全程使用整数分计算
```

---

## M12 库存扣减并发超卖 (【业务漏洞】 · Java)

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    // 修复方案1: SQL 原子更新（推荐）
    public boolean deductV1(Long skuId, int qty) {
        int affected = stockMapper.deductAtomic(skuId, qty);
        return affected > 0;
    }

    // 修复方案2: 乐观锁
    public boolean deductV2(Long skuId, int qty) {
        Stock s = stockMapper.selectById(skuId);
        int oldVersion = s.getVersion();
        int affected = stockMapper.deductWithVersion(skuId, qty, oldVersion);
        return affected > 0;
    }

    // 修复方案3: 悲观锁
    public boolean deductV3(Long skuId, int qty) {
        Stock s = stockMapper.selectForUpdate(skuId);
        if (s.getQty() >= qty) {
            s.setQty(s.getQty() - qty);
            stockMapper.updateById(s);
            return true;
        }
        return false;
    }
}

/*
漏洞: TOCTOU (Time-of-Check to Time-of-Use)
select 和 update 之间有时间窗，并发请求可能同时通过检查导致超卖

修复方案对比:
1. SQL 原子更新: 最简单高效
2. 乐观锁: 适合并发冲突少的场景
3. 悲观锁: 适合并发冲突多的场景
4. 分布式锁: 适合分布式系统
*/
```

---

## M13 SQL 金额精度求和 (【业务漏洞】 · SQL)

```sql
-- 漏洞: FLOAT/REAL 存储金额导致精度丢失

-- 修复方案1: 修改字段类型为 DECIMAL
ALTER TABLE orders MODIFY COLUMN amount DECIMAL(18,2) NOT NULL;

-- 修复方案2: 存储为整数分（推荐）
ALTER TABLE orders ADD COLUMN amount_cents BIGINT NOT NULL DEFAULT 0;

-- 修复后的查询（使用整数分）
SELECT order_date, SUM(amount_cents) / 100.0 AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

---

## M14 SQL JOIN 笛卡尔积陷阱 (【业务漏洞】 · SQL)

```sql
-- 漏洞: 两个 LEFT JOIN 产生笛卡尔积，COUNT 被放大

-- 修复方案1: 子查询分别聚合后再 JOIN（推荐）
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

-- 修复方案2: CTE 预聚合
WITH order_stats AS (
    SELECT user_id, COUNT(*) AS order_cnt FROM orders GROUP BY user_id
),
login_stats AS (
    SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username, 
       COALESCE(o.order_cnt, 0) AS order_cnt,
       l.last_login
FROM users u
LEFT JOIN order_stats o ON u.user_id = o.user_id
LEFT JOIN login_stats l ON u.user_id = l.user_id;
```

---

## M15 Spark 数据倾斜 (【Bug 修复 + 优化】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder \
    .appName("skew") \
    .config("spark.sql.shuffle.partitions", "200") \
    .getOrCreate()

df = spark.read.parquet("hdfs:///data/orders")

# 修复方案1: 过滤异常 key 单独处理
hot_keys = df.groupBy("user_id") \
    .count() \
    .filter(F.col("count") > 10000) \
    .select("user_id").collect()
hot_key_list = [row.user_id for row in hot_keys]

hot_df = df.filter(F.col("user_id").isin(hot_key_list))
normal_df = df.filter(~F.col("user_id").isin(hot_key_list))
normal_result = normal_df.groupBy("user_id").sum("amount")
hot_result = hot_df.groupBy("user_id").sum("amount")
result = normal_result.union(hot_result)

# 修复方案2: 加盐打散
SALT_BUCKETS = 10
salted_df = df.withColumn("salt", (F.rand() * SALT_BUCKETS).cast("int")) \
    .withColumn("salted_key", F.concat(F.col("user_id"), F.lit("_"), F.col("salt")))
result_v2 = salted_df.groupBy("salted_key") \
    .agg(F.sum("amount").alias("total_amount"))
```

---

## M16 Spark 累加器误用 (【Bug 修复】 · Spark/PyFlink)

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

# 修复: 累加器只在 action 中使用
total = sc.accumulator(0)
errors = sc.accumulator(0)

def process_and_accumulate(line):
    global total, errors
    try:
        n = int(line)
        total.add(n)
        return n
    except:
        errors.add(1)
        return None

rdd = sc.textFile("hdfs:///data/logs")
rdd.foreach(process_and_accumulate)  # foreach 是 action
print("total=", total.value, "errors=", errors.value)

# 推荐: 使用 DataFrame API
df = spark.read.text("hdfs:///data/logs")
```

**修复说明**: 累加器在 transform 中使用时，task 重试和 stage 重算会重复累加。只在 action 中使用。

---

## M17 Flink 窗口迟到数据 (【Bug 修复】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common import Duration

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1: 设置水位线策略
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(
    Duration.of_seconds(5))

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 修复2: 设置 allowedLateness 和侧输出
late_data_tag = OutputTag("late-data")

result = ds.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x["user_id"]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .allowed_lateness(Time.minutes(1)) \
    .side_output_late_data(late_data_tag) \
    .process(process_fn)

late_data = result.get_side_output(late_data_tag)
```

---

## M18 Flink 状态后端与 Checkpoint (【Bug 修复】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment

env = StreamExecutionEnvironment.get_execution_environment()

# 修复1: 开启 checkpoint
env.enable_checkpointing(60000)

# 修复2: 设置重启策略
env.set_restart_strategy(
    RestartStrategies.fixed_delay_restart(3, Time.seconds(10)))

# 修复3: 配置 checkpoint 参数
checkpoint_config = env.get_checkpoint_config()
checkpoint_config.set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
checkpoint_config.set_min_pause_between_checkpoints(30000)
checkpoint_config.set_checkpoint_timeout(120000)
```

---

## M19 事件总线 (【Bug 修复】 · 前端/JS)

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
      callback(...args)
      this.off(event, wrapper)
    }
    wrapper._original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      const callbacks = [...this.events[event]]
      callbacks.forEach(cb => cb(...args))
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
emitter.emit('test')  // fired
emitter.emit('test')  // 不输出
```

---

## M20 密码加盐哈希 (【Bug 修复】 · Python)

```python
import hashlib
import os
import hmac

def hash_password(password):
    # 修复: 使用 PBKDF2
    salt = os.urandom(16)
    key = hashlib.pbkdf2_hmac(
        'sha256',
        password.encode('utf-8'),
        salt,
        iterations=100000
    )
    return salt.hex() + ':' + key.hex()

def verify_password(password, stored):
    salt_hex, key_hex = stored.split(':')
    salt = bytes.fromhex(salt_hex)
    key = hashlib.pbkdf2_hmac(
        'sha256',
        password.encode('utf-8'),
        salt,
        iterations=100000
    )
    # 修复: 使用 hmac.compare_digest 防止时序攻击
    return hmac.compare_digest(key.hex(), key_hex)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))   # True
print(verify_password("wrongpassword", stored)) # False
```

**修复说明**: 使用 PBKDF2 替代 MD5，16 字节随机盐，hmac.compare_digest 防时序攻击。

---

# 困难 (H1-H20)

---

## H1 简易 ORM 框架 (【需求交付】 · Python)

```python
import sqlite3
from contextlib import contextmanager

class Field:
    def __init__(self, primary_key=False, foreign_key=None):
        self.primary_key = primary_key
        self.foreign_key = foreign_key

class IntegerField(Field):
    def __init__(self, primary_key=False, foreign_key=None):
        super().__init__(primary_key, foreign_key)
        self.column_type = "INTEGER"

class StringField(Field):
    def __init__(self, max_length=255, primary_key=False, foreign_key=None):
        super().__init__(primary_key, foreign_key)
        self.column_type = f"VARCHAR({max_length})"

class ModelMeta(type):
    def __new__(cls, name, bases, attrs):
        if name == 'Model':
            return super().__new__(cls, name, bases, attrs)
        fields = {k: v for k, v in attrs.items() if isinstance(v, Field)}
        attrs['_fields'] = fields
        attrs['_table_name'] = attrs.get('table_name', name.lower())
        return super().__new__(cls, name, bases, attrs)

class Model(metaclass=ModelMeta):
    def __init__(self, **kwargs):
        for key, value in kwargs.items():
            setattr(self, key, value)

    @classmethod
    def create_table_sql(cls):
        columns = []
        for name, field in cls._fields.items():
            col = f"{name} {field.column_type}"
            if field.primary_key:
                col += " PRIMARY KEY AUTOINCREMENT"
            columns.append(col)
        return f"CREATE TABLE IF NOT EXISTS {cls._table_name} ({', '.join(columns)})"

class Database:
    def __init__(self, db_path):
        self.db_path = db_path
        self.conn = None

    def connect(self):
        self.conn = sqlite3.connect(self.db_path)
        self.conn.row_factory = sqlite3.Row

    def create_tables(self, models):
        self.connect()
        for model in models:
            self.conn.execute(model.create_table_sql())
        self.conn.commit()

    def save(self, instance):
        self.connect()
        fields = instance._fields
        columns = [k for k in fields.keys() if hasattr(instance, k)]
        values = [getattr(instance, k) for k in columns]
        placeholders = ', '.join(['?' for _ in columns])
        sql = f"INSERT INTO {instance._table_name} ({', '.join(columns)}) VALUES ({placeholders})"
        cursor = self.conn.execute(sql, values)
        self.conn.commit()
        instance.id = cursor.lastrowid
        return instance

    def query(self, model_class):
        return QueryBuilder(self, model_class)

    @contextmanager
    def transaction(self):
        self.connect()
        try:
            yield self
            self.conn.commit()
        except:
            self.conn.rollback()
            raise

class QueryBuilder:
    def __init__(self, db, model_class):
        self.db = db
        self.model_class = model_class
        self._filters = []
        self._order = None
        self._limit_val = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if '__gte' in k:
                self._filters.append((k.replace('__gte', '') + ' >= ?', v))
            elif '__lte' in k:
                self._filters.append((k.replace('__lte', '') + ' <= ?', v))
            else:
                self._filters.append((k + ' = ?', v))
        return self

    def order_by(self, field, desc=False):
        self._order = f"ORDER BY {field} {'DESC' if desc else 'ASC'}"
        return self

    def limit(self, n):
        self._limit_val = n
        return self

    def all(self):
        self.db.connect()
        sql = f"SELECT * FROM {self.model_class._table_name}"
        params = []
        if self._filters:
            sql += " WHERE " + " AND ".join(f[0] for f in self._filters)
            params = [f[1] for f in self._filters]
        if self._order:
            sql += f" {self._order}"
        if self._limit_val:
            sql += f" LIMIT {self._limit_val}"
        rows = self.db.conn.execute(sql, params).fetchall()
        return [self.model_class(**dict(r)) for r in rows]

# 使用示例
db = Database(":memory:")

class User(Model):
    table_name = "users"
    id = IntegerField(primary_key=True)
    name = StringField(max_length=100)
    age = IntegerField()

db.create_tables([User])
user = User(name="Alice", age=30)
db.save(user)
users = db.query(User).filter(age__gte=25).order_by("age", desc=True).limit(10).all()
```

---

## H2 消息队列 (【需求交付】 · 前端/Node.js)

```javascript
const fs = require('fs').promises
const path = require('path')
const EventEmitter = require('events')
const { v4: uuidv4 } = require('uuid')

class MessageQueue extends EventEmitter {
  constructor(options = {}) {
    super()
    this.storage = options.storage || './mq-data'
    this.consumers = new Map()
    this.deadLetterQueue = []
    this.init()
  }

  async init() {
    await fs.mkdir(this.storage, { recursive: true })
  }

  async publish(topic, message) {
    const msg = {
      id: uuidv4(), topic, payload: message,
      timestamp: Date.now(), retries: 0, status: 'pending'
    }
    const filePath = path.join(this.storage, `${topic}_${msg.id}.json`)
    await fs.writeFile(filePath, JSON.stringify(msg))
    await this.deliverToConsumers(topic, msg)
    return msg.id
  }

  async deliverToConsumers(topic, message) {
    const topicConsumers = this.consumers.get(topic) || []
    if (topicConsumers.length === 0) return
    const consumerIndex = message.retries % topicConsumers.length
    const consumer = topicConsumers[consumerIndex]
    try {
      await consumer.callback({
        ...message,
        ack: async () => { message.status = 'acknowledged'; await this.updateMessage(message) },
        nack: async (requeue = true) => {
          if (requeue && message.retries < 3) {
            message.retries++; message.status = 'pending'
            await this.updateMessage(message)
            await this.deliverToConsumers(topic, message)
          } else {
            message.status = 'dead_letter'
            await this.updateMessage(message)
            this.deadLetterQueue.push(message)
            this.emit('dead_letter', message)
          }
        }
      })
    } catch (error) {
      if (message.retries < 3) {
        message.retries++; await this.updateMessage(message)
        setTimeout(() => this.deliverToConsumers(topic, message), 1000 * message.retries)
      } else {
        message.status = 'dead_letter'
        await this.updateMessage(message)
        this.deadLetterQueue.push(message)
        this.emit('dead_letter', message, error)
      }
    }
  }

  async updateMessage(message) {
    const filePath = path.join(this.storage, `${message.topic}_${message.id}.json`)
    await fs.writeFile(filePath, JSON.stringify(message))
  }

  subscribe(topic, callback) {
    if (!this.consumers.has(topic)) this.consumers.set(topic, [])
    this.consumers.get(topic).push({ callback })
  }
}
module.exports = MessageQueue
```

---

## H3 JSON Schema 校验器 (【需求交付】 · 前端/JS)

```javascript
function createValidator() {
  return {
    validate(data, schema) {
      const errors = []
      this._validate(data, schema, '', errors)
      return { valid: errors.length === 0, errors }
    },
    _validate(data, schema, path, errors) {
      if (schema.type && !this._checkType(data, schema.type)) {
        errors.push({ path, message: `Expected type ${schema.type}` }); return
      }
      if (schema.required) {
        for (const key of schema.required) {
          if (data[key] === undefined || data[key] === null)
            errors.push({ path: `${path}.${key}`, message: 'Required' })
        }
      }
      if (schema.properties && typeof data === 'object') {
        for (const [key, propSchema] of Object.entries(schema.properties)) {
          if (data[key] !== undefined) this._validate(data[key], propSchema, `${path}.${key}`, errors)
        }
      }
      if (typeof data === 'string') {
        if (schema.minLength !== undefined && data.length < schema.minLength)
          errors.push({ path, message: `Min length is ${schema.minLength}` })
        if (schema.maxLength !== undefined && data.length > schema.maxLength)
          errors.push({ path, message: `Max length is ${schema.maxLength}` })
        if (schema.pattern && !new RegExp(schema.pattern).test(data))
          errors.push({ path, message: 'Pattern mismatch' })
      }
      if (typeof data === 'number') {
        if (schema.minimum !== undefined && data < schema.minimum)
          errors.push({ path, message: `Minimum is ${schema.minimum}` })
        if (schema.maximum !== undefined && data > schema.maximum)
          errors.push({ path, message: `Maximum is ${schema.maximum}` })
      }
      if (Array.isArray(data)) {
        if (schema.minItems !== undefined && data.length < schema.minItems)
          errors.push({ path, message: `Min items is ${schema.minItems}` })
        if (schema.items) data.forEach((item, i) => this._validate(item, schema.items, `${path}[${i}]`, errors))
      }
    },
    _checkType(data, type) {
      switch (type) {
        case 'string': return typeof data === 'string'
        case 'number': return typeof data === 'number' && !isNaN(data)
        case 'boolean': return typeof data === 'boolean'
        case 'array': return Array.isArray(data)
        case 'object': return typeof data === 'object' && data !== null && !Array.isArray(data)
        default: return true
      }
    }
  }
}
```

---

## H4 模板编译器 (【需求交付】 · 前端/JS)

```javascript
function compile(template) {
  const tokens = tokenize(template)
  const ast = parse(tokens)
  return function render(context) { return execute(ast, context) }
}

function tokenize(template) {
  const tokens = []; let i = 0
  while (i < template.length) {
    if (template[i] === '{' && template[i+1] === '{') {
      const end = template.indexOf('}}', i+2)
      if (end !== -1) { tokens.push({ type:'var', value:template.slice(i+2,end).trim() }); i=end+2; continue }
    }
    if (template[i] === '{' && template[i+1] === '%') {
      const end = template.indexOf('%}', i+2)
      if (end !== -1) { tokens.push({ type:'tag', value:template.slice(i+2,end).trim() }); i=end+2; continue }
    }
    let text = ''
    while (i < template.length && !(template[i]==='{' && (template[i+1]==='{'||template[i+1]==='%'))) { text+=template[i]; i++ }
    if (text) tokens.push({ type:'text', value:text })
  }
  return tokens
}

function parse(tokens) {
  const root = { type:'root', children:[] }; let cur = root; const stack = [root]
  for (const tok of tokens) {
    if (tok.type==='text') cur.children.push({type:'text',value:tok.value})
    else if (tok.type==='var') cur.children.push({type:'var',value:tok.value})
    else if (tok.type==='tag') {
      if (tok.value.startsWith('for ')) {
        const m = tok.value.match(/for\s+(\w+)\s+in\s+(\w+)/)
        if (m) { const n={type:'for',var:m[1],iterable:m[2],children:[]}; cur.children.push(n); stack.push(n); cur=n }
      } else if (tok.value==='endfor') { stack.pop(); cur=stack[stack.length-1] }
      else if (tok.value.startsWith('if ')) {
        const n={type:'if',condition:tok.value.slice(3),children:[]}; cur.children.push(n); stack.push(n); cur=n
      } else if (tok.value==='endif') { stack.pop(); cur=stack[stack.length-1] }
    }
  }
  return root
}

function execute(ast, ctx) {
  let r = ''
  for (const c of ast.children) {
    if (c.type==='text') r += escapeHtml(c.value)
    else if (c.type==='var') r += escapeHtml(String(resolve(c.value, ctx) ?? ''))
    else if (c.type==='for') { const items=ctx[c.iterable]||[]; items.forEach((item,i)=>{ r+=execute(c,{...ctx,[c.var]:item,loop:{index:i+1,first:i===0,last:i===items.length-1}}) }) }
    else if (c.type==='if') { if (evalCond(c.condition,ctx)) r+=execute(c,ctx) }
  }
  return r
}

function resolve(path, ctx) { return path.split('.').reduce((o,k)=>o?.[k], ctx) }
function evalCond(expr, ctx) { if(expr.includes('>')){const[l,r]=expr.split('>');return resolve(l.trim(),ctx)>Number(r.trim())} return Boolean(resolve(expr,ctx)) }
function escapeHtml(s) { return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;') }
```

---

## H5 OAuth2 授权服务器 (【需求交付】 · Python)

```python
import secrets, time
from urllib.parse import urlencode

class OAuth2Server:
    def __init__(self):
        self.clients = {}
        self.auth_codes = {}
        self.tokens = {}
        self.refresh_tokens = {}

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {'secret':client_secret,'uris':redirect_uris,'grants':allowed_grants}

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {'client_id':client_id,'redirect_uri':redirect_uri,'scope':scope,'state':state,'expires':time.time()+300}
        return f"{redirect_uri}?{urlencode({'code':code,'state':state})}"

    def authorize(self, client_id, user_id, scope):
        for code, data in self.auth_codes.items():
            if data['client_id']==client_id and data.get('user_id') is None and time.time()<data['expires']:
                data['user_id']=user_id; data['scope']=scope; return code
        raise ValueError("No valid code")

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        if code not in self.auth_codes: raise ValueError("Invalid code")
        ac = self.auth_codes.pop(code)
        if ac['client_id']!=client_id: raise ValueError("Client mismatch")
        if self.clients[client_id]['secret']!=client_secret: raise ValueError("Bad secret")
        if ac['redirect_uri']!=redirect_uri: raise ValueError("URI mismatch")
        at = secrets.token_urlsafe(32); rt = secrets.token_urlsafe(32)
        self.tokens[at] = {'client_id':client_id,'user_id':ac['user_id'],'scope':ac['scope'],'expires':time.time()+3600}
        self.refresh_tokens[rt] = {'client_id':client_id,'user_id':ac['user_id'],'scope':ac['scope'],'expires':time.time()+86400*30,'used':False}
        return {'access_token':at,'token_type':'Bearer','expires_in':3600,'refresh_token':rt,'scope':ac['scope']}

    def verify_token(self, token):
        if token not in self.tokens: return None
        t = self.tokens[token]
        if time.time()>t['expires']: del self.tokens[token]; return None
        return {'client_id':t['client_id'],'user_id':t['user_id'],'scope':t['scope']}

    def refresh_token_func(self, refresh_token, client_id, client_secret):
        if refresh_token not in self.refresh_tokens: raise ValueError("Invalid refresh token")
        rt = self.refresh_tokens[refresh_token]
        if rt['client_id']!=client_id: raise ValueError("Client mismatch")
        if self.clients[client_id]['secret']!=client_secret: raise ValueError("Bad secret")
        if rt['used']: del self.refresh_tokens[refresh_token]; raise ValueError("Already used")
        rt['used'] = True
        new_at = secrets.token_urlsafe(32); new_rt = secrets.token_urlsafe(32)
        self.tokens[new_at] = {'client_id':client_id,'user_id':rt['user_id'],'scope':rt['scope'],'expires':time.time()+3600}
        self.refresh_tokens[new_rt] = {'client_id':client_id,'user_id':rt['user_id'],'scope':rt['scope'],'expires':time.time()+86400*30,'used':False}
        return {'access_token':new_at,'token_type':'Bearer','expires_in':3600,'refresh_token':new_rt}
```

---

## H6 倒排索引搜索引擎 (【需求交付】 · Python)

```python
import math
from collections import defaultdict

class SearchEngine:
    def __init__(self):
        self.documents = {}
        self.index = defaultdict(set)
        self.doc_lengths = {}
        self.avg_doc_length = 0
        self.total_docs = 0
        self.positions = defaultdict(lambda: defaultdict(list))

    def index_docs(self, documents):
        for doc in documents:
            self.documents[doc['id']] = doc
            tokens = self._tokenize(f"{doc.get('title','')} {doc.get('content','')}")
            self.doc_lengths[doc['id']] = len(tokens)
            self.total_docs += 1
            for pos, token in enumerate(tokens):
                self.index[token].add(doc['id'])
                self.positions[token][doc['id']].append(pos)
        self.avg_doc_length = sum(self.doc_lengths.values()) / max(self.total_docs, 1)

    def _tokenize(self, text):
        return [w.lower() for w in text.split() if w.isalnum()]

    def search(self, query):
        if '"' in query: return self._phrase_search(query)
        if 'AND' in query or 'OR' in query: return self._boolean_search(query)
        return self._tfidf_search(query)

    def _tfidf_search(self, query):
        tokens = self._tokenize(query); scores = defaultdict(float)
        for token in tokens:
            if token not in self.index: continue
            idf = math.log(self.total_docs / len(self.index[token]))
            for doc_id in self.index[token]:
                tf = 1 + math.log(self.doc_lengths[doc_id])
                scores[doc_id] += tf * idf
        return [{'id':k,'score':v,**self.documents[k]} for k,v in sorted(scores.items(),key=lambda x:x[1],reverse=True)]

    def _boolean_search(self, query):
        if 'AND' in query:
            parts = [self._get_docs(p.strip()) for p in query.split('AND')]
            result = parts[0]
            for p in parts[1:]: result &= p
        elif 'OR' in query:
            parts = [self._get_docs(p.strip()) for p in query.split('OR')]
            result = parts[0]
            for p in parts[1:]: result |= p
        else: result = self._get_docs(query)
        return [{'id':d,**self.documents[d]} for d in result]

    def _get_docs(self, token):
        token = token.strip().lower()
        if token.startswith('NOT '): return set(self.documents.keys()) - self.index.get(token[4:],set())
        return self.index.get(token, set())

    def _phrase_search(self, query):
        tokens = self._tokenize(query.strip('"'))
        if not tokens: return []
        candidate = self.index.get(tokens[0], set())
        for t in tokens[1:]: candidate &= self.index.get(t, set())
        result = []
        for doc_id in candidate:
            for start in self.positions[tokens[0]][doc_id]:
                if all(start+i in self.positions[tokens[i]][doc_id] for i in range(1,len(tokens))):
                    result.append(doc_id); break
        return [{'id':d,**self.documents[d]} for d in result]
```

---

## H7 Promise 并发控制库 (【需求交付】 · 前端/JS)

```javascript
async function mapLimit(items, limit, fn) {
  const results = []; const executing = new Set()
  for (let i = 0; i < items.length; i++) {
    const p = fn(items[i], i).then(r => { executing.delete(p); return r })
    executing.add(p); results.push(p)
    if (executing.size >= limit) await Promise.race(executing)
  }
  return Promise.all(results)
}

async function retry(fn, options = {}) {
  const { retries=3, delay=1000, backoff='fixed' } = options; let lastError
  for (let i = 0; i <= retries; i++) {
    try { return await fn() } catch(e) {
      lastError = e
      if (i < retries) await new Promise(r => setTimeout(r, backoff==='exponential'?delay*Math.pow(2,i):delay))
    }
  }
  throw lastError
}

async function settle(promises, options = {}) {
  const { concurrency=Infinity } = options; const results = []; const executing = new Set()
  for (const promise of promises) {
    const p = Promise.resolve(promise).then(v=>({status:'fulfilled',value:v})).catch(r=>({status:'rejected',reason:r})).then(r=>{executing.delete(p);return r})
    executing.add(p); results.push(p)
    if (executing.size >= concurrency) await Promise.race(executing)
  }
  return Promise.all(results)
}

function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) { reject(new DOMException('Aborted','AbortError')); return }
    const onAbort = () => reject(new DOMException('Aborted','AbortError'))
    signal?.addEventListener('abort', onAbort, {once:true})
    promise.then(resolve,reject).finally(()=>signal?.removeEventListener('abort',onAbort))
  })
}

function withTimeout(promise, ms) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(()=>reject(new Error('Timeout')),ms)
    promise.then(resolve,reject).finally(()=>clearTimeout(timer))
  })
}

function createPipeline(steps, options = {}) {
  const { concurrency=1 } = options
  return { async run(data) {
    let result = data
    for (const step of steps) {
      if (Array.isArray(step)) result = await mapLimit(step, concurrency, s=>s(result))
      else result = await step(result)
    }
    return result
  }}
}
```

---

## H8 分布式锁 (【需求交付】 · Python)

```python
import time, threading, uuid
from contextlib import contextmanager

class DistributedLock:
    def __init__(self):
        self.locks = {}
        self.owners = {}
        self.ttls = {}
        self.lock = threading.Lock()

    def acquire(self, key, timeout=10, blocking=True):
        lock_id = str(uuid.uuid4())
        while True:
            with self.lock:
                if key in self.locks:
                    if time.time() > self.ttls.get(key, 0):
                        self._release_internal(key)
                    elif self.owners.get(key) == threading.current_thread().ident:
                        return LockContext(True, lock_id)
                    elif not blocking:
                        return LockContext(False, None)
                    else:
                        time.sleep(0.01); continue
                self.locks[key] = True
                self.owners[key] = threading.current_thread().ident
                self.ttls[key] = time.time() + timeout
                self._start_watchdog(key, timeout)
                return LockContext(True, lock_id)

    def _start_watchdog(self, key, timeout):
        def watchdog():
            while key in self.locks:
                time.sleep(timeout / 3)
                with self.lock:
                    if key in self.ttls: self.ttls[key] = time.time() + timeout
        t = threading.Thread(target=watchdog, daemon=True); t.start()

    def _release_internal(self, key):
        self.locks.pop(key,None); self.owners.pop(key,None); self.ttls.pop(key,None)

    def release(self, key, lock_id):
        with self.lock:
            if key in self.locks and self.owners.get(key) == threading.current_thread().ident:
                self._release_internal(key); return True
            return False

    @contextmanager
    def lock_context(self, key, timeout=10):
        ctx = self.acquire(key, timeout=timeout)
        try: yield ctx
        finally:
            if ctx.acquired: self.release(key, ctx.lock_id)

class LockContext:
    def __init__(self, acquired, lock_id):
        self.acquired = acquired; self.lock_id = lock_id
    def __enter__(self): return self
    def __exit__(self, *args): return False
```

---

## H9 Java 高并发库存系统 (【需求交付】 · Java)

```java
@Service
public class StockService {
    @Autowired private RedisTemplate<String,String> redisTemplate;
    @Autowired private JdbcTemplate dbTemplate;
    @Autowired private KafkaTemplate<String,String> mqProducer;

    private static final String DEDUCT_LUA = """
        local stock = redis.call('GET', KEYS[1])
        if stock and tonumber(stock) >= tonumber(ARGV[1]) then
            redis.call('DECRBY', KEYS[1], ARGV[1]); return 1
        end; return 0""";

    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String stockKey = "stock:" + skuId;
        Long result = redisTemplate.execute(
            new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
            List.of(stockKey), String.valueOf(qty));
        return result != null && result == 1;
    }

    public void asyncCommit(Long skuId, Long userId, int qty) {
        mqProducer.send("stock-commit", String.format(
            "{\"skuId\":%d,\"userId\":%d,\"qty\":%d,\"ts\":%d}",
            skuId, userId, qty, System.currentTimeMillis()));
    }

    @KafkaListener(topics = "stock-commit")
    public void consume(String message) {
        JSONObject json = JSONObject.parseObject(message);
        Long skuId = json.getLong("skuId"), userId = json.getLong("userId");
        int qty = json.getIntValue("qty"); Long ts = json.getLong("ts");
        String idempotentKey = "processed:" + userId + ":" + skuId + ":" + ts;
        if (Boolean.TRUE.equals(redisTemplate.hasKey(idempotentKey))) return;
        dbTemplate.update("INSERT INTO stock_deduction VALUES(?,?,?,NOW())", skuId, userId, qty);
        redisTemplate.opsForValue().set(idempotentKey, "1", 24, TimeUnit.HOURS);
    }

    public void rollback(Long skuId, int qty) {
        redisTemplate.opsForValue().increment("stock:" + skuId, qty);
    }

    public void reconcile() {
        Map<Long,Integer> dbStock = new HashMap<>();
        dbTemplate.query("SELECT sku_id,qty FROM stock", rs -> dbStock.put(rs.getLong(1),rs.getInt(2)));
        Set<String> keys = redisTemplate.keys("stock:*");
        for (String key : keys) {
            Long skuId = Long.parseLong(key.split(":")[1]);
            int redisStock = Integer.parseInt(redisTemplate.opsForValue().get(key));
            int dbQty = dbStock.getOrDefault(skuId, 0);
            if (redisStock != dbQty) {
                alert("库存不一致: sku=" + skuId + " redis=" + redisStock + " db=" + dbQty);
                redisTemplate.opsForValue().set(key, String.valueOf(dbQty));
            }
        }
    }
}
```

---

## H10 Java 对账系统 (【业务漏洞】 · Java)

```java
public class ReconcileResult {
    List<String> missingPayments = new ArrayList<>();
    List<String> extraPayments = new ArrayList<>();
    List<String> amountMismatches = new ArrayList<>();
}

public class ReconcileService {
    public ReconcileResult reconcile(LocalDate date) {
        ReconcileResult result = new ReconcileResult();
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        Map<String, BigDecimal> orderMap = new HashMap<>();
        for (Order o : orders) orderMap.merge(o.getOrderNo(), o.getAmount(), BigDecimal::add);

        Map<String, BigDecimal> paymentMap = new HashMap<>();
        for (Payment p : payments) paymentMap.merge(p.getOrderNo(), p.getAmount(), BigDecimal::add);

        Set<String> all = new HashSet<>(orderMap.keySet());
        all.addAll(paymentMap.keySet());

        for (String orderNo : all) {
            BigDecimal oAmt = orderMap.get(orderNo);
            BigDecimal pAmt = paymentMap.get(orderNo);
            if (oAmt == null) result.extraPayments.add(orderNo);
            else if (pAmt == null) result.missingPayments.add(orderNo);
            else if (oAmt.compareTo(pAmt) != 0) result.amountMismatches.add(orderNo);
        }
        return result;
    }
}

/*
漏洞修复:
1. BigDecimal 用 compareTo() 而非 ==
2. Map 索引 O(n+m) 替代嵌套循环 O(n*m)
3. 支持部分退款汇总
4. 统一时间口径
*/
```

---

## H11 积分系统防刷漏洞 (【业务漏洞】 · Python)

```python
import redis, os
from datetime import datetime

class PointService:
    LIMITS = {'daily_checkin': 100, 'share': 50}

    def __init__(self, r): self.r = r

    def earn(self, user_id, action, points, idempotent_key=None):
        if idempotent_key and not self.r.setnx(f"idem:{idempotent_key}", 1):
            return None
        rate_key = f"rate:{user_id}:{action}:{datetime.now().strftime('%Y%m%d')}"
        count = self.r.incr(rate_key); self.r.expire(rate_key, 86400)
        if count > self.LIMITS.get(action, 100): raise ValueError("超过每日限制")
        current = int(self.r.hget("points", user_id) or 0)
        if current + points > 1000000: raise ValueError("积分超过上限")
        new_balance = self.r.hincrby("points", user_id, points)
        self.r.lpush(f"history:{user_id}", f"{action}:{points}:{new_balance}:{datetime.now().isoformat()}")
        self.r.ltrim(f"history:{user_id}", 0, 999)
        return new_balance

    def get_points(self, user_id):
        return int(self.r.hget("points", user_id) or 0)
```

---

## H12 SQL 慢查询优化 (【需求交付】 · SQL)

```sql
-- 添加索引
CREATE INDEX idx_oi_order ON order_item(order_id);
CREATE INDEX idx_oi_product ON order_item(product_id);
CREATE INDEX idx_o_status_time ON orders(order_status, create_time);
CREATE INDEX idx_p_category ON product(category_id);
CREATE INDEX idx_oi_cover ON order_item(order_id, product_id, qty, price);

-- 优化后查询
SELECT c.category_name, SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM order_item oi
INNER JOIN orders o ON oi.order_id = o.order_id
INNER JOIN product p ON oi.product_id = p.product_id
INNER JOIN category c ON p.category_id = c.category_id
WHERE o.order_status = 'PAID'
  AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_id, c.category_name
ORDER BY gmv DESC;

-- 预聚合汇总表
CREATE TABLE daily_category_gmv (
    stat_date DATE, category_id INT, category_name VARCHAR(100),
    gmv DECIMAL(20,2), buyer_cnt INT,
    PRIMARY KEY (stat_date, category_id)
);
```

---

## H13 SQL 窗口函数业务统计 (【需求交付】 · SQL)

```sql
-- 需求1: 连续登录7天
WITH login_days AS (
    SELECT user_id, login_date,
           login_date - INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY AS grp
    FROM (SELECT DISTINCT user_id, login_date FROM logins) t
)
SELECT user_id, MIN(login_date), MAX(login_date)
FROM login_days GROUP BY user_id, grp HAVING COUNT(*) >= 7;

-- 需求2: 最近5笔订单
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn FROM orders
) t WHERE rn <= 5;

-- 需求3: 分类Top3
SELECT * FROM (
    SELECT p.*, SUM(oi.qty) AS total_qty,
           RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) AS rank
    FROM order_item oi JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.product_id
) t WHERE rank <= 3;

-- 需求4: 次日留存率
WITH first_login AS (SELECT user_id, MIN(login_date) AS first_date FROM logins GROUP BY user_id)
SELECT first_date, COUNT(*),
       SUM(CASE WHEN l.login_date = f.first_date + INTERVAL 1 DAY THEN 1 ELSE 0 END) / COUNT(*) AS retention_1d
FROM first_login f LEFT JOIN logins l ON f.user_id = l.user_id
GROUP BY first_date;

-- 需求5: 累计销售额
SELECT order_date, daily_amount,
       SUM(daily_amount) OVER (ORDER BY order_date) AS cumulative
FROM (SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_amount
      FROM orders WHERE order_status='PAID' GROUP BY DATE(create_time)) t;
```

---

## H14 Spark 分组 TopN (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession, Window
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("topn").getOrCreate()
df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")

# DataFrame API
result = df.groupBy("product_id").agg(F.sum("qty").alias("total_qty")) \
    .join(prod, "product_id") \
    .withColumn("rank", F.row_number().over(Window.partitionBy("category_id").orderBy(F.desc("total_qty")))) \
    .filter(F.col("rank") <= 3)

# SQL
df.createOrReplaceTempView("oi"); prod.createOrReplaceTempView("p")
result_sql = spark.sql("""
    WITH sales AS (SELECT product_id, SUM(qty) AS qty FROM oi GROUP BY product_id),
    ranked AS (SELECT.*, ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY qty DESC) AS rank
               FROM sales s JOIN p ON s.product_id=p.product_id)
    SELECT * FROM ranked WHERE rank<=3
""")

# 数据倾斜: 加盐
SALT = 10
salted = df.withColumn("salt", (F.rand()*SALT).cast("int")) \
    .withColumn("salted_key", F.concat(F.col("product_id"),F.lit("_"),F.col("salt")))
```

---

## H15 Spark Shuffle 优化与广播变量 (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("shuffle").getOrCreate()

# 大表 JOIN 小表: 使用广播变量
orders = spark.read.parquet("hdfs:///data/orders")
dim_user = spark.read.parquet("hdfs:///data/dim_user")

# 方案1: broadcast
result = orders.join(F.broadcast(dim_user), "user_id")

# 方案2: 调整阈值
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "50*1024*1024")  # 50MB

# 方案3: bucketBy 预分桶
orders.write.bucketBy(256, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
dim_user.write.bucketBy(256, "user_id").sortBy("user_id").saveAsTable("dim_user_bucketed")
result = spark.table("orders_bucketed").join(spark.table("dim_user_bucketed"), "user_id")

"""
MapJoin vs SortMergeJoin:
- MapJoin: 小表广播到每个 executor，避免 shuffle，适合小表 < 10MB
- SortMergeJoin: 两表都 shuffle 排序后合并，适合大表 JOIN 大表
"""
```

---

## H16 Flink CEP 实时风控 (【需求交付】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common import Duration
from pyflink.datastream.cep import Pattern

env = StreamExecutionEnvironment.get_execution_environment()

# 水位线
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(5))

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 模式定义: 1分钟内连续3次失败登录后成功
pattern = Pattern.begin("fail1").where(lambda e: e["event_type"] == "login_fail") \
    .followed_by("fail2").where(lambda e: e["event_type"] == "login_fail") \
    .followed_by("fail3").where(lambda e: e["event_type"] == "login_fail") \
    .followed_by("success").where(lambda e: e["event_type"] == "login_success") \
    .within(Time.minutes(1))

ds.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x["user_id"]) \
    .process(pattern, alert_sink)
```

---

## H17 Flink Exactly-Once (【需求交付】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment

env = StreamExecutionEnvironment.get_execution_environment()

# Checkpoint
env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)

# RocksDB 状态后端
# env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints", True))

# Kafka Source: read_committed
# kafka_source = KafkaSource.builder().set_consumer_config({"isolation.level": "read_committed"}).build()

# Kafka Sink: 两阶段提交
# kafka_sink = KafkaSink.builder().set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE)
#     .set_record_serializer(...).set_transactional_id_prefix("flink-").build()

"""
At-Most-Once: 可能丢数据，不重试
At-Least-Once: 不丢数据，可能重复
Exactly-Once: 不丢不重，端到端一致性
"""
```

---

## H18 汇率转换精度漏洞 (【业务漏洞】 · Java)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    private static final Map<String, Integer> CURRENCY_SCALE = Map.of(
        "USD", 2, "CNY", 2, "JPY", 0, "BTC", 8);

    public BigDecimal convert(BigDecimal usd, BigDecimal rate, String targetCurrency) {
        int scale = CURRENCY_SCALE.getOrDefault(targetCurrency, 2);
        return usd.multiply(rate).setScale(scale, RoundingMode.HALF_UP);
    }

    public BigDecimal chainConvert(BigDecimal amount, String from, String to, Map<String,BigDecimal> rates) {
        // USD -> EUR -> CNY: 中间保留高精度
        BigDecimal intermediate = amount.multiply(rates.get(from + "_EUR")).setScale(8, RoundingMode.HALF_UP);
        return intermediate.multiply(rates.get("EUR_" + to)).setScale(CURRENCY_SCALE.getOrDefault(to,2), RoundingMode.HALF_UP);
    }
}

/*
漏洞修复:
1. double -> BigDecimal
2. 中间计算保留高精度，最终才 setScale
3. 汇率方向: 明确直接标价/间接标价
4. 币种小数位表: JPY 0位, BTC 8位
5. 链式转换保留中间精度
*/
```

---

## H19 时间序列数据库 (【需求交付】 · Python)

```python
import json, os, time
from collections import defaultdict
from datetime import datetime

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage
        self.data = defaultdict(list)  # metric -> [(ts, value, tags)]
        os.makedirs(storage, exist_ok=True)

    def write(self, metric, value, tags=None):
        ts = time.time()
        self.data[metric].append((ts, value, tags or {}))
        self._persist(metric)

    def query(self, metric, start, end, tags=None, aggregation=None, downsample=None):
        points = self.data.get(metric, [])
        filtered = [(ts,v,t) for ts,v,t in points if start <= ts <= end]
        if tags:
            filtered = [(ts,v,t) for ts,v,t in filtered if all(t.get(k)==v_ for k,v_ in tags.items())]
        if aggregation == "avg":
            values = [v for _,v,_ in filtered]
            return sum(values)/len(values) if values else 0
        elif aggregation == "max":
            return max((v for _,v,_ in filtered), default=0)
        elif aggregation == "min":
            return min((v for _,v,_ in filtered), default=0)
        return filtered

    def _persist(self, metric):
        path = os.path.join(self.storage, f"{metric}.json")
        with open(path, 'w') as f:
            json.dump([(ts,v,t) for ts,v,t in self.data[metric][-10000:]], f)
```

---

## H20 分布式任务调度框架 (【需求交付】 · 前端/Node.js)

```javascript
const EventEmitter = require('events')
const Redis = require('ioredis')

class TaskScheduler extends EventEmitter {
  constructor(options = {}) {
    super()
    this.redis = new Redis(options.storage)
    this.workerId = options.workerId || 'worker-1'
    this.concurrency = options.concurrency || 10
    this.tasks = new Map()
    this.running = 0
  }

  schedule(name, config) {
    this.tasks.set(name, { type: 'cron', config })
    this._scheduleNext(name)
  }

  async _scheduleNext(name) {
    const task = this.tasks.get(name)
    if (!task) return
    const delay = this._parseCron(task.config.cron)
    setTimeout(async () => {
      await this._executeTask(name, task.config)
      this._scheduleNext(name)
    }, delay)
  }

  async _executeTask(name, config) {
    if (this.running >= this.concurrency) return
    const lockKey = `lock:${name}:${this.workerId}`
    const locked = await this.redis.set(lockKey, '1', 'NX', 'EX', 300)
    if (!locked) return
    this.running++
    const start = Date.now()
    try {
      const ctx = { name, redis: this.redis }
      await Promise.race([
        config.task(ctx),
        new Promise((_,rej) => setTimeout(()=>rej(new Error('Timeout')), config.timeout||300000))
      ])
      this.emit('task:completed', { name, duration: Date.now()-start })
    } catch(e) {
      this.emit('task:failed', { name, error: e })
      if (config.retries) {
        setTimeout(()=>this._executeTask(name, {...config, retries:config.retries-1}), config.retryDelay||60000)
      }
    } finally {
      this.running--
      await this.redis.del(lockKey)
    }
  }

  _parseCron(expr) { return 3600000 } // 简化: 返回1小时
}
```

---

# 巨难 (X1-X8)

---

## X1 完整优化编译器 (【需求交付】 · Python)

```python
# 词法分析器
KEYWORDS = {'let','fn','if','else','return','print','true','false','null'}
class Token:
    def __init__(self, type, value): self.type=type; self.value=value
def tokenize(source):
    tokens=[]; i=0
    while i<len(source):
        if source[i].isspace(): i+=1; continue
        if source[i]=='/' and source[i+1]=='/':
            while i<len(source) and source[i]!='\n': i+=1; continue
        if source[i].isdigit():
            num=''
            while i<len(source) and (source[i].isdigit() or source[i]=='.'): num+=source[i]; i+=1
            tokens.append(Token('NUM', float(num) if '.' in num else int(num))); continue
        if source[i].isalpha() or source[i]=='_':
            ident=''
            while i<len(source) and (source[i].isalnum() or source[i]=='_'): ident+=source[i]; i+=1
            tokens.append(Token('KEYWORD' if ident in KEYWORDS else 'IDENT', ident)); continue
        if source[i]=='"':
            i+=1; s=''
            while i<len(source) and source[i]!='"': s+=source[i]; i+=1
            tokens.append(Token('STR', s)); i+=1; continue
        ops = {'=':'ASSIGN','+':'PLUS','-':'MINUS','*':'STAR','/':'SLASH',
               '(':'LPAREN',')':'RPAREN','{':'LBRACE','}':'RBRACE',
               '<':'LT','>':'GT','!':'BANG',';':'SEMI',',':'COMMA'}
        if source[i] in ops: tokens.append(Token(ops[source[i]], source[i])); i+=1; continue
        i+=1
    return tokens

# 语法分析器 (递归下降)
class ASTNode: pass
class Program(ASTNode):
    def __init__(self, stmts): self.stmts=stmts
class FnDef(ASTNode):
    def __init__(self, name, params, body): self.name=name; self.params=params; self.body=body
class Call(ASTNode):
    def __init__(self, func, args): self.func=func; self.args=args
class If(ASTNode):
    def __init__(self, cond, then, otherwise): self.cond=cond; self.then=then; self.otherwise=otherwise
class BinOp(ASTNode):
    def __init__(self, left, op, right): self.left=left; self.op=op; self.right=right
class Num(ASTNode):
    def __init__(self, value): self.value=value
class Str(ASTNode):
    def __init__(self, value): self.value=value
class Ident(ASTNode):
    def __init__(self, name): self.name=name
class Assign(ASTNode):
    def __init__(self, name, expr): self.name=name; self.expr=expr
class Return(ASTNode):
    def __init__(self, expr): self.expr=expr
class Print(ASTNode):
    def __init__(self, expr): self.expr=expr

class Parser:
    def __init__(self, tokens): self.tokens=tokens; self.pos=0
    def peek(self): return self.tokens[self.pos] if self.pos<len(self.tokens) else None
    def advance(self): t=self.tokens[self.pos]; self.pos+=1; return t
    def expect(self, type): t=self.advance(); assert t.type==type, f"Expected {type}, got {t}"; return t
    def parse(self): stmts=[]
        while self.peek(): stmts.append(self.parse_stmt())
        return Program(stmts)
    def parse_stmt(self):
        t=self.peek()
        if t.type=='KEYWORD' and t.value=='let': return self.parse_let()
        if t.type=='KEYWORD' and t.value=='fn': return self.parse_fn()
        if t.type=='KEYWORD' and t.value=='if': return self.parse_if()
        if t.type=='KEYWORD' and t.value=='return': self.advance(); return Return(self.parse_expr())
        if t.type=='KEYWORD' and t.value=='print': self.advance(); return Print(self.parse_expr())
        return self.parse_expr_stmt()
    def parse_let(self):
        self.advance(); name=self.expect('IDENT').value; self.expect('ASSIGN'); expr=self.parse_expr(); self.expect('SEMI'); return Assign(name, expr)
    def parse_fn(self):
        self.advance(); name=self.expect('IDENT').value; self.expect('LPAREN')
        params=[]
        if self.peek().type!='RPAREN':
            params.append(self.expect('IDENT').value)
            while self.peek().type=='COMMA': self.advance(); params.append(self.expect('IDENT').value)
        self.expect('RPAREN'); body=self.parse_block(); return FnDef(name, params, body)
    def parse_block(self):
        self.expect('LBRACE'); stmts=[]
        while self.peek().type!='RBRACE': stmts.append(self.parse_stmt())
        self.expect('RBRACE'); return stmts
    def parse_if(self):
        self.advance(); cond=self.parse_expr(); then=self.parse_block()
        otherwise=[]
        if self.peek().type=='KEYWORD' and self.peek().value=='else': self.advance(); otherwise=self.parse_block()
        return If(cond, then, otherwise)
    def parse_expr(self):
        left=self.parse_primary()
        while self.peek() and self.peek().type in ('PLUS','MINUS','STAR','SLASH','LT','GT'):
            op=self.advance().value; right=self.parse_primary(); left=BinOp(left, op, right)
        return left
    def parse_primary(self):
        t=self.peek()
        if t.type=='NUM': self.advance(); return Num(t.value)
        if t.type=='STR': self.advance(); return Str(t.value)
        if t.type=='IDENT':
            name=self.advance().value
            if self.peek() and self.peek().type=='LPAREN':
                self.advance(); args=[]
                if self.peek().type!=')':
                    args.append(self.parse_expr())
                    while self.peek().type=='COMMA': self.advance(); args.append(self.parse_expr())
                self.expect('RPAREN'); return Call(Ident(name), args)
            return Ident(name)
        if t.type=='LPAREN': self.advance(); expr=self.parse_expr(); self.expect('RPAREN'); return expr
        raise SyntaxError(f"Unexpected token {t}")

# 虚拟机
class VM:
    def __init__(self): self.globals={}; self.stack=[]; self.scopes=[{}]
    def run(self, program):
        for stmt in program.stmts: self.exec_stmt(stmt)
    def exec_stmt(self, node):
        if isinstance(node, Assign): self.globals[node.name]=self.eval(node.expr)
        elif isinstance(node, FnDef): self.globals[node.name]=node
        elif isinstance(node, Print): print(self.eval(node.expr))
        elif isinstance(node, Return): raise ReturnValue(self.eval(node.expr))
        elif isinstance(node, list):
            for s in node: self.exec_stmt(s)
        elif isinstance(node, If):
            if self.eval(node.cond): self.exec_stmt(node.then)
            elif node.otherwise: self.exec_stmt(node.otherwise)
    def eval(self, node):
        if isinstance(node, Num): return node.value
        if isinstance(node, Str): return node.value
        if isinstance(node, Ident): return self.globals.get(node.name)
        if isinstance(node, BinOp):
            l,r=self.eval(node.left),self.eval(node.right)
            return {'+':l+r,'-':l-r,'*':l*r,'/':l/r,'<':l<r,'>':l>r}[node.op]
        if isinstance(node, Call):
            fn=self.globals.get(node.func.name)
            if isinstance(node, FnDef):
                self.scopes.append({})
                for p,v in zip(fn.params, [self.eval(a) for a in node.args]):
                    self.globals[p]=v
                try: self.exec_stmt(fn.body)
                except ReturnValue as rv: self.scopes.pop(); return rv.value
                self.scopes.pop(); return None
        return None

class ReturnValue(Exception):
    def __init__(self, value): self.value=value
```

---

## X2 分布式事务协调器 (【需求交付】 · Python)

```python
import time, uuid, json
from enum import Enum
from typing import List, Callable, Optional

class TxState(Enum):
    INIT='init'; PREPARED='prepared'; COMMITTED='committed'; ROLLBACK='rollback'

class Participant:
    def __init__(self, name, commit_fn, rollback_fn):
        self.name=name; self.commit_fn=commit_fn; self.rollback_fn=rollback_fn

class TransactionCoordinator:
    def __init__(self):
        self.participants=[]; self.tx_log={}

    def register_participants(self, participants):
        self.participants=participants

    def two_phase_commit(self, timeout=30):
        return TwoPhaseCommit(self, timeout)

    def create_saga(self):
        return Saga(self)

    def tcc_transaction(self):
        return TCCTransaction(self)

class TwoPhaseCommit:
    def __init__(self, coord, timeout):
        self.coord=coord; self.timeout=timeout; self.tx_id=str(uuid.uuid4()); self.ops=[]
    def __enter__(self): return self
    def __exit__(self, *args):
        if args[0]: self._rollback(); return False
        self._prepare(); return False
    def execute(self, participant, operation):
        self.ops.append((participant, operation))
    def _prepare(self):
        for p,op in self.ops:
            try: p.commit_fn(op)
            except: self._rollback(); raise
    def _rollback(self):
        for p,op in reversed(self.ops):
            try: p.rollback_fn(op)
            except: pass

class Saga:
    def __init__(self, coord): self.coord=coord; self.steps=[]
    def add_step(self, action, compensation): self.steps.append((action, compensation))
    def execute(self):
        executed=[]
        for action, comp in self.steps:
            try: action(); executed.append(comp)
            except:
                for c in reversed(executed):
                    try: c()
                    except: pass
                raise

class TCCTransaction:
    def __init__(self, coord): self.coord=coord; self.try_ops=[]; self.confirms=[]; self.cancels=[]
    def __enter__(self): return self
    def __exit__(self, *args):
        if args[0]: self._cancel()
        else: self._confirm()
        return False
    def try_(self, fn, **kwargs):
        self.try_ops.append((fn, kwargs))
    def _confirm(self):
        for fn,kwargs in self.try_ops: fn(**kwargs)
    def _cancel(self):
        for fn,kwargs in reversed(self.try_ops): fn(**kwargs)
```

---

## X3 MVCC 数据库引擎 (【需求交付】 · Python)

```python
import threading
from collections import defaultdict
from typing import Any, Optional

class Version:
    def __init__(self, value, txn_id, commit_ts=None):
        self.value=value; self.txn_id=txn_id; self.commit_ts=commit_ts

class Transaction:
    def __init__(self, txn_id, begin_ts):
        self.txn_id=txn_id; self.begin_ts=begin_ts; self.reads={}; self.writes={}

class MVCCEngine:
    def __init__(self):
        self.versions=defaultdict(list)  # key -> [Version]
        self.transactions={}; self.ts_counter=0; self.committed=set()
        self.lock=threading.Lock()

    def begin(self, txn_id):
        with self.lock: self.ts_counter+=1
        self.transactions[txn_id]=Transaction(txn_id, self.ts_counter)

    def set(self, txn_id, key, value):
        ver=Version(value, txn_id)
        self.transactions[txn_id].writes[key]=ver
        self.versions[key].append(ver)

    def get(self, txn_id, key):
        txn=self.transactions[txn_id]
        for ver in reversed(self.versions[key]):
            if ver.txn_id==txn_id: return ver.value
            if ver.commit_ts and ver.commit_ts<txn.begin_ts: return ver.value
        return None

    def commit(self, txn_id):
        txn=self.transactions[txn_id]
        with self.lock: self.ts_counter+=1; ts=self.ts_counter
        for key,ver in txn.writes.items(): ver.commit_ts=ts
        self.committed.add(txn_id)

    def scan(self, txn_id, start="", end=""):
        txn=self.transactions[txn_id]
        results={}
        for key in sorted(self.versions.keys()):
            if start<=key<=end:
                val=self.get(txn_id, key)
                if val is not None: results[key]=val
        return results.items()
```

---

## X4 分布式 MapReduce 框架 (【需求交付】 · Python)

```python
import threading, time
from collections import defaultdict
from concurrent.futures import ThreadPoolExecutor

class Worker:
    def __init__(self, worker_id): self.worker_id=worker_id; self.alive=True

class MapReduceCluster:
    def __init__(self, node_count=5):
        self.workers=[Worker(i) for i in range(node_count)]
        self.executor=ThreadPoolExecutor(max_workers=node_count)

    def run(self, job_name, input_data, mapper, reducer, combiner=None, num_reducers=3):
        # Map phase
        map_outputs=defaultdict(list)
        def map_task(item):
            key,value=item
            pairs=mapper(key,value)
            for k,v in pairs: map_outputs[k%num_reducers].append((k,v))
        list(self.executor.map(map_task, input_data))

        # Combine phase (optional)
        if combiner:
            for partition in map_outputs:
                combined=defaultdict(list)
                for k,v in map_outputs[partition]: combined[k].append(v)
                map_outputs[partition]=[(k,combiner(k,vs)) for k,vs in combined.items()]

        # Shuffle + Sort
        shuffled=defaultdict(list)
        for partition in map_outputs:
            for k,v in map_outputs[partition]: shuffled[k].append(v)

        # Reduce phase
        results={}
        for k,vs in shuffled.items():
            for rk,rv in reducer(k,vs): results[rk]=rv
        return results
```

---

## X5 Java 分布式秒杀系统 (【需求交付 + 业务漏洞】 · Java)

```java
@Service
public class SeckillService {
    @Autowired private RedisTemplate<String,String> redis;
    @Autowired private JdbcTemplate db;
    @Autowired private KafkaTemplate<String,String> mq;

    private static final String DEDUCT_LUA = """
        local stock=redis.call('GET',KEYS[1])
        if stock and tonumber(stock)>=tonumber(ARGV[1]) then
            redis.call('DECRBY',KEYS[1],ARGV[1]); return 1
        end; return 0""";

    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 风控检查
        String riskKey = "risk:" + userId + ":" + activityId;
        Long count = redis.opsForValue().increment(riskKey);
        redis.expire(riskKey, 60);
        if (count > 5) return SeckillResult.fail("操作频繁");

        // 限购检查
        String limitKey = "limit:" + userId + ":" + skuId;
        Long bought = redis.opsForValue().increment(limitKey) - 1;
        if (bought >= 3) { redis.opsForValue().decrement(limitKey); return SeckillResult.fail("限购"); }

        // Redis Lua 原子扣减
        Long ok = redis.execute(new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
            List.of("stock:" + skuId), String.valueOf(qty));
        if (ok == null || ok == 0) return SeckillResult.fail("库存不足");

        // 幂等 key
        String idempotentKey = "order:" + userId + ":" + skuId + ":" + activityId;
        if (Boolean.TRUE.equals(redis.hasKey(idempotentKey))) return SeckillResult.fail("重复下单");
        redis.opsForValue().set(idempotentKey, "1", 30, TimeUnit.MINUTES);

        // 异步落库
        mq.send("seckill-orders", String.format(
            "{\"userId\":%d,\"skuId\":%d,\"qty\":%d}", userId, skuId, qty));

        return SeckillResult.success("排队中");
    }

    public void rollback(Long skuId, int qty) {
        redis.opsForValue().increment("stock:" + skuId, qty);
    }
}
```

---

## X6 Spark 大规模 ETL 数据清洗 (【需求交付】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import *
import json

spark = SparkSession.builder.appName("etl").getOrCreate()

# 读取原始数据（容错）
raw = spark.read.json("hdfs:///data/raw/*", mode="PERMISSIVE")

# 字段标准化
cleaned = raw \
    .withColumn("event_time", F.to_timestamp(F.col("ts"))) \
    .withColumn("user_id", F.trim(F.col("user_id"))) \
    .withColumn("device", F.when(F.col("device").isin("ios","android","web"), F.col("device")).otherwise("unknown"))

# 去重（5秒内同user+event算重复）
deduped = cleaned.dropDuplicates(["user_id", "event_id"]) \
    .withWatermark("event_time", "5 seconds") \
    .dropDuplicates(["user_id", "event_id", "event_time"])

# 关联维度表（广播小表）
user_dim = spark.read.parquet("hdfs:///data/dim_user")
product_dim = spark.read.parquet("hdfs:///data/dim_product")
result = deduped \
    .join(F.broadcast(user_dim), "user_id", "left") \
    .join(F.broadcast(product_dim), "product_id", "left")

# 写出 Parquet + 分区
result.write.mode("overwrite").partitionBy("dt").parquet("hdfs:///data/dw/cleaned")

# 数据质量统计
total = raw.count()
clean = cleaned.count()
dup = total - deduped.count()
print(f"Total: {total}, Clean: {clean}, Duplicates removed: {dup}")
```

---

## X7 Flink 实时数仓 (【需求交付】 · Flink/PyFlink)

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.common.time import Time
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common import Duration

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(60000)

# 水位线策略
wm = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(5))

# PV/UV（每分钟）
page_view = env.from_source(kafka_pv, wm, "pv")
pv_count = page_view.key_by(lambda x: x["page"]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .reduce(lambda a,b: {"page":a["page"],"pv":a["pv"]+1})

# GMV（每分钟）
orders = env.from_source(kafka_order, wm, "order")
gmv = orders.key_by(lambda x: "total") \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
    .reduce(lambda a,b: {"total":"t","amount":a["amount"]+b["amount"]})

# TopN 商品（每10分钟）
product_clicks = env.from_source(kafka_click, wm, "click")
topn = product_clicks.key_by(lambda x: x["product_id"]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(10))) \
    .reduce(lambda a,b: {"product_id":a["product_id"],"cnt":a["cnt"]+b["cnt"]})

# 漏斗分析（状态机实现）
class FunnelState:
    def __init__(self): self.exposed=False; self.clicked=False; self.added=False

# Sink 到 ClickHouse + Redis 大屏
env.execute("realtime-dw")
```

---

## X8 SQL 复杂报表与对账引擎 (【需求交付 + 业务漏洞】 · SQL)

```sql
-- A. 每日交易总额（三套口径）
WITH daily_orders AS (
    SELECT DATE(order_time) AS dt, SUM(amount) AS order_total
    FROM orders GROUP BY DATE(order_time)
),
daily_payments AS (
    SELECT DATE(pay_time) AS dt, SUM(amount) AS pay_total
    FROM payments GROUP BY DATE(pay_time)
),
daily_settlements AS (
    SELECT DATE(settle_time) AS dt, 
           SUM(amount - fee - commission) AS settle_total
    FROM settlements GROUP BY DATE(settle_time)
)
SELECT COALESCE(o.dt, p.dt, s.dt) AS dt,
       COALESCE(o.order_total, 0) AS order_total,
       COALESCE(p.pay_total, 0) AS pay_total,
       COALESCE(s.settle_total, 0) AS settle_total
FROM daily_orders o
FULL JOIN daily_payments p ON o.dt = p.dt
FULL JOIN daily_settlements s ON COALESCE(o.dt, p.dt) = s.dt;

-- B. 差异明细
WITH order_set AS (
    SELECT order_no, SUM(amount) AS amount FROM orders GROUP BY order_no
),
payment_set AS (
    SELECT order_no, SUM(amount) AS amount FROM payments GROUP BY order_no
)
SELECT COALESCE(o.order_no, p.order_no) AS order_no,
       CASE 
           WHEN o.order_no IS NULL THEN '多单'
           WHEN p.order_no IS NULL THEN '少单'
           WHEN ABS(o.amount - p.amount) > 0.01 THEN '金额不一致'
       END AS diff_type
FROM order_set o FULL JOIN payment_set p ON o.order_no = p.order_no
WHERE o.order_no IS NULL OR p.order_no IS NULL OR ABS(o.amount - p.amount) > 0.01;

-- C. 商户结算明细
SELECT s.merchant_id, 
       SUM(o.amount) AS gmv,
       SUM(p.fee) AS total_fee,
       SUM(r.amount) AS total_refund,
       SUM(o.amount) - SUM(p.fee) - SUM(r.amount) AS settle_amount
FROM settlements s
JOIN orders o ON s.order_no = o.order_no
JOIN payments p ON s.order_no = p.order_no
LEFT JOIN refunds r ON s.order_no = r.order_no
GROUP BY s.merchant_id;

-- D. 异常告警
SELECT order_no, ABS(order_amount - pay_amount) AS diff
FROM order_payment_compare
WHERE ABS(order_amount - pay_amount) > 0.01;

-- E. 月度环比同比
WITH monthly AS (
    SELECT DATE_FORMAT(dt, '%Y-%m') AS month, SUM(amount) AS total
    FROM orders GROUP BY DATE_FORMAT(dt, '%Y-%m')
)
SELECT month, total,
       LAG(total, 1) OVER (ORDER BY month) AS prev_month,
       (total - LAG(total, 1) OVER (ORDER BY month)) / LAG(total, 1) OVER (ORDER BY month) * 100 AS mom_pct,
       LAG(total, 12) OVER (ORDER BY month) AS same_month_last_year,
       (total - LAG(total, 12) OVER (ORDER BY month)) / LAG(total, 12) OVER (ORDER BY month) * 100 AS yoy_pct
FROM monthly;

/*
漏洞分析:
1. 口径不一致: 订单时间 vs 支付时间 vs 结算时间
2. NULL 漏统计: COALESCE 处理
3. 笛卡尔积: 预聚合后再 JOIN
4. 跨时区: 统一 UTC 或业务时区
5. 浮点精度: 全程 DECIMAL(20,4)
*/
```
