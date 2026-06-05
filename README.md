# Java 基础知识全面笔记

> 本文档全面覆盖Java核心知识点，适合复习和面试准备。

---

# 目录

1. [Java基础语法](#1-java基础语法)
2. [面向对象编程](#2-面向对象编程)
3. [集合框架](#3-集合框架)
4. [异常处理](#4-异常处理)
5. [IO流](#5-io流)
6. [多线程与并发](#6-多线程与并发)
7. [泛型](#7-泛型)
8. [注解](#8-注解)
9. [反射](#9-反射)
10. [JVM](#10-jvm)
11. [Java新特性](#11-java新特性)
12. [设计模式](#12-设计模式)
13. [网络编程](#13-网络编程)

---

# 1. Java基础语法

## 1.1 数据类型

### 基本数据类型（8种）

| 数据类型 | 关键字 | 大小 | 默认值 | 取值范围 |
|---------|--------|------|--------|----------|
| 字节型 | byte | 1字节 | 0 | -128 ~ 127 |
| 短整型 | short | 2字节 | 0 | -32768 ~ 32767 |
| 整型 | int | 4字节 | 0 | -2^31 ~ 2^31-1 |
| 长整型 | long | 8字节 | 0L | -2^63 ~ 2^63-1 |
| 单精度浮点 | float | 4字节 | 0.0f | ±3.4E+38 |
| 双精度浮点 | double | 8字节 | 0.0d | ±1.7E+308 |
| 字符型 | char | 2字节 | ' ' | 0 ~ 65535 |
| 布尔型 | boolean | 1字节 | false | true / false |

```java
// 基本数据类型示例
byte b = 127;
short s = 32767;
int i = 2147483647;
long l = 9223372036854775807L;  // long需要L后缀
float f = 3.14f;                 // float需要f后缀
double d = 3.14159;
char c = 'A';
boolean flag = true;
```

### 引用数据类型

- 类（class）
- 接口（interface）
- 数组（array）
- 枚举（enum）
- 注解（annotation）

```java
String str = "Hello";           // String是类
int[] arr = {1, 2, 3};         // 数组
Object obj = new Object();     // 对象引用
```

### 数据类型转换

```
自动转换方向（小 -> 大）：
byte → short → int → long → float → double
              ↑
            char
```

```java
// 自动类型转换
byte b = 10;
int i = b;       // byte自动转换为int
long l = i;      // int自动转换为long
double d = l;    // long自动转换为double

// 强制类型转换（可能丢失数据）
double d = 9.99;
int i = (int) d;         // 截断小数部分，结果为9
int big = 130;
byte small = (byte) big;  // 溢出，结果为-126
```

## 1.2 变量和常量

```java
// 局部变量：定义在方法内部，没有默认值，必须初始化
public void method() {
    int localVar = 10;
}

// 成员变量（实例变量）：定义在类中，有默认值
public class MyClass {
    int instanceVar;  // 默认值为0
}

// 静态变量（类变量）：用static修饰
public class MyClass {
    static int staticVar = 100;
}

// 常量：使用final关键字
final int MAX_SIZE = 100;
static final double PI = 3.14159;
```

## 1.3 运算符

### 算术运算符

```java
int a = 10, b = 3;
System.out.println(a + b);   // 13  加法
System.out.println(a - b);   // 7   减法
System.out.println(a * b);   // 30  乘法
System.out.println(a / b);   // 3   整数除法
System.out.println(a % b);   // 1   取模

// 自增自减
int c = 5;
System.out.println(c++);     // 5（先使用后自增）
System.out.println(++c);     // 7（先自增后使用）
```

### 关系运算符

```java
// ==  !=  >  <  >=  <=
```

### 逻辑运算符

```java
boolean p = true, q = false;
p && q;   // 短路与
p || q;   // 短路或
!p;        // 逻辑非
p & q;    // 逻辑与（两边都会执行）
p | q;    // 逻辑或
```

### 位运算符

```java
// & 按位与  | 按位或  ^ 按位异或  ~ 按位取反
// << 左移  >> 右移  >>> 无符号右移
System.out.println(8 << 2);   // 32（相当于乘以4）
System.out.println(8 >> 1);   // 4（相当于除以2）
```

### 三元运算符

```java
int score = 85;
String result = (score >= 60) ? "及格" : "不及格";
```

## 1.4 流程控制

### 条件语句

```java
// if-else
if (score >= 90) {
    System.out.println("优秀");
} else if (score >= 80) {
    System.out.println("良好");
} else if (score >= 60) {
    System.out.println("及格");
} else {
    System.out.println("不及格");
}

// switch（支持int、char、String、enum）
switch (day) {
    case "MONDAY":
        System.out.println("周一");
        break;
    default:
        System.out.println("其他");
}
```

### 循环语句

```java
// for循环
for (int i = 0; i < 10; i++) {
    System.out.print(i + " ");
}

// 增强for循环
int[] arr = {1, 2, 3, 4, 5};
for (int num : arr) {
    System.out.print(num + " ");
}

// while循环
while (count < 5) {
    count++;
}

// do-while循环
do {
    num++;
} while (num < 5);
```

### 跳转语句

```java
// break：跳出当前循环
// continue：跳过本次循环
// return：结束方法执行
// break标签：跳出外层循环
outer:
for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        if (j == 3) break outer;
    }
}
```

## 1.5 数组

```java
// 一维数组
int[] arr1 = new int[5];              // 动态初始化
int[] arr2 = {1, 2, 3, 4, 5};        // 静态初始化
int[] arr3 = new int[]{1, 2, 3, 4};   // 另一种写法

// 二维数组
int[][] matrix = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};

// Arrays工具类
import java.util.Arrays;
Arrays.sort(arr);                    // 排序
int index = Arrays.binarySearch(arr, 5);  // 二分查找
int[] copy = Arrays.copyOf(arr, 10);      // 复制
Arrays.fill(arr, 10);                     // 填充
System.out.println(Arrays.toString(arr)); // 转字符串
```

## 1.6 方法

```java
// 方法重载：同一个类中，方法名相同，参数列表不同
public int add(int a, int b) { return a + b; }
public double add(double a, double b) { return a + b; }
public int add(int a, int b, int c) { return a + b + c; }

// 递归
public static long factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

// 可变参数
public static int sum(int... numbers) {
    int total = 0;
    for (int num : numbers) total += num;
    return total;
}

// Java只有值传递
// 基本类型：传递值的副本
// 引用类型：传递引用的副本（指向同一个对象）
```

## 1.7 字符串

```java
// String：不可变
String s1 = "Hello";              // 字符串字面量（常量池）
String s2 = new String("Hello");  // 新对象（堆）
s1.equals(s2);                    // true（比较内容）
s1 == s2;                         // false（比较引用）

// 常用方法
str.length();          // 长度
str.charAt(0);         // 获取字符
str.substring(6);      // 截取
str.indexOf("World");  // 查找
str.contains("lo");    // 包含
str.toUpperCase();     // 转大写
str.trim();            // 去空格
str.replace("World", "Java");  // 替换
str.split(",");        // 分割

// StringBuilder：可变，线程不安全，性能好
StringBuilder sb = new StringBuilder("Hello");
sb.append(" ").append("World");
sb.insert(5, ",");
sb.reverse();

// StringBuffer：可变，线程安全，性能较低
```

### String、StringBuilder、StringBuffer对比

| 特性 | String | StringBuilder | StringBuffer |
|------|--------|---------------|--------------|
| 可变性 | 不可变 | 可变 | 可变 |
| 线程安全 | 是（不可变） | 否 | 是 |
| 性能 | 拼接时最差 | 最好 | 较好 |

## 1.8 包和访问修饰符

```java
// 包声明
package com.example.myproject;

// 导入
import java.util.ArrayList;
import java.util.*;
import static java.lang.Math.PI;
```

| 修饰符 | 同类 | 同包 | 子类 | 不同包 |
|--------|------|------|------|--------|
| public | ✓ | ✓ | ✓ | ✓ |
| protected | ✓ | ✓ | ✓ | ✗ |
| 默认(无) | ✓ | ✓ | ✗ | ✗ |
| private | ✓ | ✗ | ✗ | ✗ |

---

# 2. 面向对象编程

## 2.1 类和对象

```java
public class Person {
    // 成员变量
    private String name;
    private int age;
    
    // 构造方法
    public Person() {}
    
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // getter/setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    
    // 成员方法
    public void sayHello() {
        System.out.println("Hello, I'm " + name);
    }
}
```

## 2.2 封装

```java
// 封装：将数据和操作数据的方法绑定在一起，隐藏内部实现
// 通过访问修饰符控制访问权限
// JavaBean规范：
// 1. 类是公共的
// 2. 有无参构造方法
// 3. 成员变量私有化
// 4. 提供getter/setter方法
```

## 2.3 继承

```java
// 使用extends关键字
class Animal {
    String name;
    
    public void eat() {
        System.out.println("Animal eating");
    }
}

class Dog extends Animal {
    // 继承了name属性和eat方法
    
    @Override
    public void eat() {
        System.out.println("Dog eating");
    }
    
    public void bark() {
        System.out.println("Woof!");
    }
}

// Java只支持单继承，但可以多层继承
// 所有类都直接或间接继承自Object类
```

## 2.4 多态

```java
// 多态：同一个方法调用，根据对象类型执行不同行为
// 条件：1. 继承 2. 方法重写 3. 父类引用指向子类对象

class Animal {
    public void makeSound() {
        System.out.println("...");
    }
}

class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Meow!");
    }
}

// 使用
Animal animal = new Dog();  // 向上转型
animal.makeSound();         // 输出: Woof!

// 向下转型
if (animal instanceof Dog) {
    Dog dog = (Dog) animal;  // 向下转型
    dog.bark();
}
```

## 2.5 抽象类

```java
// 使用abstract关键字
public abstract class Shape {
    // 抽象方法：没有方法体，子类必须实现
    public abstract double area();
    public abstract double perimeter();
    
    // 普通方法：可以有方法体
    public void display() {
        System.out.println("面积: " + area());
    }
}

class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
    
    @Override
    public double perimeter() {
        return 2 * Math.PI * radius;
    }
}
```

## 2.6 接口

```java
// 接口定义
public interface Flyable {
    // 常量（默认public static final）
    int MAX_HEIGHT = 10000;
    
    // 抽象方法（默认public abstract）
    void fly();
    
    // Java 8: 默认方法
    default void land() {
        System.out.println("着陆");
    }
    
    // Java 8: 静态方法
    static void info() {
        System.out.println("Flyable接口");
    }
}

// 接口实现
class Bird implements Flyable, Swimmable {
    @Override
    public void fly() {
        System.out.println("鸟儿飞翔");
    }
}

// 接口继承（支持多继承）
interface SuperFlyable extends Flyable, Swimmable {
    void superFly();
}
```

## 2.7 内部类

```java
public class OuterClass {
    private int outerVar = 10;
    
    // 成员内部类
    class InnerClass {
        public void accessOuter() {
            System.out.println(outerVar);  // 可以访问外部类
        }
    }
    
    // 静态内部类
    static class StaticInnerClass {
        // 只能访问外部类的静态成员
    }
    
    public void method() {
        // 局部内部类
        class LocalInnerClass {
            // 只在method方法内可见
        }
        
        // 匿名内部类
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println("Running");
            }
        };
    }
}
```

## 2.8 枚举

```java
// 枚举定义
public enum Color {
    RED, GREEN, BLUE;
}

// 枚举可以有属性和方法
public enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    VENUS(4.869e+24, 6.0518e6),
    EARTH(5.976e+24, 6.37814e6);
    
    private final double mass;
    private final double radius;
    
    Planet(double mass, double double radius) {
        this.mass = mass;
        this.radius = radius;
    }
    
    // getter方法
}

// 使用
Color color = Color.RED;
switch (color) {
    case RED:
        System.out.println("红色");
        break;
}
```

---

# 3. 集合框架

## 3.1 集合框架概述

```
                    Iterable
                       |
                   Collection                    Map
                   /    |    \                   / | \
                List   Set   Queue         HashMap TreeMap LinkedHashMap
```

### Collection体系

```
Collection
├── List（有序，可重复）
│   ├── ArrayList     - 数组实现，查询快
│   ├── LinkedList    - 链表实现，增删快
│   ├── Vector        - 线程安全（过时）
│   └── Stack         - 栈（过时）
│
├── Set（无序，不可重复）
│   ├── HashSet        - 哈希表实现
│   ├── LinkedHashSet  - 维护插入顺序
│   └── TreeSet        - 红黑树实现，有序
│
└── Queue（队列）
    ├── PriorityQueue  - 优先级队列
    ├── ArrayDeque     - 双端队列
    └── LinkedList     - 同时实现了List和Deque
```

### Map体系

```
Map（键值对）
├── HashMap          - 哈希表实现，最常用
├── LinkedHashMap    - 维护插入/访问顺序
├── TreeMap          - 红黑树实现，按键排序
├── Hashtable        - 线程安全（过时）
└── Properties       - 配置文件专用
```

## 3.2 List接口

### ArrayList

```java
// 底层：Object数组，默认容量10，扩容1.5倍
List<String> list = new ArrayList<>(16);
list.add("Java");
list.add(1, "Go");          // 在索引1处插入
list.get(0);                 // 获取元素
list.set(0, "Kotlin");      // 修改元素
list.remove(0);              // 删除元素
list.contains("Java");      // 判断包含
list.subList(0, 2);         // 子列表（视图）
```

### LinkedList

```java
// 底层：双向链表，实现了List和Deque
LinkedList<String> linkedList = new LinkedList<>();
linkedList.addFirst("X");    // 头部添加
linkedList.addLast("Y");     // 尾部添加
linkedList.getFirst();       // 获取头部
linkedList.pollFirst();      // 删除头部
linkedList.push("TOP");      // 作为栈使用
linkedList.pop();            // 弹出栈顶
```

### ArrayList vs LinkedList

| 对比项 | ArrayList | LinkedList |
|--------|-----------|------------|
| 底层结构 | 动态数组 | 双向链表 |
| 随机访问 | O(1) | O(n) |
| 尾部添加 | 均摊O(1) | O(1) |
| 中间插入/删除 | O(n) | O(1) |
| 内存占用 | 紧凑 | 每个元素额外存储prev/next指针 |

## 3.3 Set接口

### HashSet

```java
// 底层：HashMap，元素作为key
Set<String> set = new HashSet<>();
set.add("Java");
set.add("Python");
set.add("Java");        // 重复，不会被添加
set.contains("Java");  // true
set.remove("Go");

// 自定义对象必须重写hashCode和equals
```

### LinkedHashSet

```java
// 底层：LinkedHashMap，维护插入顺序
Set<String> linkedSet = new LinkedHashSet<>();
linkedSet.add("Banana");
linkedSet.add("Apple");
System.out.println(linkedSet);  // [Banana, Apple] 保持插入顺序
```

### TreeSet

```java
// 底层：红黑树，元素必须实现Comparable或传入Comparator
TreeSet<Integer> intSet = new TreeSet<>();
intSet.add(30);
intSet.add(10);
intSet.add(20);
System.out.println(intSet);  // [10, 20, 30] 排序

// 特有方法
intSet.first();           // 最小值
intSet.last();            // 最大值
intSet.headSet(20);       // 小于20的元素
intSet.tailSet(20);       // 大于等于20的元素
```

## 3.4 Queue接口

### PriorityQueue

```java
// 底层：小顶堆（数组实现的完全二叉树）
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);
System.out.println(minHeap.peek());  // 10（最小值）
minHeap.poll();                      // 弹出最小值

// 大顶堆
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
```

### ArrayDeque

```java
// 底层：循环数组，双端操作O(1)
ArrayDeque<String> deque = new ArrayDeque<>();

// 作为队列使用
deque.offer("A");
deque.poll();

// 作为栈使用（推荐替代Stack）
Deque<String> stack = new ArrayDeque<>();
stack.push("X");
stack.pop();
```

## 3.5 Map接口

### HashMap（最重要）

```java
// 底层：数组 + 链表 + 红黑树
// 默认初始容量16，负载因子0.75
// 链表长度>=8且数组长度>=64时转红黑树
Map<String, Integer> map = new HashMap<>(16);
map.put("Java", 1);
map.get("Java");                    // 1
map.getOrDefault("C++", 0);        // 0
map.containsKey("Go");             // true
map.remove("Go");

// Java 8+ 新增方法
map.putIfAbsent("Rust", 4);
map.compute("Java", (key, val) -> val + 1);
map.merge("Java", 1, Integer::sum);
map.forEach((k, v) -> System.out.println(k + " = " + v));

// 遍历方式
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

### LinkedHashMap

```java
// 底层：HashMap + 双向链表
// accessOrder = false（默认）：按插入顺序
// accessOrder = true：按访问顺序（LRU缓存）
Map<String, Integer> accessOrder = new LinkedHashMap<>(16, 0.75f, true);
```

### TreeMap

```java
// 底层：红黑树，按键排序
TreeMap<String, Integer> treeMap = new TreeMap<>();
treeMap.put("Banana", 2);
treeMap.put("Apple", 5);
treeMap.put("Cherry", 3);
System.out.println(treeMap);  // {Apple=5, Banana=2, Cherry=3}
```

### 四种Map对比

| 对比项 | HashMap | LinkedHashMap | TreeMap | Hashtable |
|--------|---------|---------------|---------|-----------|
| 底层结构 | 数组+链表/红黑树 | HashMap+双向链表 | 红黑树 | 数组+链表 |
| 是否有序 | 无序 | 插入/访问顺序 | key排序 | 无序 |
| null key/value | 允许 | 允许 | 不允许key为null | 都不允许 |
| 线程安全 | 否 | 否 | 否 | 是 |

## 3.6 Collections工具类

```java
import java.util.Collections;

// 排序
Collections.sort(list);
Collections.sort(list, Comparator.reverseOrder());
Collections.reverse(list);
Collections.shuffle(list);

// 查找
Collections.binarySearch(list, 3);  // 前提：已排序
Collections.frequency(list, "A");
Collections.max(list);
Collections.min(list);

// 同步包装
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());

// 不可变集合（Java 9+）
List<String> immutableList = List.of("A", "B", "C");
Set<Integer> immutableSet = Set.of(1, 2, 3);
Map<String, Integer> immutableMap = Map.of("A", 1, "B", 2);
```

## 3.7 Comparable和Comparator

```java
// Comparable：自然排序，定义在类内部
class Student implements Comparable<Student> {
    String name;
    int score;
    
    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.score, other.score);
    }
}

// Comparator：定制排序，定义在外部
// 方式1：匿名内部类
Collections.sort(students, new Comparator<Student>() {
    @Override
    public int compare(Student s1, Student s2) {
        return Integer.compare(s1.score, s2.score);
    }
});

// 方式2：Lambda
students.sort((s1, s2) -> Integer.compare(s1.score, s2.score));

// 方式3：Comparator工具方法（推荐）
students.sort(Comparator.comparingInt(s -> s.score));
students.sort(Comparator.comparingInt(Student::getScore).reversed()
                       .thenComparing(Student::getName));
```

## 3.8 迭代器

```java
// Iterator
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String element = it.next();
    if ("C".equals(element)) {
        it.remove();  // 安全删除
    }
}

// for-each（Iterator的语法糖）
for (String s : list) {
    System.out.println(s);
}

// fail-fast机制：遍历时检测到修改立即抛ConcurrentModificationException
// 正确删除方式：Iterator.remove() 或 removeIf
list.removeIf(s -> "B".equals(s));
```

## 3.9 线程安全集合

```java
// ConcurrentHashMap：推荐
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.putIfAbsent("A", 1);
map.merge("counter", 1, Integer::sum);

// CopyOnWriteArrayList：读多写少场景
CopyOnWriteArrayList<String> cowList = new CopyOnWriteArrayList<>();

// BlockingQueue：生产者-消费者模式
BlockingQueue<String> queue = new ArrayBlockingQueue<>(10);
queue.put("item1");       // 阻塞等待空间
queue.take();             // 阻塞等待元素
```

## 3.10 HashMap源码要点

```java
// 关键常量
DEFAULT_INITIAL_CAPACITY = 16;       // 默认初始容量
DEFAULT_LOAD_FACTOR = 0.75f;       // 默认负载因子
TREEIFY_THRESHOLD = 8;               // 链表转红黑树阈值
MIN_TREEIFY_CAPACITY = 64;           // 树化的最小数组长度

// hash()方法：高16位异或低16位，减少碰撞
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}

// 桶下标：(n - 1) & hash（n为2的幂，等价于hash % n但更快）

// 扩容：新容量 = 旧容量 * 2
// 元素新位置：原位置 或 原位置 + 旧容量（通过 hash & oldCap 判断）
```

---

# 4. 异常处理

## 4.1 异常体系结构

```
Throwable
├── Error（错误，程序无法处理）
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── ...
│
└── Exception（异常，程序可以处理）
    ├── RuntimeException（运行时异常，非受检异常）
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── ClassCastException
    │   ├── IllegalArgumentException
    │   ├── NumberFormatException
    │   └── ...
    │
    └── 非RuntimeException（编译时异常，受检异常）
        ├── IOException
        ├── SQLException
        ├── FileNotFoundException
        └── ...
```

## 4.2 try-catch-finally

```java
try {
    // 可能抛出异常的代码
    int result = 10 / 0;
} catch (ArithmeticException e) {
    // 处理异常
    System.out.println("算术异常: " + e.getMessage());
} catch (Exception e) {
    // 处理其他异常
    e.printStackTrace();
} finally {
    // 无论是否发生异常都会执行
    // 通常用于资源释放
    System.out.println("finally块");
}
```

## 4.3 throw和throws

```java
// throw：抛出异常
public void checkAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("年龄不能为负数");
    }
}

// throws：声明方法可能抛出的异常
public void readFile(String path) throws IOException {
    FileReader fr = new FileReader(path);
}

// 自定义异常
public class BusinessException extends Exception {
    private int code;
    
    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
    }
}
```

## 4.4 try-with-resources（Java 7+）

```java
// 自动关闭实现了AutoCloseable接口的资源
try (FileInputStream fis = new FileInputStream("file.txt");
     BufferedReader br = new BufferedReader(new InputStreamReader(fis))) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}
// 无需手动关闭fis和br
```

## 4.5 异常处理最佳实践

```java
// 1. 不要捕获Exception或Throwable，捕获具体异常
// 2. 不要用异常控制程序流程
// 3. 记录有意义的异常信息
// 4. 使用try-with-resources自动关闭资源
// 5. 早抛出，晚捕获
// 6. 不要忽略异常（至少记录日志）
```

---

# 5. IO流

## 5.1 IO流体系结构

```
IO流
├── 按方向
│   ├── 输入流（读取）
│   └── 输出流（写入）
│
├── 按数据类型
│   ├── 字节流（InputStream/OutputStream）
│   └── 字符流（Reader/Writer）
│
└── 按功能
    ├── 节点流（直接操作数据源）
    └── 处理流（包装节点流，增强功能）
```

## 5.2 字节流

```java
// InputStream / OutputStream

// FileInputStream / FileOutputStream
try (FileInputStream fis = new FileInputStream("input.txt");
     FileOutputStream fos = new FileOutputStream("output.txt")) {
    int data;
    while ((data = fis.read()) != -1) {
        fos.write(data);
    }
}

// BufferedInputStream / BufferedOutputStream（缓冲流，提高性能）
try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream("input.txt"));
     BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream("output.txt"))) {
    byte[] buffer = new byte[1024];
    int len;
    while ((len = bis.read(buffer)) != -1) {
        bos.write(buffer, 0, len);
    }
}
```

## 5.3 字符流

```java
// Reader / Writer

// FileReader / FileWriter
try (FileReader fr = new FileReader("input.txt");
     FileWriter fw = new FileWriter("output.txt")) {
    int data;
    while ((data = fr.read()) != -1) {
        fw.write(data);
    }
}

// BufferedReader / BufferedWriter（带缓冲，按行读取）
try (BufferedReader br = new BufferedReader(new FileReader("input.txt"));
     BufferedWriter bw = new BufferedWriter(new FileWriter("output.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {
        bw.write(line);
        bw.newLine();
    }
}
```

## 5.4 转换流

```java
// InputStreamReader：字节流 -> 字符流
// OutputStreamWriter：字符流 -> 字节流
try (InputStreamReader isr = new InputStreamReader(new FileInputStream("file.txt"), "UTF-8");
     OutputStreamWriter osw = new OutputStreamWriter(new FileOutputStream("file.txt"), "UTF-8")) {
    // 指定字符编码
}
```

## 5.5 对象序列化

```java
// 实现Serializable接口
class Student implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    int age;
    transient String password;  // transient修饰的字段不参与序列化
}

// 序列化
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("student.dat"))) {
    oos.writeObject(new Student("张三", 20));
}

