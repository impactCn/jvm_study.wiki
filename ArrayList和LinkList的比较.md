### 实现
均由AbstractList抽象类实现
### 容量需求
ArrayList扩容需要进行大量的数组复制操作。LinkList是链表结构，不需要扩容，但是需要不断生成Entry对象，需要一定系统资源。
### 尾部插入比较
ArrayList在尾部插入，需要重新排序，效率差，而LinkList是链表结构，尾部插入不用导致性能下降。
