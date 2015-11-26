# 拡張方法

## LetterWriterText コンポーネントを継承したコンポーネントを作る

## LetterWriterExtensibilityProvider コンポーネントを継承して貼り付ける
パーサーとテキストフォーマッターを差し替えることのできる仕組みを用意しているので、そのコンポーネントを使って差し替えることでカスタム実装を差し込めます。

```LetterWriterExtensibilityProvider``` コンポーネントを継承したコンポーネントを作って、下記のメンバーを適当にオーバーライドして適当に返します。

- CreateMarkupParser
- CreateTextFormatter

そして何らかのオブジェクトに貼り付け、```LetterWriterText``` コンポーネントの ```ExtensibilityProvider``` プロパティに差し込みます。