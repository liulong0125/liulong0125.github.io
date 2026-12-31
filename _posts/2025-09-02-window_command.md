---
layout: post
title: windows 常用命令
categories: [windows]
tags: [常用命令]
---

本文主要介绍常用的 ``shell`` 命令。

# windows 常用命令
+ [服务](#服务)
+ [硬件版本](#硬件版本)
+ [分区表&引导方式](#分区表&引导方式)
+ [定时任务](#定时任务)


## 服务
1. ``win + r`` 后输入 ``services.msc`` 打开服务面板。
2. ``win + r`` 后输入 ``net start Spooler`` 启动打印机服务。





## 硬件版本
1. `win + r` 后输入 `msinfo32` 查看电脑硬件、系统版本、BIOS、驱动、启动模式等综合信息。




## 分区表&引导方式
1. 分区表查看: `diskpart` -> `list disk` -> `exit`，如果 `Gpt` 列有 "*" 号表示当前磁盘使用的 `GPT` 分区表，否则就是 `MBR` 分区表（不是磁盘文件系统格式）。
2. 引导方式查看:  `1`，`path` 项是 `\EFI\Microsoft\Boot\bootmgfw.efi` 表示使用的 UEFI 启动引导方式；如果 `path` 项是 `\Windows\Boot Manager` 或 `\bootmgr` 表示是 `Legacy/BIOS` 启动引导方式。

+ `GPT` 分区表通常和 `UEFI` 类型的启动引导方式搭配。
+ `MBR` 分区表通常和 `Legacy/BIOS` 类型的启动引导方式搭配。
+ U盘启动盘支持制作双模式引导。
  - 如果只装 Win10/11：选 **GPT + UEFI**。
  - 如果只装 Win7：选 **MBR + Legacy/BIOS**。
  - 如果想兼容两种：需要使用支持双引导的镜像或工具，并且确认镜像本身包含 UEFI 和 Legacy 引导文件。



## 定时任务
1. ``win + r`` 后输入 ``shutdown /s /f /t 3600`` 1小时候关闭电脑。
> + ``\s`` 关机。
+ ``\f`` 强制正在运行的应用程序关闭，不进行前台警告。
+ ``/t`` 多少秒后关闭。
+ **<font color=red>注：</font>**通过运行 ``shutdown /a`` 取消关机计划。