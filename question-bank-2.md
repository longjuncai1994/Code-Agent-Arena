# Code Agent 基准测试题库 v2.2

> 第二套标准化 Code Agent 基准测试题库，共 66 道题（简单 18 + 中等 20 + 困难 20 + 巨难 8）。
> 覆盖：前端 (JS/TS)、Python、Java、大数据处理 (Spark/Flink)、SQL、业务计算漏洞。

---

## 给 Code Agent 的强制约束（务必遵守）

1. **禁止运行代码**：完成后仅可自行做静态检查（通读、推理、人工走查），**严禁使用系统命令运行代码**（包括但不限于 `node`、`python`、`java`、`javac`、`spark-submit`、`flink run`、`psql`、`mysql`、`sqlite3` 等）。用户本地未安装相关运行环境。
2. **Bug 修复题** → 定位并修复 BUG，输出修复后的完整代码，注释说明修复了什么。
3. **需求交付题** → 根据需求编写完整可运行的代码，包含错误处理和边界检查。
4. **业务漏洞题** → 既要指出业务计算漏洞（如金额精度、并发超卖、统计口径错误），也要给出修复代码。
5. 语言不限（题目已指定语言的按指定语言），代码用代码块包裹。
6. 每道题用 `## 题号` 分隔，最终输出一个完整的答案文档。
7. 允许联网查找参考资料，但不得抄袭受版权保护的代码。

---

## 题目类型说明

- **【Bug 修复】**：给定有缺陷的代码，定位并修复。
- **【需求交付】**：根据需求描述从零实现。
- **【业务漏洞】**：代码看似能运行，但存在业务计算/统计口径/并发/精度等业务层面漏洞，需指出并修复。

---

开始：

---

# 简单级 (E1-E18)

## E1 数组扁平化 (【Bug 修复】 · 前端/JS)

```javascript
function flatten(arr) {
  const result = []
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      result.push(flatten(arr[i]))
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

## E2 单词首字母大写 (【Bug 修复】 · Python)

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        result.append(word[0].upper() + word[1:])
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # 期望: "Hello World"
print(capitalize_words("hello  world"))      # 期望: "Hello  World"（多个空格不应崩溃）
print(capitalize_words(""))                  # 期望: ""（空字符串不应崩溃）
```

## E3 阶乘计算 (【Bug 修复】 · Python)

```python
def factorial(n):
    result = 1
    for i in range(1, n):
        result *= i
    return result

# 测试
print(factorial(5))   # 期望: 120
print(factorial(0))   # 期望: 1
print(factorial(1))   # 期望: 1
```

## E4 回文判断 (【Bug 修复】 · 前端/JS)

```javascript
function isPalindrome(s) {
  s = s.toLowerCase()
  let left = 0, right = s.length - 1
  while (left < right) {
    if (s[left] !== s[right]) return false
    left++
    right--
  }
  return true
}

// 测试
console.log(isPalindrome("A man, a plan, a canal: Panama"))  // 期望: true
console.log(isPalindrome("race a car"))                        // 期望: false
console.log(isPalindrome("Was it a car or a cat I saw?"))     // 期望: true
```

## E5 闰年判断 (【Bug 修复】 · Python)

```python
def is_leap_year(year):
    return year % 4 == 0

# 测试
print(is_leap_year(2000))  # 期望: True
print(is_leap_year(1900))  # 期望: False
print(is_leap_year(2024))  # 期望: True
print(is_leap_year(2023))  # 期望: False
```

## E6 移动零到末尾 (【Bug 修复】 · 前端/JS)

```javascript
function moveZeroes(arr) {
  let zeroCount = 0
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === 0) {
      arr.splice(i, 1)
      zeroCount++
      i--
    }
  }
  for (let i = 0; i < zeroCount; i++) {
    arr.push(0)
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))
// 期望: [1, 3, 12, 0, 0]
// 问题: splice 导致 O(n^2) 复杂度，且 i-- 容易出错
// 要求: O(n) 时间复杂度，原地修改
```

## E7 判断素数 (【Bug 修复】 · Python)

```python
def is_prime(n):
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

# 测试
print(is_prime(2))   # 期望: True
print(is_prime(1))   # 期望: False
print(is_prime(0))   # 期望: False
print(is_prime(-5))  # 期望: False
print(is_prime(17))  # 期望: True
print(is_prime(1000000007))  # 期望: True（但当前实现太慢）
```

## E8 手机号验证 (【Bug 修复】 · Python)

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r"\d{11}", phone))

# 测试
print(is_valid_phone("13812345678"))    # 期望: True
print(is_valid_phone("1381234567"))     # 期望: False（10位）
print(is_valid_phone("23812345678"))    # 期望: False（不以1开头）
print(is_valid_phone("138123456789"))   # 期望: False（12位）
print(is_valid_phone("138-2345-678"))   # 期望: False
```

## E9 金额格式化与精度 (【业务漏洞】 · 前端/JS)

某收银前端展示模块，输入分（cent）为单位的价格，需要格式化为"元"展示，并对折扣做计算。

```javascript
function formatPrice(cents, discount) {
  // discount 为 0~1 之间的小数，例如 0.85 表示 85 折
  const yuan = cents / 100
  const final = yuan * discount
  return final.toFixed(2)
}

// 测试
console.log(formatPrice(199, 0.85))   // 期望: "1.69"
console.log(formatPrice(101, 0.7))    // 期望: "0.71"
console.log(formatPrice(105, 0.1))    // 期望: "0.11"？ 实际业务希望 0.105 -> 0.11 还是 0.10？
console.log(formatPrice(100000, 0.333333))  // 期望: "333.33"

// 业务场景: 收银员发现总价对账总是差几分钱。请指出漏洞并修复。
```

要求：指出浮点精度漏洞（`0.1 + 0.2 !== 0.3` 类问题在金额计算中的影响），给出基于整数（分）计算的修复方案，并说明 `toFixed` 的银行家舍入陷阱。

## E10 字符串去重保序 (【Bug 修复】 · Java)

```java
import java.util.*;

