
# 5.01 en for Groonta-talk

```
Hi,

Mroonga 5.01 has been released!

Mroonga is a MySQL storage engine that supports fast
fulltext search and geolocation search. It is CJK ready.
It uses groonga as a storage and fulltext search engine.

  http://mroonga.org/docs/news.html#release-5-01
  http://mroonga.org/en/blog/2015/03/29/release.html

Document:  http://mroonga.org/docs/
Install:   http://mroonga.org/docs/install.html
Upgrade:   http://mroonga.org/docs/upgrade.html

Topics

*
*

#

TODO

## Improvements
## Fixes
## Thanks

```

# 5.01 ja for groonga-dev

* MySQL 5.7はビルドできるようになったよ、という案内をする。なので試してフィードバックをもらいたい旨を書いておこう。
* InnoDB FTSと比較してみてね、というのもいれておきたい(すとうさん曰く)

```
今日は肉の日(3/29)ですね。Mroonga 5.01をリリースしました！

  http://mroonga.org/ja/docs/news.html#release-5-01

ドキュメント:
  http://mroonga.org/ja/
インストールガイド:
  http://mroonga.org/ja/docs/install.html
アップグレード方法:
  http://mroonga.org/ja/docs/upgrade.html

今回のリリースのハイライトは以下です。

* Groonga 5.0.1をサポート
* utf8_unicode_520_ciとutf8mb4_unicode_520_ciをサポート
* [実験的] MySQL 5.7のサポートを開始

## Groonga 5.0.1をサポート

今日リリースされたGroonga 5.0.1をサポートしています。Groonga 5.0.1の変更点は
Groongaのリリースアナウンスをご覧ください。

Groonga 5.0.1リリース
http://groonga.org/ja/blog/2015/03/29/release.html

## utf8_unicode_520_ciとutf8mb4_unicode_520_ciをサポート

COLLATION（照合順序）にutf8_unicode_520_ciとutf8mb4_unicode_520_ciを指定できるよ
うになりました。ただし、これらを使うためにはgroonga-normalizer-mysql(*)の
最新バージョン（1.0.9）が必要です。

(*) https://github.com/groonga/groonga-normalizer-mysql

utf8_unicode_520_ciとutf8mb4_unicode_520_ciは、utf8_unicode_ciとutf8mb4_unicode_ci
のUCA 5.2.0版です。1.0.8以前のgroonga-normalizer-mysqlは対応しておらず、未対応の
場合に使われるノーマライザー（NormalizerAuto）にフォールバックしていました。この
バージョンからはMySQL互換のノーマライザー（NormalizerMySQLUnicode520CI）が使われ
るようになるため、よりMySQLに近い挙動になります。

照合順序の指定方法については、以下のリンク先を参考にしてください。

4.3.4. ノーマライザーの指定方法 — Mroonga v5.01 documentation
http://mroonga.org/ja/docs/tutorial/storage.html#how-to-specify-the-normalizer

MroongaでMySQL互換の照合順序を使うには - Qiita
http://qiita.com/groonga/items/41d12f16b091426d2158

## [実験的] MySQL 5.7のサポートを開始

MySQL 5.7のサポートを開始しました。ただし、MySQL 5.7はまだ評価版という扱いなので、
正式サポートではありません。MySQL 5.6から追加されている全文検索機能のInnoDB FTSが
改良されていたりするようなので、興味がある方はMroongaと両方試してベンチマークなど
を取ってもらえるととてもうれしいです。

みなさんからのフィードバックをお待ちしています!

# 変更点

5.00からの変更点は以下の通りです。
  http://mroonga.org/ja/docs/news.html#release-5-01

## 改良
## 修正
## 感謝
```