// 反序列化
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("student.dat"))) {
    Student s = (Student) ois.readObject();
}
```

## 5.6 NIO（Java 7+）

```java
import java.nio.file.*;
import java.nio.channels.*;

// Path和Paths
Path path = Paths.get("C:", "Users", "file.txt");
Path absolute = path.toAbsolutePath();

// Files工具类
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
byte[] bytes = Files.readAllBytes(path);
Files.write(path, "Hello".getBytes());
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
Files.createDirectories(Paths.get("dir1/dir2"));
Files.exists(path);
Files.isDirectory(path);

// try-with-resources + NIO
try (DirectoryStream<Path> stream = Files.newDirectoryStream(Paths.get("."))) {
    for (Path entry : stream) {
        System.out.println(entry.getFileName());
    }
}
```

---

# 6. 多线程与并发

## 6.1 线程创建方式

### 方式1：继承Thread

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread running: " + getName());
    }
}

MyThread t = new MyThread();
t.start();  // 启动线程
```

### 方式2：实现Runnable

```java
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("Runnable running: " + Thread.currentThread().getName());
    }
}

Thread t = new Thread(new MyRunnable());
t.start();

// Lambda简化
new Thread(() -> System.out.println("Lambda running")).start();
```

### 方式3：实现Callable（有返回值）

