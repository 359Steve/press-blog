---
layout: index
index: true
title: 'LiquidBubble：为 Vue 3 按钮添加液态气泡动效'
cover: /images/posts/liquid-bubble/cover.png
description: 一个可配置的 Vue 3 液态气泡按钮组件，支持图片气泡、可选链接、动画控制和自定义气泡内容。
category:
    - bar
tags:
    - name: Vue
      icon: vscode-icons:file-type-vue
      color: #000000
      url: https://vuejs.org/
    - name: Animation
      icon: material-symbols:animation
      color: #000000
      url: https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API
    - name: GitHub
      icon: ri:github-fill
      color: #000000
      url: https://github.com/359Steve/animate-bubbles
date: 2026-12-07
---

### 概述

`LiquidBubble` 是一个 Vue 3 液态气泡按钮组件。气泡从按钮边缘鼓起，与按钮短暂相连后脱离并向上漂浮；传入图片时，图片气泡还会呈现由中心向外展开的揭示效果。

本文介绍适用场景、安装方式、常用参数和动画行为。

---

### 适合放在哪里

液态气泡适合用来强调一个主要操作，例如赞助入口、作品集链接、订阅或活动 CTA。它不是通用布局容器：按钮结构由组件提供，文案通过 `label` 设置；气泡的数量、颜色、速度和图片则可以按需配置。

---

### 快速开始

组件要求 Vue 3.5 或更高版本。安装后，在使用组件的入口导入样式：

```bash
npm install animate-bubbles
```

`@vueuse/core` 会作为运行时依赖一并安装，无需单独配置。

```vue
<script setup lang="ts">
import { LiquidBubble } from 'animate-bubbles';
import 'animate-bubbles/style.css';
</script>

<template>
    <div class="bubble-stage">
        <LiquidBubble label="支持这个项目" color="#42d392" accent-color="#647eff" :count="7" />
    </div>
</template>

<style scoped>
.bubble-stage {
    height: 320px;
}
</style>
```

组件高度为父容器的 100%，所以父容器需要有明确高度。按钮结构固定，不提供替换按钮内容的默认插槽；请通过 `label` 设置按钮文案。

---

### 让气泡携带图片

传入 `images` 后，数组中的图片会作为气泡循环显示，可用于展示项目、团队成员或合作伙伴。每项的 `href` 都是可选的：有链接时图片可点击跳转，没有链接时仅作展示。

```vue
<script setup lang="ts">
import { LiquidBubble, type LiquidBubbleImage } from 'animate-bubbles';
import 'animate-bubbles/style.css';

const projects: LiquidBubbleImage[] = [
    {
        src: '/images/project-one.webp',
        href: 'https://example.com/project-one',
        alt: '项目一',
    },
    {
        src: '/images/project-two.webp',
        alt: '项目二',
    },
];
</script>

<template>
    <LiquidBubble :images="projects" label="探索我们的项目" />
</template>
```

图片链接默认在新标签页打开，并使用 `noopener noreferrer`。如需调整打开方式或 `rel` 属性，可分别设置 `link-target` 和 `link-rel`。

---

### 常用配置

:::doctable

| 属性                       | 默认值                           | 说明                                         |
| -------------------------- | -------------------------------- | -------------------------------------------- |
| `count`                    | `6`                              | 未传入 `images` 时的气泡数量                 |
| `images`                   | `undefined`                      | 图片气泡数据；传入后，气泡数量由数组长度决定 |
| `color` / `accent-color`   | `#42d392` / `#647eff`            | 液体主色和渐变混合色                         |
| `min-size` / `max-size`    | `24` / `64`                      | 气泡直径范围，单位为像素                     |
| `blur`                     | `11`                             | 液体融合的模糊半径                           |
| `label`                    | `Become a sponsor`               | 按钮显示的文案，建议在项目中显式设置         |
| `rise-speed`               | `1`                              | 气泡上升速度倍率，最小为 `0.1`               |
| `paused`                   | `false`                          | 暂停或继续动画                               |
| `target-offset`            | `24px`                           | 按钮距容器底部的距离；传入数字时按像素计算   |
| `link-target` / `link-rel` | `_blank` / `noopener noreferrer` | 图片链接的打开方式和 `rel` 属性              |

:::

组件还提供 `bubble` 具名插槽，可自定义气泡内容，并接收 `index`、可选的 `image` 和像素单位的 `size`。传入 `images` 时，自定义插槽会替代默认图片渲染；它不会替换按钮。组件触发 `click` 事件时会传出原始 `MouseEvent`，根容器也支持常规的 `class`、`style` 和 HTML 属性。

完整说明可查看项目的[中文 README](https://github.com/359Steve/animate-bubbles/blob/main/README.zh-CN.md)或[英文 README](https://github.com/359Steve/animate-bubbles/blob/main/README.md)。

---

### 动效如何保持流畅

气泡先沿按钮边缘形成液桥，再逐渐脱离并独立上升。组件使用 Web Animations API 播放关键帧；容器或按钮尺寸变化时，会重新计算动画几何。每个气泡的随机参数由自身序号生成，因此改变其他配置时，已有气泡的轨迹参数不会被重新打乱。

组件离开视口或页面切到后台时会暂停动画；设置 `paused` 也可以由应用主动控制播放。系统开启“减少动态效果”后，动画气泡会隐藏；若传入了图片，则改为静态列表展示。

---

## 小结

> 项目地址：[animate-bubbles](https://github.com/359Steve/animate-bubbles)

`LiquidBubble` 将固定结构的按钮与可配置气泡组合起来。接入时设置好父容器高度和按钮文案，再按需传入颜色、气泡数量或图片，就可以为页面的重点操作添加轻量、易集成的动效。
