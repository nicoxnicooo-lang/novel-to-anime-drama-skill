# Prompt库

## 目录结构

```
prompt库/
├── 角色prompt.md          # 角色相关prompt
├── 场景prompt.md          # 场景相关prompt
├── 动作表情prompt.md     # 动作和表情prompt
└── seedance适配指南.md    # seedance2.0专用指南
```

---

## 角色prompt.md

### 角色A：[角色名]

#### 基础Prompt
```
A [age] [gender] with [hairstyle] [hair color] hair, [eye color] eyes, 
[skin tone] skin, [body type] build. [distinctive features]. 
Wearing [clothing description]. Style: anime, [style keywords].
```

#### 表情变体
```
# 喜悦
[基础prompt], happy expression, smiling, bright eyes, cheerful mood, anime style, masterpiece

# 悲伤
[基础prompt], sad expression, teary eyes, sorrowful mood, melancholic, anime style, masterpiece

# 愤怒
[基础prompt], angry expression, furrowed brows, clenched jaw, furious, anime style, masterpiece

# 惊讶
[基础prompt], surprised expression, wide eyes, open mouth, shocked, anime style, masterpiece

# 恐惧
[基础prompt], scared expression, trembling, fearful, terrified, anime style, masterpiece

# 平静
[基础prompt], calm expression, serene, peaceful, composed, anime style, masterpiece
```

#### 动作变体
```
# 站立
[基础prompt], standing, upright posture, confident stance, anime style, masterpiece

# 坐姿
[基础prompt], sitting, relaxed posture, on chair, anime style, masterpiece

# 行走
[基础prompt], walking, dynamic pose, in motion, anime style, masterpiece

# 战斗
[基础prompt], fighting stance, action pose, dynamic, powerful, anime style, masterpiece

# 奔跑
[基础prompt], running, dynamic angle, motion blur, speed lines, anime style, masterpiece

# 跳跃
[基础prompt], jumping, mid-air, dynamic pose, anime style, masterpiece
```

#### 服装变体
```
# 日常服装
[基础prompt], wearing [日常服装描述], casual style, anime style, masterpiece

# 战斗服装
[基础prompt], wearing [战斗服装描述], battle ready, anime style, masterpiece

# 正式服装
[基础prompt], wearing [正式服装描述], formal attire, anime style, masterpiece

# 特殊场景服装
[基础prompt], wearing [特殊服装描述], [场景关键词], anime style, masterpiece
```

---

### 角色B：[角色名]

[重复上述结构]

---

## 场景prompt.md

### 室内场景

#### 家庭场景
```
# 客厅
cozy living room, sofa, coffee table, warm lighting, comfortable atmosphere, anime style, masterpiece, highly detailed

# 卧室
bedroom, bed, desk, soft lighting, personal items, intimate atmosphere, anime style, masterpiece

# 厨房
kitchen, cooking utensils, dining table, bright lighting, homey atmosphere, anime style, masterpiece

# 浴室
bathroom, bathtub, mirror, steam, warm lighting, intimate atmosphere, anime style, masterpiece
```

#### 工作场景
```
# 办公室
modern office, desk, computer, professional lighting, corporate atmosphere, anime style, masterpiece

# 会议室
meeting room, conference table, whiteboard, formal lighting, professional atmosphere, anime style, masterpiece

# 工厂
factory, machinery, industrial lighting, mechanical atmosphere, anime style, masterpiece
```

#### 学校场景
```
# 教室
classroom, desks, blackboard, bright lighting, academic atmosphere, anime style, masterpiece

# 图书馆
library, bookshelves, reading tables, quiet atmosphere, warm lighting, anime style, masterpiece

# 操场
school playground, sports equipment, bright sunlight, energetic atmosphere, anime style, masterpiece
```

#### 商业场景
```
# 餐厅
restaurant, tables, chairs, warm lighting, dining atmosphere, anime style, masterpiece

# 咖啡厅
cafe, counter, tables, cozy lighting, relaxed atmosphere, anime style, masterpiece

# 商场
shopping mall, stores, escalators, bright lighting, commercial atmosphere, anime style, masterpiece
```

### 室外场景

#### 自然场景
```
# 森林
forest, trees, sunlight through leaves, natural lighting, serene atmosphere, anime style, masterpiece

# 山脉
mountains, peaks, clouds, dramatic lighting, majestic atmosphere, anime style, masterpiece

# 海滩
beach, ocean, sand, sunset lighting, peaceful atmosphere, anime style, masterpiece

# 湖泊
lake, calm water, reflections, soft lighting, tranquil atmosphere, anime style, masterpiece

# 草原
grassland, flowers, blue sky, bright sunlight, open atmosphere, anime style, masterpiece
```

#### 城市场景
```
# 街道
city street, buildings, cars, urban lighting, busy atmosphere, anime style, masterpiece

# 公园
city park, benches, trees, natural lighting, relaxed atmosphere, anime style, masterpiece

# 广场
city square, fountain, people, bright lighting, public atmosphere, anime style, masterpiece

# 天桥
pedestrian bridge, city view, traffic, urban lighting, modern atmosphere, anime style, masterpiece
```

