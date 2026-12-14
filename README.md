# Neon OLED Dark & Bright Code for Orca

一套面向 **Orca** 的纯数据官方主题与字体插件（零代码运行），包含两个配套深色主题、内嵌开源 `Google Sans Code` 编程字体，以及一套多智能体 Orca Bot 分工模板。

## 包含内容

### 1. 应用深色主题：`Orca Dark · Bright Code`
- **极夜黑底**：侧边栏 `#050507`、聊天主画布 `#08080a`、命令输出/卡片 `#0e0e12`，纯粹沉静不发灰。
- **暖金琥珀行内代码胶囊**：背景 `#221b06`、文字 `#e6be4c`、边框 `#594610`，一目了然且温和护眼。
- **轻雾淡紫思考过程**：通过独立 `--chat-muted-foreground`（`#b5aec8`）区分思考推理与亮白正文（`#e4e4ea`）。
- **纯粹中性灰左右侧栏**：`--muted-foreground` 保持 `#8a8a90`，侧边栏预览、时间戳与自动化列表零偏色。

### 2. 代码编辑器主题：`Neon OLED Dark`
- 纯黑 OLED 背景 `#0b0b0e` + 高对比清透语法高亮：
  - 关键字 / 内置函数：青蓝 `#66d9ef`
  - 字符串 / 函数名：青柠绿 `#a6e22e`
  - 数字 / 常量：霓虹紫 `#ac83fd`
  - 正文标识符：亮白 `#f2f2f5`

### 3. 内嵌编程字体：`Google Sans Code`
- 打包了 Google 官方开源 `Google Sans Code` 可变字体（常规 + 斜体 `.woff2`，遵循 SIL OFL 1.1 协议，见 [`fonts/OFL.txt`](fonts/OFL.txt)）。

### 4. 多 Agent 分工模板（可选）
- 详见 [`docs/bots/README.md`](docs/bots/README.md)（包含 4 份开箱即用的 `SOUL.md` 角色分工规范）。

---

## 快速安装

在终端中执行 Orca 官方插件安装命令（纯内容插件，无需代码执行权限审批）：

```bash
orca plugin install Gucciy69/orca-neon-oled-theme
```

安装完成后，在 Orca 中进行如下配置即可获得完整效果：
1. **设置 → 外观 → 界面主题**：选择 **深色**
2. **设置 → 外观 → 深色主题**：选择 **`Orca Dark · Bright Code`**
3. **设置 → 外观 → 深色编辑器主题**：选择 **`Neon OLED Dark`**
4. **设置 → 通用 → 编辑器与差异 → 编辑器字体**：选择 **`Google Sans Code`**（如需本地系统渲染更顺滑，也可在系统安装 `Google Sans Code` 字体）

## 许可协议

- 主题配置与文档采用 [MIT License](LICENSE)。
- `fonts/` 目录下的 `Google Sans Code` 字体遵循 [SIL Open Font License 1.1](fonts/OFL.txt)。
