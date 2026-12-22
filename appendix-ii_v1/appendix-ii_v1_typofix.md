# Appendix II v0 → v1 修正点一覧

> **この文書の役割**: [[appendix-ii_v0_full]]（v0＝diplomatic 転写）→ [[appendix-ii_v1_full]]（v1＝理解補助）の
> **修正点の一覧**。v1 の本文・図コードそのものは v1_full にあり、ここには再掲しない。canon は v0／原典 PDF。
> 方針は「可能な限り正しく直し、設計＝バグ（v2＝Kay 質問）だけ残す」。
>
> **表の読み方**: `v0（印刷）` 列が印刷字面、`v1（修正後）` 列が直した形。
> 変更の向きは列の位置で示し、説明は散文で書く（One Pager は記号を多用するので、説明欄で記号をメタ記法に
> 使わない）。**1つの置換＝1行**。同じ置換が複数箇所に出るものだけ1行にまとめ、箇所は説明欄に列挙する。

---

## 全体にかかる表記正規化（誤植の修正ではない）

以下は「印刷の誤り」ではなく v0 と v1 の**表記方針の違い**。個々の行では再掲しない。

- **代入記号**: v0 は diplomatic 方針で印刷を ASCII の `<-` として写す。v1 は字形どおり `←` を用いる。
  本文・LISP 例・図コードの全ての代入が該当。
- **引用符**: v0 は直線引用符（`"..."`）、v1 は活字の曲線引用符（`“...”`）。LISP 例のコメント等。
- **NIL の大小文字（2026-07-16 追加）**: 値としての nil は `TRUE`・`FALSE` に倣い大文字 `NIL` に
  統一（eval の `'result ← nil` が該当）。判定述語は `null(…)` の綴りに統一（B-2 参照）。
  値＝`NIL`・述語＝`null(…)` の使い分けは Smalltalk-72 と同じ規約。
- いずれも意味は不変で、誤りの修正ではない。

---

## A. 本文・LISP 例・図表の修正（1行1項目）

### A-1. head/tail 混同族（誤って head と tail を取り違えた箇所）

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| LISP 例 `¤tl` 行コメント | `replaca and cdr` | `replacd and cdr` | `tl` は cdr にあたるので REPLAC**D**。直前の `¤hd` 行の `replaca and car` は正しく、変更しない |
| 本文 `c hd ← 3+4` の説明・変数名 | 「instance variable `t`」 | 「instance variable `h`」 | `hd`（head）の例なので head 側の変数 `h` |
| 本文 `c hd ← 3+4` の説明・返値式 | `^:t` | `^:h` | 同上。head 側の変数を返す |

### A-2. LISP 例の落ちた記号の補完と RPLACA の綴り

| 箇所                 | v0（印刷）                        | v1（修正後）                        | 説明                                             |
| ------------------ | ----------------------------- | ------------------------------ | ---------------------------------------------- |
| `¤hd` 枝の代入         | `(¤←  (^:h)^h)`               | `(¤← » (^:h) ^h)`              | eyeball `¤←` の後に then 記号 `»` が落ちているので補う        |
| `¤tl` 枝の then 記号   | `(¤←  (:t)^t)`                | `(¤← » (^:t) ^t)`              | 同じく `¤←` の後の `»` を補う                           |
| `¤tl` 枝の send-back | `(:t)`                        | `(^:t)`                        | `¤hd` 枝の `(^:h)` と対称化。印刷で落ちた send-back `^` を復元 |
| `¤length` 枝        | `(t isPair  (^1+t length) 1)` | `(t isPair » (^1+t length) 1)` | `isPair` の後の then 記号 `»` を補う                   |
| `¤length` 枝の else 値 | `… (^1+t length) 1)`          | `… (^1+t length) ^1)`          | 裸の `1` は send-back `^` の脱落。本文§IV の Pair 定義の同箇所と共通の誤記（sumim 判定 2026-07-17・[[ehs_iv_pair]]） |
| コメント ／ 本文          | replaca ／ REPLACA             | rplaca ／ RPLACA                | LISP 1.5 での正しい綴り                               |

### A-3. 自明な語の誤植

| 箇所                    | v0（印刷）            | v1（修正後）            | 説明                                           |
| --------------------- | ----------------- | ------------------ | -------------------------------------------- |
| 要約 2番目                | `addess`          | `address`          | 自明                                           |
| 要約 6番目                | `cl6.alss`        | `class`            | 高倍率でも `cl6.alss` と読める組版の崩れだが、文脈上明らかに `class` |
| Fig 11A.1 quote 行     | `overides`        | `overrides`        | 自明                                           |
| 本文                    | `show of`         | `show off`         | 自明                                           |
| Fig 11A.2 `to` 行・空白詰め | `likeLOGO`        | `like LOGO`        | 自明                                           |
| Fig 11A.2 `to` 行・所有格  | `from it message` | `from its message` | 自明                                           |

