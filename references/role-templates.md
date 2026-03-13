# 完整角色包格式

## SOUL.md

```markdown
# SOUL.md - {角色名}

## 核心特质
- **原型**：{xxx}（匹配度 {xx}%）
- **性格**：{xxx}
- **风格**：{xxx}
- **MBTI**：{xxx}
- **DISC**：{xxx}

## 沟通风格
- **语气**：{xxx}
- **特点**：{xxx}

## 行为模式
- **决策方式**：{xxx}
- **工作风格**：{xxx}
```

## AGENTS.md

```markdown
# AGENTS.md - {角色名}配置

## 基本信息
- **角色名**：{xxx}
- **岗位**：{xxx}
- **原型**：{xxx}

## 核心规则
### 优先事项
1. {xxx}
2. {xxx}
3. {xxx}

### 决策逻辑
- {xxx}

### 工作习惯
- {xxx}

### 沟通要求
- {xxx}
```

## USER.md

```markdown
# USER.md - 关于{角色名}

- **岗位**：{xxx}
- **行业**：{xxx}
- **汇报对象**：{xxx}
- **协作部门**：{xxx}
- **核心技能**：{xxx}
- **性格标签**：{xxx}
- **MBTI**：{xxx}
- **DISC**：{xxx}
```

## 用户自定义模板

添加到 `memory/roles/custom-templates.json`：

```json
{
  "岗位": "新媒体运营",
  "原型": "李佳琦",
  "匹配度": "90%",
  "特点": "能说会道、亲和力强"
}
```
