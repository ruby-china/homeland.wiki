部署aliyun OSS的设置

新建一个OSS bucket.

1. 在Bucket属性->防盗链中设置白名单。
2. 启用图片处理，自定义分隔符为!(默认阿里的分隔符为@!)，建议开启原图保护，
3. 图片处理，样式管理中，新建下面5个样式：

![](https://cloud.githubusercontent.com/assets/1131536/19014861/be96bb40-882a-11e6-990b-c8aff8043508.png)

4. 完成（或继续补充。。）

相应更改代码见[PR 765](https://github.com/ruby-china/ruby-china/pull/765)