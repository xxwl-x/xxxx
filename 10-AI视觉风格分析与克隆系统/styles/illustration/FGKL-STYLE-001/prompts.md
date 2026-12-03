# FGKL-STYLE-001｜提示词资产

> 调用时先填写主题变量。JSON是提示词资产组织格式，需按目标图像模型转换成适用的自然语言指令。

## 1. 中文 JSON

```json
{
  "style_id": "FGKL-STYLE-001",
  "version": "1.0.0",
  "task": "为新主题创作原创复古奇幻手绘童话插画",
  "subject": {
    "theme": "{{用户输入主题}}",
    "main": "{{核心主体}}",
    "action": "{{主体动作或状态}}",
    "environment": "{{场景环境}}",
    "supporting_objects": ["{{辅助对象}}"],
    "narrative_relationship": "{{主体、环境与辅助对象之间的关系}}"
  },
  "style": {
    "name": "复古奇幻手绘版画童话插画风格",
    "must_keep": [
      "深色手绘墨线及自然线宽变化",
      "有机概括造型",
      "平面色块与线描结合",
      "细腻克制的复古纸张颗粒",
      "主题相关的装饰图形语法",
      "具有主次关系的叙事空间",
      "温暖、奇幻、复古的视觉语气"
    ],
    "recommended": [
      "柔和粉彩与自然色协调组合",
      "局部排线和细节描绘",
      "前景、中景、远景层次",
      "主体之间具有动作或关系"
    ],
    "adaptive": [
      "主题对象、动作、环境、装饰纹样、具体色相、构图位置、画幅比例"
    ],
    "do_not_copy": [
      "参考图中的猫咪、茶具、花园、云朵及具体布局"
    ]
  },
  "composition": {
    "strategy": "根据主题对象数量、空间属性和叙事关系动态选择",
    "hierarchy": ["主视觉主体", "次级主体", "主题装饰", "环境背景"],
    "space": "建立清晰空间层次，避免照搬参考图布局"
  },
  "visual_system": {
    "linework": "深色手绘轮廓，自然线宽变化",
    "shapes": "有机、概括、可识别",
    "palette": "粉彩与自然色的协调关系，允许主题适配",
    "texture": "细颗粒纸感、轻微印刷不均、局部排线",
    "ornament": "从新主题提取装饰符号和纹样"
  },
  "constraints": {
    "must_include": ["主题主体准确", "核心风格基因可辨识"],
    "must_not_include": ["无关题材迁移", "写实摄影主导", "3D CGI主导", "现代扁平矢量风", "塑料质感", "过度渐变", "过度做旧"],
    "factual_checks": ["主题对象结构正确", "文化符号使用准确"]
  },
  "output": {
    "aspect_ratio": "{{目标画幅}}",
    "medium": "{{数字插画/印刷/包装/海报}}",
    "deliverable": "原创主题插画"
  }
}
```

## 2. English JSON

```json
{
  "style_id": "FGKL-STYLE-001",
  "version": "1.0.0",
  "task": "Create an original illustration in a vintage whimsical hand-inked storybook aesthetic.",
  "subject": {
    "theme": "{{USER_THEME}}",
    "main_subject": "{{MAIN_SUBJECT}}",
    "action": "{{ACTION_OR_STATE}}",
    "environment": "{{ENVIRONMENT}}",
    "supporting_objects": ["{{SUPPORTING_OBJECTS}}"],
    "narrative_relationship": "{{NARRATIVE_RELATIONSHIP}}"
  },
  "style": {
    "must_keep": [
      "Expressive dark hand-inked contours with natural line-weight variation",
      "Organic simplified recognizable forms",
      "Combination of flat color areas and hand-drawn linework",
      "Subtle fine printed-paper grain",
      "Theme-derived decorative visual grammar",
      "Layered narrative space and clear visual hierarchy",
      "Warm whimsical vintage storybook atmosphere"
    ],
    "recommended": [
      "Harmonious pastel and botanical color relationships",
      "Selective cross-hatching",
      "Foreground, middle ground and background",
      "Meaningful interaction between subjects"
    ],
    "adaptive": [
      "Subject, action, environment, motifs, specific hues, composition and aspect ratio"
    ],
    "do_not_copy": [
      "Original cats, teaware, garden, clouds, character relationships or exact composition"
    ]
  },
  "composition": {
    "strategy": "Adapt to subject count, spatial properties and narrative relationships.",
    "hierarchy": ["Main subject", "Secondary subjects", "Theme-related ornaments", "Environment"]
  },
  "visual_system": {
    "linework": "Expressive dark hand-inked contours",
    "shapes": "Organic, simplified and recognizable",
    "palette": "Balanced pastel and natural hues, adaptable to the theme",
    "texture": "Fine paper grain, subtle print irregularities and selective hatching",
    "ornament": "Decorative motifs derived from the new subject"
  },
  "constraints": {
    "avoid": [
      "Photorealism",
      "Dominant 3D CGI",
      "Modern flat vector iconography",
      "Glossy plastic surfaces",
      "Excessive gradients or distressing",
      "Unrelated motifs",
      "Mechanical copying of the reference composition"
    ]
  },
  "output": {
    "aspect_ratio": "{{ASPECT_RATIO}}",
    "medium": "{{MEDIUM}}",
    "deliverable": "Original theme-adaptive illustration"
  }
}
```

## 3. 中文简易提示词

复古奇幻手绘版画童话插画风格。采用深色手绘墨线勾勒主体，线条自然变化，造型有机、概括且清晰。结合柔和粉彩与自然色、平面色块、细腻复古纸张颗粒、局部排线和主题相关的装饰纹样。构建具有主次关系的多层次叙事空间，主体与环境形成有意义的互动。整体温暖、奇幻、复古、富有童话叙事感。根据新主题自动替换主体、场景、装饰和故事，不复制参考图中的猫咪、茶具、花园、云朵或具体布局。避免写实摄影、3D渲染、现代扁平矢量、塑料质感、过度渐变和过度做旧。

## 4. English natural-language prompt

Create an original illustration with a vintage whimsical storybook aesthetic. Use expressive dark hand-inked outlines with natural line-weight variation, organic simplified yet recognizable forms, flat color areas combined with delicate linework, selective cross-hatching, and subtle fine printed-paper grain. Build a layered narrative environment with a clear focal hierarchy and meaningful relationships between the main subject, supporting objects, and surroundings. Use a harmonious relationship of soft pastel and natural colors, adapting specific hues to the new subject. Develop decorative motifs directly from the theme rather than reusing unrelated ornaments. The atmosphere should feel warm, imaginative, nostalgic, playful, and subtly surreal. Adapt the composition to the subject and aspect ratio. Preserve the visual grammar, not the original subject matter: do not automatically reproduce the reference cats, teaware, garden, clouds, character actions, or exact layout. Avoid photorealism, dominant 3D CGI, modern flat vector aesthetics, glossy plastic surfaces, excessive gradients, excessive distressing, and unrelated decorative elements.
