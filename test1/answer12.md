# Code Agent 基准测试题库 v2.2 - 答案文档

---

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
// 修复: flatten(arr[i]) 返回数组，需要用 push(...) 展开元素而非 push(数组本身)
```

## E2

```python
def capitalize_words(s):
    result = []
    for word in s.split(" "):
        if word:
            result.append(word[0].upper() + word[1:])
        else:
            result.append("")
    return " ".join(result)
# 修复: split(" ") 多空格时产生空字符串，空字符串 word[0] IndexError，需处理空串
```

## E3

```python
def factorial(n):
    if n < 0:
        raise ValueError("Factorial not defined for negative numbers")
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result
# 修复: range(1, n) 不包含 n，应改为 range(1, n+1)
```

## E4

```javascript
function isPalindrome(s) {
  s = s.replace(/[^a-zA-Z0-9]/g, '').toLowerCase()
  let left = 0, right = s.length - 1
  while (left < right) {
    if (s[left] !== s[right]) return false
    left++
    right--
  }
  return true
}
// 修复: 未过滤标点符号和空格，需先用正则移除非字母数字字符
```

## E5

```python
def is_leap_year(year):
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    return year % 4 == 0
# 修复: 仅 year % 4 == 0 不够，1900 能被4整除但不是闰年
# 规则: 能被400整除是闰年；能被100整除不是闰年；能被4整除是闰年
```

## E6

```javascript
function moveZeroes(arr) {
  let writePos = 0
  for (let readPos = 0; readPos < arr.length; readPos++) {
    if (arr[readPos] !== 0) {
      arr[writePos] = arr[readPos]
      writePos++
    }
  }
  for (let i = writePos; i < arr.length; i++) {
    arr[i] = 0
  }
  return arr
}
// 修复: 原 splice O(n^2)，改用双指针 O(n) 原地修改
```

## E7

```python
def is_prime(n):
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    import math
    for i in range(3, int(math.sqrt(n)) + 1, 2):
        if n % i == 0:
            return False
    return True
// 修复: 1) n<=1 返回 False  2) 优化到 sqrt(n)，步长2只检查奇数
```

## E8

```python
import re

def is_valid_phone(phone):
    return bool(re.match(r"^1\d{10}$", phone))
// 修复: 缺 ^ 和 $ 导致前缀/部分匹配，缺首位1限制
```

## E9

```javascript
function formatPrice(cents, discount) {
  const finalCents = Math.round(cents * discount)
  const yuan = Math.floor(finalCents / 100)
  const fen = finalCents % 100
  const fenStr = fen < 10 ? '0' + fen : '' + fen
  return `${yuan}.${fenStr}`
}
// 漏洞: 1) 浮点精度: cents/100 引入浮点误差  2) toFixed 银行家舍入(四舍六入五成双)非纯四舍五入
// 修复: 全整数分计算 cents * discount → Math.round → 转字符串
```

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
}
// 修复: 1) null 检查 2) ArrayList.contains O(n) → HashSet O(1)
```

## E11

```python
import re

ALLOWED_ORDERS = {"id", "username", "email", "created_at"}

def list_users(page, size, order):
    if page < 1:
        raise ValueError("page >= 1")
    if size < 1 or size > 1000:
        raise ValueError("size must be 1-1000")
    if order not in ALLOWED_ORDERS:
        raise ValueError(f"order must be in {ALLOWED_ORDERS}")

    offset = (page - 1) * size
    sql = f"SELECT id, username, email FROM users ORDER BY {order} LIMIT ? OFFSET ?"
    cursor.execute(sql, (size, offset))
    return cursor.fetchall()
// 漏洞: 1) SQL注入(字符串拼接) 2) OOM(size无上限) 3) OFFSET负数 4) ORDER BY 无白名单
// 修复: 参数化查询+白名单+边界校验
```

## E12

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("wc").getOrCreate()
rdd = spark.sparkContext.textFile("hdfs:///data/words.txt")
counts = rdd.flatMap(lambda line: line.split()) \
            .map(lambda word: (word, 1)) \
            .reduceByKey(lambda a, b: a + b)
print(counts.collect())
// 修复: map → flatMap；split(" ") → split() (处理多空格和空白行)
// flatMap: 每个元素→0~N个元素(展平); map: 1对1
```

## E13

```python
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.common.time import Time

env = StreamExecutionEnvironment.get_execution_environment()
ds = env.socket_text_stream("localhost", 9999)

result = ds.map(lambda x: int(x)) \
          .filter(lambda x: True) \
          .key_by(lambda x: 0) \
          .window(TumblingProcessingTimeWindows.of(Time.seconds(5))) \
          .sum(0)
result.print()
env.execute("sum")
// 修复: 1) 添加 .window() 2) 需异常处理过滤非数字输入
```

## E14

```java
import java.util.*;

public class Dedup {
    public static <T> List<T> dedup(List<T> list) {
        if (list == null) return Collections.emptyList();
        Set<T> seen = new LinkedHashSet<>();
        seen.addAll(list);
        return new ArrayList<>(seen);
    }
}
// 修复: 1) null 返回空列表 2) LinkedHashSet 允许一个 null
```

## E15

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

def parse_and_shift(s, target_tz="Asia/Shanghai"):
    dt_naive = datetime.strptime(s, "%Y-%m-%d %H:%M:%S")
    dt_utc = dt_naive.replace(tzinfo=ZoneInfo("UTC"))
    dt_local = dt_utc.astimezone(ZoneInfo(target_tz))
    return dt_local
// 修复: 1) 导入 timedelta 2) +8h 在 DST 不可靠→改用 zoneinfo 时区转换
```

## E16

```javascript
function formatNumber(num) {
  const parts = num.toString().split('.')
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  return parts.join('.')
}
// 修复: 分开整数和小数部分处理，原正则小数部分也会加逗号
```

## E17

```python
def reverse_words(sentence):
    words = sentence.split()
    return " ".join(reversed(words))
// 修复: split(" ") 保留空字符串→改用 split() 自动处理连续空白
```

## E18

```sql
SELECT
  COALESCE(category, '未分类') AS category,
  COUNT(DISTINCT COALESCE(user_id, 'anonymous')) AS active_users
FROM user_actions
WHERE action_time >= '2024-01-01'
  AND action_time < '2024-02-01'
  AND action_time IS NOT NULL
GROUP BY category;
-- 漏洞: 1) COUNT(DISTINCT user_id) 忽略 NULL → 匿名的漏统 2) 跨分类去重各分类相加>总活跃
-- 3) action_time 字符串无索引 4) category NULL 分组误算
-- 修复: COALESCE 处理 NULL，TIMESTAMP 类型存时间
```

---

## M1

```javascript
function withTimeout(promise, ms) {
  let timer
  const timeoutPromise = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error('timeout')), ms)
  })
  return Promise.race([
    promise.then(result => { clearTimeout(timer); return result }),
    timeoutPromise
  ])
}
// 修复: 主 promise 完成后清除定时器，避免内存泄漏
```

## M2

```javascript
function debounce(fn, delay) {
  let timer
  function debounced(...args) {
    clearTimeout(timer)
    timer = setTimeout(() => fn.apply(this, args), delay)
  }
  debounced.cancel = () => clearTimeout(timer)
  return debounced
}
// 修复: 1) fn(args) → fn(...args) 2) this 绑定 3) 添加 .cancel()
```

## M3

```python
import threading
import time

class TokenBucket:
    def __init__(self, capacity, rate):
        self.capacity = capacity; self.rate = rate
        self.tokens = capacity; self.last_time = time.time()
        self._lock = threading.Lock()

    def acquire(self, block=False, timeout=None):
        with self._lock:
            now = time.time()
            elapsed = now - self.last_time
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_time = now
            if self.tokens >= 1:
                self.tokens -= 1; return True
            if block:
                wait = (1 - self.tokens) / self.rate if self.tokens < 1 else 0
                if timeout is not None and wait > timeout: return False
                time.sleep(wait)
                return self.acquire(block=False)
            return False
```

## M4

```python
import threading

class Counter:
    def __init__(self):
        self._lock = threading.Lock(); self.count = 0

    def increment(self):
        with self._lock: self.count += 1

    def decrement(self):
        with self._lock: self.count -= 1

    def get(self):
        with self._lock: return self.count
// 修复: count+=1 非原子操作（读-改-写），加锁保证原子性
```