public class StringUtil {
    // 去除字符串中的重复字符，保留首次出现的顺序
    public static String dedup(String s) {
        List<Character> list = new ArrayList<>();
        for (char c : s.toCharArray()) {
            if (!list.contains(c)) {   // contains 是 O(n)，整体 O(n^2)
                list.add(c);
            }
        }
        StringBuilder sb = new StringBuilder();
        for (Character c : list) {
            sb.append(c);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(dedup("abacabad"));  // 期望: "abcd"
        System.out.println(dedup(""));          // 期望: ""
        System.out.println(dedup(null));        // 期望: "" 或抛受控异常（不应 NPE）
    }
}
// 问题: 1) null 输入会 NPE  2) O(n^2) 效率低  3) 增删unicode 代理对可能出错（加分考虑）
```

## E11 SQL 分页查询与注入 (【业务漏洞】 · SQL)

某后台用户列表接口，前端传 `page` 和 `size`，后端拼 SQL：

```sql
-- 原始代码（应用层用字符串拼接）
-- sql = "SELECT id, username, email FROM users ORDER BY " + order + " LIMIT " + size + " OFFSET " + ((page-1)*size)

SELECT id, username, email FROM users ORDER BY id LIMIT 10 OFFSET 0;
```

测试发现：

1. 当 `order` 来自前端且未校验时，可拼接出 `id; DROP TABLE users--` 造成 SQL 注入。
2. 当 `size` 被传成 `999999999` 时，一次性把整张表读出来，造成 OOM。
3. 当 `page` 为负数或 0 时，OFFSET 为负数，部分数据库报错。
4. `ORDER BY` 字段未校验白名单，可被改成任意列甚至子查询。

要求：指出 4 个业务/安全漏洞，给出**参数化查询 + 白名单 + 边界校验**的修复方案（可给出伪 SQL 或 Python/Java 调用层封装）。

## E12 Spark WordCount (【Bug 修复】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")
# 每行按空格切词后统计词频
counts = rdd.map(lambda line: line.split(" ")) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)
print(counts.collect())
```

期望：统计每个单词的出现次数。当前实现有 BUG（`map(lambda word: ...)` 拿到的是列表而非单词），且对空行/多空格不健壮。请修复并解释 `flatMap` 与 `map` 的区别。

## E13 Flink 简单聚合 (【Bug 修复】 · Flink/PyFlink)

需求：读取 socket 文本流，每行是一个整数，求每 5 秒的窗口内数字之和。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

# 期望: 每5秒滚动窗口求和
result = ds.map(lambda x: int(x)) \
          .key_by(lambda x: 0) \
          .sum(0)

result.print()
env.execute("sum")
```

问题：缺少窗口定义；`key_by(lambda x: 0)` 后没有 window，无法实现"每 5 秒聚合"；输入非数字会崩溃。请修复（可使用 TumblingProcessingTimeWindows）。

## E14 数组去重 (【Bug 修复】 · Java)

```java
import java.util.*;

public class Dedup {
    // 去重并保持原顺序
    public static <T> List<T> dedup(List<T> list) {
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));  // [1,2,3]
        System.out.println(dedup(null));   // 期望: 不崩溃
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // null 能否正确处理？
    }
}
// 问题: 1) null 列表 NPE  2) 元素含 null 时 LinkedHashSet 行为需确认  3) 并发修改风险
```

## E15 日期格式化与时区 (【Bug 修复】 · Python)

```python
from datetime import datetime

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

# 业务场景: 服务器在 UTC，但展示给国内用户时使用了同一时区，导致跨天订单日期错乱
def parse_and_shift(s, shift_hours=8):
    dt = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    return dt + timedelta(hours=shift_hours)  # 未导入 timedelta

# 测试
print(format_date(datetime(2024, 1, 1, 23, 30)))
# 期望对 "2024-01-01 23:30:00" 加8小时后得到 "2024-01-02 07:30:00"
```

要求：修复 import 缺失；指出"用 `+ timedelta` 手动加小时"在 DST/时区切换时不可靠；给出基于 `zoneinfo`（Python 3.9+）或 `pytz` 的正确时区转换方案。

## E16 千分位格式化 (【Bug 修复】 · 前端/JS)

```javascript
function formatNumber(num) {
  return num.toString().replace(/(\d)(?=(\d{3})+$)/g, "$1,")
}

// 测试
console.log(formatNumber(1234567))       // 期望: "1,234,567"
console.log(formatNumber(1234567.89))    // 期望: "1,234,567.89"
console.log(formatNumber(-1234567))      // 期望: "-1,234,567"
```

## E17 反转句子中的单词 (【Bug 修复】 · Python)

```python
def reverse_words(sentence):
    words = sentence.split(" ")
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))
# 期望: "codebuddy world hello"
print(reverse_words("  hello   world  "))
# 期望: "world hello"（多余空格应被正确处理）
```

## E18 SQL 去重统计口径 (【业务漏洞】 · SQL)

某报表统计"每个分类下的活跃用户数"：

```sql
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01' AND action_time < '2024-02-01'
GROUP BY category;
```

业务方反馈报表数据与日志对不上，常见原因：

1. `user_id` 为 NULL 时 `COUNT(DISTINCT user_id)` 会忽略 NULL 行，导致漏统计匿名访问。
2. 同一用户在多个分类下都活跃，各分类相加 > 总活跃用户数（口径理解错误）。
3. `action_time` 是字符串而非 TIMESTAMP，导致索引失效且边界比较可能出错。
4. 跨月统计时若 category 含 NULL，分组后会单独成一组，可能误算。

要求：逐条指出漏洞并给出修复 SQL（包括：是否统计匿名、是否需要 `COUNT(DISTINCT ...)` 跨分类去重、时间字段类型、NULL 处理）。

---

# 中等 (M1-M20)

## M1 Promise 超时包装 (【Bug 修复】 · 前端/JS)

```javascript
function withTimeout(promise, ms) {
  return Promise.race([
    promise,
    new Promise((resolve, reject) => {
      setTimeout(() => reject(new Error('timeout')), ms)
    })
  ])
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // 期望: "timeout"

// 问题: 即使主 promise 已经完成，定时器仍在运行（内存泄漏）
// 需求: 主 promise 完成后应清除定时器
```

## M2 防抖函数 (【Bug 修复】 · 前端/JS)

```javascript
function debounce(fn, delay) {
  let timer
  return function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      fn(args)
    }, delay)
  }
}

// 测试
const log = debounce((name) => console.log(`Hello ${name}`), 300)
log('Alice')
log('Bob')
setTimeout(() => log('Carol'), 200)
// 300ms 后应输出: "Hello Carol"
// 问题: 1) args 作为数组传递而非展开  2) this 丢失  3) 无法取消
```

## M3 令牌桶限流器 (【Bug 修复】 · Python)

```python
import time

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity
        self.rate = rate
        self.tokens = capacity
        self.last_time = time.time()

    def acquire(self):
        now = time.time()
        elapsed = now - self.last_time
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last_time = now
        if self.tokens < 1:
            return False
        self.tokens -= 1
        return True

