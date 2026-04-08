# IASmating 使用说明文档

## 1. 软件简介

**IASmating** 是一个面向动物育种选配场景的命令行工具，可用于：

- 系谱文件检查
- 个体近交系数计算
- 公母候选组合未来后代近交系数预测
- 在共同祖先约束和后代近交阈值约束下生成选配方案
- 输出候选组合报告和汇总统计

软件适合与 Shiny 前端结合，构建在线育种选配分析平台。

---

## 2. 核心功能

### 2.1 系谱检查

用于检查系谱数据质量，包括：

- 重复 ID
- 父母缺失
- 自身为父或母
- 父母不在系谱中
- 系谱是否存在循环或异常依赖

对应参数：

```bash
--check-pedigree
```

### 2.2 个体近交系数计算

用于计算**系谱中已有个体**的近交系数。

对应参数：

```bash
--inbreeding
```

### 2.3 公母组合后代近交系数计算

用于计算候选公母所有组合未来后代的预测近交系数。

对应参数：

```bash
--inbreeding --offspring
```

说明：

- 这里计算的是“未来后代”的预测近交系数
- 后代不需要已经存在于系谱中
- 只要公母个体在系谱中，即可计算

### 2.4 选配方案生成

用于在指定配比下生成公母配对方案。

筛选顺序为：

1. 按输入顺序和配比向下扫描
2. 先检查前 N 代是否存在共同祖先
3. 若无共同祖先，再计算该配对未来后代近交系数
4. 若后代近交系数不超过阈值，则该配对通过

默认最大允许后代近交系数：

```text
0.0625
```

对应参数：

```bash
--mating
```

---

## 3. 输入文件格式

### 3.1 系谱文件

格式：3 列

```text
id sire dam
```

示例：

```text
A1 0 0
A2 0 0
A3 A1 A2
A4 A1 A2
A5 A3 A4
```

说明：

- 支持空格或制表符分隔
- `0`、`NA`、空值可视为未知父母
- 文件首行如为表头，会自动识别并跳过

### 3.2 公畜文件

格式：每行一个 ID

```text
S1
S2
S3
```

### 3.3 母畜文件

格式：每行一个 ID

```text
D1
D2
D3
```

---

## 4. 输出文件说明

### 4.1 系谱检查模式

输出：

- `*_check_pedigree_report.txt`
- `*_check_pedigree_issues.txt`

### 4.2 个体近交系数模式

输出：

- `*_individual_inbreeding.txt`

如启用 `--build-ainv`，还会输出：

- `*.inv.bin`
- `*.inv.id`

### 4.3 后代近交系数模式

输出：

- `*_offspring_inbreeding.txt`

如启用 `--build-ainv`，还会输出：

- `*.inv.bin`
- `*.inv.id`

### 4.4 选配模式

输出：

- `*_pairs.txt`
- `*_selected_progeny_inbreeding.txt`
- `*_individual_inbreeding.txt`
- `*.inv.bin`
- `*.inv.id`

如启用扩展参数，还会输出：

- `*_all_pairs_report.txt`
- `*_summary.txt`

---

## 5. 命令行参数说明

### 5.1 模式参数

| 参数 | 含义 |
|---|---|
| `--check-pedigree` | 只检查系谱文件 |
| `--inbreeding` | 计算近交系数 |
| `--offspring` | 在 `--inbreeding` 下，计算公母所有组合后代近交系数 |
| `--mating` | 执行选配 |

说明：

- `--mating` 与 `--inbreeding` 互斥
- `--offspring` 只能与 `--inbreeding` 同时使用

### 5.2 输入输出参数

| 参数 | 含义 |
|---|---|
| `--pedigree FILE` | 系谱文件 |
| `--sires FILE` | 公畜文件 |
| `--dams FILE` | 母畜文件 |
| `--output PREFIX` | 输出前缀 |

### 5.3 选配相关参数

| 参数 | 含义 | 默认值 |
|---|---|---|
| `--ratio 1:N` | 公母配比 | `1:4` |
| `--generations INT` | 检查共同祖先代数 | `2` |
| `--max_inbreeding FLOAT` | 最大允许后代近交系数 | `0.0625` |

### 5.4 扩展输出参数

| 参数 | 含义 |
|---|---|
| `--build-ainv` | 同时构建 A 逆矩阵 |
| `--all-pairs-report` | 输出所有候选组合报告 |
| `--summary` | 输出汇总统计 |
| `--help` | 显示帮助信息 |