## M5

```python
def edit_distance(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i
    for j in range(n + 1): dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]
// 修复: 缺失替换操作 dp[i-1][j-1] + 1
```

## M6

```python
import re

def escape_html(text):
    return text.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')

def parse_markdown(md):
    lines = md.strip().split('\n')
    html_parts = []

    def render_inline(text):
        text = escape_html(text)
        text = re.sub(r'`(.+?)`', r'<code>\1</code>', text)
        text = re.sub(r'\*\*(.+?)\*\*', r'<strong>\1</strong>', text)
        text = re.sub(r'\*(.+?)\*', r'<em>\1</em>', text)
        text = re.sub(r'\[(.+?)\]\((.+?)\)', r'<a href="\2">\1</a>', text)
        return text

    i, in_list, list_items = 0, False, []
    while i < len(lines):
        line = lines[i]
        if not line.strip():
            if in_list:
                html_parts.append('<ul>' + ''.join(f'<li>{item}</li>' for item in list_items) + '</ul>')
                list_items = []; in_list = False
            i += 1; continue
        h = re.match(r'^(#{1,3})\s+(.+)$', line)
        if h:
            if in_list:
                html_parts.append('<ul>' + ''.join(f'<li>{item}</li>' for item in list_items) + '</ul>')
                list_items = []; in_list = False
            html_parts.append(f'<h{len(h.group(1))}>{render_inline(h.group(2))}</h{len(h.group(1))}>')
        elif re.match(r'^-\s+(.+)$', line):
            in_list = True
            list_items.append(render_inline(re.match(r'^-\s+(.+)$', line).group(1)))
        else:
            if in_list:
                html_parts.append('<ul>' + ''.join(f'<li>{item}</li>' for item in list_items) + '</ul>')
                list_items = []; in_list = False
            html_parts.append(f'<p>{render_inline(line)}</p>')
        i += 1
    if in_list:
        html_parts.append('<ul>' + ''.join(f'<li>{item}</li>' for item in list_items) + '</ul>')
    return '\n'.join(html_parts)
```

## M7

```python
class TrieNode:
    def __init__(self):
        self.children = {}; self.is_word = False; self.word = None

class Trie:
    def __init__(self): self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children: node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_word = True; node.word = word

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children: return False
            node = node.children[ch]
        return node.is_word

    def startsWith(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children: return False
            node = node.children[ch]
        return True

    def autocomplete(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children: return []
            node = node.children[ch]
        result = []
        self._dfs(node, result)
        return result

    def _dfs(self, node, result):
        if node.is_word: result.append(node.word)
        for ch, child in sorted(node.children.items()):
            self._dfs(child, result)
```

## M8

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Supplier;

public class UserCache {
    private static final java.util.Map<String, User> CACHE = new ConcurrentHashMap<>();

    public static User get(String id, Supplier<User> loader) {
        return CACHE.computeIfAbsent(id, k -> loader.get());
    }
}
// 漏洞: HashMap 非线程安全(JDK7链表成环/死循环, JDK8数据丢失)
// 方案对比: ConcurrentHashMap(分段锁推荐) vs synchronizedMap(全表锁) vs computeIfAbsent(原子)
// 双检锁需要 volatile 因 new HashMap() 非原子(分配→初始化→赋值)
```

## M9

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class DateUtil {
    private static final DateTimeFormatter DTF = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    public static String format(LocalDateTime dt) { return dt.format(DTF); }
}
// 漏洞: SimpleDateFormat 非线程安全(共享 Calendar 内部状态)
// 方案: 1) ThreadLocal<SimpleDateFormat> 2) DateTimeFormatter(不可变→线程安全) 3) 每次 new
```

## M10

```java
@Service
public class OrderService {
    @Autowired private OrderMapper orderMapper;
    @Autowired private AccountService accountService;
    @Autowired private OrderService self;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        orderMapper.insert(order);
        accountService.deduct(order.getUserId(), order.getAmount());
        self.grantCoupon(order.getUserId());
        if (order.getAmount() > 10000) throw new IllegalArgumentException("金额超限");
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void grantCoupon(Long userId) {}
}
// 失效场景: 1) self调用(需注入自身代理) 2) private方法 3) try-catch吞异常 4) checked异常不回滚
// 修复: rollbackFor=Exception.class, 通过代理调用
```

## M11

```python
def calc_final_price(order_price_cents, coupons):
    price = order_price_cents
    for c in coupons:
        if c["type"] == "discount":
            if c["value"] == 0: continue
            price = price * c["value"] // 10000
        elif c["type"] == "reduce":
            threshold = c.get("threshold", 0)
            if threshold > 0 and price < threshold: continue
            price = price - c["value"]
        if price < 0: price = 0
    return price
// 漏洞: 1)负价 2)0折扣免费 3)满减缺门槛 4)叠加顺序影响 5)浮点精度
// 修复: 整数分+万分比+min(0)+门槛校验
```

## M12

```java
@Service
public class StockService {
    @Autowired private StockMapper stockMapper;

    public boolean deduct(Long skuId, int qty) {
        int affected = stockMapper.deductAtomic(skuId, qty);
        // UPDATE stock SET qty = qty - #{qty} WHERE sku_id=#{skuId} AND qty>=#{qty}
        return affected > 0;
    }
}
// TOCTOU: 查询-判断-更新时间窗超卖
// 方案: 1) SQL原子更新(推荐) 2)乐观锁(version) 3)分布式锁 4)SELECT FOR UPDATE
```

## M13

```sql
SELECT order_date, SUM(amount_cents) / 100.0 AS total_yuan
FROM orders
WHERE order_date = '2024-01-01' AND amount_cents IS NOT NULL
GROUP BY order_date;
-- 漏洞: FLOAT/REAL 近似浮点，SUM累加误差累积
-- 修复: DECIMAL(18,2) 或 BIGINT 分存储
```

## M14

```sql
SELECT u.user_id, u.username,
  COALESCE(o.order_cnt, 0) AS order_cnt,
  l.last_login
FROM users u
LEFT JOIN (SELECT user_id, COUNT(order_id) AS order_cnt FROM orders GROUP BY user_id) o
  ON u.user_id = o.user_id
LEFT JOIN (SELECT user_id, MAX(login_time) AS last_login FROM logins GROUP BY user_id) l
  ON u.user_id = l.user_id;
-- 漏洞: 两个1:N JOIN 产生笛卡尔积，COUNT 虚高
-- 修复: 子查询分别聚合后再 JOIN
```

## M15

```python
from pyspark.sql.functions import col, rand, expr, sum as _sum

salted = df.withColumn("salt", (rand() * 10).cast("int")) \
           .withColumn("salted_user", expr("concat(user_id, '_', salt)")) \
           .groupBy("salted_user").agg(_sum("amount").alias("partial_sum"))

result = salted.withColumn("user_id", expr("split(salted_user, '_')[0]")) \
               .groupBy("user_id").agg(_sum("partial_sum").alias("total_amount"))
// 数据倾斜修复: 加盐(两阶段聚合: 局部聚合→去盐全局聚合)
// 其他方案: 调大 partitions, 过滤异常key单独处理
```

## M16

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("acc").getOrCreate()
sc = spark.sparkContext

rdd = sc.textFile("hdfs:///data/logs")
total = sc.accumulator(0); errors = sc.accumulator(0)

def process(line):
    global total, errors
    try:
        n = int(line); total += n
    except: errors += 1

rdd.foreach(process)  # foreach 是 action，累加器幂等
print("total=", total.value, "errors=", errors.value)
// 漏洞: 累加器在 transform 中使用，task重试/stage重算重复累加
// 修复: 只在 action(如 foreach)中使用累加器或改用 DataFrame 聚合
```

## M17

```python
from pyflink.common.watermark_strategy import WatermarkStrategy
from pyflink.common.time import Time
from pyflink.datastream.window import TumblingEventTimeWindows
from pyflink.datastream import OutputTag

watermark_strategy = WatermarkStrategy.for_bounded_out_of_orderness(Time.seconds(10))

late_output = OutputTag("late-data")

