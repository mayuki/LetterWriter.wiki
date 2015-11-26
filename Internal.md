# 流れ
1. マークアップをパースして内部テキスト構造
2. テキストのフォーマッティング
3. フォーマット済みのテキストを描画
  1. 描画の仕方は実装に依存/LetterWriter.Coreの範疇にない

## マークアップのパース
- LetterWriterMarkupParser: テキストをパースして内部テキスト構造(TextSource)に変換するクラス

## マークアップ解析後のテキスト構造
- TextSource: TextRunを保持する入れ物(文章そのもの)
  - TextRun: テキストの中の要素を表すクラス
    - LineBreak: 改行を表す要素
    - TextCharacters: 文字列を表す要素
      - TextCharactersRubyGroup: ルビ文字を持つ文字列を表す要素
    - TextModifier: テキストの装飾を表す要素
    - TextEndOfSegment: テキストの装飾の終了を表す要素

## テキストのフォーマッティング
- TextFormatter: TextSourceを元にテキストのレイアウト・フォーマットを行い、TextLineを返す
- TextModifierScope: TextModifierを元にスタイルのスコープを保持するクラス(ネスト可能)
- GlyphProvider: Glyph(文字)を取り出すプロバイダークラス
  - Glyph: フォントから取り出した文字の情報

## フォーマット済みのテキスト
- TextLine: フォーマット済みのテキストを保持する一行を表すクラス
  - GlyphPlacement: Glyphの位置を保持するクラス

# プラットフォーム依存
- IGlyph
- GlyphProvider
- TextFormatter
- TextModifier
- TextModifierScope
