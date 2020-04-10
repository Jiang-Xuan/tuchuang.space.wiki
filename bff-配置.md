bff 层负责托管项目的 index.html 文件, 浏览器的入口文件.

index.html 由 webpack 在打包的过程中动态生成.

```js
{
  listenPort: 4303
}
```

* listenPort number 类型, bff 层 HTTP 服务监听的端口号, 默认为 4303
