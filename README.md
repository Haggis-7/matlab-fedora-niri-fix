# matlab-fedora-niri-fix

MATLAB R2026a + Fedora 44 + niri 启动修复

---

> 记录 MATLAB R2026a 在 Fedora 44 (glibc 2.43) + niri (Wayland) 环境下崩溃的修复方案。

## 问题现象

- 启动 MATLAB 报 `free(): chunks in smallbin corrupted` 或 `abort()`
- GNOME (X11/Wayland) 下正常，niri 下崩溃
- 同一终端第二次启动必崩，关闭终端后新终端可正常启动一次

## 根因

MATLAB R2026a 捆绑的 `libstdc++` / `libfreetype` 与 **glibc 2.43** 的 malloc 存在兼容性 bug。  
niri 的会话环境（无 systemd session manager）导致 MathWorks Service Host 的初始化/析构路径与 GNOME 不同，触发概率更高。

## 环境信息

| 项目 | 版本 |
|------|------|
| OS | Fedora 44 (kernel 7.1.9-200.fc44.x86_64) |
| glibc | 2.43 |
| WM | niri (Wayland) |
| MATLAB | R2026a Update 3 (26.1.0.3276743) |
| GPU | AMD Radeon (0x1002:0x1681) |

---

## 解决方案

### 1. 安装 tcmalloc（核心修复）

tcmalloc 替换 glibc malloc，绕过 smallbin 损坏检测。

```bash
sudo dnf install gperftools-libs
```

### 2. 移除 MATLAB 捆绑的冲突库（可选但推荐）

让 MATLAB 使用 Fedora 系统自带的 `libstdc++` 和 `libfreetype`。

```bash
cd ~/MATLAB/R2026a/sys/os/glnxa64
mv libstdc++.so.6 libstdc++.so.6.bak 2>/dev/null
mv libstdc++.so.6.0.30 libstdc++.so.6.0.30.bak 2>/dev/null

cd ~/MATLAB/R2026a/bin/glnxa64
mv libfreetype.so.6 libfreetype.so.6.bak 2>/dev/null
mv libfreetype.so.6.16.0 libfreetype.so.6.16.0.bak 2>/dev/null
```

### 3. 创建 wrapper 脚本

```bash
sudo tee /usr/local/bin/matlab-niri << 'EOF'
#!/bin/bash
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
export XDG_CURRENT_DESKTOP=GNOME
export XDG_SESSION_DESKTOP=GNOME
export LD_PRELOAD=/usr/lib64/libtcmalloc.so.4
exec ~/MATLAB/R2026a/bin/matlab -desktop "$@"
EOF
sudo chmod +x /usr/local/bin/matlab-niri
```

### 4. 修改 .desktop 文件

```bash
nano ~/.local/share/applications/matlab.desktop
```

只改 `Exec` 行：

```ini
Exec=/usr/local/bin/matlab-niri
```

保存后更新桌面数据库：

```bash
update-desktop-database ~/.local/share/applications/
```

### 5. 终端快捷命令（可选）

添加到 `~/.bashrc` 或 `~/.zshrc`：

```bash
alias matlab='LD_PRELOAD=/usr/lib64/libtcmalloc.so.4 GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb ~/MATLAB/R2026a/bin/matlab'
```

---

## 回滚

如需恢复 MATLAB 捆绑库：

```bash
cd ~/MATLAB/R2026a/sys/os/glnxa64
mv libstdc++.so.6.bak libstdc++.so.6
mv libstdc++.so.6.0.30.bak libstdc++.so.6.0.30

cd ~/MATLAB/R2026a/bin/glnxa64
mv libfreetype.so.6.bak libfreetype.so.6
mv libfreetype.so.6.16.0.bak libfreetype.so.6.16.0
```

---

## 参考

- MathWorks Answers: [glibc 2.43 smallbin corrupted workaround](https://www.mathworks.com/matlabcentral/answers/...)
- Fedora 44 Release Notes
