# content-discovery-skill

> CodeBuddy Skill: 基于 Content Analysis + Keyword Expansion + Multi-Channel Search + Two-Pass Scan + Structured Report，发现和推荐与用户样本相似的高质量内容。

## 使用方式

1. 将 `SKILL.md` 复制到 `~/.codebuddy/skills/content-discovery/SKILL.md`
2. 在 CodeBuddy 中触发：提供 URL/文本，说"找更多类似的"、"同款推荐"等

## 触发词

`similar content`, `content discovery`, `find more`, `like this`, `同款推荐`, `内容发现`, `找更多`, `更多类似内容`, `推荐相关`, `find similar`

## 工作流

```
Phase 1: 内容分析 → Phase 2: 关键词扩展 → Phase 3: 多渠道搜索 → Phase 4: 两遍扫描 → Phase 5: 报告生成
```

## 设计参考

- [webcpu/deep-research-skill](https://github.com/webcpu/deep-research-skill) — 并行搜索 + 来源引用
- [Weizhena/Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills) — 人在回路 + 结构化字段
- [ustc-ai4science/academic-search](https://github.com/ustc-ai4science/academic-search) — 平台选择矩阵 + 两遍扫描

## License

MIT