```java
class MyCallable implements Callable<Integer> {
    @Override
    public Integer call() throws Exception {
        return 1 + 1;
    }
}

FutureTask<Integer> task = new FutureTask<>(new MyCallable());
new Thread(task).start();
Integer result = task.get();  // 阻塞等待结果
```

## 6.2 线程生命周期

```
NEW（新建）
   ↓ start()
RUNNABLE（可运行/运行中）
   ↓ 获得锁进入         ↓ wait()           ↓ sleep()/join()
   → BLOCKED（阻塞）    → WAITING（等待）    → TIMED_WAITING（超时等待）
       ↓ 获得锁            ↓ notify()           ↓ 超时/完成
   RUNNABLE ←──────── RUNNABLE ←──────────── RUNNABLE
   ↓ run()结束
TERMINATED（终止）
```

## 6.3 线程常用方法

```java
t.start();              // 启动线程
t.run();                // 线程执行的任务（不要直接调用）
t.sleep(1000);          // 线程休眠（静态方法）
t.join();               // 等待该线程结束
t.join(1000);           // 最多等待1000ms
t.yield();              // 让出CPU（静态方法）
t.interrupt();          // 中断线程
t.isInterrupted();      // 是否被中断
t.setDaemon(true);      // 设置为守护线程
t.setPriority(1-10);    // 设置优先级
t.getName();            // 获取线程名
t.setName("name");      // 设置线程名
Thread.currentThread(); // 获取当前线程
```

