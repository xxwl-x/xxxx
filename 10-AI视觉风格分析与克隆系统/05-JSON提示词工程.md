# 05｜JSON提示词工程

## 1. 目的
用结构化字段管理提示词，便于复用、比较和版本控制。JSON是提示词资产的组织格式，不意味着图像模型一定原生读取JSON；调用时可将字段转换为自然语言提示词。

## 2. 推荐结构
{
  "prompt_id": "PROMPT-001",
  "version": "1.0.0",
  "task": "为新主题创作视觉作品",
  "subject": {
    "main": "主体对象",
    "required_details": [],
    "context": "场景与语境"
  },
  "style": {
    "style_id": "STYLE-001",
    "style_version": "1.0.0",
    "summary": "一句话风格定义",
    "must_keep": [],
    "recommended": [],
    "optional": [],
    "avoid": []
  },
  "composition": {
    "aspect_ratio": "4:5",
    "layout": "版式与重心说明",
    "hierarchy": [],
    "negative_space": "留白要求"
  },
  "visual_system": {
    "palette": [],
    "shape_language": [],
    "texture": [],
    "lighting": [],
    "typography": []
  },
  "content": {
    "exact_text": [],
    "language": "zh-CN",
    "text_rendering": "关键文字建议后期排版"
  },
  "constraints": {
    "must_include": [],
    "must_not_include": [],
    "factual_checks": []
  },
  "output": {
    "medium": "digital",
    "resolution": "按平台要求填写",
    "deliverable": "单张视觉图"
  }
}

## 3. 提示词组装顺序
任务与主体 → 主题语义 → 构图和信息层级 → 核心风格基因 → 色彩和材质 → 文字与符号 → 必须出现项 → 禁止项 → 输出规格。

## 4. 提示词编写原则
- 使用具体、可视化、可执行的语言。
- 将正向规则与负向约束分开。
- 避免互相矛盾的风格词。
- 避免无意义堆叠“8K、超精细、杰作”等标签。
- 关键文字、数字、Logo应优先使用可靠的后期排版流程。
- 对无法由模型稳定实现的要求标注为后期制作任务。

## 5. 版本管理
每次变更记录修改字段、修改原因、候选结果和验收影响。不要覆盖旧版本，以便回滚和对比。
