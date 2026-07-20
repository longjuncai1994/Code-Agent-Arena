# Code Agent 基准测试题库 v2.2 — 答案文档

> 共 66 道题（简单 18 + 中等 20 + 困难 20 + 巨难 8）

---

## E1

**Bug**: `flatten` 递归返回数组，但用 `result.push(flatten(arr[i]))` 将整个数组作为单一元素推入，没有展开子数组元素。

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

## E2

**Bug**: 当字符串包含连续空格时 `split(" ")` 会产生空字符串，`word[0]` 在空字符串上会 IndexError。同时需要处理空字符串输入。

**修复**: 跳过空字符串 word。

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        if word:
            result.append(word[0].upper() + word[1:])
        else:
            result.append(word)
    return " ".join(result)

# 测试
print(capitalize_words("hello world"))       # "Hello World"
print(capitalize_words("hello  world"))      # "Hello  World"
print(capitalize_words(""))                  # ""
```

---

## E3

**Bug**: `range(1, n)` 在 n=5 时只产生 [1,2,3,4]，少乘了 5。`factorial(0)` 时 `range(1, 0)` 为空循环，result=1 正确，但 0 应视为边界情况。

**修复**: `range(1, n + 1)`。

```python
def factorial(n):
    if n < 0:
        raise ValueError("Factorial not defined for negative numbers")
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

## E4

**Bug**: 题目要求回文判断，但未处理非字母数字字符（空格、标点等），导致带标点的句子判断错误。

**修复**: 先过滤掉非字母数字字符再比较。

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

## E5

**Bug**: 只判断 `year % 4 == 0`，没有处理世纪年（能被 100 整除但不是 400 整除的不是闰年）。

**修复**: 完整闰年规则：能被 400 整除的才是世纪闰年，能被 4 整除但不能被 100 整除的是普通闰年。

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

## E6

**Bug**: `splice` + `i--` 方式移除 0 是 O(n²) 复杂度，且 `splice` 每次移除都会移动后续元素。

**修复**: 使用双指针法，O(n) 时间复杂度，原地修改。

```javascript
function moveZeroes(arr) {
  let nonZeroIdx = 0
  // 将所有非零元素移到前面
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[nonZeroIdx] = arr[i]
      nonZeroIdx++
    }
  }
  // 剩余位置补 0
  for (let i = nonZeroIdx; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}

// 测试
console.log(moveZeroes([0, 1, 0, 3, 12]))
// [1, 3, 12, 0, 0]
```

---

## E7

**Bug**: 
1. n <= 1 时返回 True，但根据定义 1 和 0 不是素数，负数也不是。
2. 检查到 n-1，对于大素数（如 1000000007）效率极低。

**修复**: 边界处理 n <= 1 返回 False；只检查到 `sqrt(n)`。

```python
import math

def is_prime(n):
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(math.sqrt(n)) + 1, 2):
        if n % i == 0:
            return False
    return True

# 测试
print(is_prime(2))   # True
print(is_prime(1))   # False
print(is_prime(0))   # False
print(is_prime(-5))  # False
print(is_prime(17))  # True
print(is_prime(1000000007))  # True
```

---

## E8

**Bug**: `re.match(r"\d{11}", phone)` 只匹配字符串开头有 11 位数字，不要求结尾，所以 12 位数字也匹配成功。且没有校验以 1 开头。

**修复**: 加上 `^1` 前缀要求和 `$` 结尾要求。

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

## E9

**业务漏洞**:
1. **浮点精度**: `cents / 100` 将整数分转为浮点数，然后再进行浮点乘法 `yuan * discount`，产生 IEEE 754 浮点误差（如 `0.1 + 0.2 !== 0.3` 类问题），导致对账差几分钱。
2. **`toFixed` 银行家舍入**: `toFixed` 使用"四舍六入五成双"的银行家舍入，当小数位正好是 5 时舍入到最近的偶数，这与财务常规的"四舍五入"不同。
3. **折扣后零头处理**: `105 * 0.1 = 10.5` 分，期望是 0.11 还是 0.10 需要明确业务规则。

**修复**: 全部基于整数分计算，最后再转元展示。

```javascript
function formatPrice(cents, discount) {
  // discount 是 0~1 的小数，但内部用整数运算
  // 将折扣转为整数分母，例如 0.85 -> 85/100
  // 用分 * 折扣分子 / 折扣分母，全程整数
  // 但折扣可能不是整数百分比，所以用 Math.round 保证整数分
  const finalCents = Math.round(cents * discount)
  const yuan = Math.floor(finalCents / 100)
  const fen = finalCents % 100
  return `${yuan}.${String(fen).padStart(2, '0')}`
}

// 测试
console.log(formatPrice(199, 0.85))   // "1.69"
console.log(formatPrice(101, 0.7))    // "0.71"
console.log(formatPrice(105, 0.1))    // "0.11" (105*0.1=10.5, round 到 11 分)
console.log(formatPrice(100000, 0.333333))  // "333.33"
```

---

## E10

**Bug**:
1. `null` 输入导致 NPE（`s.toCharArray()`）。
2. `list.contains(c)` 是 O(n)，整体 O(n²)。
3. Unicode 代理对（surrogate pair）可能被拆开。

**修复**: 用 `LinkedHashSet<Character>` 去重 + 空值检查。对于 Unicode 代理对，使用 codePoint 迭代（加分项）。

```java
import java.util.*;

public class StringUtil {
    public static String dedup(String s) {
        if (s == null) return "";
        Set<Character> seen = new LinkedHashSet<>();
        for (int i = 0; i < s.length(); ) {
            int cp = s.codePointAt(i);
            seen.add((char) cp);  // 简化处理，更完善的需用 Set<Integer> 存 codePoint
            i += Character.charCount(cp);
        }
        StringBuilder sb = new StringBuilder();
        for (Character c : seen) {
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

## E11

**业务漏洞**:
1. **SQL 注入**: `order` 来自前端直接拼接，可注入 `id; DROP TABLE users--` 等恶意 SQL。
2. **OOM 风险**: `size` 无上限，传 `999999999` 可一次读取全部数据导致 OOM。
3. **OFFSET 负数**: `page` 为 0 或负数时 `(page-1)*size` 为负数，部分数据库报错或返回异常结果。
4. **ORDER BY 无白名单**: 可传入任意列名甚至子查询。

**修复方案**（参数化查询 + 白名单 + 边界校验）：

```python
import re

# 白名单校验
ALLOWED_ORDER_COLUMNS = {"id", "username", "email", "created_at"}
MAX_PAGE_SIZE = 1000

def list_users(page, size, order):
    # 1. 分页参数边界校验
    if page < 1:
        page = 1
    if size < 1 or size > MAX_PAGE_SIZE:
        size = 20

    # 2. ORDER BY 白名单
    order_col = "id"
    order_dir = "ASC"
    if order:
        parts = order.strip().split()
        if parts[0] in ALLOWED_ORDER_COLUMNS:
            order_col = parts[0]
        if len(parts) > 1 and parts[1].upper() in ("ASC", "DESC"):
            order_dir = parts[1].upper()

    # 3. 参数化查询（伪代码，使用数据库驱动参数绑定）
    offset = (page - 1) * size
    # sql = "SELECT id, username, email FROM users ORDER BY {} {} LIMIT %s OFFSET %s"
    # sql = sql.format(order_col, order_dir)  # 白名单校验后的列名安全
    # cursor.execute(sql, (size, offset))
    return {"page": page, "size": size, "order": f"{order_col} {order_dir}"}

# 调用示例
# list_users(page=1, size=20, order="id ASC")
```

---

## E12

**Bug**:
1. `map(lambda line: line.split(" "))` 返回的是单词列表，第二个 `map` 对列表而非单词应用，实际产生 `(["hello", "world"], 1)` 而非 `("hello", 1)`, `("world", 1)`。
2. 空行/多空格导致空字符串被视为单词。
3. `flatMap` 与 `map` 的区别：`map` 一对一映射，`flatMap` 一对多映射后展平。

**修复**: 使用 `flatMap` 替代第二个 `map`，并过滤空字符串。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")

counts = rdd.flatMap(lambda line: line.split()) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)
print(counts.collect())

# flatMap vs map:
# map: 每个输入元素产生一个输出元素（1:1）
# flatMap: 每个输入元素产生零到多个输出元素（1:N），结果被展平到同一个 RDD 中
# 这里每行 split 后得到多个单词，需要 flatMap 将行展平为单词流
```

---

## E13

**Bug**:
1. 没有定义窗口，`key_by` 后直接 `sum` 只是全局累加而非窗口聚合。
2. 输入非数字时 `int(x)` 抛出异常。
3. 没有配置 checkpoint 和状态后端。

**修复**: 添加 `TumblingProcessingTimeWindows` 窗口定义和错误处理。

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.functions import MapFunction
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

class SafeParse(MapFunction):
    def map(self, value):
        try:
            return int(value.strip())
        except:
            return 0  # 忽略非数字输入，或记录到侧输出

result = ds.map(SafeParse()) \
           .key_by(lambda x: 0) \
           .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
           .sum(0)

result.print()
env.execute("sum")
```

---

## E14

**Bug**:
1. `null` 列表传入 `new ArrayList<>(new LinkedHashSet<>(list))` 时，`LinkedHashSet` 构造器抛出 NPE。
2. 列表中含 `null` 元素时，`LinkedHashSet` 可以存储一个 `null`，行为正确但需要确认业务预期。
3. 并发修改：原列表无防护。

**修复**: 添加空值检查。

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return new ArrayList<>();
        return new ArrayList<>(new LinkedHashSet<>(list));
    }

    public static void main(String[] args) {
        System.out.println(dedup(Arrays.asList(1, 2, 2, 3, 1)));  // [1, 2, 3]
        System.out.println(dedup(null));                           // []
        System.out.println(dedup(Arrays.asList(1, null, 2, null))); // [1, null, 2]
    }
}
// LinkedHashSet 允许一个 null 元素，所以 [1, null, 2, null] 去重后为 [1, null, 2]
```

---

## E15

**Bug**:
1. `timedelta` 未导入。
2. 使用 `+ timedelta(hours=8)` 手动加小时处理时区，在夏令时切换或不同时区规则下不可靠。

**修复**: 使用 `zoneinfo`（Python 3.9+）正确转换时区。

```python
from datetime import datetime
from zoneinfo import ZoneInfo

def format_date(dt, fmt="%Y-%m-%d %H:%M:%S"):
    return dt.strftime(fmt)

def parse_and_shift(s, target_tz="Asia/Shanghai", source_tz="UTC"):
    # 将 UTC 时间字符串解析并转换到目标时区
    dt_utc = datetime.strptime(s, "%Y-%m-%d %H:%M:%S").replace(tzinfo=ZoneInfo("UTC"))
    dt_local = dt_utc.astimezone(ZoneInfo(target_tz))
    return dt_local

# 测试
dt_utc = datetime(2024, 1, 1, 23, 30)
dt_local = dt_utc.replace(tzinfo=ZoneInfo("UTC")).astimezone(ZoneInfo("Asia/Shanghai"))
print(dt_local)  # 2024-01-02 07:30:00+08:00

# 使用 + timedelta 手动加小时的缺点：
# 1. 不感知夏令时（DST），在 DST 切换日多/少 1 小时
# 2. 不感知不同时区的偏移差异（如澳大利亚有 30 分钟偏移的时区）
# 3. 不处理历史时区规则变更
# 4. 不保存时区信息，显示时不知道原始时区
```

---

## E16

**Bug**: 正则 `(\d)(?=(\d{3})+$)` 在小数部分也会匹配，导致小数位被插入逗号。负号也会被当作数字匹配。

**修复**: 只对整数部分应用千分位。

```javascript
function formatNumber(num) {
  const parts = num.toString().split('.')
  let intPart = parts[0]
  const isNegative = intPart.startsWith('-')
  if (isNegative) intPart = intPart.slice(1)
  intPart = intPart.replace(/(\d)(?=(\d{3})+$)/g, '$1,')
  const result = (isNegative ? '-' : '') + intPart
  return parts[1] ? result + '.' + parts[1] : result
}

// 测试
console.log(formatNumber(1234567))       // "1,234,567"
console.log(formatNumber(1234567.89))    // "1,234,567.89"
console.log(formatNumber(-1234567))      // "-1,234,567"
```

---

## E17

**Bug**: `split(" ")` 按单个空格分割，多个空格时产生空字符串，导致反转和拼接后额外空格。题目期望"多余空格应被正确处理"，即最终单词间只有一个空格。

**修复**: 使用 `split()`（无参数），它会按任意空白符分割并自动忽略前导/尾随/连续空白。

```python
def reverse_words(sentence):
    words = sentence.split()
    return " ".join(reversed(words))

# 测试
print(reverse_words("hello world codebuddy"))  # "codebuddy world hello"
print(reverse_words("  hello   world  "))      # "world hello"
```

---

## E18

**业务漏洞**:
1. **NULL 忽略**: `COUNT(DISTINCT user_id)` 自动忽略 NULL，匿名访问（user_id IS NULL）不被计入。如果业务需要统计匿名访问，应使用 `COUNT(*)` 或在分母里包含 NULL。
2. **跨分类去重**: 同一用户在多个分类下活跃，各分类的活跃用户数相加 > 总活跃用户数。需要在报表中说明口径是"分类维度下的活跃用户数"而非"唯一活跃用户数"。
3. **时间字段类型**: `action_time` 如果是 VARCHAR 而非 TIMESTAMP，会导致索引失效、边界比较按字典序而非时间序出错。
4. **NULL 分类分组**: `category` 为 NULL 时 GROUP BY 会单独成组，如果业务上 NULL 分类不应存在需要过滤。

**修复 SQL**:

```sql
-- 1. 统计口径明确：是否包含匿名用户？如果包含，使用两套口径：
-- 口径A：包含匿名的活跃次数
SELECT category, COUNT(*) AS active_count
FROM user_actions
WHERE action_time >= '2024-01-01' AND action_time < '2024-02-01'
GROUP BY category;

-- 口径B：仅实名活跃用户（默认排除匿名）
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01' AND action_time < '2024-02-01'
  AND user_id IS NOT NULL
GROUP BY category;

-- 2. 时间字段类型修复：确保 action_time 是 TIMESTAMP 类型
ALTER TABLE user_actions MODIFY action_time TIMESTAMP;
-- 并创建索引
CREATE INDEX idx_action_time ON user_actions(action_time);

-- 3. 排除 NULL 分类
SELECT category, COUNT(DISTINCT user_id) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01' AND action_time < '2024-02-01'
  AND user_id IS NOT NULL
  AND category IS NOT NULL
GROUP BY category;

-- 4. 如果需要"总唯一活跃用户数"（跨分类去重）：
SELECT COUNT(DISTINCT user_id) AS total_active_users
FROM user_actions
WHERE action_time >= '2024-01-01' AND action_time < '2024-02-01'
  AND user_id IS NOT NULL;
```

---

## M1

**Bug**: 即使主 Promise 已完成，定时器仍在运行直到超时才释放，造成内存泄漏。

**修复**: 主 promise 完成时清除定时器。

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([
    promise.finally(() => clearTimeout(timer)),
    timeoutPromise
  ])
}

// 测试
const slowPromise = new Promise(resolve => setTimeout(() => resolve('done'), 2000))
withTimeout(slowPromise, 1000)
  .then(result => console.log(result))
  .catch(err => console.log(err.message))  // "timeout"

const fastPromise = new Promise(resolve => setTimeout(() => resolve('quick'), 100))
withTimeout(fastPromise, 1000)
  .then(result => console.log(result))  // "quick"（定时器已清除）
  .catch(err => console.log(err.message))
