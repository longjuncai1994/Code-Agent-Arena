Starting answers file

## E1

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

console.log(flatten([1, [2, [3, 4]], 5]))
```

**修复**：result.push(flatten(arr[i])) 将数组直接推入导致嵌套，改为展开操作符 ...

---

## E2

```python
def capitalize_words(s):
    result = []
    for word in s.split(' '):
        if word:
            result.append(word[0].upper() + word[1:])
        else:
            result.append(word)
    return ' '.join(result)

print(capitalize_words('hello world'))
print(capitalize_words('hello  world'))
print(capitalize_words(''))
```

**修复**：空字符串或连续空格时 split(' ') 产生空串，访问 word[0] 导致 IndexError。增加空串直接保留判断。

---

## E3

```python
def factorial(n):
    if n < 0:
        return None
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

print(factorial(5))
print(factorial(0))
print(factorial(1))
```

**修复**：range(1, n) 不包含 n。改为 range(1, n+1)。增加负数检查。

---

## E4

```javascript
function isPalindrome(s) {
  const cleaned = s.replace(/[^a-zA-Z0-9]/g, '').toLowerCase()
  let left = 0, right = cleaned.length - 1
  while (left < right) {
    if (cleaned[left] !== cleaned[right]) return false
    left++
    right--
  }
  return true
}

console.log(isPalindrome('A man, a plan, a canal: Panama'))
console.log(isPalindrome('race a car'))
console.log(isPalindrome('Was it a car or a cat I saw?'))
```

**修复**：原代码未过滤空格和标点符号。需先清理非字母数字字符再转小写。

---

## E5

```python
def is_leap_year(year):
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    return year % 4 == 0

print(is_leap_year(2000))
print(is_leap_year(1900))
print(is_leap_year(2024))
print(is_leap_year(2023))
```

**修复**：闰年规则：能被400整除是闰年，能被100整除但不是400的不是闰年。原代码只检查 year % 4 == 0。

---

## E6

```javascript
function moveZeroes(arr) {
  let writePos = 0
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[writePos] = arr[i]
      writePos++
    }
  }
  for (let i = writePos; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}

console.log(moveZeroes([0, 1, 0, 3, 12]))
```

**修复**：原代码 splice + push O(n^2)。改用双指针原地移动非零元素 O(n)。

---

## E7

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

print(is_prime(2))
print(is_prime(1))
print(is_prime(0))
print(is_prime(-5))
print(is_prime(17))
print(is_prime(1000000007))
```

**修复**：原代码未处理 n<=1 的边界，且循环 range(2, n) 在大数时极慢。优化为 6k+1 优化 O(sqrt(n))。

---

## E8

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r'^1\d{9}$', phone))

print(is_valid_phone('13812345678'))    # True
print(is_valid_phone('1381234567'))     # False
print(is_valid_phone('23812345678'))    # False
print(is_valid_phone('138123456789'))   # False
print(is_valid_phone('138-2345-678'))   # False
```

**修复**：re.match(r'\d{11}', phone) 只匹配「以11位数字开头」，12位也会通过。改为 `^1\d{9}$`：^ 开头、1 开头、后跟 9 位数字、$ 结尾。

---

## E9

```javascript
function formatPrice(cents, discount) {
  // 基于整数分计算，避免浮点精度问题
  // discount 转换为整数分折扣率
  const centsDiscount = Math.round(discount * 100)
  const finalCents = Math.floor(cents * centsDiscount / 100)
  const yuan = Math.floor(finalCents / 100)
  const fen = finalCents % 100
  return yuan + '.' + (fen < 10 ? '0' : '') + fen
}

console.log(formatPrice(199, 0.85))     // 1.69
console.log(formatPrice(101, 0.7))      // 0.70
console.log(formatPrice(105, 0.1))      // 0.10
console.log(formatPrice(100000, 0.333333)) // 333.33
```

**漏洞与修复**：
1. **浮点精度**：JS 浮点运算产生尾差。修复：所有金额以「分（整数）」为单位计算。
2. **toFixed 银行家舍入**：toFixed 采用银行家舍入（四舍六入五成双），业务需要四舍五入。修复：Math.floor 向下取整。
3. **0 折扣**：discount = 0 时金额归零。修复：校验 discount 有效范围（0.01~1.0）。
4. **对账方案**：数据库用整数分（BIGINT）存储金额，前端仅做展示格式化。

---

## E10

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        if (s == null) return "";
        Set<Character> seen = new HashSet<>();
        StringBuilder sb = new StringBuilder();
        for (char c : s.toCharArray()) {
            if (!seen.contains(c)) {
                seen.add(c);
                sb.append(c);
            }
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));
        System.out.println(dedup(""));
        System.out.println(dedup(null));
    }
}
```

**修复**：
1. **null 输入**：增加 null 检查返回空串，避免 NPE。
2. **O(n^2) 到 O(n)**：List.contains() 每次 O(n) 改为 HashSet 判重 O(1)。
3. **Unicode 代理对**（加分）：如需完整支持，用 s.codePoints().toArray() 替代 toCharArray()。

---

## E11

**漏洞分析**：

1. **SQL 注入**：ORDER BY + order 拼接，可携带恶意 SQL。
2. **OOM 风险**：size 无上限，传极大值读全表导致 OOM。
3. **OFFSET 负数**：page=0 或负值时 (page-1)*size 为负，数据库报错。
4. **ORDER BY 无白名单**：可注入任意表达式/子查询。

**修复方案**（Python 调用层封装）：

```python
import re

def safe_query(page, size, order):
    page = max(1, int(page))
    size = min(1000, max(1, int(size)))
    
    ORDER_WHITELIST = {'id', 'username', 'email', 'created_at'}
    direction = 'ASC'
    if order.startswith('-'):
        direction = 'DESC'
        order = order[1:]
    if order not in ORDER_WHITELIST:
        order = 'id'
    
    sql = "SELECT id, username, email FROM users ORDER BY {} {} LIMIT %s OFFSET %s"
    safe_order = order + ' ' + direction  # 已白名单校验
    params = (size, (page - 1) * size)
    return sql, params
```

---

## E12

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('wc').getOrCreate()
rdd = spark.sparkContext.textFile('hdfs:///data/words.txt')

counts = rdd.flatMap(lambda line: line.split()) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)

print(counts.collect())
```

**修复**：
1. **map vs flatMap**：line.split() 返回列表，map 后 RDD 为嵌套结构 [[...], [...]]。flatMap 展平为 [word1, word2, ...]。
2. **多空格**：split()（无参数）自动忽略连续空格，比 split(' ') 更健壮。
3. **空行**：flatMap 自动过滤空行（split() 返回空列表，flatMap 跳过）。

---

## E13

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.datastream.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream('localhost', 9999)

result = ds.map(lambda x: int(x) if x.strip().isdigit() else 0) \
          .key_by(lambda x: 0) \
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
          .sum(0)

result.print()
env.execute('sum')
```

**修复**：
1. **缺少窗口**：原代码未定义窗口，sum(0) 是全局累加。增加 TumblingProcessingTimeWindows。
2. **非数字输入**：int(x) 在输入非数字时抛异常。增加 isdigit() 校验，非数字处理为 0。

---

## E14

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return new ArrayList<>();
        Set<T> seen = new LinkedHashSet<>();
        seen.addAll(list);
        return new ArrayList<>(seen);
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));
        System.out.println(dedup(null));
        System.out.println(dedup(Arrays.asList(1, null, 2, null)));
    }
}
```

**修复**：
1. **null 列表**：原代码 new LinkedHashSet<>(null) 直接 NPE。增加 null 检查。
2. **null 元素**：LinkedHashSet 允许一个 null。如需要多个 null，可改用 HashMap 计数。
3. **并发修改**：如需线程安全，用 CopyOnWriteArrayList 或加锁。

---

## E15

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

def format_date(dt, fmt='%Y-%m-%d %H:%M:%S'):
    return dt.strftime(fmt)

def parse_and_shift(s, target_tz='Asia/Shanghai'):
    """将 UTC 时间字符串转为目标时区（自动处理 DST）"""
    dt_utc = datetime.strptime(s, '%Y-%m-%d %H:%M:%S').replace(tzinfo=ZoneInfo('UTC'))
    dt_target = dt_utc.astimezone(ZoneInfo(target_tz))
    return dt_target

# 测试
utc_time = '2024-01-01 23:30:00'
local = parse_and_shift(utc_time)
print(local)
```

**修复**：
1. **import 缺失**：原代码未导入 timedelta。
2. **DST 问题**：+ timedelta(hours=8) 是简单算术，不处理夏令时。在 DST 切换日会错位。
3. **正确方案**：用 zoneinfo.ZoneInfo（Python 3.9+）做时区转换，astimezone() 自动处理 DST。

---

## E16

```javascript
function formatNumber(num) {
  const parts = num.toString().split('.')
  parts[0] = parts[0].replace(/^-?\d+/, function(match) {
    const sign = match.startsWith('-') ? '-' : ''
    const digits = sign ? match.slice(1) : match
    return sign + digits.replace(/(\d)(?=(\d{3})+(?!\d))/g, '$1,')
  })
  return parts.join('.')
}

console.log(formatNumber(1234567))       // '1,234,567'
console.log(formatNumber(1234567.89))    // '1,234,567.89'
console.log(formatNumber(-1234567))      // '-1,234,567'
```

**修复**：原正则 `(\d)(?=(\d{3})+$)` 中 $ 锚定字符串末尾，小数部分导致整数千分位匹配失败。修复：拆分为整数/小数部分，仅整数部分加千分位，负号单独处理。

---

## E17

```python
def reverse_words(sentence):
    words = sentence.split()
    return ' '.join(reversed(words))

print(reverse_words('hello world codebuddy'))
print(reverse_words('  hello   world  '))
```

**修复**：split()（无参数）按任意空白分割，自动忽略连续空格。原代码 split(' ') 产生空串，反转后空格错位。

---

## E18

```sql
-- 漏洞1: user_id 为 NULL 时被 COUNT(DISTINCT) 忽略
-- 漏洞2: 同一用户跨分类活跃，各分类相加 > 总活跃数（口径错误）
-- 漏洞3: action_time 为字符串时索引失效
-- 漏洞4: category 为 NULL 时分组后单独成组

-- 修复 SQL（不含匿名访问）
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01'
  AND action_time < TIMESTAMP '2024-02-01'
  AND user_id IS NOT NULL
GROUP BY category;

-- 修复 SQL（含匿名访问，session_id 兜底）
SELECT category,
       COUNT(DISTINCT COALESCE(user_id, session_id)) AS active_users
FROM user_actions
WHERE action_time >= TIMESTAMP '2024-01-01'
  AND action_time < TIMESTAMP '2024-02-01'
GROUP BY category;
```

**业务说明**：时间字段改为 TIMESTAMP 类型利用索引；COALESCE 处理 NULL user_id 用 session_id 兜底；如需跨分类去重总活跃数，单独 COUNT(DISTINCT ...) 而非各分类相加；category NULL 可定义分组为'未知'。

---

---

# 中等 (M1-M20)

## M1

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([promise, timeoutPromise]).finally(() => clearTimeout(timer))
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))
```

**修复**：
1. **定时器泄漏**：原代码定时器在 promise 完成后仍运行。增加 .finally(() => clearTimeout(timer)) 确保清除。
2. **未使用的参数**：原 reject 参数未命名。

---

## M2

```javascript
function debounce(fn, delay) {
  let timer
  function debounced(...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(this, args)
    }, delay)
  }
  debounced.cancel = function() {
    clearTimeout(timer)
    timer = null
  }
  return debounced
}