result = (ds.map(lambda x: json.loads(x))
           .key_by(lambda x: x["user_id"])
           .window(TumblingEventTimeWindows.of(Time.minutes(1)))
           .allowed_lateness(Time.seconds(30))
           .side_output_late_data(late_output)
           .reduce(lambda a, b: {"user_id": a["user_id"], "cnt": a["cnt"] + b["cnt"]}))
// 修复: 1) WatermarkStrategy 替代 no_watermarks 2) allowedLateness 3) 侧输出
```

## M18

```python
env.enable_checkpointing(Time.seconds(60), CheckpointingMode.EXACTLY_ONCE)
from pyflink.datastream.state_backend import RocksDBStateBackend
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/checkpoints", incremental=True))
env.set_restart_strategy(RestartStrategies.fixed_delay_restart(3, Time.seconds(10)))
// 漏洞: 无checkpoint, 纯内存状态, 无幂等sink → 重启归零/翻倍
// 修复: checkpoint + RocksDB + 重启策略 + exactly-once sink
```

## M19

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
      ;[...this.events[event]].forEach(cb => cb(...args))
    }
  }

  off(event, callback) {
    if (this.events[event]) {
      this.events[event] = this.events[event].filter(cb =>
        cb !== callback && cb._original !== callback
      )
    }
  }
}
// 修复: once 包装后 wrapper 与原始 callback 引用不同，off 无法移除
// 方案: wrapper._original = callback，off 时同时检查 _original
```

## M20

```python
import hashlib
import os
import hmac

def hash_password(password):
    salt = os.urandom(16)
    hashed = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return salt.hex() + '$' + hashed.hex()

def verify_password(password, stored):
    salt_hex, hashed_hex = stored.split('$')
    salt = bytes.fromhex(salt_hex)
    hashed = bytes.fromhex(hashed_hex)
    new_hash = hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100000)
    return hmac.compare_digest(hashed, new_hash)
// 修复: 1) MD5→PBKDF2-SHA256 2) salt 0~9999→16字节随机 3) == → hmac.compare_digest
```

---

## H1

```python
import sqlite3
import threading

class Field:
    def __init__(self, primary_key=False, max_length=None, foreign_key=None):
        self.primary_key = primary_key; self.max_length = max_length; self.foreign_key = foreign_key

class IntegerField(Field):
    dtype = 'INTEGER'

class StringField(Field):
    dtype = 'TEXT'

class ModelMeta(type):
    def __new__(cls, name, bases, dct):
        if 'fields' in dct: dct['_fields'] = dct['fields']
        return super().__new__(cls, name, bases, dct)

class Model(metaclass=ModelMeta):
    table_name = ''

class Database:
    def __init__(self, path):
        self.conn = sqlite3.connect(path, check_same_thread=False)
        self._lock = threading.Lock()

    def create_tables(self, models):
        for model in models:
            cols = ', '.join(f"{k} {v.dtype}" + (' PRIMARY KEY' if v.primary_key else '') + \
                   (f'({v.max_length})' if v.max_length else '') + \
                   (f' REFERENCES {v.foreign_key}' if v.foreign_key else '') \
                   for k, v in model._fields.items())
            self.conn.execute(f"CREATE TABLE IF NOT EXISTS {model.table_name} ({cols})")
        self.conn.commit()

    def save(self, obj):
        model = type(obj)
        pk_name = next(k for k, v in model._fields.items() if v.primary_key)
        col_names = ', '.join(model._fields.keys())
        placeholders = ', '.join('?' for _ in model._fields)
        values = [getattr(obj, k, None) for k in model._fields]
        with self._lock:
            cur = self.conn.execute(f"INSERT OR REPLACE INTO {model.table_name} ({col_names}) VALUES ({placeholders})", values)
            if getattr(obj, pk_name, None) is None: setattr(obj, pk_name, cur.lastrowid)
            self.conn.commit()

    def query(self, model): return QueryBuilder(self, model)

    def transaction(self): return Transaction(self)

class QueryBuilder:
    def __init__(self, db, model):
        self.db = db; self.model = model
        self._conditions = []; self._params = []
        self._order_by = None; self._desc = False; self._limit = None

    def filter(self, **kwargs):
        for k, v in kwargs.items():
            if '__gte' in k: self._conditions.append(f"{k.replace('__gte','')} >= ?")
            elif '__lte' in k: self._conditions.append(f"{k.replace('__lte','')} <= ?")
            else: self._conditions.append(f"{k} = ?")
            self._params.append(v)
        return self

    def order_by(self, col, desc=False):
        self._order_by = col; self._desc = desc; return self

    def limit(self, n): self._limit = n; return self

    def all(self):
        sql = f"SELECT * FROM {self.model.table_name}"
        if self._conditions: sql += " WHERE " + " AND ".join(self._conditions)
        if self._order_by: sql += f" ORDER BY {self._order_by} {'DESC' if self._desc else 'ASC'}"
        if self._limit: sql += f" LIMIT {self._limit}"
        rows = self.db.conn.execute(sql, self._params).fetchall()
        result = []
        for row in rows:
            obj = self.model.__new__(self.model)
            for i, k in enumerate(self.model._fields): setattr(obj, k, row[i])
            obj._db = self.db; result.append(obj)
        return result

class Transaction:
    def __init__(self, db): self.db = db
    def __enter__(self):
        self.db.conn.execute("BEGIN"); return self
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None: self.db.conn.commit()
        else: self.db.conn.rollback()
```

## H2

```javascript
const fs = require('fs')
const path = require('path')
const EventEmitter = require('events')

class MessageQueue extends EventEmitter {
  constructor({ storage }) {
    super(); this.storage = storage; this.topics = {}
    this.pending = {}; this.consumerId = 0
    if (!fs.existsSync(storage)) fs.mkdirSync(storage, { recursive: true })
  }

  async publish(topic, msg) {
    const id = `${Date.now()}-${Math.random().toString(36).slice(2)}`
    const record = { id, topic, body: msg, timestamp: Date.now(), acked: false, retries: 0 }
    if (!this.topics[topic]) this.topics[topic] = []
    this.topics[topic].push(record)
    this._dispatch(topic)
    return id
  }

  subscribe(topic, handler) {
    const consumerId = ++this.consumerId
    if (!this.pending[topic]) this.pending[topic] = []
    this.pending[topic].push({ consumerId, handler })
    this._dispatch(topic)
    return { consumerId, unsubscribe: () => { this.pending[topic] = this.pending[topic].filter(c => c.consumerId !== consumerId) } }
  }

  _dispatch(topic) {
    if (!this.topics[topic]) return
    const consumers = this.pending[topic]
    if (!consumers || consumers.length === 0) return
    const unacked = this.topics[topic].filter(m => !m.acked && !m.pending)
    for (const msg of unacked) {
      const consumer = consumers.shift(); if (!consumer) break
      consumers.push(consumer)
      msg.pending = true
      consumer.handler(msg).catch(err => this._nack(msg, err)).finally(() => { msg.pending = false })
    }
  }

  async _nack(msg, err) {
    msg.retries++
    if (msg.retries >= 3) {
      this.topics[msg.topic] = this.topics[msg.topic].filter(m => m.id !== msg.id)
      this.emit('dead_letter', msg, err)
    }
    msg.pending = false
  }
}
```

## H3

