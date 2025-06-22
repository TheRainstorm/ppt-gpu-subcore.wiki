本教程介绍如何使用预提供的 Trace 文件，快速对 rodinia 部分应用进行模拟，并将模拟结果保存到 xlsx 文件中。

## 0. 环境准备

拉取代码
```shell
git clone https://github.com/TheRainstorm/ppt-gpu-subcore
cd ppt-gpu-subcore
```

创建 Python 虚拟环境
```
conda create -n ppt-gpu python==3.12
conda activate ppt-gpu
pip install -r requirements.txt
```

## 1. 获取硬件 Trace 和硬件性能数据

采集 Trace 和性能数据比较复杂，且需要实际 GPU 硬件。为了方便快速上手，本项目提供了 rodinia 测试集预采集的 Trace 数据和硬件性能数据：[google drive](https://drive.google.com/file/d/1fynd-Fk3H5bj8673zUdExcelxJfr6141/view?usp=drive_link)。如果需要测试其它应用，请参考页面[采集硬件 Trace](https://github.com/TheRainstorm/ppt-gpu-subcore/wiki/%E9%87%87%E9%9B%86-Trace) 自己采集。

```shell
# 下载压缩包到 ppt-gpu-subcore 目录下
tar xf hw_trace_collect.tar.gz
```

## 2. 运行模拟

quick_start 目录下有预配置的模拟脚本，大大简化了运行的复杂度。仓库根目录下有类似脚本，不过更加复杂，因此重新编写了这些脚本以便于快速上手。以下是各文件说明：

- `apps_quick_start.yaml`：测试集配置，包含需要模拟的应用和参数。默认只模拟 rodinia 部分应用，如果需要模拟其他应用，请拉取 [GPGPUs-Workloads](https://github.com/TheRainstorm/GPGPUs-Workloads) 仓库并配置。
- `env_jobs.sh`：配置需要模拟的任务，可以配置需要模拟的应用和参数。
- `run_helper.sh`：运行脚本完成 tracing/profling/simulation 等工作。

```shell
source quick_start/env_jobs.sh
execute_with_settings ppt2 0    # ppt2 为 env_jobs.sh 中定义的默认任务，还预定义了 ppt2_no_subcore, ppt2_FU_no_limit 任务，详见 `env_jobs.sh` 文件。
                                # 0 表示不实际执行脚本，仅配置 shell 变量，可以手动执行一些脚本。
run_hw      # 定义在 run_helper.sh 中，将预下载的性能数据收集到 json 文件中。
```

```shell
execute_with_settings ppt2  # 运行 ppt2 任务，执行模拟，将结果保存到当前目录的 xlsx 文件中，绘制图表。
```

## 3. 查看结果

- `tmp_report`：目录下面包含模拟的报告文件，每个应用单独一个目录，每个 kernel 单独一个文件
- `tmp_draw`：包含了误差条形图和 CPI 栈图
- `res_ppt2_titanv_11.0_TITANV_paper.xlsx`：包含了模拟结果和硬件所有性能数据的对比结果。

## 进阶

- 数据分析
  - `paper_scripts/paper.ipynb`：包含论文中绘制图表的脚本
- 模拟其他架构 GPU
  - `hardware` 目录包含 `TITANV.py` 等不同 GPU 配置。模拟已有架构的不同 GPU ，可以添加新的配置文件，并在 `env_jobs.sh` 中将 `GPU_PROFILE` 设置为新的配置。
  - 模拟新的架构（如 hopper）需要修改以下文件：
    - `hardware/ISA` 包含不同架构指令延迟，可以通过测试程序 [accel-sim GPU_Microbenchmark](https://github.com/accel-sim/accel-sim-framework/tree/dev/util/tuner) 获得。
    - `hardware/compute_capability` 包含不同架构的一些资源约束，比如 SM 中最大线程块数、线程块中最大线程数等。