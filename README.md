# Books

所有している書籍データ（書誌情報補完済み）。

## データ

### books.csv

各種APIから取得した書誌情報を含む書籍コレクションのCSVファイル。

| カラム | 説明 | 例 |
|--------|------|-----|
| `isbn` | ISBN（あれば） | 4065332931 |
| `asin` | Amazon ASIN | B0995T3C7Q |
| `title` | 書籍タイトル | 転移学習 |
| `author` | 著者（APIで補完） | 松井孝太 |
| `publisher` | 出版社（APIで補完） | 講談社 |
| `purchase_date` | 購入日 | 2025-12-16 |
| `price` | 価格 | 3400.0 |
| `currency` | 通貨 | JPY |
| `source` | 入手元 | kindle_purchase |
| `format` | 形態 | ebook / physical |
| `status` | 状態 | owned |
| `notes` | 備考 | |
| `normalized_isbn13` | ISBN-13（正規化済み） | 9784065332931 |
| `pubdate` | 出版日 | 202312 |
| `data_source` | 取得元API | openbd / google_books / ndl / none |

### source の値

| 値 | 意味 |
|----|------|
| `kindle_purchase` | Kindleストアで購入した電子書籍 |
| `amazon_physical` | Amazonで購入した紙の本 |
| `bookstore` | 書店で購入 |
| `other_ebook` | 他の電子書籍サービス |

### data_source の値

| 値 | 意味 |
|----|------|
| `openbd` | openBDから取得 |
| `google_books` | Google Books APIから取得 |
| `ndl+openbd` | NDLサーチでISBN取得→openBDで書誌取得 |
| `ndl` | NDLサーチでISBNのみ取得 |
| `none` | 書誌情報の取得に失敗 |

## 使用API

- [openBD](https://openbd.jp/) - 日本語書籍の書誌情報
- [Google Books API](https://developers.google.com/books) - openBDにない場合のフォールバック
- [NDLサーチ](https://ndlsearch.ndl.go.jp/) - 国立国会図書館（Kindleタイトル検索用）