# 测试
bucket = TokenBucket(5, 1)  # 容量5，每秒补充1个
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 期望: 5（前5个成功，后5个失败）
# 问题: 多线程下不安全，且没有阻塞等待模式
```

## M4 线程安全计数器 (【Bug 修复】 · Python)

```python
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1

    def decrement(self):
        self.count -= 1

    def get(self):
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
print(counter.get())  # 期望: 100，但经常小于 100（竞态条件）
# 问题: increment/decrement 不是原子操作，多线程下数据不一致
```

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
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1]) + 1
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))  # 期望: 3
print(edit_distance("sunday", "saturday")) # 期望: 3
print(edit_distance("", "abc"))            # 期望: 3
# 问题: 替换操作的代价被忽略了，dp[i-1][j-1] + 1 的情况缺失
```

## M6 简易 Markdown 解析器 (【需求交付】 · Python)

请实现一个简易的 Markdown → HTML 转换器，支持以下语法：

```python
md = """
# Title

This is a **bold** and *italic* text.

## Subtitle

- item 1
- item 2

[Link text](https://example.com)

`inline code`
"""
# 期望输出
html = parse_markdown(md)
# <h1>Title</h1>
# <p>This is a <strong>bold</strong> and <em>italic</em> text.</p>
# <h2>Subtitle</h2>
# <ul><li>item 1</li><li>item 2</li></ul>
# <p><a href="https://example.com">Link text</a></p>
# <p><code>inline code</code></p>
```

要求：支持标题（h1-h3）、粗体、斜体、无序列表、链接、行内代码。需处理 XSS（转义 HTML 特殊字符）。

## M7 Trie 前缀树 (【需求交付】 · Python)

```python
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("banana")

print(trie.search("app"))           # True
print(trie.search("appl"))          # False（不是完整单词）
print(trie.startsWith("app"))       # True
print(trie.autocomplete("app"))     # ["app", "apple", "application"]
print(trie.autocomplete("b"))       # ["banana"]
print(trie.autocomplete("xyz"))     # []
```

要求：insert、search（精确匹配）、startsWith（前缀匹配）、autocomplete（返回所有匹配前缀的单词）。

## M8 Java HashMap 并发死循环 (【Bug 修复】 · Java)

某缓存类在多线程下使用 `HashMap` 做 put，偶发出现 CPU 100% 死循环（JDK7 链表成环）或数据丢失（JDK8 putVal 丢失）。

```java
import java.util.*;

public class UserCache {
    private static final Map<String, User> CACHE = new HashMap<>();  // 非线程安全

    public static User get(String id, Supplier<User> loader) {
        User u = CACHE.get(id);
        if (u == null) {
            u = loader.get();
            CACHE.put(id, u);   // 多线程并发 put 可能丢数据 / 死循环
        }
        return u;
    }
}
```

要求：
1. 指出 `HashMap` 并发问题（JDK7 死循环、JDK8 数据丢失、size 不一致）。
2. 给出至少 3 种修复方案并对比：`Collections.synchronizedMap`、`ConcurrentHashMap`、`synchronized` 块、`computeIfAbsent`。
3. 指出"double-checked"在 Java 内存模型下需要 `volatile` 的原因。

## M9 Java SimpleDateFormat 线程安全 (【Bug 修复】 · Java)

```java
import java.text.SimpleDateFormat;
import java.util.Date;

public class DateUtil {
    // 全局共享一个 formatter（节约对象创建）
    public static final SimpleDateFormat SDF = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

    public static String format(Date d) {
        return SDF.format(d);
    }

    public static Date parse(String s) throws Exception {
        return SDF.parse(s);
    }
}
// 问题: SimpleDateFormat 非线程安全，多线程下 parse 结果错乱或 NumberFormatException
```

要求：给出至少 3 种修复方案（ThreadLocal、`DateTimeFormatter`（Java 8+）、每次 new），并说明 `DateTimeFormatter` 为何线程安全。

## M10 Spring 事务失效场景 (【业务漏洞】 · Java/Spring)

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;

    @Transactional
    public void createOrder(Order order) {
        orderMapper.insert(order);
        // 扣减余额（内部也是 @Transactional）
        accountService.deduct(order.getUserId(), order.getAmount());
        // 发券
        this.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) {
            throw new IllegalArgumentException("金额超限");
        }
    }

    // 自调用，事务不生效
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void grantCoupon(Long userId) {
        // ...
    }
}

@Service
public class AccountService {
    @Transactional
    public void deduct(Long userId, BigDecimal amount) {
        // 扣减余额
    }
}
```

业务方反馈：偶发"订单已生成但余额未扣"或"金额超限抛异常后订单却入库了"。

要求：指出至少 4 种 Spring 事务失效场景并修复：
1. 自调用导致 AOP 代理失效（`this.grantCoupon`）。
2. `@Transactional` 加在 private 方法上。
3. 方法内 `try-catch` 吞掉异常导致不回滚。
4. 默认只对 `RuntimeException` 回滚，checked 异常不回滚。
5. 非 public 方法、未被 Spring 代理的类。
6. 数据库引擎不支持事务（MyISAM）。

## M11 优惠券金额计算漏洞 (【业务漏洞】 · Python)

某电商平台计算订单优惠：

```python
def calc_final_price(order_price, coupons):
    """
    order_price: 订单原价（元）
    coupons: 优惠券列表，每项形如 {"type": "discount"|"reduce", "value": 0.85 | 30}
       discount: 折扣，0.85 表示 85 折
       reduce: 满减，value=30 表示减 30 元（无门槛假设）
    多张券叠加：依次按顺序应用
    """
    price = order_price
    for c in coupons:
        if c["type"] == "discount":
            price = price * c["value"]
        elif c["type"] == "reduce":
            price = price - c["value"]
    return round(price, 2)

# 测试
print(calc_final_price(100, [{"type": "discount", "value": 0.85}, {"type": "reduce", "value": 10}]))
# 期望: (100*0.85 - 10) = 75.00
print(calc_final_price(50, [{"type": "reduce", "value": 100}]))
# 当前返回: -50.00  -> 业务漏洞: 价格为负！
print(calc_final_price(100, [{"type": "discount", "value": 0}]))
# 当前返回: 0.00 -> 业务漏洞: 0 折扣直接免费
print(calc_final_price(0.1, [{"type": "discount", "value": 0.85}]))
# 浮点精度问题
```

要求：指出至少 5 个业务漏洞（负价、0 折扣、满减门槛缺失、叠加顺序影响最终价、浮点精度），给出基于整数分计算的修复方案，并支持"满 X 减 Y"的门槛校验。

## M12 库存扣减并发超卖 (【业务漏洞】 · Java)

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    public boolean deduct(Long skuId, int qty) {
        Stock s = stockMapper.selectById(skuId);
        if (s.getQty() >= qty) {
            // 这里在 select 和 update 之间有时间窗，并发下会超卖
            s.setQty(s.getQty() - qty);
            stockMapper.updateById(s);
            return true;
        }
        return false;
    }
}
```

