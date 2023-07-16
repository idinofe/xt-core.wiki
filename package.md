当在 package.json 文件中使用 exports 字段时，它用于指定模块的导出方式。exports 字段是一个对象，可以包含多个属性来定义不同的导出方式。

以下是一些关于 package.json exports 的重要事项：

1. 默认导出：可以使用 "exports" 字段指定默认导出的模块路径。例如：
```json
{
  "name": "my-module",
  "exports": "./src/index.js"
}
```
上述代码表示将 "./src/index.js" 文件作为默认导出。

2. 命名导出：可以使用 "exports" 字段指定命名导出的模块路径。例如：
```json
{
  "name": "my-module",
  "exports": {
    "foo": "./src/foo.js",
    "bar": "./src/bar.js"
  }
}
```
上述代码表示将 "./src/foo.js" 导出为名为 "foo" 的模块，将 "./src/bar.js" 导出为名为 "bar" 的模块。

3. 条件导出：可以使用 "exports" 字段指定根据条件导出的模块路径。例如：
```json
{
  "name": "my-module",
  "exports": {
    ".": {
      "import": "./src/index.js",
      "require": "./lib/index.js"
    }
  }
}
```
上述代码表示在使用 ES 模块导入时，将 "./src/index.js" 导出；而在使用 CommonJS 导入时，将 "./lib/index.js" 导出。

4. 导出子路径：可以在 "exports" 字段中使用子路径来指定导出的文件或目录。例如：
```json
{
  "name": "my-module",
  "exports": {
    "./utils": "./src/utils"
  }
}
```
上述代码表示将 "./src/utils" 目录导出为名为 "./utils" 的模块。

关于 package.json exports 的更多信息，你可以参考以下链接：

- [Node.js 官方文档 - package exports](https://nodejs.org/api/packages.html#packages_exports)
- [ECMAScript 官方文档 - Package exports](https://tc39.es/ecma262/#sec-packageexports)
- [npm 官方文档 - package.json exports](https://docs.npmjs.com/cli/v7/configuring-npm/package-json#exports)