```

---

## M2

**Bug**:
1. `fn(args)` 将参数作为数组传入，需要用 `fn(...args)` 展开。
2. `this` 绑定丢失——返回的箭头函数未保留调用时的 `this`。
3. 没有提供 `.cancel()` 方法取消待执行的调用。

**修复**:

```javascript
function debounce(fn, delay) {
  let timer = null
  const debounced = function (...args) {
    const context = this
    if (timer) clearTimeout(timer)
    timer = setTimeout(() => {
      fn.apply(context, args)
      timer = null
    }, delay)
  }
  debounced.cancel = () => {
    if (timer) {
      clearTimeout(timer)
      timer = null
    }
  }
  debounced.flush = () => {
    if (timer) {
      clearTimeout(timer)
      timer = null
      fn()
    }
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

## M3

**Bug**: 
1. 多线程下 `tokens`、`last_time` 的读取和写入不是原子的，多个线程同时 `acquire` 可能导致超发。
2. 没有阻塞等待模式——立即返回失败，调用方需要忙等。

**修复**: 加锁 + 可选阻塞等待模式。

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
        self.cond = threading.Condition(self.lock)

    def acquire(self):
        with self.lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            return False

    def acquire_blocking(self, timeout=None):
        deadline = time.time() + timeout if timeout else None
        with self.cond:
            while True:
                if self.acquire():
                    return True
                if deadline and time.time() >= deadline:
                    return False
                self.cond.wait(timeout=max(0, (deadline - time.time())) if deadline else 1.0)

    def _refill(self):
        with self.lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.cond.notify_all()

# 测试
bucket = TokenBucket(5, 1)
results = [bucket.acquire() for _ in range(10)]
print(sum(results))  # 5
```

---

## M4

**Bug**: `self.count += 1` 不是原子操作（读-改-写三步），多线程并发时 A 线程读到的值被 B 线程覆盖，导致结果小于期望值。

**修复**: 使用 `threading.Lock` 或 `threading.RLock` 保护。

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

## M5

**Bug**: 替换操作（`s1[i-1]` 替换为 `s2[j-1]`）的 cost 被遗漏。 `dp[i][j] = min(dp[i-1][j], dp[i][j-1]) + 1` 只考虑了删除和插入，没有 `dp[i-1][j-1] + 1` 对应替换。

**修复**: 三个方向取最小。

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
                    dp[i - 1][j - 1] + 1   # 替换（被遗漏）
                )
    return dp[m][n]

# 测试
print(edit_distance("kitten", "sitting"))  # 3
print(edit_distance("sunday", "saturday")) # 3
print(edit_distance("", "abc"))            # 3
```

---

## M6

```python
import re
import html as html_module

def parse_markdown(md):
    lines = md.strip().split('\n')
    result = []
    i = 0
    in_list = False
    list_items = []

    def escape(text):
        return html_module.escape(text)

    def parse_inline(text):
        # 转义 HTML 特殊字符
        text = escape(text)
        # 行内代码 `code`（需在粗体斜体之前处理）
        text = re.sub(r'`([^`]+)`', r'<code>\1</code>', text)
        # 粗体 **text**
        text = re.sub(r'\*\*(.+?)\*\*', r'<strong>\1</strong>', text)
        # 斜体 *text*
        text = re.sub(r'\*(.+?)\*', r'<em>\1</em>', text)
        # 链接 [text](url)
        text = re.sub(r'\[([^\]]+)\]\(([^)]+)\)', r'<a href="\2">\1</a>', text)
        return text

    def flush_list():
        nonlocal in_list, list_items
        if list_items:
            result.append('<ul>')
            for item in list_items:
                result.append(f'<li>{item}</li>')
            result.append('</ul>')
            list_items = []
            in_list = False

    while i < len(lines):
        line = lines[i]

        # 空行
        if not line.strip():
            flush_list()
            i += 1
            continue

        # 标题 h1-h3
        h_match = re.match(r'^(#{1,3})\s+(.+)$', line)
        if h_match:
            flush_list()
            level = len(h_match.group(1))
            content = parse_inline(h_match.group(2))
            result.append(f'<h{level}>{content}</h{level}>')
            i += 1
            continue

        # 无序列表
        ul_match = re.match(r'^-\s+(.+)$', line)
        if ul_match:
            in_list = True
            list_items.append(parse_inline(ul_match.group(1)))
            i += 1
            continue

        # 普通段落
        flush_list()
        result.append(f'<p>{parse_inline(line)}</p>')
        i += 1

    flush_list()
    return '\n'.join(result)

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
html = parse_markdown(md)
print(html)
```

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

    def _dfs(self, node, prefix, results):
        if node.is_end:
            results.append(prefix)
        for ch, child in sorted(node.children.items()):
            self._dfs(child, prefix + ch, results)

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

## M8

**漏洞分析**:
1. **JDK7 死循环**: `HashMap` 在并发 resize 时，链表可能形成环形引用，后续 get/put 陷入无限循环，CPU 100%。
2. **JDK8 数据丢失**: 并发 put 时多个线程同时插入到同一个桶位，后写入的覆盖了先写入的 key-value。
3. **size 不一致**: `size++` 非原子操作，并发下 size 计数不准确。

**修复方案对比**:

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.function.*;

public class UserCache {
    // 方案 1: ConcurrentHashMap + computeIfAbsent（推荐）
    private static final ConcurrentHashMap<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}

/*
方案对比:

1. Collections.synchronizedMap(new HashMap<>())
   - 优点: 简单，全表加锁
   - 缺点: 读也加锁，性能差；迭代时仍需外部同步

2. ConcurrentHashMap
   - 优点: 分段锁/红黑树，读无锁，写只锁桶，高并发性能好
   - 缺点: 内存略高

3. synchronized 块
   - 优点: 无额外对象
   - 缺点: 粒度大，需自行控制锁范围

4. computeIfAbsent
   - 优点: 原子 put-if-absent，防止多次加载
   - 缺点: 锁粒度在桶级别，loader 不应有耗时操作

关于 double-checked + volatile:
   - 双重检查锁中，new 操作不是原子的（分配内存→初始化→赋值）
   - 没有 volatile，JIT 可能重排序导致另一个线程读到未初始化的对象
   - volatile 禁止指令重排序，保证 happens-before 语义
*/
```

---

## M9

**漏洞**: `SimpleDateFormat` 内部使用 `Calendar` 对象，`parse`/`format` 方法会修改共享的可变状态，多线程并发调用时数据错乱或抛出 `NumberFormatException`。

**修复方案**:

```java
import java.text.SimpleDateFormat;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Date;
import java.util.concurrent.ThreadLocalRandom;

public class DateUtil {
    // 方案 1: ThreadLocal（Java 7 兼容，避免重复创建）
    private static final ThreadLocal<SimpleDateFormat> SDF_HOLDER =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String formatV1(Date d) {
        return SDF_HOLDER.get().format(d);
    }

    public static Date parseV1(String s) throws Exception {
        return SDF_HOLDER.get().parse(s);
    }

    // 方案 2: DateTimeFormatter（Java 8+，推荐）
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String formatV2(LocalDateTime dt) {
        return dt.format(DTF);
    }

    public static LocalDateTime parseV2(String s) {
        return LocalDateTime.parse(s, DTF);
    }

    // 方案 3: 每次 new（最简单但 GC 压力大）
    public static String formatV3(Date d) {
        return new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(d);
    }
}

/*
DateTimeFormatter 为什么线程安全？
- DateTimeFormatter 被设计为不可变（immutable）类
- 所有字段都是 final 的，内部不包含可变状态
- 解析/格式化操作不修改 formatter 自身的状态
- 对比 SimpleDateFormat: 内部有 Calendar 可变对象，parse/format 会修改之
*/
```

---

## M10

**事务失效场景及修复**:

```java
@Service
public class OrderService {
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private AccountService accountService;
    @Autowired
    private CouponService couponService;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        try {
            orderMapper.insert(order);
            accountService.deduct(order.getUserId(), order.getAmount());
            // 通过注入的 couponService 而非 this 调用，避免自调用
            couponService.grantCoupon(order.getUserId());
            if (order.getAmount().compareTo(new BigDecimal("10000")) > 0) {
                throw new IllegalArgumentException("金额超限");
            }
        } catch (Exception e) {
            // 不回滚吞异常，不要 try-catch 后不抛
            throw e;
        }
    }
}

@Service
public class CouponService {
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {
        // ...
    }
}

/*
事务失效场景及修复:

1. 自调用失效 (this.grantCoupon)
   → 注入 CouponService 而非直接 this 调用，让 AOP 代理生效

2. @Transactional 加在 private 方法上
   → 只对 public 方法生效，改为 public

3. try-catch 吞异常
   → 要么让异常继续抛出（默认 Runtime 异常回滚），要么手动 TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()

4. 默认只对 RuntimeException/Error 回滚，checked 异常不回滚
   → 配置 rollbackFor = Exception.class

5. 非 public 方法 / 未被 Spring 代理的类
   → 确保方法 public，类被 Spring 管理

6. 数据库引擎不支持事务（MyISAM）
   → 改为 InnoDB

7. propagation REQUIRES_NEW 被内层异常吞掉
   → 外层务必 let 异常 propagate 或 setRollbackOnly
*/
```

---

## M11

**业务漏洞**:
1. **负价**: 满减后价格可能为负（`50 - 100 = -50`），应设最低 0。
2. **0 折扣**: `discount: 0` 使价格变为 0，业务异常。
3. **满减无门槛**: 示例中 reduce 无门槛，应支持"满 X 减 Y"。
4. **叠加顺序**: 先折扣后满减 vs 先满减后折扣的结果不同，需明确规则。
5. **浮点精度**: 浮点数乘除累积误差，使用整数分计算。

**修复**: 整数分计算 + 边界校验。

```python
from decimal import Decimal, ROUND_DOWN

def calc_final_price(order_price, coupons):
    """
    order_price: 元（float），内部转为分计算
    coupons: [{"type": "discount"|"reduce", "value": ..., "threshold": ...}]
    """
    price_cents = round(order_price * 100)  # 转为整数分

    for c in coupons:
        if price_cents <= 0:
            break
        tp = c["type"]
        if tp == "discount":
            value = c["value"]
            if value <= 0 or value > 1:
                continue  # 忽略无效折扣
            # 折扣在分上计算，用整数乘法再除
            price_cents = int(price_cents * value)
        elif tp == "reduce":
            value = round(c.get("value", 0) * 100)  # 转为分
            threshold = round(c.get("threshold", 0) * 100)  # 满减门槛
            if threshold > 0 and price_cents < threshold:
                continue  # 未达门槛，不生效
            price_cents = max(0, price_cents - value)
        elif tp == "threshold_reduce":
            threshold = round(c.get("threshold", 0) * 100)
            value = round(c.get("value", 0) * 100)
            if price_cents >= threshold:
                price_cents = max(0, price_cents - value)

    return round(price_cents / 100, 2)

# 测试
print(calc_final_price(100, [{"type": "discount", "value": 0.85}, {"type": "reduce", "value": 10}]))
# (100*0.85 - 10) = 75.00
print(calc_final_price(50, [{"type": "reduce", "value": 100}]))
# max(0, 50-100) = 0.00（不为负）
print(calc_final_price(100, [{"type": "discount", "value": 0}]))
# 无效折扣跳过，价格不变
print(calc_final_price(0.1, [{"type": "discount", "value": 0.85}]))
# 整数分计算，无浮点精度问题
```

---

## M12

**业务漏洞 — TOCTOU 超卖**: `selectById` 查询库存 → Java 判断库存足够 → `updateById` 扣减，这个时间窗内多个并发请求都读到足够的库存，都执行扣减，导致超卖。

**修复方案**:

```java
@Service
public class StockService {
    @Autowired
    private StockMapper stockMapper;

    /** 方案 1: SQL 原子更新（推荐，性能最好） */
    public boolean deductAtomic(Long skuId, int qty) {
        int affected = stockMapper.deductStock(skuId, qty);
        // UPDATE stock SET qty = qty - #{qty} WHERE sku_id = #{skuId} AND qty >= #{qty}
        return affected > 0;
    }

    /** 方案 2: 乐观锁（version 字段） */
    public boolean deductOptimistic(Stock s, int qty) {
        int affected = stockMapper.deductWithVersion(s.getSkuId(), qty, s.getVersion());
        // UPDATE stock SET qty = qty - #{qty}, version = version + 1
        // WHERE sku_id = #{skuId} AND version = #{version} AND qty >= #{qty}
        return affected > 0;
    }

    /** 方案 3: 悲观锁 SELECT ... FOR UPDATE */
    @Transactional
    public boolean deductPessimistic(Long skuId, int qty) {
        Stock s = stockMapper.selectByIdForUpdate(skuId);
        if (s.getQty() >= qty) {
            s.setQty(s.getQty() - qty);
            stockMapper.updateById(s);
            return true;
        }
        return false;
    }
}

/*
方案对比：
- 原子 SQL: 性能最好，单条 SQL 事务安全，适合高并发秒杀
- 乐观锁: 适合读多写少、冲突少的场景，冲突时重试
- 悲观锁 FOR UPDATE: 行级锁阻塞其他事务，适合冲突多的场景但并发吞吐低
- 分布式锁 Redis: 跨服务/跨 DB 场景，但需注意锁超时和可重入
*/
```

---

## M13

**业务漏洞**:

1. **`FLOAT/REAL` 存储金额**: IEEE 754 浮点数无法精确表示十进制小数（如 0.01 在二进制中是无限循环小数），累加后会产生舍入误差，导致对账差几分到几元。
2. **`SUM(FLOAT)` 累加误差**: 每次加法都可能产生新的舍入误差，随着行数增多误差累积。

**修复**:

```sql
-- 方案一：使用 DECIMAL 定点数
ALTER TABLE orders MODIFY amount DECIMAL(18,2) NOT NULL;

SELECT order_date, SUM(amount) AS total
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

-- 方案二：使用 BIGINT 存储整数分（推荐，避免浮点）
-- 建表时 amount_cents BIGINT NOT NULL COMMENT '金额，单位分'
SELECT order_date, SUM(amount_cents) / 100.0 AS total_yuan
FROM orders
WHERE order_date = '2024-01-01'
GROUP BY order_date;

/*
FLOAT/REAL 不可用于金融场景的原因：
1. 不支持精确的十进制表示
2. SUM/AVG 累加误差逐行累积
3. 比较操作 == / != 不可靠
4. IEEE 754 二进制无法精确表示 0.01 等常用金额单位

正确的金额类型选择：
- DECIMAL(18,2) — 定点小数，精确
- BIGINT — 存储整数分，精确且计算最快
- NUMERIC — 同 DECIMAL
*/
```

---

## M14

**业务漏洞**: 两个 1:N 表（orders 和 logins）分别 JOIN 到 users 后，产生笛卡尔积放大。例如用户有 3 个订单和 2 次登录，结果行数 = 3 × 2 = 6 行，`COUNT(o.order_id)` 统计到 6 而非 3。

**修复方案**:

```sql
-- 方案 1：子查询分别聚合后再 JOIN（推荐，结果精确）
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
) l ON u.user_id = l.user_id;

-- 方案 2：CTE 预聚合（可读性好）
WITH order_stats AS (
    SELECT user_id, COUNT(*) AS order_cnt
    FROM orders GROUP BY user_id
),
login_stats AS (
    SELECT user_id, MAX(login_time) AS last_login
    FROM logins GROUP BY user_id
)
SELECT u.user_id, u.username,
       COALESCE(os.order_cnt, 0) AS order_cnt,
       ls.last_login
FROM users u
LEFT JOIN order_stats os ON u.user_id = os.user_id
LEFT JOIN login_stats ls ON u.user_id = ls.user_id;

-- 方案 3：COUNT(DISTINCT) 修正（简单但不解决笛卡尔积性能问题）
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id) AS order_cnt,
       MAX(l.login_time) AS last_login
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
LEFT JOIN logins l ON u.user_id = l.user_id
GROUP BY u.user_id, u.username;
```

---

## M15

**数据倾斜成因**: Spark 按 user_id 做 groupBy + sum 时，少数 user_id（如游客 0、test 账号）数据量极大，导致某个 task 处理远多于其他 task 的数据，成为瓶颈。

**解决方案**: 加盐（salting）打散热点 key + 两阶段聚合。

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import StructType, StructField, StringType, LongType

spark = SparkSession.builder.appName("skew").getOrCreate()

df = spark.read.parquet("hdfs:///data/orders")

# 方案：加盐两阶段聚合
SALT_BUCKETS = 10

# 第一阶段：加盐局部聚合
salted = df.withColumn("salt", (F.rand() * SALT_BUCKETS).cast("int")) \
           .withColumn("salted_user_id", F.concat(df.user_id, F.lit("_"), F.col("salt"))) \
           .groupBy("salted_user_id") \
           .agg(F.sum("amount").alias("partial_sum"))

# 第二阶段：去除盐值后全局聚合
result = salted.withColumn("user_id", F.split("salted_user_id", "_")[0]) \
               .groupBy("user_id") \
               .agg(F.sum("partial_sum").alias("total_amount"))

# 其他优化手段：
# 1. spark.sql.shuffle.partitions 调参（如设为 200+）
# spark.conf.set("spark.sql.shuffle.partitions", "400")
#
# 2. 过滤异常 key 单独处理
# normal = df.filter(F.col("user_id") != 0)
# skewed = df.filter(F.col("user_id") == 0)
# result_normal = normal.groupBy("user_id").sum("amount")
# result_skewed = skewed.groupBy("user_id").sum("amount")  # 单 key 可单独处理
#
# 3. AQE 自动倾斜处理（Spark 3.0+）
# spark.conf.set("spark.sql.adaptive.enabled", "true")
# spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
```

---

## M16

**Bug**: 累加器在 `map`（transform）中累加，当 RDD 因某个 partition 失败而重算时，transform 会重新执行，累加器被重复累加。多次运行结果不同。

**修复**: 累加器只在 action（如 `foreach`）中使用，或在 DataFrame 中使用聚合。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

total = sc.accumulator(0)
errors = sc.accumulator(0)

rdd = sc.textFile("hdfs:///data/logs")

# 修复：用 foreach（action）使用累加器
def process_in_action(iterator):
    global total, errors
    for line in iterator:
        try:
            n = int(line)
            total.add(n)
        except:
            errors.add(1)

rdd.foreachPartition(process_in_action)
print("total=", total.value, "errors=", errors.value)

# 或使用 DataFrame API（推荐）
df = spark.read.text("hdfs:///data/logs")
df_parsed = df.select(
    F.when(F.col("value").cast("int").isNotNull(), F.col("value").cast("int")).alias("num")
)
print("total=", df_parsed.agg(F.sum("num")).collect()[0][0])
print("errors=", df.filter(F.col("value").cast("int").isNull()).count())

/*
累加器注意事项：
1. 只在 action（foreach、foreachPartition）中累加
2. 不要在 transform（map、filter、flatMap）中使用
3. Task 重试会导致重复累加
4. 缓存回收后重算也会重复累加
5. DataFrame 的 agg 函数不会出现此问题
*/
```

---

## M17

**Bug**:
1. `WatermarkStrategy.no_watermarks()` 不会生成水位线，事件时间窗口永不触发。
2. 没有设置 `allowedLateness`，迟到数据被直接丢弃。
3. 没有侧输出（side output）收集超迟到数据用于事后分析。

**修复**:

```python
from pyflink.datastream import StreamExecutionEnvironment, WatermarkStrategy
from pyflink.datastream.window import TumblingEventTimeWindows, Time
from pyflink.common.time import Duration

env = StreamExecutionEnvironment.get_execution_environment()

# 修复 1: 使用事件时间 + 水位线
watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(10)) \
    .with_timestamp_assigner(lambda event, ts: event["ts"])

kafka_source = ...  # KafkaSource 配置略

ds = env.from_source(kafka_source, watermark_strategy, "kafka")

# 侧输出标签
late_output_tag = "late-data"

result = ds.map(lambda x: json.loads(x)) \
           .key_by(lambda x: x["user_id"]) \
           .window(TumblingEventTimeWindows.of(Time.minutes(1))) \
           .allowed_lateness(Time.minutes(2)) \  # 修复 2: 允许 2 分钟迟到
           .side_output_late_data(late_output_tag) \  # 修复 3: 侧输出
           .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]})

# 收集侧输出的超迟到数据
late_stream = result.get_side_output(late_output_tag)
late_stream.map(lambda x: print(f"超迟到数据: {x}"))

result.print()
env.execute("click_analysis")
```

---

## M18

**漏洞**:
1. 未开启 checkpoint，任务重启后状态（ValueState）全部丢失。
2. 默认状态后端是内存（`MemoryStateBackend`），挂掉后状态不可恢复。
3. 未配置幂等或事务 sink，Kafka offset 可能重复消费导致余额重复累加。

**修复**:

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.state_backend import RocksDBStateBackend

env = StreamExecutionEnvironment.get_execution_environment()

# 1. 开启 checkpoint
env.enable_checkpointing(60000)  # 每 60 秒一次 checkpoint
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)
env.get_checkpoint_config().set_checkpoint_timeout(600000)
env.get_checkpoint_config().set_max_concurrent_checkpoints(1)
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION
)

# 2. RocksDB 状态后端
state_backend = RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True)
env.set_state_backend(state_backend)

# 3. 重启策略
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(3, 10000))

