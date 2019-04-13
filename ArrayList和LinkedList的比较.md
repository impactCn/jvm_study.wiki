### 实现
均由AbstractList抽象类实现
### 容量需求
ArrayList扩容需要进行大量的数组复制操作。LinkedList是链表结构，不需要扩容，但是需要不断生成Entry对象，需要一定系统资源。
### 尾部插入比较
ArrayList在尾部插入，需要重新排序，效率差，而LinkedList是链表结构，尾部插入不用导致性能下降。

### 参考代码 
[比较代码](https://github.com/impactCn/jvm_study/blob/master/src/main/java/com/jvm/ArrayListAndLinkList.java)
## 结论
在数据稳定的时候，不易改变，考虑使用ArrayList,如果数据频繁修改，考虑使用LinkedList