## 6.4 线程同步

### synchronized

```java
// 同步方法
public synchronized void method() {
    // 同步代码
}

// 同步块
public void method() {
    synchronized (this) {  // 或其他锁对象
        // 同步代码
    }
}

// 静态同步方法（锁是Class对象）
public static synchronized void staticMethod() {
    // 同步代码
}
```

### volatile

```java
// 保证可见性，不保证原子性
private volatile boolean running = true;

// 适用场景：状态标志、双重检查锁定
```

### Lock接口

```java
import java.util.concurrent.locks.*;

private final ReentrantLock lock = new ReentrantLock();

public void method() {
    lock.lock();
    try {
        // 同步代码
    } finally {
        lock.unlock();
    }
}

// 尝试获取锁
if (lock.tryLock(1, TimeUnit.SECONDS)) {
    try {
        // 同步代码
    } finally {
        lock.unlock();
    }
}

// 读写锁
ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
rwLock.readLock().lock();   // 读锁（共享）
rwLock.writeLock().lock();  // 写锁（排他）
```

### wait/notify

```java
// 必须在synchronized块内调用
synchronized (obj) {
    while (条件不满足) {
        obj.wait();      // 释放锁，等待
    }
    // 执行操作
}

synchronized (obj) {
    // 改变条件
    obj.notify();        // 唤醒一个等待线程
    // obj.notifyAll();  // 唤醒所有等待线程
}
```

