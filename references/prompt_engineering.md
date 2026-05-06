# AI生图Prompt编写指南

## Prompt结构

### 基础结构
```
[主体], [动作], [表情], [场景], [光线], [构图], [风格], [质量词]
```

### 详细分解

#### 1. 主体描述
- 角色外貌：hair color, eye color, hairstyle, body type
- 服装：wearing [具体服装描述]
- 配饰：accessories, jewelry

#### 2. 动作描述
- 静态：standing, sitting, lying
- 动态：running, jumping, fighting
- 互动：talking, hugging, shaking hands

#### 3. 表情描述
- 基础情绪：happy, sad, angry, surprised, scared
- 细节：smiling, crying, frowning, blushing
- 眼神：looking at camera, looking away, gazing

#### 4. 场景描述
- 室内：room, office, classroom, bedroom
- 室外：street, park, mountain, beach
- 特殊：fantasy world, futuristic city

#### 5. 光线描述
- 自然光：sunlight, moonlight, starlight
- 人工光：neon light, candle light, lamp light
- 特殊光：backlight, rim light, dramatic lighting

#### 6. 构图描述
- 景别：close-up, medium shot, wide shot
- 角度：low angle, high angle, eye level
- 构图：centered, rule of thirds, symmetrical

#### 7. 风格词
- 动漫：anime, manga style, cel shading
- 写实：realistic, photorealistic
- 艺术：watercolor, oil painting, sketch

#### 8. 质量词
- 正面：masterpiece, best quality, highly detailed, 8k
- 负面：low quality, blurry, deformed, bad anatomy

---

## 角色一致性技巧

### 1. 固定描述词
为每个角色创建固定的外貌描述词，每次生成时必须包含。

**示例**：
```
A young woman with long black hair, blue eyes, fair skin, 
wearing a red dress with gold trim
```

### 2. 使用Seed值
在seedance2.0中使用固定seed值保持角色一致性。

### 3. 参考图
使用角色参考图作为输入，保持风格一致。

---

## 竖屏构图技巧

### 9:16比例优化
- 人物置于画面上方1/3处
- 面部特写时眼睛位于上1/3线
- 预留下方空间给字幕

### 推荐构图
- **对话场景**：单人特写，人物偏左或偏右
- **动作场景**：动态构图，留出运动方向空间
- **环境场景**：人物较小，突出环境氛围

---

## seedance2.0适配

### Prompt格式
```
[英文描述], anime style, masterpiece, best quality, highly detailed
```

### 负面Prompt
```
low quality, blurry, deformed, bad anatomy, bad hands, 
missing fingers, extra digits, fewer digits
```

### 推荐参数
- Steps: 20-30
- CFG Scale: 7-12
- Sampler: DPM++ 2M Karras
- Size: 576x1024 (竖屏)

---

## 情绪表达对照表

| 情绪 | 面部特征 | 身体语言 | 光线建议 |
|------|----------|----------|----------|
| 喜悦 | 微笑、眼睛明亮 | 放松姿态 | 明亮暖光 |
| 悲伤 | 皱眉、眼下垂 | 低头、蜷缩 | 柔和冷光 |
| 愤怒 | 眉头紧锁、咬牙 | 握拳、紧绷 | 强烈对比光 |
| 惊讶 | 睁大眼睛、张嘴 | 后仰、抬手 | 闪光效果 |
| 恐惧 | 瞳孔放大、颤抖 | 退缩、防御 | 阴暗光线 |
| 平静 | 放松表情、微闭眼 | 端坐、站立 | 均匀光线 |