---

## 6. 运行示例

### 6.1 系谱检查

```bash
./IASmating --check-pedigree \
  --pedigree ped.txt \
  --output out
```

### 6.2 计算个体近交系数

```bash
./IASmating --inbreeding \
  --pedigree ped.txt \
  --output out
```

### 6.3 计算个体近交系数并构建 A 逆

```bash
./IASmating --inbreeding \
  --pedigree ped.txt \
  --output out \
  --build-ainv
```

### 6.4 计算所有公母组合后代近交系数

```bash
./IASmating --inbreeding --offspring \
  --pedigree ped.txt \
  --sires sire.id \
  --dams dam.id \
  --output out
```

### 6.5 生成选配方案

```bash
./IASmating --mating \
  --pedigree ped.txt \
  --sires sire.id \
  --dams dam.id \
  --output out \
  --ratio 1:4 \
  --generations 2 \
  --max_inbreeding 0.0625
```

### 6.6 生成选配方案并输出全部候选组合报告和 summary

```bash
./IASmating --mating \
  --pedigree ped.txt \
  --sires sire.id \
  --dams dam.id \
  --output out \
  --ratio 1:4 \
  --generations 2 \
  --max_inbreeding 0.0625 \
  --all-pairs-report \
  --summary
```

---

## 7. 算法说明

### 7.1 个体近交系数

个体近交系数用于描述某个体双亲之间的遗传相关程度。

软件中使用基于系谱关系递推的方法计算个体近交系数，满足：

\[
F_i = A_{ii} - 1 = 0.5 A_{s_i d_i}
\]

其中：

- \(F_i\)：个体 \(i\) 的近交系数
- \(A_{ii}\)：个体 \(i\) 在加性关系矩阵 \(A\) 中的对角元素
- \(s_i, d_i\)：个体 \(i\) 的父母

### 7.2 后代预测近交系数

对于候选公母组合 \((s, d)\)，未来后代近交系数计算为：

\[
F_{offspring} = \frac{A_{sd}}{2}
\]

说明：

- 这里计算的是“假想后代”的近交系数
- 后代无需已经出生或写入系谱
- 只需父母个体存在于系谱中即可

### 7.3 选配逻辑

选配模块中，对每一对候选公母按以下顺序筛选：

1. 检查前 `--generations` 代内是否存在共同祖先
2. 若存在共同祖先，则该组合过滤
3. 若无共同祖先，则进一步计算未来后代近交系数
4. 若后代近交系数超过 `--max_inbreeding`，则过滤
5. 满足条件者进入最终配对结果

---

## 8. 常见问题

### 8.1 为什么已有个体近交系数和后代近交系数不是一回事？

因为：

- 个体近交系数是针对**系谱中已经存在的个体**
- 后代近交系数是针对**候选公母未来子代**

即使一个公畜和一个母畜自身近交系数都不高，它们之间的后代近交系数仍可能较高。

### 8.2 为什么后代不在系谱里也能算？

因为后代近交系数只依赖于父母间的关系系数：

\[
F_{offspring} = A_{sd}/2
\]

只要父母在系谱中，就可以计算假想子代的近交系数。

### 8.3 `--inbreeding` 下为什么不能直接传 `--sires --dams`？

普通 `--inbreeding` 模式只计算已有个体近交系数。若需计算公母组合后代近交系数，必须显式使用：

```bash
--inbreeding --offspring
```

---

## 9. Shiny 在线平台部署建议

推荐采用：

- **Shiny** 作为前端页面
- **IASmating 命令行程序** 作为后端计算核心

### 推荐目录结构

```text
app.R
IASmating
```

Linux 服务器上请确保程序具有执行权限：

```bash
chmod +x IASmating
```

Shiny 中通过 `system2()` 调用示例：

```r
system2("./IASmating", args = args, stdout = TRUE, stderr = TRUE)
```

建议网站提供以下页面：

- 主页面
- 在线运行页面
- 下载页面

---

## 10. 后续可扩展功能建议

建议后续逐步加入：

- `--check-pedigree --strict-check`
- `--dam-max-use`
- `--order low_inbreeding_first`
- `--forbid-pairs`
- `--prefer-pairs`
- ZIP 打包下载
- 结果可视化与统计图

---

## 11. 联系与备注

本说明文档适用于当前 IASmating 命令行与 Shiny 在线版框架。若后续参数、输出文件名或算法实现有更新，请同步更新本说明文档。
