# TDesign Mobile

后续 TDesign 移动端的规划都会统一拉齐来看。

目前的进展：(截止2024.9.14）

框架|版本状态|版本号
--|--|--
Miniprogram|Stable|1.6.2
Mobile Vue|Stable|1.4.2
Mobile React|Alpha|0.6.1

# 下步计划

## 🎨 支持主题定制

- [ ] 使用 CSS Variable 重写样式

## 🚥 测试覆盖

- [ ] 增加单测
- [ ] 增加 e2e 测试
- [ ] 提升测试覆盖率

## 🛸 代码复用

小程序、Vue、React 三端代码复用。

以后每个组件的代码维护者，将要维护三端。因此要求参与协作的开发者熟悉单个组件的逻辑，然后维护三端。

当然，我们也会有对应框架的高级开发者可以远程协助。

## 🚧 组件完善

这块分为两类，一是完善已有组件的功能，二是新增组件。

### 完善已有组件

- 修复现有的 issue
- 新增特性

### 新增组件

目前设计师已输出部分新组件的视觉稿，后续需要完成这部分组件的开发。

## 📦 行业模板

目前小程序已有两个模板，TDesign 智慧零售模板 和 TDesign 组件库模板。
后续会持续开发新的行业模板，比如智慧文旅、地图等。

## ♿️ 支持无障碍

通过小程序官方提供的能力，快速支持无障碍访问，可以参考文章 [《小程序无障碍 使用更有爱》](https://mp.weixin.qq.com/s?__biz=MjM5NDAxMDg4MA==&mid=2650970902&idx=1&sn=5c3a7800eae6bc302b6a564045db28c2&chksm=bd7879798a0ff06f454fd9f95550d319d87bc9e2d5240e30c342f516911b3f1a2af35b52ee86&mpshare=1&scene=1&srcid=0420Vi4HzrfuNtlzLnxgOoab&sharer_sharetime=1650456207988&sharer_shareid=335646804e6ec3f49b02ce1981ec7494&version=4.0.3.70108&platform=mac#rd)