# 我的代码温柔如风

The Site is generated using [vuepress](https://vuepress.vuejs.org/) and [vuepress-theme-plume](https://github.com/pengzhanbo/vuepress-theme-plume)

## Requirements

- **Node.js >= 22.22.0**（`vuepress-theme-plume` 从 `1.0.0-rc.220` 起提高了 Node 版本要求，低于该版本无法构建）
- **pnpm**（建议使用 `packageManager` 字段里声明的版本）

## Install

```sh
pnpm i
```

## Usage

```sh
# start dev server
pnpm docs:dev
# build for production
pnpm docs:build
# preview production build in local
pnpm docs:preview
# update vuepress and theme
pnpm vp-update
```

> `pnpm vp-update` 会把 `vuepress` / `vuepress-theme-plume` 升到各自 dist-tag 的最新版本。
> 升级后如果构建报「相对路径图片无法解析」，需要在 `docs/.vuepress/config.ts` 的
> `markdown.assets.aliasSupport` 上配置 `'@-prefix'`（详见该文件内的注释）。
>
> 依赖的**安全版本由 `pnpm-workspace.yaml` 的 `overrides` 锁定**，升级后请一并复核
> 这些 override 是否仍然匹配新的依赖树。

## Deploy to GitHub Pages

The plume theme has been created with GitHub Actions: `.github/workflows/deploy.yml`. You also need to make the following settings in the GitHub repository:

- [ ] `settings > Actions > General`, Scroll to the bottom of the page, under `Workflow permissions`, check `Read and write permissions`, and click the save button.

- [ ] `settings > Pages`, In `Build and deployment`, select `Deploy from a branch` for `Source`, choose `gh-pages` for `Branch`, and click the save button.
  (The `gh-pages` branch may not exist upon first creation. You can complete the above setup first, push the code to the main branch, wait for `github actions` to finish, and then proceed with the setup.)

- [ ] Modify the `base` option in `docs/.vuepress/config.ts`:
  - If you are planning to deploy to `https://<USERNAME>.github.io/`, you can skip this step as `base` defaults to `"/"`.
  - If you are planning to deploy to `https://<USERNAME>.github.io/<REPO>/`, meaning your repository URL is `https://github.com/<USERNAME>/<REPO>`, set `base` to `"/<REPO>/"`.

To customize a domain name, please refer to [Github Pages](https://docs.github.com/zh/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)

## Documents

- [vuepress](https://vuepress.vuejs.org/)
- [vuepress-theme-plume](https://theme-plume.vuejs.press/)