## 6.5 线程池

### ThreadPoolExecutor

```java
import java.util.concurrent.*;

// 核心参数
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    5,                      // corePoolSize：核心线程数
    10,                     // maximumPoolSize：最大线程数
    60,                     // keepAliveTime：空闲线程存活时间
    TimeUnit.SECONDS,       // 时间单位
    new LinkedBlockingQueue<>(100),  // 工作队列
    new ThreadFactory() {   // 线程工厂
        @Override
        public Thread newThread(Runnable r) {
            return new Thread(r, "my-pool-" + count.incrementAndGet());
        }
    },
    new ThreadPoolExecutor.CallerRunsPolicy()  // 拒绝策略
);

// 提交任务
executor.execute(() -> System.out.println("Task executed"));
Future<String> future = executor.submit(() -> "Result");
String result = future.get();

// 关闭
executor.shutdown();  // 平滑关闭
executor.shutdownNow();  // 立即关闭
```

### Executors工厂类

```java
// 固定线程池
ExecutorService fixed = Executors.newFixedThreadPool(5);

// 缓存线程池
ExecutorService cached = Executors.newCachedThreadPool();

// 单线程池
ExecutorService single = Executors.newSingleThreadExecutor();

// 定时线程池
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(3);
scheduled.schedule(() -> System.out.println("延迟执行"), 1, TimeUnit.SECONDS);
scheduled.scheduleAtFixedRate(() -> System.out.println("定期执行"), 0, 1, TimeUnit.SECONDS);
```

### 线程池执行流程

```
1. 提交任务
2. 当前线程数 < corePoolSize → 创建核心线程执行
3. 核心线程已满 → 放入工作队列
4. 工作队列已满 → 创建非核心线程执行
5. 线程数达到maximumPoolSize → 执行拒绝策略
```

## 6.6 并发工具类

### CountDownLatch

```java
// 倒计数器，等待N个任务完成
CountDownLatch latch = new CountDownLatch(3);

for (int i = 0; i < 3; i++) {
    new Thread(() -> {
        System.out.println("Task completed");
        latch.countDown();  // 计数减1
    }).start();
}

latch.await();  // 阻塞直到计数为0
System.out.println("All tasks completed");
```

### CyclicBarrier

```java
// 循环屏障，N个线程互相等待
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("所有线程到达屏障");
});

for (int i = 0; i < 3; i++) {
    new Thread(() -> {
        System.out.println("到达屏障");
        barrier.await();  // 等待其他线程
        System.out.println("继续执行");
    }).start();
}
```

### Semaphore

```java
// 信号量，控制并发访问数量
Semaphore semaphore = new Semaphore(3);  // 最多3个并发

for (int i = 0; i < 10; i++) {
    new Thread(() -> {
        try {
            semaphore.acquire();  // 获取许可
            System.out.println("执行任务");
            Thread.sleep(1000);
        } finally {
            semaphore.release();  // 释放许可
        }
    }).start();
}
```

## 6.7 原子类

```java
import java.util.concurrent.atomic.*;

AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();   // ++i
count.getAndIncrement();   // i++
count.addAndGet(5);        // i += 5
count.compareAndSet(5, 10);  // CAS操作
count.updateAndGet(x -> x * 2);  // 函数式更新

AtomicReference<String> ref = new AtomicReference<>("initial");
ref.compareAndSet("initial", "updated");

LongAdder adder = new LongAdder();  // 高并发计数（比AtomicLong性能好）
adder.increment();
adder.sum();
```

## 6.8 Future和CompletableFuture

```java
import java.util.concurrent.*;

// Future
Future<String> future = executor.submit(() -> {
    Thread.sleep(1000);
    return "Result";
});
String result = future.get();  // 阻塞
boolean done = future.isDone();
future.cancel(true);  // 取消

// CompletableFuture（Java 8+）
CompletableFuture<String> cf = CompletableFuture.supplyAsync(() -> {
    return "Hello";
}).thenApply(s -> s + " World")  // 转换结果
 .thenAccept(System.out::println);  // 消费结果

// 组合多个异步操作
CompletableFuture<String> cf1 = CompletableFuture.supplyAsync(() -> "Hello");
CompletableFuture<String> cf2 = CompletableFuture.supplyAsync(() -> "World");
CompletableFuture<String> combined = cf1.thenCombine(cf2, (s1, s2) -> s1 + " " + s2);

// 异常处理
CompletableFuture<String> cf3 = CompletableFuture.supplyAsync(() -> {
    if (true) throw new RuntimeException("Error");
    return "OK";
}).exceptionally(e -> "Default Value");  // 异常时返回默认值
```

## 6.9 并发编程三大特性

```java
// 1. 原子性：一个操作是不可中断的
//    - 基本类型的读写是原子的（long/double除外）
//    - synchronized和Lock保证原子性
//    - AtomicInteger等原子类保证原子性

// 2. 可见性：一个线程修改了共享变量，其他线程能立即看到
//    - volatile保证可见性
//    - synchronized保证可见性
//    - final保证可见性

// 3. 有序性：程序执行的顺序按照代码的先后顺序
//    - volatile禁止指令重排
//    - synchronized保证有序性
//    - happens-before规则
```

## 6.10 死锁

```java
// 死锁条件：
// 1. 互斥条件
// 2. 请求与保持条件
// 3. 不可剥夺条件
// 4. 循环等待条件

// 避免死锁：
// 1. 按顺序获取锁
// 2. 使用tryLock设置超时
// 3. 避免嵌套锁

// 检测死锁
ThreadMXBean tmx = ManagementFactory.getThreadMXBean();
long[] ids = tmx.findDeadlockedThreads();
```

---

# 7. 泛型

## 7.1 泛型类

```java
public class Box<T> {
    private T content;
    
    public void setContent(T content) {
        this.content = content;
    }
    
    public T getContent() {
        return content;
    }
}

// 使用
Box<String> stringBox = new Box<>();
stringBox.setContent("Hello");
String s = stringBox.getContent();

// 多个泛型参数
public class Pair<K, V> {
    private K key;
    private V value;
    
    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }
}
```

## 7.2 泛型接口

```java
public interface Repository<T> {
    void save(T entity);
    T findById(int id);
    List<T> findAll();
}

// 实现方式1：指定类型
public class UserRepository implements Repository<User> {
    @Override
    public void save(User entity) { }
}

// 实现方式2：保留泛型
public class JpaRepository<T> implements Repository<T> {
    @Override
    public void save(T entity) { }
}
```

