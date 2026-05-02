# 🚩 ctf-solver

> 专业 CTF 夺旗技能 · 适用于 Claude claude.ai Skills 系统

**手动触发**，不自动响应关键词。以夺取 flag 为唯一目标，调用大量工具、深度分析题目，给出完整解题过程和可执行攻击链。

---

## 📦 安装方法

1. 前往 [Releases](../../releases) 下载最新的 `ctf-solver.skill` 文件
2. 打开 Claude → **Customize → Skills → +**
3. 上传 `.skill` 文件，完成安装

---

## 🚀 使用方法

在对话中输入以下任意指令触发技能：

```
/ctf-solver <题目描述或附件>
调用CTF技能，题目是...
```

---

## 🗂️ 支持类型

| 类型 | 覆盖方向 |
|------|---------|
| **WEB** | SQL注入、XSS、RCE、SSTI、SSRF、文件包含、反序列化、JWT |
| **PWN** | 栈溢出、格式化字符串、堆漏洞、ROP链、ret2libc、ret2text |
| **MISC** | 编解码、图片/音频隐写、流量分析、内存取证、压缩包破解、密码学 |
| **REVERSE** | 静态反汇编、Ghidra反编译、angr符号执行、z3约束求解、动态调试 |

---

## 📁 文件结构

```
ctf-solver/
├── SKILL.md                  # 主入口：题型判断与分流
├── README.md                 # 本文件
└── references/
    ├── web.md                # WEB 子技能
    ├── pwn.md                # PWN 子技能
    ├── misc.md               # MISC 子技能
    └── reverse.md            # REVERSE 子技能
```

---

## ⚙️ 工作流程

```
输入题目
  └─► 判断类型（WEB / PWN / MISC / REVERSE）
        └─► 读取对应子技能
              └─► 信息收集 → 漏洞定位 → 构造 Payload
                    └─► 执行攻击 → 输出 flag
```

---

## 📄 License

MIT License · 仅供学习与合法竞赛使用，请勿用于非授权渗透测试。
