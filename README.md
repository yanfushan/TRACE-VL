# TRACE-VL

**Multimodal English Essay Scoring and Contextual Annotation**

> **Code will be released soon.**
>
> **代码即将发布。**

## Overview

TRACE-VL is a vision-language framework for assessing English essays from task images and essay text. It organizes evaluation into three task branches:

- **Error correction (e):** identifies language errors and proposes minimal corrections.
- **Contextual phrase refinement (r):** considers corrected expressions in context and offers optional improvements while distinguishing valid wording from actual errors.
- **Rubric scoring (s):** evaluates the original essay using the rubric, visual context, and information from the correction and refinement branches.

Task-conditioned joint attention controls information exchange between the three branches. The framework connects scores with text-anchored corrections and contextual suggestions.

## 项目简介

本项目研究多模态英语作文评分与语境化批注。模型结合题图和作文文本，通过纠错、语境短语优化和量规评分三个分支，输出分数、必要纠错与可选表达建议。评分以原稿为依据，并综合前两个分支提供的信息。

## Release status / 发布状态

This repository currently provides a project overview. The implementation and usage instructions will be added with the code release.

当前仓库用于项目介绍。代码即将发布，使用说明将在代码发布时一并补充。
