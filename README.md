# Git 与 Python 入门

用一个只依赖 Python 3 的程序练习分支、提交和差异检查。

```bash
python3 main.py
git switch -c practice/greeting
# 在 main.py 中加入一行问候，再运行程序
python3 main.py
git diff -- main.py
git add main.py
git diff --cached
git commit -m "Add a greeting"
git log -2 --oneline
```

初始输出为两行，依次是 `Hello GitHub` 和 `I am learning Git!`。练习结束后用 `git status` 确认没有遗漏的改动。
