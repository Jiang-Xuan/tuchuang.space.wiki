backend 配置数据库, HTTP 后端服务, 图片存储源等配置.

```js
{
  imageStorage: {
    aliOss: {
      // 阿里 OSS 的配置
    }
  },
  listenPort: 4300,
  deleteKeyCryptoKey: 'foo',
  seconds: [1, 10],
  hours: [24, 5000],
  dbPath: 'mongodb://localhost:27017/test'
}
```

* imageStorage object 类型, 配置图片存储服务
* imageStorage.aliOss object 类型, 配置 aliOss 参考 https://help.aliyun.com/document_detail/64097.html?spm=a2c4g.11174283.6.1264.35ba7da2Pj0e3R **目前仅支持 aliOss 作为后端图片存储服务**
* listenPort number 类型 HTTP 服务监听的端口, 默认 4300
* deleteCryptoKey string 类型, 生成删除图片 key 的秘钥
* seconds [number, number] 类型, 按秒限制请求的频率, 比如 1s 允许上传 10 张图片
* hours [number, number] 类型, 按小时限制请求的频率, 比如 24小时 允许上传 5000 张图片
* dbPath string 类型, 数据库的地址. **目前仅支持 MongoDB**
