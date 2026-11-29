# Siege of Dragonspear 日本語化MOD

『Baldur's Gate: Enhanced Edition』（BGEE）の拡張DLC『Siege of Dragonspear』（SoD）を日本語化する非公式MODです。

**v0.1.0（テスト公開版）を公開中です。** Steam版（Windows 11）で導入およびSoD序盤の動作を確認済みです。

## 収録内容

- SoDの翻訳：37,011件
- BGEE本編の日本語補完：838件
- 日本語UI：773キー
- 日本語化インストーラー（既存ファイルのバックアップ機能付き）

## ダウンロード

**[BGEE-SoD-JA-v0.1.0.zip をダウンロード](https://github.com/gaiden8823/BGEE-SoD-Japanese/releases/download/v0.1.0/BGEE-SoD-JA-v0.1.0.zip)**

[リリースページ](https://github.com/gaiden8823/BGEE-SoD-Japanese/releases/tag/v0.1.0)（Pre-release）

## 対応環境

- Windows
- Baldur's Gate: Enhanced Edition 2.7.3.0
- Siege of Dragonspear 導入済み
- Python 3.10以降
- DLC統合済みの対応ゲームデータ
- 動作確認済み：Steam版、Windows 11、DLC Merger 2.1

インストーラーは英語の `dialog.tlk` のSHA-256を照合します。同じバージョン番号でも、データが異なる場合や他のMODが英語TLKを変更している場合は導入できません。

## 導入方法

1. BGEEとSoDをインストールし、ゲームを終了します。可能であればゲームフォルダーのコピーを用意してください。
2. ゲームフォルダーに有効な `sod-dlc.zip` がある場合は、[DLC Merger](https://github.com/Argent77/A7-DlcMerger/releases) をゲームフォルダーに展開し、`setup-DlcMerger.exe` を実行してSoDを統合します。DLC Merger 2.1ではインストーラー言語 `0`（English）、ゲーム言語 `7`（Japanese）、統合対象 `1`（Merge "Siege of Dragonspear" DLC）を選択します。
3. 配布用ZIP `BGEE-SoD-JA-v0.1.0.zip` を任意のフォルダーへ展開します。
4. [Python](https://www.python.org/downloads/) 3.10以降を用意し、MODを展開したフォルダーでPowerShellを開きます。
5. 次のコマンドを実行します。引数は `Baldur.exe` と `chitin.key` のあるゲームフォルダーに置き換えてください。

~~~powershell
py -3 .\install.py "D:\SteamLibrary\steamapps\common\Baldur's Gate Enhanced Edition"
~~~

6. `Installed 37849 translations` と表示されたら、同じゲームフォルダーからゲームを起動し、日本語を選択してください。

## アンインストール

ゲームを終了し、ゲームフォルダー内の `SoD-JA-backup-*` に保存された導入前の `lang` および `override` のファイルを元の場所に戻します。

`absent-before-install.txt` に記載されたファイルはMODによって新規作成されたものです。元の状態に戻す際は該当ファイルを削除してください。DLC統合そのものを取り消す場合は、使用した統合ツールの手順に従ってください。

## 検証状況・注意事項

2026年11月29日、Steam版（Windows 11）で配布用v0.1.0の導入テストを実施しました。

| 検証項目 | 結果 |
| --- | --- |
| DLC Merger 2.1によるSoD統合 | 成功 |
| 英語TLKのハッシュ照合・翻訳37,849件の適用 | 成功 |
| 導入前ファイルのバックアップ作成 | 成功 |
| ゲーム起動 | 成功 |
| SoD序盤の日本語表示・動作 | 問題なし |
| SoD全編のプレイ検証 | 未完了 |
| アンインストールの実地検証 | 未実施 |
| GOG版など他の配信元での導入 | 未検証 |

- 追加確定訳17件および `NO_EXPORT_TEXT` の個別の実表示確認は未完了です。
- テスト公開版のため、未発見の誤訳・不具合が残っている可能性があります。
- 他のMODとの互換性は保証されません。
- 配布ZIPにはゲーム本体、DLC本体、元のTLK、DLC Merger本体を同梱しません。

## 誤訳・不具合報告

[Issues](https://github.com/gaiden8823/BGEE-SoD-Japanese/issues) から報告してください。ゲームのバージョン、配信元、発生場所、該当するテキスト、エラーの内容があると調査に役立ちます。

## 権利・クレジット

本MODは非公式のファン翻訳プロジェクトです。原作ゲームおよび関連する権利は各権利者に帰属します。翻訳・既存素材の出典、クレジットおよび再配布条件は確認中です。
