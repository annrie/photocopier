# v1.5.0.pre.2

## 日本語

Ruby 3.3 / 3.4 対応フォークの、脆弱性に対応したプレビューです。

### 変更内容

- Active Support を 6.1 から 8.1.4.1 以上に更新。6.1 系に修正版が無い脆弱性（High の [GHSA-8474-xrp6-wh69](https://github.com/advisories/GHSA-8474-xrp6-wh69) と Medium 3 件）に対応しました。
- Photocopier 自体のコードと使い方は変わりません。

### 導入

[このバージョンの README](https://github.com/annrie/photocopier/blob/v1.5.0.pre.2/README.md) を参照してください。RubyGems には公開していません。GitHub から Bundler で導入します。

同じアプリで Active Support 6.1〜8.0 を固定している場合は、8.1 へ上げる必要があります。

### 検証

52 件の RSpec と RuboCop、Ruby 3.3 / 3.4 の CI を確認しています。外部通信はテストでモック化しており、この版での実サーバーとの転送は未検証です。まずバックアップを取り、ステージング環境で確認してください。

## English

A security preview of the Ruby 3.3 / 3.4 compatibility fork.

### Changes

- Update Active Support from 6.1 to 8.1.4.1 or later. This covers advisories with no fix in the 6.1 series: [GHSA-8474-xrp6-wh69](https://github.com/advisories/GHSA-8474-xrp6-wh69) (High) and three Medium ones.
- Photocopier's own code and usage are unchanged.

### Install

See the [README for this version](https://github.com/annrie/photocopier/blob/v1.5.0.pre.2/README.md). This fork is installed from GitHub through Bundler, not published to RubyGems.

If your application pins Active Support 6.1 to 8.0, it must move to 8.1.

### Verification

Verification covers 52 RSpec examples, RuboCop, and CI on Ruby 3.3 / 3.4. Tests mock external operations, and transfers against real servers have not been verified with this version. Back up first and validate in staging.

# v1.5.0.pre.1

## 日本語

Ruby 3.3 / 3.4対応の非公式プレビュー。Net::SSH 7.3、Net::SCP 4.1、Net::SFTP 4、Net::FTP 0.3、Net::Protocol 0.4へ更新し、BigDecimal / Base64 / Mutex_mを依存関係へ追加しました。RSA公開鍵読み込みと起動時のio-wait警告の回帰テストを追加しました。

GitHubからBundlerで導入してください。RubyGemsには公開していません。導入手順と要件は[README](https://github.com/annrie/photocopier/blob/v1.5.0.pre.1/README.md)に記載しています。

外部通信はテストでモック化しています。実サーバー・実DBでの同期は未検証です。まずバックアップを取り、使い捨てのステージング環境で検証してください。

## English

Unofficial Ruby 3.3 / 3.4 compatibility preview. Updates Net::SSH to 7.3, Net::SCP to 4.1, Net::SFTP to 4, Net::FTP to 0.3, and Net::Protocol to 0.4; declares BigDecimal / Base64 / Mutex_m. Adds RSA public-key parsing and startup io-wait warning regression tests.

Install from GitHub with Bundler; this fork is not published to RubyGems. See the [README](https://github.com/annrie/photocopier/blob/v1.5.0.pre.1/README.md) for installation and requirements.

Tests mock external operations. Synchronization against real servers/databases has not been verified. Back up first and validate in a disposable staging environment.

## Upstream history / 上流の履歴

https://github.com/welaika/photocopier/releases

### Earlier entries / 以前の履歴

# 1.0.0.pre (2015-03-21)
- semantic versioning
- required ruby version ~> 2.0
- allow scheme (protocol) for ftp in options
- fixed ftp password escaping
- replace `escape` gem with `Shellwords`
- public interface with less methods

