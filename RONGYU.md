# 绒羽 · Rongyu（本站部署说明）

这是 [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 的一个定制部署分支：
引擎、Studio UI、面捕与物理全部沿用上游代码（AGPL-3.0），只**新增了一个角色包** `rongyu`，并把它设为默认角色。

- 在线地址：**https://wsk4973.github.io/rongyu-live2d/**
- 角色：银发红梢、圆框眼镜、双麻花辫、白衬衫红领结、灰格百褶裙（原设定由用户提供）

## 这个角色是怎么做的

原图 1024×1536 是柔焦的 AI 插画，直接切层会糊。流程：

1. **Real-ESRGAN anime_6B（ONNX/CPU）4× 超分**，再用 `base + 30·tanh(Δ/30)` 限幅回灌细节，抑制暗线旁的白色过冲；
2. 2× master 落图，按画布 864×1152 **下采样**切层（不是放大）；
3. 18 层 RGBA：后发 / 双辫（各自物理链）/ 前发 / 脸 / 双眼（眼白·虹膜·闭眼）/ 嘴（口腔·牙·闭口）/ 衬衫领结 / 百褶裙 / 双臂 / 颈胸；
4. `rig.json`（schema 2，画布像素坐标）驱动上游引擎的 Bézier FFD、Physics3 与 ARKit 52 面捕。

角色包位置：`src/characters/rongyu/pack.json` + `public/characters/rongyu/`。
把 `order` 改成大于 0 就能让别的角色当默认；`pack.json` 的 `i18n` 是 5 语言文案。

## 本地跑

```bash
npm install
npm run dev                      # http://localhost:5173
npm run build && npx vite preview --config config/vite.config.ts --port 4173
```

相机面捕是 100% 本地推理（MediaPipe ARKit 52），不上传任何画面。

## 许可

- 代码：AGPL-3.0（与上游一致；本仓库即对应源码，满足网络交互开源要求）
- 上游角色美术（LangCore / 大飞鱼）：CC BY-NC-ND 4.0，版权归上游作者
- 本分支新增的 `rongyu` 角色美术：由本仓库所有者提供并自行承担权利责任，不适用上游 CC 许可

上游项目与作者：[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)