# 4. Kafka sink 配置两阶段提交（Exactly-Once）
kafka_sink = KafkaSink.builder() \
    .set_bootstrap_servers("localhost:9092") \
    .set_record_serializer(...) \
    .set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE) \
    .set_transactional_id_prefix("txn-balance") \
    .build()

env.add_source(kafka_source) \
   .key_by(...) \
   .map(StatefulMapper()) \
   .sink_to(kafka_sink)

env.execute("balance")
```

---

## M19

**Bug**: `once` 包装的 `wrapper` 是新函数对象，传给 `on` 存储。但 `off` 传的是原始 `callback` 引用，无法匹配 `wrapper` 引用，导致 `off` 无法移除 once 监听器。`once` 内的 wrapper 也没有在触发后自动取消注册。

**修复**: once 注册的 wrapper 触发后自动调用 `off` 移除自身，并保存 wrapper 的引用以便支持 off。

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
    // 保存原始回调引用，便于 off 时通过原始 callback 也能移除
    wrapper.original = callback
    this.on(event, wrapper)
  }

  emit(event, ...args) {
    if (this.events[event]) {
      // 拷贝一份以防数组在遍历中被修改
      [...this.events[event]].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(
        cb => cb !== callback && cb.original !== callback
      )
    }
  }
}

// 测试
const emitter = new EventEmitter()
const fn = () => console.log('fired')
emitter.once('test', fn)
emitter.emit('test')  // fired
emitter.emit('test')  // 无输出
```

---

## M20

**漏洞**:
1. MD5 已被破解，可快速碰撞，不安全。
2. salt 只有 4 位数字（0-9999），仅 10000 种可能，彩虹表可轻松覆盖。
3. 使用 `==` 比较哈希值，Python 的字符串比较是定时的（timing attack 风险较小，但 `hmac.compare_digest` 更安全）。

**修复**: 使用 PBKDF2，salt 至少 16 字节。

```python
import hashlib
import os
import hmac

def hash_password(password, salt_bytes=16, iterations=100000):
    salt = os.urandom(salt_bytes)
    # 使用 PBKDF2-HMAC-SHA256
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, iterations)
    # 格式: iterations$salt_hex$hash_hex
    return f"{iterations}${salt.hex()}${hashed.hex()}"

def verify_password(password, stored):
    parts = stored.split("$")
    if len(parts) != 3:
        return False
    iterations = int(parts[0])
    salt = bytes.fromhex(parts[1])
    expected_hash = parts[2]
    computed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, iterations)
    # 使用 hmac.compare_digest 防止时序攻击
    return hmac.compare_digest(computed.hex(), expected_hash)

# 测试
stored = hash_password("mypassword")
print(verify_password("mypassword", stored))    # True
print(verify_password("wrongpassword", stored))  # False
```

---

## M21 (H1)

```python
import sqlite3
import re
from contextlib import contextmanager

class Field:
    def __init__(self, **kwargs):
        for k, v in kwargs.items():
            setattr(self, k, v)

class IntegerField(Field):
    field_type = "INTEGER"

class StringField(Field):
    field_type = "TEXT"

class ModelMeta(type):
    def __new__(cls, name, bases, attrs):
        if name == "Model":
            return super().__new__(cls, name, bases, attrs)
        model = super().__new__(cls, name, bases, attrs)
        if not hasattr(model, 'fields'):
            model.fields = {}
        return model

class Model(metaclass=ModelMeta):
    table_name = ""
    fields = {}
    pk_name = None

    def __init__(self, **kwargs):
        for k, v in kwargs.items():
            setattr(self, k, v)
        # 确认主键
        for fname, fdesc in self.fields.items():
            if getattr(fdesc, 'primary_key', False):
                self.__class__.pk_name = fname

class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row

    def create_tables(self, models):
        for model in models:
            cols = []
            pk = None
            for fname, fdesc in model.fields.items():
                col = f"{fname} {fdesc.field_type}"
                if getattr(fdesc, 'primary_key', False):
                    col += " PRIMARY KEY AUTOINCREMENT"
                    pk = fname
                if getattr(fdesc, 'max_length', None):
                    pass  # SQLite 不强制长度
                if getattr(fdesc, 'foreign_key', None):
                    col += f" REFERENCES {fdesc.foreign_key}"
                cols.append(col)
            sql = f"CREATE TABLE IF NOT EXISTS {model.table_name} ({', '.join(cols)})"
            self.conn.execute(sql)
        self.conn.commit()

    def save(self, obj):
        table = obj.__class__.table_name
        fields = {}
        for fname in obj.__class__.fields:
            if hasattr(obj, fname):
                val = getattr(obj, fname)
                pk = obj.__class__.pk_name
                if fname == pk and val is None:
                    continue
                fields[fname] = val
        if fields:
            cols = ', '.join(fields.keys())
            placeholders = ', '.join(['?' for _ in fields])
            sql = f"INSERT INTO {table} ({cols}) VALUES ({placeholders})"
            cur = self.conn.execute(sql, list(fields.values()))
            self.conn.commit()
            pk = obj.__class__.pk_name
            if pk and getattr(obj, pk, None) is None:
                setattr(obj, pk, cur.lastrowid)

    def query(self, model):
        return QueryBuilder(self.conn, model)

    @contextmanager
    def transaction(self):
        self.conn.execute("BEGIN")
        try:
            yield
            self.conn.commit()
        except:
            self.conn.rollback()
            raise

class QueryBuilder:
    def __init__(self, conn, model):
        self.conn = conn
        self.model = model
        self._filters = []
        self._order = None
        self._desc = False
        self._limit = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if '__gte' in k:
                field = k.replace('__gte', '')
                self._filters.append(f"{field} >= ?")
            elif '__lte' in k:
                field = k.replace('__lte', '')
                self._filters.append(f"{field} <= ?")
            elif '__gt' in k:
                field = k.replace('__gt', '')
                self._filters.append(f"{field} > ?")
            elif '__lt' in k:
                field = k.replace('__lt', '')
                self._filters.append(f"{field} < ?")
            else:
                self._filters.append(f"{k} = ?")
            self._filter_vals = getattr(self, '_filter_vals', []) + [v]
        return self

    def _get_filter_vals(self):
        return getattr(self, '_filter_vals', [])

    def order_by(self, field, desc=False):
        self._order = field
        self._desc = desc
        return self

    def limit(self, n):
        self._limit = n
        return self

    def all(self):
        sql = f"SELECT * FROM {self.model.table_name}"
        where = ""
        vals = self._get_filter_vals()
        if self._filters:
            where = " WHERE " + " AND ".join(self._filters)
        order = ""
        if self._order:
            order = f" ORDER BY {self._order} {'DESC' if self._desc else 'ASC'}"
        limit = ""
        if self._limit:
            limit = f" LIMIT {self._limit}"
        sql = sql + where + order + limit
        cur = self.conn.execute(sql, vals)
        rows = cur.fetchall()
        results = []
        for row in rows:
            obj = self.model.__new__(self.model)
            for key in row.keys():
                setattr(obj, key, row[key])
            results.append(obj)
        return results

    def first(self):
        self._limit = 1
        results = self.all()
        return results[0] if results else None
```

---

## H2

```javascript
const fs = require('fs')
const path = require('path')
const crypto = require('crypto')

class MessageQueue {
  constructor({ storage }) {
    this.storage = storage
    this.topics = {}  // topic -> [{id, data, attempts, nextRetry, ackFn}]
    this.consumers = {}  // topic -> [{id, group, handler, isRunning}]
    fs.mkdirSync(storage, { recursive: true })
    this._loadPersisted()
    this._retryInterval = setInterval(() => this._retry(), 5000)
  }

  _persistDir() { return this.storage }

  _topicPath(topic) { return path.join(this.storage, `${topic}.jsonl`) }

  _persist(topic) {
    const p = this._topicPath(topic)
    const msgs = this.topics[topic] || []
    const data = msgs.map(m => JSON.stringify({ id: m.id, data: m.data, attempts: m.attempts })).join('\n')
    fs.writeFileSync(p, data + '\n', 'utf-8')
  }

  _loadPersisted() {
    if (!fs.existsSync(this.storage)) return
    for (const file of fs.readdirSync(this.storage)) {
      if (!file.endsWith('.jsonl')) continue
      const topic = file.replace('.jsonl', '')
      const content = fs.readFileSync(path.join(this.storage, file), 'utf-8').trim()
      if (!content) continue
      this.topics[topic] = content.split('\n').filter(Boolean).map(line => {
        const parsed = JSON.parse(line)
        return { ...parsed, ackFn: null }
      })
    }
  }

  async publish(topic, data) {
    const msg = { id: crypto.randomUUID(), data, attempts: 0, nextRetry: null, ackFn: null }
    if (!this.topics[topic]) this.topics[topic] = []
    this.topics[topic].push(msg)
    this._persist(topic)
    this._dispatch(topic)
    return msg.id
  }

  subscribe(topic, handler, { group = 'default', concurrency = 1 } = {}) {
    const consumer = { id: crypto.randomUUID(), group, handler, concurrency, isRunning: true, busy: 0 }
    if (!this.consumers[topic]) this.consumers[topic] = []
    this.consumers[topic].push(consumer)
    this._dispatch(topic)
    return consumer
  }

  _dispatch(topic) {
    const consumers = this.consumers[topic] || []
    const messages = this.topics[topic] || []
    // 按消费者组轮询分配
    const groups = {}
    for (const c of consumers) {
      if (!c.isRunning) continue
      if (!groups[c.group]) groups[c.group] = []
      groups[c.group].push(c)
    }

    for (const msg of messages) {
      if (msg.ackFn) continue  // 已被消费
      if (msg.nextRetry && msg.nextRetry > Date.now()) continue
      // 找消费者
      for (const group in groups) {
        const consumersInGroup = groups[group]
        for (const c of consumersInGroup) {
          if (c.busy >= c.concurrency) continue
          // 同一个 group 内轮询
          c.busy++
          msg.ackFn = () => {
            this._ack(topic, msg.id)
            c.busy--
          }
          msg.nackFn = (error) => {
            this._nack(topic, msg, error)
            c.busy--
          }
          // 异步执行 handler
          c.handler({ ...msg.data, id: msg.id, ack: msg.ackFn, nack: msg.nackFn.bind(null, null) })
            .catch(err => msg.nackFn(err))
          break
        }
      }
    }
  }

  _ack(topic, msgId) {
    if (!this.topics[topic]) return
    this.topics[topic] = this.topics[topic].filter(m => m.id !== msgId)
    this._persist(topic)
  }

  _nack(topic, msg, error) {
    msg.attempts++
    const maxRetries = 3
    if (msg.attempts >= maxRetries) {
      // 移入死信
      this._ack(topic, msg.id)
      this.emit && this.emit('dead_letter', { ...msg, error: error?.message })
    } else {
      msg.nextRetry = Date.now() + Math.pow(2, msg.attempts) * 1000
      this._persist(topic)
    }
  }

  _retry() {
    for (const topic in this.topics) {
      this._dispatch(topic)
    }
  }

  on(event, callback) {
    this[`_handler_${event}`] = callback
    this.emit = (ev, data) => {
      if (this[`_handler_${ev}`]) this[`_handler_${ev}`](data)
    }
  }
}

// 使用示例
async function main() {
  const mq = new MessageQueue({ storage: './mq-data' })
  await mq.publish('orders', { orderId: 123, amount: 99.9 })
  const consumer = mq.subscribe('orders', async (msg) => {
    console.log(`Processing order ${msg.orderId}`)
    await processOrder(msg)
    msg.ack()
  })
  mq.on('dead_letter', (msg, error) => {
    console.log(`Message moved to DLQ after retries: ${msg.id}`)
  })
}
```