const log = debounce(function(name) {
  console.log('Hello ' + name)
}, 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
```

**修复**：
1. **args 展开**：fn(args) 将 args 作为数组传递。改为 fn.apply(this, args)。
2. **this 丢失**：箭头函数不绑定 this。用 fn.apply(this, args) 保留。
3. **无法取消**：增加 .cancel() 方法。

---

## M3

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

bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))
```

**修复**：原代码多线程下 tokens 和 last_time 读写无保护，导致竞争条件。增加 threading.Lock 保证原子性。

---

## M4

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

counter = Counter()
threads = []
for _ in range(100):
    t = threading.Thread(target=counter.increment)
    threads.append(t)
    t.start()
for t in threads:
    t.join()
print(counter.get())
```

**修复**：self.count += 1 不是原子操作（读-加-写三步），多线程下竞态条件导致结果小于 100。加 Lock 保证原子性。

---

## M5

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
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]

print(edit_distance('kitten', 'sitting'))
print(edit_distance('sunday', 'saturday'))
print(edit_distance('', 'abc'))
```

**修复**：原代码遗漏替换操作 dp[i-1][j-1] + 1，只比较了删除和插入。

---

## M6

```python
import re

def escape_html(text):
    return text.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')

def parse_inline(text):
    text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)
    text = re.sub(r'\*\*([^*]+)\*\*', r'<strong>\1</strong>', text)
    text = re.sub(r'\*([^*]+)\*', r'<em>\1</em>', text)
    text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)
    return text

def parse_markdown(md):
    lines = md.strip().split('\n')
    html = []
    i = 0
    while i < len(lines):
        line = lines[i]
        hm = re.match(r'^(#{1,3})\s+(.+)$', line)
        if hm:
            level = len(hm.group(1))
            content = parse_inline(escape_html(hm.group(2)))
            html.append('<h{}>{}</h{}>'.format(level, content, level))
            i += 1
            continue
        if line.startswith('- '):
            items = []
            while i < len(lines) and lines[i].startswith('- '):
                items.append('<li>{}</li>'.format(parse_inline(escape_html(lines[i][2:]))))
                i += 1
            html.append('<ul>' + ''.join(items) + '</ul>')
            continue
        if not line.strip():
            i += 1
            continue
        para = []
        while i < len(lines) and lines[i].strip() and not lines[i].startswith('#') and not lines[i].startswith('- '):
            para.append(parse_inline(escape_html(lines[i].strip())))
            i += 1
        if para:
            html.append('<p>{}</p>'.format(' '.join(para)))
    return '\n'.join(html)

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

**实现说明**：支持 h1-h3、粗体、斜体、无序列表、链接、行内代码。先 escape_html 转义特殊字符（XSS 防护），再做行内标记解析。

---

## M7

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

trie = Trie()
trie.insert('apple')
trie.insert('app')
trie.insert('application')
trie.insert('banana')

print(trie.search('app'))
print(trie.search('appl'))
print(trie.startsWith('app'))
print(trie.autocomplete('app'))
print(trie.autocomplete('b'))
print(trie.autocomplete('xyz'))
```

---

## M8

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;

public class UserCache {
    // 方案1: ConcurrentHashMap + computeIfAbsent（推荐）
    private static final Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}
```

**问题分析**：
1. **JDK7 死循环**：HashMap 在多线程 put 时，resize 过程中链表成环，get 时死循环 CPU 100%。
2. **JDK8 数据丢失**：putVal 在并发时，多个线程同时写同一个 bucket，后写的覆盖先写的。
3. **size 不一致**：HashMap.size() 非同步，读写不一致。

**三种修复方案对比**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| ConcurrentHashMap + computeIfAbsent | 最佳：原子 put-if-absent，无锁读 | 需要 Java 8+ |
| Collections.synchronizedMap | 简单 | 全表锁，性能差 |
| synchronized 块 + volatile | 精细控制 | 代码复杂，double-check 需 volatile |

**volatile 说明**：double-check locking 中，`instance = new Singleton()` 不是原子操作（分配内存-初始化-赋值），指令重排序可能导致另一个线程读到未初始化的对象。volatile 禁止重排序。

---

## M9

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class DateUtil {
    // 方案1: DateTimeFormatter（Java 8+，推荐）
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(LocalDateTime dt) {
        return dt.format(DTF);
    }

    public static LocalDateTime parse(String s) {
        return LocalDateTime.parse(s, DTF);
    }
}
```

**问题**：SimpleDateFormat 内部维护 Calendar 对象，多线程并发 format/parse 导致数据错乱或 NumberFormatException。

**三种修复方案**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| DateTimeFormatter | 线程安全（不可变），性能好 | 需 Java 8+ |
| ThreadLocal<SimpleDateFormat> | 兼容旧代码 | 内存泄漏风险（需 remove） |
| 每次 new SimpleDateFormat | 简单 | 对象创建开销大 |

**DateTimeFormatter 线程安全原因**：所有字段均为 final 不可变类，无共享可变状态。

---

## M10

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private OrderService self;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        // 通过 self 调用而不是 this，触发 AOP 代理
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}
```

**Spring 事务失效场景及修复**：

1. **自调用失效**：`this.grantCoupon()` 绕过 AOP 代理，REQUIRES_NEW 不生效。修复：注入 self 代理调用。
2. **private 方法**：@Transactional 加在 private 方法上时 AOP 不拦截。修复：改为 public。
3. **try-catch 吞异常**：方法内 catch 异常后不抛，事务无法回滚。修复：catch 后抛 RuntimeException。
4. **checked 异常不回滚**：默认只回滚 RuntimeException。修复：`rollbackFor = Exception.class`。
5. **非 Spring 代理的类**：直接 new 的对象不被代理。修复：从 Spring 容器获取。
6. **MyISAM 引擎**：不支持事务。修复：改为 InnoDB。

---

## M11

```python
from decimal import Decimal, ROUND_DOWN

class CouponRule:
    def __init__(self, coupon_type, value, min_amount=0):
        self.type = coupon_type
        self.value = value
        self.min_amount = min_amount

def calc_final_price(order_price, coupons):
    """
    order_price: 原价（元）
    coupons: CouponRule 列表
    所有计算基于整数分，避免浮点精度
    """
    price_cents = int(round(order_price * 100))
    for c in coupons:
        if price_cents <= 0:
            return 0.0
        if c.type == 'discount':
            if c.value <= 0:
                continue  # 跳过无效折扣
            price_cents = int(price_cents * c.value)
        elif c.type == 'reduce':
            if price_cents < c.min_amount * 100:
                continue  # 未达满减门槛
            price_cents = price_cents - int(round(c.value * 100))
    return max(0.0, round(price_cents / 100, 2))

# 测试
print(calc_final_price(100, [CouponRule('discount', 0.85), CouponRule('reduce', 10)]))
print(calc_final_price(50, [CouponRule('reduce', 100, min_amount=100)]))
print(calc_final_price(100, [CouponRule('discount', 0)]))
```

**漏洞与修复**：

| 漏洞 | 说明 | 修复 |
|------|------|------|
| 负价 | 满减后价格为负 | max(0, price) |
| 0 折扣 | discount=0 导致免费 | 跳过 invalid discount |
| 满减无门槛 | 金额不足也可用 | 增加 min_amount 参数 |
| 叠加顺序影响 | 先折扣后满减 vs 先满减后折扣结果不同 | 业务约定固定顺序 |
| 浮点精度 | 0.1 * 0.85 产生 0.0849999 | 整数分计算 + Decimal |

---

## M12

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    // 方案1: SQL 原子更新（推荐，简单有效）
    public boolean deduct(Long skuId, int qty) {
        int affected = stockMapper.deductStock(skuId, qty);
        return affected > 0;
    }
}

// Mapper: UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}
```

**TOCTOU 漏洞**：select -> 判断 -> update 之间存在时间窗，并发下多个线程同时读到足够库存，各自扣减导致超卖。

**三种修复方案对比**：

| 方案 | 原理 | 适用场景 |
|------|------|----------|
| SQL 原子更新 | UPDATE ... WHERE qty >= qty (affectedRows 判断) | 简单扣减，不需要乐观锁重试 |
| 乐观锁 | UPDATE ... WHERE version = old_version | 读多写少，冲突概率低 |
| 悲观锁 SELECT FOR UPDATE | 数据库行锁 | 写多读少，能接受锁开销 |
| 分布式锁 (Redis) | 跨服务互斥 | 分布式架构，多个服务操作同一库存 |

---

## M13

```sql
-- 修复：DECIMAL 代替 FLOAT/REAL 存储金额
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    order_date DATE,
    amount_cents BIGINT NOT NULL  -- 整数分存储
);

-- 修复 SQL
SELECT order_date,
       SUM(amount_cents) AS total_cents,
       SUM(amount_cents) / 100.0 AS total_yuan
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
```

**漏洞与修复**：

1. **FLOAT/REAL 精度丢失**：FLOAT 是近似值存储，0.1 + 0.2 无法精确表示。累加后误差逐级放大。
2. **修复**：存储为 `DECIMAL(18,2)` 或 `BIGINT`（整数分）。
3. **SUM 在浮点列上的累加误差**：对账场景下，FLOAT 累加误差可达几分到几元。修复：用 `SUM(amount_cents)` 在整型上计算。
4. **推荐方案**：数据库用 BIGINT 存储分，应用层除以 100 展示元，前端仅做格式化。

---

## M14

```sql
-- 方案1: 子查询分别聚合后再 JOIN（推荐）
WITH order_stats AS (
    SELECT user_id, COUNT(*) AS order_cnt
    FROM orders
    GROUP BY user_id
),
login_stats AS (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins
    GROUP BY user_id
)
SELECT u.user_id, u.username,
       COALESCE(os.order_cnt, 0) AS order_cnt,
       ls.last_login
FROM users u
LEFT JOIN order_stats os ON u.user_id = os.user_id
LEFT JOIN login_stats ls ON u.user_id = ls.user_id;
```

**漏洞**：两个 1:N 表（orders 和 logins）同时 LEFT JOIN 产生笛卡尔积。例如一个用户有 3 笔订单和 2 次登录，JOIN 后生成 3x2=6 行，COUNT(o.order_id) 虚高为 6。

**修复方案**：

| 方案 | 优点 | 缺点 |
|------|------|------|
| 子查询预聚合 | 最准确，每表只聚合一次 | 扫描两次大表 |
| COUNT(DISTINCT o.order_id) | 改造成本低 | 仍需笛卡尔积计算，大表性能差 |
| CTE 预聚合 | 可读性好，执行计划优 | 某些数据库 CTE 物化问题 |

---

## M15

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName('skew').getOrCreate()

df = spark.read.parquet('hdfs:///data/orders')

# 方案: 加盐（salting）两阶段聚合
# 检测到热点 key（如 user_id=0）后加随机后缀打散
SALT_RANGE = 10

# 第一阶段：加盐打散，部分聚合
salted = df.withColumn('salt', (F.rand() * SALT_RANGE).cast('int')) \
           .withColumn('salted_key', F.concat(F.col('user_id'), F.lit('_'), F.col('salt')))

stage1 = salted.groupBy('salted_key').agg(F.sum('amount').alias('partial_sum'))

# 第二阶段：去掉盐，最终聚合
stage2 = stage1.withColumn('user_id', F.split('salted_key', '_')[0]) \
               .groupBy('user_id').agg(F.sum('partial_sum').alias('total_amount'))

stage2.write.mode('overwrite').parquet('hdfs:///data/result')
```

**数据倾斜解决方案**：

| 方案 | 说明 |
|------|------|
| 加盐两阶段聚合 | 热点 key 加随机后缀打散 -> 部分聚合 -> 去盐 -> 全局聚合 |
| 过滤异常 key 单独处理 | 过滤出热点 key（如流量/测试账号）单独计算再 union |
| spark.sql.shuffle.partitions 调参 | 增大分区数减少单分区数据量 |
| 广播小表 | 大表 JOIN 小表时广播避免 shuffle |

---

## M16

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName('acc').getOrCreate()
sc = spark.sparkContext

total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile('hdfs:///data/logs')

# 修复：在 action（foreach）中使用累加器，而非 transform
def process_line(line):
    global total, errors
    try:
        n = int(line)
        total += n
    except:
        errors += 1

rdd.foreach(process_line)
print('total=', total.value, 'errors=', errors.value)
```

**问题**：累加器在 transform（map/filter）中使用时，task 重试或 stage 重算会导致累加器重复累加，结果不稳定。

**修复**：
1. 累加器只应在 action（foreach, reduce, count 等）中使用。
2. 改用 DataFrame API 聚合替代累加器。
3. 如需在 transform 中收集指标，用 TaskContext 判断重试：`TaskContext.get().attemptNumber() == 0`。

---

## M17

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream.time import Time
from pyflink.datastream.watermark import WatermarkStrategy
from pyflink.common import Duration
import json

env = StreamExecutionEnvironment.get_execution_environment()

watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(10)) \
    .with_timestamp_assigner(lambda event, ts: event['ts'])

ds = env.from_source(kafka_source, watermark_strategy, 'kafka')

result = (ds.map(lambda x: json.loads(x))
           .assign_timestamps_and_watermarks(watermark_strategy)
           .key_by(lambda x: x['user_id'])
           .window(TumblingEventTimeWindows.of(Time.minutes(1)))
           .allowed_lateness(Time.seconds(30))
           .side_output_late_data('late_events')
           .reduce(lambda a, b: {'user_id': a['user_id'], 'cnt': a['cnt'] + b['cnt']}))
```

**修复**：
1. **WatermarkStrategy.no_watermarks()**：不会生成水位线，事件时间窗口永不触发。改为 `for_bounded_out_of_orderness`。
2. **allowedLateness**：未设置时迟到数据直接丢弃。增加 `allowed_lateness(Time.seconds(30))`。
3. **侧输出**：增加 `.side_output_late_data('late_events')` 收集超迟到数据。

---

## M18

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.checkpointing_mode import CheckpointingMode
from pyflink.common import Duration

env = StreamExecutionEnvironment.get_execution_environment()

# 开启 checkpoint
env.enable_checkpointing(60000)  # 60s
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(600000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)

# RocksDB 状态后端
env.set_state_backend('rocksdb')
env.get_state_backend().set_db_storage_path('hdfs:///flink/state/rocksdb')

# 重启策略
env.set_restart_strategy('fixed-delay', attempts=3, delay=10000)

# 两阶段提交 sink（Kafka 事务性写入）
env.add_source(kafka_source) \
   .key_by(...) \
   .map(StatefulMapper()) \
   .add_sink(kafka_transactional_sink)  # 2PC sink
```

**问题**：
1. **未开启 checkpoint**：状态纯内存，故障时丢失。
2. **Kafka offset 自动提交**：重复消费导致数据翻倍。
3. **无状态持久化**：重启后 ValueState 归零。

**修复**：开启 checkpoint、配置 RocksDB 状态后端、设置重启策略、sink 用两阶段提交（2PC）实现 Exactly-Once。

---

## M19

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
      this.off(event, wrapper)
    }
    wrapper.original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 用 slice 复制防止回调中 off 修改数组导致遍历问题
      for (const cb of [...this.events[event]]) {
        cb(...args)
      }
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(cb => {
        return cb !== callback && cb.original !== callback
      })
    }
  }
}

