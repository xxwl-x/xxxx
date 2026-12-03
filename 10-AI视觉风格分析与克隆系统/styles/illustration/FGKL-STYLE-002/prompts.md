# FGKL-STYLE-002｜可复用提示词资产

关联编号：STYLE-AN-002  
版本：1.0.0

## 1. 中文 JSON 母版

```json
{
  "style_id": "FGKL-STYLE-002",
  "version": "1.0.0",
  "style_name": "复古新艺术装饰性粉彩纸本插画",
  "task": "为新主题生成原创装饰性纸本插画",
  "theme": "{{主题}}",
  "subject": {
    "main": "{{中心主体}}",
    "pose_or_action": "{{主体动作}}",
    "supporting_elements": ["{{辅助元素}}"],
    "identity_features": "{{必须保留的主题识别特征}}"
  },
  "fixed_style": {
    "composition": "中央主体、深色椭圆或拱形负形场、外围近似对称装饰边框",
    "subject_rendering": "纸白或浅色剪影，外轮廓清晰，内部细节克制",
    "linework": "浅色、细线、柔和、连续的有机曲线",
    "ornament": "大中小三级主题装饰纹样，外围分布，疏密有致",
    "color": "深蓝灰与纸白形成主明暗关系，粉彩粉、淡蓝、柔绿作为辅助色",
    "texture": "哑光纸面、细密粉质颗粒、轻微手绘边缘",
    "space": "二维平面，依靠正负形、遮挡和留白建立层次",
    "narrative": "先读中心主体，再读动作，最后沿外围装饰阅读"
  },
  "adaptive_variables": {
    "theme_motifs": "{{主题相关外围纹样}}",
    "main_curve": "{{主题主引导曲线}}",
    "accent_colors": "{{主题点缀色}}",
    "aspect_ratio": "{{画幅比例}}",
    "text_area": "{{文字区域}}",
    "ornament_density": "{{装饰密度}}",
    "application": "{{插画/海报/包装/品牌视觉}}"
  },
  "adaptation_rules": {
    "preserve": "保留构图层级、负形关系、线条语言、粉彩层级、颗粒分布和装饰节奏",
    "replace": "替换主体、动作、辅助对象和主题纹样",
    "map": "新主题元素承担原图元素的视觉功能，而非复制原物件",
    "adjust": "根据主题结构和画幅调整主体比例与装饰位置"
  },
  "negative_constraints": [
    "不要粗黑描边",
    "不要强烈三维光影",
    "不要写实摄影",
    "不要光滑商业矢量质感",
    "不要金属或塑料质感",
    "不要厚重油画笔触",
    "不要过度渐变",
    "不要无关装饰",
    "不要让装饰抢占主体焦点",
    "不要擅自生成文字或标志"
  ],
  "output": {
    "rendering": "二维手绘装饰插画",
    "material": "哑光粉彩纸本颗粒",
    "style_consistency": "strict",
    "theme_adaptability": "high"
  }
}
```

## 2. English JSON master