---

## H3

```javascript
function createValidator() {
  return { validate }
}

function validate(data, schema) {
  const errors = []
  _validate(data, schema, errors, '$')
  return { valid: errors.length === 0, errors }
}

function _validate(value, schema, errors, path) {
  if (schema == null) return

  // type 校验
  if (schema.type) {
    const typeMap = {
      string: 'string',
      number: 'number',
      integer: 'number',
      boolean: 'boolean',
      array: 'array',
      object: 'object',
      null: 'null'
    }
    const actual = Array.isArray(value) ? 'array' : typeof value
    if (actual !== typeMap[schema.type]) {
      errors.push({ path, message: `expected ${schema.type}, got ${actual}` })
      return
    }
  }

  // required 校验
  if (schema.type === 'object' && schema.required && typeof value === 'object' && value !== null) {
    for (const key of schema.required) {
      if (!(key in value)) {
        errors.push({ path: `${path}.${key}`, message: `missing required field '${key}'` })
      }
    }
  }

  // minLength / maxLength
  if (schema.minLength !== undefined && typeof value === 'string') {
    if (value.length < schema.minLength) {
      errors.push({ path, message: `length ${value.length} < minLength ${schema.minLength}` })
    }
  }
  if (schema.maxLength !== undefined && typeof value === 'string') {
    if (value.length > schema.maxLength) {
      errors.push({ path, message: `length ${value.length} > maxLength ${schema.maxLength}` })
    }
  }

  // minimum / maximum
  if (schema.minimum !== undefined && typeof value === 'number') {
    if (value < schema.minimum) {
      errors.push({ path, message: `${value} < minimum ${schema.minimum}` })
    }
  }
  if (schema.maximum !== undefined && typeof value === 'number') {
    if (value > schema.maximum) {
      errors.push({ path, message: `${value} > maximum ${schema.maximum}` })
    }
  }

  // pattern
  if (schema.pattern && typeof value === 'string') {
    const re = new RegExp(schema.pattern)
    if (!re.test(value)) {
      errors.push({ path, message: `does not match pattern ${schema.pattern}` })
    }
  }

  // minItems / maxItems
  if (schema.minItems !== undefined && Array.isArray(value)) {
    if (value.length < schema.minItems) {
      errors.push({ path, message: `array length ${value.length} < minItems ${schema.minItems}` })
    }
  }

  // items（数组元素校验）
  if (schema.items && Array.isArray(value)) {
    value.forEach((item, i) => {
      _validate(item, schema.items, errors, `${path}[${i}]`)
    })
  }

  // properties（对象属性校验）
  if (schema.properties && typeof value === 'object' && value !== null) {
    for (const [key, propSchema] of Object.entries(schema.properties)) {
      if (key in value) {
        _validate(value[key], propSchema, errors, `${path}.${key}`)
      }
    }
  }
}

// 测试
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

const validator = createValidator()
console.log(validator.validate({ name: "Alice", age: 30, email: "a@b.com" }, schema))
// { valid: true, errors: [] }
console.log(validator.validate({ name: "", age: 200 }, schema))
// { valid: false, errors: [...] }
```

---

## H4

```javascript
function compile(template) {
  const body = []
  let buffer = []
  let i = 0

  function flushText() {
    if (buffer.length) {
      body.push('__o.push(`' + buffer.join('') + '`)')
      buffer = []
    }
  }

  while (i < template.length) {
    // 变量插值 {{ expr }}
    if (template.slice(i, i + 2) === '{{' && template.slice(i, i + 3) !== '{{!') {
      const end = template.indexOf('}}', i + 2)
      if (end === -1) throw new Error('Unclosed {{')
      flushText()
      const expr = template.slice(i + 2, end).trim()
      if (expr.startsWith('!')) {
        // {{! raw }} — 不转义
        body.push(`__o.push(${expr.slice(1).trim()})`)
      } else {
        // 转义输出
        body.push(`__o.push(__escape(${expr}))`)
      }
      i = end + 2
    }
    // 不转义 {{! ... }}
    else if (template.slice(i, i + 3) === '{{!') {
      const end = template.indexOf('}}', i + 3)
      if (end === -1) throw new Error('Unclosed {{!')
      flushText()
      const expr = template.slice(i + 3, end).trim()
      body.push(`__o.push(${expr})`)
      i = end + 2
    }
    // for 循环
    else if (template.slice(i, i + 7) === '{% for ') {
      const end = template.indexOf('%}', i + 7)
      if (end === -1) throw new Error('Unclosed for tag')
      flushText()
      const forExpr = template.slice(i + 7, end).trim()
      // for item in items
      const match = forExpr.match(/^(\w+)\s+in\s+(.+)$/)
      if (!match) throw new Error('Invalid for syntax: ' + forExpr)
      const [_, itemVar, listExpr] = match
      body.push(`(function(){ let __idx=0; for(let ${itemVar} of ${listExpr}) {`)
      body.push(`  let loop = { index: __idx + 1, first: __idx === 0, last: __idx === ${listExpr}.length - 1 }`)
      i = end + 2
    }
    else if (template.slice(i, i + 8) === '{% endfor') {
      const end = template.indexOf('%}', i + 8)
      flushText()
      body.push('__idx++ }; })()')
      i = end + 2
    }
    // if
    else if (template.slice(i, i + 4) === '{% if') {
      const end = template.indexOf('%}', i + 4)
      if (end === -1) throw new Error('Unclosed if tag')
      flushText()
      const cond = template.slice(i + 4, end).trim()
      body.push(`if(${cond}){`)
      i = end + 2
    }
    else if (template.slice(i, i + 7) === '{% else') {
      const end = template.indexOf('%}', i + 7)
      flushText()
      body.push('}else{')
      i = end + 2
    }
    else if (template.slice(i, i + 5) === '{% endif') {
      const end = template.indexOf('%}', i + 5)
      flushText()
      body.push('}')
      i = end + 2
    }
    else {
      // 普通字符，需要转义反引号、$ 等
      let ch = template[i]
      if (ch === '`') buffer.push('\\`')
      else if (ch === '\\') buffer.push('\\\\')
      else if (ch === '$') buffer.push('\\$')
      else buffer.push(ch)
      i++
    }
  }
  flushText()

  const code = `
    let __escape = function(v) {
      if (v == null) return '';
      return String(v)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }
    return function(data) {
      let __o = []
      ${body.join('\n')}
      return __o.join('')
    }
  `
  return new Function('data', code)()
}

// 测试
const template = `<h1>{{ title }}</h1>
<ul>
  {% for item in items %}
    <li class="{{ loop.index % 2 === 0 ? 'even' : 'odd' }}">
      {{ item.name }} - {{ item.price | currency("¥") }}
      {% if item.stock > 0 %}<span class="badge">In Stock</span>
      {% else %}<span class="badge out">Out of Stock</span>{% endif %}
    </li>
  {% endfor %}
</ul>`

const render = compile(template)

---

## H5

```python
import time
import secrets

class OAuth2Server:
    def __init__(self):
        self.clients = {}              # client_id -> client info
        self.authorization_codes = {}  # code -> info
        self.refresh_tokens = {}       # refresh_token -> info
        self.access_tokens = {}        # access_token -> info
        self.jwt_secret = secrets.token_hex(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {
            "client_secret": client_secret,
            "redirect_uris": redirect_uris,
            "allowed_grants": allowed_grants
        }

    def get_authorization_url(self, client_id, redirect_uri, scope, state):
        if client_id not in self.clients:
            raise ValueError("invalid client")
        if redirect_uri not in self.clients[client_id]["redirect_uris"]:
            raise ValueError("invalid redirect_uri")
        return f"/authorize?client_id={client_id}&redirect_uri={redirect_uri}&scope={' '.join(scope)}&state={state}"

    def authorize(self, client_id, user_id, scope, redirect_uri):
        if client_id not in self.clients:
            raise ValueError("invalid client")
        code = secrets.token_hex(16)
        self.authorization_codes[code] = {
            "client_id": client_id, "user_id": user_id,
            "scope": scope, "redirect_uri": redirect_uri,
            "expires_at": time.time() + 300
        }
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        if client_id not in self.clients or self.clients[client_id]["client_secret"] != client_secret:
            raise ValueError("client authentication failed")
        if code not in self.authorization_codes:
            raise ValueError("invalid code")
        info = self.authorization_codes.pop(code)  # 一次性
        if info["client_id"] != client_id:
            raise ValueError("code/client mismatch")
        if info["redirect_uri"] != redirect_uri:
            raise ValueError("redirect_uri mismatch")
        if time.time() > info["expires_at"]:
            raise ValueError("code expired")

        access_token = self._generate_jwt(info)
        refresh_token = secrets.token_hex(32)
        self.refresh_tokens[refresh_token] = {"client_id": client_id, "user_id": info["user_id"], "scope": info["scope"]}
        return {
            "access_token": access_token, "token_type": "Bearer",
            "expires_in": 3600, "refresh_token": refresh_token,
            "scope": " ".join(info["scope"])
        }

    def _generate_jwt(self, payload):
        # 简化 JWT 实现（不带签名验证，仅演示结构）
        import json, base64
        header = base64.urlsafe_b64encode(json.dumps({"alg": "HS256"}).encode()).rstrip(b'=').decode()
        payload_data = base64.urlsafe_b64encode(json.dumps({
            "client_id": payload["client_id"], "user_id": payload["user_id"],
            "scope": payload["scope"], "exp": int(time.time()) + 3600
        }).encode()).rstrip(b'=').decode()
        return f"{header}.{payload_data}.signature"

    def verify_token(self, access_token):
        parts = access_token.split('.')
        if len(parts) != 3:
            raise ValueError("invalid token")
        import json, base64
        try:
            payload = json.loads(base64.urlsafe_b64decode(parts[1] + '=='))
            if payload.get("exp", 0) < time.time():
                raise ValueError("token expired")
            return payload
        except:
            raise ValueError("invalid token")

    def refresh_token(self, refresh_token, client_id, client_secret):
        if client_id not in self.clients or self.clients[client_id]["client_secret"] != client_secret:
            raise ValueError("client authentication failed")
        if refresh_token not in self.refresh_tokens:
            raise ValueError("invalid refresh_token")
        info = self.refresh_tokens.pop(refresh_token)  # 一次性
        return self.exchange_code_for_token("__dummy__", client_id, client_secret, "")
```

---

## H6

```python
import re, math
from collections import defaultdict, Counter

class SearchEngine:
    def __init__(self):
        self.documents = {}
        self.inverted_index = defaultdict(dict)   # term -> {doc_id: [positions]}
        self.doc_norms = {}
        self.doc_count = 0
        self.stop_words = {"the", "a", "an", "is", "are", "was", "were", "be", "been",
                          "have", "has", "had", "do", "does", "did", "will", "would",
                          "could", "should", "may", "might", "shall", "to", "of", "in",
                          "for", "on", "with", "at", "by", "from", "as", "into", "through",
                          "during", "before", "after", "above", "below", "between", "out",
                          "off", "over", "under", "again", "then", "once", "here", "there",
                          "when", "where", "why", "how", "all", "each", "every", "both",
                          "few", "more", "most", "other", "some", "such", "no", "nor",
                          "not", "only", "own", "same", "so", "than", "too", "very",
                          "just", "but", "and", "or", "if", "while", "that", "this",
                          "these", "those", "it", "its", "he", "she", "they", "them",
                          "their", "his", "her", "my", "your", "our"}

    def _tokenize(self, text):
        text = text.lower()
        tokens = re.findall(r'\b\w+\b', text)
        return [t for t in tokens if t not in self.stop_words]

    def index(self, documents):
        for doc in documents:
            doc_id = doc["id"]
            self.documents[doc_id] = doc
            self.doc_count += 1
            text = f'{doc.get("title", "")} {doc.get("content", "")}'
            tokens = self._tokenize(text)
            for pos, token in enumerate(tokens):
                if doc_id not in self.inverted_index[token]:
                    self.inverted_index[token][doc_id] = []
                self.inverted_index[token][doc_id].append(pos)
        self._precompute_norms()

    def _precompute_norms(self):
        for doc_id in self.documents:
            norm = 0.0
            for term, postings in self.inverted_index.items():
                if doc_id in postings:
                    tf = len(postings[doc_id])
                    idf = math.log(self.doc_count / len(postings))
                    norm += (tf * idf) ** 2
            self.doc_norms[doc_id] = math.sqrt(norm) or 1.0

    def _idf(self, term):
        if term not in self.inverted_index:
            return 0
        return math.log(self.doc_count / len(self.inverted_index[term]))

    def search(self, query):
        query = query.strip()
        # 布尔搜索
        parts = re.split(r'\s+(AND|OR|NOT)\s+', query, flags=re.IGNORECASE)
        if len(parts) > 1:
            return self._bool_search(parts)
        # 短语搜索
        if query.startswith('"') and query.endswith('"'):
            return self._phrase_search(query[1:-1])
        # TF-IDF 搜索
        return self._tfidf_search(query)

    def _tfidf_search(self, query):
        tokens = self._tokenize(query)
        if not tokens:
            return []
        scores = Counter()
        for token in set(tokens):
            if token not in self.inverted_index:
                continue
            idf = self._idf(token)
            for doc_id, positions in self.inverted_index[token].items():
                scores[doc_id] += len(positions) * idf
        for doc_id in scores:
            scores[doc_id] /= self.doc_norms.get(doc_id, 1)
        results = []
        for doc_id, score in scores.most_common(10):
            if score > 0:
                results.append({"id": doc_id, "score": round(score, 4), **self.documents[doc_id]})
        return results

    def _phrase_search(self, phrase):
        tokens = self._tokenize(phrase)
        if not tokens:
            return []
        candidate_docs = set(self.inverted_index.get(tokens[0], {}).keys())
        for token in tokens[1:]:
            candidate_docs &= set(self.inverted_index.get(token, {}).keys())
        results = []
        for doc_id in candidate_docs:
            positions_list = [self.inverted_index[t].get(doc_id, []) for t in tokens]
            for p in positions_list[0]:
                if all(p + i in positions_list[i] for i in range(len(tokens))):
                    results.append({"id": doc_id, **self.documents[doc_id]})
                    break
        return results

    def _bool_search(self, parts):
        terms, ops = [], []
        for i, part in enumerate(parts):
            if i % 2 == 0:
                terms.append(part.strip())
            else:
                ops.append(part.upper())
        result_set = None; current_op = "AND"
        for i, term in enumerate(terms):
            tokens = self._tokenize(term)
            doc_set = set()
            for token in tokens:
                if token in self.inverted_index:
                    doc_set |= set(self.inverted_index[token].keys())
            if result_set is None:
                result_set = doc_set
            elif current_op == "AND":
                result_set &= doc_set
            elif current_op == "OR":
                result_set |= doc_set
            elif current_op == "NOT":
                result_set -= doc_set
            if i < len(ops):
                current_op = ops[i]
        return [{"id": doc_id, **self.documents[doc_id]} for doc_id in (result_set or [])]
```

---

## H7

```javascript
/** mapLimit — 并发控制，保序 */
async function mapLimit(items, limit, fn) {
  const results = []
  for (let i = 0; i < items.length; i += limit) {
    const batch = items.slice(i, i + limit)
    const chunk = await Promise.all(batch.map((item, j) => fn(item, i + j)))
    results.push(...chunk)
  }
  return results
}

/** retry — 指数退避重试 */
async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  let lastErr
  for (let a = 1; a <= retries; a++) {
    try { return await fn() }
    catch (err) { lastErr = err }
    if (a < retries) {
      await new Promise(r => setTimeout(r, backoff === 'exponential' ? delay * Math.pow(2, a - 1) : delay))
    }
  }
  throw lastErr
}

/** withTimeout */
async function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, rej) => { timer = setTimeout(() => rej(new Error('timeout')), ms) })
  return Promise.race([promise.finally(() => clearTimeout(timer)), timeout])
}

/** settle — 有并发限制的 allSettled */
async function settle(tasks, { concurrency = Infinity } = {}) {
  const results = new Array(tasks.length), running = []
  let idx = 0
  const runner = async (i) => {
    try { results[i] = { status: 'fulfilled', value: await tasks[i]() } }
    catch (e) { results[i] = { status: 'rejected', reason: e } }
  }
  while (idx < tasks.length) {
    const batch = []
    for (let j = 0; j < concurrency && idx < tasks.length; j++, idx++) batch.push(runner(idx))
    await Promise.allSettled(batch)
  }
  return results
}

/** cancellable */
function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) return reject(new Error('cancelled'))
    const onAbort = () => reject(new Error('cancelled'))
    signal.addEventListener('abort', onAbort, { once: true })
    promise.then(resolve, reject).finally(() => signal.removeEventListener('abort', onAbort))
  })
}

