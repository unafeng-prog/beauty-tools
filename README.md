# Beauty Tools Sourcing Hub（美妆工具选品库）

这是一个可直接部署到 GitHub Pages 的静态网站。无需服务器或数据库。

## 文件
- `index.html`：网站全部代码
- `README.md`：部署和使用说明

## GitHub Pages 部署
1. 登录 https://github.com/
2. 点击右上角 `+` → `New repository`
3. Repository name 填：`beauty-tools-sourcing`
4. 选择 `Public`，点击 `Create repository`
5. 在仓库页面点击 `Add file` → `Upload files`
6. 上传 `index.html` 和 `README.md`，点击 `Commit changes`
7. 进入仓库 `Settings` → 左侧 `Pages`
8. 在 `Build and deployment` 下，Source 选择 `Deploy from a branch`
9. Branch 选择 `main`，文件夹选择 `/ (root)`，点击 `Save`
10. 等待部署完成，页面会显示网址：
   `https://你的GitHub用户名.github.io/beauty-tools-sourcing/`

## Excel 数据导入
1. 打开网站，点击“下载Excel模板”
2. 按模板字段整理产品数据，每行一个产品
3. 必须保留第一行字段名称；至少填写“产品名称”
4. 建议填写：
   - 产品名称
   - 一级分类
   - 二级分类
   - 品牌
   - 关键词
   - 产品图片（可访问的图片 URL）
   - 采购价格
   - 1688货源链接
   - Shopee参考链接
   - 产品卖点
5. 点击“导入Excel”，选择 `.xlsx` 或 `.xls` 文件
6. 页面会用导入的数据替换当前演示数据；导出 CSV 可导出当前筛选结果

## 注意事项
- Excel 数据是在当前浏览器本地读取，不会自动保存到 GitHub；刷新页面后会恢复示例数据。每次打开网站需要重新导入 Excel。
- 若希望所有访问者默认看到最新产品数据，需要后续把 Excel 转换为 JSON 并更新网站，或增加数据存储服务。
- 图片链接必须是浏览器可直接访问的图片地址，建议使用公开可访问的 HTTPS 图片 URL。
- 本站使用 SheetJS CDN 读取 Excel，因此首次使用 Excel 导入/下载模板需要联网。
- GitHub Pages 是静态托管，不包含登录、权限控制和多人协同编辑功能。不要将敏感的内部数据或未授权信息放在公开仓库。
- 示例产品及图片仅用于演示，价格、货源链接均需自行核实。