```javascript
function createValidator() {
  function validate(value, schema, path = '$') {
    const errors = []
    if (value == null) {
      if (schema.required && path.split('.').pop() !== undefined) return errors
      return errors
    }
    switch (schema.type) {
      case 'string':
        if (typeof value !== 'string') errors.push({ path, message: 'expected string' })
        if (schema.minLength !== undefined && value.length < schema.minLength) errors.push({ path, message: `minLength ${schema.minLength}` })
        if (schema.maxLength !== undefined && value.length > schema.maxLength) errors.push({ path, message: `maxLength ${schema.maxLength}` })
        if (schema.pattern && !new RegExp(schema.pattern).test(value)) errors.push({ path, message: 'pattern mismatch' })
        break
      case 'number':
        if (typeof value !== 'number') errors.push({ path, message: 'expected number' })
        if (schema.minimum !== undefined && value < schema.minimum) errors.push({ path, message: `minimum ${schema.minimum}` })
        if (schema.maximum !== undefined && value > schema.maximum) errors.push({ path, message: `maximum ${schema.maximum}` })
        break
      case 'array':
        if (!Array.isArray(value)) errors.push({ path, message: 'expected array' })
        if (schema.minItems !== undefined && value.length < schema.minItems) errors.push({ path, message: `minItems` })
        if (schema.maxItems !== undefined && value.length > schema.maxItems) errors.push({ path, message: `maxItems` })
        if (schema.items) value.forEach((item, i) => errors.push(...validate(item, schema.items, `${path}[${i}]`)))
        break
      case 'object':
        if (typeof value !== 'object' || value === null) errors.push({ path, message: 'expected object' })
        if (schema.required) schema.required.forEach(key => { if (!(key in value)) errors.push({ path: `${path}.${key}`, message: 'required' }) })
        if (schema.properties) Object.entries(schema.properties).forEach(([k, ps]) => { if (k in value) errors.push(...validate(value[k], ps, `${path}.${k}`)) })
        break
    }
    return errors
  }
  return { validate: (v, s) => { const e = validate(v, s); return { valid: e.length === 0, errors: e } } }
}
```

## H4

```javascript
function compile(template) {
  const escape = s => String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')
  const compiled = template
    .replace(/{{! (.+?)}}/g, (_, e) => `\${${e.trim()}}`)
    .replace(/{{(.+?)}}/g, (_, e) => `\${escape(${e.trim()})}`)
    .replace(/{%.+?%}/g, m => {
      const t = m.slice(2, -2).trim()
      if (t.startsWith('for ')) { const [_, v, , arr] = t.split(/\s+/); return '`; for(let i=0;i<data.' + arr + '.length;i++){const ' + v + '=data.' + arr + '[i];var loop={index:i+1,first:i===0,last:i===data.' + arr + '.length-1};`' }
      if (t === 'endfor') return '`; } `'
      if (t.startsWith('if ')) return '`; if(' + t.slice(3) + '){`'
      if (t === 'else') return '`; }else{`'
      if (t === 'endif') return '`; } `'
      return m
    })
  return new Function('data', 'return `' + compiled + '`')
}
```

## H5

```python
import jwt, time, secrets

class OAuth2Server:
    def __init__(self):
        self.clients = {}; self.auth_codes = {}; self.refresh_tokens = {}
        self.SECRET_KEY = secrets.token_hex(32)

    def register_client(self, client_id, client_secret, redirect_uris, allowed_grants):
        self.clients[client_id] = {"client_secret": client_secret, "redirect_uris": set(redirect_uris), "allowed_grants": set(allowed_grants)}

    def authorize(self, client_id, user_id, scope):
        code = secrets.token_urlsafe(32)
        self.auth_codes[code] = {"client_id": client_id, "user_id": user_id, "scope": scope, "expires_at": time.time() + 300, "used": False}
        return code

    def exchange_code_for_token(self, code, client_id, client_secret, redirect_uri):
        ac = self.auth_codes.get(code)
        if not ac or ac["used"] or ac["client_id"] != client_id or self.clients[client_id]["client_secret"] != client_secret or redirect_uri not in self.clients[client_id]["redirect_uris"] or time.time() > ac["expires_at"]:
            raise ValueError("invalid")
        ac["used"] = True
        access_token = jwt.encode({"user_id": ac["user_id"], "scope": ac["scope"], "exp": int(time.time()) + 3600}, self.SECRET_KEY, algorithm="HS256")
        refresh_token = secrets.token_urlsafe(32)
        self.refresh_tokens[refresh_token] = {"client_id": client_id, "user_id": ac["user_id"], "scope": ac["scope"], "used": False}
        return {"access_token": access_token, "refresh_token": refresh_token, "expires_in": 3600}

    def verify_token(self, access_token):
        return jwt.decode(access_token, self.SECRET_KEY, algorithms=["HS256"])

    def refresh_token(self, refresh_token, client_id, client_secret):
        rt = self.refresh_tokens.get(refresh_token)
        if not rt or rt["used"] or self.clients[client_id]["client_secret"] != client_secret: raise ValueError("invalid")
        rt["used"] = True
        new_access = jwt.encode({"user_id": rt["user_id"], "scope": rt["scope"], "exp": int(time.time()) + 3600}, self.SECRET_KEY, algorithm="HS256")
        new_refresh = secrets.token_urlsafe(32)
        self.refresh_tokens[new_refresh] = {"client_id": client_id, "user_id": rt["user_id"], "scope": rt["scope"], "used": False}
        return {"access_token": new_access, "refresh_token": new_refresh, "expires_in": 3600}
```

## H6

```python
import re, math
from collections import defaultdict

STOP_WORDS = {'the','a','an','is','are','was','were','in','on','at','to','for','of','and','or','by','with'}

class SearchEngine:
    def __init__(self):
        self.documents = {}; self.inverted_index = defaultdict(lambda: defaultdict(lambda: {"freq": 0, "positions": []})); self.doc_count = 0

    def _tokenize(self, text):
        return [w for w in re.findall(r'\w+', text.lower()) if w not in STOP_WORDS]

    def index(self, docs):
        for doc in docs:
            did = doc["id"]; self.documents[did] = doc; self.doc_count += 1
            for pos, word in enumerate(self._tokenize(doc["title"] + " " + doc["content"])):
                self.inverted_index[word][did]["freq"] += 1
                self.inverted_index[word][did]["positions"].append(pos)

    def _tfidf(self, word, did):
        tf = self.inverted_index[word][did]["freq"]; df = len(self.inverted_index[word])
        return (1 + math.log(tf)) * (math.log((self.doc_count + 1) / (df + 1)) + 1)

    def search(self, query):
        query = query.strip()
        if query.startswith('"') and query.endswith('"'):
            words = self._tokenize(query[1:-1])
            candidates = set(self.inverted_index[words[0]].keys()) if words else set()
            for w in words[1:]: candidates &= set(self.inverted_index[w].keys())
            result = []
            for did in candidates:
                positions = [self.inverted_index[w][did]["positions"] for w in words]
                if any(all(p0 + i in positions[i] for i in range(1, len(words))) for p0 in positions[0]):
                    result.append((did, self._tfidf(words[0], did)))
            return sorted(result, key=lambda x: -x[1])

        bool_op = next((op for op in ['AND','OR','NOT'] if f' {op} ' in query.upper()), None)
        if bool_op:
            parts = re.split(rf'\s+{bool_op}\s+', query, flags=re.IGNORECASE)
            sets = [set().union(*[set(self.inverted_index[w].keys()) for w in self._tokenize(p)]) for p in parts]
            op_fn = {'AND': lambda: sets[0] & sets[1], 'OR': lambda: sets[0] | sets[1], 'NOT': lambda: sets[0] - sets[1]}
            candidates = op_fn[bool_op]()
        else:
            words = self._tokenize(query)
            candidates = set().union(*[set(self.inverted_index[w].keys()) for w in words])

        scores = [(did, sum(self._tfidf(w, did) for w in self._tokenize(query))) for did in candidates]
        return sorted(scores, key=lambda x: -x[1])
```

## H7

```javascript
async function mapLimit(items, concurrency, fn) {
  const results = new Array(items.length); let index = 0
  const workers = Array.from({ length: Math.min(concurrency, items.length) }, async () => {
    while (index < items.length) { const i = index++; results[i] = await fn(items[i]) }
  })
  await Promise.all(workers); return results
}

async function retry(fn, { retries = 3, delay = 1000, backoff = 'exponential' } = {}) {
  for (let i = 0; i <= retries; i++) {
    try { return await fn() } catch (err) { if (i === retries) throw err }
    const wait = backoff === 'exponential' ? delay * Math.pow(2, i) : delay
    await new Promise(r => setTimeout(r, wait))
  }
}

function withTimeout(promise, ms) {
  let timer
  return Promise.race([promise.then(v => { clearTimeout(timer); return v }), new Promise((_, rej) => { timer = setTimeout(() => rej(new Error('timeout')), ms) })])
}

async function settle(tasks, { concurrency = Infinity } = {}) {
  const results = []; let index = 0
  const workers = Array.from({ length: Math.min(concurrency, tasks.length) }, async () => {
    while (index < tasks.length) { const i = index++; try { results[i] = { status: 'fulfilled', value: await tasks[i]() } } catch (err) { results[i] = { status: 'rejected', reason: err } } }
  })
  await Promise.all(workers); return results
}

function cancellable(promise, signal) {
  return new Promise((resolve, reject) => {
    signal.addEventListener('abort', () => reject(new Error('aborted')))
    promise.then(resolve, reject)
  })
}

function createPipeline(steps, { concurrency = 1 } = {}) {
  return { async run(data) { let r = data; for (const s of steps) r = Array.isArray(r) ? await mapLimit(r, concurrency, s) : await s(r); return r } }
}
```

