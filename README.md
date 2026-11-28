# dsh-slider-fusion

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的推理强度加一条会「充能」的滑条。

拖动档位时，滑条下方的能量背景会随强度变亮：档位越高，扫光越快、外发光越重，`max` 档还会缓慢呼吸。

![demo](https://img.shields.io/badge/DeepSeek%20Harness-0.2.x-blue) ![license](https://img.shields.io/badge/license-MIT-green)

## 特性

- 直接替换输入框右下角的推理强度选择器，档位来自当前模型的 `reasoning` 配置
- 强度与视觉一一对应：越高越快、外发光越重，相邻档位肉眼可辨
- 粒子是干净圆点，**不做拖尾**——靠速度表现冲击力
- 零配置，跟随 provider/model 的推理档位，不额外存状态

## 安装

```bash
dsh plugin add dsh-slider-fusion
```

本地开发：

```bash
dsh plugin add link:/path/to/dsh-slider-fusion
```

装好后刷新页面（Ctrl+R）即可，不用重启。

## 使用

滑条出现在模型选择器下方，点一格或拖动即可切换推理强度，改完立即生效。

档位顺序（低 → 高）：`off → minimal → low → medium → high → xhigh → max`，只显示当前模型实际支持的档位。

## 档位从哪来

按下面的优先级取值，插件自己不定义档位：

1. 模型级 `efforts`
2. provider 级 `efforts`
3. provider API 的协议默认值

```yaml
- id: llm-pi-ai
  config:
    providers:
      your-provider:
        efforts: { low: low, medium: medium, high: high }
        models:
          your-model:
            efforts: { high: high }
```

## 与 dsh-ntr 共存

装 [dsh-ntr](https://github.com) 并切到 NTR 模式时，滑条会自动改用该 agent 的模型与思考档位，UI 保持一致。不用 NTR 不会触发。

> 这一段是实验特性，依赖 dsh-ntr 的座位让渡协议；两边版本不匹配时可能回落到原生选择器。

## 兼容性

- 验证环境：DeepSeek Harness 0.2.2-rc.3（desktop profile）
- `lib/` 是预编译产物，无构建步骤

## 致谢

改造自 DeepSeek Harness 自带的 reasoning-effort 与 codex-effort-slider，原作品版权归原作者所有。

## License

MIT
