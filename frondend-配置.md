frondend 负责显示用户界面.

这里的配置一般只有在第一次运行项目的时候使用, 负责生成项目的 index.html 入口文件和前端静态资源, 可以将静态资源发布至云端, 通过 cdn 加速访问.

```js
asset: {
  useCloudStorage: false,
  cloudStorageUpload: {
    aliOss: {
      // 阿里云对象存储的一些配置
    }
    // 未来会支持更多的云平台来发布静态资源
  },
  // 本地存储目录
  location: '',
  webpackPublicPath: 'https://cdn.com'
}
```

* asset object类型, 静态资源相关的配置

* asset.useCloudStorage boolean 类型, 是否使用云服务托管自己的静态资源, 如果这里是 true, 则在 asset.cloudStorageUpload 必须提供 aliOss 配置, 如果是 false, location 参数可以配置静态资源存储的位置 默认为 false

* asset.cloudStorageUpload object 类型, 云服务配置, 