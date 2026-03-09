# 安装 ezkl Python 包（修改版）

## 正确命令（必须带 python-bindings）

在 **要跑 ezkl 的同一个环境**（如 conda base）里执行：

```bash
cd /path/to/Ezkl_Change/ezkl
python -m pip install -U maturin
python -m maturin develop --release -b pyo3 -F python-bindings
```

- **`-b pyo3`**：使用 PyO3 绑定，避免默认 CFFI 解析到 i128 报错。
- **`-F python-bindings`**：必须加，否则 maturin 会报 “unknown binding type”（Cargo 不会启用 pyo3 依赖）。

首次编译会拉取并编译 halo2 等依赖，可能需 **十几到几十分钟**；若看起来“卡住”，可加 `-v` 查看编译进度：

```bash
python -m maturin develop --release -b pyo3 -F python-bindings -v
```

## 若仍报 “unknown binding type”

确认命令里包含 **`-F python-bindings`**（或 `--features python-bindings`）。未启用该 feature 时 maturin 无法识别 pyo3 绑定。

## 若必须用默认绑定（CFFI）

默认绑定会生成 C 头文件并解析到 `IntegerRep (i128)`，标准 C 不支持，会报错。  
此时只能：用同一环境升级 maturin 并用上面 `-b pyo3` 安装，或使用已装好 ezkl 的其它环境。

## 安装成功后

在 zkml_lookup_experiment 中跑：

```bash
cd /path/to/zkml_lookup_experiment
python run_ezkl_full.py
# 或先诊断：python diagnose_prove.py --timeout 90
```
