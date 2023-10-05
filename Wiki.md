# ブランチの命名規則
## 基本
```
feature/<issue番号>
```


| ブランチ名 | 役割 | 使用例 | 
| ------ | ------ | ------ |
| develop | 開発中のものを置くブランチ | develop |
| feature | 新しい機能の追加や改善 | feature/feature-name, {feature-name}には追加・変更する機能を具体的に書く |
| fix | バグや不具合の修正 | bugfix/big-description, {bug-description}には修正するバグの説明 |
|test | テストやビルドの確認 | test/(version-number),{version-number}にはテストのバージョン番号 | 
| docs | ドキュメントの追加や更新 | docs/document-description, {document-description}にはドキュメントの目的や説明 |

# コミットメッセージのルール
## 基本
```
<type>: <subject(日本語)> (#issue番号)
```
例：feat: 〇〇のため、□□を追加(#9)

## type
| type name | description | 
| ------ | ------ |
| add | ちょっとしたファイル・コードの追加  |
| change | ちょっとしたファイル・コードの変更  |
| feat | 新しい機能の追加・改善 |
| fix | バグの修正 |
| docs | ドキュメントの追加・変更 |
| remove | ファイルなどの削除 |
| style | 空白、フォーマットなどスタイル変更 |
| refactor | 仕様に変更のないコード改善 |
| test | テスト関連 |
| chore | その他（カテゴライズ外のもの） |
## subject
subjectには変更の理由や目的を**日本語**で書く  