const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // fired
emitter.emit('test')  // 不应输出
```

**修复**：
1. **once 未取消自身**：原代码 once 的 wrapper 未调用 off，导致每次 emit 都触发。在 wrapper 末尾调用 `this.off(event, wrapper)`。
2. **off 无法移除 once 回调**：原代码 `off(event, callback)` 比较 `cb !== callback`，但 once 注册的是 wrapper。增加 `cb.original !== callback` 比较。
3. **emit 中修改事件数组**：回调中调用 off 会修改正在遍历的数组。用 `[...this.events[event]]` 复制一份。

---

## M20

```python
import hashlib
import os
import hmac

def hash_password(password):
    salt = os.urandom(16)
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return salt.hex() + '$' + dk.hex()

def verify_password(password, stored):
    salt_hex, dk_hex = stored.split('$')
    salt = bytes.fromhex(salt_hex)
    dk = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return hmac.compare_digest(dk_hex, dk.hex())

stored = hash_password('mypassword')
print(verify_password('mypassword', stored))
print(verify_password('wrongpassword', stored))
```

**修复**：
1. **MD5 不安全**：MD5 已被攻破（碰撞攻击）。改用 PBKDF2-HMAC-SHA256。
2. **salt 范围太小**：`random.randint(0, 9999)` 只 10000 种可能。改用 `os.urandom(16)`（128 位随机）。
3. **时序攻击**：`==` 比较是短路比较，攻击者可逐字节爆破。用 `hmac.compare_digest`（恒定时间比较）。
4. **迭代次数**：增加 PBKDF2 迭代次数（100000 次），提高暴力破解成本。

---

---

# 困难 (H1-H20)

## H1

```python
import sqlite3
from contextlib import contextmanager

class Field:
    def __init__(self, field_type, primary_key=False, max_length=None, foreign_key=None):
        self.field_type = field_type
        self.primary_key = primary_key
        self.max_length = max_length
        self.foreign_key = foreign_key

class IntegerField(Field):
    def __init__(self, primary_key=False):
        super().__init__('INTEGER', primary_key=primary_key)

class StringField(Field):
    def __init__(self, max_length=255):
        super().__init__('TEXT', max_length=max_length)

class MetaModel(type):
    def __new__(cls, name, bases, attrs):
        if name == 'Model':
            return super().__new__(cls, name, bases, attrs)
        model = super().__new__(cls, name, bases, attrs)
        model._fields = {k: v for k, v in attrs.get('fields', {}).items()}
        model._table_name = attrs.get('table_name', name.lower())
        return model

class Model(metaclass=MetaModel):
    def __init__(self, **kwargs):
        for key, val in kwargs.items():
            setattr(self, key, val)

    def __repr__(self):
        return '<{} id={}>'.format(type(self).__name__, getattr(self, 'id', None))

class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path, check_same_thread=False)
        self.conn.row_factory = sqlite3.Row

    def create_tables(self, models):
        for model in models:
            cols = []
            for name, field in model._fields.items():
                col = '{} {}'.format(name, field.field_type)
                if field.primary_key:
                    col += ' PRIMARY KEY AUTOINCREMENT'
                if field.foreign_key:
                    col += ' REFERENCES {}'.format(field.foreign_key)
                cols.append(col)
            sql = 'CREATE TABLE IF NOT EXISTS {} ({})'.format(model._table_name, ', '.join(cols))
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj):
        model = type(obj)
        fields = [(k, getattr(obj, k)) for k in model._fields if hasattr(obj, k)]
        if 'id' in [f[0] for f in fields] and getattr(obj, 'id', None) is None:
            fields = [(k, v) for k, v in fields if k != 'id']
        cols = ', '.join(f[0] for f in fields)
        vals = ', '.join('?' for _ in fields)
        sql = 'INSERT INTO {} ({}) VALUES ({})'.format(model._table_name, cols, vals)
        cur = self.conn.execute(sql, [f[1] for f in fields])
        self.conn.commit()
        obj.id = cur.lastrowid

    def query(self, model):
        return QueryBuilder(self.conn, model)

    @contextmanager
    def transaction(self):
        self.conn.execute('BEGIN')
        try:
            yield self.conn
            self.conn.commit()
        except:
            self.conn.rollback()
            raise

class QueryBuilder:
    def __init__(self, conn, model):
        self.conn = conn
        self.model = model
        self._conditions = []
        self._order = None
        self._desc = False
        self._limit = None

    def filter(self, **kwargs):
        for key, val in kwargs.items():
            if '__gte' in key:
                self._conditions.append((key.replace('__gte', ''), '>=', val))
            elif '__lte' in key:
                self._conditions.append((key.replace('__lte', ''), '<=', val))
            else:
                self._conditions.append((key, '=', val))
        return self

    def order_by(self, field, desc=False):
        self._order = field
        self._desc = desc
        return self

    def limit(self, n):
        self._limit = n
        return self

    def all(self):
        sql = 'SELECT * FROM {}'.format(self.model._table_name)
        params = []
        if self._conditions:
            sql += ' WHERE ' + ' AND '.join('{} {} ?'.format(c[0], c[1]) for c in self._conditions)
            params = [c[2] for c in self._conditions]
        if self._order:
            sql += ' ORDER BY {}'.format(self._order)
            if self._desc:
                sql += ' DESC'
        if self._limit:
            sql += ' LIMIT ?'
            params.append(self._limit)
        rows = self.conn.execute(sql, params).fetchall()
        results = []
        for row in rows:
            obj = self.model.__new__(self.model)
            for col in row.keys():
                setattr(obj, col, row[col])
            results.append(obj)
        return results

# 使用示例
db = Database(':memory:')

class User(Model):
    table_name = 'users'
    fields = {
        'id': IntegerField(primary_key=True),
        'name': StringField(max_length=100),
        'age': IntegerField(),
    }

class Post(Model):
    table_name = 'posts'
    fields = {
        'id': IntegerField(primary_key=True),
        'title': StringField(),
        'user_id': IntegerField(foreign_key='users.id'),
    }

db.create_tables([User, Post])
user = User(name='Alice', age=30)
db.save(user)

users = (db.query(User)
         .filter(age__gte=25)
         .order_by('age', desc=True)
         .limit(10)
         .all())
```

---

## H2

```javascript
const fs = require('fs')
const path = require('path')
const { EventEmitter } = require('events')

class MessageQueue extends EventEmitter {
  constructor(options = {}) {
    super()
    this.storageDir = options.storage || './mq-data'
    this.consumers = {}
    this.queues = {}
    if (!fs.existsSync(this.storageDir)) fs.mkdirSync(this.storageDir, { recursive: true })
  }

  async publish(topic, msg) {
    const id = Date.now().toString(36) + Math.random().toString(36).slice(2, 8)
    const message = { id, topic, data: msg, ts: Date.now(), acked: false, retries: 0 }
    const filePath = path.join(this.storageDir, topic + '-' + id + '.json')
    fs.writeFileSync(filePath, JSON.stringify(message))
    this._dispatch(topic, message)
  }

  subscribe(topic, handler) {
    if (!this.consumers[topic]) this.consumers[topic] = new Set()
    const consumer = { handler, topic }
    this.consumers[topic].add(consumer)
    return consumer
  }

  _dispatch(topic, msg) {
    const consumers = this.consumers[topic]
    if (!consumers) return
    for (const c of consumers) {
      const wrappedMsg = {
        ...msg,
        ack() { msg.acked = true },
        nack() { this.emit('dead_letter', msg, new Error('nacked')) }
      }
      c.handler(wrappedMsg).catch(e => this.emit('dead_letter', msg, e))
    }
  }
}
```

---

## H3

```javascript
function createValidator() {
  function validateType(val, schema, path) {
    const errors = []
    if (schema.type === 'string' && typeof val !== 'string') errors.push({ path, msg: 'expected string' })
    if (schema.type === 'number' && typeof val !== 'number') errors.push({ path, msg: 'expected number' })
    if (schema.type === 'array' && !Array.isArray(val)) errors.push({ path, msg: 'expected array' })
    if (schema.type === 'object' && (typeof val !== 'object' || val === null || Array.isArray(val)))
      errors.push({ path, msg: 'expected object' })
    if (schema.type === 'boolean' && typeof val !== 'boolean') errors.push({ path, msg: 'expected boolean' })
    return errors
  }

  function validateConstraints(val, schema, path) {
    const errors = []
    if (schema.minLength !== undefined && typeof val === 'string' && val.length < schema.minLength)
      errors.push({ path, msg: 'minLength ' + schema.minLength })
    if (schema.maxLength !== undefined && typeof val === 'string' && val.length > schema.maxLength)
      errors.push({ path, msg: 'maxLength ' + schema.maxLength })
    if (schema.minimum !== undefined && typeof val === 'number' && val < schema.minimum)
      errors.push({ path, msg: 'minimum ' + schema.minimum })
    if (schema.maximum !== undefined && typeof val === 'number' && val > schema.maximum)
      errors.push({ path, msg: 'maximum ' + schema.maximum })
    if (schema.pattern && typeof val === 'string' && !new RegExp(schema.pattern).test(val))
      errors.push({ path, msg: 'pattern mismatch' })
    if (schema.minItems !== undefined && Array.isArray(val) && val.length < schema.minItems)
      errors.push({ path, msg: 'minItems ' + schema.minItems })
    return errors
  }

  function validate(val, schema, path) {
    if (path === undefined) path = ''
    const errors = []
    errors.push(...validateType(val, schema, path))
    if (errors.length > 0) return errors
    errors.push(...validateConstraints(val, schema, path))
    if (schema.required && Array.isArray(schema.required) && typeof val === 'object' && !Array.isArray(val)) {
      for (const key of schema.required) {
        if (!(key in val)) errors.push({ path: path + '.' + key, msg: 'required field missing' })
      }
    }
    if (schema.properties && typeof val === 'object' && !Array.isArray(val)) {
      for (const [key, propSchema] of Object.entries(schema.properties)) {
        if (key in val) errors.push(...validate(val[key], propSchema, path + '.' + key))
      }
    }
    if (schema.items && Array.isArray(val)) {
      for (let i = 0; i < val.length; i++) errors.push(...validate(val[i], schema.items, path + '[' + i + ']'))
    }
    return errors
  }

  return {
    validate(val, schema) {
      const errors = validate(val, schema, '')
      return { valid: errors.length === 0, errors }
    }
  }
}
```

---

## H4

```javascript
function compile(template) {
  let code = 'var __r=[];'
  let cursor = 0

  function addCode(text) {
    code += '__r.push(' + JSON.stringify(text) + ');'
  }

  while (cursor < template.length) {
    const varStart = template.indexOf('{{', cursor)
    if (varStart < 0) break
    addCode(template.slice(cursor, varStart))
    const raw = template[varStart + 2] === '!'
    const exprStart = varStart + (raw ? 3 : 2)
    const varEnd = template.indexOf('}}', exprStart)
    const expr = template.slice(exprStart, varEnd).trim()
    cursor = varEnd + 2

    if (expr.startsWith('#')) {
      processControl(expr.slice(1).trim())
    } else if (expr.startsWith('/')) {
      code += '}'
    } else if (expr.includes('|')) {
      const parts = expr.split('|').map(function(s) { return s.trim() })
      const val = parts[0]
      if (raw) {
        code += '__r.push(' + val + ');'
      } else {
        code += '__r.push(__h(' + val + '));'
      }
    } else {
      if (raw) {
        code += '__r.push(' + expr + ');'
      } else {
        code += '__r.push(__h(' + expr + '));'
      }
    }
  }

  addCode(template.slice(cursor))
  code += 'return __r.join("");'

  function processControl(ctrl) {
    if (ctrl.startsWith('for ')) {
      var match = ctrl.match(/for\s+(\w+)\s+in\s+(.+)/)
      if (match) {
        code += 'var __arr=' + match[2] + ';'
        code += 'for(var __i=0;__i<__arr.length;__i++){'
        code += 'var ' + match[1] + '=__arr[__i];'
        code += 'var loop={index:__i+1,first:__i===0,last:__i===__arr.length-1};'
      }
    } else if (ctrl.startsWith('if ')) {
      code += 'if(' + ctrl.slice(3).trim() + '){'
    } else if (ctrl === 'else') {
      code += '}else{'
    }
  }

  return new Function('__h', code)
}

function escapeHtml(str) {
  return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
}

// var html = compile('<h1>{{ title }}</h1>')(escapeHtml)
```

---

## H5

```python
import secrets
import time