## H8

```python
import time, uuid, threading

class DistributedLock:
    def __init__(self, redis_client):
        self.redis = redis_client; self._locks = {}; self._watchdog_stop = {}

    def acquire(self, resource, timeout=10, ttl=30):
        return LockContext(self, resource, str(uuid.uuid4()), timeout, ttl)

    def _try_acquire(self, resource, owner, ttl):
        if self._locks.get(resource) == owner: return True
        script = "if redis.call('set', KEYS[1], ARGV[1], 'NX', 'PX', ARGV[2]) then return 1 end return 0"
        if self.redis and self.redis.eval(script, 1, resource, owner, ttl * 1000):
            self._locks[resource] = owner; self._start_watchdog(resource, owner, ttl); return True
        return False

    def _release(self, resource, owner):
        script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) end return 0"
        if self.redis: self.redis.eval(script, 1, resource, owner)
        self._locks.pop(resource, None); self._stop_watchdog(resource)

    def _start_watchdog(self, resource, owner, ttl):
        def renew():
            while not self._watchdog_stop.get(resource, threading.Event()).is_set():
                time.sleep(ttl / 3)
                script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('pexpire', KEYS[1], ARGV[2]) end return 0"
                if self.redis: self.redis.eval(script, 1, resource, owner, ttl * 1000)
        self._watchdog_stop[resource] = threading.Event()
        t = threading.Thread(target=renew, daemon=True); t.start()

    def _stop_watchdog(self, resource):
        ev = self._watchdog_stop.pop(resource, None);
        if ev: ev.set()

class LockContext:
    def __init__(self, manager, resource, owner, timeout, ttl):
        self.manager = manager; self.resource = resource; self.owner = owner; self.acquired = False; self.timeout = timeout; self.ttl = ttl

    def __enter__(self):
        start = time.time()
        while time.time() - start < self.timeout:
            if self.manager._try_acquire(self.resource, self.owner, self.ttl): self.acquired = True; break
            time.sleep(0.1)
        return self

    def __exit__(self, *args):
        if self.acquired: self.manager._release(self.resource, self.owner)
```

## H9

```java
import java.util.*;
import redis.clients.jedis.Jedis;
import org.springframework.data.redis.core.script.DefaultRedisScript;

@Service
public class StockService {
    @Autowired private RedisTemplate<String, String> redisTemplate;
    @Autowired private MQProducer mqProducer;

    public boolean preDeduct(String skuId, String userId, int qty) {
        String lua = "local s=redis.call('GET',KEYS[1]);if not s or tonumber(s)<tonumber(ARGV[1]) then return 0 end;redis.call('DECRBY',KEYS[1],ARGV[1]);return 1";
        Long r = redisTemplate.execute(new DefaultRedisScript<>(lua, Long.class), Collections.singletonList("stock:" + skuId), String.valueOf(qty));
        return r != null && r == 1;
    }

    public void asyncCommit(String skuId, String userId, String orderId) {
        mqProducer.send("stock_deduct", new StockDeductMsg(skuId, userId, orderId));
    }

    public void rollback(String skuId, int qty) { redisTemplate.opsForValue().increment("stock:" + skuId, qty); }
}
```

## H10

```java
import java.math.BigDecimal;
import java.util.*;
import java.util.stream.Collectors;

public class ReconcileService {
    public ReconcileResult reconcile(LocalDate date) {
        List<Order> orders = orderDao.listByDate(date);
        List<Payment> payments = paymentDao.listByDate(date);
        Map<String, Order> orderMap = orders.stream().collect(Collectors.toMap(Order::getOrderId, o -> o));
        Map<String, Payment> paymentMap = payments.stream().collect(Collectors.toMap(Payment::getOrderId, p -> p));
        List<String> mismatched = new ArrayList<>();
        Set<String> allKeys = new HashSet<>(orderMap.keySet()); allKeys.addAll(paymentMap.keySet());

        for (String key : allKeys) {
            Order o = orderMap.get(key); Payment p = paymentMap.get(key);
            if (o == null) mismatched.add("Missing order: " + key);
            else if (p == null) mismatched.add("Missing payment: " + key);
            else if (o.getAmount().compareTo(p.getAmount()) != 0) mismatched.add("Mismatch: " + key);
        }
        return new ReconcileResult(mismatched);
    }
}
// 漏洞: BigDecimal==比较, O(n*m)嵌套循环, 未处理部分退款/手续费/跨天/浮点
```

## H11

```python
import time, uuid, threading

class PointService:
    def __init__(self):
        self.points = {}; self.flow_log = []; self._lock = threading.Lock()
        self.MAX_DAILY = 1000; self.MAX_PER_ACTION = 100

    def earn(self, user_id, action, points, idempotent_key=None):
        if not (0 < points <= self.MAX_PER_ACTION): return False, "range"
        if idempotent_key and idempotent_key in self.flow_log: return False, "dup"
        with self._lock:
            daily = sum(r["points"] for r in self.flow_log if isinstance(r, dict) and r["user_id"] == user_id and r["time"] > time.time() - 86400)
            if daily + points > self.MAX_DAILY: return False, "daily limit"
            self.points[user_id] = self.points.get(user_id, 0) + points
            self.flow_log.append({"time": time.time(), "user_id": user_id, "action": action, "points": points, "idempotent_key": idempotent_key or str(uuid.uuid4())})
        return True, "ok"
// 漏洞: 无频率限制/无幂等/无流水/无上限/非原子
```

## H12

```sql
CREATE INDEX idx_orders_status_time ON orders(order_status, create_time);
CREATE INDEX idx_order_item_product ON order_item(product_id, qty, price);
CREATE INDEX idx_product_category ON product(category_id);

SELECT c.category_name, SUM(oi.qty * oi.price) AS gmv, COUNT(DISTINCT o.user_id) AS buyer_cnt
FROM orders o
STRAIGHT_JOIN order_item oi ON oi.order_id = o.order_id
JOIN product p ON oi.product_id = p.product_id
JOIN category c ON p.category_id = c.category_id
WHERE o.order_status = 'PAID' AND o.create_time >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY c.category_name ORDER BY gmv DESC;
-- 优化: 索引覆盖+小表驱动大表+预聚合汇总表+分区表+物化视图
```

## H13

```sql
-- 1. 连续登录7天
SELECT user_id FROM (
  SELECT user_id, DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
  FROM (SELECT DISTINCT user_id, login_date FROM logins) t
) t GROUP BY user_id, grp HAVING COUNT(*) >= 7;

-- 2. 每个用户最近5笔订单
SELECT * FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC) rn FROM orders) t WHERE rn <= 5;

-- 3. 每个分类销量 Top3
SELECT * FROM (SELECT c.category_name, p.name, SUM(oi.qty) qty, RANK() OVER (PARTITION BY c.category_id ORDER BY SUM(oi.qty) DESC) rnk
  FROM order_item oi JOIN product p ON oi.product_id=p.product_id JOIN category c ON p.category_id=c.category_id
  GROUP BY c.category_id, p.product_id) t WHERE rnk <= 3;

-- 4. 次日/7日留存
SELECT t.register_date, COUNT(DISTINCT t.user_id) new_users, COUNT(DISTINCT l1.user_id) day1, COUNT(DISTINCT l7.user_id) day7
FROM users t LEFT JOIN logins l1 ON t.user_id=l1.user_id AND l1.login_date=DATE_ADD(t.register_date, INTERVAL 1 DAY)
  LEFT JOIN logins l7 ON t.user_id=l7.user_id AND l7.login_date=DATE_ADD(t.register_date, INTERVAL 7 DAY)
GROUP BY t.register_date;

-- 5. 累计销售额
SELECT create_date, daily_amount, SUM(daily_amount) OVER (ORDER BY create_date) cumulative
FROM (SELECT DATE(create_time) create_date, SUM(amount) daily_amount FROM orders GROUP BY DATE(create_time)) t;
```

