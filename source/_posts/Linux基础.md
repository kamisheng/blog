---
title: Linux基础
date: 2026-04-14 14:39:20
tags: Linux
categories: 技术          # 分类
description: Linux操作基础知识  # 描述
cover: /images/linux-cover.png     # 封面图
---




---

- ### 项目结构

  ```
  /                          根目录，所有目录起点
  ├── bin        【核心命令】开机必须的基础命令 ls、cp、cat
  ├── sbin       【管理员核心命令】root用，reboot、fdisk
  ├── boot       【开机引导】内核、grub引导文件，不要乱改
  ├── dev        【设备文件】硬盘、网卡、串口，一切硬件抽象成文件
  ├── etc        【全局配置】系统、服务配置，nginx、mysql、ssh配置都在这里
  ├── home       【普通用户家目录 ✅放备忘录首选】
  │   └── ubuntu  你的用户目录，简写 ~
  ├── root       【root超级用户的家目录】不是/home下面
  ├── lib / lib64 【系统核心库】底层依赖库
  ├── media      【自动挂载】U盘、光盘自动挂载点
  ├── mnt        【手动挂载】自己挂载硬盘、远程盘
  ├── opt        【第三方商业软件】打包软件，比如部分数据库
  ├── proc       【虚拟目录，内存里】进程、cpu、内存实时信息，不占硬盘
  ├── sys        【虚拟目录】内核、硬件参数
  ├── tmp        【临时文件 ⚠️重启会清空】临时草稿别放重要笔记
  ├── usr        【系统软件资源，相当于Windows Program Files】
  │   ├── bin     大部分应用命令
  │   ├── sbin
  │   ├── local   自己编译安装的软件（推荐放这里）
  │   ├── share   文档、字体、资源
  └── var        【可变数据】会不断变化的文件
      ├── log     系统日志（druid、spring报错日志就在这）
      ├── lib     数据库、服务持久数据
      ├── tmp     临时文件，比/tmp存活久一点
  ```

  ### ## 虚拟终端（tty）

  - `Ctrl + Alt + F1 ~ F6`：前两个图形化，后四个纯文本终端
  - 查看当前终端：`tty`
  - 中断操作：`Ctrl + C`

  ## 系统管理

  ### 传统 init 运行级别

  - `init 0`：关机
  - `init 6`：重启
  - `init 3`：纯命令行
  - `init 5`：图形界面
  - `runlevel`：查看运行级别

  ### systemctl

  - `systemctl reboot`：重启
  - `systemctl poweroff`：关机
  - `systemctl hibernate`：休眠
  - `systemctl isolate runlevel3.target`：切换多用户命令行
  - `systemctl isolate runlevel5.target`：切换图形界面

  ### 用户操作

  - `sudo adduser 用户名`：新建用户
  - `su - 用户名`：切换用户

  ## nano 编辑器快捷键

  - `Ctrl + O`：保存，回车确认
  - `Ctrl + X`：退出
  - `Ctrl + W`：搜索
  - `Ctrl + K`：剪切当前行
  - `Ctrl + U`：粘贴
  - `Ctrl + A`：跳到行首
  - `Ctrl + E`：跳到行尾
  - `Alt + Shift + 3`：显示行号

  ## 常用命令

  ### pwd

  - 作用：查看当前工作目录

  ### ls

  - 作用：列出目录内容
  - `ls -l`：长格式（权限、属主、大小、时间）
  - `ls -a`：显示隐藏文件
  - `ls -lh`：人性化单位展示大小（推荐）
  - `ls -t`：按修改时间排序，新的在前
  - `ls -tr`：时间倒序，旧的在前
  - `ls -R`：递归列出子目录
  - 常用组合：`ls -alth`

  ### cd

  - 作用：切换工作目录
  - 语法：`cd [dirName]`

  说明

  - `~`：用户 home 目录
  - `.`：当前目录
  - `..`：上级目录

  ### cat

  - 作用：输出文件全部内容
  - 语法：`cat [-n] fileName`

  说明

  - `-n`：输出带行号
  - `cat /etc/profile`：查看文件
  - `cat -n /etc/profile`：查看文件 + 行号

  ### more

  - 作用：分页查看文件
  - 语法：`more fileName`

  说明

  - 回车：下一行
  - 空格：下一屏
  - `b`：返回上一屏
  - `q` / `Ctrl + C`：退出
  - `more /etc/profile`：分页查看示例

  ### tail

  - 作用：查看文件末尾（日志常用）
  - 语法：`tail [-f] [-n 行数] fileName`

  说明

  - 默认输出最后 10 行
  - `-f`：实时跟踪新增内容（监控日志）
  - `tail /etc/profile`：末尾 10 行
  - `tail -20 /etc/profile`：末尾 20 行
  - `tail -f /kyle/blog.log`：实时监控日志

  ### mkdir

  - 作用：创建目录
  - 语法：`mkdir [-p] dirName`

  说明

  - `-p`：递归创建多级目录，父目录不存在自动创建
  - `mkdir linuxCast`：创建单级目录
  - `mkdir -p linuxCast/test`：递归创建目录

  ### rmdir

  - 作用：删除空目录
  - 语法：`rmdir [-p] dirName`

  说明

  - `-p`：子目录删除后父目录为空则一并删除
  - 仅能删除空目录
  - `rmdir linuxCast`：删除空目录
  - `rmdir -p linuxCast/test`：级联删除

  ### rm

  - 作用：删除文件 / 目录
  - 语法：`rm [-rf] name`

  说明

  - `-r`：递归删除目录及内部
  - `-f`：强制删除，不提示
  - 支持通配符 `*`

  风险提醒

  - `rm -rf /` 极度危险，严禁随意执行！