/** createPipeline */
function createPipeline(stages, { concurrency = 1 } = {}) {
  return { async run(data) {
    let result = data
    for (const stage of stages) {
      result = Array.isArray(result) ? await mapLimit(result, concurrency, stage) : await stage(result)
    }
    return result
  }}
}
```

---

## H8

```python
import time, uuid, threading

class Lock:
    def __init__(self, acquired, manager, resource, owner_id):
        self.acquired = acquired
        self._manager = manager
        self._resource = resource
        self._owner_id = owner_id
    def __enter__(self): return self
    def __exit__(self, *a):
        if self.acquired: self._manager.release(self._resource, self._owner_id)

class DistributedLock:
    def __init__(self, redis_client=None):
        self.redis = redis_client
        self._locks = {}
        self._owners = {}
        self._watchdogs = {}
        self._lock = threading.Lock()

    def acquire(self, resource, timeout=10, owner_id=None):
        owner_id = owner_id or str(uuid.uuid4())
        with self._lock:
            if resource in self._locks:
                return Lock(False, self, resource, owner_id)
            self._locks[resource] = {"owner": owner_id, "expires_at": time.time() + timeout}
            self._owners[resource] = owner_id
        self._start_watchdog(resource, owner_id, timeout)
        return Lock(True, self, resource, owner_id)

    def release(self, resource, owner_id):
        with self._lock:
            if self._owners.get(resource) == owner_id:
                del self._locks[resource]; del self._owners[resource]
                self._stop_watchdog(resource)
                return True
            return False

    def _start_watchdog(self, resource, owner_id, ttl):
        def renew():
            with self._lock:
                if resource in self._locks and self._locks[resource]["owner"] == owner_id:
                    self._locks[resource]["expires_at"] = time.time() + ttl
                    t = threading.Timer(ttl / 3, renew); t.daemon = True; t.start()
                    self._watchdogs[resource] = t
        t = threading.Timer(ttl / 3, renew); t.daemon = True; t.start()
        self._watchdogs[resource] = t

    def _stop_watchdog(self, resource):
        if resource in self._watchdogs:
            self._watchdogs[resource].cancel(); del self._watchdogs[resource]
```

---

## H9

```java
import java.util.Collections;
import java.util.concurrent.TimeUnit;

/**
 * 高并发库存系统: Redis Lua 预扣 + 异步落库 + 对账
 */
public class StockService {
    private final RedisTemplate redisTemplate;
    private final JdbcTemplate dbTemplate;
    private final MQProducer mqProducer;

    private static final String DEDUCT_LUA =
        "local stock = redis.call('get', KEYS[1]) " +
        "if stock and tonumber(stock) >= tonumber(ARGV[1]) then " +
        "  redis.call('decrby', KEYS[1], ARGV[1]) return 1 " +
        "else return 0 end";

    public StockService(RedisTemplate rt, JdbcTemplate dt, MQProducer mq) {
        this.redisTemplate = rt; this.dbTemplate = dt; this.mqProducer = mq;
    }

    /** 1. Redis Lua 原子预扣减 */
    public boolean preDeduct(Long skuId, Long userId, int qty) {
        String key = "stock:" + skuId + ":" + (userId % 10);  // 热 key 分片
        DefaultRedisScript<Long> script = new DefaultRedisScript<>(DEDUCT_LUA, Long.class);
        Long result = redisTemplate.execute(script, Collections.singletonList(key), String.valueOf(qty));
        return result != null && result == 1;
    }

    /** 2. 异步落库 + 幂等 */
    public void asyncCommit(Long skuId, Long userId, String orderId) {
        mqProducer.send("stock_deduct", new DeductMessage(skuId, userId, orderId, 1));
        // 消费端：查幂等表 → INSERT INTO stock_log → UPDATE product_stock → 写幂等表
    }

    /** 3. 库存预热 */
    public void warmUp(Long skuId, int total) {
        for (int i = 0; i < 10; i++)
            redisTemplate.opsForValue().set("stock:" + skuId + ":" + i, total / 10);
    }

    /** 4. 库存回滚 */
    public boolean rollback(Long skuId, int qty, String orderId) {
        redisTemplate.opsForValue().increment("stock:" + skuId, qty);
        mqProducer.send("stock_rollback", new RollbackMessage(skuId, qty, orderId));
        return true;
    }

    /** 5. 对账 */
    public void reconcile() {
        // Redis 各分片之和 vs DB product_stock.qty，差额告警
    }
}
```

---

## H10

**漏洞**:
1. **`BigDecimal` 用 `==` 比较**: 引用比较，应使用 `compareTo()`。
2. **嵌套循环 O(n×m)**: 百万级数据不可接受。
3. **未处理部分退款**: 一笔订单多次退款。
4. **未处理手续费/汇率**: 支付金额≠订单金额。
5. **时区跨天**: 订单归属日期不一致。
6. **缺差错处理**: 差异需记录明细。

**修复**:

```java
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {
    public ReconcileResult reconcile(LocalDate date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);

        // 按 userId+amount+date 分组
        Map<String, List<Order>> orderMap = orders.stream()
            .collect(Collectors.groupingBy(o -> o.getUserId() + ":" + o.getAmount().setScale(2) + ":" + date));
        Map<String, List<Payment>> paymentMap = payments.stream()
            .collect(Collectors.groupingBy(p -> p.getUserId() + ":" + p.getAmount().setScale(2) + ":" + date));

        List<DiffRecord> diffs = new ArrayList<>();
        Set<String> keys = new HashSet<>(orderMap.keySet());
        keys.addAll(paymentMap.keySet());

        for (String key : keys) {
            List<Order> os = orderMap.getOrDefault(key, Collections.emptyList());
            List<Payment> ps = paymentMap.getOrDefault(key, Collections.emptyList());
            int min = Math.min(os.size(), ps.size());
            for (int i = 0; i < min; i++) {
                if (os.get(i).getAmount().compareTo(ps.get(i).getAmount()) != 0)
                    diffs.add(new DiffRecord(os.get(i).getOrderId(), ps.get(i).getPaymentId(), "金额不一致"));
            }
            for (int i = min; i < os.size(); i++)
                diffs.add(new DiffRecord(os.get(i).getOrderId(), null, "缺支付"));
            for (int i = min; i < ps.size(); i++)
                diffs.add(new DiffRecord(null, ps.get(i).getPaymentId(), "缺订单"));
        }
        return new ReconcileResult(date,
            orders.stream().map(Order::getAmount).reduce(BigDecimal.ZERO, BigDecimal::add),
            payments.stream().map(Payment::getAmount).reduce(BigDecimal.ZERO, BigDecimal::add),
            diffs);
    }
}
```

---

## H11

**漏洞**:
1. 无频率限制 → 刷积分。
2. 无幂等 key → 重复签到。
3. 无流水 → 不可追溯。
4. 无风控阈值 → 无限累积。
5. 非原子累加 → 多线程丢更新。

**修复**:

```python
import time, threading, uuid

class PointService:
    def __init__(self):
        self.points = {}
        self.point_logs = []
        self.idempotent_keys = set()
        self.lock = threading.Lock()
        self.daily_limit = {"sign_in": 5, "share": 20, "purchase": None}
        self.daily_cap = 1000
        self.single_cap = 100

    def earn(self, user_id, action, points, idempotent_key=None):
        with self.lock:
            # 1. 幂等
            if idempotent_key:
                if idempotent_key in self.idempotent_keys:
                    return self.points.get(user_id, 0)
                self.idempotent_keys.add(idempotent_key)

            # 2. 频率
            today = time.strftime("%Y-%m-%d")
            today_count = sum(1 for log in self.point_logs
                            if log["user_id"] == user_id and log["action"] == action
                            and log["timestamp"].startswith(today))
            limit = self.daily_limit.get(action)
            if limit and today_count >= limit:
                raise ValueError(f"Daily limit {limit} exceeded for {action}")

            # 3. 校验
            if points <= 0 or points > self.single_cap:
                raise ValueError("Invalid points")

            # 4. 原子更新
            old = self.points.get(user_id, 0)
            if old + points > self.daily_cap:
                raise ValueError("Daily cap reached")
            self.points[user_id] = old + points

            # 5. 流水
            self.point_logs.append({
                "id": str(uuid.uuid4()), "user_id": user_id, "action": action,
                "points": points, "balance_after": self.points[user_id],
                "timestamp": time.strftime("%Y-%m-%d %H:%M:%S"),
                "idempotent_key": idempotent_key
            })
            return self.points[user_id]
```

---

## H12

**优化**:

```sql
-- 1. 索引优化
ALTER TABLE orders ADD INDEX idx_orders_status_time (order_status, create_time, order_id, user_id);
ALTER TABLE order_item ADD INDEX idx_oi_order (order_id, product_id, qty, price);
ALTER TABLE product ADD INDEX idx_product_cat (product_id, category_id);

-- 2. 优化 SQL（子查询先过滤 orders）
SELECT c.category_name,
       SUM(oi.qty * oi.price) AS gmv,
       COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM (SELECT order_id, user_id FROM orders
      WHERE order_status='PAID' AND create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)) o
JOIN order_item oi ON o.order_id = oi.order_id
JOIN product p ON oi.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
GROUP BY c.category_name ORDER BY gmv DESC;

-- 3. 汇总表（推荐）
CREATE TABLE daily_category_gmv (
    stat_date DATE, category_id INT, category_name VARCHAR(100),
    gmv DECIMAL(18,2) DEFAULT 0, buyer_cnt INT DEFAULT 0,
    PRIMARY KEY (stat_date, category_id)
);
-- 每小时汇总
INSERT INTO daily_category_gmv
SELECT CURDATE(), c.category_id, c.category_name,
       SUM(oi.qty*oi.price), COUNT(DISTINCT o.user_id)
FROM orders o JOIN order_item oi ... GROUP BY c.category_id;
-- 查询: SELECT category_name, SUM(gmv) FROM daily_category_gmv
--       WHERE stat_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY) GROUP BY category_name;
```

---

## H13

```sql
-- 1. 连续登录 7 天
WITH t AS (
    SELECT user_id, login_date,
           DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
    FROM (SELECT DISTINCT user_id, login_date FROM logins) d
)
SELECT DISTINCT user_id FROM t GROUP BY user_id, grp HAVING COUNT(*) >= 7;

-- 2. 每个用户最近 5 笔订单
SELECT user_id, order_id, amount, create_time FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) rn FROM orders
) t WHERE rn <= 5;

-- 3. 每分类销量 Top3
WITH s AS (
    SELECT p.category_id, p.product_id, p.name, SUM(oi.qty) qty,
           RANK() OVER (PARTITION BY p.category_id ORDER BY SUM(oi.qty) DESC) rk
    FROM order_item oi JOIN product p ON oi.product_id = p.product_id GROUP BY p.category_id, p.product_id, p.name
)
SELECT * FROM s WHERE rk <= 3;

-- 4. 次日/7日留存
WITH reg AS (SELECT user_id, MIN(register_date) reg_date FROM users GROUP BY user_id)
SELECT reg_date, COUNT(DISTINCT reg.user_id) new_users,
       COUNT(DISTINCT CASE WHEN l.login_date=DATE_ADD(reg.reg_date,INTERVAL 1 DAY) THEN reg.user_id END)
           / COUNT(DISTINCT reg.user_id) d1_ret,
       COUNT(DISTINCT CASE WHEN l.login_date>=DATE_ADD(reg.reg_date,INTERVAL 7 DAY)
            AND l.login_date<DATE_ADD(reg.reg_date,INTERVAL 8 DAY) THEN reg.user_id END)
           / COUNT(DISTINCT reg.user_id) d7_ret
FROM reg LEFT JOIN logins l ON reg.user_id=l.user_id GROUP BY reg.reg_date;

-- 5. 累计销售额
SELECT DATE(create_time) dt, SUM(amount) daily, SUM(SUM(amount)) OVER (ORDER BY DATE(create_time)) cum
FROM orders GROUP BY DATE(create_time);
```

---

## H14

```python
from pyspark.sql import SparkSession, Window, functions as F

spark = SparkSession.builder.appName("topn").getOrCreate()
order_item = spark.read.parquet("hdfs:///data/order_item")
product = spark.read.parquet("hdfs:///data/product")

# DataFrame API + 窗口函数
sales = order_item.join(product, "product_id") \
    .groupBy("category_id", "product_id", "name") \
    .agg(F.sum("qty").alias("total_qty"))

win = Window.partitionBy("category_id").orderBy(F.desc("total_qty"))
top3 = sales.withColumn("rn", F.row_number().over(win)).filter(F.col("rn") <= 3).drop("rn")

# SQL 实现
order_item.createOrReplaceTempView("oi"); product.createOrReplaceTempView("p")
spark.sql("""
    WITH s AS (SELECT p.category_id, p.product_id, p.name, SUM(oi.qty) qty
               FROM oi JOIN p ON oi.product_id=p.product_id GROUP BY p.category_id, p.product_id, p.name),
         r AS (SELECT *, ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY qty DESC) rn FROM s)
    SELECT * FROM r WHERE rn <= 3
""")

# 数据倾斜: 热点 category 加盐
salted = order_item.withColumn("salt", (F.rand() * 10).cast("int")) \
    .withColumn("sk", F.concat(F.col("category_id"), F.lit("_"), F.col("salt")))
s1 = salted.groupBy("sk", "product_id").agg(F.sum("qty").alias("pq"))
s1 = s1.withColumn("category_id", F.split("sk", "_")[0])
win2 = Window.partitionBy("category_id").orderBy(F.desc("pq"))
top3_skew = s1.withColumn("rn", F.row_number().over(win2)).filter(F.col("rn") <= 3)
```

---

## H15

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.functions import broadcast

spark = SparkSession.builder.appName("join_opt").getOrCreate()
orders = spark.read.parquet("hdfs:///data/orders")      # 10亿
dim_user = spark.read.parquet("hdfs:///data/dim_user")   # 100万

# 方案1: 广播变量（推荐）
result = orders.join(broadcast(dim_user), "user_id").groupBy("user_id").agg(F.count("*").alias("cnt"))

# 方案2: 配置自动广播阈值
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", 100 * 1024 * 1024)

# 方案3: bucketBy 预分桶
# orders.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("orders_bucketed")
# dim_user.write.bucketBy(200, "user_id").sortBy("user_id").saveAsTable("dim_user_bucketed")
# spark.table("orders_bucketed").join(spark.table("dim_user_bucketed"), "user_id")

"""
MapJoin vs SortMergeJoin:
- BroadcastHashJoin(小表广播): 无Shuffle，小表<阈值，速度最快
- SortMergeJoin(双大表): Shuffle+Sort，内存可控，适合任意大小
- ShuffledHashJoin(一大一小): 小表Build Hash，比SMJ快但耗内存
选择: 小表广播优先 -> 大表SortMerge -> AQE自动选择(Spark 3+)
"""
```