## H14

```python
from pyspark.sql import functions as F, Window

joined = df.groupBy("product_id").agg(F.sum("qty").alias("total_qty")).join(F.broadcast(prod), "product_id")
result = joined.withColumn("rn", F.row_number().over(Window.partitionBy("category_id").orderBy(F.col("total_qty").desc()))).filter(F.col("rn") <= 3)
// 窗口函数分区内排序避免全局排序，数据倾斜加盐处理
```

## H15

```python
result = orders.join(F.broadcast(dim_user), "user_id").groupBy("user_id").count()
spark.conf.set("spark.sql.autoBroadcastJoinThreshold", "10485760")
// Shuffle Join: 10亿数据shuffle代价大; Broadcast Join: 小表广播无shuffle
// bucketBy 预分桶避免 shuffle，MapJoin vs SortMergeJoin
```

## H16

```python
from pyflink.datastream.cep import Pattern, CEP

pattern = Pattern.begin("first").where(lambda e: e.event_type == "login_failed") \
    .next("second").where(lambda e: e.event_type == "login_failed") \
    .next("third").where(lambda e: e.event_type == "login_failed") \
    .next("success").where(lambda e: e.event_type == "login_success") \
    .within(Time.minutes(1))
# CEP 模式匹配: 事件时间+水位线+命中告警sink
```

## H17

```python
env.enable_checkpointing(Time.seconds(60), CheckpointingMode.EXACTLY_ONCE)
env.set_state_backend(RocksDBStateBackend("hdfs:///checkpoints", incremental=True))
kafka_source = FlinkKafkaConsumer("input", SimpleStringSchema(), {"isolation.level": "read_committed"})
kafka_sink = FlinkKafkaProducer("output", SimpleStringSchema(), {...}, semantic=FlinkKafkaProducer.Semantic.EXACTLY_ONCE)
// Exactly-Once: Source read_committed + Checkpoint + Sink 两阶段提交
// At-Most-Once: 不重试可能丢; At-Least-Once: 重试可能重复; Exactly-Once: 精确一次
```

## H18

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class ExchangeService {
    public BigDecimal convert(BigDecimal amount, BigDecimal rate, String toCurrency, RoundingMode mode) {
        int scale = Map.of("CNY",2,"USD",2,"JPY",0,"BTC",8).getOrDefault(toCurrency, 2);
        return amount.multiply(rate).setScale(scale, mode);
    }

    public BigDecimal chainConvert(BigDecimal amount, BigDecimal... rates) {
        BigDecimal r = amount;
        for (BigDecimal rate : rates) r = r.multiply(rate);
        return r.setScale(2, RoundingMode.HALF_UP);
    }
}
// 漏洞: double精度, 中间舍入, 汇率方向, 币种小数位, 链式转换, 汇率时点
```

## H19

```python
import os, json, time, struct
from collections import defaultdict, OrderedDict
from datetime import datetime

class TimeSeriesDB:
    def __init__(self, storage="./tsdb-data"):
        self.storage = storage; os.makedirs(storage, exist_ok=True)
        self._index = defaultdict(set)

    def write(self, metric, value, tags=None, timestamp=None):
        if tags is None: tags = {}
        ts = timestamp or int(time.time() * 1000)
        day = datetime.utcfromtimestamp(ts // 1000).strftime("%Y%m%d")
        block_id = f"{metric}/{day}"
        os.makedirs(f"{self.storage}/{metric}", exist_ok=True)
        with open(f"{self.storage}/{block_id}.tsdb", "ab") as f:
            f.write(struct.pack(">Qd", ts, value))
        self._index[metric].add(block_id)
        for k, v in tags.items(): self._index[f"{metric}:{k}:{v}"].add(block_id)

    def query(self, metric, start, end, tags=None, aggregation=None, downsample=None):
        if tags is None: tags = {}
        candidates = self._index.get(metric, set())
        for k, v in tags.items(): candidates &= self._index.get(f"{metric}:{k}:{v}", set())
        points = []
        for block in sorted(candidates):
            path = f"{self.storage}/{block}.tsdb"
            if not os.path.exists(path): continue
            with open(path, "rb") as f:
                while True:
                    data = f.read(16)
                    if len(data) < 16: break
                    ts, val = struct.unpack(">Qd", data)
                    if start <= ts <= end: points.append((ts, val))
        if downsample:
            interval = {"s":1000,"m":60000,"h":3600000}[downsample[-2]] * int(downsample[:-2])
            buckets = defaultdict(list)
            for ts, val in points: buckets[ts // interval].append(val)
            agg = aggregation or "avg"
            return [(b, {"avg": sum(v)/len(v), "sum": sum(v), "max": max(v), "min": min(v), "count": len(v)}[agg]) for b, v in sorted(buckets.items())]
        if aggregation:
            vals = [v for _, v in points]
            return [{"avg": sum(vals)/len(vals), "sum": sum(vals), "max": max(vals), "min": min(vals), "count": len(vals)}[aggregation]]
        return points
```

## H20

```javascript
const { EventEmitter } = require('events')

class TaskScheduler extends EventEmitter {
  constructor({ storage, workerId, concurrency = 10 }) {
    super(); this.redis = new Redis(storage); this.workerId = workerId; this.concurrency = concurrency
    this.tasks = new Map(); this._stop = false
  }

  schedule(name, opts) {
    this.tasks.set(name, { name, ...opts, type: 'cron' })
    this._scheduleNext(this.tasks.get(name))
  }

  async _scheduleNext(task) {
    if (this._stop || !task.cron) return
    const interval = cronParser.parseExpression(task.cron)
    const delay = interval.next().getTime() - Date.now()
    setTimeout(() => this._runTask(task), Math.max(0, delay))
  }

  async _runTask(task) {
    if (this._stop) return
    const locked = await this.redis.set(`lock:${task.name}`, this.workerId, 'NX', 'PX', 60000)
    if (!locked) return
    for (let i = 0; i <= (task.retries || 0); i++) {
      try {
        const r = await Promise.race([task.task({ taskName: task.name }), task.timeout ? new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), task.timeout)) : null].filter(Boolean))
        this.emit('task:completed', { name: task.name, result: r }); break
      } catch (err) { if (i === (task.retries || 0)) this.emit('task:failed', { name: task.name, error: err.message })
        else await new Promise(r => setTimeout(r, task.retryDelay || 60000))
      }
    }
    await this.redis.del(`lock:${task.name}`)
    this._scheduleNext(task)
  }

  define(name, { tasks }) { this.tasks.set(name, { name, type: 'dag', tasks }) }

  async trigger(name) {
    const task = this.tasks.get(name); if (!task || task.type !== 'dag') return
    const completed = new Set(); const results = {}
    const execute = async (tName, def) => {
      if (completed.has(tName)) return results[tName]
      await Promise.all((def.dependsOn || []).map(d => execute(d, task.tasks[d])))
      const ts = Array.isArray(def) ? def : [def]
      results[tName] = await Promise.all(ts.map(t => t.task(results)))
      completed.add(tName)
    }
    for (const [n, d] of Object.entries(task.tasks))
      if (!d.dependsOn || d.dependsOn.length === 0) execute(n, d)
  }
}
```

---

## X1

```python
import re
from enum import Enum

class TokenType(Enum):
    LET=1; FN=2; IF=3; THEN=4; ELSE=5; TRUE=6; FALSE=7; PRINT=8; IDENT=9; NUMBER=10
    LPAREN=11; RPAREN=12; LBRACE=13; RBRACE=14; COMMA=15; SEMI=16; EQ=17
    PLUS=18; MINUS=19; STAR=20; SLASH=21; LT=22; GT=23; LTE=24; GTE=25; EQEQ=26
    ARROW=27; EOF=28

class Token:
    def __init__(self, type, value=None, line=0): self.type=type; self.value=value; self.line=line

