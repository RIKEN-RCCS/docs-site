# Job Resources

!!! info

    From January 1, 2027, the way memory is allocated to jobs and the GPU counts you can specify have changed. Check [Memory Usage](#memory) and [Choosing the Number of GPUs](#choose-gpus).

Specify the number of GPUs when submitting a job. <span class="text-marker">The supported GPU counts are 1, 2, and multiples of 4</span>. A job can use up to 64 nodes (256 GPUs). The number of allocated nodes, the maximum number of CPU cores, and the maximum memory amount depend on the number of GPUs.

<div class="spec-table">
<table>
  <tbody>
    <tr>
      <th style="text-align: right;">Number of GPUs</th>
      <th>Allocated nodes</th>
      <th>Maximum CPU cores/node</th>
      <th>Maximum memory/node</th>
      <th>Maximum wall time</th>
    </tr>
    <tr>
      <td style="text-align: right;">1</td>
      <td rowspan="3">1</td>
      <td>32</td>
      <td>220 GB<br>(plus about 180 GB of GPU memory)</td>
      <td rowspan="7">96 hours</td>
    </tr>
    <tr>
      <td style="text-align: right;">2</td>
      <td>64</td>
      <td>800 GB</td>
    </tr>
    <tr>
      <td style="text-align: right;">4</td>
      <td rowspan="5">128</td>
      <td rowspan="5">1,600 GB</td>
    </tr>
    <tr>
      <td style="text-align: right;">8</td>
      <td>2</td>
    </tr>
    <tr>
      <td style="text-align: right;">12</td>
      <td>3</td>
    </tr>
    <tr>
      <td style="text-align: right;">16</td>
      <td>4</td>
    </tr>
    <tr>
      <td style="text-align: right;">20 to 256 (multiple of 4)</td>
      <td>GPU count &divide; 4</td>
    </tr>
  </tbody>
</table>
</div>

!!! note

    Even a job that does not use GPUs must specify the number of GPUs (use `--gpus=4N` for N nodes). The upper limit on the number of GPUs per job may also be changed in the future depending on congestion.

## Memory Usage { #memory }

In GB200 NVL4, the CPU and GPU can directly access each other's memory. A job can use roughly 400 GB per GPU, combining CPU memory and GPU memory.

- 1 GPU: You can use up to 220 GB of CPU memory. In addition, you can use about 180 GB of GPU memory (the memory allocated by `cudaMalloc` or by frameworks such as PyTorch).
- 2 GPUs: 800 GB in total. Memory allocated with `malloc` is also placed in the job's own GPU memory when it does not fit in CPU memory. A 2-GPU job starts on a node where two GPUs connected to the same CPU are both free.
- 4 or more GPUs: 1,600 GB in total per node. Memory allocated with `malloc` is placed in the same way as for 2 GPUs.

If you do not specify `--mem`, you can use up to the limit. Scripts for 1-GPU jobs that specify a `--mem` value greater than 220G and no more than 400G can still be submitted as they are. Because `--mem` is the amount of CPU memory, it is automatically set to 220G and a message is shown. As before, a value greater than 400G cannot be submitted.

If a job uses more memory than the limit, it ends with `OUT_OF_MEMORY`. With 2 or more GPUs, the same applies when the total of `malloc` and `cudaMalloc` exceeds the total of the allocated CPU memory and GPU memory.

### Choosing the Number of GPUs { #choose-gpus }

| Job | How to submit |
|---|---|
| 1 GPU, up to 220 GB of CPU memory | `--gpus=1`. No change to the script is needed |
| Computes on 1 GPU but needs more than 220 GB of CPU memory | `--gpus=2`. With 1 GPU, the job ends with `OUT_OF_MEMORY` partway through |
| Previously ran on 3 GPUs | `--gpus=2` or `--gpus=4`. 3-GPU jobs cannot be submitted. Also change settings that depend on the number of GPUs, such as the number of processes |
| 4 or more GPUs, running 129 or more threads per node | Keep "number of processes × number of threads" per node at 128 or fewer |

### Tips for Better Performance { #performance-tips }

- Initialize large arrays on the CPU side. If the GPU first touches a `malloc`-allocated region after GPU memory is full, it can become extremely slow.
- Allocate data that must reside in GPU memory with `cudaMalloc` at the start of the program.
- Keep the number of threads of a program that uses a whole node at 128 or fewer. 64 or 128 is a good guideline.