```json
{
  "style_id": "FGKL-STYLE-002",
  "version": "1.0.0",
  "style_name": "Vintage Art Nouveau Pastel Paper Illustration",
  "task": "Create an original ornamental paper illustration for a new theme.",
  "theme": "{{THEME}}",
  "subject": {
    "main": "{{CENTRAL_SUBJECT}}",
    "pose_or_action": "{{POSE_OR_ACTION}}",
    "supporting_elements": ["{{SUPPORTING_ELEMENTS}}"],
    "identity_features": "{{RECOGNIZABLE_FEATURES_TO_PRESERVE}}"
  },
  "fixed_style": {
    "composition": "Central subject inside a large dark oval or arch-shaped negative-space field, surrounded by a near-symmetrical ornamental frame.",
    "subject_rendering": "Paper-white or pale silhouette with a clear outer contour and restrained internal details.",
    "linework": "Thin, pale, soft and continuous organic curves.",
    "ornament": "Three levels of theme-derived motifs arranged around the perimeter with controlled density.",
    "color": "Dark blue-gray against paper white, supported by muted blush pink, pale blue and sage green.",
    "texture": "Matte paper, fine powdery grain and subtly hand-drawn edges.",
    "space": "Flat two-dimensional space organized through positive-negative shapes, overlap and breathing room.",
    "narrative": "Read the central subject first, its action second, and peripheral ornaments last."
  },
  "adaptive_variables": {
    "theme_motifs": "{{THEME_MOTIFS}}",
    "main_curve": "{{MAIN_FLOWING_CURVE}}",
    "accent_colors": "{{ACCENT_COLORS}}",
    "aspect_ratio": "{{ASPECT_RATIO}}",
    "text_area": "{{TEXT_AREA}}",
    "ornament_density": "{{ORNAMENT_DENSITY}}",
    "application": "{{APPLICATION}}"
  },
  "adaptation_rules": {
    "preserve": "Keep hierarchy, negative-space relationships, line language, pastel tonal hierarchy, grain distribution and ornamental rhythm.",
    "replace": "Replace the subject, action, supporting objects and theme-specific motifs.",
    "map": "Map new thematic elements to the visual functions of the reference rather than copying its literal objects.",
    "adjust": "Adapt subject scale and ornament placement to the new subject structure and aspect ratio."
  },
  "negative_constraints": [
    "No heavy black outlines",
    "No strong 3D lighting",
    "No photorealism",
    "No glossy commercial vector finish",
    "No metallic or plastic materials",
    "No thick oil-paint texture",
    "No excessive gradients",
    "No unrelated ornaments",
    "Do not let decoration overpower the subject",
    "No unauthorized text or logos"
  ],
  "output": {
    "rendering": "Flat hand-drawn ornamental illustration",
    "material": "Matte pastel paper grain",
    "style_consistency": "strict",
    "theme_adaptability": "high"
  }
}
```

## 3. 高保真克隆提示词

严格参考原始风格图的视觉语法：纵向中心构图，中央大型深蓝灰椭圆或拱形负形场，纸白主体剪影，外围近似对称的植物装饰边框。使用低饱和粉色、淡蓝色、柔绿色，浅色卷藤细线，三级装饰纹样，哑光纸本颗粒和柔和手绘边缘。保留主体与负形、外围装饰密度、线条、色彩层级和纹理分布，不改变核心风格关系。

## 4. 通用主题适配提示词

以参考图为风格依据，创作主题为【主题】的复古新艺术装饰性粉彩纸本插画。将【中心主体】设计为清晰的纸白或浅色剪影，置于深色椭圆/拱形负形场中。围绕主题提取两至三种具有代表性的装饰母题，组织为外围近似对称的边框。使用柔和连续曲线、低饱和粉彩、细密纸本颗粒和哑光平面表现。保留参考图的构图层级、负形关系、装饰节奏和视觉阅读顺序，只替换主题内容。

## 5. 风格迁移提示词

将输入主题【主题】转译为参考图的复古新艺术装饰性粉彩纸本插画语言。保留新主题的识别特征，但重新组织造型、线条、色彩、装饰和空间。把新主题元素映射到原图装饰元素的视觉职责：主体仍为中心焦点，主题符号成为外围大中小纹样，主题自身曲线成为引导线。避免复制原图具体花朵、人物或植物内容，保留风格规则而非原图物件。

## 6. 系列化扩展提示词

生成一组主题为【主题列表】的系列插画。各图使用统一的中心主体—深色负形—外围装饰结构、纸白剪影、细线曲线、低饱和粉彩和纸本颗粒。每张图独立提取主题纹样和主体动作，允许构图变化，但统一线条语言、色彩层级、颗粒强度和装饰密度节奏。避免机械复制同一构图。

## 7. 白色泰迪犬本次实测提示词

创作一幅白色泰迪犬主题的复古新艺术装饰性粉彩纸本插画。中央是一只毛发蓬松、轮廓清晰的白色泰迪犬，以轻盈跃动的姿态呈现，使用纸白色剪影和柔和浅灰细线表现卷曲毛发。颈部佩戴浅粉色蝴蝶结，飘带形成优雅连续曲线。背景为大型深蓝灰色椭圆负形场，外围用粉色和淡蓝色花冠、柔绿色叶片、浅黄绿色卷藤构成近似对称的装饰边框。保持二维平面、低饱和粉彩、哑光纸本、细密粉质颗粒和轻柔手绘线条。主题清晰，装饰不遮挡主体，不要现代卡通、3D渲染或光滑矢量效果。