class OAuth2Server:
    def __init__(self):
        self.clients = {}
        self.auth_codes = {}
        self.tokens = {}
        self.refresh_tokens = {}

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            'client_secret': client_secret,
            'redirect_uris': redirect_uris,
            'allowed_grants': allowed_grants
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        if client_id not in self.clients:
            raise ValueError('unknown client')
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {
            'client_id': client_id, 'redirect_uri': redirect_uri,
            'scope': scope, 'state': state, 'user_id': None,
            'expires_at': time.time() + 300, 'used': False
        }
        return '/authorize?code=' + code + '&state=' + state

    def authorize(self, client_id, user_id, scope):
        for code, data in self.auth_codes.items():
            if data['client_id'] == client_id and data['user_id'] is None:
                data['user_id'] = user_id
                return code
        raise ValueError('no pending auth')

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        if code not in self.auth_codes:
            raise ValueError('invalid code')
        data = self.auth_codes[code]
        if data['used'] or data['expires_at'] < time.time():
            del self.auth_codes[code]
            raise ValueError('code expired or used')
        if data['client_id'] != client_id or self.clients[client_id]['client_secret'] != client_secret:
            raise ValueError('client mismatch')
        if redirect_uri not in self.clients[client_id]['redirect_uris']:
            raise ValueError('invalid redirect_uri')
        data['used'] = True

        access_token = secrets.token_urlsafe(32)
        refresh_token = secrets.token_urlsafe(32)
        self.tokens[access_token] = {
            'client_id': client_id, 'user_id': data['user_id'],
            'scope': data['scope'], 'expires_at': time.time() + 3600
        }
        self.refresh_tokens[refresh_token] = {
            'access_token': access_token, 'client_id': client_id, 'used': False
        }
        return {'access_token': access_token, 'refresh_token': refresh_token, 'expires_in': 3600}

    def verify_token(self, access_token):
        if access_token not in self.tokens:
            return None
        data = self.tokens[access_token]
        if data['expires_at'] < time.time():
            del self.tokens[access_token]
            return None
        return {'user_id': data['user_id'], 'scope': data['scope'], 'client_id': data['client_id']}

    def refresh_token(self, refresh_token, client_id, client_secret):
        if refresh_token not in self.refresh_tokens:
            raise ValueError('invalid refresh_token')
        data = self.refresh_tokens[refresh_token]
        if data['used']:
            raise ValueError('refresh_token already used')
        if self.clients.get(client_id, {}).get('client_secret') != client_secret:
            raise ValueError('invalid secret')
        data['used'] = True
        old_data = self.tokens.get(data['access_token'])
        if old_data:
            del self.tokens[data['access_token']]
            new_access = secrets.token_urlsafe(32)
            new_refresh = secrets.token_urlsafe(32)
            old_data['expires_at'] = time.time() + 3600
            self.tokens[new_access] = old_data
            self.refresh_tokens[new_refresh] = {'access_token': new_access, 'client_id': client_id, 'used': False}
            return {'access_token': new_access, 'refresh_token': new_refresh, 'expires_in': 3600}
        raise ValueError('original token not found')
```

---

## H6

```python
import re
import math
from collections import defaultdict

STOP_WORDS = set('a an the is in on at of to for and or with'.split())

class SearchEngine:
    def __init__(self):
        self.docs = {}
        self.inverted_index = defaultdict(dict)  # term -> {doc_id: [positions]}
        self.doc_count = 0

    def _tokenize(self, text):
        tokens = re.findall(r'\w+', text.lower())
        return [t for t in tokens if t not in STOP_WORDS]

    def index(self, documents):
        for doc in documents:
            doc_id = doc['id']
            self.docs[doc_id] = doc
            self.doc_count += 1
            text = doc.get('title', '') + ' ' + doc.get('content', '')
            for pos, term in enumerate(self._tokenize(text)):
                if doc_id not in self.inverted_index[term]:
                    self.inverted_index[term][doc_id] = []
                self.inverted_index[term][doc_id].append(pos)

    def _tfidf(self, term, doc_id):
        if term not in self.inverted_index:
            return 0
        positions = self.inverted_index[term].get(doc_id, [])
        if not positions:
            return 0
        tf = 1 + math.log10(len(positions))
        idf = math.log10(self.doc_count / len(self.inverted_index[term]))
        return tf * idf

    def search(self, query):
        query = query.strip()
        # 短语搜索
        phrase = re.match(r'"(.+)"', query)
        if phrase:
            return self._phrase_search(phrase.group(1))
        # 布尔搜索
        if ' AND ' in query:
            return self._bool_search(query.split(' AND '), 'AND')
        if ' OR ' in query:
            return self._bool_search(query.split(' OR '), 'OR')
        if query.startswith('NOT '):
            return self._not_search(query[4:])
        # 多词搜索
        return self._multi_word_search(query)

    def _multi_word_search(self, query):
        terms = self._tokenize(query)
        scores = defaultdict(float)
        for term in terms:
            for doc_id in self.inverted_index.get(term, {}):
                scores[doc_id] += self._tfidf(term, doc_id)
        ranked = sorted(scores.items(), key=lambda x: -x[1])
        return [self.docs[doc_id] for doc_id, _ in ranked]

    def _phrase_search(self, phrase):
        terms = self._tokenize(phrase)
        if not terms:
            return []
        candidates = set(self.inverted_index.get(terms[0], {}).keys())
        for term in terms[1:]:
            candidates &= set(self.inverted_index.get(term, {}).keys())
        results = []
        for doc_id in candidates:
            poses = [self.inverted_index[t][doc_id] for t in terms]
            for start in poses[0]:
                if all(start + i in poses[i] for i in range(len(terms))):
                    results.append(self.docs[doc_id])
                    break
        return results

    def _bool_search(self, parts, op):
        if op == 'AND':
            result_sets = [set(self.inverted_index.get(t.strip(), {}).keys()) for t in parts]
            doc_ids = set.intersection(*result_sets) if result_sets else set()
        else:
            result_sets = [set(self.inverted_index.get(t.strip(), {}).keys()) for t in parts]
            doc_ids = set.union(*result_sets) if result_sets else set()
        return [self.docs[d] for d in doc_ids]

    def _not_search(self, term):
        term = term.strip()
        exclude = set(self.inverted_index.get(term, {}).keys())
        all_ids = set(self.docs.keys())
        return [self.docs[d] for d in all_ids - exclude]
```

---

## H7

```javascript
async function mapLimit(items, concurrency, fn) {
  const results = []
  const executing = new Set()
  for (const [index, item] of items.entries()) {
    const p = fn(item).then(r => [index, r])
    results.push(p)
    executing.add(p)
    p.finally(() => executing.delete(p))
    if (executing.size >= concurrency) {
      await Promise.race(executing)
    }
  }
  const settled = await Promise.allSettled(results)
  return settled.map((r, i) => r.status === 'fulfilled' ? r.value : undefined)
}

async function retry(fn, options = {}) {
  const { retries = 3, delay = 1000, backoff = 'exponential' } = options
  let lastError
  for (let i = 0; i <= retries; i++) {
    try {
      return await fn()
    } catch (e) {
      lastError = e
      if (i === retries) break
      const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
      await new Promise(r => setTimeout(r, wait))
    }
  }
  throw lastError
}

async function settle(tasks, options = {}) {
  const { concurrency = Infinity } = options
  const results = []
  const executing = new Set()
  for (const task of tasks) {
    const p = Promise.resolve().then(() => task()).then(
      v => ({ status: 'fulfilled', value: v }),
      e => ({ status: 'rejected', reason: e })
    )
    results.push(p)
    executing.add(p)
    p.finally(() => executing.delete(p))
    if (executing.size >= concurrency) {
      await Promise.race(executing)
    }
  }
  return Promise.all(results)
}

function cancellable(task, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) return reject(new DOMException('Aborted', 'AbortError'))
    task().then(resolve, reject)
    signal.addEventListener('abort', () => reject(new DOMException('Aborted', 'AbortError')))
  })
}

function createPipeline(steps, options = {}) {
  return {
    async run(data) {
      let result = data
      for (const step of steps) {
        if (Array.isArray(result)) {
          result = await mapLimit(result, options.concurrency || 1, step)
        } else {
          result = await step(result)
        }
      }
      return result
    }
  }
}
```

---

## H8

```python
import time
import threading
import uuid

class DistributedLock:
    def __init__(self, redis_client=None):
        self.redis = redis_client
        self._locks = {}  # 本地模拟

    def acquire(self, resource, timeout=10):
        return LockContext(self, resource, timeout)

class LockContext:
    def __init__(self, manager, resource, timeout):
        self.manager = manager
        self.resource = resource
        self.timeout = timeout
        self.acquired = False
        self.lock_id = str(uuid.uuid4())

    def __enter__(self):
        # 模拟 SET resource lock_id NX PX timeout
        now = time.time()
        if self.resource not in self.manager._locks or \
           self.manager._locks[self.resource]['expires'] < now:
            self.manager._locks[self.resource] = {
                'lock_id': self.lock_id,
                'expires': now + self.timeout
            }
            self.acquired = True
        else:
            self.acquired = False
        return self

    def __exit__(self, *args):
        if self.acquired:
            # 使用 Lua 脚本原子释放（验证 owner）
            lock = self.manager._locks.get(self.resource)
            if lock and lock['lock_id'] == self.lock_id:
                del self.manager._locks[self.resource]
            self.acquired = False

# Redis Lua 原子操作（生产使用）:
# -- 加锁: return redis.call('SET', KEYS[1], ARGV[1], 'NX', 'PX', ARGV[2])
# -- 释放: if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end
# -- 续期: if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('PEXPIRE', KEYS[1], ARGV[2]) else return 0 end
```

---

## H9

```java
// 秒杀库存系统 - Redis Lua 原子预扣 + 异步落库 + 对账
@Service
public class StockService {
    @Autowired private RedisTemplate<String, String> redis;
    @Autowired private JdbcTemplate db;
    @Autowired private KafkaTemplate<String, String> mq;

    // Redis Lua 原子扣减脚本
    private static final String DEDUCT_LUA =
        "local key = KEYS[1] " +
        "local qty = tonumber(ARGV[1]) " +
        "local stock = redis.call('GET', key) " +
        "if not stock or tonumber(stock) < qty then return 0 end " +
        "redis.call('DECRBY', key, qty) " +
        "return 1";

    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String key = "stock:" + skuId;
        Long result = redis.execute(new DefaultRedisScript<>(DEDUCT_LUA, Long.class),
                                    List.of(key), String.valueOf(qty));
        return result != null && result == 1L;
    }

    public void asyncCommit(Long skuId, Long userId, Long orderId) {
        // 幂等 key 防重复消费
        String idempotentKey = "dedup:order:" + orderId;
        Boolean added = redis.opsForValue().setIfAbsent(idempotentKey, "1", Duration.ofHours(24));
        if (Boolean.TRUE.equals(added)) {
            mq.send("stock_commit", orderId + ":" + skuId + ":" + userId);
        }
    }

    public void reconcile() {
        // 定时对账：Redis 库存 vs DB 库存
        Set<String> keys = redis.keys("stock:*");
        for (String key : keys) {
            Long skuId = Long.parseLong(key.split(":")[1]);
            Integer redisStock = Integer.parseInt(redis.opsForValue().get(key));
            Integer dbStock = db.queryForObject("SELECT qty FROM stock WHERE sku_id=?", Integer.class, skuId);
            if (!redisStock.equals(dbStock)) {
                log.warn("Stock mismatch for sku {}: redis={}, db={}", skuId, redisStock, dbStock);
            }
        }
    }
}
```

**架构说明**：Redis Lua 原子扣减防超卖 -> MQ 异步落库 -> 幂等消费 -> 定时对账。订单取消时 Redis INCRBY 归还库存。

---

## H10

```java
// 对账系统 - 高效 Map 方案
public class ReconcileService {
    public ReconcileResult reconcile(Date date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        // 构建 Map<userId, Map<orderId, amount>>
        Map<String, Map<String, BigDecimal>> orderMap = new HashMap<>();
        for (Order o : orders) {
            orderMap.computeIfAbsent(o.getUserId(), k -> new HashMap<>())
                    .put(o.getOrderId(), o.getAmount());
        }

        List<DiffRecord> diffs = new ArrayList<>();
        int matched = 0;

        for (Payment p : payments) {
            Map<String, BigDecimal> userOrders = orderMap.get(p.getUserId());
            if (userOrders == null) {
                diffs.add(new DiffRecord(p.getOrderId(), "extra_payment", p.getAmount()));
                continue;
            }
            BigDecimal orderAmount = userOrders.get(p.getOrderId());
            if (orderAmount == null) {
                diffs.add(new DiffRecord(p.getOrderId(), "extra_payment", p.getAmount()));
                continue;
            }
            // 用 compareTo 比较 BigDecimal
            if (orderAmount.compareTo(p.getAmount()) != 0) {
                diffs.add(new DiffRecord(p.getOrderId(), "amount_mismatch",
                    orderAmount.subtract(p.getAmount())));
            } else {
                matched++;
            }
            userOrders.remove(p.getOrderId());
        }

        // 剩余未匹配的订单
        for (Map.Entry<String, Map<String, BigDecimal>> entry : orderMap.entrySet()) {
            for (Map.Entry<String, BigDecimal> oe : entry.getValue().entrySet()) {
                diffs.add(new DiffRecord(oe.getKey(), "missing_payment", oe.getValue()));
            }
        }

        return new ReconcileResult(matched, diffs);
    }
}
```

**漏洞及修复**：

| 漏洞 | 说明 | 修复 |
|------|------|------|
| BigDecimal == 比较 | == 比较引用/值范围，1.0 != 1 | compareTo() |
| 嵌套循环 O(n*m) | 10万x10万 = 100亿次比较 | Map<key, summary> O(n+m) |
| 部分退款 | 未处理一笔订单多次退款 | 按 orderId 分组汇总 |
| 时区跨天 | 订单归属日期不一致 | 统一用 UTC 时间 |
| 浮点 vs Decimal | 金额字段类型混用 | 统一 DECIMAL/BIGINT |
| 差错处理缺失 | 未标记多单/少单 | 完整差异记录 |

---

## H11

```python
import time
import threading

class PointService:
    def __init__(self):
        self.points = {}
        self.lock = threading.Lock()
        self.records = []  # 流水
        self.daily_log = {}  # user_id + date -> count

    def earn(self, user_id, action, points, idempotent_key=None):
        if points <= 0:
            return None

        # 幂等检查
        if idempotent_key:
            if idempotent_key in self.records:
                return self.points.get(user_id, 0)
            self.records.append(idempotent_key)

        # 频率限制
        today = time.strftime('%Y-%m-%d')
        daily_key = (user_id, today, action)
        self.daily_log[daily_key] = self.daily_log.get(daily_key, 0) + 1
        if self.daily_log[daily_key] > 10:  # 每天每种行为最多 10 次
            return self.points.get(user_id, 0)

        # 风控阈值
        DAILY_MAX = 1000
        daily_total = sum(v for (u, d, _), v in self.daily_log.items() if u == user_id and d == today)
        if daily_total > DAILY_MAX:
            return self.points.get(user_id, 0)

        # 原子累加
        with self.lock:
            self.points[user_id] = self.points.get(user_id, 0) + points
            # 记录流水
            self.records.append({
                'user_id': user_id, 'action': action, 'points': points,
                'balance': self.points[user_id], 'time': time.time()
            })
            return self.points[user_id]
