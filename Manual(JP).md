作成中

## Transparent Data Encryption for PostgreSQLとは
Transparent Data Encryption for PostgreSQLはPostgreSQL専用の暗号化ツールで、PostgreSQLデータベースサーバに暗号化データ型を追加します。

## License
Transparent Data Encryption for PostgreSQL Free Edition

Copyright (c) 2015 NEC Corporation

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.

Portions are:
Portions Copyright (c) 1996-2015, PostgreSQL Global Development Group

Portions Copyright (c) 1994, The Regents of the University of California

Permission to use, copy, modify, and distribute this software and its
documentation for any purpose, without fee, and without a written agreement
is hereby granted, provided that the above copyright notice and this
paragraph and the following two paragraphs appear in all copies.

IN NO EVENT SHALL THE UNIVERSITY OF CALIFORNIA BE LIABLE TO ANY PARTY FOR
DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING
LOST PROFITS, ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS
DOCUMENTATION, EVEN IF THE UNIVERSITY OF CALIFORNIA HAS BEEN ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.

THE UNIVERSITY OF CALIFORNIA SPECIFICALLY DISCLAIMS ANY WARRANTIES,
INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS FOR A PARTICULAR PURPOSE.  THE SOFTWARE PROVIDED HEREUNDER IS
ON AN "AS IS" BASIS, AND THE UNIVERSITY OF CALIFORNIA HAS NO OBLIGATIONS TO
PROVIDE MAINTENANCE, SUPPORT, UPDATES, ENHANCEMENTS, OR MODIFICATIONS.
~
##目次
- [稼働環境](#稼働環境)
- [インストール手順](#インストール手順)
- [運用](#運用)
- [コマンドリファレンス](#コマンドリファレンス)
- [ファンクションリファレンス](#ファンクションリファレンス)
- [開発サンプル](#開発サンプル)

## 稼働環境
Transparent Data Encryption for PostgreSQL Free Edition以下の環境で動作テストをしています。
PostgreSQL 9.3
Redhat Linux Enterprise Linux 6.5

なお、Transparent Data Encryption for PostgreSQL Free Editionを利用するめに
psqlをインストールしている必要があります。

## インストール手順


## 運用


### 暗号化データ型の列の宣言

#### 暗号化列の定義
透過的暗号化を実現するために、新しくデータ型を定義しています。暗号化対象の列のデータ型として使用することで、暗号化処理を意識せずにSQL を発行することが可能になります。

暗号化データ型として「ENCRYPT_TEXT 」「ENCRYPT_BYTEA 」を提供します。「ENCRYPT_TEXT」はテキスト型データを透過的に暗号化処理するデータ型であり、「ENCRYPT_BYTEA」はバイナリ型データを透過的に暗号化処理するデータ型になります。

ENCRYPT_TEXT 型の列に対してTEXT 型以外の文字列型のデータを挿入する場合、明示的にキャストをする必要があります。また、ENCRYPT_TEXT 型に対するデータの挿入時に、ビット文字列定数(B'01'など)や数値定数(10 など)を指定することはできません。


|   データ型名  |              概要              |
|:-------------:|:------------------------------:|
| ENCRYPT_TEXT  | 暗号/復号化されるTEXT型データ  |
| ENCRYPT_BYTEA | 暗号/復号化されるBYTEA型データ |



### 暗号鍵の管理
#### 暗号鍵の登録・更新
透過的暗号化機能を使用するためには、暗号鍵の登録を行う必要があります。暗号鍵は運用する中で、定期的に更新することが可能です。暗号鍵の登録・更新をするためには、本ツールで提供する透過的暗号化コマンドの暗号鍵登録・更新コマンドを使用します。
暗号鍵を更新すると、現在データベースに格納されている全ての暗号化列を新しく更新された暗号鍵で最暗号化します。
詳細は｢暗号鍵の登録・更新コマンド](#暗号鍵の登録・更新コマンド)をご覧ください。



| 暗号化アルゴリズム名 |             概要             |            暗号化後データサイズ            |
|:--------------------:|:----------------------------:|:------------------------------------------:|
| aes （AES128)        | AES128で暗号化を行います。   | ( ( <元データサイズ> / 16 ) + 1 ) * 16 + 2 |
| bf （Blowfish)       | Blowfishで暗号化を行います。 | ( ( <元データサイズ> / 8 ) + 1 ) * 8 + 2   |


#### 暗号鍵のバックアップ
本ツールでは、暗号鍵登録・更新モードで追加された暗号鍵を管理しています。鍵情報が何らかの原因で壊れるなど鍵情報を取得できない状態になると、暗号化列を復号化してデータを参照することができなくなってしまいます。この様な状態を避ける為、暗号鍵情報をバックアップする機能をファンクションで提供します。


### 透過的暗号化セッションの開始と終了
透過的暗号化機能を利用するには、本ツールで提供するセッション開始ファンクションを利用する必要があります。セッション開始ファンクションを利用するには、セッション対象で使用している最新の暗号鍵情報が必要になります。詳細は[セッション開始](#セッション開始)をご覧ください。セッションを開始しアプリケーション処理が完了したら、本ツールで提供するセッション終了ファンクションを利用して明示的に終了させる必要があります。詳細は[セッション終了](#セッション終了)をご覧ください。
上記で述べたようにセッション開始ファンクションには、接続対象が使用している暗号鍵情報を渡す必要があります。この際、ログ出力設定によっては、暗号鍵の内容がログに出力されてしまう可能性があります。このため、本ツールでは現在のログ出力設定を保存して、暗号鍵情報のログ出力を抑制する設定に変更するファンクションを提供します。また、保存したログ出力設定に戻すファンクションを提供します。詳細は[ログ出無有効化](#ログ出力無効化)、[ログ出力有効化](#ログ出力有効化)をご覧ください。
次にセッションファンクションとログ出力設定ファンクションの使用方法について解説します。


### 暗号化データ型の利用
本ツールで提供する暗号化データ型の利用方法について解説します。

#### 比較方法
暗号化データ型に対する演算子は、等価演算子のみを提供しています。暗号化データは、暗号化した状態では大小比較が正しく実施できないため、大小比較用の演算子は提供していませんが、TEXTやBYTEA型への暗黙的なキャストを利用することにより復号化してから比較を行います。なお、暗号化データ型の大小比較演算子が存在しないため、暗号化データ型の列をORDER BYやGROUP BYの対象列に指定する際には、TEXTやBYTEAに明示的なキャストを行う必要があります。
次に暗号化データ型との比較対応表を示します。

|       比較対象      |                                 等価比較                                 |    大小比較                                                                           |
|:-------------------:|:------------------------------------------------------------------------:|---------------------------------------------------------------------------------------|
|    リテラル値       |    リテラル値を暗号化することにより暗号化データ型と比較します。（注）    |    暗号化データ型を復号化することによりTEXTもしくはBYTEAとして比較します。            |
|    TEXT or BYTEA    |    暗号化データ型を復号化することにより比較します。                      |    暗号化データ型を復号化することによりTEXTもしくはBYTEAとして比較します。            |
|    暗号化列         |    暗号化データ型同士で比較します。（注）                                |    暗号化データ型をそれぞれ復号化することによりTEXTもしくはBYTEAとして比較します。    |

#### キャスト
前述した[比較方法]で示している通り、本ツールで提供する暗号化データ型との比較を実行するためには、キャストする必要があります。本ツールでは「ENCRYPT_TEXT」「ENCRYPT_BYTEA」から「TEXT」「BYTEA」へのキャストを提供します。また、「TEXT」「BYTEA」から「ENCRYPT_TEXT」「ENCRYPT_BYTEA」へのキャストも併せて提供します。暗黙的なキャストを使用することにより、アプリケーションなどはキャストを意識せずに、暗号化データ型との比較を行うことが可能です。

#### インデックス定義
暗号化データ型のインデックス定義には、ハッシュインデックスのみ使用することが可能です。また、完全一致検索のみをサポートしています。なお、部分インデックスや式インデックスについては現在サポートしていません。

#### 暗号化データ型の定義に関する制限事項
暗号化データ型を下記オブジェクト/制約/ルールで使用することは現在サポートしていません。

** 暗号化データ型サポート外定義一覧 **
- 一時テーブル(TEMP TABLE)
- 外部データ(FOREIGN TABLE)
- 主キー制約(PRIMARY KEY)
- 一意性制約(UNIQUE)
- 検査制約(CHECK)
- デフォルト値(DEFAULT)
- 排他制約(EXCLUDE)
- 外部キー制約(REFERENCES)
- ルール(RULE)
- トリガ(TRIGGER)



### 通信経路の暗号化
Transparent Data Encryption for PostgreSQLが提供するコマンドやファンクションは暗号鍵を入力として受け付けます。暗号化処理はデータベースサーバ側で実行されるため、暗号鍵の情報や暗号化対象のデータについては平文で通信されることになります。PostgreSQLデータベースへの接続には、ローカル接続もしくはSSL接続の利用を推奨します。

## コマンドリファレンス

### 暗号鍵の登録･更新コマンド

## ファンクションリファレンス

|       機能名       |                            機能内容                            |          詳細         |
|:------------------:|:--------------------------------------------------------------:|:---------------------:|
| ログ出力無効化     | ログへの暗号鍵情報出力を抑制します。                           | [ログ出力無効化](#ログ出力無効化)     |
| セッション開始     | 透過的暗号化に使用する暗号鍵情報をセッションに設定します。     | [セッション開始](#セッション開始)     |
| ログ設定有効化     | 「ログ出力無効化」により変更されたログ出力設定を元に戻します。 | [ログ出力有効化](#ログ出力有効化)    |
| セッション終了     | 透過的暗号化に使用する暗号鍵情報をセッションからクリアします。 | [セッション終了](#セッション終了)     |
| 暗号鍵バックアップ | 鍵管理機能で管理している暗号鍵情報をバックアップします。       | [暗号鍵バックアップ](#暗号鍵バックアップ) |


### ログ出力無効化 
#### 実行ファンクション名
cipher_key_disable_log

#### ファンクション構文
cipher_key_disable_log()

#### 概要
透過的暗号化を使用するためには、本ツールで提供する「セッション開始」ファンクションを使用する必要があります。「セッション開始」ファンクションを使用するには、接続対象情報と暗号鍵情報を指定します。この際、ログ出力設定によっては、暗号鍵情報がログに出力されてしまう可能性があります。本ファンクションでは、現在のログ出力設定を保存して、ログに暗号鍵情報が出力されないように設定することができます。なお、「セッション開始」ファンクションを実行する前に、本ファンクションを実行する必要があります。

#### 引数
- なし

#### 戻り値
- true : 正常終了
- false : ログの設定を保存済みの場合

#### 実行権限
PostgreSQLの一般ユーザ権限以上

#### 実行例
-「cipher_key_disable_log」ファンクションを実行します。

`SELECT cipher_key_disable_log()`


### セッション開始
#### 実行ファンクション名
pgtde_begin_session

#### ファンクション構文
- 透過的暗号化機能を適用したDBの場合
pgtde_begin_session(key)

#### 概要
透過的暗号化を使用するためには、本ファンクションにより暗号化に使用する暗号鍵の情報をセッションに設定します。本ファンクションに接続対象の最新の暗号鍵を指定することにより、セッションを開始することができます。また、透過的暗号化機能を適用したDB環境と、透過的暗号化機能とテナント管理機能を適用したDB環境の場合で、指定する引数が異なります。なお、接続対象のテナント、ロールグループが参加するテナントグループが透過的暗号化機能を利用していない場合には、上記の「マルチテナントDBの場合」を使用することで接続できます。本ツールの関連製品となるInfoFrame DB Multi-Tenancy V1.1 for PostgreSQLの詳細は『3.5テナント管理機能』をご覧ください。

#### 引数
- key : 透過的暗号化機能を適用したDBに登録されている最新の暗号鍵を指定します。接続対象テナント、ロールグループで透過的暗号化機能を使用している場合には、そのテナント、ロールグループが参加するテナントグループで使用している最新の暗号鍵を指定する必要があります。
 

#### 戻り値
- true : 正常終了
- false : 暗号鍵が未登録の場合

#### 注意事項
- トランザクション内で本ファンクションを実行しないでください。

#### 実行権限
- 透過的暗号化機能を適用したDBの場合
PostgreSQLの一般ユーザ権限以上
- 透過的暗号化機能とテナント管理機能を適用したDBの場合
PostgreSQLのスーパユーザ権限


#### 実行例
- 透過的暗号化機能のみを利用している場合(最新の暗号鍵は「key」が登録されています)

`SELECT pgtde_begin_session('key')`
 

###ログ出力有効化
#### 実行ファンクション名
cipher_key_enable_log

#### ファンクション構文
cipher_key_enable_log ()

#### 概要
本ファンクションでは、「cipher_key_disable_log」ファンクションで保存したログ出力設定内容を復元することができます。

#### 引数
- なし

#### 戻り値
- true : 正常終了
- false : ログの設定を復元済みの場合

#### 実行権限
PostgreSQLの一般ユーザ権限以上

#### 実行例
- 「cipher_key_enable_log」ファンクションを実行します。

`SELECT cipher_key_enable_log()`


###セッション終了
#### 実行ファンクション名
pgtde_end_session

#### ファンクション構文
pgtde_end_session()

#### 概要
本ツールで提供している「セッション開始」ファンクションを使用して開始したセッションを終了することができます。また、本ファンクションは、セッションを終了する際に暗号鍵情報をクリアします。なお、コネクションプール機能を使用している場合には、本ファンクションを使用してセッションを終了しない場合、暗号鍵の情報がメモリ上に残留してしまうので注意が必要です。

#### 引数
- なし

#### 戻り値
- true : 正常終了
- false : 異常終了

#### 実行権限
- 透過的暗号化機能を適用したDBの場合
PostgreSQLの一般ユーザ権限以上
- 透過的暗号化機能とテナント管理機能を適用したDBの場合
PostgreSQLのスーパユーザ権限

#### 実行例
- 「pgtde_end_session」ファンクションを実行します。

`SELECT pgtde_end_session()`
 

###暗号鍵バックアップ
#### 実行ファンクション名
cipher_key_backup

#### ファンクション構文
cipher_key_backup()

#### 概要
本ツールでは、透過的暗号化機能で使用する暗号鍵を管理しています。暗号鍵情報が何らかの原因で壊れ暗号鍵情報を取得できない状態になりますと暗号化列を復号化してデータを参照することができなくなってしまいます。そのため、暗号鍵情報をバックアップする機能をファンクションで提供します。なお、本ツールで提供している暗号鍵登録・更新コマンドを使用した際には、自動的にバックアップが実行されます。本ファンクションで取得したバックアップファイルの保存先は、「バックアップファイル出力設定」オプションで任意の場所に変更することができます。詳細は『6.2バックアップファイル出力先設定』をご覧ください。

#### バックアップファイル名
バックアップファイル名は「ck_backup_DB名」になります。また、一世代前のバックアップファイルを「ck_backup_DB名.sv」として残しています。
(注)バックアップファイル名のDB名には、暗号鍵のバックアップを実施したDB名が入ります。

#### 引数
- なし

#### 戻り値
- true : 正常終了
- false : 異常終了

#### 実行権限
PostgreSQLのスーパユーザ権限

#### 実行例
- 「cipher_key_backup」ファンクションを実行します。

`SELECT cipher_key_backup()`

 





