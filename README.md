# Siege of Dragonspear 日本語化MOD

『Baldur's Gate: Enhanced Edition』（BGEE）の拡張DLC『Siege of Dragonspear』（SoD）を日本語化する非公式MODです。

**v0.1.0（テスト公開版）を準備中です。**

## 収録内容

- SoDの翻訳：37,011件
- BGEE本編の日本語補完：838件
- 日本語UI：773キー
- 日本語化インストーラー（既存ファイルのバックアップ機能付き）

## ダウンロード

[Releases](https://github.com/gaiden8823/BGEE-SoD-Japanese/releases) に配布用ZIPを掲載予定です。

## 対応環境

- Windows
- Baldur's Gate: Enhanced Edition 2.7.3.0
- Siege of Dragonspear 導入済み
- Python 3.10以降
- DLC統合済みの対応ゲームデータ

インストーラーは英語の `dialog.tlk` のSHA-256を照合します。同じバージョン番号でも、データが異なる場合や他のMODが英語TLKを変更している場合は導入できません。

## 導入方法

1. BGEEとSoDをインストールし、ゲームを終了します。可能であればゲームフォルダーのコピーを用意してください。
2. ゲームフォルダーに有効な `sod-dlc.zip` がある場合は、[DLC Merger](https://github.com/Argent77/A7-DlcMerger/releases) をゲームフォルダーに展開し、`setup-DlcMerger.exe` を実行してSoDを統合します。
3. 配布用ZIP `BGEE-SoD-JA-v0.1.0.zip` を任意のフォルダーへ展開します。
4. [Python](https://www.python.org/downloads/) 3.10以降を用意し、MODを展開したフォルダーでPowerShellを開きます。
5. 次のコマンドを実行します。引数は `Baldur.exe` と `chitin.key` のあるゲームフォルダーに置き換えてください。

~~~powershell
py -3 .\install.py 'C:\Games\Baldur''s Gate Enhanced Edition'
~~~

6. `Installed 37849 translations` と表示されたら、同じゲームフォルダーからゲームを起動し、日本語を選択してください。

## アンインストール

ゲームを終了し、ゲームフォルダー内の `SoD-JA-backup-*` に保存された導入前の `lang` および `override` のファイルを元の場所に戻します。

`absent-before-install.txt` に記載されたファイルはMODによって新規作成されたものです。元の状態に戻す際は該当ファイルを削除してください。DLC統合そのものを取り消す場合は、使用した統合ツールの手順に従ってください。

## 検証状況・注意事項

- DLC統合済み検証用データとの照合済み。
- 公開用インストーラーを使用したゲーム画面での最終確認は未完了です。
- 追加確定訳17件および `NO_EXPORT_TEXT` の実表示確認は未完了です。
- Steam版・GOG版など、配信元ごとの互換性は未確認です。
- 他のMODとの互換性は保証されません。
- 配布予定のZIPにはゲーム本体、DLC本体、元のTLK、DLC Merger本体を同梱しません。

## 誤訳・不具合報告

[Issues](https://github.com/gaiden8823/BGEE-SoD-Japanese/issues) から報告してください。ゲームのバージョン、配信元、発生場所、該当するテキスト、エラーの内容があると調査に役立ちます。

## 権利・クレジット

本MODは非公式のファン翻訳プロジェクトです。原作ゲームおよび関連する権利は各権利者に帰属します。翻訳・既存素材の出典、クレジットおよび再配布条件は確認中です。
