# ブランチの命名規則
## 基本
```
feature/<issue番号>
```


| ブランチ名 | 役割 | 使用例 | 
| ------ | ------ | ------ |
| main | 本番リリース用 | main |
| develop | 開発中のものを置くブランチ | develop |
| feature | 新しい機能の追加や改善 | feature/<issue番号> 対応するissue番号を書く（#47) |
| fix | バグや不具合の修正 | fix/<issue番号> 対応するissue番号を書く（#47) |
|test | テストやビルドの確認 | test/<issue番号> 対応するissue番号を書く（#47) | 
| docs | ドキュメントの追加や更新 | docs/<issue番号> 対応するissue番号を書く（#47) |

# コミットメッセージのルール
## 基本
```
<type>: <subject(日本語)> (#issue番号)
```
例：feat: 〇〇のため、□□を追加 #74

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
