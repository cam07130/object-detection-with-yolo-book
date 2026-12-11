# 『深層学習による物体検出入門 ― YOLOの基礎から実装まで』サンプルコード

本リポジトリは、書籍『深層学習による物体検出入門 ― YOLOの基礎から実装まで』（森北出版）で使用するサンプルコードを公開するためのリポジトリです。

## 書籍について

<a href="https://www.morikita.co.jp/books/mid/085941"><img src="images/cover.jpg" alt="『深層学習による物体検出入門 ― YOLOの基礎から実装まで』書影" width="210" align="right"></a>

| 項目 | 内容 |
| --- | --- |
| 書名 | 深層学習による物体検出入門 ― YOLOの基礎から実装まで |
| 著者 | 野村昌弘、田村幹太、唐堂由其（共著） |
| 出版社 | 森北出版 |
| 発行年月 | 2027年1月 |
| ISBN | 978-4-627-85941-8 |

<br clear="right">

### 内容紹介

代表的な物体検出モデルであるYOLO（You Only Look Once）を軸に、深層学習による物体検出の基礎理論、モデルの進化、実装方法を体系的に解説する書籍です。YOLOの使い方だけでなく、各バージョンの設計思想と課題をたどることで、新しいモデルや論文を自力で読み解き、評価できるようになることを目指しています。

<details>
<summary>目次</summary>

- **第Ⅰ部　基礎編：物体検出を知る**
  - 第1章　物体検出とは
  - 第2章　深層学習の基礎
  - 第3章　物体検出の基礎概念
- **第Ⅱ部　理論編：YOLOの仕組みと進化を知る**
  - 第4章　YOLOv1：1段階検出の革新
  - 第5章　アンカーベース時代の進化（YOLOv2～v4）
  - 第6章　YOLOv5：実装基盤の転換と実用性の向上
  - 第7章　YOLOX：アンカーフリーへの転換
  - 第8章　YOLOv8：統合フレームワークの確立
  - 第9章　YOLO11/26：現代のYOLO
- **第Ⅲ部　実装編：YOLOを動かす**
  - 第10章　開発環境の構築
  - 第11章　推論の実践
  - 第12章　学習の実践
  - 第13章　カスタムデータセットでの学習
  - 第14章　モデルのエクスポート
  - 第15章　YOLOモデルのWebアプリケーション化
- **第Ⅳ部　発展編：物体検出の未来を知る**
  - 第16章　物体検出の未来を知る

</details>

### 購入

- [森北出版（書籍ページ）](https://www.morikita.co.jp/books/mid/085941)
- [Amazon.co.jp](https://www.amazon.co.jp/dp/4627859414)

### 正誤表・サポート

- 書籍の正誤情報は、[森北出版の書籍ページ](https://www.morikita.co.jp/books/mid/085941)の「正誤表」タブで公開されます。
- サンプルコードの不具合や質問は、本リポジトリの[Issues](https://github.com/cam07130/object-detection-with-yolo-book/issues)でお知らせください。

## 動作確認環境

本書のサンプルコードは、次の環境で動作を確認しています。

- Python 3.12.13
- Ultralytics 8.4.216
- PyTorch 2.11.0+cu128

PyTorchの導入方法は、OS、GPU、CUDA環境によって異なります。GPUを利用する場合は、使用する環境に合ったPyTorchを先にインストールしてください。

## セットアップ

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Windowsでは、仮想環境の有効化に次のコマンドを使用します。

```powershell
.venv\Scripts\activate
```

`requirements.txt`は、Ultralyticsの最新版をインストールします。将来のバージョンでサンプルコードが動作しない場合は、動作確認済みのバージョンを指定してインストールしてください。

```bash
pip install ultralytics==8.4.216
```

## 章別サンプル

| 章 | 章タイトル | サンプル |
| --- | --- | --- |
| 第10章 | 開発環境の構築 | [開発環境の構築](chapter10/01_environment_setup.ipynb) |
| 第11章 | 推論の実践 | [基本的な推論](chapter11/01_basic_inference.ipynb)、[検出結果の取得と保存](chapter11/02_results_and_export.ipynb)、[バッチ処理と推論速度](chapter11/03_batch_and_speed.ipynb) |
| 第12章 | 学習の実践 | [基本的な学習](chapter12/01_basic_training.ipynb)、[学習オプション](chapter12/02_training_options.ipynb)、[学習の再開と実験管理](chapter12/03_resume_and_results.ipynb) |
| 第13章 | カスタムデータセットでの学習 | [カスタムデータセットの学習](chapter13/01_custom_dataset_training.ipynb)、[data.yaml](chapter13/data.yaml) |
| 第14章 | モデルのエクスポート | [ベンチマーク](chapter14/01_benchmark.ipynb)、[ONNXとOpenVINO](chapter14/02_onnx_and_openvino.ipynb)、[TensorRT](chapter14/03_tensorrt.ipynb) |
| 第15章 | YOLOモデルのWebアプリケーション化 | [Webアプリ](chapter15/) |

## Notebookの使い方

Notebookには、第11〜14章のコード例と、各章の代表的なCLI例を掲載順に収録しています。先頭からすべて一括実行するのではなく、書籍の説明を確認しながら必要なセルを実行してください。

- モデルの学習には時間がかかるため、GPUを利用できる環境を推奨します。
- カスタムデータセットを使う例では、Notebook内のパスを実際のデータセットに合わせて変更してください。
- TensorRTの実行には、CUDAに対応したNVIDIA GPUとTensorRT環境が必要です。
- エクスポートに必要なパッケージは、選択した形式に応じて追加でインストールされる場合があります。

## モデルとデータセット

学習済みモデル、大規模なデータセット、学習結果はリポジトリに含めません。Ultralyticsの学習済みモデルは、各サンプルの初回実行時にダウンロードされます。

## ライセンス

本リポジトリのサンプルコードは、[GNU Affero General Public License v3.0](LICENSE)のもとで公開します。

本リポジトリは、オープンソース版の[Ultralytics](https://github.com/ultralytics/ultralytics)を依存関係として利用します。Ultralyticsには、GNU Affero General Public License v3.0または契約に基づくEnterprise Licenseが適用されます。詳しくは[Ultralyticsのライセンス情報](https://www.ultralytics.com/license)を確認してください。

Ultralyticsのソースコード、学習済みモデル、データセット、画像は本リポジトリに同梱していません。これらを利用する場合は、それぞれの利用条件を確認してください。

書影（`images/cover.jpg`）の著作権は森北出版株式会社に帰属し、上記ライセンスの対象外です。
