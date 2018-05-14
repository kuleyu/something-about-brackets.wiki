Welcome to the something-about-brackets wiki!



* * *
## 扩展

  - **用户扩展安装后的默认保存路径**  

    - Windows：`C:\Users\用户名\AppData\Roaming\Brackets\extensions\user`
    - Linux: `home/用户名/.config/Brackets/extensions/user`  (`.config`文件夹默认隐藏的，你需要通过<kbd>Ctrl+H</kbd>来显示)
    
    该目录下存储的都是解压后的扩展包。若你想一次性安装多个扩展，可以将那些解压后的扩展包一次性放到该文件夹下即可。Brackets 不同平台版本所用的扩展包都是一样的，即扩展包通用于各大操作系统平台。

> 需要的话会把一些常用的扩展的打包，以供一次性安装。

* * *
## 快捷键

  - 快捷键设置：调试 -> 打开用户键映射
  - 推荐扩展：[brackets-display-shortcuts](https://github.com/redmunds/brackets-display-shortcuts) <kbd>Ctrl+Alt+/</kbd>查看快捷键列表。

自定义快捷键
```
    "overrides": {
        "Ctrl-Shift-L":  "edit.splitSelIntoLines",
        "Ctrl-Alt-Up":   "edit.addCursorToPrevLine",
        "Ctrl-Alt-Down": "edit.addCursorToNextLine",
        "Ctrl-Shift-D":  "edit.duplicate",
        "Ctrl-Shift-K":  "edit.deletelines",
        "Ctrl-D":        "cmd.addNextMatch",
        "Alt-Shift-1":   "cmd.splitViewNone",
        "Alt-Shift-2":   "cmd.splitViewVertical",
        "Alt-Shift-8":   "cmd.splitViewHorizontal",
        "Ctrl-R":        "navigate.gotoDefinition",
        "Ctrl-P":        "navigate.quickOpen"
    }
```

其他常用快捷键：
  - 多行编辑：<kbd>Alt + 鼠标左键拖动</kbd>
