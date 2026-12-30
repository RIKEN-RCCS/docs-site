# 生成AIサービス

本システムでは、大規模言語モデル（LLM）による生成AIサービスを提供しています。APIはOpenAI互換であるため、OpenAI SDKや互換ツールの接続先を差し替えるだけで、お手元の端末やアプリケーションから利用できます。

| 項目                       | 値                                     |
| -------------------------- | -------------------------------------- |
| エンドポイント（base URL） | `https://api.rikyu.r-ccs.riken.jp/v1`  |
| API形式                    | OpenAI互換                             |
| 認証                       | APIキー（理究ポータルで発行）           |

## 利用できるモデル

| モデル名                   | パラメータ数 | コンテキスト長 | 説明                                     | モデルカード |
| -------------------------- | ------------ | -------------- | ---------------------------------------- | ------------ |
| `qwen3.6-35b`              | 35B          | 256K           | 標準モデル。応答が速く、汎用的に利用できます | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B){ target="_blank" rel="noopener" } |
| `qwen3.8-27b`              | 27B          | 256K           | 画像入力に対応する小型モデル             | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B){ target="_blank" rel="noopener" } |
| `kimi-k2.6`                | 1T           | 256K           | 大規模モデル                             | [moonshotai/Kimi-K2.6](https://huggingface.co/moonshotai/Kimi-K2.6){ target="_blank" rel="noopener" } |
| `glm-5.2`                  | 753B         | 1M             | 長いコンテキストを扱えるモデル。新しい`glm-5.4`があるため、提供を終了する予定です | [zai-org/GLM-5.2](https://huggingface.co/zai-org/GLM-5.2){ target="_blank" rel="noopener" } |
| `glm-5.3`                  | 753B         | 1M             | `glm-5.2`の新バージョン。新しい`glm-5.4`があるため、提供を終了する予定です | [zai-org/GLM-5.3](https://huggingface.co/zai-org/GLM-5.3){ target="_blank" rel="noopener" } |
| `glm-5.3-flash`            | 320B         | 1M             | 長いコンテキストと画像入力を扱えるモデル | [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash){ target="_blank" rel="noopener" } |
| `glm-5.4`                  | 754B         | 1M             | 長いコンテキストと画像入力を扱える、GLMの新しいモデル | [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4){ target="_blank" rel="noopener" } |
| `deepseek-v4.1-flash`      | 552B+196B    | 1M             | 長い入力に適した、画像入力に対応するモデル。新しい`deepseek-v4.1-flash-1214`があるため、提供を終了する予定です | [deepseek-ai/DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash){ target="_blank" rel="noopener" } |
| `deepseek-v4.1-flash-1017` | 552B+196B    | 1M             | `deepseek-v4.1-flash`の重み更新版。新しい`deepseek-v4.1-flash-1214`があるため、提供を終了する予定です | [deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017){ target="_blank" rel="noopener" } |
| `deepseek-v4.1-flash-1214` | 552B+196B    | 1M             | `deepseek-v4.1-flash-1017`の重み更新版   | [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214){ target="_blank" rel="noopener" } |
| `kimi-k3`                  | 2.8T         | 928K           | 最大規模のモデル。新しい`kimi-k3.1-pro`があるため、提供を終了する予定です | [moonshotai/Kimi-K3](https://huggingface.co/moonshotai/Kimi-K3){ target="_blank" rel="noopener" } |
| `kimi-k3.1-pro`            | 2.8T         | 1M             | `kimi-k3`の新バージョン                  | [moonshotai/Kimi-K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro){ target="_blank" rel="noopener" } |

パラメータ数は総パラメータ数です。`qwen3.8-27b`を除く各モデルはMoE（Mixture of Experts）モデルであり、1トークンの生成に実際に使われるパラメータ数はこれより少なくなります。コンテキスト長は、本サービスで入力に指定できるトークン数の上限であり、モデル本来の上限とは異なる場合があります。

いずれのモデルも、推論（reasoning）とFunction Callingに対応しています。

`glm-5.2`と`glm-5.3`はテキストのみに対応しています。それ以外のモデルは、テキストに加えて画像入力にも対応しています。

`glm-5.4`は、推論（思考）を無効にできません。`deepseek-v4.1-flash-1214`は、既定の設定では、`deepseek-v4.1-flash`や`deepseek-v4.1-flash-1017`より長く考えてから回答します。

!!! note

    モデルは追加・変更されることがあります。新しいバージョンのモデルの提供を始めると、古いバージョンのモデルは、約1か月後を目安に提供を終了します。早めに新しいモデルへ切り替えてください。最新の一覧は、発行したAPIキーを使って`/v1/models`から取得できます。取得方法は後述の「curlでの利用」を参照してください。

## APIキーの発行

APIキーは、理究ポータルで発行します。

[理究ポータル](https://portal.rikyu.r-ccs.riken.jp/ja/){ .md-button .md-button--primary .action-button target="_blank" rel="noopener" }

ポータルにログインし、画面上部の<span class="text-marker">APIキー</span>を選択します。<span class="text-marker">新しいキーを発行</span>のフォームで課題IDを選び、<span class="text-marker">発行</span>をクリックします。

<img width="700" alt="APIキーの発行" src="img/genai_keys.svg" style="border: 1px solid #000;">

!!! warning

    発行したキーは、発行直後に一度だけ表示されます。再表示はできませんので、安全な場所に保存してください。紛失した場合は、一覧から該当のキーを失効し、新しいキーを発行してください。

APIキーは、利用者ごとに、所属する課題ごとに1つ発行できます。発行したキーは本人のみが使用でき、同じ課題のメンバと共用することはできません。APIの利用量は、キーの発行元の課題に計上されます。複数の課題に所属している場合は、利用したい課題のキーを使用してください。

!!! warning

    APIキーは本システムを利用するための認証情報です。第三者と共有せず、ソースコードや公開リポジトリに直接記述しないでください。漏洩のおそれがある場合は、ポータルの一覧からキーを失効し、新しいキーを発行してください。

## curlでの利用

発行したAPIキーを環境変数に設定します。`OPENAI_API_KEY`は、OpenAI SDKや多くの互換ツールが既定で参照する環境変数名です。

```bash
export OPENAI_API_KEY=API_KEY
```

利用できるモデルの一覧を取得します。

```bash
curl https://api.rikyu.r-ccs.riken.jp/v1/models \
    -H "Authorization: Bearer $OPENAI_API_KEY"
```

テキストを生成します。`model`には利用するモデル名を指定します。

```bash
curl https://api.rikyu.r-ccs.riken.jp/v1/chat/completions \
    -H "Authorization: Bearer $OPENAI_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{
      "model": "qwen3.6-35b",
      "messages": [
        {"role": "user", "content": "スーパーコンピュータとは何ですか。"}
      ]
    }'
```

生成結果を逐次受け取る場合は、`stream`に`true`を指定します。

```bash
curl https://api.rikyu.r-ccs.riken.jp/v1/chat/completions \
    -H "Authorization: Bearer $OPENAI_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{
      "model": "qwen3.6-35b",
      "messages": [
        {"role": "user", "content": "スーパーコンピュータとは何ですか。"}
      ],
      "stream": true
    }'
```

## Pythonでの利用

OpenAIのPythonライブラリをインストールします。

```bash
pip install openai
```

`base_url`にエンドポイント、`api_key`に発行したAPIキーを指定します。

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.rikyu.r-ccs.riken.jp/v1",
    api_key=os.environ["OPENAI_API_KEY"],
)

response = client.chat.completions.create(
    model="qwen3.6-35b",
    messages=[
        {"role": "user", "content": "スーパーコンピュータとは何ですか。"},
    ],
)

print(response.choices[0].message.content)
```

生成結果を逐次受け取る場合は、`stream=True`を指定します。

```python
stream = client.chat.completions.create(
    model="qwen3.6-35b",
    messages=[
        {"role": "user", "content": "スーパーコンピュータとは何ですか。"},
    ],
    stream=True,
)

for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

!!! note

    本サービスのモデルは推論モデルです。回答に至るまでの思考過程は、`message.content`ではなく`message.reasoning_content`に格納されます。

## OpenAI互換アプリケーションでの利用

Cline（Visual Studio Codeの拡張機能）のように、接続先とAPIキーを設定できるアプリケーションであれば、そのまま利用できます。設定項目は次のとおりです。

| 設定項目     | 設定値                                    |
| ------------ | ----------------------------------------- |
| API Provider | OpenAI Compatible                         |
| Base URL     | `https://api.rikyu.r-ccs.riken.jp/v1`     |
| API Key      | 発行したAPIキー                           |
| Model ID     | 利用するモデル名（例：`qwen3.6-35b`）      |

項目名はアプリケーションによって異なりますが、接続先（base URL）とAPIキー、モデル名を設定できるものであれば同様に利用できます。

## 注意事項

- 1回のリクエストで生成されるトークン数の上限（`max_tokens`）は、指定しない場合32,768です。長い入力を与える場合は、入力と`max_tokens`の合計がモデルのコンテキスト長を超えないように`max_tokens`を調整してください。超えるとエラー（HTTP 400）になります。
- リクエストボディのサイズ上限は32 MBです。
- リクエストのタイムアウトは600秒です。
- 利用できるAPIは、`/v1/chat/completions`、`/v1/completions`、`/v1/responses`、`/v1/messages`、`/v1/models`です。モデルによっては、対応していないAPIがあります。

## 利用料金

当面は生成AIサービスの利用は無料です。

[はじめに](index.md)に記載の利用料金（300円/GPU時間）は、Slurmで実行する計算ジョブに対するものであり、生成AIサービスの利用は対象外です。APIの利用量は、理究ポータルの利用量のページで確認できます。
