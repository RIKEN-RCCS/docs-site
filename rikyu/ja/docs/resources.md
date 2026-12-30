# ジョブ実行資源

!!! warning "2027年1月1日からの変更"

    2027年1月1日から、ジョブのメモリの割り当て方と、指定できるGPU数が変わる予定です。

    - 1 GPUのジョブで使えるCPUメモリは、220 GBまでになります（これとは別に、GPUメモリを約180 GB使えます）。CPUメモリが220 GBより多く必要なジョブは、2 GPUで投入してください。
    - 指定できるGPU数は、1、2、および4の倍数になります。3 GPUのジョブは投入できなくなるため、2 GPUまたは4 GPUで投入してください。
    - 4 GPU以上のジョブで使えるCPUコア数は、1ノードあたり128になる予定です。1ノードで使うスレッド数は128以下にしてください。
    - 同じ日から、計算ノードのGPUドライバを580系から620系（CUDA 13.5に対応）へ順次更新します。

ジョブを投入する際はGPU数を指定します。<span class="text-marker">指定できるGPU数は、1、2、3、および4の倍数</span>です。1ジョブで使えるのは、64ノード（256 GPU）までです。GPU数によって、確保されるノード数、最大CPUコア数、最大メモリ量が異なります。

<div class="spec-table">
<table>
  <tbody>
    <tr>
      <th style="text-align: right;">GPU数</th>
      <th>確保されるノード数</th>
      <th>最大CPUコア数/ノード</th>
      <th>最大メモリ量/ノード</th>
      <th>最大実行時間</th>
    </tr>
    <tr>
      <td style="text-align: right;">1</td>
      <td rowspan="4">1</td>
      <td>32</td>
      <td>400 GB</td>
      <td rowspan="8">96時間</td>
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
      <td style="text-align: right;">20〜256（4の倍数）</td>
      <td>GPU数÷4</td>
    </tr>
  </tbody>
</table>
</div>

!!! note

    GPUを使用しないジョブでも、GPU数の指定が必要です（Nノードを使用する場合は`--gpus=4N`）。また、今後の混雑状況に応じて、1ジョブあたりのGPU数の上限を変更する場合があります。

!!! note

    表中の最大メモリ量は、GPUメモリとCPUメモリを合わせた利用可能量の目安です。GPUメモリは1 GPUあたり173.2 GiBです。GB200 NVL4ではCPU-GPU間がNVLink-C2Cでキャッシュコヒーレントに接続されているため、CPUとGPUは互いのメモリへアクセスできます。CPUメモリとGPUメモリは性能特性が異なることに注意してください。
