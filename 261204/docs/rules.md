# 評価基準 / Evaluation Criteria

## 採点方法 / Scoring

**日本語:** 100点満点。項目ごとに、できていれば満点、できていなければ0点です。先生がコードとブラウザの表示を見て採点します。

**English:** The total is 100 points. Each item receives either its full point value if completed or 0 points if not. The teacher will grade by reviewing the code and the browser display.

## 規約 / Coding Rules — 30 points

| 項目 / Criterion | 見方 / Check | 点 / Points |
|---|---|---:|
| JavaScriptを使っていない / No JavaScript is used | コード / Code | 4 |
| 外部ファイル・画像を読み込んでいない / No external files or images are loaded | コード / Code | 4 |
| `style`属性・`!important`・`<br>`を使っていない / No `style` attributes, `!important`, or `<br>` tags are used | コード / Code | 3 |
| 色は`:root`のCSS変数にまとめている / Colors are defined as CSS variables in `:root` | コード / Code | 4 |
| セレクタはclass 1つで書いている / Selectors use one class each | コード / Code | 5 |
| classが全部BEMの形 / All class names follow BEM | コード / Code | 3 |
| 今いるページのナビに`--current`が付いている / The current page's navigation item has `--current` | コード / Code | 3 |
| 見出しがヘッダーに隠れない（`scroll-padding-top`など） / Headings are not hidden behind the header (for example, use `scroll-padding-top`) | コード / Code | 2 |
| せまいときに折り返す（`flex-wrap`など） / Content wraps on narrow screens (for example, use `flex-wrap`) | コード / Code | 2 |

## メールの変更 / Required Content Changes — 25 points

| 項目 / Criterion | 見方 / Check | 点 / Points |
|---|---|---:|
| ナビが「トップ・人気のパン・お店について・ご予約」の4つ（2ページとも） / Navigation has four items—Top, Popular Breads, About the Bakery, and Reservations—on both pages | コード / Code | 5 |
| 電話番号をのせていない / No phone number is shown | コード / Code | 5 |
| 「人気」が「クロワッサン」に付いている / The “Popular” badge is attached to the croissant | コード / Code | 5 |
| パン教室の料金に「マンスリー（月4回）」がある / The bread class pricing includes “Monthly (4 sessions per month)” | コード / Code | 5 |
| お知らせが新しい順 / News items are ordered newest first | コード / Code | 5 |

## 依頼書の内容 / Required Page Content — 25 points

| 項目 / Criterion | 見方 / Check | 点 / Points |
|---|---|---:|
| `<title>`が依頼書のとおり（2ページ） / The `<title>` matches the brief on both pages | コード / Code | 2 |
| 2ページとも`css/style.css`を読み込み、`lang="ja"` / Both pages load `css/style.css` and use `lang="ja"` | コード / Code | 2 |
| ヘッダーが上に残り、ボタンでフォームへ移動する / The header stays at the top, and a button links to the form | コード / Code | 3 |
| 人気のパン：3枚・文言どおり。「人気」はModifierとし、`position: absolute` / Popular breads: three cards with the specified text; “Popular” uses a BEM modifier and `position: absolute` | コード / Code | 3 |
| お客様の声：3つ・文言どおり / Customer testimonials: three items with the specified text | コード / Code | 2 |
| お知らせ：3つ・`<time datetime>`の形 / News: three items using `<time datetime>` | コード / Code | 3 |
| よくある質問：`<details>`と`<summary>`で3つ / FAQ: three items using `<details>` and `<summary>` | コード / Code | 3 |
| フォーム：メール欄・選ぶ欄（3つ）・メッセージ・送信、labelとidが合っている / Form: email field, select field with three options, message, and submit; each label matches its field ID | コード / Code | 3 |
| お店について：紹介文・料金の表・スタッフ・アクセスの表 / About page: introduction, pricing table, staff, and access table | コード / Code | 3 |
| フッター：住所・最寄り駅・©（2ページとも） / Footer: address, nearest station, and © on both pages | コード / Code | 1 |

## デザインカンプどおり / Match the Design Mockup — 15 points

| 項目 / Criterion | 見方 / Check | 点 / Points |
|---|---|---:|
| ヘッダー：店名が左・ナビが右、最後の1つだけボタンの形 / Header: bakery name on the left, navigation on the right, and only the last navigation item styled as a button | 見た目 / Appearance | 2 |
| メインビジュアル：2列、左に文字（左寄せ）・右に色の四角 / Hero: two columns, left-aligned text on the left, and a colored rectangle on the right | 見た目 / Appearance | 2 |
| 「人気」のバッジがカードの左上 / The “Popular” badge is at the top-left of the card | 見た目 / Appearance | 2 |
| お客様の声：3列、だれの声かが右下 / Testimonials: three columns, with each speaker's name at the bottom-right | 見た目 / Appearance | 2 |
| お知らせとよくある質問が横に2列、日付が左 / News and FAQ are arranged in two side-by-side columns, with dates on the left | 見た目 / Appearance | 2 |
| フッター：3列＋いちばん下に©（中央） / Footer: three columns, with © centered at the very bottom | 見た目 / Appearance | 2 |
| お店について：ページ名の帯（左寄せ）、値段が右寄せ、スタッフが2列で左に丸 / About page: left-aligned page-title band, prices aligned right, and staff in two columns with circular images on the left | 見た目 / Appearance | 3 |

## 提出 / Submission — 5 points

| 項目 / Criterion | 見方 / Check | 点 / Points |
|---|---|---:|
| 日付フォルダに`index.html`・`about.html`・`css/style.css`がある / The dated folder contains `index.html`, `about.html`, and `css/style.css` | 見た目 / Appearance | 2 |
| 区切りごとのコミットが3回以上ある（GitHubの履歴） / There are at least three commits for separate milestones (check GitHub history) | 見た目 / Appearance | 3 |

---

**合計 / Total: 100 points**