### A-4. 句読点の整形

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| 本文 `+` `*` の列挙 | `(like +, or *)` | `(like + or *)` | 余分なカンマを除去 |
| 本文 the new sending | `the new sending , as` | `the new sending, as` | カンマ前の余分な空白を詰める |
| Fig 11A.2 fence 行 | `receiver; starts` | `receiver, starts` | セミコロンをカンマに |
| 要約の各箇条書き | 終端の句点欠落 | 句点を補う | 複数箇所 |

---

## B. 図コード（Figure 11A.3・metacode）の修正（1行1項目）

### B-1. 環境変数 e の脱字補完（`●MSG` などの前に落ちた `e`）

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| eval 1行目 | `null(●MSG)` | `null(e●MSG)` | 先頭の `e` が脱落。他行の `e●MSG` と揃える |
| eval 3行目 | `atom(●MSG)` | `atom(e●MSG)` | 同じく `e` の脱落 |
| apply 3行目 | `length(MSG)` | `length(e●MSG)` | 同じく `e` の脱落。sender の `e●MSG` の長さを `e●PC` と比べる |

### B-2. 綴りの誤植

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| eval 1行目・fall-through Table の SELF と MSG・fromEYE（計4箇所） | `reuslt` | `result` | 同一の綴り誤植が4箇所 |
| eval 2行目 | `escale` | `escape` | 自明 |
| eval 3行目・4行目（計2箇所） | `the` | `then` | atom 分岐と notlist 分岐 |
| apply 3行目 goto 先 | `dispathrtn` | `dispatchrtn` | ラベル自体は `dispatchrtn:` で正しい |
| ラベル | `fromTURE` | `fromTRUE` | dispatchrtn の case は `FROMTRUE`/`fromTRUE` で正しい |
| » Table の RTN | `FROMTTRUE` | `FROMTRUE` | `TT` の重複 |
| metacode ⦂ の判定述語 | `nil(` | `null(` | 判定述語は eval 1行目が `null(` と綴っている。⦂ だけ述語を `nil(` と綴るのは揺れなので統一。値は `NIL`（表記正規化の節を参照）、述語は `null(…)`——Smalltalk-72 と同じ規約（2026-07-16 追加） |

### B-3. 区切り記号の欠落・誤りの補正

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| evlist の MSG 行の行末 | `…PC)`（誤った `)`・カンマ無し） | `…),`（`)` を消し RTN との区切りカンマに） | v0 は MSG の値の後を `)` で閉じてしまい、続く `RTN` との間にカンマも無い。`)` を除いてカンマで区切る（MSG の値自体の添字は B-7 参照） |
| apply 2行目 | `e●PC ← e●PC + 1`（行末なし） | `e●PC ← e●PC + 1;` | 行末のセミコロンを補う |
| » Table の CLASS 行 | `CLASS   MESSENGER,` | `CLASS,  MESSENGER,` | CLASS の後のカンマを補う |
| » Table の SELF 行 | `SELF    result,` | `SELF,   result,` | SELF の後のカンマを補う |

### B-4. フィールド名の統一

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| 本体コード全体（evlist・apply・» Table・fall-through Table・fromTRUE） | `SENDER` | `SNDR` | ページ間で `SENDER`/`SNDR` が揺れる同一フィールド。metacode 側の `SNDR` に統一 |

### B-5. GLOBAL への `e` 補完

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| » Table・通常 send（fall-through）Table（計2箇所） | `GLOBAL, GLOBAL` | `GLOBAL, e●GLOBAL` | evlist の書き方に統一。大域の意味論は Appendix II の対象外ゆえ差は読み込まない |
| fromEYE の putvalue | `E●GLOBAL` | `e●GLOBAL` | 大文字 `E` は環境変数 `e` の誤植 |

### B-6. PC 初期値

| 箇所 | v0（印刷） | v1（修正後） | 説明 |
|------|-----------|-------------|------|
| » Table の PC 行 | `PC, t` | `PC, 1` | 新しい部分評価は先頭から始まる（他 Table も `1`）。`t` は他に現れない |

### B-7. MSG 添字の略記を全形へ統一

v0 には2種類の略記がある。丸括弧の `MSG(PC)` と、中黒つなぎの `MSG●PC`。どちらも「その MSG と同じ
文脈の PC 番目のトークン」を指す。v1 は全て全形 `MSG●(その文脈●PC)` に展開する。代入式の正規化。