## 7.3 泛型方法

```java
public class Utils {
    // 泛型方法
    public static <T> T getFirst(List<T> list) {
        return list.isEmpty() ? null : list.get(0);
    }
    
    // 有界泛型
    public static <T extends Comparable<T>> T max(T a, T b) {
        return a.compareTo(b) >= 0 ? a : b;
    }
    
    // 多个边界
    public static <T extends Serializable & Comparable<T>> void process(T item) {
        // T必须同时实现Serializable和Comparable
    }
}

// 使用
String first = Utils.getFirst(Arrays.asList("A", "B", "C"));
Integer max = Utils.max(10, 20);
```

## 7.4 类型通配符

```java
// 无界通配符：?
public void printList(List<?> list) {
    for (Object item : list) {
        System.out.println(item);
    }
}

// 上界通配符：? extends T（只读）
public double sum(List<? extends Number> list) {
    double total = 0;
    for (Number num : list) {
        total += num.doubleValue();
    }
    return total;
}

// 下界通配符：? super T（只写）
public void addNumbers(List<? super Integer> list) {
    list.add(1);
    list.add(2);
}

// PECS原则：Producer Extends, Consumer Super
// 生产者用extends（读取），消费者用super（写入）
```

## 7.5 类型擦除

```java
// 泛型在编译后会被擦除
// List<String> 和 List<Integer> 在运行时都是List
public class TypeErasureDemo {
    public static void main(String[] args) {
        List<String> strings = new ArrayList<>();
        List<Integer> integers = new ArrayList<>();
        
        System.out.println(strings.getClass() == integers.getClass());  // true
        
        // 通过反射可以绕过泛型检查
        List list = strings;
        list.add(123);  // 编译通过，运行时可能出错
    }
}
```

---

# 8. 注解

## 8.1 内置注解

```java
@Override          // 方法重写
@Deprecated        // 已过时
@SuppressWarnings("unchecked")  // 抑制警告
@FunctionalInterface  // 函数式接口
@SafeVarargs       // 可变参数安全
```

## 8.2 元注解

```java
@Target(ElementType.METHOD)      // 注解可以用在哪里
@Retention(RetentionPolicy.RUNTIME)  // 注解保留到什么时候
@Documented                        // 包含在javadoc中
@Inherited                         // 可被子类继承

// Target取值
// TYPE, FIELD, METHOD, PARAMETER, CONSTRUCTOR, LOCAL_VARIABLE, ANNOTATION_TYPE, PACKAGE

// Retention取值
// SOURCE（只在源码中）, CLASS（编译时）, RUNTIME（运行时）
```

## 8.3 自定义注解

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
    String value() default "";
    int priority() default 0;
    String[] tags() default {};
}

// 使用
@MyAnnotation(value = "test", priority = 1, tags = {"unit", "fast"})
public void testMethod() { }
```

## 8.4 注解处理（反射）

```java
// 运行时获取注解
Method method = MyClass.class.getMethod("testMethod");
if (method.isAnnotationPresent(MyAnnotation.class)) {
    MyAnnotation annotation = method.getAnnotation(MyAnnotation.class);
    System.out.println(annotation.value());
    System.out.println(annotation.priority());
}
```

---

# 9. 反射

## 9.1 获取Class对象

```java
// 方式1：类名.class
Class<String> clazz1 = String.class;

// 方式2：对象.getClass()
String str = "Hello";
Class<?> clazz2 = str.getClass();

// 方式3：Class.forName()
Class<?> clazz3 = Class.forName("java.lang.String");
```

## 9.2 反射创建对象

```java
Class<?> clazz = Class.forName("com.example.User");
Object obj = clazz.newInstance();  // 调用无参构造

// 调用有参构造
Constructor<?> constructor = clazz.getConstructor(String.class, int.class);
Object obj2 = constructor.newInstance("张三", 20);
```

## 9.3 反射调用方法

```java
Class<?> clazz = obj.getClass();

// 获取所有方法
Method[] methods = clazz.getDeclaredMethods();

// 获取指定方法
Method method = clazz.getDeclaredMethod("setName", String.class);

// 调用方法
method.setAccessible(true);  // 设置可访问（private方法）
method.invoke(obj, "张三");

// 获取返回值
Object result = method.invoke(obj);
```

## 9.4 反射访问字段

```java
Class<?> clazz = obj.getClass();

// 获取所有字段
Field[] fields = clazz.getDeclaredFields();

// 获取指定字段
Field field = clazz.getDeclaredField("name");

// 读取字段值
field.setAccessible(true);
Object value = field.get(obj);

// 设置字段值
field.set(obj, "张三");
```

## 9.5 反射的应用场景

```java
// 1. 框架开发（Spring IOC、MyBatis）
// 2. 动态代理
// 3. 注解处理
// 4. 工具类开发
// 5. 测试框架

// 性能问题：反射比直接调用慢，应缓存反射结果
```

---

# 10. JVM

## 10.1 JVM内存结构

```
JVM内存
├── 线程私有
│   ├── 程序计数器（当前执行的字节码行号）
│   ├── 虚拟机栈（方法调用，栈帧：局部变量表、操作数栈、动态链接、返回地址）
│   └── 本地方法栈（Native方法）
│
└── 线程共享
    ├── 堆（对象实例、数组，GC主要区域）
    │   ├── 新生代（Eden、Survivor0、Survivor1）
    │   └── 老年代
    │
    └── 方法区/元空间（类信息、常量、静态变量）
        ├── JDK 7：永久代（PermGen）
        └── JDK 8+：元空间（Metaspace，使用本地内存）
```

## 10.2 垃圾回收算法

```java
// 1. 标记-清除（Mark-Sweep）
//    标记存活对象，清除未标记对象
//    缺点：内存碎片

// 2. 复制算法（Copying）
//    将存活对象复制到另一块内存
//    优点：无碎片；缺点：空间浪费
//    应用：新生代（Eden:S0:S1 = 8:1:1）

// 3. 标记-整理（Mark-Compact）
//    标记存活对象，向一端移动，清除边界外内存
//    应用：老年代

// 4. 分代收集
//    新生代：复制算法
//    老年代：标记-清除或标记-整理
```

## 10.3 垃圾回收器

```java
// 1. Serial：单线程，Client模式默认
// 2. ParNew：Serial的多线程版本
// 3. Parallel Scavenge：关注吞吐量
// 4. Serial Old：老年代单线程
// 5. Parallel Old：老年代多线程
// 6. CMS（Concurrent Mark Sweep）：低延迟
//    初始标记 -> 并发标记 -> 重新标记 -> 并发清除
// 7. G1（Garbage First）：分Region，可预测停顿
// 8. ZGC：超低延迟（<10ms）
```

## 10.4 类加载机制

```java
// 类加载过程：加载 -> 验证 -> 准备 -> 解析 -> 初始化

// 双亲委派模型
// Bootstrap ClassLoader（启动类加载器）
//    ↓
// Extension ClassLoader（扩展类加载器）
//    ↓
// Application ClassLoader（应用程序类加载器）
//    ↓
// Custom ClassLoader（自定义类加载器）

