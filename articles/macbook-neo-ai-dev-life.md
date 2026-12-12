---
title: "MacBook Neo（8 GB）で個人開発：ローカル環境とAIエージェントの活用"
emoji: "⚡"
type: "tech"
topics: ["macos", "python", "nextjs", "ai", "個人開発"]
published: true
---

MacBook Neo（A18 Pro、メモリ 8 GB、SSD 256 GB）を開発用のメインマシンとして使い、開発環境の構成と、家計簿アプリを作った際の工夫をまとめました。Docker を常時起動せず、必要なツールをローカルで動かしながら、Hermes Agent と Orca も開発に利用しています。

メモリや発熱に制約のある環境で、どのような構成が使いやすかったかを、実測値やコード例とあわせて紹介します。

---

## 1. はじめに：ファンレス機で開発環境を軽量化する

ファンレス・モバイル機で開発する際、課題になりやすいのは熱制御によるクロック低下とメモリ・バッテリーの圧迫です。8 GB のユニファイドメモリでは、Docker Desktop（常時 1–2 GB）、VS Code 拡張群、各言語のランタイムが常駐するとスワップが発生しやすくなります。実測では `docker compose up` 実行時にスワップが 2 GB を超え、本体表面温度が 42 ℃ まで上昇してビルド時間が伸びる傾向がありました。

そこで、次の3点を方針にしました：
1. **仮想化の抑制**: Docker などの常駐デーモンを使わず、OS 上で直接プログラムを実行する。
2. **AI エージェントの活用**: 作業の切り替えや定型作業を AI エージェントに任せる。推論処理は外部 LLM API（Gemini / OpenAI 等）へ委譲し、ローカルマシンのリソースはエージェントの制御・ファイル操作・シェル実行に絞る。
3. **バックエンドレス設計**: 専用のバックエンドサーバーや DB を置かず、ブラウザのモダン API で完結するクライアントアプリにする。

---

## 2. Dockerを使わないMacの開発環境

まずは開発の土台となるランタイム環境の構築です。コンテナを使わず、Apple Silicon の上で直接実行します。