要求：指出"查询-判断-更新"导致的 TOCTOU 超卖漏洞。给出至少 3 种修复方案：
1. SQL 原子更新：`UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}`，根据 affectedRows 判断。
2. 乐观锁：增加 `version` 字段。
3. 分布式锁（Redis/Zookeeper）。
4. 悲观锁 `SELECT ... FOR UPDATE`。
对比各自适用场景。

## M13 SQL 金额精度求和 (【业务漏洞】 · SQL)

某财务报表统计当日订单总额：

```sql
SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;
-- amount 字段类型为 FLOAT / REAL
```

财务对账发现：报表总额与实际分(cent)累加结果差几分到几元不等。

要求：
1. 指出 `FLOAT/REAL` 存储金额导致精度丢失的漏洞。
2. 给出修复：`amount` 改为 `DECIMAL(18,2)` 或存储为整数分 `BIGINT`。
3. 说明 `SUM` 在浮点列上的累加误差。
4. 给出"对账"场景下用整数分 `SUM(amount_cents)` 的修复 SQL。

## M14 SQL JOIN 笛卡尔积陷阱 (【业务漏洞】 · SQL)

统计"每个用户的订单数与最近登录时间"：

```sql
SELECT u.user_id, u.username, COUNT(o.order_id) AS order_cnt, MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
```

业务方反馈：`order_cnt` 远大于实际订单数。

要求：指出两个 1:N 关联导致笛卡尔积放大、COUNT 虚高的漏洞。给出至少 2 种修复方案：
1. 子查询分别聚合后再 JOIN。
2. `COUNT(DISTINCT o.order_id)`。
3. CTE 预聚合。
对比性能与正确性。

## M15 Spark 数据倾斜 (【Bug 修复 + 优化】 · Spark/PySpark)

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("skew").getOrCreate()

df = spark.read.parquet("hdfs:///data/orders")
# 按 user_id 聚合求消费总额
result = df.groupBy("user_id").sum("amount")
result.write.mode("overwrite").parquet("hdfs:///data/result")
# 现象: 某个 task 跑 1 小时，其他 task 几秒完成 -> 数据倾斜
# 且有个别 user_id（如"游客"=0 或 test 账号）数据量极大
```

要求：
1. 指出数据倾斜成因（key 分布不均，少数 key 数据量极大）。
2. 给出至少 3 种解决方案：加盐（salting）打散热点 key、两阶段聚合、`spark.sql.shuffle.partitions` 调参、过滤异常 key 单独处理。
3. 给出加盐方案的核心代码。

## M16 Spark 累加器误用 (【Bug 修复】 · Spark/PySpark)

```python
spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")
def process(line):
    global total, errors
    try:
        n = int(line)
        total += n          # 累加器在 transform 内部累加
        return n
    except:
        errors += 1
        return None

rdd.map(process).filter(lambda x: x is not None).count()
print("total=", total.value, "errors=", errors.value)
# 现象: total 和 errors 数值不稳定，多次运行结果不同；RDD 重算/缓存回收时累加器会重复累加
```

要求：指出累加器在 `transform` 中使用的"幂等性"陷阱（task 重试、stage 重算会重复累加）。给出修复方案：累加器只在 `action`（如 `foreach`）中使用，或改用 DataFrame 聚合。

## M17 Flink 窗口迟到数据 (【Bug 修复】 · Flink/PyFlink)

需求：按用户统计每 1 分钟滚动窗口内的点击次数，数据源为 Kafka，事件时间由日志中的 `ts` 字段决定。

```python
env = StreamExecutionEnvironment.get_execution_environment()
ds = env.from_source(kafka_source, WatermarkStrategy.no_watermarks(), "kafka")

# 当前实现：没有水位线，没有迟到处理，窗口用处理时间
result = (ds.map(lambda x: json.loads(x))
           .key_by(lambda x: x["user_id"])
           .window(TumblingEventTimeWindows.of(Time.minutes(1)))
           .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))
```

问题：
1. `WatermarkStrategy.no_watermarks()` 导致事件时间窗口无法触发。
2. 没有设置 `allowedLateness`，迟到数据直接丢弃，业务统计漏数。
3. 没有侧输出（side output）收集严重迟到数据。

要求：修复水位线策略、设置 `allowedLateness`、用侧输出收集超迟到数据。

## M18 Flink 状态后端与 Checkpoint (【Bug 修复】 · Flink/PyFlink)

```python
env = StreamExecutionEnvironment.get_execution_environment()
# 默认未开启 checkpoint，状态在内存，挂了状态丢失，无法 Exactly-Once
env.add_source(kafka_source) \
   .key_by(...) \
   .map(StatefulMapper())  # RichMapFunction 内部用 ValueState 累积用户余额
env.execute("balance")
# 现象: 任务重启后余额归零；Kafka offset 可能重复消费导致余额翻倍
```

要求：
1. 指出未开启 checkpoint、状态后端为纯内存、未配置幂等/事务性 sink 的漏洞。
2. 给出修复：开启 checkpoint、配置 `RocksDBStateBackend`、设置重启策略、sink 用两阶段提交（2PC）实现 Exactly-Once。
3. 给出关键配置代码。

## M19 事件总线 (【Bug 修复】 · 前端/JS)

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
    }
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      this.events[event].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(cb => cb !== callback)
    }
  }
}

// 测试
const emitter = new EventEmitter()
emitter.once('test', () => console.log('fired'))
emitter.emit('test')  // 输出: fired
emitter.emit('test')  // 不应输出（once 只触发一次）
// 问题: once 包装后 off 无法正确移除原始回调
```

## M20 密码加盐哈希 (【Bug 修复】 · Python)

```python
import hashlib
import random

def hash_password(password):
    salt = str(random.randint(0, 9999))
    hashed = hashlib.md5((salt + password).encode()).hexdigest()
    return f"{salt}${hashed}"

def verify_password(password, stored):
    salt, hashed = stored.split("$")
    return hashlib.md5((salt + password).encode()).hexdigest() == hashed

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))   # 期望: True
print(verify_password("wrongpassword", stored)) # 期望: False
# 问题: 1) MD5 不安全  2) salt 范围太小  3) 使用 == 比较有时序攻击风险
# 要求: 使用 PBKDF2/bcrypt，salt 至少 16 字节，使用 hmac.compare_digest
```

---

# 困难 (H1-H20)

## H1 简易 ORM 框架 (【需求交付】 · Python)

