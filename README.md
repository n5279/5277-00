# 产品多模态深度尺寸锁 - 移植包

这是从当前程序独立出来的前端功能包，不含模型 API Key、网络请求地址或业务流程代码。它适用于 React + TypeScript + Tailwind CSS 的图像生成程序。

## 包含内容

- `src/ImageMaskLabelModal.tsx`：画笔涂抹、矩形框选、撤销、比例锁定和高分辨率 PNG 遮罩输出。
- `src/maskRules.ts`：模型请求的遮罩顺序与固定区域锁定指令。
- `src/applyMaskedIsolation.ts`：模型返回图片后的硬性像素隔离，选区外强制为不透明纯白 `#FFFFFF`。
- `src/MaskEditorExample.tsx`：最小 React 接入示例。
- `tailwind.preset.cjs`：编辑器使用的颜色、字体和动画 token。

## 固定规则

1. 遮罩输出必须与原始产品图具有完全相同的像素宽高。
2. 白色像素表示允许模型生成和保留的目标区域；黑色像素表示受保护的外部区域。
3. 画笔轨迹和矩形框选为并集，任一工具选中的区域都会成为白色遮罩。
4. `cropBox` 永远以原图像素坐标保存，而不是屏幕显示尺寸。
5. 勾选比例锁定，或建立有效矩形选框后，`lockProportion` 为 `true`。
6. 请求模型时，每一张产品图后必须紧跟其对应的 PNG 遮罩；遮罩 MIME 类型固定为 `image/png`。
7. 存在遮罩时，必须追加 `STRICT_REGION_LOCK_DIRECTIVE`。它要求模型只在白色区域生成，其他区域保持 `#FFFFFF`。
8. 模型输出后必须调用 `applyMaskedIsolation`，以像素级规则再次执行白色区域保留、黑色区域纯白。不能只依赖提示词。
9. 当前原程序的规则是“第一张带遮罩的产品图”控制最终输出隔离。为避免冲突，建议一次生成只使用一个主遮罩，或每个产品通道分别生成。
10. 生成图与遮罩图应维持相同长宽比；可以改变分辨率，但不要改变画幅比例，否则遮罩会按画布缩放。

## 接入步骤

1. 将整个文件夹复制到新项目，例如 `src/features/product-mask-lock/`。
2. 安装或确认已有依赖：`react`、`lucide-react`、Tailwind CSS。
3. 在 Tailwind 配置加入：

```js
presets: [require('./src/features/product-mask-lock/tailwind.preset.cjs')],
content: ['./src/**/*.{ts,tsx}'],
```

4. 给上传后的图片保存以下最小字段：

```ts
const image = {
  id: 'product-1',
  previewUrl: URL.createObjectURL(file),
  width: 1600,
  height: 1200,
};
```

5. 使用 `MaskEditorExample`，或直接渲染 `ImageMaskLabelModal`。保存时把回传的 `maskBase64`、`maskPreviewUrl`、`lockProportion` 与 `cropBox` 合并回该图片对象。

## 模型生成接入

```ts
import {
  appendRegionLockDirective,
  applyMaskedIsolation,
  buildMaskAwareGenerationInput,
} from './product-mask-lock/src';

const { parts, primaryMaskedImage } = buildMaskAwareGenerationInput(images);
const promptWithLock = appendRegionLockDirective(userPrompt, primaryMaskedImage);

// 把 parts 与 { text: promptWithLock } 依照你的模型供应商格式送出。
const modelImageDataUrl = await callYourImageModel(parts, promptWithLock);

const finalImageDataUrl = primaryMaskedImage?.maskBase64
  ? await applyMaskedIsolation(modelImageDataUrl, primaryMaskedImage.maskBase64)
  : modelImageDataUrl;
```

`applyMaskedIsolation` 运行在浏览器 Canvas 环境。若隔离步骤失败，应让本次生成失败或重试，不应将未隔离的图片当作完成结果。

## 说明

- 本移植包刻意不包含任何 API Key、供应商 URL、重试机制或模型型号。
- `applyMaskedIsolation` 使用遮罩的黑白亮度转换为 Alpha。这样即使黑色背景在 PNG 内是不透明像素，也能真正清空选区外内容并填为纯白。
