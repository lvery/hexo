# Lvery Hexo Blog

这是基于 Hexo 7 的个人博客，使用 Markdown 编写文章。

## 本地运行

```bash
npm install
npx hexo server
```

## 新建文章

```bash
npx hexo new "文章标题"
```

文章保存在 `source/_posts/`。编辑 Markdown 后执行：

```bash
npm run build
```

生成的网站文件位于 `public/`。将源码推送到 GitHub 的生产分支后，
Vercel 可以根据仓库内容自动构建和发布。
