# windows-iso-forge

> 自动化 Windows ISO 补丁集成流水线 —— 用最新补丁脚本为固定基础 ISO 持续构建、分卷、发布。

[![Check-Upstream](https://github.com/vaesn/win-iso-forge/actions/workflows/check-upstream.yml/badge.svg)](https://github.com/vaesn/win-iso-forge/actions/workflows/check-upstream.yml)

---

## 📥 集成更新

> 每次上游补丁脚本更新后自动刷新，点击 ISO 名直达对应 Release 下载。

### *Windows 11 LTSC 2024 x64 zh-Hans*

<!-- win11-ltsc2024-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [26300.10253.261210-0724.26H2_GE_RELEASE_SVC_IM_CLIENT_X64FRE_ZH-CN_1ac630f2.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win11-ltsc2024-x64) | 2026-12-14 13:22:32 |

<!-- /win11-ltsc2024-x64 -->

---

### *Windows 10 22H2 Business x64 zh-Hans*

<!-- win10-22h2-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [19045.7943.261209-1700.22H2_RELEASE_SVC_IM_CLIENT_X64FRE_ZH-CN_c4e0a38c.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win10-22h2-x64) | 2026-12-14 15:01:28 |

<!-- /win10-22h2-x64 -->

---

### *Windows 10 LTSC 2021 x64 zh-Hans*

<!-- win10-ltsc2021-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [19044.7943.261209-1700.21H2_RELEASE_SVC_IM_CLIENT_X64FRE_ZH-CN_8191123f.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win10-ltsc2021-x64) | 2026-12-14 13:22:23 |

<!-- /win10-ltsc2021-x64 -->

---

### *Windows 10 LTSC 2019 x64 zh-Hans*

<!-- win10-ltsc2019-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [17763.9625.261209-1403.RS5_RELEASE_SVC_IM_CLIENT_X64FRE_ZH-CN_d399510b.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win10-ltsc2019-x64) | 2026-12-14 12:59:54 |

<!-- /win10-ltsc2019-x64 -->

---

### *Windows Server 2019 x64 zh-Hans*

<!-- win-server2019-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [17763.9625.261209-1403.RS5_RELEASE_SVC_IM_SERVER_X64FRE_ZH-CN_601e46a5.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win-server2019-x64) | 2026-12-17 00:06:23 |

<!-- /win-server2019-x64 -->

---

### *Windows 10 LTSB 2016 x64 zh-Hans*

<!-- win10-ltsb2016-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [14393.9784.261209-1208.RS1_RELEASE_CLIENT_X64FRE_ZH-CN_19f09610.ISO](https://github.com/vaesn/win-iso-forge/releases/tag/win10-ltsb2016-x64) | 2026-12-14 13:11:19 |

<!-- /win10-ltsb2016-x64 -->

---

### *Windows 7 Ultimate SP1 x64 zh-Hans*

<!-- win7-ult-sp1-x64 -->

| ISO | Updated (UTC) |
|:---|:---|
| [cn-win7-ult-sp1-x64-UpdatePack7R2_f87938b0.iso](https://github.com/vaesn/win-iso-forge/releases/tag/win7-ult-sp1-x64) | 2026-11-12 05:33:16 |

<!-- /win7-ult-sp1-x64 -->

---

## 🚀 快速开始

### 方式一：下载现成 ISO（推荐）

1. 从上面的 [UPDATE](#-update) 区域点击目标版本 → 进入对应 Release
2. 下载 **全部** `.7z.001`、`.7z.002` … 分卷文件（缺一卷无法解压）
3. 用 7-Zip 解压首卷：

```bash
7z x 1904x.xxxx-xxxxxxxx.7z.001 -o./win10-22h2
```

4. 得到完整 ISO，可用于虚拟机安装、写入 U 盘或 PXE 部署

> 每个 Release 的 body 中已列出分卷清单、SHA256、文件大小和下载链接表。

### 方式二：手动触发重新构建

`workflow_dispatch` 允许手动运行任意下游 workflow：

1. 进入对应 workflow 页面（如 `build-win10-22h2-x64.yml`）
2. 点击 **Run workflow**
3. `release_tag` / `release_time` / `triggered_by` 均可留空（默认值即可）

适用于：上游补丁脚本没有新 Release，但希望用当前版本重新构建一次。

---

## ⚙️ 工作原理

```mermaid
flowchart LR
    subgraph Upstream["上游监控"]
        A["adavak/Win_ISO_Patching_Scripts<br/>补丁脚本仓库"]
    end

    subgraph Check["check-upstream.yml"]
        B["cron: 每 3 小时<br/>（周三~周六）"] --> C["比较上游 published_at<br/>与 README marker 时间"]
        C -->|"R > M"| D["updated = true"]
        C -->|"R ≤ M"| E["跳过"]
    end

    subgraph Trigger["trigger"]
        F["60s 间隔串行触发<br/>6 个下游 workflow"]
    end

    subgraph Downstream["6 × build-*.yml"]
        G["① Clone 补丁脚本"] --> H["② 下载基础 ISO<br/>（vaesn/win-iso-archive）"]
        H --> I["③ 注入 autounattend.xml<br/>运行 Start.cmd 集成补丁"]
        I --> J["④ 7z 分卷"]
        J --> K["⑤ 删旧 Release"]
        K --> L["⑥ 创建新 Release"]
        L --> M["⑦ 更新 README"]
    end

    A --> B
    D --> F
    F --> G
    L --> N["commit-marker<br/>写 synced-release 标记"]
    N -->|"下次 cron R ≤ M"| E
```

**一句话概括**：`check-upstream` 监控上游补丁脚本仓库的 Release；有新版本时，以 60 秒间隔串行触发 6 个下游构建；每个下游从固定源仓库 `vaesn/win-iso-archive` 下载对应基础 ISO，用最新补丁脚本集成补丁、分卷、发布 Release；全部下游触发成功后，才写入 marker 关闭本轮检测。

### 数据来源

| 角色 | 仓库 | 说明 |
|---|---|---|
| 补丁脚本（上游） | [`adavak/Win_ISO_Patching_Scripts`](https://github.com/adavak/Win_ISO_Patching_Scripts) | 自动检测更新，触发下游 |
| 基础 ISO（固定源） | [`vaesn/win-iso-archive`](https://github.com/vaesn/win-iso-archive) | `SRC_LAST_FILE_NAME` 稳定 |
| 产出 Release | 本仓库 `vaesn/win-iso-forge` | 6 个自动维护 tag + 手动维护的 `win7-ult-sp1-x64` |

---

## 🧩 工作流

| 文件 | 职责 | 触发方式 |
|---|---|---|
| `check-upstream.yml` | 监控上游、串行触发下游、写 marker、渲染 summary | cron（周三~周六每 3h）+ 手动 |
| `build-win10-22h2-x64.yml` | Windows 10 22H2 构建 | check-upstream 触发 / 手动 |
| `build-win10-ltsb2016-x64.yml` | Windows 10 LTSB 2016 构建 | 同上 |
| `build-win10-ltsc2019-x64.yml` | Windows 10 LTSC 2019 构建 | 同上 |
| `build-win10-ltsc2021-x64.yml` | Windows 10 LTSC 2021 构建 | 同上 |
| `build-win11-ltsc2024-x64.yml` | Windows 11 LTSC 2024 构建 | 同上 |
| `build-win-server2019-x64.yml` | Windows Server 2019 构建 | 同上 |

---

## 🔧 配置

### 下游 workflow 的环境变量

每个 `build-*.yml` 顶部定义：

| 变量 | 示例值 | 说明 |
|---|---|---|
| `TAG_NAME` | `win10-22h2-x64` | 下游 Release 的 tag |
| `SRC_TAG_NAME` | `win10-22h2-x64` | 源仓库（`vaesn/win-iso-archive`）中对应 Release 的 tag |
| `SRC_REPO` | `vaesn/win-iso-archive` | **固定源文件仓库** |
| `SRC_LAST_FILE_NAME` | `d4e92df7` | 基础 ISO 分卷文件名中的 hash 后缀 |
| `DIST_PATH` / `SPLIT_PATH` | `D:\dist` / `D:\split` | Windows runner 上的工作目录 |

> `SRC_LAST_FILE_NAME` 是基础 ISO 的 SHA256 后 8 位。由于源仓库固定不变，该值无需动态更新。

### 上游监控仓库

`check-upstream.yml` 的 `UPSTREAM_REPO` 默认为 `adavak/Win_ISO_Patching_Scripts`。

### W10UI.ini（补丁脚本配置）

位于仓库根目录的 `W10UI.ini` 控制补丁集成行为，常用选项：

| 配置 | 默认 | 说明 |
|---|---|---|
| `Net35` | 1 | 是否集成 .NET 3.5（0 = 跳过） |
| `wim2esd` | 1 | 是否转 install.esd 减小体积（0 = 保留 wim） |
| `netfx481` | 1 | 是否集成 .NET Framework 4.8.1 |
| `AutoStart` | 1 | 多版本镜像是否自动全选（0 = 手动选版本） |
| `nosuggapp` | 0 | 设为 1 可禁用第三方推荐应用 |
| `nosuggtip` | 0 | 设为 1 可禁用建议提示 |
| `oobebypass` | 0 | 设为 1 可禁用在线账户、启用本地账户 |

> 完整选项及含义见 [Win_ISO_Patching_Scripts](https://github.com/adavak/Win_ISO_Patching_Scripts/)。

---

## 🛡️ 可靠性设计

| 机制 | 行为 |
|---|---|
| **marker 后移** | 只有 6 个下游全部触发成功后才写 `synced-release` marker。`trigger` 失败 → marker 不写 → 下次 cron 自动重试 |
| **60s 串行触发** | 避免 6 个下游同时向 GitHub API / 各自 runner 打请求 |
| **单下游 3 次重试** | `gh workflow run` 瞬时失败（5xx / 网络抖动）自动退避重试 |
| **单点失败不阻断** | 某个下游触发失败后继续触发剩余下游，最后统一汇总失败列表 |
| **未跟踪 README 保护** | `git add README.md` + `git diff --cached --quiet`，避免 README 新建时 marker 无法提交 |
| **失败可见** | `summary` job 同时渲染 `trigger` 和 `commit-marker` 的状态；`gh workflow run` 的 stderr 完整打印 |

---

## ⚠️ 注意事项

- **基础 ISO 仓库固定**：`vaesn/win-iso-archive` ，`SRC_LAST_FILE_NAME` 是稳定的。如果未来基础 ISO 更新，需要同步更新 6 个下游 workflow 中的该值。
- **上游假设**：`check-upstream` 基于 `published_at` 判断更新。若上游改为"编辑旧 Release"方式发布（`published_at` 不变），需要改用 `updated_at`。
- **构建时长**：单个下游 `timeout-minutes: 300`，6 个下游串行触发总跨度约 5~6 分钟（不含各自实际构建时间）。
- **私有仓库额度**：如果本仓库为 private，每次 6 个下游全量构建可能消耗大量 Actions 分钟数（每个下游最多 300 分钟）。public 仓库不消耗额度。
- **自动刷新范围**：`UPDATE` 区中只有 6 个 `build-*.yml` 对应的 marker 由 `update-readme.ps1` 自动维护；`win7-ult-sp1-x64` 为手动维护。

---

## 💿 原始镜像

| Version | Original |
| :----------------------- | :----------------------------------------------------------- |
| Windows 10 LTSB 2016 x64 | [cn_windows_10_enterprise_2016_ltsb_x64_dvd_9060409.iso](https://ntriver.org/drive?cn_windows_10_enterprise_2016_ltsb_x64_dvd_9060409.iso) |
| Windows 10 LTSC 2019 x64 | [cn_windows_10_enterprise_ltsc_2019_x64_dvd_9c09ff24.iso](https://ntriver.org/drive?cn_windows_10_enterprise_ltsc_2019_x64_dvd_9c09ff24.iso) |
| Windows 10 LTSC 2021 x64 | [zh-cn_windows_10_enterprise_ltsc_2021_x64_dvd_033b7312.iso](https://ntriver.org/drive?zh-cn_windows_10_enterprise_ltsc_2021_x64_dvd_033b7312.iso) |
| Windows 11 LTSC 2024 x64 | [zh-cn_windows_11_enterprise_ltsc_2024_x64_dvd_cff9cd2d.iso](https://ntriver.org/drive?zh-cn_windows_11_enterprise_ltsc_2024_x64_dvd_cff9cd2d.iso) |
| Windows 11 26H2 x64 | [zh-cn_windows_11_business_editions_version_26h2_updated_nov_2026_x64_dvd_946c126d.iso](https://ntriver.org/drive?zh-cn_windows_11_business_editions_version_26h2_updated_nov_2026_x64_dvd_946c126d.iso) |
| Windows 10 22H2 x64 | [zh-cn_windows_10_business_editions_version_22h2_updated_oct_2025_x64_dvd_d4e92df7.iso](https://ntriver.org/drive?zh-cn_windows_10_business_editions_version_22h2_updated_oct_2025_x64_dvd_d4e92df7.iso) |
| Windows 7 Ultimate SP1 x64 | [cn_windows_7_ultimate_with_sp1_x64_dvd_u_677408.iso](https://ntriver.org/drive?cn_windows_7_ultimate_with_sp1_x64_dvd_u_677408.iso) |

> 尽量不要下载和使用原始ISO文件，最好使用集成更新后的ISO文件

---

## 🔗 相关工具链接

| Name | Link |
|:-----|:-----|
| Microsoft Activation Scripts | [massgrave.dev](https://massgrave.dev) |
| NTLite | [ntlite.com](https://ntlite.com) |
| Winhance | [winhance.net](https://winhance.net) |
| winutil | [christitustech/winutil](https://github.com/christitustech/winutil) |
| UUP dump | [uupdump.net](https://uupdump.net) |
| autounattend generator | [schneegans.de/windows/unattend-generator](https://schneegans.de/windows/unattend-generator) |
| Win_ISO_Patching_Scripts | [adavak/Win_ISO_Patching_Scripts](https://github.com/adavak/Win_ISO_Patching_Scripts) |
| ChangeWindows | [changewindows.org/platforms/pc](https://changewindows.org/platforms/pc) |
| uup-dump-build-and-get-windows-iso | [marcinmajsc/uup-dump-build-and-get-windows-iso](https://github.com/marcinmajsc/uup-dump-build-and-get-windows-iso) |
| Fido | [pbatard/Fido](https://github.com/pbatard/Fido) |
| Rufus | [pbatard/rufus](https://github.com/pbatard/rufus) |
| Ventoy | [ventoy/Ventoy](https://github.com/ventoy/Ventoy) |
| supermium | [win32ss/supermium](https://github.com/win32ss/supermium) |
| NTriver.org | [ntriver.org](https://ntriver.org/) |
| files.rg-adguard.net | [files.rg-adguard.net](https://files.rg-adguard.net/) |

---

## 🙏 致谢

| 项目 | 用途 |
|---|---|
| [adavak/Win_ISO_Patching_Scripts](https://github.com/adavak/Win_ISO_Patching_Scripts) | 下载微软官方补丁、集成到 ISO |
| [vaesn/win-iso-archive](https://github.com/vaesn/win-iso-archive) | 基础 ISO 存档（固定源） |
| [7-Zip](https://www.7-zip.org) | 分卷压缩 |
| [wimlib](https://wimlib.net) | WIM 镜像处理 |
| [softprops/action-gh-release](https://github.com/softprops/action-gh-release) | Release 发布 |
| [oscdimg](https://github.com/officialmofabs/oscdimg/) | Oscdimg 命令行工具 |