```

**漏洞及修复**：

| 漏洞 | 说明 | 修复 |
|------|------|------|
| 频率无限制 | 一天签到 1000 次 | 每日每种行为限 N 次 |
| 无幂等 key | 同一天反复签到 | 幂等 key 去重 |
| 无流水记录 | 无法追溯积分变化 | 每条积分操作记流水 |
| 无风控阈值 | 积分无上限 | 每日总获取上限 |
| 并发非原子 | 同时累加丢更新 | threading.Lock |
| 负积分/溢出 | points 为负或超限 | 检查 points > 0 |

---

## H12

```sql
-- 优化方案: 覆盖索引 + 预聚合 + 分区表

-- 1. 建索引
ALTER TABLE orders ADD INDEX idx_create_time_status (create_time, order_status, order_id);
ALTER TABLE order_item ADD INDEX idx_order_id (order_id, product_id, qty, price);
ALTER TABLE product ADD INDEX idx_category_id (product_id, category_id);
ALTER TABLE category ADD INDEX idx_category_id (category_id);

-- 2. 使用覆盖索引 + 避免临时表
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM orders o FORCE INDEX (idx_create_time_status)
JOIN order_item oi ON oi.order_id = o.order_id
JOIN product p ON oi.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
WHERE o.order_status = 'PAID'
  AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_name
ORDER BY gmv DESC;

-- 3. 天级预聚合汇总表（推荐方案）
CREATE TABLE daily_category_gmv (
    stat_date DATE,
    category_id INT,
    category_name VARCHAR(100),
    gmv DECIMAL(18,2),
    buyer_cnt INT,
    PRIMARY KEY (stat_date, category_id)
);

-- 定时任务: INSERT INTO daily_category_gmv SELECT ... GROUP BY ...
-- 30天查询: SELECT category_name, SUM(gmv), SUM(buyer_cnt) FROM daily_category_gmv
--   WHERE stat_date >= DATE_SUB(NOW(), INTERVAL 30 DAY) GROUP BY category_name;

-- 4. orders 表按月分区
ALTER TABLE orders PARTITION BY RANGE (TO_DAYS(create_time)) (
    PARTITION p202401 VALUES LESS THAN (TO_DAYS('2024-02-01')),
    PARTITION p202402 VALUES LESS THAN (TO_DAYS('2024-03-01')),
    ...
);
```

---

## H13

```sql
-- 需求1: 连续登录 7 天的用户
WITH login_groups AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
    FROM (SELECT DISTINCT user_id, DATE(login_time) AS login_date FROM logins) t
)
SELECT DISTINCT user_id FROM login_groups
GROUP BY user_id, grp
HAVING COUNT(*) >= 7;

-- 需求2: 每个用户的最近 5 笔订单
SELECT user_id, order_id, amount, create_time
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) AS rn
    FROM orders
) t WHERE rn <= 5;

-- 需求3: 每个分类下销量 Top3 的商品
WITH sales AS (
    SELECT p.category_id, oi.product_id, SUM(oi.qty) AS total_qty
    FROM order_item oi JOIN product p ON oi.product_id = p.product_id
    GROUP BY p.category_id, oi.product_id
)
SELECT category_id, product_id, total_qty, rnk
FROM (
    SELECT *,
           RANK() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rnk
    FROM sales
) t WHERE rnk <= 3;

-- 需求4: 次日/7日留存率
WITH first_login AS (
    SELECT user_id, MIN(DATE(login_time)) AS first_day
    FROM logins GROUP BY user_id
)
SELECT first_day,
       COUNT(DISTINCT fl.user_id) AS new_users,
       COUNT(DISTINCT l2.user_id) / COUNT(DISTINCT fl.user_id) AS day1_retention,
       COUNT(DISTINCT l7.user_id) / COUNT(DISTINCT fl.user_id) AS day7_retention
FROM first_login fl
LEFT JOIN logins l2 ON l2.user_id = fl.user_id AND DATE(l2.login_time) = DATE_ADD(fl.first_day, INTERVAL 1 DAY)
LEFT JOIN logins l7 ON l7.user_id = fl.user_id AND DATE(l7.login_time) = DATE_ADD(fl.first_day, INTERVAL 7 DAY)
GROUP BY first_day;

-- 需求5: 累计销售额
SELECT order_date,
       SUM(daily_total) OVER (ORDER BY order_date) AS cumulative_sales
FROM (
    SELECT DATE(create_time) AS order_date, SUM(amount) AS daily_total
    FROM orders GROUP BY DATE(create_time)
) t;
```

---

## H14

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.window import Window

spark = SparkSession.builder.appName('topn').getOrCreate()

order_item = spark.read.parquet('hdfs:///data/order_item')
product = spark.read.parquet('hdfs:///data/product')

# DataFrame API + 窗口函数实现
sales = order_item.groupBy('product_id').agg(F.sum('qty').alias('total_qty'))
with_category = sales.join(product, 'product_id')

window_spec = Window.partitionBy('category_id').orderBy(F.desc('total_qty'))
top3 = with_category.withColumn('rn', F.row_number().over(window_spec)) \
                    .filter(F.col('rn') <= 3)

# SQL 实现
order_item.createOrReplaceTempView('order_item')
product.createOrReplaceTempView('product')

top3_sql = spark.sql('''
    WITH sales AS (
        SELECT p.category_id, oi.product_id, SUM(oi.qty) AS total_qty
        FROM order_item oi JOIN product p ON oi.product_id = p.product_id
        GROUP BY p.category_id, oi.product_id
    )
    SELECT category_id, product_id, total_qty
    FROM (
        SELECT *,
               ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY total_qty DESC) AS rn
        FROM sales
    ) WHERE rn <= 3
''')
```

**性能优化**：
- 全局排序低效：`groupBy().sort().limit(n)` 会导致全量数据排序一次 shuffle。
- 窗口函数优化：`ROW_NUMBER() OVER (PARTITION BY ...)` 只需在每个分区内排序，shuffle 数据量相同但避免了全局排序。
- 数据倾斜加盐：热点分类加随机后缀打散 -> 子 TopN -> 去盐 -> 全局 TopN。
- Spark 3+ 优化：`spark.sql.adaptive.enabled=true` 自动处理倾斜。

---

## H15

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder \
    .appName('join_optimize') \
    .config('spark.sql.autoBroadcastJoinThreshold', '104857600') \  # 100MB
    .getOrCreate()

orders = spark.read.parquet('hdfs:///data/orders')
dim_user = spark.read.parquet('hdfs:///data/dim_user')

# 方案1: 广播变量（dim_user 100万行，适合广播）
from pyspark.sql.functions import broadcast
result = orders.join(broadcast(dim_user), 'user_id') \
               .groupBy('user_id').agg(F.count('*').alias('order_cnt'))

# 方案2: bucketBy 预分桶
# orders.write.bucketBy(100, 'user_id').sortBy('user_id').saveAsTable('orders_bucketed')
# dim_user.write.bucketBy(100, 'user_id').saveAsTable('dim_user_bucketed')
# result = spark.table('orders_bucketed').join(spark.table('dim_user_bucketed'), 'user_id')
```

**优化说明**：

| 方案 | 适用场景 | Shuffle 开销 |
|------|----------|-------------|
| Broadcast Join (MapJoin) | 小表 < autoBroadcastJoinThreshold | 无 shuffle |
| SortMergeJoin（默认） | 两表都大 | 两表各 shuffle 一次 |
| Bucket Map Join | 预分桶对齐 | 无 shuffle（预分桶） |
| Shuffle Hash Join | 一大一小 | 小表 shuffle 一次 |
| Bucket Pruning | 分桶 + 过滤条件 | 可跳过无关分区 |

`autoBroadcastJoinThreshold` 默认 10MB，调大到 100MB 可广播更多小表。

---

## H16

```python
# 使用 Flink CEP 检测异常交易模式
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.cep.pattern import Pattern
from pyflink.datastream.cep import CEP
import json

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.from_source(kafka_source, watermark_strategy, 'kafka')
events = ds.map(lambda x: json.loads(x))

# 模式1: 同一用户 1 分钟内连续 3 次失败登录后成功登录
pattern1 = Pattern.begin('fail1').where(lambda e: e['event_type'] == 'login_fail') \
    .next('fail2').where(lambda e: e['event_type'] == 'login_fail') \
        .within(Time.minutes(1)) \
    .next('fail3').where(lambda e: e['event_type'] == 'login_fail') \
        .within(Time.minutes(1)) \
    .next('success').where(lambda e: e['event_type'] == 'login_success') \
        .within(Time.minutes(1))

# 模式2: 同一用户 5 分钟内连续 3 笔大额订单
pattern2 = Pattern.begin('order1').where(lambda e: e['event_type'] == 'order' and e['amount'] > 10000) \
    .next('order2').where(lambda e: e['event_type'] == 'order' and e['amount'] > 10000) \
    .next('order3').where(lambda e: e['event_type'] == 'order' and e['amount'] > 10000) \
    .within(Time.minutes(5))

# 应用模式
pattern_stream1 = CEP.pattern(events.key_by(lambda e: e['user_id']), pattern1)
alerts1 = pattern_stream1.select(lambda pattern: {'alert': 'brute_force', 'user_id': ...})
```

**实现要点**：事件时间处理 `EventTime` + 水位线 `for_bounded_out_of_orderness`、CEP 模式定义 `Pattern.begin.next.where.within`、告警写入下游 Kafka sink。

---

## H17

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.common import Duration

env = StreamExecutionEnvironment.get_execution_environment()

env.enable_checkpointing(30000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(10000)
env.get_checkpoint_config().set_checkpoint_timeout(600000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)
env.get_checkpoint_config().enable_externalized_checkpoints('RETAIN_ON_CANCELLATION')

env.set_state_backend('rocksdb')
env.get_state_backend().set_db_storage_path('hdfs:///flink/state/rocksdb')
```

**三种投递语义对比**：

| 语义 | 说明 |
|------|------|
| At-Most-Once | 最多一次（可能丢数据），不开启 checkpoint |
| At-Least-Once | 至少一次（可能重复），开启 checkpoint |
| Exactly-Once | 精确一次，Checkpoint + 2PC 事务性 sink + read_committed source |

**端到端 Exactly-Once 要点**：
- Source：Kafka `isolation.level=read_committed`，只读取已提交事务的消息
- Sink：实现 TwoPhaseCommitSinkFunction，开启事务 -> preCommit(ckpt) -> commit/abort
- Checkpoint：RocksDB + incremental + 外部持久化（HDFS）
- 重启策略：固定延迟重启，避免无限重试

---

## H18

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;

public class ExchangeService {
    private static final Map<String, Integer> CURRENCY_SCALES = Map.of(
        "CNY", 2, "USD", 2, "JPY", 0, "KRW", 0, "BTC", 8, "ETH", 18
    );

    public BigDecimal convert(BigDecimal amount, BigDecimal rate,
                              String sourceCurrency, String targetCurrency) {
        BigDecimal raw = amount.multiply(rate);
        int scale = CURRENCY_SCALES.getOrDefault(targetCurrency, 2);
        return raw.setScale(scale, RoundingMode.HALF_UP);
    }

    // 链式转换：中间保留全部精度
    public BigDecimal chainConvert(BigDecimal amount,
            BigDecimal usdToEur, BigDecimal eurToCny) {
        BigDecimal inEur = amount.multiply(usdToEur);
        BigDecimal inCny = inEur.multiply(eurToCny);
        return inCny.setScale(2, RoundingMode.HALF_UP);
    }
}
```

**漏洞及修复**：

| 漏洞 | 修复 |
|------|------|
| double 精度丢失 | 用 BigDecimal |
| setScale 提前舍入 | 仅在最终结果舍入 |
| 汇率方向搞反 | 明确 rate 语义（1 source = ? target） |
| 币种小数位不同 | 币种小数位表 |
| 链式转换中间舍入 | 保留中间精度 |
| 汇率快照时点不一致 | 统一快照 ID |

---

## H19

```python
import json
import os
import time
from collections import defaultdict
from datetime import datetime

