# mode_median

整数のリストから中央値（median）と最頻値（mode）を計算するコマンドラインアプリです。最頻値が複数ある場合は、すべて表示します。

## 実行方法

Rust（rustup）をインストールし、このディレクトリで実行します。

```sh
cargo run
```

計算対象を変える場合は、`src/main.rs` の `NUMBERS` を編集します。最頻値の表示順は固定されていません。

## テスト

```sh
cargo test
```

## Rustの更新

使用するRustのバージョンは `rust-toolchain.toml` で固定しています。Dependabotが月1回、新しいバージョンを確認し、更新があればPRを作成します。PRをマージすると更新が反映されます。Cargoの依存ライブラリも月1回確認します。
