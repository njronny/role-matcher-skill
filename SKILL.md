---
name: role-matcher
description: 根据用户描述的角色特点，搜索现实中或影视剧中性格相近的原型人物，帮助塑造更真实的角色。支持一键生成角色包、评分、历史记录、反向推演、批量生成、用户反馈学习。
---

# 角色原型搜索

当用户需要为一个角色找原型时使用。

## 使用场景

- 用户说"帮我找个 XXX 性格的角色原型"
- 用户说"这个角色像谁"
- 用户说"有什么类似的角色可以参考"
- 用户说"生成 XXX 角色"
- 用户说"输入 XXX（原型），推荐适合的岗位"
- 用户说"不满意"或"换一个" → 触发用户反馈学习

## 工作流程

### 搜索优先级（重要！）

**第 1 步: 直接用 AI 知识（最快）**
- 模型训练数据包含大量影视/现实人物
- 直接询问模型即可，无需外部搜索
- 例: "程序员性格像谁" → 模型可直接回答谢耳朵

**第 2 步: 查模板库**
- 查 references/templates.md 行业模板库
- 查 references/prototypes.md 人物原型库

**第 3 步: 百科抓取（推荐）**
用 web_fetch 直接抓取人物百科：

```bash
# 百度百科 (人物信息全面)
web_fetch url="https://baike.baidu.com/item/{人物名}"

# 维基百科 (英文信息更全)
web_fetch url="https://en.wikipedia.org/wiki/{人物名}"
```

**第 4 步: 海外站内搜索**

```bash
# IMDb (电影/电视剧角色)
web_fetch url="https://www.imdb.com/find?q={角色类型}"

# TV Tropes (角色性格分析)
web_fetch url="https://tvtropes.org/pmwiki/search.php?terms={关键词}"

# Reddit (讨论)
web_fetch url="https://www.reddit.com/search/?q={关键词}"

# YouTube (角色分析视频)
web_fetch url="https://www.youtube.com/results?search_query={角色类型}+character"
```

**第 5 步: 国内站内搜索**

```bash
# 豆瓣搜索
web_fetch url="https://www.douban.com/search?q={关键词}"

# 知乎搜索  
web_fetch url="https://www.zhihu.com/search?q={关键词}"

# 微博搜索
web_fetch url="https://s.weibo.com/weibo?q={关键词}"

# 百度百科
web_fetch url="https://baike.baidu.com/item/{人物名}"
```

**第 6 步: 搜索引擎（兜底）**

```bash
# Google (需代理或用镜像)
web_fetch url="https://www.google.com/search?q={关键词}"

# Bing 国际版
web_fetch url="https://www.bing.com/search?q={关键词}"

# 百度
web_fetch url="https://www.baidu.com/s?wd={关键词}"
```

### 搜索关键词技巧

**影视角色搜索：**
- `"{岗位} 电视剧 角色 推荐"`
- `"{岗位} 电影 人物 特点"`
- `"{性格} 主角 电视剧"`

**现实人物搜索：**
- `"{岗位} 标杆人物"`
- `"{岗位} 业界大佬 特点"`
- `"{岗位} 乔布斯 类型"`

### 推荐最佳匹配 + 评分

| 维度 | 占比 |
|------|------|
| 性格相似度 | 30% |
| 行为模式 | 30% |
| 沟通风格 | 20% |
| 行业契合度 | 20% |

### 批量生成候选

用户说"多几个候选"时，一次生成 3 个不同原型供选择。

### 一键生成角色包

```
{角色名}/
├── SOUL.md     # 角色灵魂 → 参考 references/role-templates.md
├── AGENTS.md   # 角色配置
└── USER.md     # 用户画像
```

### 用户反馈学习

**当用户说"不满意"或"换一个"时：**

1. 记录反馈到 `memory/roles/feedback.json`
2. 优先选择与之前不同的原型
3. 参考历史反馈优化推荐

**动态调整规则：**
- 满意 → 该原型 +5% 权重
- 不满意 → 该原型 -10% 权重，换其他原型

### 保存历史记录

保存到 `memory/roles/`：
```json
{
  "角色名": "资深设计师",
  "原型": "乔纳森·艾维",
  "匹配度": "95%",
  "MBTI": "INTJ",
  "DISC": "C",
  "生成时间": "2026-03-12"
}
```

## 命令速查

| 优先级 | 方法 | 场景 |
|--------|------|------|
| 1 | 直接问 AI | 常见人物 |
| 2 | references/ 模板库 | 已知岗位 |
| 3 | 百度/维基百科 | 查人物详情 |
| 4 | IMDb/TV Tropes/Reddit/YouTube | 海外角色分析 |
| 5 | 豆瓣/知乎/微博 | 国内社区 |
| 6 | Google/Bing/百度 | 搜索引擎兜底 |

## 注意事项

1. **优先用 AI 知识** - 大多数常见人物模型已知道
2. **百科信息最可靠** - 百度百科/维基百科
3. **搜索超时 15 秒** - 超时自动切换下一步
4. **用户反馈必须记录** - 学习用户偏好
