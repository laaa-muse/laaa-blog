# laaa blog

基于 Astro 官方博客模板（withastro/astro 的 examples/blog）搭建的博客，部署在 liveme：https://laaa-status.liveme.page/

## 开发

```sh
npm install
npm run dev
npm run build
```

文章放在 `src/content/blog/`（Markdown/MDX）。push 到 `main` 后 liveme 会通过 GitHub webhook 自动部署。
