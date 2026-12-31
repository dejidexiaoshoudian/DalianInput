# DalianInput
# 大连话输入法 · Dalian Input

**照常打拼音，大连话排第一。**

[中文使用说明](#中文使用说明) · [Development](#development)

Type `dalianren` on your Mac. Press <kbd>Space</kbd> for **大连银** or <kbd>2</kbd> for **大连人**.

You can write the way people speak in Dalian even if you only know the Mandarin pinyin.

**v1.1** · macOS 13 or later · Apple silicon and Intel · Works offline

## Try a few words

| Type | First choice · 大连话 | Second choice · 普通话 |
| --- | --- | --- |
| `dalianren` or `dlr` | 大连银 | 大连人 |
| `chifan` | 歹饭 | 吃饭 |
| `pipixia` | 虾爬子 | 皮皮虾 |
| `taishufule` | 血受 | 太舒服了 |
| `shurufa` or `srf` | 苏玉发 | 输入法 |
| `jintianquchifan` | 今儿去歹饭 | 今天去吃饭 |

Try a whole sentence. Type `wodeshurufashidalianshurufa` and press <kbd>Space</kbd>.

> 我滴苏玉发丝大连苏玉发

Version 1.1 includes 1,149 entries. Some are local words, some are shared across northern China, and others, like 苏玉发, are playful spellings that capture the sound of an accent.

For words outside the list, the input method offers Mandarin candidates from an offline dictionary.

## Features

- Native macOS input method
- Dalian dialect candidates ranked first
- Standard Mandarin candidates available
- 1,149 built-in dialect mappings
- Full pinyin and abbreviated pinyin support
- Custom vocabulary
- Offline dictionary with over 360,000 Mandarin entries
- Built-in typing preview and dictionary search
- Apple silicon and Intel support
- A little Easter egg

## Try it before installing

1. Open `大连话输入法-1.1.dmg` and launch **大连话输入法安装器**.
2. In **试打**, type `chifan` and press <kbd>Space</kbd>. You should see **歹饭**.
3. Use **查词** to look up a word by pinyin, Mandarin, or its Dalian spelling.
4. To use it in other apps, click **安装到此 Mac**, then **安装并添加输入源**.
5. Select **大连话输入法** from the input menu in the menu bar.

If the input source is missing, open **System Settings → Keyboard → Text Input → Edit**, click **+**, and look under **Chinese, Simplified**.

## Keyboard shortcuts

| Key | Action | 操作 |
| --- | --- | --- |
| <kbd>Space</kbd> | Accept the highlighted candidate | 选中高亮项 |
| <kbd>1</kbd>–<kbd>5</kbd> | Choose a numbered candidate | 按编号选词 |
| Arrow keys | Move the highlight | 移动选择 |
| <kbd>-</kbd> / <kbd>=</kbd> | Previous / next page | 上一页 / 下一页 |
| <kbd>Return</kbd> | Keep the original pinyin | 保留原拼音 |
| <kbd>Esc</kbd> | Cancel the current composition | 取消本次输入 |

Use `v` for `ü` and an apostrophe to separate syllables, as in `xi'an` for 西安.

## Easter Egg

<details>
<summary>Can people from Dalian fly? · 大连银能飞？</summary>

Type `dalianrennengfei` or `dlrnf` and press <kbd>Space</kbd>.

In builds with audio, **大连银能飞** plays a short clip.

You can also select **大连银** and **能飞** in succession. Previewing the candidate or choosing **大连人能飞** stays silent.

在带配音的版本里，输入 `dlrnf`，按空格选中「大连银能飞」就能听到彩蛋。

先选「大连银」再选「能飞」也行。

试打时点「清空」可停止播放，安装后可在输入法菜单里关闭配音。

</details>

## Make it sound like home

If your family says it differently, open **我的词** and save a preferred spelling.

For example, enter `dalianren`, `大连人`, and `大连银儿` in the three fields.

The next time you type `dalianren`, **大连银儿** comes first. Delete the entry to restore the built-in ranking.

## Privacy

Dalian Input processes text locally and keeps no typing history.

- No account required
- No internet connection required
- No cloud processing
- No advertising
- No analytics

Your personal dictionary is stored locally at:

```text
~/Library/Application Support/DalianInput/我的词库.tsv
```

## Uninstallation

1. Switch to another input source.
2. Remove **大连话输入法** in Keyboard settings.
3. Sign out and back in.
4. Move `~/Library/Input Methods/DalianInput.app` to the Trash.

Your personal dictionary stays on the Mac.

---

# 中文使用说明

## 介个是干啥滴？

这是一个专为大连话设计的 macOS 原生输入法。

你只需要像平常一样输入普通话拼音，输入法就会优先显示对应的大连话，同时保留普通话候选。

比如你想打「吃饭」，输入 `chifan`，第一候选就是「歹饭」。

想打「输入法」？

那当然是「苏玉发」了。

## 功能特点

- 内置 1,149 条大连话对照
- 超过 36 万条普通话拼音词条
- 大连话优先候选
- 支持全拼、简拼和连续输入
- 支持自定义词库
- 支持安装前试打
- 完全离线运行
- 不记录输入历史
- 支持 Apple 芯片和 Intel 芯片的 Mac
- 内置神秘彩蛋

## 如何安装

1. 打开 DMG 磁盘映像。
2. 启动「大连话输入法安装器」。
3. 可以先在「试打」页面体验输入法。
4. 点击「安装到此 Mac」。
5. 确认「安装并添加输入源」。
6. 从菜单栏切换至「大连话输入法」。

如果没有找到输入法，请前往：

**系统设置 → 键盘 → 文本输入 → 编辑 → ＋ → 简体中文**

找到并添加「大连话输入法」。

## 自定义词库

每个人说的大连话可能都不太一样。

如果你觉得某个词应该有其他写法，可以在「我的词」中添加自己的习惯用语。

例如：

| 普通话拼音 | 普通话 | 大连话 |
| --- | --- | --- |
| dalianren | 大连人 | 大连银儿 |

保存后，自定义词将优先显示。

## 关于词库

大连话在不同地区、家庭和年龄段之间存在差异。

目前的词库包含大连本地口语、海鲜俗称、北方共享词汇、趣味谐音和日常短句。

部分谐音写法仅用于表达方言的发音特点。

欢迎大家补充遗漏的词汇，或者提出更地道的表达方式。

## 卸载

先切换到其他输入法，在键盘设置中移除「大连话输入法」。

注销并重新登录后，将以下文件移到废纸篓：

```text
~/Library/Input Methods/DalianInput.app
```

自定义词库会保留。

---

## Development

Dalian Input is built with native macOS technologies.

| Technology | Purpose |
| --- | --- |
| Swift | Core application logic |
| SwiftUI | Installer interface |
| AppKit | Native macOS interface |
| InputMethodKit | System input method integration |
| SQLite | Offline dictionary |
| AVFoundation | Audio playback |
| Python | Dictionary generation |

### Compile the executables

On a Mac with Xcode installed, run these commands from the directory containing `work/`.

```sh
mkdir -p work/checks work/cache

bash work/compile service "$(uname -m)"

bash work/compile installer "$(uname -m)"
```

This builds the input service and installer executables for the current architecture in `work/checks/`.

App bundling and DMG creation are separate steps. These commands leave system input sources unchanged.

## Contributing

Contributions are welcome!

You can help by:

- Adding new Dalian expressions
- Correcting existing vocabulary
- Improving candidate ranking
- Reporting bugs
- Improving documentation

To contribute a word, add a tab-separated row to `work/res/Dalian.tsv`.

Example:

```text
chi'fan	吃饭	歹饭	大连常用
```

Please include a sentence showing how the expression is used whenever possible.

## Acknowledgements

This project uses the following open-source projects for Mandarin dictionary generation.

- [jieba](https://github.com/fxsjy/jieba)
- [pypinyin](https://github.com/mozillazg/python-pinyin)

Third-party license notices are available in `work/res/Licenses.txt`.

Dialect references are listed in `work/res/Guide.txt`.

---

**我滴苏玉发丝大连苏玉发。**

Made for everyone who loves the Dalian dialect.