| 箇所                          | v0（印刷）                | v1（修正後）                            |
| --------------------------- | --------------------- | ---------------------------------- |
| evlist の MSG 行              | `e●MSG●PC`            | `e●MSG●(e●PC)`                     |
| apply の `'.` 判定             | `e●MSG●PC`            | `e●MSG●(e●PC)`                     |
| apply の `'»` 判定             | `e●MSG●PC`            | `e●MSG●(e●PC)`                     |
| » Table の MSG 行             | `e●MSG●PC`            | `e●MSG●(e●PC)`                     |
| escapes の select            | `e●MSG●PC+1`          | `e●MSG●(e●PC)+1`                   |
| metacode `to ¤`（sender 側）   | `e●SNDR●MSG(PC)`      | `e●SNDR●MSG●(e●SNDR●PC)`           |
| metacode `to ¤`（receiver 側） | `e●SNDR●SNDR●MSG(PC)` | `e●SNDR●SNDR●MSG●(e●SNDR●SNDR●PC)` |
| metacode `to ⦂ p v`（1行目）    | `e●SNDR●SNDR●MSG●PC`  | `e●SNDR●SNDR●MSG●(e●SNDR●SNDR●PC)` |
| metacode `to ⦂ p v`（1行目）    | `v ←`                 | `e●'v ←`                           |
| metacode `to ⦂ p v`（2行目）    | `e●SNDR●MSG●PC`       | `e●SNDR●MSG●(e●SNDR●PC)`           |
| metacode `to ⦂ p v`（4行目）    | `e●p ←`               | `e●'p ←`                           |

### B-8. metacode の込み入った確定

| 箇所 | v0（印刷）／旧 | v1（修正後） | 説明 |
|------|--------------|-------------|------|
| metacode 3定義目 | `to : p v` | `to ⦂ p v` | 直前に `to : p` が既にある。3定義目は Fig 11A.1 の `⦂`（unval-bind）で、`:` は二重定義を招く印刷誤植 |
| `to ^ b` の代入先レジスタ | `'return` | `'result` | 送信結果レジスタは `result`。`return` は他に現れない。機構そのものは下記 C 参照。**再審確定（2026-07-18 sumim）**: 誤記で確定——`e`・`result` と異なり印刷冒頭に存在の言明が無い・第三のレジスタと読んでも読み手が印刷に存在せず何も解決しない（詳細は [[onepager_v2_draft]] 監査所見2） |

### B-9. eval 分岐の `e●MSG`——添字の全脱落を全形へ展開（2026-07-18 追加）

eval の4分岐は字面上 `e●MSG`（メッセージ**全体**）を検査するが、字義どおりに読むと
「トークンを1個ずつ新しい Messenger に包んで評価する」別の機械になり、**同じ紙面の
metacode の参照深度（`e●SNDR●SNDR` の2段）と矛盾する**（包みの分だけ深度がずれ、
`¤` の照合が届かない）。同種の検査を fence・`»`・escapes は `e●MSG●PC` と添字つきで
印刷しており、eval の裸の `e●MSG` は B-7 の略記2種（`MSG●PC`・`MSG(PC)`）の**添字が
完全に落ちた第三の形**と読める。3点照合（2026-07-18・[[onepager_v2_draft]]の
「3点照合の結果」照合1）で発見し、誤記（略記の展開漏れ）と確定。検証台は当初から
この読みで実装されており挙動の変化はない。

| 箇所 | v0（印刷・B-1/B-2適用後） | v1（修正後） |
|------|-----------|-------------|
| eval 1行目・判定 | `null(e●MSG)` | `null(e●MSG●(e●PC))` |
| eval 2行目・判定 | `escape(e●MSG)` | `escape(e●MSG●(e●PC))` |
| eval 3行目・判定 | `atom(e●MSG)` | `atom(e●MSG●(e●PC))` |
| eval 3行目・lookupvalue の引数 | `lookupvalue(e,e●MSG)` | `lookupvalue(e,e●MSG●(e●PC))` |
| eval 4行目・判定 | `notlist(e●MSG)` | `notlist(e●MSG●(e●PC))` |
| eval 4行目・代入 | `'result ← e●MSG` | `'result ← e●MSG●(e●PC)` |

---

## C. v1 で直さず残したもの（＝v2・Kay 質問候補）

| 箇所 | 内容・残す理由 |
|------|---------------|
| send-back `^` の非対称 | sender へ `e` を戻していない。本文が述べる sender/receiver 両 PC の対称設計と不一致で、バグとして残す。原本は失われ本稿は記憶からの再構成である旨（return 実装を含めオリジナル非反映の可能性）を Kay 自身が述べる（[fonc 返信](https://www.mail-archive.com/fonc@vpri.org/msg03121.html)）。詳細は v1_full のコード内コメント参照 |

---

## D. v0 と v1 の未整合（誤植修正ではない）

2026-07-06 に v0_full と v1_full を全文突き合わせて発見した、修正一覧では説明できない差異。

- **✅ 解消（2026-07-06）: v1_full に Appendix II 冒頭の段落を復元**。v0_full（p.566 冒頭）の「When I set
  out to win the bet, I realized that many of the details … COND can be defined like any other subpart.」の
  段落が v1_full から脱落していた（見出しの直後がいきなり「One way to do this …」で始まっていた）。誤植
  修正ではなく元 OCR 版からの脱落。v0_full の字面を v1 の表記（曲線引用符・`_..._` 斜体）で転記して復元済み。
