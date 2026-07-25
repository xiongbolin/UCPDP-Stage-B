# UCPDP Stage B 外部正式实验包 v1.0

本包开始产生正式科学结果。不得修改产品纳入表、种子、目标覆盖率、复核预算、训练/校准划分或基线后再运行。

## 已冻结输入

- 官方数据归档 MD5：`4d0ff7b4ef0fe88880bc8839b3e7b7e0`
- 官方数据归档 SHA-256：`b4cd584def8fa7c62036a4150b778ad567237a0f98f7ecc9920e0e7529aeec69`
- 合格产品：AEEEM 5、JIRA 9、TeraPromise 14，共28个。
- 外层任务：28个目标产品 × 10个种子 = 280个折。
- 每折严格按产品划分训练、校准和目标角色。

## Windows

先运行一次：

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\SETUP_STAGE_B_WINDOWS.ps1
```

单进程运行全部折：

```powershell
.\RUN_STAGE_B_WINDOWS.ps1 "D:\sci4\UCPDP_external_Stage_A\external_work\raw\benchmark_archive.zip"
```

推荐按4个互斥分片运行。分别在4个PowerShell窗口执行：

```powershell
.\RUN_STAGE_B_WINDOWS.ps1 "D:\...\benchmark_archive.zip" 0 4 full
.\RUN_STAGE_B_WINDOWS.ps1 "D:\...\benchmark_archive.zip" 1 4 full
.\RUN_STAGE_B_WINDOWS.ps1 "D:\...\benchmark_archive.zip" 2 4 full
.\RUN_STAGE_B_WINDOWS.ps1 "D:\...\benchmark_archive.zip" 3 4 full
```

每个分片具有独立工作目录，可中断后用同一命令继续，已完成折会跳过。

## 必须上传

单进程时上传：

`stage_b_work_task_0_of_1/return_bundle.zip`

4分片时上传全部4个：

- `stage_b_work_task_0_of_4/return_bundle.zip`
- `stage_b_work_task_1_of_4/return_bundle.zip`
- `stage_b_work_task_2_of_4/return_bundle.zip`
- `stage_b_work_task_3_of_4/return_bundle.zip`

任何分片失败，也必须上传其失败回传包。不要删除失败日志，不要上传 `raw/` 目录。

## 方法范围

核心输出包括PCCR、边际共形、Mondrian、项目均衡、随机项目权重、最近项目、密度比加权、温度缩放熵/间隔拒绝、通用共形可信度拒绝，以及LightGBM、逻辑回归、随机森林、ONE规模基线和WIFLF最近忠实变体。

WIFLF因公开论文实现细节不完全，被明确标记为`nearest_faithful_variant`，不能写成官方代码复现。

## 结果边界

分片回传前不得根据局部结果改参数。只有280个预期折全部回收、失败折完成分类、独立数值复算通过后，才进入G5结果解释。