// 工作机制：先委托父加载器加载，父加载器无法加载时才自己加载
// 优点：避免类的重复加载，保护核心API不被篡改
```

## 10.5 JVM参数调优

```bash
# 堆内存
-Xms512m          # 初始堆大小
-Xmx1024m         # 最大堆大小
-Xmn256m          # 新生代大小

# 元空间
-XX:MetaspaceSize=256m
-XX:MaxMetaspaceSize=512m

# 栈
-Xss256k          # 线程栈大小

# 垃圾回收器
-XX:+UseG1GC      # 使用G1
-XX:MaxGCPauseMillis=200  # 最大GC停顿时间

# GC日志
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-Xloggc:gc.log

# 内存溢出
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=./dump.hprof
```

## 10.6 常见JVM问题

```java
// 内存溢出（OOM）
// 1. 堆溢出：对象过多或内存泄漏
// 2. 栈溢出：递归过深
// 3. 元空间溢出：动态生成大量类
// 4. 直接内存溢出：NIO使用不当

// 内存泄漏
// 1. 静态集合持有对象引用
// 2. 未关闭的资源（连接、流）
// 3. 内部类持有外部类引用
// 4. ThreadLocal使用不当

// 诊断工具
// jps：查看Java进程
// jstat：查看GC统计
// jmap：生成堆转储
// jstack：查看线程堆栈
// VisualVM：可视化监控
// MAT：内存分析工具
```

---

# 11. Java新特性

## 11.1 Lambda表达式（Java 8）

```java
// 语法：(参数) -> 表达式 或 (参数) -> { 语句 }

// 无参
Runnable r = () -> System.out.println("Hello");

// 单参
Consumer<String> c = s -> System.out.println(s);

// 多参
Comparator<Integer> comp = (a, b) -> Integer.compare(a, b);

// 方法引用（语法糖）
// 类名::静态方法
Function<String, Integer> parseInt = Integer::parseInt;

// 对象::实例方法
Consumer<String> print = System.out::println;

// 类名::实例方法
Predicate<String> isEmpty = String::isEmpty;

// 类名::new
Supplier<ArrayList<String>> listFactory = ArrayList::new;
```

## 11.2 函数式接口（Java 8）

```java
// 只有一个抽象方法的接口

// 常用函数式接口
@FunctionalInterface
interface Function<T, R> {
    R apply(T t);
}

@FunctionalInterface
interface Consumer<T> {
    void accept(T t);
}

@FunctionalInterface
interface Supplier<T> {
    T get();
}

@FunctionalInterface
interface Predicate<T> {
    boolean test(T t);
}

// BiFunction, BiConsumer, BiPredicate 等双参数版本
```

## 11.3 Stream API（Java 8）

```java
import java.util.stream.*;

List<String> list = Arrays.asList("Apple", "Banana", "Cherry", "Date");

// 创建流
Stream<String> stream = list.stream();
Stream<String> parallelStream = list.parallelStream();

// 中间操作（惰性求值）
list.stream()
    .filter(s -> s.length() > 5)       // 过滤
    .map(String::toUpperCase)          // 映射
    .sorted()                          // 排序
    .distinct()                        // 去重
    .limit(10)                         // 限制
    .skip(2)                           // 跳过
    .flatMap(s -> Arrays.stream(s.split("")))  // 扁平化
    .forEach(System.out::println);     // 终端操作

// 终端操作
list.stream().collect(Collectors.toList());     // 收集为List
list.stream().collect(Collectors.toSet());      // 收集为Set
list.stream().count();                          // 计数
list.stream().findFirst();                      // 第一个
list.stream().anyMatch(s -> s.startsWith("A")); // 任意匹配
list.stream().allMatch(s -> s.length() > 0);    // 全部匹配
list.stream().reduce("", (a, b) -> a + b);      // 归约

// 数值流
IntStream.range(1, 10).sum();         // 45
IntStream.rangeClosed(1, 10).sum();   // 55
DoubleStream.of(1.1, 2.2, 3.3).average();

// 分组和分区
Map<Integer, List<String>> grouped = list.stream()
    .collect(Collectors.groupingBy(String::length));

Map<Boolean, List<String>> partitioned = list.stream()
    .collect(Collectors.partitioningBy(s -> s.length() > 5));
```

## 11.4 Optional（Java 8）

```java
import java.util.Optional;

// 创建
Optional<String> empty = Optional.empty();
Optional<String> opt = Optional.of("Hello");
Optional<String> nullable = Optional.ofNullable(null);

// 使用
String value = opt.orElse("Default");
String value2 = opt.orElseGet(() -> "Default");
String value3 = opt.orElseThrow(() -> new RuntimeException("Empty"));

// 链式操作
Optional<String> result = opt
    .map(s -> s + " World")
    .filter(s -> s.length() > 5)
    .flatMap(s -> Optional.of(s.toUpperCase()));

// 不推荐的用法
// Optional作为方法参数
// Optional作为类字段
// 调用isPresent + get（应用orElse等替代）
```

## 11.5 新日期时间API（Java 8）

```java
import java.time.*;

// LocalDate：日期
LocalDate today = LocalDate.now();
LocalDate date = LocalDate.of(2024, 1, 15);
int year = today.getYear();
int month = today.getMonthValue();
int day = today.getDayOfMonth();

// LocalTime：时间
LocalTime now = LocalTime.now();
LocalTime time = LocalTime.of(14, 30, 0);

// LocalDateTime：日期时间
LocalDateTime dateTime = LocalDateTime.now();
LocalDateTime dt = LocalDateTime.of(date, time);

// 日期计算
LocalDate nextWeek = today.plusWeeks(1);
LocalDate lastMonth = today.minusMonths(1);
long daysBetween = ChronoUnit.DAYS.between(date, today);

// 格式化
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String formatted = dateTime.format(formatter);
LocalDateTime parsed = LocalDateTime.parse("2024-01-15 14:30:00", formatter);

// Duration：时间段
Duration duration = Duration.ofHours(2);
long seconds = duration.getSeconds();

// Period：日期段
Period period = Period.of(1, 2, 3);  // 1年2月3日

// ZonedDateTime：带时区
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("Asia/Shanghai"));
```

## 11.6 其他Java 8-17特性

```java
// Java 8
// - 接口default和static方法
// - 重复注解
// - 类型注解

// Java 9
// - 模块系统（module-info.java）
// - 集合工厂方法：List.of(), Set.of(), Map.of()
// - 接口私有方法
// - 改进的Stream API：takeWhile, dropWhile, ofNullable

// Java 10
// - 局部变量类型推断：var list = new ArrayList<String>();

// Java 11
// - String新方法：isBlank, strip, lines, repeat
// - Files新方法：readString, writeString
// - HttpClient正式版
// - Lambda中使用var

// Java 12-13
// - Switch表达式（预览）
// - String新方法：indent, transform

// Java 14
// - Switch表达式（正式）
// - Records（预览）
// - instanceof模式匹配（预览）

// Java 15
// - Text Blocks（正式）
// - Sealed Classes（预览）

