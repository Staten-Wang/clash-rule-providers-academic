# clash-rule-providers-academic

用于在 Clash / Mihomo 等分流工具中对学术网站与服务进行分类的规则集集合，按实际使用场景划分为 **3 类**：一直直连（`AcademicCN`）、按校内外切换（`AcademicDatabase`）和一直代理（`AcademicProxy`）。

## 规则集说明

- **AcademicCN**（[AcademicCN.yaml](./AcademicCN/AcademicCN.yaml)）— **推荐固定 `DIRECT`**
  收录国内学术站点、国内镜像及国内数据库（如知网、万方、维普、arXivDaily、HF Mirror、CCF、NSFC 等）。在校内网/校园 VPN 下直连即可正常通过机构 IP 认证，离校时也避免被误送到海外代理。

- **AcademicDatabase**（[AcademicDatabase.yaml](./AcademicDatabase/AcademicDatabase.yaml)）— **按校内外切换**
  收录需要机构 IP 订阅认证的海外付费学术数据库及其配套 PDF/CDN 域名（如 IEEE、ACM、Elsevier/ScienceDirect、Springer/Nature、Web of Science、Wiley 等）。
  - 在校园网或校内 VPN 环境下，设置为 `DIRECT` 以保证机构 IP 认证与 PDF 下载正常生效。
  - 离校未使用校内 VPN 时，可按需切换为 `Proxy` 以提升访问速度。

- **AcademicProxy**（[AcademicProxy.yaml](./AcademicProxy/AcademicProxy.yaml)）— **推荐固定 `Proxy`**
  收录无需机构 IP 认证的海外开源学术站点、顶会论文集、预印本与科研工具（如 arXiv、CVF、NeurIPS、ICLR、ICML、PMLR、ACL Anthology、ECCV、AAAI、OpenReview、Hugging Face、Overleaf、Zotero、Semantic Scholar、DBLP、ORCID、DOI 等），统一走代理保证高速稳定访问。

## 使用建议

- `AcademicCN` 固定走 `DIRECT`，`AcademicProxy` 固定走 `Proxy`，日常仅需按是否在校园网环境切换 `AcademicDatabase` 的策略。
- 对需要机构 IP 认证的 `AcademicDatabase`，主站与配套 PDF/CDN 域名（如 `sciencedirectassets.com`、`els-cdn.com`）已放在同一规则集中，避免出口不一致导致认证失效或下载 403。
- 若遇到某个站点访问异常，可在本地自定义规则中临时覆盖。

## 示例（Clash / Mihomo 配置片段）

下面是一个示例，演示如何引入并在 `rules` 中引用这 3 个规则集（请根据实际策略名修改）：

```yaml
rule-providers:
  AcademicCN:
    type: http
    behavior: classical
    url: https://cdn.jsdelivr.net/gh/Staten-Wang/clash-rule-providers-academic@main/AcademicCN/AcademicCN.yaml
    path: ./ruleset/AcademicCN.yaml
    interval: 86400

  AcademicDatabase:
    type: http
    behavior: classical
    url: https://cdn.jsdelivr.net/gh/Staten-Wang/clash-rule-providers-academic@main/AcademicDatabase/AcademicDatabase.yaml
    path: ./ruleset/AcademicDatabase.yaml
    interval: 86400

  AcademicProxy:
    type: http
    behavior: classical
    url: https://cdn.jsdelivr.net/gh/Staten-Wang/clash-rule-providers-academic@main/AcademicProxy/AcademicProxy.yaml
    path: ./ruleset/AcademicProxy.yaml
    interval: 86400

rules:
  # AcademicCN：国内学术站与国内数据库，始终直连
  - RULE-SET,AcademicCN,DIRECT

  # AcademicDatabase：海外订阅数据库，校内网/VPN 用 DIRECT，离校可切 Proxy
  - RULE-SET,AcademicDatabase,DIRECT

  # AcademicProxy：海外开源学术站与科研工具，始终走代理
  - RULE-SET,AcademicProxy,Proxy

  # 其他默认规则
  - GEOIP,cn,DIRECT
  - MATCH,Proxy
```
