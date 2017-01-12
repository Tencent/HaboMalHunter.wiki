# HaboMalHunter -- 哈勃分析系统Linux开源版介绍
## 一、简介
HaboMalHunter是哈勃分析系统 (https://habo.qq.com) 的开源子项目，用于Linux平台下进行自动化分析、文件安全性检测的开源工具。使用该工具能够帮助安全分析人员简洁高效的获取恶意样本的静态和动态行为特征。分析报告中提供了进程、文件、网络和系统调用等关键信息，并且工具使用了内存分析等高级分析技术用于对抗Rootkit。

秉承着Linux开源精神，HaboMalHunter在github.com上隆重开源了。本文将介绍哈勃分析系统Linux开源版的情况，欢迎大家参与这份开源的使命。

项目地址：[https://github.com/Tencent/HaboMalHunter](https://github.com/Tencent/HaboMalHunter)

## 二、哈勃分析系统介绍

哈勃分析系统 (https://habo.qq.com) 是一套基于行为分析进行文件安全检测的系统，根据文件在沙箱中运行后的各类动态行为，自动对文件进行安全检测，对于需要人工分析文件行为的场合也大有帮助。官网支持多种平台上的文件格式(例如PE, APK, ELF, JS, VBS 和 Zip, RAR等压缩格式), 目前开源代码包括了哈勃分析系统中针对Linux平台上的恶意样本自动化分析功能。

