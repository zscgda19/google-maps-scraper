# 不用被封 IP 的 Google Maps 数据抓取方案：从入门到实战全指南

我第一次尝试抓 Google Maps 数据是三年前的事了。当时想批量拉一批餐厅的评分、地址和电话，写了个简单的 requests 脚本，跑了不到两百条就开始收到 403，换了几个代理继续跑，没多久 IP 段直接被封了一整块。那次折腾了将近一周，最后能用的数据不到原计划的三分之一。

后来我换了思路，开始认真研究 Google Maps 抓取这件事到底难在哪——不是解析 HTML有多复杂，而是 Google 的反爬机制本身就是为了让你放弃。这篇文章把我踩过的坑和最终跑通的方案都写出来，适合想批量采集 Google Maps 商家信息、评论或坐标数据的人看。

---

## Google Maps 抓取难在哪里

不少人第一次上手会觉得：不就是个网页，F12 看一下结构，写个爬虫不就完了？

实际上 Google Maps 有几层防护叠在一起：

**动态渲染**：页面内容大量依赖 JavaScript 异步加载，普通 requests 拿到的 HTML 里根本没有你想要的商家数据。必须用 Selenium、Playwright 这类能执行 JS 的工具，或者直接走 API。

**指纹识别**：Google 会检测 User-Agent、TLS 指纹、浏览器特征、鼠标行为等一系列信号。Headless Chrome 的默认配置在 Google面前几乎是透明的，很容易被识别为自动化工具。

**IP 限速与封禁**：短时间内从同一 IP 发出大量请求，轻则触发验证码，重则直接封 IP。住宅代理比数据中心代理好一些，但维护成本高，而且 Google 也在持续更新识别规则。

**结构频繁变动**：Google Maps 的前端结构没有公开文档，CSS 类名和 DOM 结构会不定期变化，维护选择器是个持续性工作。

这几层加在一起，自己从零搭一套稳定的抓取系统，时间成本远比想象中高。

---

## 两条路：自建爬虫 vs 用现成的抓取 API

我自己两条路都走过，说实际感受。

**自建方案**的优点是灵活，你能完全控制抓取逻辑。但维护成本是真实的——代理池要持续补充，反指纹配置要跟着 Google 的更新调整，一旦 Google 改了页面结构，脚本就得重写。如果你的需求是一次性的小批量任务，自建还能接受；如果是长期、大批量的生产级需求，自建的隐性成本会越来越高。

**抓取 API 方案**把代理轮换、指纹伪装、验证码处理这些脏活都外包出去，你只需要传入目标 URL，拿回渲染好的 HTML 或结构化数据。我现在主力用的是 ScraperAPI，原因后面细说。

---

## 用 ScraperAPI 抓取 Google Maps：实战教程

ScraperAPI 的核心逻辑很简单：你把目标 URL 传给它的端点，它帮你处理代理、渲染、反爬，返回你需要的内容。对 Google Maps 这类 JS渲染页面，需要开启 `render=true` 参数。

### 环境准备

```bash
pip install requests beautifulsoup4 lxml
```

注册 ScraperAPI 之后会拿到一个 API Key，免费套餐包含 1000 次请求，够用来测试整个流程。

