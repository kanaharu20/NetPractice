# NetPractice 参考書 索引

NetPractice を解き、defence で説明できるようになるための自作参考書。CCNA 系テキスト（Wendell Odom『CCNA Official Cert Guide』、『Cisco CCNA 合格教本』など）の**単元の並び**を骨組みにしているが、**本文・図・問題はすべてオリジナル**（書籍の転載ではない）。

## 方針（迷ったらここに戻る）

> [!important] この参考書のゴール
> 1. NetPractice の全10レベルを**自力で**解ける
> 2. defence でランダムな3レベルを、**時間内に・電卓なし（`bc` 程度まで）で**解ける
> 3. なぜその設定にしたかを、評価者に**言葉で説明**できる
> 4. README の Resources 欄に書く概念（TCP/IP addressing・subnet mask・default gateway・router と switch・OSI layers）を説明できる

### 扱う範囲
- **扱う**：IPv4、サブネットマスク／CIDR、ネットワーク・ブロードキャスト・ホスト範囲、同一ネットワーク判定、スイッチとルーター、ルーティングテーブルとデフォルトゲートウェイ、特殊なアドレス、OSI 参照モデル
- **扱わない**：IPv6、VLAN、動的ルーティング（OSPF など）、NAT の詳細、Cisco 機器のコマンド操作。CCNA の試験範囲でも NetPractice に不要なものは入れない
- 迷ったら「**NetPractice の画面に出てくるか／defence で聞かれるか**」で判断する

### 書き方のルール
- 1章1ファイル。章の構成は次の順にそろえる
  1. `この章で学ぶこと`
  2. 本文
  3. `NetPractice での使いどころ`
  4. `確認問題`（解答は折りたたみ callout `> [!success]- 解答`）
  5. 前後の章へのリンク
- 用語は初出で「日本語（English）」と併記する。README は英語で書くため、英語の用語も覚える
- 計算は**手でできる方法**で説明する（defence で電卓が使えないため）。`ipcalc` などのツールは答え合わせ専用
- 問題の答えは、作成時に Python の `ipaddress` モジュールで検算する
- 新しい章を足すときは、まずこの索引の目次と状態を更新する

## 目次

| # | 章 | 内容 | 状態 |
|---|---|---|---|
| 01 | [2進数と IPv4 アドレス](01_binary_and_ipv4.md) | オクテット、10進⇔2進の変換、ビットの重み | ✅ |
| 02 | [サブネットマスクと CIDR](02_subnet_mask_and_cidr.md) | マスクの意味、`/n` 表記、有効なマスク値の一覧 | ✅ |
| 03 | [ネットワークアドレスとホスト範囲](03_network_and_broadcast.md) | ブロックサイズ法、ネットワーク・ブロードキャスト・使えるホスト | ✅ |
| 04 | [同じネットワークかどうかの判定](04_same_network_check.md) | AND 演算、同一サブネット判定、重複の検出 | ✅ |
| 05 | [スイッチとルーター](05_switch_and_router.md) | L2 と L3 の違い、インターフェースの考え方 | ✅ |
| 06 | [ルーティングテーブルとデフォルトゲートウェイ](06_routing_table_and_gateway.md) | 宛先と next hop、`default`、往復の経路 | ✅ |
| 07 | [特殊なアドレス](07_special_addresses.md) | プライベートアドレス、ループバック、インターネット | ✅ |
| 08 | [OSI 参照モデル](08_osi_model.md) | 7層と TCP/IP 4層、NetPractice で関係する層 | ✅ |
| 09 | [NetPractice の解き方](09_netpractice_solving_steps.md) | 解く手順、ログの読み方、よくあるミス | ✅ |
| 10 | [総合演習](10_exercises.md) | defence を想定した手計算ドリル | ✅ |

## 進め方
1. 01〜04 で**計算**を固める（ここが全レベルの土台）
2. 05〜07 で**機器と経路**の考え方を入れる
3. 09 の手順で NetPractice の Level 1 から解く。詰まったら該当する章に戻る
4. 08 は README を書く前に読む
5. defence 前に 10 を時間を計って解く

## 参考文献（README の Resources 欄の候補）
- Wendell Odom, *CCNA 200-301 Official Cert Guide*, Cisco Press — サブネット計算とルーティングの章
- Craig Hunt, *TCP/IP Network Administration*, O'Reilly — 第2章（アドレッシング）
- W. Richard Stevens, *TCP/IP Illustrated, Vol. 1*, Addison-Wesley — IP の章
- RFC 791（IPv4）, RFC 950（サブネット化）, RFC 1918（プライベートアドレス）, RFC 4632（CIDR）
- 課題の和訳：[netpractice_subject_ja.pdf](../netpractice_subject_ja.pdf)
