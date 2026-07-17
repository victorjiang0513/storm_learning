# storm_learning

STORM 十步学习法 Codex skill，用于系统学习任意主题：多视角调研、矛盾图谱、学习阶梯、主动回忆测试、费曼循环和一页速查表。

## 文件

- [`skills/storm-learning-method/SKILL.md`](skills/storm-learning-method/SKILL.md)

## 如何使用这个 Codex Skill

### 一键安装

在终端运行：

```bash
mkdir -p ~/.codex/skills/storm-learning-method
curl -L \
  https://raw.githubusercontent.com/victorjiang0513/storm_learning/main/skills/storm-learning-method/SKILL.md \
  -o ~/.codex/skills/storm-learning-method/SKILL.md
```

安装完成后，重启 Codex，或新开一个 Codex 任务，让 Codex 重新扫描 skills。

### 手动安装

也可以手动下载这个文件：

```text
skills/storm-learning-method/SKILL.md
```

然后放到本机这个位置：

```text
~/.codex/skills/storm-learning-method/SKILL.md
```

目录结构应该长这样：

```text
~/.codex/skills/
└── storm-learning-method/
    └── SKILL.md
```

## 使用示例

重启 Codex 后，可以这样调用：

```text
用 STORM 十步学习法带我学习 RAG，但一步一步来。
```

或者：

```text
我刚学完因果推断，按第 8 步考到我崩溃。
```

也可以只使用其中某一步：

```text
对“最近发展区”做费曼循环，别直接进入新内容。
```
