# Industrial Discrete Event Simulation Benchmark (DES372)

DES372 is an executable benchmark for studies of finite-batch industrial discrete event simulation models generated from Chinese natural-language requests. Each case includes a structured gold specification, an AnyLogic reference project, and case-level Windows execution evidence. This release uses the composition labels reported in the paper.

## Dataset overview

The dataset contains 372 cases from 124 scenario families, with three cases per family. It covers 22 workflow groups and 76 primary mechanisms. Each case has one primary domain and one composition level. It may include activities from multiple domains.

| Primary domain | Basic | Composed | Integrated | Total |
| --- | ---: | ---: | ---: | ---: |
| Manufacturing | 18 | 81 | 18 | 117 |
| Material handling | 33 | 54 | 21 | 108 |
| Warehousing | 6 | 24 | 48 | 78 |
| Supply chain fulfillment | 6 | 6 | 57 | 69 |
| **Total** | **63** | **165** | **144** | **372** |

Basic cases focus on one main operation or decision. Composed cases link functional units through a handoff, resource, or control dependency. Integrated cases follow the same item, batch, or order through a workflow across domains, with a defined operational endpoint or business outcome. Across the benchmark, 246 cases involve more than one domain.

## Download and run on Windows

1. Download `DES372-v1.0.0.zip` from the release and extract the entire archive. Use a short extraction path on Windows, such as `C:\DES372`.
2. Open `case_index.csv`, choose a `case_id`, and find its `.alp` file in the `project` column. The paths are relative to the extracted archive root. `C01S1_A` is a basic example, `X02` is composed, and `C20S1_C` is integrated.
3. Open the `.alp` file in **AnyLogic 8.9.2 Professional on Windows**, the environment used to verify the reference cases. Keep the case folder and its `3d/` resources together. Open and run the `Simulation` experiment.
4. Read the case's `request.txt` and `gold.json` to see the requirements. Use the indexed files in `evidence/` to review the archived observations and verification result.

## Files and indexes

| Path | Contents |
| --- | --- |
| `cases/<case_id>/request.txt` | Chinese request |
| `cases/<case_id>/gold.json` | Structured gold specification and required conditions |
| `cases/<case_id>/case.json` | Case metadata, including the active composition level |
| `cases/<case_id>/*.alp`, `3d/` | AnyLogic project and its local 3D resources |
| `cases/<case_id>/evidence/` | Archived execution observations and verification result |
| `case_index.csv` | Case IDs, scenario families, composition levels, and project paths |
| `reference_index.json` | Paths to requests, gold specifications, projects, and execution evidence |
| `classification_372.csv` | Case-level classification used in the paper, with the current label in `composition_level` |
| `inputs.json`, `gold.json` | Consolidated requests and gold specifications |
| `summary.json` | Coverage and reference verification counts |

All 372 reference cases completed in the archived Windows runs and passed all 5,193 required conditions across their gold specifications. The index records the fingerprint of the Windows-tested project. Some runs used a linked project copy with additional logging. The release retains the per-case observations or event traces, run results where applicable, and verification records. Host-specific export and runtime logs and duplicate raw receipt containers were excluded from this package. Fields embedded in archived verdicts and build manifests describe the original runs. Use `case_index.csv`, `case.json` or `classification_372.csv` for the classification in this release.

## Use in generation studies

For generation from a request alone, give the generation method `request.txt`. Use the corresponding gold specification and execution evidence to evaluate the generated model. The reference project provides an executable example of the required behavior.

Use `split_group` in `case_index.csv` for held-out evaluation. The 122 groups are identified by `SG001` through `SG122`. Put every case with the same group ID in one training, development, or test partition. The field keeps variants of a scenario family and closely related scenario families together. `parent_id` identifies the scenario family.

## Version and resources

Use the release tag `v1.0.0` when reporting results with this package. `release_manifest.json` and `SHA256SUMS` identify the archive published with that tag. On Windows, the archive hash can be checked with `Get-FileHash .\DES372-v1.0.0.zip -Algorithm SHA256`.

Running the models requires a suitable AnyLogic installation. The archive includes 3D resources from AnyLogic examples. Applicable terms for AnyLogic and its resources are listed in the [AnyLogic licensing documentation](https://www.anylogic.com/downloads/legal-info/).

## 中文运行说明

1. 下载并完整解压 `DES372-v1.0.0.zip`。可使用较短的目录，例如 `C:\DES372`。
2. 在 `case_index.csv` 中按 `case_id` 查题，找到 `project` 列的 `.alp` 相对路径。基础、组合和集成的入门示例分别为 `C01S1_A`、`X02` 和 `C20S1_C`。
3. 在 Windows 上用 AnyLogic 8.9.2 Professional 打开 `.alp`，保留同目录下的 `3d/` 资源，运行 `Simulation` 实验。
4. 查看题目的 `request.txt`、`gold.json` 和 `evidence/`，分别核对原始需求、结构化金标和 Windows 执行证据。论文版分类以 `classification_372.csv` 的 `composition_level` 列为准。

训练、开发和测试划分请使用 `split_group`。122 个分组用 `SG001` 至 `SG122` 标识，同组案例进入同一个集合。