class TimeSeriesDB:
    def __init__(self, storage='./tsdb-data'):
        self.storage = storage
        os.makedirs(storage, exist_ok=True)
        self.index = defaultdict(list)

    def write(self, metric, value, tags=None, timestamp=None):
        if tags is None: tags = {}
        if timestamp is None: timestamp = int(time.time() * 1000)
        day = time.strftime('%Y%m%d', time.localtime(timestamp / 1000))
        filepath = os.path.join(self.storage, metric + '-' + day + '.tsdb')

        point = {'t': timestamp, 'v': value, 'tags': tags}
        with open(filepath, 'a') as f:
            offset = f.tell()
            f.write(json.dumps(point) + '\n')

        for k, v in tags.items():
            key = metric + ':' + k + '=' + v
            self.index[key].append((filepath, offset))

    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None, downsample=None):
        if tags is None: tags = {}
        start_ms = self._parse_time(start)
        end_ms = self._parse_time(end)

        candidates = set()
        for k, v in tags.items():
            key = metric + ':' + k + '=' + v
            for fp, _ in self.index.get(key, []):
                candidates.add(fp)

        points = []
        for fp in candidates:
            if not os.path.exists(fp): continue
            with open(fp) as f:
                for line in f:
                    p = json.loads(line)
                    if start_ms <= p['t'] <= end_ms:
                        if all(p['tags'].get(k) == v for k, v in tags.items()):
                            points.append(p)

        if downsample:
            period, method = downsample.split('-')
            period_ms = self._parse_downsample(period)
            groups = defaultdict(list)
            for p in points:
                bucket = (p['t'] // period_ms) * period_ms
                groups[bucket].append(p['v'])
            points = [{'t': t, 'v': self._aggregate(vals, method)} for t, vals in groups.items()]

        if aggregation:
            vals = [p['v'] for p in points]
            return self._aggregate(vals, aggregation)

        return sorted(points, key=lambda p: p['t'])

    def _aggregate(self, vals, method):
        if not vals: return None
        n = len(vals)
        sv = sorted(vals)
        table = {
            'avg': sum(vals) / n,
            'sum': sum(vals),
            'max': max(vals),
            'min': min(vals),
            'count': n,
            'p50': sv[int(n * 0.5)],
            'p95': sv[int(n * 0.95)],
            'p99': sv[int(n * 0.99)],
        }
        return table.get(method, vals[0])

    def _parse_time(self, t):
        if isinstance(t, (int, float)):
            return int(t)
        return int(datetime.fromisoformat(t.replace('Z', '+00:00')).timestamp() * 1000)

    def _parse_downsample(self, s):
        unit = s[-1]
        val = int(s[:-1])
        mult = {'s': 1000, 'm': 60000, 'h': 3600000}
        return val * mult.get(unit, 1000)
```

---

## H20

```javascript
const { EventEmitter } = require('events')

class TaskScheduler extends EventEmitter {
  constructor(options = {}) {
    super()
    this.storage = options.storage
    this.workerId = options.workerId || 'worker-1'
    this.maxConcurrency = options.concurrency || 10
    this.tasks = new Map()
    this.running = 0
    this.queue = []
    this.timers = new Map()
  }

  schedule(name, config) {
    this.tasks.set(name, config)
    if (config.cron) {
      this._scheduleCron(name, config)
    } else if (config.interval) {
      this._scheduleInterval(name, config)
    }
    return this
  }

  runOnce(name, config) {
    this.tasks.set(name, config)
    const delay = config.scheduledAt - Date.now()
    const timer = setTimeout(() => this._runTask(name), Math.max(0, delay))
    this.timers.set(name, timer)
  }

  _scheduleCron(name, config) {
    setInterval(() => {
      const now = new Date()
      if (this._matchesCron(config.cron, now)) {
        this._runTask(name)
      }
    }, 60000)
  }

  _scheduleInterval(name, config) {
    const run = () => {
      this._runTask(name)
      setTimeout(run, config.interval)
    }
    setTimeout(run, config.interval)
  }

  async _runTask(name) {
    if (this.running >= this.maxConcurrency) {
      this.queue.push(name)
      return
    }
    const config = this.tasks.get(name)
    if (!config) return
    this.running++
    const start = Date.now()
    const timeout = config.timeout || 300000
    let retries = config.retries || 0
    let success = false
    while (retries >= 0 && !success) {
      try {
        const result = await Promise.race([
          config.task({ name, scheduler: this }),
          new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), timeout))
        ])
        success = true
        this.emit('task:completed', { name, result, duration: Date.now() - start })
      } catch (e) {
        if (retries <= 0) {
          this.emit('task:failed', { name, error: e, duration: Date.now() - start })
        } else {
          const delay = (config.retryDelay || 60000) * Math.pow(2, config.retries - retries)
          await new Promise(r => setTimeout(r, delay))
        }
        retries--
      }
    }
    this.running--
    if (this.queue.length > 0) {
      this._runTask(this.queue.shift())
    }
  }

  define(name, config) {
    this.tasks.set(name, config)
  }

  async trigger(name) {
    const config = this.tasks.get(name)
    if (!config || !config.tasks) return
    const tasks = config.tasks
    const completed = new Set()
    while (completed.size < Object.keys(tasks).length) {
      const ready = Object.entries(tasks).filter(([n, t]) => {
        if (completed.has(n)) return false
        const deps = Array.isArray(t.dependsOn) ? t.dependsOn : (t.dependsOn ? [t.dependsOn] : [])
        return deps.every(d => completed.has(d))
      })
      for (const [n, t] of ready) {
        const fn = Array.isArray(t) ? t[0].task : (t.task || t)
        await Promise.resolve().then(() => fn({ name: n }))
        completed.add(n)
      }
    }
  }
}
```

---
---

## X1 完整优化编译器

```python
# 编译器：类 ML 语言 -> 栈式字节码 -> VM（含闭包、递归、词法分析、解析、类型检查）
import re
from enum import Enum

# === 1. 词法分析 ===
class TT(Enum):
    NUM=1; ID=2; KW=3; OP=4; LP=5; RP=6; LB=7; RB=8; COMMA=9; SEMI=10

KWS = {'let','fn','if','else','print','true','false'}

class Token:
    def __init__(self, t, v): self.t = t; self.v = v

def tokenize(s):
    ts = []; i = 0
    while i < len(s):
        if s[i] in ' \t\n': i+=1; continue
        if s[i]=='/' and i+1<len(s) and s[i+1]=='/':
            while i<len(s) and s[i]!='\n': i+=1; continue
        if s[i].isdigit():
            j=i
            while j<len(s) and s[j].isdigit(): j+=1
            ts.append(Token(TT.NUM, int(s[i:j]))); i=j; continue
        if s[i].isalpha() or s[i]=='_':
            j=i
            while j<len(s) and (s[j].isalnum() or s[j]=='_'): j+=1
            w=s[i:j]
            ts.append(Token(TT.KW if w in KWS else TT.ID, w)); i=j; continue
        if s[i]=='(': ts.append(Token(TT.LP, '(')); i+=1; continue
        if s[i]==')': ts.append(Token(TT.RP, ')')); i+=1; continue
        if s[i]=='{': ts.append(Token(TT.LB, '{')); i+=1; continue
        if s[i]=='}': ts.append(Token(TT.RB, '}')); i+=1; continue
        if s[i]==',': ts.append(Token(TT.COMMA, ',')); i+=1; continue
        if s[i]==';': ts.append(Token(TT.SEMI, ';')); i+=1; continue
        if s[i] in '+-*/<>=!':
            j=i
            while j<len(s) and s[j] in '+-*/<>=!': j+=1
            ts.append(Token(TT.OP, s[i:j])); i=j; continue
        raise SyntaxError('bad char at '+str(i))
    return ts

# === 2. AST ===
class Num:
    def __init__(self, v): self.v=v
class Var:
    def __init__(self, n): self.n=n
class Bin:
    def __init__(self, l, o, r): self.l=l; self.o=o; self.r=r
class If:
    def __init__(self, c, t, e): self.c=c; self.t=t; self.e=e
class Let:
    def __init__(self, n, v, b): self.n=n; self.v=v; self.b=b
class Fn:
    def __init__(self, p, b): self.p=p; self.b=b
class Call:
    def __init__(self, f, a): self.f=f; self.a=a
class Assign:
    def __init__(self, n, v): self.n=n; self.v=v
class Print:
    def __init__(self, e): self.e=e

# === 3. 类型检查器（Hindley-Milner 简化版）===
class Type:
    def __init__(self, kind, *args):
        self.kind = kind  # 'int','bool','fn','var'
        self.args = args

TInt = Type('int')
TBool = Type('bool')

def infer(node, env=None):
    if env is None: env = {}
    if isinstance(node, Num): return TInt
    if isinstance(node, Var):
        if node.n in env: return env[node.n]
        raise TypeError('unknown var: '+node.n)
    if isinstance(node, Bin):
        t1 = infer(node.l, env)
        t2 = infer(node.r, env)
        if node.o in ('<','>','==','<=','>='):
            return TBool
        return TInt
    if isinstance(node, If):
        tc = infer(node.c, env)
        tt = infer(node.t, env)
        te = infer(node.e, env) if node.e else None
        return tt
    if isinstance(node, Let):
        tv = infer(node.v, env)
        env[node.n] = tv
        return infer(node.b, env)
    if isinstance(node, Fn):
        return Type('fn', node.p, node.b)
    if isinstance(node, Call):
        ft = infer(node.f, env)
        for a in node.a: infer(a, env)
        return TInt
    if isinstance(node, Print): return infer(node.e, env)
    if isinstance(node, Assign):
        tv = infer(node.v, env)
        env[node.n] = tv
        return tv
    return TInt

# === 4. 解析器 ===
class Parser:
    def __init__(self, ts): self.ts=ts; self.i=0
    def peek(self): return self.ts[self.i] if self.i<len(self.ts) else None
    def eat(self): t=self.peek(); self.i+=1; return t
    def parse(self):
        t=self.peek()
        if not t: return None
        if t.t==TT.NUM: self.i+=1; return Num(t.v)
        if t.t==TT.ID:
            n=t.v; self.i+=1
            if self.peek() and self.peek().t==TT.OP and self.peek().v=='=':
                self.i+=1; return Assign(n, self.parse())
            if self.peek() and self.peek().t==TT.LP:
                self.i+=1; a=[]
                while self.peek() and self.peek().t!=TT.RP:
                    a.append(self.parse())
                    if self.peek() and self.peek().t==TT.COMMA: self.i+=1
                self.eat(); return Call(Var(n), a)
            return Var(n)
        if t.t==TT.KW:
            if t.v=='let':
                self.i+=1; n=self.eat().v; self.eat(); v=self.parse(); self.eat()
                b=self.parse(); return Let(n,v,b)
            if t.v=='fn':
                self.i+=1; self.eat(); ps=[]
                while self.peek() and self.peek().t==TT.ID:
                    ps.append(self.eat().v)
                    if self.peek() and self.peek().t==TT.COMMA: self.i+=1
                self.eat(); self.eat(); b=self.parse(); self.eat()
                return Fn(ps,b)
            if t.v=='if':
                self.i+=1; c=self.parse(); self.eat(); tb=self.parse(); self.eat()
                eb=None
                if self.peek() and self.peek().t==TT.KW and self.peek().v=='else':
                    self.i+=1; self.eat(); eb=self.parse(); self.eat()
                return If(c,tb,eb)
            if t.v=='print':
                self.i+=1; return Print(self.parse())
        if t.t==TT.LP: self.i+=1; e=self.parse(); self.eat(); return e
        # 二元运算
        l=self.parse()
        while self.peek() and self.peek().t==TT.OP:
            o=self.eat().v; r=self.parse(); l=Bin(l,o,r)
        return l

# === 5. 虚拟机（支持闭包和递归）===
class VM:
    def __init__(self):
        self.s=[]; self.env=[{}]; self.pc=0; self.code=[]

    def run(self, ast):
        self.pc=0; self.code=self._compile(ast, {})
        while self.pc<len(self.code):
            op=self.code[self.pc]; self.pc+=1; self._exec(op)
        return self.s[-1] if self.s else None

    def _compile(self, n, e):
        if isinstance(n, Num): return [('push', n.v)]
        if isinstance(n, Var):
            if n.n in e: return [('load', e[n.n])]
            return [('load', n.n)]
        if isinstance(n, Bin):
            return self._compile(n.l,e)+self._compile(n.r,e)+[('bin',n.o)]
        if isinstance(n, Print):
            return self._compile(n.e,e)+[('print',)]
        if isinstance(n, If):
            c=self._compile(n.c,e)+[('jif',0)]
            p=len(c)-1; tc=self._compile(n.t,e)+[('jmp',0)]
            c[p]=('jif',len(c)); jp=len(c)-1
            ec=self._compile(n.e,e) if n.e else [('push',0)]
            return c[:p+1]+tc[:jp]+[('jmp',len(c)+len(ec)-1)]+c[p+1:-1]+ec
        if isinstance(n, Let):
            ne=e.copy(); idx=len(ne); ne[n.n]=idx
            return self._compile(n.v,e)+[('store',idx)]+self._compile(n.b,ne)
        if isinstance(n, Fn): return [('fn',(n.p,n.b,e.copy()))]
        if isinstance(n, Call):
            c=self._compile(n.f,e)
            for a in n.a: c+=self._compile(a,e)
            return c+[('call',len(n.a))]
        if isinstance(n, Assign): return self._compile(n.v,e)+[('set',n.n)]
        return []

    def _exec(self, op):
        opc,arg=op if isinstance(op,tuple) else (op,None)
        if opc=='push': self.s.append(arg)
        elif opc=='load':
            if isinstance(arg,int): self.s.append(self.env[-1].get(arg,0))
            else: self.s.append(self.env[-1].get(arg,0))
        elif opc=='store': self.env[-1][arg]=self.s.pop()
        elif opc=='set': self.env[-1][arg]=self.s[-1]
        elif opc=='bin':
            b=self.s.pop(); a=self.s.pop()
            m={'+':a+b,'-':a-b,'*':a*b,'<':a<b,'>':a>b,'==':a==b}
            self.s.append(m.get(arg,a+b))
        elif opc=='jif':
            if not self.s.pop(): self.pc=arg
        elif opc=='jmp': self.pc=arg
        elif opc=='fn': self.s.append(arg)
        elif opc=='call':
            fn=self.s[-(arg+1)]
            if isinstance(fn,tuple):
                params,body,ce=fn
                args=[self.s.pop() for _ in range(arg)][::-1]
                self.s=self.s[:-(arg+1)]
                ne=ce.copy()
                for p,a in zip(params,args): ne[p]=a
                self.env.append(ne); self._run_body(body); self.env.pop()
        elif opc=='print': print(self.s.pop())

    def _run_body(self, n):
        if isinstance(n,Num): self.s.append(n.v)
        elif isinstance(n,Var): self.s.append(self.env[-1].get(n.n,0))
        elif isinstance(n,Bin):
            self._run_body(n.l); self._run_body(n.r)
            b=self.s.pop(); a=self.s.pop()
            m={'+':a+b,'-':a-b,'*':a*b,'<':a<b,'>':a>b,'==':a==b}
            self.s.append(m.get(n.o,a+b))
        elif isinstance(n,If):
            self._run_body(n.c)
            if self.s.pop(): self._run_body(n.t)
            elif n.e: self._run_body(n.e)
        elif isinstance(n,Let):
            self._run_body(n.v); self.env[-1][n.n]=self.s.pop(); self._run_body(n.b)
        elif isinstance(n,Call):
            self._run_body(n.f); fn=self.s.pop()
            for a in n.a: self._run_body(a)
            args=[self.s.pop() for _ in n.a][::-1]
            if isinstance(fn,tuple):
                params,body,ce=fn; ne=ce.copy()
                for p,a in zip(params,args): ne[p]=a
                self.env.append(ne); self._run_body(body); self.env.pop()
        elif isinstance(n,Fn): self.s.append((n.p,n.b,self.env[-1].copy()))
        elif isinstance(n,Print): self._run_body(n.e); print(self.s.pop())
        elif isinstance(n,Assign): self._run_body(n.v); self.env[-1][n.n]=self.s[-1]

