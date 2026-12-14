# Angus Desk V1.0 — 商家官网原型

版本：2026-12-14。目标：从零准备一个可公开访问的网站，检查 Business Hub 网站验证流程。当前不是正式营业的电商网站。

## 1. 本地预览
双击 `public/index.html`。所有页面与图片均为本地文件，不依赖第三方图片、JS 或 API。

## 2. GitHub + Render 部署（静态站点）
1. 解压 ZIP。新建 GitHub 仓库 `angus-desk`（名称可自行调整）。
2. 在仓库根目录上传 `public` 文件夹及其全部内容、`README.md`。保持文件夹结构不变。
3. 打开 Render Dashboard，选择 New → Static Site，连接 GitHub 仓库。
4. Name 填 `angus-desk`（如被占用换名），Branch 选择实际分支（通常 main），Root Directory 留空，Build Command 填 `echo "Static site ready"`，Publish Directory 填 `public`。
5. 部署后复制 Render 实际生成的 HTTPS 地址，在浏览器打开检查首页和商品页。不要填写尚未生成的示例 URL。
6. 回到 Business Hub 的网站输入框，填写该真实地址。若要求域名/HTML 文件/标签验证，按页面提供的真实信息操作；验证文件可放进 public 指定路径。若要求 DNS TXT，免费二级域名通常不能自行管理 DNS，应先确认是否需要自有域名。

参考：https://render.com/docs/static-sites
商家验证：https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt

## 3. 当前限制
- 商品未采购，图为原创 SVG 概念示意，不能当商品实拍图；$19.99 只是拟定美元价格。
- 没有真实库存、配送地区、付款、订单、售后渠道或已验证公司信息；页面如实写明筹备中。
- 不能保证免费 Render 地址可通过 Business Hub 审核，也未完成商家或地区资格核验。不得填写虚假身份或地址。
- 未创建可提交的正式商品 Feed，也未设置虚假的 Offer/库存结构化数据。等真实商品和销售渠道具备、资格获批，再按当时官方规范生成。
- robots.txt 允许 OAI-SearchBot 抓取，但不保证收录或推荐；禁止 GPTBot 用于训练的抓取（与搜索不同）。
- 当前页面已含基本语义 HTML、标题、描述、可读商品内容。保留 V1.0 为初始对照，不代表完全未做 SEO。发布后记录版本、URL、时间、原始测试结果；后续一次改变一个因素。部署前可检查公开性及商家条款。

## 4. 上线销售前需补齐
合法经营与地区资格、品牌权利核验、真实供应商/样品/商品照片、最终规格和售价、库存、配送及退货条款、客服邮箱、支付与订单系统、正式隐私与法律信息、合规商品 Feed。不要在此之前发布销售承诺或提交虚假商品数据。
