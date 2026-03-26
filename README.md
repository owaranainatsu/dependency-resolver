# npm Dependency TGZ Downloader

一个纯静态单页工具：输入 npm package 名称，选择精确版本，递归解析 `dependencies`，列出 root package 和所有可解析依赖的 `.tgz` 下载链接，并支持 checkbox、全选、批量下载。

## 文件

- `index.html`

## 本地打开

直接用浏览器打开 `index.html` 即可，也可以放到任意静态文件服务下访问。

## GitHub Pages 部署

1. 新建一个 public GitHub repository。
2. 把这个目录里的文件推上去。
3. 在 GitHub 仓库的 `Settings -> Pages` 里选择从默认分支部署。
4. 保存后，页面地址通常会是 `https://<owner>.github.io/<repo>/`。

## 行为边界

- 只递归 `dependencies`。
- 依赖版本按当前 npm registry 元数据重新解析，不是历史锁定树。
- 支持常见 semver 范围、精确版本、dist-tag。
- `git:`、`file:`、`link:`、`workspace:`、`npm:` alias、直接 tarball URL、GitHub shorthand 等 spec 会标记为 unsupported。
- 批量下载依赖浏览器的多文件下载能力；首次可能需要手动允许当前站点下载多个文件。

## 公司网络注意事项

这个页面本身可托管在 `github.io`，但功能运行时仍然需要浏览器直接访问 `https://registry.npmjs.org/` 和返回的 tarball 链接。如果公司网络放行 `github.io` 但拦截 npm registry，页面会直接显示请求失败。