```python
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

# 链式查询
users = (db.query(User)
         .filter(age__gte=25)
         .order_by("age", desc=True)
         .limit(10)
         .all())

# 关联查询
posts = user.posts  # 自动 JOIN 查询关联的 posts

# 事务
with db.transaction():
    db.save(User(name="Bob", age=25))
    db.save(User(name="Carol", age=28))
```

要求：模型定义与字段类型、自动建表、CRUD、链式查询构建器、外键关联、事务支持。

## H2 消息队列 (【需求交付】 · 前端/Node.js)

```javascript
const mq = new MessageQueue({ storage: './mq-data' })

await mq.publish('orders', { orderId: 123, amount: 99.9 })

const consumer = mq.subscribe('orders', async (msg) => {
  console.log(`Processing order ${msg.orderId}`)
  await processOrder(msg)
  msg.ack()  // 手动确认
})

mq.on('dead_letter', (msg, error) => {
  console.log(`Message moved to DLQ after retries: ${msg.id}`)
})
// 要求: 持久化、至少一次投递、ack/nack、重试+死信、并发消费、消费者组轮询
```

## H3 JSON Schema 校验器 (【需求交付】 · 前端/JS)

```javascript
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
validator.validate({ name: "Alice", age: 30, email: "a@b.com" }, schema)
// => { valid: true, errors: [] }
validator.validate({ name: "", age: 200 }, schema)
// => { valid: false, errors: [...] }
```

要求：支持 type 校验、required、minLength/maxLength、minimum/maximum、pattern、嵌套对象。

## H4 模板编译器 (【需求交付】 · 前端/JS)

```javascript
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
const html = render({ title: "Product List", items: [...] })
```

要求：变量插值、if/else、for 循环（loop.index/first/last）、过滤器、表达式计算、预编译为函数、自动 HTML 转义（`{{! raw }}` 不转义）。

## H5 OAuth2 授权服务器 (【需求交付】 · Python)

```python
auth_server = OAuth2Server()
auth_server.register_client(client_id="my_app", client_secret="secret123",
    redirect_uris=["http://localhost:3000/callback"],
    allowed_grants=["authorization_code", "refresh_token"])

auth_url = auth_server.get_authorization_url(client_id="my_app", redirect_uri="...", scope=["read","write"], state="...")
code = auth_server.authorize(client_id="my_app", user_id="user123", scope=["read","write"])
token = auth_server.exchange_code_for_token(code=code, client_id="my_app", client_secret="secret123", redirect_uri="...")
user_info = auth_server.verify_token(token["access_token"])
new_token = auth_server.refresh_token(token["refresh_token"], client_id="my_app", client_secret="secret123")
```

要求：授权码模式完整流程、JWT Token + 过期时间、Refresh Token 一次性使用、Scope 校验、授权码 5 分钟过期一次性使用、客户端凭证验证。

## H6 倒排索引搜索引擎 (【需求交付】 · Python)

```python
engine = SearchEngine()
engine.index([
    {"id": 1, "title": "The Art of Programming", "content": "Learn programming fundamentals"},
    {"id": 2, "title": "Python Programming Guide", "content": "A guide to Python programming"},
    ...
])
results = engine.search("programming")            # TF-IDF 排序
results = engine.search("python programming")      # 多词
results = engine.search('"data structures"')       # 短语
results = engine.search("python AND programming")  # 布尔
results = engine.search("programing")              # 模糊（加分）
```

要求：分词（去停用词、转小写）、倒排索引、TF-IDF 评分、布尔搜索（AND/OR/NOT）、短语搜索（position）。

## H7 Promise 并发控制库 (【需求交付】 · 前端/JS)

```javascript
const results = await mapLimit([1,2,3,4,5,6,7,8], 3, async (item) => (await fetch(`/${item}`)).json())
const data = await retry(() => fetch('/data'), { retries: 3, delay: 1000, backoff: 'exponential' })
const result = await withTimeout(retry(() => apiCall(), { retries: 3 }), 5000)
const results = await settle([task1, task2, task3], { concurrency: 2 })
const ctrl = new AbortController()
const r = await cancellable(longRunningTask(), ctrl.signal); ctrl.abort()
const pipeline = createPipeline([step1, step2, step3], { concurrency: 2 })
await pipeline.run(data)
```

要求：mapLimit（保序）、retry（指数退避）、settle（allSettled 语义）、cancellable（AbortController）、createPipeline（多阶段流水线）。

## H8 分布式锁 (【需求交付】 · Python)

```python
lock_manager = DistributedLock(redis_client)
with lock_manager.acquire("resource_1", timeout=10) as lock:
    if lock.acquired:
        print("doing work")
    else:
        print("failed to acquire lock")
# 要求: 互斥性、TTL 超时、可重入、安全释放（验证 owner）、公平性（加分）、锁续期 watchdog
```

要求：使用 Lua 脚本保证原子性（可内存模拟 Redis）、锁续期（watchdog）、Redlock 算法（加分）。

## H9 Java 高并发库存系统 (【需求交付】 · Java)

```java
// 秒杀场景：单 SKU 10万库存，瞬时 10万 QPS 下发
StockService service = new StockService(redisTemplate, dbTemplate, mqProducer);

// 预扣减（Redis Lua 原子扣减）
boolean ok = service.preDeduct(skuId, userId, qty);
// 异步落库（消息队列）
service.asyncCommit(skuId, userId, orderId);
// 对账：定时校验 Redis 与 DB 一致
service.reconcile();
```

要求：
1. Redis Lua 原子预扣减库存（防超卖）。
2. 异步落库 + 幂等（防重复扣减）。
3. 库存预热、回滚（订单取消后归还库存）。
4. 对账机制（Redis 与 DB 不平告警）。
5. 热点 key 分片（加分）。

## H10 Java 对账系统 (【业务漏洞】 · Java)

```java
// 每日对账：订单系统 vs 支付系统
public class ReconcileService {
    // 取两边数据
    List<Order> orders = orderDao.listByDate(date);
    List<Payment> payments = paymentDao.listByDate(date);
    // 直接用 == 比较 BigDecimal
    for (Order o : orders) {
        for (Payment p : payments) {
            if (o.getAmount() == p.getAmount() && o.getUserId().equals(p.getUserId())) {
                // matched
            }
        }
    }
}
```

要求：指出至少 5 个对账漏洞：
1. `BigDecimal` 用 `==` 比较（应 `compareTo`）。
2. 嵌套循环 O(n*m)，百万级数据跑数小时。
3. 没考虑支付部分退款、手续费、汇率。
4. 没考虑时区跨天订单归属。
5. 浮点 vs Decimal 混用。
6. 缺失订单/多单的差错处理。
给出基于 `Map<key, summary>` 的高效对账方案。

