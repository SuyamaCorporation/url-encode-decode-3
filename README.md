# 652 — URL エンコード/デコード + URL パース

## 機能
- `encodeURIComponent` / `encodeURI` 切替エンコード・デコード
- URL パース表示（protocol / username / password / host / hostname / port / pathname / search / hash）
- クエリ パラメータの表形式表示・キー/値編集・削除・追加
- 再構築 URL の即時生成・コピー・入力欄への戻し
- 履歴 30 件（localStorage 永続化）
- クリップボードコピー

## 使い方
1. 上部の「生文字列」「エンコード済」欄で方向ボタンを押して変換
2. 「URL パース」欄に URL を入力し「解析」で構造を表示
3. クエリ表で値を編集、`×` で削除、`+ 追加` で行追加
4. 「再構築 →」で URL を再生成、コピーまたは入力に戻す
5. 履歴欄から過去操作を確認

## 技術ノート
- Tailwind CSS CDN のみ
- localStorage キー prefix `app652_`
- バニラ JS（外部ライブラリ不使用）
- 標準 `URL` / `URLSearchParams` API 利用
- ホスト名のないテキストは `http://` を補ってパース試行

## 制限事項
- IDN（Punycode）の人間可読表示は標準 `URL` API の範囲
- マトリックス URI（`;param`）は対象外
- 同一キーの複数値は表に展開（同名で再構築時も連結される）
- 「再構築 URL」は常に `encodeURIComponent` 方式でクエリを書く

ローカル処理のみ・外部送信なし