👉 [免费领取 ScraperAPI 账号，1000 次请求立即可用](https://www.scraperapi.com/?fp_ref=coupons)

### 基础请求结构

```python
import requests

API_KEY = "your_api_key_here"
TARGET_URL = "https://www.google.com/maps/search/coffee+shop+in+new+york"

params = {
    "api_key": API_KEY,
    "url": TARGET_URL,
    "render": "true",          # 开启 JS 渲染
    "country_code": "us",      # 指定出口 IP 地区
    "premium": "true"          # 使用住宅 IP 池，对 Google 更友好
}

response = requests.get("https://api.scraperapi.com/", params=params)
print(response.status_code)
print(response.text[:2000])
```

### 抓取商家列表

Google Maps 搜索结果页的商家卡片在渲染后会出现在 DOM 里。用 BeautifulSoup 解析时，重点找包含商家名称、评分、地址的节点。由于 Google 的类名会变，建议用 `aria-label` 或语义化属性做定位，比纯 CSS 类名更稳定。

```python
from bs4 import BeautifulSoup
import requests
import time

API_KEY = "your_api_key_here"

def scrape_maps_search(query, location):
    search_url = f"https://www.google.com/maps/search/{query}+in+{location}"
    
    params = {
        "api_key": API_KEY,
        "url": search_url,
        "render": "true",
        "country_code": "us",
        "premium": "true"
    }
    
    response = requests.get("https://api.scraperapi.com/", params=params)
    if response.status_code == 200:
        soup = BeautifulSoup(response.text, "lxml")
        
        # Google Maps 商家卡片通常带有 role="article" 或特定 aria-label
        businesses = []
        cards = soup.find_all("div", attrs={"aria-label": True, "role": "article"})
        
        for card in cards:
            name = card.get("aria-label", "").strip()
            # 评分
            rating_elem = card.find("span", attrs={"aria-hidden": "true"})
            rating = rating_elem.text.strip() if rating_elem else "N/A"
            
            businesses.append({
                "name": name,
                "rating": rating
            })
        
        return businesses
    else:
        print(f"请求失败，状态码：{response.status_code}")
        return []

results = scrape_maps_search("restaurant", "san+francisco")
for biz in results[:10]:
    print(biz)
```

### 抓取单个商家详情页

商家详情页包含更丰富的信息：电话、营业时间、网址、评论数量、具体地址。URL 格式通常是 `https://www.google.com/maps/place商家名称/@纬度,经度,缩放级别z/...`。

```python
def scrape_business_detail(place_url):
    params = {
        "api_key": API_KEY,
        "url": place_url,
        "render": "true",
        "country_code": "us",
        "premium": "true",
        "wait_for_selector": "button[data-item-id='phone:tel']"  # 等待电话元素加载
    }
    
    response = requests.get("https://api.scraperapi.com/", params=params)
    if response.status_code == 200:
        soup = BeautifulSoup(response.text, "lxml")
        detail = {}
        
        # 电话号码
        phone_btn = soup.find("button", attrs={"data-item-id": lambda x: x and "phone:tel" in x})
        if phone_btn:
            detail["phone"] = phone_btn.get("aria-label", "").replace("Phone: ", "")
        
        # 地址
        address_btn = soup.find("button", attrs={"data-item-id": "address"})
        if address_btn:
            detail["address"] = address_btn.get("aria-label", "").replace("Address: ", "")
        
        # 网站
        website_link = soup.find("a", attrs={"data-item-id": "authority"})
        if website_link:
            detail["website"] = website_link.get("href", "")
        
        return detail
    return {}
```

### 批量抓取与速率控制

批量任务里，请求间隔是个容易被忽视的细节。即使用了 ScraperAPI 处理代轮换，在应用层加一点随机延迟也是好习惯，能让请求模式更接近真实用户行为。

```python
import random
import time csv

def batch_scrape(queries, output_file="results.csv"):
    all_results = []
    
    for query in queries:
        print(f"正在抓取：{query}")
        results = scrape_maps_search(query["keyword"], query["location"])
        for r in results:
            r["search_query"] = query["keyword"]
            r["location"] = query["location"]
            all_results.append(r)
        # 随机延迟 2-5 秒，避免请求过于规律
        time.sleep(random.uniform(2, 5))
    
    # 写入 CSV
    if all_results:
        with open(output_file, "w", newline="", encoding="utf-8") as f:
            writer = csv.DictWriter(f, fieldnames=all_results[0].keys())
            writer.writeheader()
            writer.writerows(all_results)
        print(f"已保存 {len(all_results)} 条记录到 {output_file}")
    
    return all_results

# 示例任务列表
tasks = [
    {"keyword": "pizza", "location": "chicago"},
    {"keyword": "sushi", "location": "los+angeles"},
    {"keyword": "coffee", "location": "seattle"}
]

batch_scrape(tasks)
```

### 用 ScraperAPI 的结构化数据端点（更省事的方式）

ScraperAPI 除了通用的渲染代理，还提供了专门针对 Google 搜索结果的结构化数据端点（Google Search API），可以直接返回 JSON 格式的结果，省去自己解析 HTML 的麻烦。对于 Google Maps 相关的本地搜索结果，这个端点能直接拿到商家名称、评分、地址、营业状态等字段。

```python
def scrape_local_results(query, location):
    params = {
        "api_key": API_KEY,
        "q": f"{query} {location}",
        "gl": "us",
        "hl": "en"
    }
    
    response = requests.get(
        "https://api.scraperapi.com/structured/google/search",
        params=params
    )
    
    if response.status_code == 200:
        data = response.json()
        local_results = data.get("local_results", [])
        return local_results
    
    return []

# 直接拿到结构化 JSON，不用解析 HTML
results = scrape_local_results("dentist", "boston")
for r in results:
    print(r.get("title"), r.get("rating"), r.get("address"))
```

这个方式我自己用得更多，因为 JSON 结构稳定，不会因为 Google 改前端就挂掉。

👉 [查看 ScraperAPI 结构化数据端点的完整文档和套餐价格](https://www.scraperapi.com/?fp_ref=coupons)

---

## ScraperAPI 套餐对比

| 套餐 | 月请求量 | 并发数 | 住宅 IP | 结构化数据端点 | 价格 | 购买链接 |
| --- | ---------- | -------------- | ------ | ------- | --- | --- |
| 免费版 | 1,000 次 | 5 | ✗ | ✗ | 免费 | [免费注册，立即开始测试](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | 100,000 次 | 10 | ✓ | ✓ | $49/月 | [选择 Hobby 套餐，适合个人项目](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | 250,000 次 | 25 | ✓ | ✓ | $99/月 | [选择 Startup 套餐，适合小团队生产环境](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | 3,000,000 次 | 50 | ✓ | ✓ | $249/月 | [选择 Business 套餐，大批量任务首选](https://www.scraperapi.com/?fp_ref=coupons) |
| 企业版 | 自定义 | 自定义 | ✓ | ✓ | 联系报价 | [联系 ScraperAPI 获取企业定制方案](https://www.scraperapi.com/?fp_ref=coupons) |

所有付费套餐都提供 7 天退款保障，测了不满意可以直接申请退款，没有什么风险。

---

## 常见问题

### 抓取 Google Maps 合法吗？

这个问题没有简单的是非答案。Google 的服务条款禁止未经授权的自动化访问，但数据抓取本身在很多司法管辖区属于灰色地带，具体取决于数据用途、是否涉及个人隐私、是否对 Google 服务造成实质性影响等因素。如果你的需求是商业级别的，建议同时评估 Google Maps Platform 的官方 API（有免费额度，超出按量计费）。如果是研究、竞品分析、本地 SEO 等场景，ScraperAPI 这类工具是业内常规选择。

### 为什么我的请求一直返回验证码页面？

几个常见原因：没有开启 `render=true`、没有使用 `premium=true`（住宅 IP）、请求频率太高、没有设置合适的 `country_code`。对 Google 来说，住宅 IP + JS 渲染是基本配置，缺一个成功率都会大幅下降。

### ScraperAPI 的请求次数怎么计算？

每次成功返回 200 状态码的请求消耗 1 次额度。开启 `render=true` 的请求消耗 5 次额度（因为需要启动无头浏览器）。结构化数据端点的计费方式略有不同，具体看官方文档。

👉 [在 ScraperAPI 官网查看最新计费规则和套餐详情](https://www.scraperapi.com/?fp_ref=coupons)

### 抓取速度能有多快？

取决于套餐的并发数上限。Hobby 套餐 10 并发，Startup 25 并发，Business 50 并发。我自己跑 Startup 套餐，配合异步请求，抓一个城市的几千条餐厅数据大概需要 20-30 分钟，稳定性比自建代理池好很多。

### 解析出来的数据结构老是变，怎么办？

这是抓 Google Maps 绕不开的问题。两个应对策略：一是优先用 `aria-label`、`data-item-id` 这类语义属性而不是 CSS 类名，前者相对稳定；二是直接用 ScraperAPI 的结构化数据端点，返回 JSON，不依赖前端 DOM 结构，维护成本低很多。

### 免费版够用吗？

1000 次请求用来跑通整个流程、测试解析逻辑完全够。如果开了 `render=true`，1000 次实际上等于 200 次渲染请求，跑个几十个商家的详情页没问题。真正要上生产，Hobby 套餐的 10 万次请求对大多数中小项目来说够用一个月。

---

## 几个实用技巧

**用 `wait_for_selector` 等待关键元素**：Google Maps 的商家详情页有些内容是懒加载的，直接抓可能拿不到。ScraperAPI 支持 `wait_for_selector` 参数，指定一个 CSS 选择器，等该元素出现后再返回 HTML，能显著提高数据完整性。

**地理位置参数很重要**：抓某个城市的本地商家数据时，`country_code` 要设置成对应国家，否则 Google 可能返回其他地区的结果。

**分批次保存，别等全跑完再写文件**：批量任务跑到一半挂掉很常见，每抓完一批就写一次 CSV，比全部跑完再保存安全得多。

**结构化端点 + 通用渲染端点组合用**：先用结构化端点拿商家列表和基础信息，再对需要深度数据的商家用通用渲染端点抓详情页，这样能在请求额度和数据完整性之间取得平衡。

---

如果你的需求是一次性的小批量测试，免费版完全够用，直接注册跑起来。如果是持续性的生产任务，Startup 套餐是性价比最高的起点——25 并发加上住宅 IP，对付 Google Maps 的反爬绰有余，我自己用了半年多没出过大问题。

👉 [注册 ScraperAPI，免费领取 1000 次请求，今天就把抓取流程跑通](https://www.scraperapi.com/?fp_ref=coupons)