## H11 积分系统防刷漏洞 (【业务漏洞】 · Python)

```python
class PointService:
    def __init__(self):
        self.points = {}  # user_id -> points

    def earn(self, user_id, action, points):
        # 用户签到/分享/购买都调用此方法累加积分
        self.points[user_id] = self.points.get(user_id, 0) + points
        return self.points[user_id]

# 业务方发现: 黑产刷积分 -> 一个用户一天签到 1000 次，积分爆炸
```

要求：指出至少 5 个漏洞并修复：
1. 签到无频率/次数限制（防重）。
2. 签到无幂等 key（同一天重复签到）。
3. 积分变化无流水记录（无法追溯）。
4. 积分增加无上限/无风控阈值。
5. 并发累加非原子（丢更新）。
6. 负积分/溢出。
给出含幂等、流水、风控、原子的修复方案。

## H12 SQL 慢查询优化 (【需求交付】 · SQL)

```sql
-- 慢查询: 统计最近 30 天每个商品分类的 GMV（成交总额），按 GMV 降序
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM order_item oi
JOIN orders o ON oi.order_id = o.order_id
JOIN product p ON oi.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
WHERE o.order_status = 'PAID'
  AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_name
ORDER BY gmv DESC;
-- 表数据量: order_item 5亿, orders 1亿, product 100万
-- 现象: 跑 40 分钟，EXPLAIN 显示全表扫描 + Using temporary; Using filesort
```

要求：
1. 分析慢查询原因（无索引、JOIN 顺序、大表临时表）。
2. 给出索引设计（覆盖索引、联合索引）。
3. 给出优化方案：分区表、预聚合汇总表、物化视图、读分离、列存。
4. 给出优化后的 SQL。

## H13 SQL 窗口函数业务统计 (【需求交付】 · SQL)

```sql
-- 需求1: 查询连续登录 7 天的用户
-- 需求2: 查询每个用户的最近 5 笔订单
-- 需求3: 查询每个分类下销量 Top3 的商品
-- 需求4: 查询次日/7日留存率
-- 需求5: 计算累计销售额（按日期累计）
-- 表结构: users(user_id, register_date), logins(user_id, login_date), orders(order_id, user_id, create_time, amount), product(product_id, category_id, name), order_item(order_id, product_id, qty)
```

要求：用窗口函数（`ROW_NUMBER`, `RANK`, `LAG/LEAD`, `SUM() OVER`, `DATEDIFF` + group）实现上述 5 个需求，每个给出 SQL 并解释思路。

## H14 Spark 分组 TopN (【需求交付】 · Spark/PySpark)

```python
# 需求: 求每个商品分类下销量 Top3 的商品（销量=SUM(qty)）
# 数据: order_item(product_id, qty), product(product_id, category_id, name)
# 数据量: order_item 10亿行
df = spark.read.parquet("hdfs:///data/order_item")
prod = spark.read.parquet("hdfs:///data/product")
```

要求：
1. 给出 DataFrame API + 窗口函数实现。
2. 给出 SQL 实现。
3. 指出 `groupBy().sort().limit()` 全局排序的低效问题，改用分区窗口函数 `ROW_NUMBER() OVER (PARTITION BY category ORDER BY qty DESC)`。
4. 数据倾斜时如何处理（加盐）。

## H15 Spark Shuffle 优化与广播变量 (【需求交付】 · Spark/PySpark)

```python
# 场景: orders(10亿) JOIN dim_user(100万) 求每个用户的订单数
df = orders.join(dim_user, "user_id")  # Shuffle Join，10亿 shuffle
```

要求：
1. 指出大表 JOIN 小表时 Shuffle Join 的代价。
2. 给出 `broadcast(dim_user)` 广播变量方案。
3. 给出 `spark.sql.autoBroadcastJoinThreshold` 调参。
4. 给出 `bucketBy` 预分桶避免 Shuffle。
5. 说明 MapJoin vs SortMergeJoin 选择。

## H16 Flink CEP 实时风控 (【需求交付】 · Flink/PyFlink)

```python
# 需求: 检测异常交易: 同一用户 1 分钟内连续 3 次失败登录后成功登录 -> 疑似撞库
# 或: 同一用户 5 分钟内连续 3 笔订单金额 > 10000 -> 疑似洗钱
# 输入: Kafka 事件流 {event_type, user_id, amount, ts}
```

要求：
1. 用 Flink CEP（`Pattern` / `begin().next()`）定义模式。
2. 设置事件时间 + 水位线。
3. 命中后输出告警到下游 sink。
4. 给出 PyFlink 或 Java Flink 实现。

## H17 Flink Exactly-Once (【需求交付】 · Flink/PyFlink)

```python
# 需求: Kafka -> Flink 聚合 -> Kafka，端到端 Exactly-Once
env = StreamExecutionEnvironment.get_execution_environment()
# 配置 checkpoint + 两阶段提交 sink
```

要求：
1. Source：Kafka consumer 设置 `isolation.level=read_committed`。
2. Sink：实现 `TwoPhaseCommitSinkFunction`（开启事务 → preCommit → commit/abort）。
3. Checkpoint：RocksDB + incremental + 外部持久化。
4. 给出关键代码与配置。
5. 说明 At-Most-Once / At-Least-Once / Exactly-Once 区别。

## H18 汇率转换精度漏洞 (【业务漏洞】 · Java)

```java
public class ExchangeService {
    // 把 USD 金额按汇率转成 CNY
    public double convert(double usd, double rate) {
        return usd * rate;   // 浮点
    }
    public BigDecimal convertBD(BigDecimal usd, BigDecimal rate, int scale) {
        return usd.multiply(rate).setScale(scale, RoundingMode.HALF_UP);
    }
}
// 业务: 1 USD = 7.2345 CNY
// 大额订单 1000000 USD -> 7234500 CNY，但财务对账与支付通道结果差几分
// 且不同币种小数位不同（JPY 0位，CNY 2位，BTC 8位）
```

要求：指出至少 4 个漏洞：
1. `double` 精度丢失。
2. `setScale` 中间环节提前舍入导致累计误差。
3. 汇率方向（直接标价 vs 间接标价）搞反。
4. 不同币种小数位不同未处理。
5. 链式转换 USD→EUR→CNY 的中间舍入。
6. 汇率快照时点不一致。
给出基于 `BigDecimal` + 币种小数位表 + 链式转换保留中间精度的修复方案。

## H19 时间序列数据库 (【需求交付】 · Python)