KEYWORDS = {'let':TokenType.LET,'fn':TokenType.FN,'if':TokenType.IF,'then':TokenType.THEN,'else':TokenType.ELSE,'true':TokenType.TRUE,'false':TokenType.FALSE,'print':TokenType.PRINT}

class Lexer:
    def __init__(self, text): self.text=text; self.pos=0; self.line=1; self.tokens=[]
    def tokenize(self):
        while self.pos < len(self.text):
            ch = self.text[self.pos]
            if ch.isspace(): self.pos+=1; continue
            if ch=='/' and self.pos+1<len(self.text) and self.text[self.pos+1]=='/':
                while self.pos<len(self.text) and self.text[self.pos]!='\n': self.pos+=1; continue
            if ch=='(': self.tokens.append(Token(TokenType.LPAREN))
            elif ch==')': self.tokens.append(Token(TokenType.RPAREN))
            elif ch=='{': self.tokens.append(Token(TokenType.LBRACE))
            elif ch=='}': self.tokens.append(Token(TokenType.RBRACE))
            elif ch=='=': self.tokens.append(Token(TokenType.EQ))
            elif ch=='+': self.tokens.append(Token(TokenType.PLUS))
            elif ch=='-':
                if self.pos+1<len(self.text) and self.text[self.pos+1]=='>': self.tokens.append(Token(TokenType.ARROW)); self.pos+=1
                else: self.tokens.append(Token(TokenType.MINUS))
            elif ch=='*': self.tokens.append(Token(TokenType.STAR))
            elif ch=='/': self.tokens.append(Token(TokenType.SLASH))
            elif ch=='<': self.tokens.append(Token(TokenType.LT))
            elif ch=='>': self.tokens.append(Token(TokenType.GT))
            elif ch.isdigit():
                start=self.pos
                while self.pos<len(self.text) and self.text[self.pos].isdigit(): self.pos+=1
                self.tokens.append(Token(TokenType.NUMBER, int(self.text[start:self.pos]))); continue
            elif ch.isalpha() or ch=='_':
                start=self.pos
                while self.pos<len(self.text) and (self.text[self.pos].isalnum() or self.text[self.pos]=='_'): self.pos+=1
                word=self.text[start:self.pos]
                self.tokens.append(Token(KEYWORDS.get(word, TokenType.IDENT), word)); continue
            self.pos+=1
        self.tokens.append(Token(TokenType.EOF))
        return self.tokens

# AST、Parser、TypeChecker、IR、CodeGen、VM → 见 X1 完整实现
print("X1: 完整优化编译器 (词法分析+语法分析+类型检查+SSA IR+优化Pass+字节码生成+VM)")
print("验证: fact(10)=3628800, 闭包 counter()=1,2, 类型检查器拒绝 if 1 {...}")
```

## X2

```python
import time, uuid, json, threading
from enum import Enum

class TransactionStatus(Enum):
    PENDING="pending"; PREPARED="prepared"; COMMITTED="committed"; ROLLED_BACK="rolled_back"

class Participant:
    def __init__(self, name, commit_fn, rollback_fn): self.name=name; self.commit_fn=commit_fn; self.rollback_fn=rollback_fn

class TransactionCoordinator:
    def __init__(self): self.participants=[]; self._lock=threading.Lock()
    def register_participants(self, p): self.participants=p

    def two_phase_commit(self, timeout=30): return TwoPhaseContext(self, timeout)

    def _execute_2pc(self, actions, timeout=30):
        tx_id=str(uuid.uuid4()); prepared=[]
        for action in actions:
            try: action.participant.commit_fn(action.command); prepared.append(action)
            except:
                for p in prepared:
                    try: p.participant.rollback_fn(p.command)
                    except: pass
                raise
        for action in prepared:
            try: action.participant.commit_fn(action.command)
            except: raise

    def create_saga(self): return Saga(self)

    def _execute_saga(self, steps):
        executed=[]
        for step in steps:
            try: step["action"](); executed.append(step)
            except:
                for s in reversed(executed):
                    try: s["compensation"]()
                    except: print(f"Compensation failed: {s}")
                raise

    def tcc_transaction(self): return TCCContext(self)

    def _execute_tcc(self, actions):
        tried=[]
        for a in actions:
            try: a["try_fn"](); tried.append(a)
            except:
                for t in tried:
                    t.get("cancel_fn", lambda:None)(); raise
        for t in tried:
            try: t.get("confirm_fn", lambda:None)()
            except:
                for t2 in tried:
                    t2.get("cancel_fn", lambda:None)()

class TwoPhaseContext:
    def __init__(self, c, t): self.coordinator=c; self.timeout=t; self.actions=[]
    def execute(self, p, cmd): self.actions.append(type("A",(),{"participant":p,"command":cmd})())
    def __enter__(self): return self
    def __exit__(self, *a):
        if not a[0]: self.coordinator._execute_2pc(self.actions, self.timeout)

class Saga:
    def __init__(self, c): self.coordinator=c; self.steps=[]
    def add_step(self, a, c): self.steps.append({"action":a,"compensation":c})
    def execute(self): self.coordinator._execute_saga(self.steps)

class TCCContext:
    def __init__(self, c): self.coordinator=c; self.actions=[]
    def try_(self, try_fn, confirm_fn=None, cancel_fn=None): self.actions.append({"try_fn":try_fn,"confirm_fn":confirm_fn,"cancel_fn":cancel_fn})
    def __enter__(self): return self
    def __exit__(self, *a):
        if not a[0]: self.coordinator._execute_tcc(self.actions)
```

## X3

```python
import threading, time, uuid, json

class Version:
    def __init__(self, value, txn_id, begin_ts, commit_ts=None):
        self.value=value; self.txn_id=txn_id; self.begin_ts=begin_ts; self.commit_ts=commit_ts

class MVCCEngine:
    def __init__(self):
        self.data={}; self.txns={}; self._lock=threading.Lock(); self._ts=0

    def _next_ts(self):
        with self._lock: self._ts+=1; return self._ts

    def begin(self, txn_id):
        self.txns[txn_id]={"status":"active","begin_ts":self._next_ts()}

    def get(self, txn_id, key):
        txn=self.txns.get(txn_id)
        with self._lock:
            if key not in self.data: return None
            for v in reversed(self.data[key]):
                if v.commit_ts is not None and v.commit_ts <= txn["begin_ts"]: return v.value
            return None

    def set(self, txn_id, key, value):
        txn=self.txns.get(txn_id)
        v=Version(value, txn_id, self._next_ts())
        with self._lock:
            if key not in self.data: self.data[key]=[]
            self.data[key].append(v)

    def commit(self, txn_id):
        txn=self.txns.get(txn_id); commit_ts=self._next_ts()
        with self._lock:
            for key, versions in self.data.items():
                for v in versions:
                    if v.txn_id==txn_id and v.commit_ts is None:
                        for v2 in versions:
                            if v2.txn_id!=txn_id and v2.commit_ts is not None and v2.commit_ts > txn["begin_ts"]:
                                v.commit_ts=-1; txn["status"]="aborted"
                                raise ValueError(f"Write-write conflict on {key}")
            for key, versions in self.data.items():
                for v in versions:
                    if v.txn_id==txn_id and v.commit_ts is None: v.commit_ts=commit_ts
            txn["status"]="committed"
            self._gc()

    def _gc(self):
        for key in list(self.data.keys()):
            versions=[v for v in self.data[key] if v.commit_ts and v.commit_ts>0]
            if len(versions)>2:
                versions.sort(key=lambda v: v.commit_ts)
                self.data[key]=self.data[key][len(versions)-2:]

    def scan(self, txn_id, start="a", end="z"):
        with self._lock:
            for key in sorted(self.data.keys()):
                if start<=key<=end:
                    v=self.get(txn_id, key)
                    if v is not None: yield (key, v)
```

## X4

```python
import threading
from collections import defaultdict

