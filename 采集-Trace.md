运行模拟需要输入程序的指令 Trace 和访存 Trace 文件，这些文件按照一定目录结构保存在一个 Trace 顶层目录下。项目提供了 python 脚本来采集并生成这样的目录结构。

## 编译 NVBit Tracing Tool

```shell
cd tracing_tool
make
```

编译会产生 `tracer-1.5.5.so` 文件，对单个应用 Tracing 方法：

```shell
export ENV_TRACING_LEVEL=2
export LD_PRELOAD=/staff/fyyuan/repo/PPT-GPU/tracing_tool/tracer-1.5.5.so
/staff/fyyuan/repo/GPGPUs-Workloads/bin/11.0/release/b+tree-rodinia-3.1 file ./data/mil.txt command ./data/command.txt
```

- `ENV_TRACING_LEVEL` 控制产生的内存 Trace 是线程块级别，还是 sm 级别，默认 2 是线程块级别，详见 `tracer.cu:nvbit_at_init`。

## 批量采集脚本

项目提供了一个 Python 脚本来方便采集程序 Trace，运行命令如下。更多请参考 `run_helper.sh` 中的 `run_trace` 函数
```shell
export apps_yaml=${ppt_gpu_dir}/scripts/apps/define-all-apps.yml

python ${ppt_gpu_dir}/scripts/run_hw_trace.py -B ${benchmarks} -F ${filter_app} -T ${trace_dir} -D ${GPU} --trace_tool ${ppt_gpu_dir}/tracing_tool/tracer-${nvbit_version}.so --time-out ${time_out} > /dev/null
```
参数说明：

- `-B ${benchmarks}`：指定需要采集的 benchmarks，通过`,`分隔。benchmark 定义位于 `apps_yaml` 环境变量指定的 yaml 文件。
- `-F ${filter_app}`：进一步过滤，只采集部分应用
- `-T ${trace_dir}`：指定生成 Trace 的顶层目录。大部分其它脚本也需要该选项。
- `-D ${GPU}`：指定采集运行的 GPU 编号（nvidia-smi -l 查看 GPU 编号）
- `--trace_tool`：指定编译生成的 NVBIT 工具 .so 文件路径。
- `--time-out`：指定超时时间（秒）。超时的应用会跳过，继续采集下一个应用。

## Trace 目录结构

下面显示了一个应用的目录内容
```
${trace_dir}
├── b+tree-rodinia-3.1
│   └── file___data_mil_txt_command___data_command_txt
│       ├── app_config.py
│       ├── data -> /GPGPUs-Workloads/data_dirs/rodinia-3.1/b+tree-rodinia-3.1
│       ├── memory_traces/
│       ├── run_tracing.sh
│       └── sass_traces/
...
```

目录结构

- ${trace_dir} 顶层目录下包含所有 benchmark 中的所有 app，目录名为 app 名称
- 每个 app 目录下包含若干子目录，对应一个运行实例。目录名为运行参数经过安全变换后（如空格变为下划线）的名称
- 每个实例下面包含
   - app_config.py：包含程序的 Kernel 列表，以及每个 Kernel 的 grid size、block size、寄存器、共享内存使用量等信息。
   - data：程序数据目录，包含程序需要的输入输出文件。实际数据目录定义在 app yaml 中，脚本自动将 data 软连接到实际目录。
   - memory_traces：包含若干访存 Trace 文件：`kernel_{kernel_id}_block_{block_id}.mem`。每个文件包含特定线程块中所有 warp 的访存指令和地址序列。kernel 和 block 编号从 1 开始。
   - sass_traces：包含指令 Trace 文件：`kernel_{kernel_id}.sass`，对应编号为 {Kernel_id} 的 Kernel 中某一个代表线程块的 SASS 指令序列。
   - run_tracing.sh：记录采集 Trace 实际运行的命令，用于对单个应用重新采集。


## 预采集 Trace 下载

提供了 rodinia3.0 测试集 在 TITANV 上的 Trace 文件：[google drive](https://drive.google.com/file/d/1fynd-Fk3H5bj8673zUdExcelxJfr6141/view?usp=drive_link)