### Python環境：uvによる依存関係の管理
Python の依存関係管理には、Rust 製のパッケージマネージャーである [`uv`](https://github.com/astral-sh/uv) を使っています。依存関係の解決やインストールが速く、待ち時間を短縮できました。

- **設定と運用例**（`pyproject.toml` + `uv sync` の構成）:
  ```toml
  # pyproject.toml
  [project]
  name = "my-project"
  version = "0.1.0"
  requires-python = ">=3.15"
  dependencies = [
    "requests>=2.32",
    "pydantic>=2.9",
  ]

  [tool.uv]
  dev-dependencies = [
    "pytest>=8.3",
    "ruff>=0.6",
  ]
  ```
  ```bash
  # 仮想環境の作成と同期
  uv venv .venv --python 3.15
  uv sync --compile-bytecode
  ```
- **実測の傾向**: ファイルマウントを介さずに直接実行できるため、ローカルでのスクリプト実行やテスト時のオーバーヘッドを抑えられます。また、Apple Silicon の Metal / MLX を利用するライブラリ（`mlx-lm` など）を動かす際も、ネイティブバイナリとして直接動作します。

### Node.js／フロントエンドの環境管理
グローバル領域へ無闇にパッケージを入れず、プロジェクト単位の `node_modules` と `package.json` で管理しています。パッケージマネージャーは `corepack enable` でバージョンを固定し、ローカルでの開発サーバー起動やビルドを行っています。

---

## 3. AIエージェント（Hermes Agent & Orca）の活用

リソースが限られた環境では、人が定型作業や作業状況の管理に費やす時間を減らすことが重要です。導入しているのは、ローカル環境を操作する AI エージェントフレームワーク [`Hermes Agent`](https://github.com/NousResearch/hermes-agent) と、マルチボットを統括するオーケストレーションランタイム **Orca** です。

### 主な機能
1. **シェルとファイルの操作**: チャットで指示するだけでなく、シェルや Git などの操作も行えます。
2. **会話履歴の要約**: 会話履歴を要約し、長い作業で扱う情報量を調整します。※要約によって古い情報が省略される点には注意が必要です。
3. **設定とスキルの保持**: ユーザーの好みや環境の前提を `MEMORY.md` や `skills/` に記録し、次のセッションでも参照しやすくなります。

### マルチボットによる役割分担
ローカルマシンに負荷をかけないよう、推論は外部 API に逃がしつつ、次のような体制で作業を分担しています。

```mermaid
flowchart LR
    subgraph Local["MacBook Neo (Local)"]
        Orca[("Orca Runtime")]
        HermesBOT["HermesBOT\n(インフラ・進捗管理)"]
    end
    subgraph External["External LLM APIs"]
        LLM1["Gemini / OpenAI / etc."]
    end
    subgraph Workers["Remote / Isolated Workers"]
        CodexBOT["CodexBOT\n(実装・リファクタ)"]
        PiBOT["PiBOT\n(フォールバック)"]
    end

    User((人間)) -->|指示・レビュー| Orca
    Orca -->|委譲| HermesBOT
    Orca -->|コーディング依頼| CodexBOT
    Orca -.->|トークン枯渇時| PiBOT
    HermesBOT -->|ファイル操作・診断| FileSystem(File System)
    CodexBOT -->|推論| LLM1
    PiBOT -->|推論| LLM1
```

- **HermesBOT（インフラ・進捗管理）**:  
  日報管理、**[Obsidian](https://obsidian.md/)** Vault（Zettelkasten / デイリーノート）の構造化、環境の診断や進捗管理を担当します（筆者環境での名称）。
- **CodexBOT / PiBOT（実装補助）**:  
  実装やリファクタリングの作業を、Git の独立したワークツリー（`git worktree`）上で並行して進めます。
- 人間は方針の決定とコードレビューを担当し、複数の作業を分担して進めやすくなっています。

---

## 4. 家計簿アプリ「Kakeibo」の設計と実装

上記の環境で作成したのが、**[Next.js](https://nextjs.org/)** 15.5 + React 19（App Router）製のローカル向け家計簿アプリ **[Kakeibo](https://github.com/moemidori/kakeibo)** です。

### データの読み書きとFile System Access API
データの読み書きには **[File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API)** を使っています。

| ブラウザ | 対応状況 | フォールバック |
|----------|----------|----------------|
| Chrome / Edge | 対応 | 不要 |
| Firefox | 非対応 | Blob ダウンロード / ファイル選択ダイアログ |
| Safari | 非対応 | 同上 |

- **実装の概要**:  
  対応ブラウザでは、ローカルの CSV ファイル（例: `kakeibo_data.csv`）を直接読み書きできます。専用の DB サーバーを用意する必要はありません。

- **コード例**:  
  ```typescript
  async function loadLocalCSV(): Promise<string[][]> {
    try {
      const [fileHandle] = await window.showOpenFilePicker({
        types: [{ description: 'CSV Files', accept: { 'text/csv': ['.csv'] } }],
      });
      const file = await fileHandle.getFile();
      const text = await file.text();
      return parseCSV(text);
    } catch (e) {
      if (e instanceof DOMException && e.name === 'AbortError') return []; // キャンセル時
      throw e;
    }
  }

  async function saveLocalCSV(fileHandle: FileSystemFileHandle, csv: string): Promise<void> {
    const writable = await fileHandle.createWritable();
    await writable.write(csv);
    await writable.close();
  }
  ```
  ※ TypeScript 環境では `@types/wicg-file-system-access` の導入や型定義が必要になる場合があります。

### UIと機能
- **[Recharts](https://recharts.org/)** を利用し、月次推移のバーチャートやカテゴリー別円グラフを描画しています。
- 入力データは自動保存され、不要な再レンダリングを減らすようにしています。

---

## 5. まとめ

今回は、MacBook Neo（メモリ 8 GB）で使っている開発環境と、家計簿アプリの構成を紹介しました。

- Docker を常時起動せず、必要な開発ツールをローカルで使う。
- Hermes Agent と Orca を、定型作業や実装の補助に使う。
- 家計簿アプリのデータを、対応ブラウザの File System Access API でローカルファイルに保存する。

今回の構成では、Next.js のビルドは約 30 秒以内、スワップはほとんど発生せず、表面温度は 35 ℃ 以下でした。使うツールや作業内容によって結果は変わりますが、今回の構成は日常の個人開発に利用できています。同程度のメモリ環境で開発する方の参考になれば幸いです。