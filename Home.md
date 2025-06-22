Welcome to the ppt-gpu-subcore wiki!

主要流程：

- 准备
  - 编辑 app yaml，定义 Benchmarks, apps, 和每个 app 的运行参数
  - 编译测试集应用：[TheRainstorm/GPGPUs-Workloads](https://github.com/TheRainstorm/GPGPUs-Workloads)
- 采集硬件 Trace[optional，有预提供数据]
- 采集硬件性能数据[optional，有预提供数据]
- 运行模拟
  - 修改硬件配置
  - 采集到 xlsx
- 数据分析
  - 论文中的图：`paper_scripts/paper.ipynb`
  - 绘图脚本：`scripts/draw/draw_1.py`, `scripts/draw/draw_cpi_stack.py`

运行脚本方法：

- 对每个 python 脚本，构造输入输出参数
- 使用 run_helper.sh, env_jobs.sh, run_DSE.sh 等，自动按照流程运行脚本，完成所需功能


**快速上手请参考** [quick-start](https://github.com/TheRainstorm/ppt-gpu-subcore/wiki/quick-start)