#### 特殊场景
```
# 废墟
ruins, broken walls, overgrown plants, mysterious lighting, eerie atmosphere, anime style, masterpiece

# 神殿
temple, ancient architecture, sacred lighting, mystical atmosphere, anime style, masterpiece

# 未来城市
futuristic city, neon lights, advanced technology, cyberpunk lighting, sci-fi atmosphere, anime style, masterpiece
```

### 特殊场景

```
# 梦境
dreamlike environment, ethereal, surreal, soft focus, magical lighting, anime style, masterpiece

# 回忆
flashback scene, vintage, grainy, soft colors, nostalgic atmosphere, anime style, masterpiece

# 幻想
fantasy world, magical elements, vibrant colors, otherworldly lighting, anime style, masterpiece

# 黑暗空间
dark void, minimal elements, dramatic shadows, mysterious atmosphere, anime style, masterpiece
```

---

## 动作表情prompt.md

### 基础表情

```
# 喜悦
happy, smiling, bright eyes, cheerful expression, positive mood

# 悲伤
sad, teary eyes, sorrowful expression, melancholic mood

# 愤怒
angry, furrowed brows, clenched jaw, furious expression

# 惊讶
surprised, wide eyes, open mouth, shocked expression

# 恐惧
scared, trembling, fearful expression, terrified

# 平静
calm, serene, peaceful expression, composed

# 厌恶
disgusted, cringing, repulsed expression

# 轻蔑
contemptuous, smirking, arrogant expression
```

### 微表情

```
# 眼神
looking at camera, looking away, gazing into distance, downcast eyes, piercing gaze, gentle gaze, cold stare

# 嘴部
biting lip, pouting, gritting teeth, pursed lips, slight smile, forced smile

# 眉毛
raised eyebrows, furrowed brows, one eyebrow raised, knitted brows

# 脸颊
blushing, pale, flushed
```

### 复合情绪

```
# 忧郁
melancholic, wistful, pensive, nostalgic

# 嘲讽
sarcastic, smirking, sardonic, ironic

# 悲喜交加
bittersweet, emotional, teary smile

# 惊喜
delighted, thrilled, pleasantly surprised

# 恐惧中的勇敢
brave, courageous, determined despite fear
```

### 基础动作

```
# 站立
standing, upright posture, confident stance, relaxed stance

# 坐姿
sitting, on chair, on ground, cross-legged, kneeling

# 行走
walking, strolling, marching, sneaking

# 奔跑
running, sprinting, jogging, dashing

# 跳跃
jumping, leaping, hopping, bounding

# 躺卧
lying down, reclining, resting, sleeping
```

### 互动动作

```
# 对话
talking, discussing, arguing, whispering

# 肢体接触
shaking hands, hugging, high-fiving, patting on back

# 物品交互
holding object, picking up, putting down, throwing, catching

# 战斗动作
punching, kicking, blocking, dodging, attacking
```

### 情感动作

```
# 悲伤动作
crying, wiping tears, hugging oneself, looking down

# 愤怒动作
clenching fists, slamming table, pointing finger, stomping

# 喜悦动作
jumping with joy, clapping, dancing, laughing out loud

# 恐惧动作
cowering, hiding, covering face, backing away
```

---

## seedance适配指南.md

### 基础格式

```
[主体描述], [动作], [表情], [场景], [光线], [构图], [风格], [质量词]
```

### 风格词

```
# 动漫风格
anime, manga style, cel shading, 2D animation, Japanese animation

# 写实风格
realistic, photorealistic, 3D render, detailed

# 艺术风格
watercolor, oil painting, sketch, illustration
```

### 质量词

```
# 正面
masterpiece, best quality, highly detailed, 8k, ultra HD, 
sharp focus, intricate details, professional, award-winning

# 负面（用于negative prompt）
low quality, blurry, deformed, bad anatomy, bad hands, 
missing fingers, extra digits, fewer digits, worst quality, 
low quality, normal quality, lowres, bad anatomy
```

### 竖屏优化

```
# 9:16比例
portrait orientation, vertical composition, mobile screen, 
9:16 aspect ratio, tall frame

# 构图建议
upper body focus, face in upper third, 
leave space for subtitles at bottom
```

### 角色一致性技巧

1. **固定描述词**：每次生成都使用相同的角色基础描述
2. **Seed值**：使用固定seed值保持一致性
3. **参考图**：使用角色参考图作为输入
4. **风格统一**：保持相同的风格词和质量词

### 推荐参数

```
Steps: 20-30
CFG Scale: 7-12
Sampler: DPM++ 2M Karras
Size: 576x1024 (竖屏)
```

### Prompt模板

```
# 角色prompt
[角色基础描述], [动作], [表情], [场景], [光线], anime style, masterpiece, best quality, highly detailed

# 场景prompt
[场景描述], [氛围], [光线], [天气], anime style, masterpiece, best quality, highly detailed

# 动作prompt
[角色描述], [动作], [动态效果], anime style, masterpiece, best quality, highly detailed

# 表情prompt
[角色描述], [表情], [情绪氛围], anime style, masterpiece, best quality, highly detailed
```
