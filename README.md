# research_dev_agent.py
# 科研与工程开发智能辅助 Agent 原型

import re
import platform
from datetime import datetime


class ResearchDevAgent:
    def __init__(self):
        self.os_name = platform.system()

    def analyze(self, user_input: str) -> dict:
        text = user_input.lower()

        if "yalmip" in text or "sdpvar" in text:
            return self.fix_yalmip()

        if "sdpt3" in text or "solver not found" in text:
            return self.fix_solver()

        if "latex" in text or "documentclass" in text or "begin{document}" in text:
            return self.fix_latex()

        if "mkdir -p" in text or "cp -r" in text or "此时不应有" in text:
            return self.fix_windows_cmd()

        if "git clone" in text:
            return self.fix_git()

        return self.general_advice(user_input)

    def fix_yalmip(self):
        return {
            "problem": "MATLAB 未检测到 YALMIP",
            "reason": "YALMIP 未安装，或未加入 MATLAB 路径。",
            "solution": [
                "确认 YALMIP 文件夹路径。",
                "在 MATLAB 中执行 addpath(genpath(...))。",
                "运行 savepath 保存路径。",
                "用 which sdpvar 检查是否成功。"
            ],
            "commands": [
                "addpath(genpath('C:\\MATLAB\\YALMIP'))",
                "savepath",
                "rehash toolboxcache",
                "which sdpvar",
                "yalmiptest"
            ]
        }

    def fix_solver(self):
        return {
            "problem": "YALMIP 找不到 SDPT3 求解器",
            "reason": "代码指定 solver='sdpt3'，但 SDPT3 未安装或未加入路径。",
            "solution": [
                "方案一：安装 SDPT3 并加入 MATLAB 路径。",
                "方案二：把 solver 改成自动选择。",
                "方案三：换成 sedumi、mosek 等已有求解器。"
            ],
            "commands": [
                "which sqlp",
                "addpath(genpath('C:\\MATLAB\\SDPT3'))",
                "savepath",
                "rehash toolboxcache",
                "ops = sdpsettings('solver','');"
            ]
        }

    def fix_latex(self):
        return {
            "problem": "LaTeX 文档结构错误",
            "reason": "\\usepackage 必须放在 \\documentclass 后面，并且正文必须放在 document 环境中。",
            "solution": [
                "在最前面加入 \\documentclass。",
                "把所有 \\usepackage 放在导言区。",
                "正文放在 \\begin{document} 和 \\end{document} 之间。"
            ],
            "template": r"""
\documentclass{article}

\usepackage{amsmath,amssymb,bm}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{float}

\begin{document}

Your content here.

\end{document}
"""
        }

    def fix_windows_cmd(self):
        return {
            "problem": "在 Windows CMD 中使用了 Linux/macOS 命令",
            "reason": "mkdir -p、cp -R、for d in ... do ... done 是 Unix Shell 语法，CMD 不支持。",
            "solution": [
                "在 CMD 中使用 mkdir、xcopy 和 for /D。",
                "或者改用 Git Bash / WSL。"
            ],
            "commands": [
                'mkdir "%USERPROFILE%\\.codex\\skills"',
                'xcopy /E /I /Y "skills\\nature-polishing" "%USERPROFILE%\\.codex\\skills\\nature-polishing"',
                'for /D %d in (skills\\nature-*) do xcopy /E /I /Y "%d" "%USERPROFILE%\\.codex\\skills\\%~nxd"'
            ]
        }

    def fix_git(self):
        return {
            "problem": "Git 仓库操作检查",
            "reason": "需要确认仓库是否已成功克隆，并进入正确目录。",
            "solution": [
                "检查当前目录。",
                "确认是否存在目标仓库文件夹。",
                "进入仓库后再执行安装命令。"
            ],
            "commands": [
                "git --version",
                "dir",
                "cd nature-skills",
                "dir skills"
            ]
        }

    def general_advice(self, user_input):
        return {
            "problem": "未识别到具体错误类型",
            "reason": "当前输入缺少明确的错误关键词。",
            "solution": [
                "请提供完整报错信息。",
                "包括运行环境、文件名、行号和终端输出。",
                "Agent 会根据日志自动判断问题类型。"
            ],
            "received_input": user_input[:300]
        }

    def format_response(self, result: dict) -> str:
        lines = []
        lines.append("=" * 50)
        lines.append("科研与工程开发智能 Agent 分析结果")
        lines.append("=" * 50)
        lines.append(f"时间：{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
        lines.append(f"系统：{self.os_name}")
        lines.append("")

        lines.append(f"问题：{result.get('problem', '')}")
        lines.append(f"原因：{result.get('reason', '')}")
        lines.append("")

        if "solution" in result:
            lines.append("解决方案：")
            for i, item in enumerate(result["solution"], 1):
                lines.append(f"{i}. {item}")
            lines.append("")

        if "commands" in result:
            lines.append("建议执行命令：")
            for cmd in result["commands"]:
                lines.append(cmd)
            lines.append("")

        if "template" in result:
            lines.append("参考模板：")
            lines.append(result["template"])

        return "\n".join(lines)


def main():
    agent = ResearchDevAgent()

    print("=" * 50)
    print("Research & Engineering Development Agent")
    print("输入报错信息，Agent 将自动分析并给出修复建议")
    print("输入 exit 退出")
    print("=" * 50)

    while True:
        user_input = input("\n请输入错误日志或问题描述：\n> ")

        if user_input.lower() in ["exit", "quit", "q"]:
            print("已退出 Agent。")
            break

        result = agent.analyze(user_input)
        response = agent.format_response(result)
        print("\n" + response)


if __name__ == "__main__":
    main()
