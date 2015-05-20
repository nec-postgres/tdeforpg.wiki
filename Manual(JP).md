## Transparent Data Encryption for PostgreSQLとは
Transparent Data Encryption for PostgreSQL(以後TDE for PG)は
PostgreSQL専用の暗号化ツールで、PostgreSQLデータベースサーバに
暗号化データ型を追加します。

## License

## 稼働環境

## インストール手順


## 運用


### 暗号化データ型の列の宣言

#### 暗号化列の定義
透過的暗号化を実現するために、新しくデータ型を定義しています。暗号化対象の列のデータ型として使用することで、暗号化処理を意識せずにSQL を発行することが可能になります。

暗号化データ型として「ENCRYPT_TEXT 」「ENCRYPT_BYTEA 」を提供します。「ENCRYPT_TEXT」はテキスト型データを透過的に暗号化処理するデータ型であり、「ENCRYPT_BYTEA」はバイナリ型データを透過的に暗号化処理するデータ型になります。

ENCRYPT_TEXT 型の列に対してTEXT 型以外の文字列型のデータを挿入する場合、明示的にキャストをする必要があります。また、ENCRYPT_TEXT 型に対するデータの挿入時に、ビット文字列定数(B'01'など)や数値定数(10 など)を指定することはできません。
