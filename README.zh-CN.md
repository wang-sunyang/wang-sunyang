<div align="center">

<img src="https://avatars.githubusercontent.com/u/223229607?v=4&s=200" width="110" alt="王孙阳" />

<sub>**简体中文** &nbsp;·&nbsp; [English](README.md)</sub>

</div>

---

# 王孙阳 · Wang Sunyang

**独立开发者 · 原生 Android · 不套壳、不堆依赖**

一个人做完产品、开发、测试、发布。笃信「少一层抽象，就少一类 bug」。

[![个人网站](https://img.shields.io/badge/%E4%B8%AA%E4%BA%BA%E7%BD%91%E7%AB%99-yangyang2857--rgb.github.io-2ea44f?logo=githubpages&logoColor=white)](https://wang-sunyang.github.io/)
[![Location](https://img.shields.io/badge/%E6%B9%96%E5%8C%97%C2%B7%E8%8D%86%E5%B7%9E-China-1f6feb?logo=googlemaps&logoColor=white)](#)
[![Followers](https://img.shields.io/github/followers/wang-sunyang?label=%E5%85%B3%E6%B3%A8%E8%80%85&color=8957e5)](https://github.com/wang-sunyang?tab=followers)
[![Profile views](https://komarev.com/ghpvc/?username=wang-sunyang&label=%E4%B8%BB%E9%A1%B5%E8%AE%BF%E9%97%AE&color=3DDC84&style=flat)](https://github.com/wang-sunyang)

## 关于我

| | |
| --- | --- |
| **身份** | 中职在读，同时是一人成军的独立开发者：产品、编码、测试、发版全流程自己跑 |
| **技术取向** | 原生实现优先。能用平台 API 就不引框架，能用系统工具链就不上构建系统 |
| **在做的事** | 一个绕开 Gradle/AGP 的 Android 构建链、一套给 AI Agent 调用加闸门的 SDK、一个只审计不删除的磁盘体检 CLI、一个零依赖的个人站点，以及一个纯 NumPy 从零手写的 GPT |
| **相信的事** | 依赖越少，出问题的面越小；可复现的构建比聪明的构建更值钱 |

## 在做的项目

### 拾光 OneStar

> 不用 Gradle、不用 AGP 的原生 Android 构建实验：`aapt2` + `javac` + `d8` + `apksigner` + `zig cc`，一条 `build.sh` 走完全程。

[![Repo](https://img.shields.io/badge/repo-onestar-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/onestar)
[![build](https://img.shields.io/github/actions/workflow/status/wang-sunyang/onestar/android.yml?branch=main&label=build&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/onestar/actions/workflows/android.yml)
[![regression](https://img.shields.io/github/actions/workflow/status/wang-sunyang/onestar/regression.yml?branch=main&label=regression&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/onestar/actions/workflows/regression.yml)
[![Release](https://img.shields.io/github/v/release/wang-sunyang/onestar?label=release&color=3DDC84)](https://github.com/wang-sunyang/onestar/releases)
[![License](https://img.shields.io/github/license/wang-sunyang/onestar?label=license&color=2ea44f)](https://github.com/wang-sunyang/onestar/blob/main/LICENSE)

- 支持 **Android 5.0+（API 21）**，i18n 覆盖 **15 种语言**
- JNI 部分用 `zig cc` 交叉编译，不依赖 NDK 的 Gradle 封装
- 无 Gradle 缓存、无 daemon，构建时间可预期

### AppFunction Guard

> Android 16 让 AI Agent 能直接调用你 App 里的函数。这个项目补上平台没给的门卫、门铃和访客记录。

[![Repo](https://img.shields.io/badge/repo-appfunction--guard-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/appfunction-guard)
[![build](https://img.shields.io/github/actions/workflow/status/wang-sunyang/appfunction-guard/build.yml?branch=main&label=build&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/appfunction-guard/actions/workflows/build.yml)
[![publish](https://img.shields.io/github/actions/workflow/status/wang-sunyang/appfunction-guard/publish-central.yml?branch=main&label=publish&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/appfunction-guard/actions/workflows/publish-central.yml)
[![License](https://img.shields.io/github/license/wang-sunyang/appfunction-guard?label=license&color=2ea44f)](https://github.com/wang-sunyang/appfunction-guard/blob/main/LICENSE)
[![Status](https://img.shields.io/badge/status-alpha-orange)](#)

- 面向 `AppFunctions` 的**逐函数级**调用管控：授权、限流、审计一条链
- Kotlin 2.2 实现，`minSdk 26`，MIT 协议

### wang-sunyang.github.io

> 纯手写 HTML / CSS / JavaScript 的个人站点：没有框架、没有构建、没有第三方依赖，改完文件 `git push` 就发布。

[![Site](https://img.shields.io/badge/website-online-2ea44f?logo=githubpages&logoColor=white)](https://wang-sunyang.github.io/)
[![pages](https://img.shields.io/github/actions/workflow/status/wang-sunyang/wang-sunyang.github.io/pages/pages-build-deployment?branch=main&label=pages&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/wang-sunyang.github.io/actions)
[![Repo](https://img.shields.io/badge/repo-yangyang2857--rgb.github.io-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/wang-sunyang.github.io)

- `dependencies: 0`，托管在 GitHub Pages
- 单页长滚动 + 深浅色主题，浏览器兼容与降级全部手写

### moltdisk · 蜕冗

> 磁盘里最占地方的，往往是能由源码重建的构建产物。这个工具把它们找出来、算清体积、给出「凭什么可删」的证据，然后停手 —— 它不删任何东西。

[![Repo](https://img.shields.io/badge/repo-moltdisk-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/moltdisk)
[![ci](https://img.shields.io/github/actions/workflow/status/wang-sunyang/moltdisk/ci.yml?branch=main&label=ci&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/moltdisk/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/wang-sunyang/moltdisk?label=release&color=DEA584)](https://github.com/wang-sunyang/moltdisk/releases)
[![License](https://img.shields.io/github/license/wang-sunyang/moltdisk?label=license&color=2ea44f)](https://github.com/wang-sunyang/moltdisk/blob/main/LICENSE)

- 扫 `node_modules` / `target` / `dist` / `venv` / `Pods` 与常见缓存，按体积排序并说明判定依据
- Rust 2021，MSRV 1.80；没有删除模块，没有 `remove_dir_all`，`-y` 是硬报错

### Marvis · Persona Spec

> 一份可以被程序检查的人格规范：设定书回答「她是谁」，这份东西回答「此刻该说哪一句」。

[![Repo](https://img.shields.io/badge/repo-marvis--persona--spec-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/marvis-persona-spec)
[![lint](https://img.shields.io/github/actions/workflow/status/wang-sunyang/marvis-persona-spec/persona-lint.yml?branch=main&label=lint&logo=githubactions&logoColor=white)](https://github.com/wang-sunyang/marvis-persona-spec/actions/workflows/persona-lint.yml)
[![License](https://img.shields.io/github/license/wang-sunyang/marvis-persona-spec?label=license&color=2ea44f)](https://github.com/wang-sunyang/marvis-persona-spec/blob/main/LICENSE)

- 30 格台词位、20 条禁句、可运行的 lint 脚本与 10 条基准测试，附 Fault Bloom 视觉系统
- CI 两段式接入：先出灰阶报告不阻塞，存量清零后再开门禁

### 几望 Gibbous

> 一个纯 NumPy 从零手写的最小 GPT——不用 PyTorch、不用 autograd、不用 `transformers`。前向与反向全部手推，再用中心差分数值梯度逐个核对。将满未满，所以叫几望。

[![Repo](https://img.shields.io/badge/repo-gibbous-1f6feb?logo=github&logoColor=white)](https://github.com/wang-sunyang/gibbous)
[![License](https://img.shields.io/github/license/wang-sunyang/gibbous?label=license&color=2ea44f)](https://github.com/wang-sunyang/gibbous/blob/master/LICENSE)
[![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)](https://github.com/wang-sunyang/gibbous)

- 0.47M 参数字符级 Transformer：RMSNorm + RoPE + SwiGLU，梯度全部手推
- 梯度检查误差 1.33e-4（门槛 < 1e-3）；是一份「我确实从零写通一次」的证据，不是一个能用的模型

## 技术栈

<div align="center">

**语言**

![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/-Shell-4EAA25?logo=gnubash&logoColor=white)
![HTML5](https://img.shields.io/badge/-HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/-CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)

**平台与工具链**

![Android](https://img.shields.io/badge/-Android-3DDC84?logo=android&logoColor=white)
![aapt2](https://img.shields.io/badge/-aapt2-8957e5)
![d8](https://img.shields.io/badge/-d8-8957e5)
![apksigner](https://img.shields.io/badge/-apksigner-8957e5)
![JNI](https://img.shields.io/badge/-JNI-1f6feb)
![zig cc](https://img.shields.io/badge/-zig%20cc-F7A41D?logo=zig&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/-GitHub%20Pages-2ea44f?logo=githubpages&logoColor=white)

</div>

## 一些数字

<div align="center">

![Streak](https://streak-stats.demolab.com?user=wang-sunyang&theme=github-dark&hide_border=true&locale=zh_Hans)

</div>

| 仓库 | 语言 | 最新版本 | 最近提交 |
| --- | --- | --- | --- |
| [onestar](https://github.com/wang-sunyang/onestar) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/onestar) | ![release](https://img.shields.io/github/v/release/wang-sunyang/onestar) | ![last](https://img.shields.io/github/last-commit/wang-sunyang/onestar) |
| [appfunction-guard](https://github.com/wang-sunyang/appfunction-guard) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/appfunction-guard) | — | ![last](https://img.shields.io/github/last-commit/wang-sunyang/appfunction-guard) |
| [wang-sunyang.github.io](https://github.com/wang-sunyang/wang-sunyang.github.io) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/wang-sunyang.github.io) | — | ![last](https://img.shields.io/github/last-commit/wang-sunyang/wang-sunyang.github.io) |
| [moltdisk](https://github.com/wang-sunyang/moltdisk) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/moltdisk) | ![release](https://img.shields.io/github/v/release/wang-sunyang/moltdisk) | ![last](https://img.shields.io/github/last-commit/wang-sunyang/moltdisk) |
| [marvis-persona-spec](https://github.com/wang-sunyang/marvis-persona-spec) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/marvis-persona-spec) | — | ![last](https://img.shields.io/github/last-commit/wang-sunyang/marvis-persona-spec) |
| [gibbous](https://github.com/wang-sunyang/gibbous) | ![lang](https://img.shields.io/github/languages/top/wang-sunyang/gibbous) | — | ![last](https://img.shields.io/github/last-commit/wang-sunyang/gibbous) |

### 工作流状态

| 仓库 | 工作流 | 状态 |
| --- | --- | --- |
| onestar | `android.yml` | ![build](https://img.shields.io/github/actions/workflow/status/wang-sunyang/onestar/android.yml?branch=main&label=%E7%8A%B6%E6%80%81) |
| onestar | `regression.yml` | ![regression](https://img.shields.io/github/actions/workflow/status/wang-sunyang/onestar/regression.yml?branch=main&label=%E7%8A%B6%E6%80%81) |
| appfunction-guard | `build.yml` | ![build](https://img.shields.io/github/actions/workflow/status/wang-sunyang/appfunction-guard/build.yml?branch=main&label=%E7%8A%B6%E6%80%81) |
| appfunction-guard | `publish-central.yml` | ![publish](https://img.shields.io/github/actions/workflow/status/wang-sunyang/appfunction-guard/publish-central.yml?branch=main&label=%E7%8A%B6%E6%80%81) |
| wang-sunyang.github.io | `pages-build-deployment` | ![pages](https://img.shields.io/github/actions/workflow/status/wang-sunyang/wang-sunyang.github.io/pages/pages-build-deployment?branch=main&label=%E7%8A%B6%E6%80%81) |
| moltdisk | `ci.yml` | ![ci](https://img.shields.io/github/actions/workflow/status/wang-sunyang/moltdisk/ci.yml?branch=main&label=%E7%8A%B6%E6%80%81) |
| marvis-persona-spec | `persona-lint.yml` | ![lint](https://img.shields.io/github/actions/workflow/status/wang-sunyang/marvis-persona-spec/persona-lint.yml?branch=main&label=%E7%8A%B6%E6%80%81) |

## 联系

- 个人网站：<https://wang-sunyang.github.io/>
- 工作室：[长夜拾星 · Nightglean Studio](https://github.com/nightglean)
- 有问题或想法：直接在对应仓库开 Issue，比邮件更快

<div align="center">

<sub>少一层抽象，就少一类 bug。</sub>

</div>
