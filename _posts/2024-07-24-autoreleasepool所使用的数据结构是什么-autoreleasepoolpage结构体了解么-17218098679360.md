---
title: "Autoreleasepool所使用的数据结构是什么？AutoreleasePoolPage结构体了解么？"
date: 2024-07-24
layout: post
permalink: /17218098679360.html
categories: ["技术"]
---

- `Autoreleasepool`是由多个`AutoreleasePoolPage`以双向链表的形式连接起来的\.
- `Autoreleasepool`的基本原理：在每个自动释放池创建的时候，会在当前的`AutoreleasePoolPage`中设置一个标记位，在此期间，当有对象调用`autorelsease`时，会把对象添加 `AutoreleasePoolPage`中
- 若当前页添加满了，会初始化一个新页，然后用双向量表链接起来，并把新初始化的这一页设置为`hotPage`,当自动释放池pop时，从最下面依次往上pop，调用每个对象的`release`方法，直到遇到标志位。

**`AutoreleasePoolPage`结构如下**

```
class AutoreleasePoolPage {
    magic_t const magic;
    id *next;//下一个存放autorelease对象的地址
    pthread_t const thread; //AutoreleasePoolPage 所在的线程
    AutoreleasePoolPage * const parent;//父节点
    AutoreleasePoolPage *child;//子节点
    uint32_t const depth;//深度,也可以理解为当前page在链表中的位置
    uint32_t hiwat;
}
```