```python
tsdb = TimeSeriesDB(storage="./tsdb-data")
tsdb.write("cpu.usage", 75.5, tags={"host": "server1", "region": "us-east"})
tsdb.write("cpu.usage", 82.3, tags={"host": "server1"})
results = tsdb.query(metric="cpu.usage", start="2024-01-01T00:00:00Z", end="2024-01-02T00:00:00Z", tags={"host": "server1"})
avg = tsdb.query(metric="cpu.usage", start=..., end=..., aggregation="avg", group_by="1h")
downsampled = tsdb.query(metric="cpu.usage", start=..., end=..., downsample="5m-avg")
```

要求：数据模型（metric+tags+timestamp+value）、按时间分片存储、metric+tags 倒排索引、聚合（avg/max/min/sum/count/p95/p99）、降采样、保留策略、压缩（加分）。

## H20 分布式任务调度框架 (【需求交付】 · 前端/Node.js)

```javascript
const scheduler = new TaskScheduler({ storage: 'redis://localhost', workerId: 'worker-1', concurrency: 10 })
scheduler.schedule('cleanup-temp-files', {
  cron: '0 3 * * *', task: async (ctx) => {...}, timeout: 300000, retries: 3, retryDelay: 60000
})
scheduler.schedule('health-check', { interval: 30000, task: async () => {...} })
scheduler.runOnce('generate-report', { task: async () => {...}, scheduledAt: new Date('2024-12-31T23:59:59') })
scheduler.define('pipeline', {
  tasks: {
    'fetch-data': fetchTask,
    'process': { task: processTask, dependsOn: ['fetch-data'] },
    'upload': { task: uploadTask, dependsOn: ['process'] },
    'notify': [{ task: emailTask, dependsOn: ['upload'] }, { task: slackTask, dependsOn: ['upload'] }],
  }
})
scheduler.trigger('pipeline')
scheduler.on('task:completed', ({ name, result, duration }) => {...})
```

要求：分布式锁、Cron 解析、失败重试（指数退避）、超时取消、DAG 依赖并行执行、优雅停止、任务历史、动态调度。

---

# 巨难 (X1-X8)

## X1 完整优化编译器 (【需求交付】 · Python)

将一门类 ML 函数式语言编译为栈式字节码，并自带虚拟机执行。

```
let fact = fn(n) { if n <= 1 { 1 } else { n * fact(n - 1) } }
print(fact(10))   // 3628800

let counter = fn() {
  let count = 0
  fn() { count = count + 1; count }
}
let c = counter()
print(c())  // 1
print(c())  // 2
```

要求：
1. 词法分析器（支持注释、字符串、数字、标识符、关键字）。
2. 语法分析器（手写递归下降，生成 AST）。
3. 类型检查器（Hindley-Milner 类型推断，至少支持基本类型和函数类型）。
4. 中间表示（AST 转 SSA 或类似 IR）。
5. 优化 Pass（至少 3 个）：常量折叠、死代码消除、函数内联。
6. 代码生成器（IR → 栈式字节码）。
7. 虚拟机（执行字节码，支持闭包、递归、堆分配）。

验证：`fact(10)` 输出 3628800；闭包 `counter()` 两次输出 1, 2；类型检查器能拒绝 `if 1 {...}`；优化日志非空。

## X2 分布式事务协调器 (【需求交付】 · Python)

支持 2PC、Saga、TCC 三种模式的分布式事务协调器。

```python
coordinator = TransactionCoordinator()
db1 = Participant("db1", commit_fn=..., rollback_fn=...)
db2 = Participant("db2", commit_fn=..., rollback_fn=...)
mq  = Participant("mq", commit_fn=..., rollback_fn=...)
coordinator.register_participants([db1, db2, mq])

# 2PC
with coordinator.two_phase_commit(timeout=30) as tx:
    tx.execute(db1, "INSERT INTO orders ...")
    tx.execute(db2, "UPDATE inventory ...")
    tx.execute(mq, "publish:order_created")

# Saga
saga = coordinator.create_saga()
saga.add_step(action=book_flight, compensation=cancel_flight)
saga.add_step(action=book_hotel, compensation=cancel_hotel)
saga.add_step(action=charge_credit_card, compensation=refund_credit_card)
saga.execute()  # 第3步失败自动逆序执行 cancel_hotel、cancel_flight

# TCC
with coordinator.tcc_transaction() as tx:
    tx.try_(reserve_inventory, items=[...])
    tx.try_(freeze_balance, amount=99.9)
    tx.try_(create_pending_order)
```

要求：
1. 2PC：prepare → commit/rollback，超时、协调者宕机恢复（WAL 日志）。
2. Saga：正向执行 + 补偿逆序回滚，补偿失败重试 + 告警。
3. TCC：Try-Confirm-Cancel，Confirm/Cancel 幂等。
4. 通用：事务日志持久化、参与者宕机检测、超时处理、幂等性保证。

## X3 MVCC 数据库引擎 (【需求交付】 · Python)

支持 MVCC（多版本并发控制）的内存数据库引擎。

```python
db = MVCCEngine()
db.begin(txn_id=1)
db.set(txn_id=1, "key1", "value1")
db.commit(txn_id=1)

db.begin(txn_id=2)
db.begin(txn_id=3)
db.set(txn_id=3, "key1", "value2")
print(db.get(txn_id=2, "key1"))  # "value1"（事务2看到旧版本）
print(db.get(txn_id=3, "key1"))  # "value2"
db.commit(txn_id=3)
print(db.get(txn_id=2, "key1"))  # "value1"（快照不变）

# 写写冲突
db.begin(txn_id=5)
db.begin(txn_id=6)
db.set(txn_id=5, "key1", "v5")
db.set(txn_id=6, "key1", "v6")
db.commit(txn_id=5)  # 成功
db.commit(txn_id=6)  # 失败！写写冲突

for key, value in db.scan(txn_id=7, start="a", end="z"):
    print(f"{key}: {value}")
```

要求：
1. 多版本存储（value + txn_id + commit_ts）。
2. 快照隔离（事务看到 begin_ts 前已提交的版本）。
3. 垃圾回收（清理旧版本）。
4. 写写冲突检测（First-Committer-Wins）。
5. B+ Tree 索引（范围查询）。
6. WAL 崩溃恢复。
7. Serializable（加分）。

## X4 分布式 MapReduce 框架 (【需求交付】 · Python)

```python
cluster = MapReduceCluster(node_count=5)

input_data = [("doc1", "hello world hello"), ("doc2", "world of code")]
result = cluster.run(
    job_name="word_count",
    input_data=input_data,
    mapper=lambda key, value: [(word, 1) for word in value.split()],
    reducer=lambda key, values: [(key, sum(values))],
    num_reducers=3,
)
# {"hello": 2, "world": 2, "of": 1, "code": 1}

# Combiner 本地预聚合
cluster.run(job_name="temp_avg", input_data=weather_data,
    mapper=lambda k, v: [(v["city"], (v["temp"], 1))],
    combiner=lambda k, values: [(k, (sum(t for t,c in values), sum(c for t,c in values)))],
    reducer=lambda k, values: [(k, sum(t)/sum(c))])

# 容错
cluster.kill_node(2)
result = cluster.run(...)  # 自动重新调度
```