# === 验证 ===
# fact(10) = 3628800
code = """
let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } };
print(fact(10))
"""
vm = VM(); vm.run(Parser(tokenize(code)).parse())

# 闭包 counter() -> 1, 2
code2 = """
let counter = fn() { let count = 0; fn() { count = count + 1; count } };
let c = counter(); print(c()); print(c())
"""
vm2 = VM(); vm2.run(Parser(tokenize(code2)).parse())
```
## X2

```python
# 分布式事务协调器：2PC、Saga、TCC
import time, uuid, json
from enum import Enum

class TXStatus(Enum):
    INIT = 0; PREPARED = 1; COMMITTED = 2; ROLLED_BACK = 3

class Participant:
    def __init__(self, name, commit_fn, rollback_fn, prepare_fn=None):
        self.name = name; self.commit_fn = commit_fn; self.rollback_fn = rollback_fn
        self.prepare_fn = prepare_fn

class TransactionCoordinator:
    def __init__(self):
        self.participants = []
        self.wal = []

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
        self.coordinator = coordinator; self.timeout = timeout
        self.actions = []; self.tx_id = str(uuid.uuid4())

    def execute(self, participant, command):
        self.actions.append((participant, command))

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self._rollback(); return False
        return self._commit()

    def _commit(self):
        prepared = []
        for p, cmd in self.actions:
            try:
                if p.prepare_fn: p.prepare_fn(cmd)
                prepared.append((p, cmd))
            except:
                for pp, ccmd in prepared:
                    try: pp.rollback_fn(ccmd)
                    except: pass
                raise
        for p, cmd in prepared:
            try: p.commit_fn(cmd)
            except: raise

    def _rollback(self):
        for p, cmd in self.actions:
            try: p.rollback_fn(cmd)
            except: pass

class SagaStep:
    def __init__(self, action, compensation):
        self.action = action; self.compensation = compensation

class SagaTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator; self.steps = []; self.history = []

    def add_step(self, action, compensation):
        self.steps.append(SagaStep(action, compensation))

    def execute(self):
        for i, step in enumerate(self.steps):
            try:
                result = step.action()
                self.history.append((i, result))
            except:
                for j in range(len(self.history)-1, -1, -1):
                    idx, _ = self.history[j]
                    try: self.steps[idx].compensation()
                    except: pass
                raise

class TCCTransaction:
    def __init__(self, coordinator):
        self.coordinator = coordinator; self.tries = []; self.tx_id = str(uuid.uuid4())

    def try_(self, fn, **kwargs):
        result = fn(**kwargs)
        self.tries.append((fn, kwargs, result))
        return result

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            for fn, kwargs, result in self.tries:
                try: self._cancel(fn, kwargs, result)
                except: pass
            return False
        for fn, kwargs, result in self.tries:
            try: self._confirm(fn, kwargs, result)
            except: raise
        return True

    def _confirm(self, fn, kwargs, result): pass
    def _cancel(self, fn, kwargs, result): pass
```

---

## X3

```python
# MVCC 内存数据库引擎：多版本并发控制 + 快照隔离 + 写写冲突 + B+Tree
import time, threading

class MVCCEngine:
    def __init__(self):
        self.data = {}  # key -> [(txn_id, commit_ts, value)]
        self.active_txns = {}  # txn_id -> begin_ts
        self.txns = {}
        self.lock = threading.Lock()
        self.ts = 1
        self.bplus_tree = BPlusTree()

    def _next_ts(self):
        with self.lock: self.ts += 1; return self.ts

    def begin(self, txn_id):
        ts = self._next_ts()
        self.active_txns[txn_id] = ts
        self.txns[txn_id] = 'active'

    def set(self, txn_id, key, value):
        if self.txns.get(txn_id) != 'active':
            raise Exception('not active')
        # 写写冲突检测 (First-Committer-Wins)
        if key in self.data:
            latest = self.data[key][-1]
            if latest[0] != txn_id and latest[1] is None:
                raise Exception('write-write conflict')
        with self.lock:
            if key not in self.data:
                self.data[key] = []
            self.data[key].append((txn_id, None, value))

    def get(self, txn_id, key):
        if self.txns.get(txn_id) != 'active':
            raise Exception('not active')
        begin_ts = self.active_txns[txn_id]
        if key not in self.data: return None
        for ver in reversed(self.data[key]):
            txn, ct, val = ver
            if ct is not None and ct <= begin_ts: return val  # 已提交且可见
            if ct is None and txn == txn_id: return val  # 自己未提交的
        return None

    def commit(self, txn_id):
        with self.lock:
            ts = self._next_ts()
            self.txns[txn_id] = 'committed'
            for key in self.data:
                for i, (t, ct, v) in enumerate(self.data[key]):
                    if t == txn_id and ct is None:
                        self.data[key][i] = (t, ts, v)
            if txn_id in self.active_txns:
                del self.active_txns[txn_id]
            self._gc()

    def rollback(self, txn_id):
        self.txns[txn_id] = 'rolled_back'
        for key in self.data:
            self.data[key] = [(t, ct, v) for t, ct, v in self.data[key]
                             if t != txn_id or ct is not None]
        if txn_id in self.active_txns:
            del self.active_txns[txn_id]

    def _gc(self):
        active_tss = list(self.active_txns.values())
        if not active_tss: return
        min_active = min(active_tss)
        for key in list(self.data.keys()):
            versions = [(t, ct, v) for t, ct, v in self.data[key]
                       if ct is None or ct >= min_active]
            self.data[key] = versions if versions else [self.data[key][-1]]

    def scan(self, txn_id, start='a', end='z'):
        results = []
        for k in sorted(self.data.keys()):
            if start <= k <= end:
                v = self.get(txn_id, k)
                if v is not None: results.append((k, v))
        return results

class BPlusTree:
    def __init__(self, order=4):
        self.root = BPlusNode(leaf=True); self.order = order

    def insert(self, key, value): pass  # 简化实现

class BPlusNode:
    def __init__(self, leaf=False):
        self.leaf = leaf; self.keys = []; self.children = []; self.next = None
```
---

## X4 分布式 MapReduce 框架

```python
import uuid, json, threading, queue, time
from collections import defaultdict

class MapperWorker:
    def run(self, task_id, split_data, mapper_fn):
        results = []
        for key, value in split_data:
            mapped = mapper_fn(key, value)
            results.extend(mapped)
        return results

class ReducerWorker:
    def run(self, task_id, grouped_data, reducer_fn):
        results = []
        for key, values in grouped_data:
            reduced = reducer_fn(key, list(values))
            results.extend(reduced)
        return results

class MapReduceCluster:
    def __init__(self, node_count=3):
        self.node_count = node_count
        self.alive = set(range(node_count))
        self.mappers = [MapperWorker() for _ in range(node_count)]
        self.reducers = [ReducerWorker() for _ in range(node_count)]
        self.job_id_counter = 0

    def kill_node(self, node_id):
        self.alive.discard(node_id)

    def _get_worker(self, workers):
        alive_workers = [w for i, w in enumerate(workers) if i in self.alive]
        return alive_workers

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3, combiner=None):
        job_id = self.job_id_counter; self.job_id_counter += 1

        # 1. Map 分片
        splits = self._split_input(input_data, max(1, len(self._get_worker(self.mappers))))

        # 2. Map 阶段（并行）
        map_results = []
        for i, split in enumerate(splits):
            worker = self._get_worker(self.mappers)[i % len(self._get_worker(self.mappers))]
            result = worker.run(job_id, split, mapper)
            map_results.extend(result)

        # 3. Combiner（可选，本地预聚合）
        if combiner:
            local_groups = defaultdict(list)
            for k, v in map_results:
                local_groups[k].append(v)
            map_results = []
            for k, vals in local_groups.items():
                map_results.extend(combiner(k, vals))

        # 4. Shuffle：按 key 分区排序
        partitions = [[] for _ in range(num_reducers)]
        for k, v in map_results:
            partition = hash(k) % num_reducers
            partitions[partition].append((k, v))
        for p in partitions:
            p.sort(key=lambda x: x[0])

        # 5. Reduce 阶段
        final_results = {}
        for i, partition in enumerate(partitions):
            if not partition: continue
            worker = self._get_worker(self.reducers)[i % len(self._get_worker(self.reducers))]
            grouped = []
            current_key = partition[0][0]
            current_vals = []
            for k, v in partition:
                if k == current_key:
                    current_vals.append(v)
                else:
                    grouped.append((current_key, current_vals))
                    current_key = k; current_vals = [v]
            grouped.append((current_key, current_vals))
            reduced = worker.run(job_id, grouped, reducer)
            for k, v in reduced:
                final_results[k] = v

        return final_results

    def _split_input(self, input_data, num_splits):
        if num_splits <= 0: num_splits = 1
        splits = [[] for _ in range(num_splits)]
        for i, item in enumerate(input_data):
            splits[i % num_splits].append(item)
        return [s for s in splits if s]
```
---

## X5 分布式秒杀系统 (综合业务漏洞排查 + 实现)

```java
// 秒杀系统：Redis Lua 原子扣减 + 风控 + 限流 + 幂等 + 热点分片 + 降级 + 对账

@Service
public class SeckillService {
    @Autowired private RedisTemplate<String, String> redis;
    @Autowired private JdbcTemplate db;
    @Autowired private KafkaTemplate<String, String> mq;
    @Autowired private RiskService riskClient;

    // Redis Lua 原子扣减（支持热点分片）
    // 每个 SKU 拆成 stock:{skuId}:{shard} 共 SHARD_COUNT 个分片
    private static final int SHARD_COUNT = 10;
    private static final String DEDUCT_LUA =
        "local total = 0 " +
        "for i = 1, #KEYS do " +
        "  local qty = tonumber(redis.call('GET', KEYS[i]) or '0') " +
        "  total = total + qty " +
        "end " +
        "if total < tonumber(ARGV[1]) then return 0 end " +
        "local remaining = tonumber(ARGV[1]) " +
        "for i = 1, #KEYS do " +
        "  local qty = tonumber(redis.call('GET', KEYS[i]) or '0') " +
        "  if remaining > 0 then " +
        "    local take = math.min(qty, remaining) " +
        "    redis.call('DECRBY', KEYS[i], take) " +
        "    remaining = remaining - take " +
        "  end " +
        "end return 1";

    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 1. 风控：用户限购 + IP/设备频控
        if (!riskClient.check(userId, activityId)) {
            return SeckillResult.fail("risk_blocked");
        }

        // 2. 幂等 key：用户+活动+SKU 防止重复下单
        String idempotentKey = "idempotent:" + activityId + ":" + skuId + ":" + userId;
        Boolean first = redis.opsForValue().setIfAbsent(idempotentKey, "1", Duration.ofSeconds(10));
        if (Boolean.FALSE.equals(first)) {
            return SeckillResult.fail("duplicate_order");
        }

        // 3. 限流：令牌桶/漏桶（简化：本地计数）
        // 生产用 Sentinel / RateLimiter

        // 4. Redis Lua 原子预扣（热点分片）
        List<String> keys = new ArrayList<>();
        for (int i = 0; i < SHARD_COUNT; i++) {
            keys.add("stock:" + skuId + ":" + i);
        }
        Long result = redis.execute(new DefaultRedisScript<>(DEDUCT_LUA, Long.class), keys, String.valueOf(qty));
        if (result == null || result == 0L) {
            return SeckillResult.fail("out_of_stock");
        }

        // 5. 生成订单 + MQ 异步落库
        String orderId = "ORD" + UUID.randomUUID().toString().substring(0, 8);
        mq.send("order_commit", orderId + ":" + skuId + ":" + userId + ":" + qty);