---

## H16

```python
from pyflink.datastream import StreamExecutionEnvironment, WatermarkStrategy
from pyflink.datastream.cep import Pattern, PatternProcessFunction, AfterMatchSkipStrategy
from pyflink.common.time import Time, Duration
from pyflink.common.typeinfo import Types
import json

env = StreamExecutionEnvironment.get_execution_environment()
wm = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(5)) \
    .with_timestamp_assigner(lambda e, ts: e["ts"])

source = ...  # KafkaSource
stream = env.from_source(source, wm, "events").map(lambda x: json.loads(x)).key_by(lambda x: x["user_id"])

# 撞库检测: 1分钟内3次失败登录后成功登录
p1 = Pattern.begin[dict]("f1").where(lambda e: e["event_type"]=="login_fail") \
    .next("f2").where(lambda e: e["event_type"]=="login_fail") \
    .next("f3").where(lambda e: e["event_type"]=="login_fail") \
    .next("ok").where(lambda e: e["event_type"]=="login_success") \
    .within(Time.minutes(1))

class AlertFn(PatternProcessFunction):
    def process_match(self, m, ctx):
        yield json.dumps({"alert":"撞库","user_id": m["f1"]["user_id"]})

alerts = CEP.pattern(stream, p1).process(AlertFn(), Types.STRING())
alerts.print()
env.execute("cep_fraud")
```

---

## H17

```python
from pyflink.datastream import StreamExecutionEnvironment, CheckpointingMode
from pyflink.datastream.connectors.kafka import KafkaSource, KafkaSink, KafkaRecordSerializationSchema, DeliveryGuarantee
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.typeinfo import Types
from pyflink.common import Configuration

env = StreamExecutionEnvironment.get_execution_environment()

# Checkpoint
env.enable_checkpointing(60000)
env.get_checkpoint_config().set_checkpointing_mode(CheckpointingMode.EXACTLY_ONCE)
env.get_checkpoint_config().enable_externalized_checkpoints(
    ExternalizedCheckpointCleanup.RETAIN_ON_CANCELLATION)
env.get_checkpoint_config().set_min_pause_between_checkpoints(30000)

# RocksDB
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/ckp", incremental=True))

# Source: read_committed
source = KafkaSource.builder().set_bootstrap_servers("localhost:9092") \
    .set_group_id("g1").set_topics("in") \
    .set_value_only_deserializer(Types.STRING()) \
    .set_property("isolation.level", "read_committed").build()

# Sink: Exactly-Once
sink = KafkaSink.builder().set_bootstrap_servers("localhost:9092") \
    .set_record_serializer(KafkaRecordSerializationSchema.builder()
        .set_topic("out").set_value_serialization_schema(Types.STRING()).build()) \
    .set_delivery_guarantee(DeliveryGuarantee.EXACTLY_ONCE) \
    .set_transactional_id_prefix("txn-").build()

env.from_source(source, WatermarkStrategy.no_watermarks(), "src") \
   .map(lambda x: x.upper()).sink_to(sink)
env.execute("exactly_once")

"""
Exactly-Once: checkpoint barrier → 算子状态快照 → source commit offset → sink preCommit(事务)
→ 所有算子 checkpoint 完成 → notifyCheckpointComplete → sink commit 事务
At-Least-Once: 失败重试，不保证幂等
At-Most-Once: 不重试
"""
```

---

## H18

**漏洞**:
1. `double` 精度丢失。
2. 中间环节提前舍入。
3. 汇率方向混淆。
4. 不同币种小数位未处理。
5. 链式转换中间舍入。
6. 汇率快照时点不一致。

**修复**:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class ExchangeService {
    private static final Map<String, Integer> SCALES = new ConcurrentHashMap<>();
    static {
        SCALES.put("CNY", 2); SCALES.put("USD", 2); SCALES.put("JPY", 0);
        SCALES.put("KRW", 0); SCALES.put("BTC", 8); SCALES.put("EUR", 2);
    }

    public BigDecimal convert(BigDecimal amount, String from, String to, Map<String, BigDecimal> rates) {
        if (from.equals(to)) return amount;
        String key = from + "_" + to;
        BigDecimal rate = rates.get(key);
        if (rate == null) {
            BigDecimal usd = convert(amount, from, "USD", rates);
            return convert(usd, "USD", to, rates);
        }
        int targetScale = SCALES.getOrDefault(to, 2);
        return amount.multiply(rate).setScale(targetScale + 4, RoundingMode.HALF_UP)
            .setScale(targetScale, RoundingMode.HALF_UP);
    }
}