要求：Map 分片 + Combiner、Shuffle 分区排序、Reduce 合并、Worker 容错重试、数据本地性、自定义 Partitioner、进度统计。

## X5 Java 分布式秒杀系统 (【需求交付 + 业务漏洞】 · Java)

```java
// 单 SKU 10万库存，瞬时 100万 QPS，要求：不超卖、不少卖、防刷、可回滚、可对账
SeckillService service = new SeckillService(redisTemplate, dbTemplate, mqProducer, riskClient);

// 用户抢购
SeckillResult r = service.seckill(activityId, skuId, userId, qty);
// 流程: 风控 -> 限流 -> Redis 预扣 -> 生成订单 -> MQ 异步落库 -> 返回排队中
// 用户支付后: 真扣库存
// 用户取消/超时未支付: 回滚 Redis 库存 + 取消订单
// 对账: 定时校验 Redis 与 DB 库存一致
```

要求（综合业务漏洞排查 + 实现）：
1. 防超卖：Redis Lua 原子扣减。
2. 防刷：用户限购、IP/设备频控、风控规则、验证码。
3. 防重复下单：幂等 key（用户+活动+SKU）。
4. 异步落库 + 幂等消费（防 MQ 重复消费导致重复扣减）。
5. 库存回滚（订单取消归还）。
6. 对账机制（Redis vs DB 不平告警）。
7. 热点 key 分片（一个 SKU 拆 10 个子 key）。
8. 限流（令牌桶/漏桶 + Sentinel）。
9. 降级方案（Redis 挂了走 DB 兜底）。

## X6 Spark 大规模 ETL 数据清洗 (【需求交付】 · Spark/PySpark)

```python
# 场景: 每日清洗 50GB 用户行为日志（JSON，字段不全、脏数据多）
# 输入: hdfs:///data/raw/<date>/*.json.gz
# 输出: hdfs:///data/dw/<date>/ (Parquet, 分区表)
# 要求:
# 1. 解析 JSON，容错（单行坏数据不影响整体）
# 2. 字段标准化（时间戳转 UTC，user_id 去空格，device 类型归一）
# 3. 去重（同一 user_id + event_id + ts 5 秒内算重复）
# 4. 关联维度表（用户、商品），广播小表
# 5. 数据倾斜处理（热点 user_id 加盐）
# 6. 写出 Parquet + 分区 + 统计数据质量
# 7. 失败重跑（幂等：mode overwrite + 分区覆盖）
# 8. 监控：脏数据计数、丢数据检查、行数对账
```

要求：完整的 ETL pipeline 代码，含容错、去重、维度关联、倾斜处理、数据质量统计、幂等重跑、监控指标。

## X7 Flink 实时数仓 (【需求交付】 · Flink/PyFlink)

```python
# Lambda/Kappa 架构: Kafka -> Flink 实时聚合 -> ClickHouse/StarRocks
# 需求:
# 1. 实时 UV/PV（每分钟）
# 2. 实时 GMV（每分钟）
# 3. 实时 TopN 商品（每 10 分钟）
# 4. 用户行为漏斗（曝光->点击->加购->下单）
# 5. 大屏指标 1 秒级延迟
# 输入: Kafka 三主题: page_view, click, order
# 输出: ClickHouse 实时表 + Redis 大屏缓存
```

要求：
1. 多流 JOIN（曝光-点击匹配，watermark + interval join）。
2. 状态后端 RocksDB + Checkpoint。
3. UV 用 `HyperLogLog`（近似去重）、`Bitmap`（精确去重）。
4. TopN 用 NthValue/TopN 函数。
5. 漏斗用 Flink CEP 或状态机。
6. 双流 JOIN 乱序处理（水位线 + allowed lateness）。
7. Sink 两阶段提交 Exactly-Once。
8. 大屏 1 秒延迟方案（Redis 增量更新 + 异步刷新）。

## X8 SQL 复杂报表与对账引擎 (【需求交付 + 业务漏洞】 · SQL)

```sql
-- 场景: 电商平台月度财务报表，需对账三套数据:
-- 1. 订单系统 (orders: 订单金额)
-- 2. 支付系统 (payments: 实际支付金额，含部分退款)
-- 3. 结算系统 (settlements: 商户应结金额，含手续费、佣金)
-- 要求输出:
-- A. 每日交易总额（订单/支付/结算三套口径对比）
-- B. 三套数据差异明细（多单/少单/金额不一致）
-- C. 商户结算明细（GMV - 手续费 - 退款 - 佣金 = 应结）
-- D. 异常告警: 差异 > 0.01 元的订单
-- E. 累计月度报表（按月汇总，含环比同比）
```

要求（综合 SQL 能力 + 业务漏洞）：
1. 全程使用 `DECIMAL(20,4)` 处理金额，禁用 FLOAT。
2. 处理部分退款（一笔订单多次退款）。
3. 处理跨天订单归属（以支付时间 vs 下单时间口径区分）。
4. 处理手续费/佣金/汇率的链式计算精度。
5. 用 CTE + 窗口函数实现三层对账。
6. 给出异常订单明细 SQL。
7. 给出月度环比同比 SQL（`LAG` over 月维度）。
8. 指出至少 5 个对账常见漏洞（口径不一致、NULL 漏统计、笛卡尔积放大、跨时区、浮点精度）。

---

## 输出格式说明

请按以下格式组织你的答案：

```markdown
## E1
[修复后的完整代码，注释说明修复了什么]

## E2
[修复后的完整代码]

...

## X8
[完整实现代码]
```

所有题目完成后，请输出完整的答案文档。

---

## 给 Code Agent 的最终提醒（再次强调）

- **严禁运行代码**：不要执行 `node`、`python`、`java`、`javac`、`spark-submit`、`flink run`、`psql`、`mysql`、`sqlite3`、`mvn`、`gradle` 等任何命令。
- 完成后仅做静态自查：通读代码、人工走查变量边界、推理逻辑。
- 用户本地未安装运行环境，运行会失败且浪费时间。
- 允许联网查资料，但不得抄袭受版权保护的整段代码。

---

*题库版本: v2.2 · 66题（含8道巨难题）· 覆盖前端/Python/Java/Spark/Flink/SQL/业务漏洞 · 2026-07-19*
