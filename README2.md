# SWE-bench 评估流程详解

本文档详细介绍 SWE-bench 的评估流程，包括如何指定推理模型、API 标准、测试运行流程以及配置信息来源。

## 目录

- [1. 评估时指定推理模型](#1-评估时指定推理模型)
- [2. 推理 API 标准](#2-推理-api-标准)
- [3. 模型预测结果测试流程](#3-模型预测结果测试流程)
- [4. 配置信息来源](#4-配置信息来源)

---

## 1. 评估时指定推理模型

SWE-bench 的评估流程分为两个阶段：**推理（Inference）** 和 **评估（Evaluation）**。

### 1.1 推理阶段 - 生成预测

在推理阶段通过 `--model_name_or_path` 参数指定模型：

**使用 API 模型（Claude/GPT）：**

```bash
python -m swebench.inference.run_api \
    --dataset_name_or_path princeton-nlp/SWE-bench_Lite \
    --model_name_or_path claude-3-opus-20240229 \
    --output_dir ./predictions
```

支持的模型包括：
- **Claude**: `claude-instant-1`, `claude-2`, `claude-3-opus-20240229`, `claude-3-sonnet-20240229`, `claude-3-haiku-20240307`
- **GPT**: `gpt-3.5-turbo-16k-0613`, `gpt-4-0613`, `gpt-4-0125-preview` 等

**使用本地 Llama 模型：**

```bash
python -m swebench.inference.run_llama \
    --model_name_or_path princeton-nlp/SWE-Llama-13b \
    --dataset_path princeton-nlp/SWE-bench_oracle \
    --output_dir ./predictions
```

### 1.2 评估阶段 - 验证预测

评估阶段从预测文件中读取模型名称：

```bash
python -m swebench.harness.run_evaluation \
    --dataset_name princeton-nlp/SWE-bench_Lite \
    --predictions_path ./predictions/predictions.jsonl \
    --run_id my_evaluation \
    --max_workers 8
```

### 1.3 预测文件格式

预测文件（JSONL 格式）中包含模型信息：

```json
{
  "instance_id": "sympy__sympy-20590",
  "model_name_or_path": "gpt-4",
  "model_patch": "diff --git a/sympy/core/sympify.py ..."
}
```

关键字段：
- `instance_id` - 任务实例 ID（必填）
- `model_name_or_path` - 模型名称
- `model_patch` - 模型生成的补丁内容

### 1.4 相关代码位置

| 功能 | 文件 |
|------|------|
| API 推理脚本 | `swebench/inference/run_api.py` |
| Llama 推理脚本 | `swebench/inference/run_llama.py` |
| 评估脚本 | `swebench/harness/run_evaluation.py` |
| 常量定义 | `swebench/harness/constants/__init__.py:66-68` |

---

## 2. 推理 API 标准

SWE-bench 的推理 API **不仅仅是 OpenAI 标准**，而是同时支持两种 API：

### 2.1 OpenAI Chat Completions API

用于 GPT 系列模型（模型名以 `gpt` 开头）：

```python
# swebench/inference/run_api.py:141-150
response = openai.chat.completions.create(
    model=model_name_or_path,
    messages=[
        {"role": "system", "content": system_messages},
        {"role": "user", "content": user_message},
    ],
    temperature=temperature,
    top_p=top_p,
)
```

### 2.2 Anthropic Messages API

用于 Claude 系列模型（模型名以 `claude` 开头）：

```python
# swebench/inference/run_api.py:303-310 (Claude 3)
response = anthropic.messages.create(
    messages=[{"role": "user", "content": user_message}],
    max_tokens=4096,
    model=model_name_or_path,
    temperature=temperature,
    top_p=top_p,
    system=system_messages,
)

# swebench/inference/run_api.py:261-268 (旧版 Claude)
completion = anthropic.completions.create(
    model=model_name_or_path,
    max_tokens_to_sample=6000,
    prompt=inputs,
    ...
)
```

### 2.3 自动路由逻辑

代码根据模型名称前缀自动选择 API（`run_api.py:502-507`）：

```python
if model_name_or_path.startswith("claude"):
    anthropic_inference(**inference_args)
elif model_name_or_path.startswith("gpt"):
    openai_inference(**inference_args)
else:
    raise ValueError(f"Invalid model name or path {model_name_or_path}")
```

### 2.4 环境变量

| API | 环境变量 |
|-----|---------|
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |

**总结**：脚本使用的是各家厂商的**原生 API**，而非统一的 OpenAI 兼容标准。如果要添加新的模型提供商，需要在代码中添加对应的 API 调用逻辑。

---

## 3. 模型预测结果测试流程

### 3.1 流程概览图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SWE-bench 评估流程                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. 加载预测        2. 构建Docker映像       3. 创建容器并应用补丁              │
│  ┌──────────┐      ┌──────────────────┐    ┌─────────────────────┐          │
│  │predictions│ ──► │ Base → Env →     │ ──►│ 启动容器            │          │
│  │  .jsonl  │      │ Instance 映像    │    │ 复制 patch.diff     │          │
│  └──────────┘      └──────────────────┘    │ git apply 补丁      │          │
│                                            └─────────────────────┘          │
│                                                      │                      │
│                                                      ▼                      │
│  6. 生成报告        5. 解析测试结果         4. 执行测试                       │
│  ┌──────────┐      ┌──────────────────┐    ┌─────────────────────┐          │
│  │report.json│ ◄── │ pytest 输出解析   │ ◄──│ /bin/bash eval.sh   │          │
│  │ resolved │      │ PASS/FAIL 判定   │    │ pytest tests/...    │          │
│  └──────────┘      └──────────────────┘    └─────────────────────┘          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 第1步：加载预测文件

**文件**：`swebench/harness/utils.py:41-77`

```python
# 加载 JSONL 格式的预测
predictions = get_predictions_from_file(predictions_path, dataset_name, split)

# 预测文件格式
{
  "instance_id": "django__django-12345",
  "model_name_or_path": "gpt-4",
  "model_patch": "diff --git a/file.py b/file.py\n..."
}
```

### 3.3 第2步：构建 Docker 三层映像

**文件**：`swebench/harness/docker_build.py`

| 层级 | 映像名示例 | 内容 |
|------|-----------|------|
| **Base** | `sweb.base.py.x86_64:latest` | Ubuntu + Conda + 基础工具 |
| **Env** | `sweb.env.py.x86_64.django:latest` | Python 环境 + 项目依赖 |
| **Instance** | `sweb.eval.x86_64.django__django-12345:latest` | 仓库代码 + 特定 commit |

```dockerfile
# Base Dockerfile 示例
FROM ubuntu:22.04
RUN apt install -y wget git build-essential python3
RUN wget miniconda && bash miniconda.sh -b

# Env Dockerfile - 安装项目依赖
FROM sweb.base.py.x86_64:latest
COPY setup_env.sh /root/
RUN /root/setup_env.sh  # conda create, pip install 等

# Instance Dockerfile - 克隆仓库
FROM sweb.env.py.x86_64.django:latest
COPY setup_repo.sh /root/
RUN /root/setup_repo.sh  # git clone, git reset --hard <commit>
```

### 3.4 第3步：创建容器并应用补丁

**文件**：`swebench/harness/run_evaluation.py:159-186`

```python
# 1. 创建容器
container = client.containers.create(
    image=test_spec.instance_image_key,
    command="tail -f /dev/null",  # 保持运行
    detach=True,
)
container.start()

# 2. 复制补丁到容器
copy_to_container(container, patch_file, "/tmp/patch.diff")

# 3. 尝试多种方式应用补丁
GIT_APPLY_CMDS = [
    "git apply --verbose",
    "git apply --verbose --reject",
    "patch --batch --fuzz=5 -p1 -i",
]

for cmd in GIT_APPLY_CMDS:
    result = container.exec_run(f"{cmd} /tmp/patch.diff", workdir="/testbed")
    if result.exit_code == 0:
        break  # 补丁应用成功
```

### 3.5 第4步：执行测试

**文件**：`swebench/harness/test_spec/python.py:405-453`

生成的评估脚本 `eval.sh` 内容：

```bash
#!/bin/bash
set -uxo pipefail

# 激活环境
source /opt/miniconda3/bin/activate
conda activate django__django__4.0

cd /testbed

# 显示 git 状态
git status
git show
git diff <base_commit>

# 重置测试文件到原始状态
git checkout <base_commit> tests/test_example.py

# 应用测试补丁（添加新测试用例）
git apply -v - <<'EOF_114329324912'
<test_patch_content>
EOF_114329324912

# 标记测试输出开始
: '>>>>> Start Test Output'

# 运行测试
pytest -rA tests/test_example.py::TestCase::test_method

# 标记测试输出结束
: '>>>>> End Test Output'

# 重置测试文件
git checkout <base_commit> tests/test_example.py
```

执行（带超时）：

```python
# swebench/harness/run_evaluation.py:205-220
test_output, timed_out, runtime = exec_run_with_timeout(
    container,
    "/bin/bash /eval.sh",
    timeout=1800  # 30分钟超时
)
```

### 3.6 第5步：解析测试结果

**文件**：`swebench/harness/grading.py:39-91`

```python
def get_logs_eval(test_spec, log_fp):
    with open(log_fp) as f:
        content = f.read()

        # 检查错误标志
        if ">>>>> Patch Apply Failed" in content:
            return {}, False

        # 提取测试输出
        test_content = content.split(">>>>> Start Test Output")[1]
                              .split(">>>>> End Test Output")[0]

        # 使用 pytest 解析器解析
        status_map = parse_log_pytest(test_content, test_spec)
        # 返回: {"test_case_1": "PASSED", "test_case_2": "FAILED", ...}

        return status_map, True
```

**pytest 输出解析**：

```python
def parse_log_pytest(log, test_spec):
    test_status_map = {}
    for line in log.split("\n"):
        # 解析类似 "PASSED tests/test_example.py::test_case_1" 的行
        if line.startswith(("PASSED", "FAILED", "ERROR", "SKIPPED")):
            parts = line.split()
            test_status_map[parts[1]] = parts[0]
    return test_status_map
```

### 3.7 第6步：生成评估报告

**文件**：`swebench/harness/grading.py:235-295`

**评估逻辑**：

| 指标 | 含义 | 判定标准 |
|------|------|---------|
| **F2P (Fail-to-Pass)** | 原本失败的测试现在通过 | 补丁修复了 bug |
| **P2P (Pass-to-Pass)** | 原本通过的测试仍然通过 | 补丁没有引入回归 |

```python
def get_eval_tests_report(eval_status_map, gold_results):
    f2p_success = []  # 失败→通过的测试
    f2p_failure = []  # 仍然失败的测试

    for test_case in gold_results["FAIL_TO_PASS"]:
        if test_passed(test_case, eval_status_map):
            f2p_success.append(test_case)
        else:
            f2p_failure.append(test_case)

    p2p_success = []  # 仍然通过的测试
    p2p_failure = []  # 通过→失败的测试（回归）

    for test_case in gold_results["PASS_TO_PASS"]:
        if test_passed(test_case, eval_status_map):
            p2p_success.append(test_case)
        else:
            p2p_failure.append(test_case)

    return {
        "FAIL_TO_PASS": {"success": f2p_success, "failure": f2p_failure},
        "PASS_TO_PASS": {"success": p2p_success, "failure": p2p_failure},
    }
```

**解决状态判定**：

```python
def get_resolution_status(report):
    f2p = len(report["FAIL_TO_PASS"]["success"]) / total_f2p
    p2p = len(report["PASS_TO_PASS"]["success"]) / total_p2p

    if f2p == 1 and p2p == 1:
        return "RESOLVED_FULL"      # ✓ 完全解决
    elif f2p > 0 and f2p < 1 and p2p == 1:
        return "RESOLVED_PARTIAL"   # ~ 部分解决
    else:
        return "RESOLVED_NO"        # ✗ 未解决
```

### 3.8 输出文件结构

```
logs/run_evaluation/{run_id}/{model_name}/{instance_id}/
├── run_instance.log     # 完整运行日志
├── patch.diff           # 模型生成的补丁
├── eval.sh              # 执行的评估脚本
├── test_output.txt      # 测试输出
└── report.json          # 评估报告
```

**report.json 示例**：

```json
{
  "django__django-12345": {
    "patch_is_None": false,
    "patch_exists": true,
    "patch_successfully_applied": true,
    "resolved": true,
    "tests_status": {
      "FAIL_TO_PASS": {
        "success": ["tests/test_example.py::test_bug_fix"],
        "failure": []
      },
      "PASS_TO_PASS": {
        "success": ["tests/test_example.py::test_existing"],
        "failure": []
      }
    }
  }
}
```

### 3.9 完整调用链

```
main()
├─ get_predictions_from_file()          # 加载预测
├─ build_env_images()                   # 构建 Base + Env 映像
│  └─ build_base_images()
├─ run_instances()                      # 并行执行
│  └─ run_instance()
│     ├─ build_container()              # 创建容器
│     │  └─ build_instance_image()      # 构建 Instance 映像
│     ├─ copy_to_container(patch)       # 复制补丁
│     ├─ exec_run("git apply")          # 应用补丁
│     ├─ exec_run_with_timeout(eval.sh) # 运行测试
│     └─ get_eval_report()              # 生成报告
│        ├─ get_logs_eval()             # 解析日志
│        └─ get_resolution_status()     # 判定解决状态
└─ make_run_report()                    # 生成最终汇总报告
```

---

## 4. 配置信息来源

### 4.1 两个主要来源

#### 4.1.1 数据集（HuggingFace Dataset）

数据集中的每个实例包含以下关键字段：

```python
# swebench/harness/constants/__init__.py:24-36
class SWEbenchInstance(TypedDict):
    repo: str                    # 仓库名，如 "django/django"
    instance_id: str             # 实例ID，如 "django__django-12345"
    base_commit: str             # 基准 commit SHA
    patch: str                   # 黄金补丁（正确答案）
    test_patch: str              # 测试补丁（新增的测试用例）
    problem_statement: str       # 问题描述
    version: str                 # 版本号，如 "4.0"
    FAIL_TO_PASS: str            # 应从失败变为通过的测试列表 (JSON)
    PASS_TO_PASS: str            # 应保持通过的测试列表 (JSON)
```

**这些数据来自 HuggingFace**：

```bash
# 加载数据集
dataset = load_dataset("princeton-nlp/SWE-bench_Lite", split="test")
```

#### 4.1.2 仓库版本配置（硬编码在代码中）

**文件**：`swebench/harness/constants/python.py`

每个仓库的每个版本都有预定义的配置：

```python
# 以 Django 为例
SPECS_DJANGO = {
    "4.0": {
        "python": "3.8",                    # Python 版本
        "packages": "requirements.txt",      # 依赖来源
        "install": "python -m pip install -e .",  # 安装命令
        "test_cmd": "./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1",
    },
    "4.1": {
        "python": "3.9",
        "packages": "requirements.txt",
        "install": "python -m pip install -e .",
        "test_cmd": "./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1",
    },
    # ...
}

# 汇总到全局映射
MAP_REPO_VERSION_TO_SPECS_PY = {
    "django/django": SPECS_DJANGO,
    "pytest-dev/pytest": SPECS_PYTEST,
    "scikit-learn/scikit-learn": SPECS_SKLEARN,
    # ...
}
```

### 4.2 配置字段详解

| 字段 | 来源 | 说明 |
|------|------|------|
| `repo` | 数据集 | 仓库名，用于查找配置 |
| `version` | 数据集 | 版本号，用于查找配置 |
| `base_commit` | 数据集 | 检出的 Git commit |
| `test_patch` | 数据集 | 测试补丁内容 |
| `FAIL_TO_PASS` | 数据集 | 预期通过的测试列表 |
| `PASS_TO_PASS` | 数据集 | 需保持通过的测试列表 |
| `python` | 配置文件 | Python 版本 |
| `packages` | 配置文件 | 依赖包 |
| `install` | 配置文件 | 安装命令 |
| `test_cmd` | 配置文件 | 测试运行命令 |
| `pre_install` | 配置文件 | 预安装命令 |
| `pip_packages` | 配置文件 | pip 额外依赖 |

### 4.3 组合流程图

```
┌─────────────────────────────────────────────────────────────────┐
│                        数据集实例                                │
│  {                                                              │
│    "instance_id": "django__django-12345",                       │
│    "repo": "django/django",        ──────┐                      │
│    "version": "4.0",               ──────┼──► 查找配置          │
│    "base_commit": "abc123...",           │                      │
│    "test_patch": "diff --git...",        │                      │
│    "FAIL_TO_PASS": "[\"test_bug\"]",     │                      │
│    "PASS_TO_PASS": "[\"test_other\"]",   │                      │
│  }                                       │                      │
└──────────────────────────────────────────┼──────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│          MAP_REPO_VERSION_TO_SPECS["django/django"]["4.0"]      │
│  {                                                              │
│    "python": "3.8",                                             │
│    "packages": "requirements.txt",                              │
│    "install": "python -m pip install -e .",                     │
│    "test_cmd": "./tests/runtests.py --verbosity 2 ...",         │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      make_test_spec()                           │
│  组合生成：                                                      │
│  - env_script_list    (创建 conda 环境，安装依赖)                │
│  - repo_script_list   (克隆仓库，checkout commit)                │
│  - eval_script_list   (应用测试补丁，运行测试)                    │
│  - FAIL_TO_PASS       (评估标准)                                 │
│  - PASS_TO_PASS       (评估标准)                                 │
└─────────────────────────────────────────────────────────────────┘
                                           │
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        TestSpec                                 │
│  包含运行评估所需的所有信息：                                     │
│  - Docker 映像名                                                 │
│  - 环境设置脚本                                                  │
│  - 仓库设置脚本                                                  │
│  - 评估脚本（含测试命令）                                         │
│  - 评估标准（测试列表）                                           │
└─────────────────────────────────────────────────────────────────┘
```

### 4.4 测试命令的确定

**文件**：`swebench/harness/test_spec/python.py:419-423`

```python
# 从配置获取测试命令
test_command = " ".join([
    MAP_REPO_VERSION_TO_SPECS[instance["repo"]][instance["version"]]["test_cmd"],
    *get_test_directives(instance),  # 从 test_patch 提取测试文件路径
])

# 例如最终生成：
# "./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1 auth_tests.test_validators"
```

`get_test_directives()` 函数从 `test_patch` 中提取被修改的测试文件路径，作为测试命令的参数。

### 4.5 支持的仓库和测试命令

**文件**：`swebench/harness/constants/python.py`

| 仓库 | 测试命令 |
|------|---------|
| django/django | `./tests/runtests.py --verbosity 2 --settings=test_sqlite --parallel 1` |
| pytest-dev/pytest | `pytest -rA` |
| scikit-learn/scikit-learn | `pytest --no-header -rA --tb=no -p no:cacheprovider` |
| sympy/sympy | `PYTHONWARNINGS='ignore::UserWarning,ignore::SyntaxWarning' bin/test -C --verbose` |
| sphinx-doc/sphinx | `tox --current-env -epy39 -v --` |
| matplotlib/matplotlib | `pytest -rA` |
| astropy/astropy | `pytest -rA -vv -o console_output_style=classic --tb=no` |
| mwaskom/seaborn | `pytest --no-header -rA` |
| pallets/flask | `pytest -rA` |
| psf/requests | `pytest -rA` |
| pydata/xarray | `pytest -rA` |
| pylint-dev/pylint | `pytest -rA` |

### 4.6 总结

| 信息类型 | 来源 |
|----------|------|
| **实例特定信息**（commit、测试补丁、预期结果） | HuggingFace 数据集 |
| **环境配置**（Python 版本、依赖、安装命令） | `constants/python.py` 硬编码 |
| **测试命令模板** | `constants/python.py` 硬编码 |
| **测试文件路径** | 从 `test_patch` 动态提取 |

---

## 5. 典型工作流程示例

```bash
# 1. 生成预测（使用 API 模型）
export ANTHROPIC_API_KEY=<your_key>
python -m swebench.inference.run_api \
    --dataset_name_or_path princeton-nlp/SWE-bench_Lite \
    --model_name_or_path claude-3-opus-20240229 \
    --output_dir ./predictions

# 2. 评估预测
python -m swebench.harness.run_evaluation \
    --dataset_name princeton-nlp/SWE-bench_Lite \
    --predictions_path ./predictions/predictions.jsonl \
    --run_id eval_claude_opus \
    --max_workers 8

# 3. 查看结果
cat logs/run_evaluation/eval_claude_opus/*/report.json
```

---

## 6. 关键代码位置索引

| 功能 | 文件位置 | 行数 |
|------|---------|------|
| 常量定义（KEY_MODEL 等） | `swebench/harness/constants/__init__.py` | 66-68 |
| 预测加载函数 | `swebench/harness/utils.py` | 41-77 |
| 评估主函数 | `swebench/harness/run_evaluation.py` | 474-677 |
| Docker 映像构建 | `swebench/harness/docker_build.py` | 全文 |
| TestSpec 创建 | `swebench/harness/test_spec/test_spec.py` | 全文 |
| Python 脚本生成 | `swebench/harness/test_spec/python.py` | 全文 |
| 测试结果评估 | `swebench/harness/grading.py` | 全文 |
| API 推理脚本 | `swebench/inference/run_api.py` | 全文 |
| Llama 推理脚本 | `swebench/inference/run_llama.py` | 全文 |
| 仓库版本配置 | `swebench/harness/constants/python.py` | 全文 |
