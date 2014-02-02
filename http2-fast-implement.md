## 前提

http2 を実装するということは。

- hpack を実装する
- http2 client を実装する
- http2 server を実装する

ということです。

これらを全てキチンとやると結構たいへんなので、
「なるべく手を抜いて」簡単に実装することで、最速で実装する方法について記します。


## HPACK 最速実装

(このドキュメントは、 https://gist.github.com/tatsuhiro-t/7397929 を元にする)
HPACK は以下の要素を使って、ヘッダをなるべく小さく圧縮します。

- Huffman Code
- Reference Set
- Header Field Representation

これらを組み合わせる方法はいくつかあります。
それぞれで一番楽をし、それを naive と言いいます。(http://mew.org/~kazu/material/2014-hpack.pdf P11)


### Huffman Code

Huffman Code は、予め算出された Huffman Table を用いて、バイト列を小さく変換します。
しかし、これはオプションで簡略化できるので、使いません。


### Reference Set

前回にやりとりした内容と、次に送る内容との差分を算出し、その差分を送ることで送信料を減らすために利用します。
しかし、この Reference Set の中身は、クリアするためのフラグが用意されているため、通信の最初にフラグを送って初期化することで、 Reference Set の存在を実質無視します。


### Headr Field Representation

一度送信したヘッダをテーブルに保存することで、再利用するために使用します。
これは、ヘッダを全て String Literal without Indexing でエンコードして送信することで、テーブルの存在を実質無視します。

### まとめ

HPACK では naive 実装、つまり Huffman を使わず Reference Set を毎回初期化し、 String Literal without Indexing でエンコーディングすることで、かなり楽に実装できます。

しかし、これらは自分がエンコードに使っていなかったとしても、接続した先が使用していた場合は、それをデコードするために対応する必要がでてしまいます。

そこで、接続テストをする場合は同じく naive に対応したものを使いましょう。まずはそこからです。


## HTTP2 Client 最速実装

サーバは色々大変なので、クライアントから先に実装することを勧めます。
実際の流れは、 [https://jxck.io/labs/http2cat/] ここを見ながらやりましょう。
テストは、 naive で実装されているサーバから小さいデータを GET するところまでやりましょう。


### ハンドシェイク

HTTP2 は現在以下のハンドシェイク方法があります。

- https で NPN を用いる
- https で ALPN を用いる
- http で Upgrade を用いる
- http で事前知識を用いる

本来 NPN は廃止で ALPN になる予定ですが、実際に ALPN の普及が進んでいないため、 NPN は未だに使われています。
これらは、相手が http2 に対応しているかを調べる方法なので、もし相手が対応していることが予めわかっていれば、いきなり http2 の通信をしてもいいとされています。

よって、面倒なことは省いて、事前知識を用いていきなり Magic Octet を送るところから始めましょう。
Magic Octet とは, 24 バイトのバイナリデータで 16 進表記では以下のようになります:

    505249202a20485454502f322e300d0a0d0a534d0d0a0d0a

もちろん、相手も Magic Octet を最初に受け取って HTTP2 通信を開始する方法に対応している必要があります。


### フレーム

- SETTINGS を最初に送り、受け取ります。(StreamId=0)
- HEADERS を使って GET を送ります。(StreamId=1)
- HEADERS と DATA を使ってレスポンスを受け取ります。(StreamId=1)
- 受信する HEADERS または DATA の END_STREAM フラグを見た後, GOAWAY を最後に送って終わり。(StreamId=0)


ということで、他のフレームは無視して、最小の GET を成功させましょう。
受け取った SETTIGNS は無視してかまいません。


## HTTP2 Server 最速実装

テストは、 naive で実装されたクライアントからの GET に小さいデータをレスポンスするところからやりましょう。

### ハンドシェイク

いきなり magic octet が来る前提で作ります。


### フレーム

- SETTINGS を最初受け取り、返します。(StreamId=0)
- HEADERS を受け取ります。(StreamId=1)
- HEADERS と DATA を使ってレスポンスを送ります。(StreamId=1)
- 受信する HEADERS または DATA の END_STREAM フラグを見た後, GOAWAY を最後に受け取って終わり。(StreamId=0)

SETTINGS は受け取ったら無視して構いません。



## こっから先の闇

- HPACK に Huffman を実装
- HPACK で HeaderTable, StaticTable 対応
- HPACK で Reference Set 対応
- ALPN 対応
- Uprade 対応
- Stream 実装
- Flow Control 実装
- PING
- PUSH PROMISE
- etc, etc, etc