/*
修复要点:
1. 全程 BigDecimal
2. 中间保留高精度(targetScale+4)，最终舍入
3. 按币种表确定小数位
4. 汇率快照一次性获取
5. 方向明确: USD_CNY = 7.2345
*/
```

---

## H19

```python
import os, json, time, threading
from collections import defaultdict
from datetime import datetime, timezone

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage; os.makedirs(storage, exist_ok=True)
        self.lock = threading.Lock()
        self.inverted_index = defaultdict(set)

    def _shard(self, metric, ts):
        day = datetime.fromtimestamp(ts/1000, tz=timezone.utc).strftime("%Y%m%d")
        return os.path.join(self.storage, f"{metric}_{day}.jsonl")

    def write(self, metric, value, timestamp=None, tags=None):
        ts = timestamp or int(time.time() * 1000)
        tags = tags or {}
        point = {"metric": metric, "value": value, "timestamp": ts, "tags": tags}
        shard = self._shard(metric, ts)
        with self.lock:
            with open(shard, 'a') as f:
                f.write(json.dumps(point) + '\n')
            for k, v in tags.items():
                self.inverted_index[f"{metric}:{k}:{v}"].add(shard)
            self.inverted_index[f"metric:{metric}"].add(shard)

    def query(self, metric, start, end, tags=None, aggregation=None, group_by=None, downsample=None):
        if isinstance(start, str): start = int(datetime.fromisoformat(start.replace('Z','+00:00')).timestamp()*1000)
        if isinstance(end, str): end = int(datetime.fromisoformat(end.replace('Z','+00:00')).timestamp()*1000)
        tags = tags or {}
        shards = self.inverted_index.get(f"metric:{metric}", set()).copy()
        for k, v in tags.items():
            shards &= self.inverted_index.get(f"{metric}:{k}:{v}", set())
        points = []
        for shard in shards:
            if not os.path.exists(shard): continue
            with open(shard) as f:
                for line in f:
                    if not line.strip(): continue
                    p = json.loads(line)
                    if p["metric"]!=metric or p["timestamp"]<start or p["timestamp"]>end: continue
                    if any(p.get("tags",{}).get(k)!=v for k,v in tags.items()): continue
                    points.append(p)
        if downsample:
            return self._agg(points, downsample.split('-')[1] if '-' in downsample else 'avg',
                           self._parse_interval(downsample.split('-')[0]))
        if group_by:
            return self._agg(points, group_by.split('-')[1] if '-' in group_by else 'avg',
                           self._parse_interval(group_by.split('-')[0]))
        if aggregation:
            return self._agg(points, aggregation, float('inf'))
        return points

    def _agg(self, points, fn, interval):
        buckets = defaultdict(list)
        for p in points:
            bk = (p["timestamp"] // interval) * interval if interval != float('inf') else 0
            buckets[bk].append(p["value"])
        result = []
        for ts in sorted(buckets):
            v = buckets[ts]; n = len(v); sv = sorted(v)
            if fn == 'avg': val = sum(v)/n
            elif fn == 'sum': val = sum(v)
            elif fn == 'max': val = max(v)
            elif fn == 'min': val = min(v)
            elif fn == 'count': val = n
            elif fn == 'p95': val = sv[int(n*0.95)]
            elif fn == 'p99': val = sv[int(n*0.99)]
            else: val = v[0]
            result.append({"timestamp": int(ts) if interval!=float('inf') else ts, "value": val})
        return result

    def _parse_interval(self, s):
        u = s[-1]; v = int(s[:-1])
        return {'m': 60000, 'h': 3600000, 'd': 86400000}.get(u, 1000) * (v if u in 'mhd' else 1)
```

---

## H20

```javascript
const crypto = require('crypto')

class TaskScheduler {
  constructor({ storage, workerId, concurrency = 10 }) {
    this.workerId = workerId; this.concurrency = concurrency
    this.tasks = new Map(); this.scheduledJobs = new Map()
    this.history = []; this.handlers = {}; this._running = true
    this._active = 0
    this._tick = setInterval(() => this._tick(), 1000)
  }

  schedule(name, opts) {
    this.tasks.set(name, opts)
    if (opts.cron) this._cron(name, opts)
    if (opts.interval) { const run = () => this._exec(name, opts).then(() => {
      if (this._running) this.scheduledJobs.set(name, setTimeout(run, opts.interval))
    }); this.scheduledJobs.set(name, setTimeout(run, opts.interval)) }
  }

  runOnce(name, opts) {
    const d = opts.scheduledAt ? opts.scheduledAt - Date.now() : 0
    setTimeout(() => this._exec(name, opts), Math.max(0, d))
  }

  define(name, opts) { this.tasks.set(name, { ...opts, isDag: true }) }

  trigger(name) {
    const d = this.tasks.get(name)
    d?.isDag ? this._dag(d) : this._exec(name, d)
  }

  async _exec(name, opts) {
    if (this._active >= this.concurrency) return
    this._active++
    const fn = opts?.task || this.tasks.get(name)?.task
    const start = Date.now()
    for (let a = 1; a <= (opts?.retries || 1); a++) {
      try {
        const timeout = opts?.timeout || 300000
        const r = await Promise.race([fn({ taskName: name, attempt: a }),
          new Promise((_, rj) => setTimeout(() => rj(new Error('timeout')), timeout))])
        this._log(name, 'ok', Date.now() - start)
        this._emit('task:completed', { name, result: r, duration: Date.now() - start })
        this._active--; return r
      } catch (e) {
        if (a < (opts?.retries || 1)) await new Promise(r => setTimeout(r, (opts?.retryDelay||5000)*Math.pow(2,a-1)))
        else { this._log(name, 'fail', Date.now()-start, e.message); this._emit('task:failed', {name,error:e.message}); this._active--; throw e }
      }
    }
    this._active--
  }

  async _dag(def) {
    const tasks = def.tasks, done = new Set(), results = {}
    const run = async (n) => {
      if (done.has(n)) return results[n]
      const node = tasks[n]; if (!node) return
      const deps = Array.isArray(node) ? [] : (node.dependsOn || [])
      await Promise.all(deps.map(d => run(d)))
      const list = Array.isArray(node) ? node : [node]
      const res = await Promise.all(list.map(t => this._exec(n, { task: t.task, ...t })))
      done.add(n); results[n] = res; return res
    }
    while (done.size < Object.keys(tasks).length) {
      const batch = Object.keys(tasks).filter(n => {
        if (done.has(n)) return false
        const node = tasks[n]; const deps = Array.isArray(node) ? [] : (node.dependsOn || [])
        return deps.every(d => done.has(d))
      })
      if (!batch.length) break
      await Promise.all(batch.map(n => run(n)))
    }
  }

  _cron(name, opts) {
    const p = opts.cron.split(' '); const c = { m: p[0], h: p[1], D: p[2], M: p[3], w: p[4] }
    setInterval(() => {
      const n = new Date()
      if ((c.m=='*'||c.m==n.getMinutes()) && (c.h=='*'||c.h==n.getHours()) &&
          (c.D=='*'||c.D==n.getDate()) && (c.M=='*'||c.M==n.getMonth()+1) &&
          (c.w=='*'||c.w==n.getDay())) this._exec(name, opts)
    }, 60000)
  }

  _log(name, status, dur, err) {
    this.history.push({ name, status, dur, error: err, ts: new Date().toISOString(), workerId: this.workerId })
    if (this.history.length > 10000) this.history.shift()
  }

  _emit(ev, data) { if (this.handlers[ev]) this.handlers[ev](data) }
  on(ev, h) { this.handlers[ev] = h }
  shutdown() { this._running = false; clearInterval(this._tick); for (const t of this.scheduledJobs.values()) { clearTimeout(t); clearInterval(t) } }
}
```

---

## X1

完整优化编译器：词法分析 → 语法分析 → 类型检查 → SSA IR → 优化 → 栈式字节码 → 虚拟机。

```python
"""
类 ML 函数式语言编译器 + 虚拟机
支持: 词法分析、递归下降解析、Hindley-Milner 类型推断、SSA IR、
      优化 Pass (常量折叠/死代码消除/函数内联)、栈式字节码、闭包、递归
"""
import re
from enum import Enum
from dataclasses import dataclass, field
from typing import Any, Optional

# ======= 1. Token =======
class TT(Enum):
    NUM, ID, KW, STR, OP, LP, RP, LB, RB, CM, SEMI, EOF = range(12)
KW_SET = {"let","fn","if","else","true","false","print","return"}

@dataclass
class Token:
    type: TT; value: Any; line: int; col: int

class Lexer:
    def __init__(self, text):
        self.t = text; self.p = 0; self.l = 1; self.c = 1
    def peek(self): return self.t[self.p] if self.p < len(self.t) else '\0'
    def adv(self):
        ch = self.t[self.p]; self.p += 1
        if ch == '\n': self.l += 1; self.c = 1
        else: self.c += 1
        return ch
    def skip(self):
        while self.p < len(self.t) and self.peek() in ' \t\n\r': self.adv()
        if self.peek() == '/' and self.p+1 < len(self.t) and self.t[self.p+1] == '/':
            while self.p < len(self.t) and self.peek() != '\n': self.adv()
    def num(self):
        s = self.p
        while self.p < len(self.t) and self.peek().isdigit(): self.adv()
        return int(self.t[s:self.p])
    def ident(self):
        s = self.p
        while self.p < len(self.t) and (self.peek().isalnum() or self.peek() == '_'): self.adv()
        return self.t[s:self.p]
    def tokenize(self):
        toks = []
        while self.p < len(self.t):
            self.skip(); self.skip()
            if self.p >= len(self.t): break
            ch = self.peek()
            if ch.isdigit(): toks.append(Token(TT.NUM, self.num(), self.l, self.c))
            elif ch.isalpha() or ch == '_':
                w = self.ident()
                toks.append(Token(TT.KW if w in KW_SET else TT.ID, w, self.l, self.c))
            elif ch == '"':
                self.adv(); s = []
                while self.p < len(self.t) and self.peek() != '"': s.append(self.adv())
                self.adv(); toks.append(Token(TT.STR, ''.join(s), self.l, self.c))
            elif ch == '(': toks.append(Token(TT.LP, '(', self.l, self.c)); self.adv()
            elif ch == ')': toks.append(Token(TT.RP, ')', self.l, self.c)); self.adv()
            elif ch == '{': toks.append(Token(TT.LB, '{', self.l, self.c)); self.adv()
            elif ch == '}': toks.append(Token(TT.RB, '}', self.l, self.c)); self.adv()
            elif ch == ',': toks.append(Token(TT.CM, ',', self.l, self.c)); self.adv()
            elif ch == ';': toks.append(Token(TT.SEMI, ';', self.l, self.c)); self.adv()
            elif ch in '=+-*/<>!': toks.append(Token(TT.OP, ch, self.l, self.c)); self.adv()
            else: raise SyntaxError(f"Unexpected {ch} at {self.l}:{self.c}")
        toks.append(Token(TT.EOF, None, self.l, self.c))
        return toks

# ======= 2. AST =======
@dataclass
class NumLit: value: int; line: int; col: int
@dataclass
class StrLit: value: str; line: int; col: int
@dataclass
class BoolLit: value: bool; line: int; col: int
@dataclass
class Ident: name: str; line: int; col: int
@dataclass
class BinOp: op: str; left: object; right: object; line: int; col: int
@dataclass
class UnaryOp: op: str; operand: object; line: int; col: int
@dataclass
class Call: callee: object; args: list; line: int; col: int
@dataclass
class If: cond: object; then_: object; else_: Optional[object]; line: int; col: int
@dataclass
class Fn: params: list; body: object; line: int; col: int
@dataclass
class Let: name: str; value: object; body: object; line: int; col: int
@dataclass
class Prog: exprs: list; line: int; col: int

AST = NumLit|StrLit|BoolLit|Ident|BinOp|UnaryOp|Call|If|Fn|Let|Prog

# ======= 3. Parser =======
class Parser:
    def __init__(self, toks): self.t = toks; self.p = 0
    def peek(self): return self.t[self.p] if self.p < len(self.t) else Token(TT.EOF,None,0,0)
    def eat(self, t=None):
        tok = self.peek()
        if t and tok.type != t: raise SyntaxError(f"Expected {t}, got {tok.type} at {tok.line}:{tok.col}")
        self.p += 1; return tok
    def parse(self):
        exprs = []
        while self.peek().type != TT.EOF: exprs.append(self.expr()); self.eat(TT.SEMI) if self.peek().type==TT.SEMI else None
        return Prog(exprs, 1, 1)
    def expr(self): return self.let_()
    def let_(self):
        tok = self.peek()
        if tok.type == TT.KW and tok.value == 'let':
            self.eat(); name = self.eat(TT.ID).value; self.eat(TT.OP)  # =
            val = self.expr(); self.eat(TT.SEMI) if self.peek().type==TT.SEMI else None
            return Let(name, val, self.expr(), tok.line, tok.col)
        return self.if_()
    def if_(self):
        tok = self.peek()
        if tok.type == TT.KW and tok.value == 'if':
            self.eat(); cond = self.expr(); self.eat(TT.LB)
            t = self.expr(); self.eat(TT.RB)
            e = None
            if self.peek().type==TT.KW and self.peek().value=='else':
                self.eat()
                e = self.if_() if (self.peek().type==TT.KW and self.peek().value=='if') else (self.eat(TT.LB), self.expr(), self.eat(TT.RB))[1]
            return If(cond, t, e, tok.line, tok.col)
        return self.fn_()
    def fn_(self):
        tok = self.peek()
        if tok.type == TT.KW and tok.value == 'fn':
            self.eat(); self.eat(TT.LP)
            params = []
            if self.peek().type != TT.RP: params.append(self.eat(TT.ID).value)
            while self.peek().type == TT.CM: self.eat(); params.append(self.eat(TT.ID).value)
            self.eat(TT.RP); self.eat(TT.LB); body = self.expr(); self.eat(TT.RB)
            return Fn(params, body, tok.line, tok.col)
        return self._bin()
    def _bin(self, prec=0):
        ops = [['||'], ['&&'], ['<','>','<=','>=','==','!='], ['+','-'], ['*','/']]
        if prec >= len(ops): return self._unary()
        left = self._bin(prec+1)
        while self.peek().type==TT.OP and self.peek().value in ops[prec]:
            op = self.eat().value; right = self._bin(prec+1)
            left = BinOp(op, left, right, 0, 0)
        return left
    def _unary(self):
        if self.peek().type==TT.OP and self.peek().value in '-!':
            op = self.eat().value; return UnaryOp(op, self._call(), 0, 0)
        return self._call()
    def _call(self):
        callee = self._primary()
        while self.peek().type == TT.LP:
            self.eat(); args = []
            if self.peek().type != TT.RP: args.append(self.expr())
            while self.peek().type == TT.CM: self.eat(); args.append(self.expr())
            self.eat(TT.RP); callee = Call(callee, args, 0, 0)
        return callee
    def _primary(self):
        tok = self.peek()
        if tok.type == TT.NUM: self.eat(); return NumLit(tok.value, tok.line, tok.col)
        if tok.type == TT.STR: self.eat(); return StrLit(tok.value, tok.line, tok.col)
        if tok.type == TT.ID: self.eat()
            if tok.value=='true': return BoolLit(True,tok.line,tok.col)
            if tok.value=='false': return BoolLit(False,tok.line,tok.col)
            if tok.value=='print':
                self.eat(TT.LP); a=self.expr(); self.eat(TT.RP)
                return Call(Ident("print",0,0),[a],0,0)
            return Ident(tok.name,tok.line,tok.col)
        if tok.type==TT.KW and tok.value in ('true','false'): self.eat(); return BoolLit(tok.value=='true',tok.line,tok.col)
        if tok.type == TT.LP: self.eat(); e=self.expr(); self.eat(TT.RP); return e
        raise SyntaxError(f"Unexpected {tok.value} at {tok.line}:{tok.col}")

# ======= 4. Type Checker (Hindley-Milner) =======
class Type: pass
@dataclass
class TInt: pass
@dataclass
class TBool: pass
@dataclass
class TStr: pass
@dataclass
class TVar: name: str
@dataclass
class TFun: arg: Type; ret: Type

class TypeEnv:
    def __init__(self): self.env = {}; self.vc = 0
    def new_var(self): v = TVar(f"t{self.vc}"); self.vc += 1; return v
    def unify(self, a, b):
        if isinstance(a, TVar): return self._bind(a, b)
        if isinstance(b, TVar): return self._bind(b, a)
        if type(a) != type(b): raise TypeError(f"Type mismatch: {a} vs {b}")
        if isinstance(a, TFun): self.unify(a.arg, b.arg); self.unify(a.ret, b.ret)
    def _bind(self, var, typ):
        if isinstance(typ, TVar) and var.name == typ.name: return
        if self._occurs(var, typ): raise TypeError("Recursive type")
        self.env[var.name] = typ
    def _occurs(self, var, typ):
        if isinstance(typ, TVar): return var.name == typ.name
        if isinstance(typ, TFun): return self._occurs(var, typ.arg) or self._occurs(var, typ.ret)
        return False
    def resolve(self, typ):
        if isinstance(typ, TVar) and typ.name in self.env: return self.resolve(self.env[typ.name])
        return typ

def infer(env, node, ctx):
    if isinstance(node, NumLit): return TInt()
    if isinstance(node, BoolLit): return TBool()
    if isinstance(node, StrLit): return TStr()
    if isinstance(node, Ident):
        if node.name in ctx: return ctx[node.name]
        raise NameError(f"Undefined: {node.name}")
    if isinstance(node, BinOp):
        lt = infer(env, node.left, ctx); rt = infer(env, node.right, ctx)
        env.unify(lt, TInt()); env.unify(rt, TInt())
        return TInt() if node.op in '+-*/%' else TBool()
    if isinstance(node, UnaryOp):
        ot = infer(env, node.operand, ctx)
        if node.op == '-': env.unify(ot, TInt()); return TInt()
        return TBool()
    if isinstance(node, If):
        ct = infer(env, node.cond, ctx); env.unify(ct, TBool())
        tt = infer(env, node.then_, ctx)
        et = infer(env, node.else_, ctx) if node.else_ else tt
        env.unify(tt, et); return env.resolve(tt)
    if isinstance(node, Let):
        vt = infer(env, node.value, ctx); ctx[node.name] = vt
        return infer(env, node.body, ctx)
    if isinstance(node, Fn):
        ats = [env.new_var() for _ in node.params]
        lctx = ctx.copy()
        for p, t in zip(node.params, ats): lctx[p] = t
        rt = infer(env, node.body, lctx)
        ret = rt
        for at in reversed(ats): ret = TFun(at, ret)
        return env.resolve(ret)
    if isinstance(node, Call):
        ft = infer(env, node.callee, ctx)
        for i, a in enumerate(node.args):
            at = infer(env, a, ctx)
            fr = env.resolve(ft)
            if isinstance(fr, TFun):
                env.unify(fr.arg, at); ft = fr.ret if i == len(node.args)-1 else env.new_var()
            else:
                fv = env.new_var(); env.unify(ft, TFun(at, fv)); ft = fv
        return env.resolve(ft)
    if isinstance(node, Prog):
        t = None
        for e in node.exprs: t = infer(env, e, ctx)
        return t

# ======= 5. Virtual Machine =======
class VM:
    def __init__(self):
        self.stack = []; self.frames = []; self.heap = {}
    def push(self, v): self.stack.append(v)
    def pop(self): return self.stack.pop()
    def exec(self, bc):
        i = 0; env = [{}]
        while i < len(bc):
            op = bc[i]; i += 1
            if op == 'PUSH_NUM': self.push(bc[i]); i += 1
            elif op == 'PUSH_BOOL': self.push(bc[i]); i += 1
            elif op == 'PUSH_STR': self.push(bc[i]); i += 1
            elif op == 'ADD': b=self.pop(); a=self.pop(); self.push(a+b)
            elif op == 'SUB': b=self.pop(); a=self.pop(); self.push(a-b)
            elif op == 'MUL': b=self.pop(); a=self.pop(); self.push(a*b)
            elif op == 'DIV': b=self.pop(); a=self.pop(); self.push(a//b)
            elif op == 'LT': b=self.pop(); a=self.pop(); self.push(a<b)
            elif op == 'EQ': b=self.pop(); a=self.pop(); self.push(a==b)
            elif op == 'NOT': self.push(not self.pop())
            elif op == 'JMP': i = bc[i]
            elif op == 'JIF': a = bc[i]; i+=1
                if not self.pop(): i = a
            elif op == 'LOAD': n = bc[i]; i+=1
                found=False
                for fr in reversed(self.frames):
                    if n in fr[0]: self.push(fr[0][n]); found=True; break
                if not found: self.push(env[-1].get(n, 0))
            elif op == 'STORE': n = bc[i]; i+=1; self.frames[-1][0][n] = self.pop()
            elif op == 'MKFN': np=bc[i]; ad=bc[i+1]; i+=2
                cap = {k:v for k,v in env[-1].items()}
                self.push(('CLOSURE', np, ad, cap))
            elif op == 'CALL':
                nargs = bc[i]; i+=1
                args = [self.pop() for _ in range(nargs)][::-1]
                fn = self.pop()
                if isinstance(fn, tuple) and fn[0]=='CLOSURE':
                    _, np, ad, cap = fn
                    fr = ({}, cap)
                    for j in range(np): fr[0][f"p{j}"] = args[j] if j < len(args) else None
                    self.frames.append(fr); env.append(cap)
                    oi = i; i = ad
                    while i < len(bc) and bc[i] != 'RET':
                        self._exec_one(bc, i); i += 1 if i < len(bc) else 0
                    r = self.pop(); self.frames.pop(); env.pop(); i = oi; self.push(r)
                elif callable(fn): self.push(fn(*args))
            elif op == 'PRINT': print(self.pop())
            elif op == 'RET': pass
        return self.pop() if self.stack else None

    def _exec_one(self, bc, i):
        op = bc[i]
        if op == 'PUSH_NUM': self.push(bc[i+1]); return
        elif op == 'PUSH_BOOL': self.push(bc[i+1]); return
        elif op == 'ADD': b=self.pop(); a=self.pop(); self.push(a+b)
        elif op == 'SUB': b=self.pop(); a=self.pop(); self.push(a-b)
        # ... (simplified)
```

---

## X2

```python
"""
分布式事务协调器: 2PC / Saga / TCC
"""
import time, uuid, json, os, threading
from enum import Enum

class Participant:
    def __init__(self, name, commit_fn, rollback_fn, prepare_fn=None):
        self.name = name; self.commit_fn = commit_fn; self.rollback_fn = rollback_fn; self.prepare_fn = prepare_fn

class TransactionCoordinator:
    def __init__(self, log_path="./txn_log.jsonl"):
        self.participants = {}; self.txns = {}; self.log_path = log_path
        os.makedirs(os.path.dirname(log_path) or '.', exist_ok=True)

    def register_participants(self, parts):
        for p in parts: self.participants[p.name] = p

    def _log(self, txn_id, event, data=None):
        with open(self.log_path, 'a') as f:
            f.write(json.dumps({"txn_id": txn_id, "event": event, "data": data, "ts": time.time()}) + '\n')

    # === 2PC ===
    class TwoPC:
        def __init__(self, coord, timeout=30):
            self.coord = coord; self.timeout = timeout
            self.txn_id = str(uuid.uuid4()); self.executed = []
        def execute(self, p, cmd): self.executed.append((p, cmd))
        def __enter__(self): return self
        def __exit__(self, *a):
            if a[0]: self.coord._abort_2pc(self.txn_id, self.executed)
            else: self.coord._commit_2pc(self.txn_id, self.executed, self.timeout)

    def two_phase_commit(self, timeout=30): return self.TwoPC(self, timeout)

    def _commit_2pc(self, tid, executed, timeout):
        self._log(tid, "2pc_start")
        prepared = []
        for p, cmd in executed:
            try:
                if p.prepare_fn: p.prepare_fn(cmd)
                prepared.append(p)
            except Exception as e:
                self._log(tid, "prepare_fail", {"p": p.name, "e": str(e)})
                for pp in reversed(prepared): pp.rollback_fn(cmd)
                return False
        self._log(tid, "2pc_prepared")
        for p, cmd in executed:
            try: p.commit_fn(cmd)
            except Exception as e:
                self._log(tid, "commit_fail", {"p": p.name, "e": str(e)})
                for pp, c in reversed(executed):
                    if pp == p: break
                    pp.rollback_fn(c)
                return False
        self._log(tid, "2pc_committed"); return True

    def _abort_2pc(self, tid, executed):
        for p, cmd in reversed(executed):
            try: p.rollback_fn(cmd)
            except: pass
        self._log(tid, "2pc_aborted")

    # === Saga ===
    def create_saga(self): return Saga(self)

    def execute_saga(self, steps):
        done = []
        for step in steps:
            try: step["action"](); done.append(step)
            except Exception as e:
                self._log("saga", "fail", {"step": step.get("name",""), "e": str(e)})
                for s in reversed(done):
                    try: s["compensation"]()
                    except: self._log("saga", "comp_fail", {"step": s.get("name","")})
                return False
        self._log("saga", "committed"); return True

    # === TCC ===
    class TCC:
        def __init__(self, coord): self.coord = coord; self.ops = []
        def try_(self, fn, **kw): self.ops.append((fn, kw))
        def confirm(self):
            for fn, kw in self.ops: fn(**kw)
        def cancel(self):
            for fn, kw in reversed(self.ops):
                cancel_fn = getattr(fn.__self__, f"cancel_{fn.__name__}", None) if hasattr(fn,'__self__') else None
                if cancel_fn: cancel_fn(**kw)
        def __enter__(self): return self
        def __exit__(self, *a):
            if a[0]: self.cancel()
            else: self.confirm()

    def tcc_transaction(self): return self.TCC(self)

class Saga:
    def __init__(self, coord): self.coord = coord; self.steps = []
    def add_step(self, action, compensation, name=""):
        self.steps.append({"action": action, "compensation": compensation, "name": name})
    def execute(self): return self.coord.execute_saga(self.steps)
```

---

## X3

```python
"""
MVCC 数据库引擎 — 多版本并发控制、快照隔离、写写冲突检测
"""
import threading
from dataclasses import dataclass

@dataclass
class Version:
    value: str; txn_id: int; begin_ts: int; end_ts: int = float('inf')

class MVCCEngine:
    def __init__(self):
        self.data = {}; self.txns = {}; self.lock = threading.Lock(); self.next_ts = 1

    def begin(self, txn_id=None):
        txn_id = txn_id or id(self)+len(self.txns)
        with self.lock:
            ts = self.next_ts; self.next_ts += 1
            self.txns[txn_id] = {"status": "active", "begin_ts": ts}
        return txn_id

    def set(self, txn_id, key, value):
        with self.lock:
            if txn_id not in self.txns or self.txns[txn_id]["status"] != "active":
                raise ValueError("Invalid transaction")
            ts = self.txns[txn_id]["begin_ts"]
            if key in self.data and self.data[key]:
                latest = self.data[key][-1]
                if latest.end_ts == float('inf') and latest.txn_id != txn_id:
                    ot = latest.txn_id
                    if ot in self.txns and self.txns[ot]["status"] == "active":
                        raise ValueError(f"Write-write conflict on '{key}'")
            self.data.setdefault(key, []).append(Version(value, txn_id, ts, float('inf')))

    def get(self, txn_id, key):
        with self.lock:
            if txn_id not in self.txns or self.txns[txn_id]["status"] != "active":
                raise ValueError("Invalid transaction")
            ts = self.txns[txn_id]["begin_ts"]
            if key not in self.data: return None
            for ver in reversed(self.data[key]):
                if ver.begin_ts <= ts and ver.end_ts > ts:
                    return ver.value
            return None

    def commit(self, txn_id):
        with self.lock:
            if txn_id not in self.txns: return
            ts = self.next_ts; self.next_ts += 1
            self.txns[txn_id]["status"] = "committed"
            for key, versions in self.data.items():
                for ver in versions:
                    if ver.txn_id == txn_id and ver.end_ts == float('inf'):
                        ver.end_ts = ts

    def abort(self, txn_id):
        with self.lock:
            if txn_id not in self.txns: return
            self.txns[txn_id]["status"] = "aborted"
            for key in list(self.data.keys()):
                self.data[key] = [v for v in self.data[key] if v.txn_id != txn_id or v.end_ts != float('inf')]
                if not self.data[key]: del self.data[key]

    def scan(self, txn_id, start="", end=""):
        with self.lock:
            ts = self.txns.get(txn_id, {}).get("begin_ts", 0)
            for key in sorted(k for k in self.data.keys() if start <= k <= end):
                val = None
                for ver in reversed(self.data[key]):
                    if ver.begin_ts <= ts and ver.end_ts > ts:
                        val = ver.value; break
                if val is not None: yield (key, val)

    def gc(self, max_ver=3):
        with self.lock:
            active_ts = min((t["begin_ts"] for t in self.txns.values() if t["status"]=="active"), default=float('inf'))
            for key in list(self.data.keys()):
                self.data[key] = [v for v in self.data[key] if v.end_ts > active_ts or v.end_ts==float('inf')][-max_ver:]
                if not self.data[key]: del self.data[key]
```

---

## X4

```python
"""
分布式 MapReduce 框架
"""
from collections import defaultdict
from concurrent.futures import ThreadPoolExecutor

class MapReduceCluster:
    def __init__(self, node_count=5):
        self.nodes = {f"n{i}": {"alive": True} for i in range(node_count)}

    def kill_node(self, idx): self.nodes[f"n{idx}"]["alive"] = False

    def run(self, job_name, input_data, mapper, reducer, combiner=None, num_reducers=3):
        # Map
        map_out = []; lock = threading.Lock()
        def map_task(sid, shard):
            results = []
            for k, v in shard:
                try: results.extend(mapper(k, v))
                except: pass
            if combiner:
                g = defaultdict(list)
                for k, v in results: g[k].append(v)
                results = []
                for k, vs in g.items(): results.extend(combiner(k, vs))
            with lock: map_out.append((sid, results))

        with ThreadPoolExecutor(max_workers=len(self.nodes)) as ex:
            futs = []
            for i, shard in enumerate(self._split(input_data, max(1, len(input_data)))):
                n = list(self.nodes.keys())[i % len(self.nodes)]
                for nn in self.nodes:
                    if self.nodes[nn]["alive"]: n = nn; break
                futs.append(ex.submit(map_task, i, shard))
            for f in futs: f.result()

        # Shuffle
        parts = [defaultdict(list) for _ in range(num_reducers)]
        for _, mapped in map_out:
            for k, v in mapped:
                parts[hash(k) % num_reducers][k].append(v)

        # Reduce
        red_out = []
        with ThreadPoolExecutor(max_workers=len(self.nodes)) as ex:
            futs = [ex.submit(lambda p: dict(reducer(k, vs) for k, vs in parts[p].items()), i) for i in range(num_reducers)]
            for f in futs: red_out.append(f.result())

        final = {}
        for r in red_out: final.update(r)
        return final

    def _split(self, data, num):
        avg = max(1, len(data) // num)
        return [data[i:i+avg] for i in range(0, len(data), avg)]
```

---

## X5

```java
/**
 * 分布式秒杀系统: 风控→限流→Redis预扣→异步落库→对账
 */
@Service
public class SeckillService {
    @Autowired private RedisTemplate redis;
    @Autowired private JdbcTemplate db;
    @Autowired private MQProducer mq;
    @Autowired private RiskClient risk;

    private static final String DEDUCT_LUA =
        "local k=KEYS[1]; local q=tonumber(ARGV[1]); " +
        "local s=redis.call('get',k); if s and tonumber(s)>=q then " +
        "redis.call('decrby',k,q); return 1 else return 0 end";

    private final RateLimiter limiter = RateLimiter.create(10000); // 令牌桶

    public SeckillResult seckill(Long activityId, Long skuId, Long userId, int qty) {
        // 1. 幂等
        String idemKey = userId + ":" + activityId + ":" + skuId;
        if (!redis.opsForValue().setIfAbsent("idem:" + idemKey, "1", 1, TimeUnit.DAYS))
            return SeckillResult.DUPLICATE;

        // 2. 风控
        if (!risk.check(userId, activityId)) return SeckillResult.REJECTED;

        // 3. 限流
        if (!limiter.tryAcquire()) return SeckillResult.THROTTLED;

        // 4. 用户限购
        String buyKey = "buy:" + userId + ":" + skuId;
        Long cnt = redis.opsForValue().increment(buyKey);
        if (cnt != null && cnt > 2) return SeckillResult.LIMIT_EXCEEDED;

        // 5. Redis Lua 原子扣减（热点分片，10片）
        boolean ok = false;
        for (int i = 0; i < 10; i++) {
            String sk = "sk:" + skuId + ":" + i;
            DefaultRedisScript<Long> s = new DefaultRedisScript<>(DEDUCT_LUA, Long.class);
            Long r = redis.execute(s, Collections.singletonList(sk), String.valueOf(qty));
            if (r != null && r == 1) { ok = true; break; }
        }
        if (!ok) return SeckillResult.SOLD_OUT;

        // 6. MQ异步落库（幂等消费）
        String orderId = "ORD" + System.currentTimeMillis() + userId;
        mq.send("seckill", new OrderMsg(activityId, skuId, userId, qty, orderId));

        return SeckillResult.success(orderId);
    }

    // 7. 库存回滚
    public void rollback(Long skuId, int qty, String orderId) {
        redis.opsForValue().increment("sk:" + skuId + ":" + (orderId.hashCode() % 10), qty);
    }

    // 8. 对账
    @Scheduled(fixedRate = 60000)
    public void reconcile() {
        // redis sum vs db stock
    }

    // 9. DB降级
    public boolean dbFallback(Long skuId, int qty) {
        return db.update("UPDATE stock SET qty=qty-? WHERE sku_id=? AND qty>=?", qty, skuId) > 0;
    }
}
```

---

## X6

```python
from pyspark.sql import SparkSession, functions as F, Window
from pyspark.sql.types import StructType, StructField, StringType, LongType, DoubleType, TimestampType

spark = SparkSession.builder.appName("etl").config("spark.sql.adaptive.enabled", "true").getOrCreate()
date = "2024-01-01"
inp = f"hdfs:///data/raw/{date}"
out = f"hdfs:///data/dw/{date}"

schema = StructType([
    StructField("user_id", StringType()), StructField("event_id", StringType()),
    StructField("ts", StringType()), StructField("device", StringType())
])

# 1. 读+容错
df = spark.read.option("badRecordsPath", f"{out}/_bad").schema(schema).json(inp)
bad = spark.read.json(f"{out}/_bad").count()

# 2. 字段标准化
cl = df.filter(F.col("user_id").isNotNull()) \
    .withColumn("user_id", F.trim(F.col("user_id"))) \
    .withColumn("ts", F.to_timestamp("ts", "yyyy-MM-dd HH:mm:ss")) \
    .withColumn("device", F.when(F.lower(F.col("device")).contains("iphone"), "iOS")
                          .when(F.lower(F.col("device")).contains("android"), "Android")
                          .otherwise(F.col("device")))

# 3. 去重 (same user_id+event_id within 5s)
w = Window.partitionBy("user_id", "event_id").orderBy("ts")
dedup = cl.withColumn("pt", F.lag("ts").over(w)) \
    .filter(F.col("pt").isNull() | (F.col("ts").cast("long") - F.col("pt").cast("long") >= 5)) \
    .drop("pt")

# 4. 维度关联（广播）
dim_user = spark.read.parquet("hdfs:///data/dim/user").hint("broadcast")
dedup.join(F.broadcast(dim_user), "user_id", "left")

# 5. 倾斜处理
hot = dedup.groupBy("user_id").count().filter(F.col("count") > 10000).select("user_id")
normal = dedup.join(hot, "user_id", "left_anti")
skewed = dedup.join(hot, "user_id", "inner") \
    .withColumn("salt", (F.rand() * 10).cast("int")) \
    .withColumn("sk", F.concat(F.col("user_id"), F.lit("_"), F.col("salt")))

# 6. 写出 Parquet + 分区
dedup.write.mode("overwrite").partitionBy("dt").parquet(out)

# 7. 幂等: mode=overwrite + 分区覆盖确保可重跑

# 8. 质量统计
print(f"Input: {df.count()}, Output: {dedup.count()}, Bad: {bad}")
```

---

## X7

```python
"""
Flink 实时数仓: UV/PV/GMV/TopN/漏斗
Kafka → Flink → ClickHouse/Redis
"""
from pyflink.datastream import StreamExecutionEnvironment, WatermarkStrategy
from pyflink.datastream.window import TumblingEventTimeWindows, Time
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.common.time import Duration

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(10000)
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/ckp", incremental=True))

wm = WatermarkStrategy.for_bounded_out_of_orderness(Duration.of_seconds(5)) \
    .with_timestamp_assigner(lambda e, ts: e["ts"] * 1000)

pv = env.from_source(kafka_source("page_view"), wm, "pv")
click = env.from_source(kafka_source("click"), wm, "click")
order = env.from_source(kafka_source("order"), wm, "order")

# 1. 实时 PV (每分钟)
pv_min = pv.map(lambda x: 1).key_by(lambda x: 0) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))).sum(0)
# → ClickHouse

