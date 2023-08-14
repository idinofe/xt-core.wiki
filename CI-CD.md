1. 发布 npm 包报错

```text
npm ERR! command sh -c husky install npm ERR! sh: 1: husky: not found
```

参考：https://typicode.github.io/husky/guide.html#disable-husky-in-ci-docker-prod

结果：**不生效**
<img width="661" alt="image" src="https://github.com/idinotes/xt-core/assets/21156871/628c9abd-0f29-4570-b91e-7b766b27458e">

参考：https://github.com/typicode/husky/issues/914


改为

```bash
npm ci
```
生效，如果还是不生效可直接使用

```bash
npm install
```