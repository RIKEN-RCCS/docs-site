# Job Resources

!!! warning "Changes from January 1, 2027"

    From January 1, 2027, the way memory is allocated to jobs and the GPU counts you can specify are scheduled to change.

    - A 1-GPU job will be able to use up to 220 GB of CPU memory (plus about 180 GB of GPU memory). Submit jobs that need more than 220 GB of CPU memory with 2 GPUs.
    - The supported GPU counts will be 1, 2, and multiples of 4. 3-GPU jobs will no longer be accepted, so submit them with 2 or 4 GPUs.
    - Jobs with 4 or more GPUs are scheduled to use 128 CPU cores per node. Keep the number of threads used per node at 128 or fewer.
    - From the same day, the GPU driver on the compute nodes will be updated from the 580 series to the 620 series (supporting CUDA 13.5), node by node.

Specify the number of GPUs when submitting a job. <span class="text-marker">The supported GPU counts are 1, 2, 3, and multiples of 4</span>. A job can use up to 64 nodes (256 GPUs). The number of allocated nodes, the maximum number of CPU cores, and the maximum memory amount depend on the number of GPUs.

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
      <td rowspan="4">1</td>
      <td>32</td>
      <td>400 GB</td>
      <td rowspan="8">96 hours</td>
    </tr>
    <tr>
      <td style="text-align: right;">2</td>
      <td>64</td>
      <td>800 GB</td>
    </tr>
    <tr>
      <td style="text-align: right;">3</td>
      <td>96</td>
      <td>1,200 GB</td>
    </tr>
    <tr>
      <td style="text-align: right;">4</td>
      <td rowspan="5">144</td>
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

!!! note

    The maximum memory amount in the table is an estimate of the combined usable GPU memory and CPU memory. GPU memory is 173.2 GiB per GPU. In GB200 NVL4, the CPU and GPU are connected through NVLink-C2C with cache coherency, so the CPU and GPU can access each other's memory. Note that CPU memory and GPU memory have different performance characteristics.