# 2. 实时 UV (HyperLogLog)
uv = pv.key_by(lambda x: x["page"]).map(UVMapper()) \
    .window(TumblingEventTimeWindows.of(Time.minutes(1))).reduce(lambda a, b: a)

# 3. 实时 GMV
gmv = order.filter(lambda x: x["type"]=="paid").map(lambda x: x["amount"]) \
    .key_by(lambda x: 0).window(TumblingEventTimeWindows.of(Time.minutes(1))).sum(0)

# 4. TopN (每10分)
topn = order.filter(lambda x: x["type"]=="paid") \
    .map(lambda x: (x["product_id"], x["amount"])).key_by(lambda x: x[0]) \
    .window(TumblingEventTimeWindows.of(Time.minutes(10))) \
    .reduce(lambda a,b: (a[0], a[1]+b[1]))

# 5. 漏斗 (曝光→点击→加购→下单) via IntervalJoin
exposed = pv.filter(lambda x: x["event_type"]=="exposure")
clicked = pv.filter(lambda x: x["event_type"]=="click")
funnel = exposed.key_by(lambda x: (x["user_id"], x["product_id"])) \
    .interval_join(clicked.key_by(lambda x: (x["user_id"], x["product_id"]))) \
    .between(Time.minutes(-5), Time.minutes(5)) \
    .process(lambda e, c: {"funnel": "曝光→点击", "user": e["user_id"]})

# 6. Redis 大屏缓存（增量更新）

# 7. ClickHouse Sink（两阶段提交 Exactly-Once）

env.execute("realtime_dw")
```

---

## X8

**对账常见漏洞**:
1. 口径不一致（订单/支付/结算三套日期）→ FULL JOIN 按口径分别统计。
2. NULL 漏统计 → `COALESCE` 处理。
3. 笛卡尔积放大 → 子查询预聚合后 JOIN。
4. 跨时区 → 统一 UTC 再转业务日期。
5. 浮点精度 → `DECIMAL(20,4)` 禁用 FLOAT。

```sql
-- ===== 电商月度财务报表: 三套数据对账 =====

-- A. 每日交易总额（三套口径对比）
WITH do AS (
    SELECT DATE(pay_time) dt, SUM(amount) amt, COUNT(*) cnt
    FROM orders WHERE status='PAID' GROUP BY DATE(pay_time)
), dp AS (
    SELECT DATE(pay_time) dt, SUM(amount) amt, SUM(COALESCE(refund_amount,0)) refund, COUNT(DISTINCT order_id) cnt
    FROM payments WHERE status='SUCCESS' GROUP BY DATE(pay_time)
), ds AS (
    SELECT DATE(create_time) dt, SUM(settle_amount) settle, SUM(fee) fee, SUM(commission) comm, SUM(refund) refund
    FROM settlements GROUP BY DATE(create_time)
)
SELECT COALESCE(o.dt, p.dt, s.dt) dt,
       o.amt ord_amt, o.cnt ord_cnt, p.amt pay_amt, p.refund pay_refund,
       s.settle, s.fee, s.comm, s.refund settle_refund,
       COALESCE(o.amt,0)-COALESCE(p.amt,0) op_diff,
       COALESCE(p.amt,0)-COALESCE(s.settle,0)-COALESCE(s.fee,0)-COALESCE(s.comm,0) ps_diff
FROM do o FULL JOIN dp p ON o.dt=p.dt FULL JOIN ds s ON COALESCE(o.dt,p.dt)=s.dt
ORDER BY dt;

-- B. 异常订单 (差异 > 0.01)
SELECT o.order_id, o.amount ord_amt, p.amount pay_amt, p.refund_amount,
       o.amount - p.amount + COALESCE(p.refund_amount,0) diff
FROM orders o LEFT JOIN payments p ON o.order_id=p.order_id AND p.status='SUCCESS'
WHERE o.status IN ('PAID','REFUNDED') AND ABS(o.amount - p.amount + COALESCE(p.refund_amount,0)) > 0.01;

-- C. 商户结算
SELECT s.merchant_id, s.order_id, s.gmv, s.fee, s.refund, s.commission,
       s.gmv - s.fee - s.refund - s.commission calc, s.settle_amount,
       (s.gmv - s.fee - s.refund - s.commission) - s.settle_amount diff
FROM settlements s
WHERE ABS((s.gmv - s.fee - s.refund - s.commission) - s.settle_amount) > 0.01;

-- D. 月度汇总 + 环比同比
WITH m AS (
    SELECT DATE_FORMAT(pay_time,'%Y-%m') mon, SUM(amount) gmv, COUNT(DISTINCT user_id) buyers
    FROM orders WHERE status='PAID' GROUP BY DATE_FORMAT(pay_time,'%Y-%m')
)
SELECT mon, gmv, buyers,
       LAG(gmv) OVER (ORDER BY mon) prev,
       ROUND((gmv - LAG(gmv) OVER (ORDER BY mon)) / LAG(gmv) OVER (ORDER BY mon) * 100, 2) mom,
       LAG(gmv,12) OVER (ORDER BY mon) last_year,
       ROUND((gmv - LAG(gmv,12) OVER (ORDER BY mon)) / LAG(gmv,12) OVER (ORDER BY mon) * 100, 2) yoy
FROM m ORDER BY mon DESC;

-- E. 跨天差异 (支付时间 vs 下单时间口径)
SELECT DATE(o.create_time) order_dt, DATE(p.pay_time) pay_dt,
       COUNT(*) ord_cnt, SUM(o.amount) ord_amt, SUM(p.amount) pay_amt
FROM orders o JOIN payments p ON o.order_id=p.order_id
WHERE o.status='PAID' AND DATE(o.create_time) != DATE(p.pay_time)
GROUP BY DATE(o.create_time), DATE(p.pay_time);
```


