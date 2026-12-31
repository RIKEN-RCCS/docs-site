# ジョブ実行資源

!!! info

    2027年1月1日から、ジョブのメモリの割り当て方と、指定できるGPU数が変わりました。[「メモリの使い方」](#memory)と[「GPU数の選び方」](#choose-gpus)を確認してください。

ジョブを投入する際はGPU数を指定します。<span class="text-marker">指定できるGPU数は、1、2、および4の倍数</span>です。1ジョブで使えるのは、64ノード（256 GPU）までです。GPU数によって、確保されるノード数、最大CPUコア数、最大メモリ量が異なります。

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
      <td rowspan="3">1</td>
      <td>32</td>
      <td>220 GB<br>（別にGPUメモリ約180 GB）</td>
      <td rowspan="7">96時間</td>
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
      <td style="text-align: right;">20〜256（4の倍数）</td>
      <td>GPU数÷4</td>
    </tr>
  </tbody>
</table>
</div>

!!! note

    GPUを使用しないジョブでも、GPU数の指定が必要です（Nノードを使用する場合は`--gpus=4N`）。また、今後の混雑状況に応じて、1ジョブあたりのGPU数の上限を変更する場合があります。

## メモリの使い方 { #memory }

GB200 NVL4では、CPUとGPUが互いのメモリへ直接アクセスできます。ジョブでは、CPUメモリとGPUメモリを合わせて、1 GPUあたり400 GBを目安に使えます。

- 1 GPU: CPUメモリを220 GBまで使えます。これとは別に、GPUメモリを約180 GB使えます（`cudaMalloc`や、PyTorchなどのフレームワークが確保する分）。
- 2 GPU: 合わせて800 GBです。`malloc`で確保したメモリは、CPUメモリに入りきらないと、自分のGPUメモリにも置かれます。2 GPUのジョブは、同じCPUにつながる2基のGPUがそろって空いたノードで始まります。
- 4 GPU以上: 1ノードあたり、合わせて1,600 GBです。`malloc`で確保したメモリの置かれ方は、2 GPUと同じです。

`--mem`を書かなければ、上限まで使えます。1 GPUのジョブで`--mem`に220Gより大きく400G以下の値を書いたスクリプトも、そのまま投入できます。`--mem`はCPUメモリの量なので、自動で220Gになり、案内が表示されます。400Gを超える指定は、これまでどおり投入できません。

使うメモリが上限を超えると、そのジョブは`OUT_OF_MEMORY`で終了します。2 GPU以上では、`malloc`と`cudaMalloc`の合計が、割り当てられたCPUメモリとGPUメモリの合計を超えたときも同じです。

### GPU数の選び方 { #choose-gpus }

| こんなジョブ | 投入のしかた |
|---|---|
| 1 GPUで、CPUメモリが220 GBまで | `--gpus=1`。スクリプトの変更は不要です |
| 1 GPUで計算するが、CPUメモリが220 GBより多く必要 | `--gpus=2`。1 GPUのままでは、途中で`OUT_OF_MEMORY`になります |
| 3 GPUで実行していた | `--gpus=2`または`--gpus=4`。3 GPUのジョブは投入できません。プロセス数など、GPU数に合わせた設定も変更してください |
| 4 GPU以上で、1ノードに129以上のスレッドを動かしている | 1ノードの「プロセス数×スレッド数」は、128以下にしてください |

### 性能を引き出すコツ { #performance-tips }

- 大きな配列は、CPU側で初期化してください。GPUメモリが埋まった後に、`malloc`した領域をGPUから初めて触ると、極端に遅くなることがあります。
- GPUメモリを確実に使いたいデータは、プログラムの最初に`cudaMalloc`で確保してください。
- 1ノード全体を使うプログラムのスレッド数は、128以下にしてください。64か128が目安です。
