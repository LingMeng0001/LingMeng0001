# Hi, I'm LM 👋

Android 系统层开发。做 **KernelSU 模块**、**系统属性操作**、**静态分析工具**。

主要围绕**红魔 / nubia（RedMagic）**系列开发，开发基准环境为 **KernelSU LKM 模式（内核漏洞提权获取的临时 Root）**。

---

## 📦 项目

### KernelSU 模块

<table>
<tr>
<td width="50%">

**[android-memory-recycle](https://github.com/LingMeng0001/android-memory-recycle)**

内存回收模块。接管系统内存处理策略，针对国产应用后台内存溢出的问题，按规则主动回收。

`KernelSU` `LKM` `Shell` `v6.2`

</td>
<td width="50%">

**[android-device-spoof](https://github.com/LingMeng0001/android-device-spoof)**

机型伪装模块。通过 `resetprop` 在内存中改写 `ro.product.*`，不写分区、重启自动还原。

`KernelSU` `LKM` `resetprop` `v6.2`

</td>
</tr>
</table>

### 配套工具

| 项目 | 说明 | 版本 |
|---|---|---|
| **[android-spoof-restore](https://github.com/LingMeng0001/android-spoof-restore)** | 伪装的完整备份与还原。解决 `display.id` 残留、AppOps 痕迹清理 | v3.0 |
| **[android-login-snapshot](https://github.com/LingMeng0001/android-login-snapshot)** | App 登录态快照。备份 `shared_prefs` + `databases`，带 6 个分层测试 | v1.0 |

### 工具与框架

| 项目 | 说明 | 技术点 |
|---|---|---|
| **[dex-toolkit](https://github.com/LingMeng0001/dex-toolkit)** | 纯 Python 手写 DEX 解析器 | 零依赖 · ULEB128 · Dalvik 解码 |
| **[android-remote-actions](https://github.com/LingMeng0001/android-remote-actions)** | 服务端下发指令框架（半成品） | 裸 `nc` 手写 HTTP · SHA-256 自校验 |

---

## 🔧 技术关注点

<table>
<tr><td width="120"><b>Root 方案</b></td><td>KernelSU（LKM 模式）、<code>resetprop</code> 内存属性操作</td></tr>
<tr><td><b>系统层</b></td><td>Android 属性系统、cgroup 内存管理、AppOps、SELinux 上下文</td></tr>
<tr><td><b>Shell 工程</b></td><td>无 curl 环境下的 HTTP 客户端、纯 sed JSON 解析、原子更新</td></tr>
<tr><td><b>静态分析</b></td><td>DEX 格式解析、Dalvik 字节码、APK 结构</td></tr>
</table>

---

## ⚠️ 说明

- **开发基准**：红魔 8S Pro+（NX729J），Android 15，内核 5.15.167
- **Root 环境**：KernelSU LKM 模式（临时 Root）。**永久性 Root 管理器（Magisk / GKI / APatch）未测试**
- **暂不支持**：荣耀（HONOR）系列
- 所有项目均为个人原创，MIT 协议

---

## 📬 联系

- **问题反馈**：优先在对应仓库开 Issue，附设备型号、Android 版本、Root 形态、日志
- **邮箱**：xilet-cn@foxmail.com

---

<sub>所有项目仅供技术研究与学习交流。涉及系统层操作的项目请务必先备份再操作，风险自负。</sub>
