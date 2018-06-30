## 简介

博客与之前的专题都是基于`hexo`，所以相关文件结构与用法可以查看这篇[使用 Hexo 构建专题](http://note.youdao.com/share/?id=2b5b8b048c03722440f10529cd51e8a0&type=notebook#/9A1BD88E258E4B7783FED033B378213A)（请在新窗口中打开）。

[团队博客仓库地址](https://github.com/99team/99team.github.io)

## 一、Fork 项目

到仓库地址如图点击`Fork`按钮，成功后就会将项目 fork 一份到自己的仓库。

![image](http://note.youdao.com/yws/public/resource/c55f4575443ed16f684e6d25e5093522/xmlnote/898C33E37C04401D9363B7C42684022C/28176)

## 二、写文章

将项目`clone`到本地，编辑成功后再`push`到自己的仓库中。

**说明：默认就是 clone dev 分支，提交时也仅需要提交 dev 分支 `git push origin dev`**

![image](http://note.youdao.com/yws/public/resource/c55f4575443ed16f684e6d25e5093522/xmlnote/A99ABC41D36543E6AE3155F34DA8BCE8/28178)

**特别注意**

文章类的 Markdown 都支持 `Front-matter` 用来保存文章的一些特定数据，我们要求添加标题、时间、分类、姓名。（标题与时间可以通过新建文章命令时自动生成 `hexo new "a new post name"`，当然也可以按以下的时间格式自己手动添加）

分类可选：Web开发、移动开发、Node.js、工具&平台、优秀译文（不明白可以问各自组长）

```
title: 文章标题
date: 2016-11-11 14:27:20
categories: Web 开发
author: 姓名
---

## 文章目录

> 这里是具体文章内容
```

## 三、提交 Pull request

写好文章后提交到自己的 git 仓库，然后点击 `pull request`。

![image](http://note.youdao.com/yws/public/resource/c55f4575443ed16f684e6d25e5093522/xmlnote/BD3ED38D27C84B5C8E4F473B04AD450A/28180)

这里会跳转到比较页面，在这里可以查看提交前更新了哪些文件，比如这里我添加了一个 markdown 文件。确认无误后点击 `Create pull request` 即可向原项目提交合并请求。

![image](http://note.youdao.com/yws/public/resource/c55f4575443ed16f684e6d25e5093522/xmlnote/6D0D0DD210794E1185CF6EFD9E8FA9AB/28182)

如果没有意外，有权限的人会收到合并请求，查看无误后同意即可自动构建，大约 2~5 分钟左右就可以看到更新后的[团队博客](https://99team.github.io/)。