// Java 16
// - Records（正式）
// - instanceof模式匹配（正式）

// Java 17
// - Sealed Classes（正式）
// - 增强的伪随机数生成器
```

---

# 12. 设计模式

## 12.1 单例模式

```java
// 1. 饿汉式（线程安全）
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private Singleton() {}
    public static Singleton getInstance() { return INSTANCE; }
}

// 2. 懒汉式（线程不安全）
public class Singleton {
    private static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}

// 3. 双重检查锁（DCL）
public class Singleton {
    private volatile static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}

// 4. 静态内部类（推荐）
public class Singleton {
    private Singleton() {}
    private static class Holder {
        private static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton getInstance() { return Holder.INSTANCE; }
}

// 5. 枚举（最安全）
public enum Singleton {
    INSTANCE;
    public void doSomething() { }
}
```

## 12.2 工厂模式

```java
// 简单工厂
public class ShapeFactory {
    public static Shape createShape(String type) {
        switch (type) {
            case "circle": return new Circle();
            case "rectangle": return new Rectangle();
            default: throw new IllegalArgumentException();
        }
    }
}

// 工厂方法
public interface ShapeFactory {
    Shape createShape();
}
public class CircleFactory implements ShapeFactory {
    @Override
    public Shape createShape() { return new Circle(); }
}

// 抽象工厂
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
public class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() { return new WindowsButton(); }
    @Override
    public Checkbox createCheckbox() { return new WindowsCheckbox(); }
}
```

## 12.3 代理模式

```java
// 静态代理
interface Subject {
    void request();
}
class RealSubject implements Subject {
    public void request() { System.out.println("Real request"); }
}
class Proxy implements Subject {
    private RealSubject real;
    public Proxy(RealSubject real) { this.real = real; }
    public void request() {
        System.out.println("Before");
        real.request();
        System.out.println("After");
    }
}

// 动态代理（JDK）
Subject proxy = (Subject) Proxy.newProxyInstance(
    Subject.class.getClassLoader(),
    new Class[]{Subject.class},
    (proxy1, method, args) -> {
        System.out.println("Before");
        Object result = method.invoke(real, args);
        System.out.println("After");
        return result;
    }
);
```

## 12.4 观察者模式

```java
interface Observer {
    void update(String message);
}
class Subject {
    private List<Observer> observers = new ArrayList<>();
    public void attach(Observer o) { observers.add(o); }
    public void detach(Observer o) { observers.remove(o); }
    public void notify(String message) {
        for (Observer o : observers) o.update(message);
    }
}
```

## 12.5 策略模式

```java
interface SortStrategy {
    void sort(int[] array);
}
class BubbleSort implements SortStrategy {
    public void sort(int[] array) { /* 冒泡排序 */ }
}
class QuickSort implements SortStrategy {
    public void sort(int[] array) { /* 快速排序 */ }
}
class Sorter {
    private SortStrategy strategy;
    public Sorter(SortStrategy strategy) { this.strategy = strategy; }
    public void sort(int[] array) { strategy.sort(array); }
}
```

## 12.6 设计模式六大原则

```
1. 单一职责原则（SRP）：一个类只负责一项职责
2. 开闭原则（OCP）：对扩展开放，对修改关闭
3. 里氏替换原则（LSP）：子类可以替换父类
4. 接口隔离原则（ISP）：使用多个专门的接口
5. 依赖倒置原则（DIP）：依赖抽象而非具体
6. 迪米特法则（LoD）：最少知识原则
```

---

# 13. 网络编程

## 13.1 网络基础

```java
// IP地址：网络中设备的唯一标识
// 端口号：应用程序的标识（0-65535）
// 协议：TCP（可靠，面向连接）、UDP（不可靠，无连接）
```

## 13.2 TCP编程

```java
// 服务端
ServerSocket serverSocket = new ServerSocket(8080);
Socket socket = serverSocket.accept();  // 阻塞等待连接

BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

String line = in.readLine();
out.println("Response");

socket.close();
serverSocket.close();

// 客户端
Socket socket = new Socket("localhost", 8080);

PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));

out.println("Request");
String response = in.readLine();

socket.close();
```

## 13.3 UDP编程

```java
// 发送端
DatagramSocket socket = new DatagramSocket();
byte[] data = "Hello".getBytes();
DatagramPacket packet = new DatagramPacket(data, data.length, InetAddress.getByName("localhost"), 8080);
socket.send(packet);
socket.close();

// 接收端
DatagramSocket socket = new ServerSocket(8080);
byte[] buffer = new byte[1024];
DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
socket.receive(packet);
String message = new String(packet.getData(), 0, packet.getLength());
socket.close();
```

## 13.4 URL和URLConnection

```java
URL url = new URL("https://www.example.com");
URLConnection connection = url.openConnection();
connection.connect();

InputStream in = connection.getInputStream();
// 读取响应...
```

## 13.5 HTTP编程（Java 11+）

```java
import java.net.http.*;

HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com/data"))
    .header("Content-Type", "application/json")
    .POST(HttpRequest.BodyPublishers.ofString("{\"key\":\"value\"}"))
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode());
System.out.println(response.body());

// 异步请求
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(System.out::println);
```

---

# 附录

## 常用转义字符

| 转义字符 | 说明 |
|----------|------|
| `\n` | 换行 |
| `\t` | 制表符 |
| `\\` | 反斜杠 |
| `\"` | 双引号 |
| `\'` | 单引号 |

## Java关键字

```
abstract    continue    for         new         switch
assert      default     goto*       package     synchronized
boolean     do          if          private     this
break       double      implements  protected   throw
byte        else        import      public      throws
case        enum        instanceof  return      transient
catch       extends     int         short       try
char        final       interface   static      void
class       finally     long        strictfp    volatile
const*      float       native      super       while
*表示保留但未使用
```

## 面试高频问题

```
Q: ==和equals的区别？
A: ==比较引用（基本类型比较值），equals比较内容（需要重写）

Q: String为什么是不可变的？
A: 1. 内部char数组是final的 2. String类是final的 3. 保证安全性、可缓存

Q: HashMap和Hashtable的区别？
A: HashMap允许null，非线程安全；Hashtable不允许null，线程安全（不推荐）

Q: ArrayList和LinkedList的区别？
A: ArrayList数组实现，查询O(1)；LinkedList链表实现，增删O(1)

Q: 接口和抽象类的区别？
A: 接口多实现，抽象类单继承；接口只能有抽象方法（Java 8前），抽象类可以有普通方法

Q: 重写和重载的区别？
A: 重写：子类覆盖父类方法，参数列表相同
   重载：同一个类中，方法名相同，参数列表不同

Q: Java中如何实现多态？
A: 继承 + 方法重写 + 父类引用指向子类对象

Q: final、finally、finalize的区别？
A: final：修饰类（不能继承）、方法（不能重写）、变量（常量）
   finally：try-catch-finally中，总是执行
   finalize：Object方法，GC前调用（已废弃）

Q: 线程池的核心参数？
A: corePoolSize, maximumPoolSize, keepAliveTime, workQueue, threadFactory, handler
```

---

> 📝 本笔记覆盖Java核心技术栈，持续更新中...