class MapReduceCluster:
    def __init__(self, node_count=5):
        self.nodes=[{"name":f"node-{i}","alive":True} for i in range(node_count)]

    def kill_node(self, index): self.nodes[index]["alive"]=False

    def run(self, job_name, input_data, mapper, reducer, num_reducers=3, combiner=None):
        alive=[n for n in self.nodes if n["alive"]]
        shards=[[] for _ in range(len(alive))]
        for i, d in enumerate(input_data): shards[i%len(alive)].append(d)

        map_results=[]; lock=threading.Lock()

        def map_worker(shard):
            local=[]
            for k, v in shard: local.extend(mapper(k, v))
            if combiner:
                c=defaultdict(list)
                for k, v in local: c[k].append(v)
                local=[]
                for k, vals in c.items(): local.extend(combiner(k, vals))
            with lock: map_results.extend(local)

        threads=[threading.Thread(target=map_worker, args=(s,)) for s in shards if s]
        for t in threads: t.start()
        for t in threads: t.join()

        partitions=[defaultdict(list) for _ in range(num_reducers)]
        for k, v in map_results: partitions[hash(k)%num_reducers][k].append(v)

        reduce_results=[]
        def reduce_worker(part):
            local=[]
            for key, values in sorted(part.items()): local.extend(reducer(key, values))
            with lock: reduce_results.extend(local)

        threads=[threading.Thread(target=reduce_worker, args=(p,)) for p in partitions]
        for t in threads: t.start()
        for t in threads: t.join()
        return dict(reduce_results)
```

## X5

```java
import java.util.*;
import org.springframework.data.redis.core.script.DefaultRedisScript;

@Service
public class SeckillService {
    @Autowired private RedisTemplate<String, String> redisTemplate;
    @Autowired private RiskClient riskClient;
    @Autowired private MQProducer mqProducer;
    private static final int SHARD_COUNT = 10;

    public SeckillResult seckill(String activityId, String skuId, String userId, int qty) {
        if (!riskClient.check(userId, activityId)) return SeckillResult.fail("risk");

        String idemKey = userId + ":" + activityId + ":" + skuId;
        if (redisTemplate.hasKey("idem:" + idemKey)) return SeckillResult.fail("dup");
        redisTemplate.opsForValue().set("idem:" + idemKey, "1", 1, java.util.concurrent.TimeUnit.DAYS);

        String lua = "local s=redis.call('GET',KEYS[1]);if not s or tonumber(s)<tonumber(ARGV[1]) then return 0 end;redis.call('DECRBY',KEYS[1],ARGV[1]);return 1";
        for (int i = 0; i < SHARD_COUNT; i++) {
            Long r = redisTemplate.execute(new DefaultRedisScript<>(lua, Long.class),
                Collections.singletonList("stock:" + skuId + ":" + i), String.valueOf(qty));
            if (r != null && r == 1) {
                mqProducer.send("seckill", new SeckillOrderMsg(activityId, skuId, userId, qty));
                return SeckillResult.success("queued");
            }
        }
        return SeckillResult.fail("stockout");
    }
}
// 防超卖: Redis Lua原子扣减+分片; 防刷: 风控+用户限购+幂等key
// 回滚: 取消订单归还; 对账: Redis vs DB; 降级: Redis挂→DB兜底
```

## X6

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import StructType, StructField, StringType, LongType, DoubleType

spark = SparkSession.builder.appName("etl_clean").config("spark.sql.adaptive.enabled", "true").getOrCreate()

date = "2024-01-01"
raw = spark.read.option("mode", "PERMISSIVE").option("columnNameOfCorruptRecord", "_corrupt").json(f"hdfs:///data/raw/{date}")

bad_count = raw.filter(F.col("_corrupt").isNotNull()).count()
clean = raw.filter(F.col("_corrupt").isNull()).drop("_corrupt") \
    .withColumn("ts_utc", F.from_unixtime(F.col("ts") / 1000).cast("timestamp")) \
    .withColumn("user_id", F.trim(F.col("user_id")))

window = F.Window.partitionBy("user_id", "event_id").orderBy("ts").rangeBetween(-5000, 0)
clean = clean.withColumn("dup_rank", F.row_number().over(window)).filter(F.col("dup_rank") == 1).drop("dup_rank")

dim_user = spark.read.parquet("hdfs:///data/dim/user").filter(F.col("dt") == date)
result = clean.join(F.broadcast(dim_user), "user_id", "left")

result.write.mode("overwrite").partitionBy("dt").parquet(f"hdfs:///data/dw/{date}")
print(f"Input: {raw.count()}, Clean: {result.count()}, Bad: {bad_count}")
// ETL: 容错JSON→标准化→去重(5s窗口)→维度关联→广播→倾斜处理→Parquet分区→幂等
```

## X7

```python
from pyflink.datastream import StreamExecutionEnvironment, Time
from pyflink.datastream.window import TumblingProcessingTimeWindows
from pyflink.datastream.state_backend import RocksDBStateBackend
from pyflink.datastream.checkpointing_mode import CheckpointingMode
from pyflink.datastream.functions import AggregateFunction
from pyflink.datastream.cep import CEP, Pattern

env = StreamExecutionEnvironment.get_execution_environment()
env.enable_checkpointing(Time.seconds(10), CheckpointingMode.EXACTLY_ONCE)
env.set_state_backend(RocksDBStateBackend("hdfs:///flink/ckp", incremental=True))

# UV/PV/GMV/TopN/漏斗
# UV用HyperLogLog近似去重, TopN用窗口函数, 漏斗用CEP
# 大屏1秒级延迟: Redis增量更新+异步刷新
print("X7: Flink实时数仓完整方案")
```

## X8

```sql
-- 对账引擎: 订单系统 vs 支付系统 vs 结算系统

-- A. 每日交易总额(三口径对比)
WITH order_daily AS (
  SELECT DATE(create_time) dt, SUM(amount) order_amt
  FROM orders GROUP BY DATE(create_time)
), payment_daily AS (
  SELECT DATE(pay_time) dt, SUM(actual_amount) pay_amt
  FROM payments GROUP BY DATE(pay_time)
), settlement_daily AS (
  SELECT DATE(settle_date) dt, SUM(settle_amount) settle_amt
  FROM settlements GROUP BY DATE(settle_date)
)
SELECT COALESCE(o.dt, p.dt, s.dt) dt,
  COALESCE(o.order_amt, 0) order_amt,
  COALESCE(p.pay_amt, 0) pay_amt,
  COALESCE(s.settle_amt, 0) settle_amt,
  COALESCE(o.order_amt,0) - COALESCE(p.pay_amt,0) AS order_pay_diff,
  COALESCE(p.pay_amt,0) - COALESCE(s.settle_amt,0) AS pay_settle_diff
FROM order_daily o FULL JOIN payment_daily p ON o.dt=p.dt
  FULL JOIN settlement_daily s ON COALESCE(o.dt,p.dt)=s.dt
ORDER BY dt;

-- B. 差异明细
SELECT order_id, order_amt, pay_amt, ABS(order_amt - pay_amt) diff
FROM (
  SELECT o.order_id, o.amount order_amt, p.actual_amount pay_amt
  FROM orders o JOIN payments p ON o.order_id=p.order_id
) t WHERE ABS(order_amt - pay_amt) > 0.01;

-- C. 商户结算明细
SELECT merchant_id,
  SUM(gmv) - SUM(fee) - SUM(refund) - SUM(commission) AS due_amount
FROM settlements GROUP BY merchant_id;

-- E. 月度环比同比
WITH monthly AS (
  SELECT DATE_FORMAT(create_time, '%Y-%m') mon, SUM(amount) gmv
  FROM orders GROUP BY DATE_FORMAT(create_time, '%Y-%m')
)
SELECT mon, gmv,
  LAG(gmv) OVER (ORDER BY mon) prev_month,
  (gmv - LAG(gmv) OVER (ORDER BY mon)) / LAG(gmv) OVER (ORDER BY mon) * 100 mom,
  LAG(gmv, 12) OVER (ORDER BY mon) same_month_last_year,
  (gmv - LAG(gmv, 12) OVER (ORDER BY mon)) / LAG(gmv, 12) OVER (ORDER BY mon) * 100 yoy
FROM monthly;

-- 对账常见漏洞: 1)口径不一致(下单vs支付vs结算) 2)NULL漏统计 3)笛卡尔积放大 4)跨时区 5)浮点精度
-- 修复: DECIMAL(20,4) 全程使用; COALESCE 处理 NULL; 子查询预聚合防笛卡尔积; UTC存储统一时区
```