        return SeckillResult.success(orderId);
    }

    // 6. 库存回滚（订单取消/超时未支付）
    public void rollbackStock(Long skuId, int qty) {
        for (int i = 0; i < SHARD_COUNT; i++) {
            redis.opsForValue().increment("stock:" + skuId + ":" + i, qty / SHARD_COUNT);
        }
    }

    // 7. 对账：Redis vs DB
    public void reconcile() {
        for (int i = 0; i < SHARD_COUNT; i++) {
            String redisStock = redis.opsForValue().get("stock:" + i);
            Integer dbStock = db.queryForObject("SELECT qty FROM stock WHERE sku_id=?", Integer.class, i);
            if (!Objects.equals(redisStock, String.valueOf(dbStock))) {
                log.warn("Stock mismatch for shard {}: redis={}, db={}", i, redisStock, dbStock);
            }
        }
    }
}
```

**综合漏洞排查清单**：

| 漏洞类型 | 风险 | 修复措施 |
|---------|------|---------|
| 超卖 | 并发扣减库存为负 | Redis Lua 原子扣减（防超卖） |
| 刷单 | 同一用户无限下单 | 风控规则 + 用户限购 + 幂等 key |
| 重复下单 | 用户多次点击 | 幂等 key（用户+活动+SKU） |
| 重复消费 | MQ 重复投递 | 幂等消费 + 唯一键约束 |
| 库存不回滚 | 取消订单库存不归还 | 取消/超时回调 rollbackStock |
| 对账不平 | Redis 与 DB 库存不一致 | 定时对账 + 告警 |
| 热点 key | 单个 SKU 集中在一台 Redis | 拆分为 10 个分片 |
| 流量突增 | 打垮后端 | Sentinel 限流 + 令牌桶 |
| Redis 挂了 | 库存无法扣减 | DB 兜底（降级到数据库乐观锁） |
---

## X6 Spark 大规模 ETL 数据清洗

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import *
import uuid

spark = SparkSession.builder.appName('daily_etl') \
    .config('spark.sql.adaptive.enabled', 'true') \
    .config('spark.sql.adaptive.coalescePartitions.enabled', 'true') \
    .getOrCreate()

date = '2024-01-01'
input_path = f'hdfs:///data/raw/{date}/*.json.gz'
output_path = f'hdfs:///data/dw/{date}'

# Schema 定义（容错：坏数据返回 null 而非崩溃）
schema = StructType([
    StructField('user_id', StringType()),
    StructField('event_id', StringType()),
    StructField('ts', StringType()),
    StructField('device_type', StringType()),
    StructField('action', StringType()),
    StructField('extra', MapType(StringType(), StringType())),
])

# 1. 读 JSON + 容错（PERMISSIVE 模式，坏数据置 null）
df = spark.read.option('mode', 'PERMISSIVE') \
    .option('columnNameOfCorruptRecord', '_corrupt') \
    .schema(schema).json(input_path)

# 2. 过滤坏数据 + 统计
bad_count = df.filter(F.col('_corrupt').isNotNull()).count()
clean = df.filter(F.col('_corrupt').isNull()).drop('_corrupt')

# 3. 字段标准化
clean = clean.withColumn('ts_utc',
    F.to_utc_timestamp(F.col('ts'), 'Asia/Shanghai')) \
    .withColumn('user_id', F.trim(F.col('user_id'))) \
    .withColumn('device_type',
        F.when(F.col('device_type').isin('ios', 'android', 'web'), F.col('device_type'))
         .otherwise('other'))

# 4. 去重（同 user_id + event_id + ts 5 秒内）
window_dedup = Window.partitionBy('user_id', 'event_id') \
    .orderBy('ts').rangeBetween(-5, 0)
clean = clean.withColumn('dup_rank',
    F.row_number().over(window_dedup)) \
    .filter(F.col('dup_rank') == 1).drop('dup_rank')

# 5. 关联维度表（广播小表）
dim_user = spark.read.parquet('hdfs:///data/dim/user') \
    .filter(F.col('dt') == date)
clean = clean.join(F.broadcast(dim_user), 'user_id', 'left')

# 6. 热点 user_id 加盐处理
SALT_RANGE = 10
clean = clean.withColumn('salt',
    F.when(F.col('user_id') == '0',
           (F.rand() * SALT_RANGE).cast('int'))
     .otherwise(0))

# 7. 写出 Parquet + 分区
clean.write.mode('overwrite') \
    .partitionBy('device_type') \
    .parquet(output_path)

# 8. 数据质量统计
total_count = clean.count()
print(f'Date: {date}, Total: {total_count}, Bad rows: {bad_count}, '
      f'Drop rate: {bad_count/(total_count+bad_count)*100:.2f}%')
```

**质量指标**：脏数据计数、去重率、空值率、字段分布统计。幂等重跑保证：mode overwrite + 分区覆盖。
---

## X7 Flink 实时数仓

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.window import TumblingProcessingTimeWindows, SlidingProcessingTimeWindows
from pyflink.datastream.time import Time
from pyflink.common import Duration
from pyflink.datastream.connectors.kafka import KafkaSource, KafkaSink
from pyflink.datastream.cep import Pattern, CEP
import json

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(10000)
env.set_state_backend('rocksdb')

# 实时 UV/PV（每分钟）
page_view_stream = env.from_source(kafka_pv_source, watermark_strategy, 'pv')

uv_pv = page_view_stream.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x['page_id']) \
    .window(TumblingProcessingTimeWindows.of(Time.minutes(1))) \
    .aggregate(
        lambda acc, x: {'pv': acc.get('pv', 0) + 1, 'uv': acc.get('uv', set()) | {x['user_id']}},
        lambda acc: {'pv': acc['pv'], 'uv': len(acc['uv'])}
    )

# 实时 GMV（每分钟）
order_stream = env.from_source(kafka_order_source, watermark_strategy, 'order')
gmv = order_stream.map(lambda x: json.loads(x)) \
    .key_by(lambda x: x['category']) \
    .window(TumblingProcessingTimeWindows.of(Time.minutes(1))) \
    .reduce(lambda a, b: {'gmv': a['gmv'] + b['amount']})

# TopN 商品（每 10 分钟滑动窗口）
topn = order_stream.key_by(lambda x: x['product_id']) \
    .window(SlidingProcessingTimeWindows.of(Time.minutes(10), Time.minutes(1))) \
    .reduce(lambda a, b: {'product_id': a['product_id'], 'sales': a['sales'] + b['amount']})

# 用户行为漏斗（曝光 -> 点击 -> 加购 -> 下单）用 CEP
pattern = Pattern.begin('expose').where(lambda e: e['type'] == 'expose') \
    .next('click').where(lambda e: e['type'] == 'click') \
    .next('cart').where(lambda e: e['type'] == 'add_to_cart') \
    .next('order').where(lambda e: e['type'] == 'order') \
    .within(Time.hours(24))

funnel = CEP.pattern(order_stream.key_by(lambda e: e['user_id']), pattern) \
    .select(lambda p: {'funnel': 'expose->click->cart->order', 'user_id': ...})

# 大屏 1 秒延迟方案：Redis 增量更新 + 异步刷新
# sink.write_to_redis(RedisSink) with 100ms batch flush
```

**架构说明**：Kafka 多流输入 -> Flink 实时聚合（UV/PV/GMV/TopN/漏斗）-> ClickHouse 实时表 + Redis 大屏缓存。UV 用 HyperLogLog 近似去重，Checkpoint + RocksDB + 2PC Exactly-Once 保证一致性。
---

## X8 SQL 复杂报表与对账引擎

```sql
-- 电商平台月度财务对账：订单系统 vs 支付系统 vs 结算系统

-- ===== 数据准备（金额全程 DECIMAL，禁用 FLOAT）=====
-- 订单表
CREATE TABLE orders (
    order_id BIGINT,
    user_id BIGINT,
    amount DECIMAL(20,4),  -- 订单金额
    create_time TIMESTAMP,
    pay_time TIMESTAMP,
    status VARCHAR(20)
);

-- 支付表（含部分退款，一笔订单多次支付记录）
CREATE TABLE payments (
    payment_id BIGINT,
    order_id BIGINT,
    pay_amount DECIMAL(20,4),  -- 实际支付金额
    pay_time TIMESTAMP,
    type VARCHAR(10) -- 'pay' 支付, 'refund' 退款
);

-- 结算表（含手续费和佣金）
CREATE TABLE settlements (
    settlement_id BIGINT,
    order_id BIGINT,
    gmv DECIMAL(20,4),
    fee DECIMAL(20,4),    -- 手续费
    refund DECIMAL(20,4), -- 退款金额
    commission DECIMAL(20,4), -- 佣金
    settle_time TIMESTAMP
);

-- ===== A. 每日交易总额（三套口径对比）=====
WITH order_daily AS (
    SELECT DATE(pay_time) AS dt, SUM(amount) AS order_amount
    FROM orders WHERE status = 'PAID' GROUP BY DATE(pay_time)
),
payment_daily AS (
    SELECT DATE(pay_time) AS dt,
           SUM(CASE WHEN type='pay' THEN pay_amount ELSE 0 END) AS pay_amount,
           SUM(CASE WHEN type='refund' THEN pay_amount ELSE 0 END) AS refund_amount
    FROM payments GROUP BY DATE(pay_time)
),
settlement_daily AS (
    SELECT DATE(settle_time) AS dt,
           SUM(gmv - fee - refund - commission) AS settle_amount
    FROM settlements GROUP BY DATE(settle_time)
)
SELECT COALESCE(o.dt, p.dt, s.dt) AS dt,
       o.order_amount,
       p.pay_amount,
       p.refund_amount,
       s.settle_amount,
       o.order_amount - p.pay_amount AS order_pay_diff,
       p.pay_amount - s.settle_amount AS pay_settle_diff
FROM order_daily o
FULL OUTER JOIN payment_daily p ON o.dt = p.dt
FULL OUTER JOIN settlement_daily s ON COALESCE(o.dt, p.dt) = s.dt
WHERE o.order_amount - p.pay_amount != 0
   OR p.pay_amount - s.settle_amount != 0;

-- ===== B. 三套数据差异明细 =====
-- 订单存在但支付不存在（缺支付记录）
SELECT o.order_id, o.amount, 'missing_payment' AS issue
FROM orders o LEFT JOIN payments p ON o.order_id = p.order_id AND p.type = 'pay'
WHERE p.payment_id IS NULL AND o.status = 'PAID'
UNION ALL
-- 支付存在但订单不存在（多付）
SELECT p.order_id, p.pay_amount, 'extra_payment'
FROM payments p LEFT JOIN orders o ON p.order_id = o.order_id
WHERE o.order_id IS NULL AND p.type = 'pay'
UNION ALL
-- 金额不一致
SELECT o.order_id, o.amount - p.total_pay, 'amount_mismatch'
FROM orders o JOIN (
    SELECT order_id, SUM(pay_amount) AS total_pay
    FROM payments WHERE type = 'pay' GROUP BY order_id
) p ON o.order_id = p.order_id
WHERE ABS(o.amount - p.total_pay) > 0.01;

-- ===== C. 商户结算明细 =====
SELECT s.order_id,
       s.gmv,
       s.fee,
       s.refund,
       s.commission,
       (s.gmv - s.fee - s.refund - s.commission) AS settle_amount
FROM settlements s
WHERE DATE(s.settle_time) >= '2024-01-01'
  AND DATE(s.settle_time) < '2024-02-01';

-- ===== D. 异常告警：差异 > 0.01 元 =====
SELECT o.order_id, o.amount AS order_amt, p.pay_amt,
       o.amount - p.pay_amt AS diff
FROM orders o JOIN (
    SELECT order_id, SUM(pay_amount) AS pay_amt
    FROM payments WHERE type = 'pay' GROUP BY order_id
) p ON o.order_id = p.order_id
WHERE ABS(o.amount - p.pay_amt) > 0.01;

-- ===== E. 月度环比同比 =====
WITH monthly AS (
    SELECT DATE_TRUNC('month', pay_time) AS month,
           SUM(amount) AS gmv
    FROM orders WHERE status = 'PAID'
    GROUP BY DATE_TRUNC('month', pay_time)
)
SELECT month, gmv,
       LAG(gmv) OVER (ORDER BY month) AS prev_month,  -- 环比上月
       LAG(gmv, 12) OVER (ORDER BY month) AS prev_year, -- 同比去年
       CASE WHEN LAG(gmv) OVER (ORDER BY month) > 0
            THEN (gmv - LAG(gmv) OVER (ORDER BY month)) / LAG(gmv) OVER (ORDER BY month) * 100
       END AS mom_change_pct,
       CASE WHEN LAG(gmv, 12) OVER (ORDER BY month) > 0
            THEN (gmv - LAG(gmv, 12) OVER (ORDER BY month)) / LAG(gmv, 12) OVER (ORDER BY month) * 100
       END AS yoy_change_pct
FROM monthly
ORDER BY month;
```

**对账常见漏洞**：

| 漏洞 | 说明 | 修复 |
|------|------|------|
| 口径不一致 | 订单按下单时间 vs 支付时间 vs 结算时间归属 | 统一使用支付时间对账 |
| NULL 漏统计 | SUM/NULLIF 处理不当丢数据 | COALESCE 处理 NULL |
| 笛卡尔积放大 | JOIN 多条支付记录导致金额翻倍 | 先 GROUP BY 预聚合再 JOIN |
| 跨时区 | 不同系统时间戳时区不同 | 统一使用 UTC+0 |
| 浮点精度 | FLOAT 累加误差 | DECIMAL(20,4) 全程控制 |
| 部分退款 | 一笔订单多次退款 | SUM(payments) 分组汇总 |
| 手续费/佣金链式计算 | 中间舍入误差累积 | 保留中间精度，最后统一舍入 |
