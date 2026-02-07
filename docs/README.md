# Headline

* 一般布局都有三个接口:
  
  * @POST：saveOrUpdate，不带id为insert，带id为update。（实现就是update的时候未被主键id约束转去更新）
  
  * @DELETE：一般都是用的硬删除，路由传参id删除对应记录。
  
  * @GET：redis会记录页面存储的卡片类型，通过pageId去检索。

* 真数据一直都是同一个接口：/api/hardware/devices

* 我看了一下这些文档的示例，有些出入，不要看值，参考字段名和类型就行
