# 包名

```text
"github.com/elastic/go-elasticsearch/v9"
```

> 导入时因为与框架自带的go-elasticsearch包名冲突，导入包后需要手动设置v9版本的别名

![image.png](images/markdown_asset_54497e3964f34b37023f1fb4c70006c11a5191e813c28ab21dfc7730c51dc032.png)

---

## 创建客户端

go操作es官网首页

https://www.elastic.co/docs/reference/elasticsearch/clients/go

[代码复制链接](https://www.elastic.co/docs/reference/elasticsearch/clients/go)

文档源码

![image.png](images/markdown_asset_4204a45446d7ae064be94cc76f7d4901362495b8aa653d53331e5ac8472175ac.png)

实现需要更改包名为自定义包名，此处使用newEs

![image.png](images/markdown_asset_2695b37602a1d238db59de5e48157f04df9b188252b5241fdffbe0fdb12b5dfc.png)

---

## 实现添加功能https://www.elastic.co/docs/reference/elasticsearch/clients/go/using-the-api/crud-operations

[代码复制链接](https://www.elastic.co/docs/reference/elasticsearch/clients/go/using-the-api/crud-operations)

![image.png](images/markdown_asset_8ab466395c9bc3b41f87a036f805f122b606704759503f30bca6b3bff6d9b0aa.png)

![image.png](images/markdown_asset_855d7763a896838b7aecf34f8831cc3d8e95bc2dd0b3288b10905c78267accbf.png)

- index：索引名称
- id：主键id
- document：具体内容
- do：执行上下文

---

## es实现match搜索

https://www.elastic.co/docs/reference/elasticsearch/clients/go/using-the-api/searching

[代码复制链接](https://www.elastic.co/docs/reference/elasticsearch/clients/go/using-the-api/searching)

![image.png](images/markdown_asset_8f561f7245afcfc06dd6956e6e40032cd1273cf13273c95a0dfac1a0d4bce2ec.png)

![image.png](images/markdown_asset_e6ded44fecc9a8f4ed43a878776fcb774d27b765679b4b3e6fafeb82cc1a29f2.png)

因为使用这条语句在req.Title为空时，搜索出来的是空值，所以需要对原代码进行改动，改动代码如下：

![image.png](images/markdown_asset_68459ed066a32d061439713a3adef1ed0073dc580670231970cd1f88cef94b86.png)

这样在req.Title为空时，搜索的就是展示全部信息了

最后，将得到的res进行格式转换：

![image.png](images/markdown_asset_62cf25aa203f55202993b11a48c7a8bc288c3b9aa2e27d6c172c7fc9c2c36ba4.png)

---
