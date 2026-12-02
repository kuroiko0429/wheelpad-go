# wheelpad-go

Panasonic Let's Noteの「ホイールパッド」（タッチパッドの縁を円を描くようになぞるとスクロールできる機能）を、Wayland環境でも使えるようにするデーモン。Go製。

[wheel-test](https://github.com/kuroiko0429/let-s-note-wheelpad)（Python版）のGo書き直し。

> [!NOTE]
> **動作確認済み環境**:
> - **OS**: CachyOS
> - **WM/Compositor**: Hyprland
> - **Device**: Panasonic Let's Note SV1

## Python版との違い

| | Python版 | Go版 |
| :--- | :--- | :--- |
| 実行方式 | `sudo python wheelpad.py` | 単一バイナリ |
| 仮想デバイス生成 | `evdev.UInput` | `/dev/uinput`への生ioctl呼び出しを自前実装 |
| 慣性スクロール | `threading.Event` + スレッド | `context.CancelFunc` + goroutine |
| 権限 | ユーザーを`input`/`uinput`グループに追加 | udevルールの`TAG+="uaccess"`（グループ変更不要） |
| サービス | systemd system service（root実行） | systemd **user** service |
| 依存 | `pip install evdev` | ビルド済みバイナリのみ |

## 主な機能

Python版と同等。

- **スムーズスクロール**: `REL_WHEEL_HI_RES`による高解像度スクロール
- **水平スクロール**: 2本指で縁をなぞると横スクロール
- **動的速度調整**: 角速度に応じてスクロール量を切り替え
- **慣性スクロール**: 指を離した後も減速しながらスクロールが持続
- **TOML設定**: デッドゾーン・感度・慣性をファイルで調整

## 他のLet's Noteモデルでも動く？

SV1で作ったが、`config.toml`の以下の値を調整すれば他のモデルでも動くはず。

| 設定キー | 内容 | 調べ方 |
| :--- | :--- | :--- |
| `device.name` | タッチパッドのデバイス名（部分一致） | `evtest` か `libinput list-devices` |
| `wheelpad.center_x` / `center_y` | ホイールパッドの中心座標 | `evtest`でパッド中央をタッチして確認 |
| `wheelpad.deadzone` | 中心の無反応ゾーン半径 | 中央付近で誤検知するなら大きくする |

## インストール

### 必要なもの

- Go 1.26.3以上（`go.mod`で指定）
- Git、Bash、sudo
- systemd / udev（ローカルのアクティブセッションで使用）

### 1. ソースの取得

```bash
git clone https://github.com/kuroiko0429/wheelpad-go.git
cd wheelpad-go
```

### 2. セットアップ

取得したソースツリー内で実行する。バイナリが無ければ `setup.sh` が自動でビルドするため、初回は手動ビルド不要。

```bash
./setup.sh
```

**`sudo ./setup.sh` ではなく通常のユーザーで実行する。** システム側の変更が必要な箇所だけ、スクリプト内部で `sudo` を呼び出す。途中で sudo パスワードの入力を求められることがある。

以下が自動で行われる:

- バイナリのビルド（存在しない場合のみ）
- systemd ユーザーサービスの登録（`~/.config/systemd/user/wheelpad.service`）
- udev ルールの配置（`/etc/udev/rules.d/71-wheelpad.rules`）
- サービスの起動・自動起動の有効化

サービスはソースツリー内のバイナリを直接実行するため、導入後もこのディレクトリを移動・削除しないこと。

> **SV1以外など、タッチパッド名が異なる場合:** 実行前に `setup.sh` 内の `ATTRS{name}=="Synaptics TM3562-003"` を実機のデバイス名に変更し、手順4の `config.toml` の `device.name` も合わせて設定する。デーモン側は部分一致だが、udev ルール側には実際のデバイス名を指定する。設定ファイルを作るだけでは udev ルールは変更されない。

### 3. 再起動（または再ログイン）

**セットアップ後は一度再起動、またはログアウト・再ログインしてから使用する。**

セットアップ時に仮想デバイス（`LetsNote-Virtual-Pad` / `LetsNote-Virtual-Wheel`）が作られる。CachyOS / SV1 の2台で、セッションを継続したままではスクロールが不完全になり、再起動・再ログインで解消したとの報告がある。起動済みのコンポジタやアプリによるデバイスの認識・設定反映は環境によって異なるため、サービスが起動していてもこの手順を挟む。

### 4. 設定（必要な場合のみ）

SV1向けのデフォルト値（中心座標 `264 / 264`、デッドゾーン半径 `195`）があり、**設定ファイルなしでも動作する**。`設定ファイルなし — デフォルト値を使用` というログはエラーではない。

`setup.sh` は設定ファイルを作成しない。調整する場合のみ、手動で作成する（エディタは任意）:

```bash
sudo mkdir -p /etc/wheelpad
sudo nano /etc/wheelpad/config.toml
```

最小限の設定例（省略した項目はデフォルト値を使用）:

```toml
[device]
name = "Synaptics TM3562-003"

[wheelpad]
center_x = 264
center_y = 264
deadzone = 195
```

作成・変更後はサービスを再起動する:

```bash
systemctl --user restart wheelpad.service
```

感度・慣性などの詳細は「設定ファイル」を参照。

### 5. 動作確認

```bash
systemctl --user status wheelpad.service
journalctl --user -b -u wheelpad.service --no-pager
```

サービスが `active (running)` で、今回の起動のログに `タッチパッド発見` と `デーモン起動` が出ていれば起動成功。実際に縁をなぞってスクロールできることも確認する。

## 以前のバージョンからの更新

ソースツリーを最新版に更新してから以下を実行する。既存バイナリがあると `setup.sh` はビルドを省略するため、更新時は明示的にビルドする。

```bash
go build -o wheelpad-go
./setup.sh
```

旧 `99-wheelpad.rules` の削除とサービス設定の更新も `setup.sh` が行うため、手動でのリネームは不要。設定ファイルは上書きしない。サービスは再起動されるため、操作中のタッチパッド入力が一時的に途切れることがある。更新後も一度再起動、またはログアウト・再ログインしてから使用する。

## タッチパッドの個別設定について

デーモンは物理タッチパッドを排他取得し、通常の入力を `LetsNote-Virtual-Pad`、スクロールを `LetsNote-Virtual-Wheel` から送信する。
そのため、KDE のタッチパッド設定や Hyprland のデバイス別設定など、物理デバイスに紐づく設定はそのまま引き継がれないことがある。導入後は仮想デバイスに対してタップ・加速度・スクロール方向などを設定し直す。
コンポジタが使うデバイス識別名は表示名と異なる場合があるため、各環境のデバイス一覧で確認する。

## 設定ファイル

`/etc/wheelpad/config.toml`（`-c`で明示的に指定も可能）。任意のファイルで、自動生成はされない。作成方法はインストールの手順4を参照。以下はデフォルト値の一覧:

```toml
[device]
name = "Synaptics TM3562-003"

[wheelpad]
center_x = 264
center_y = 264
deadzone = 195
sensitivity = 0.3
hires_step = 60
natural_scroll = false

[speed]
thresholds = [
  { velocity = 8.0, multiplier = 4 },
  { velocity = 4.0, multiplier = 3 },
  { velocity = 2.0, multiplier = 2 },
]

[inertia]
enabled = true
friction = 0.85
min_velocity = 0.5
# Optional: a lower stopping speed lets deliberate flicks fade out gently.
# When omitted or <= 0, uses min_velocity (original behavior).
# stop_velocity = 0.2
# Optional: multiplies the release speed so flicks glide faster and further.
# When omitted or <= 0, uses 1 (original behavior).
# gain = 2.0
interval = 0.016
```

## うまく動かないとき

`タッチパッドが見つかりません` が出る場合は、以下を確認する:

- `setup.sh` を実行済みで、`/etc/udev/rules.d/71-wheelpad.rules` が配置されているか
- `setup.sh` 内のデバイス名と実機の名前が一致し、`config.toml` の `device.name` も実機に合っているか
- ローカルのアクティブセッションで実行しているか（アクセス権が付与されているか）

サービスは起動するのにスクロールが不完全な場合は、一度再起動・再ログインし、「タッチパッドの個別設定について」も確認する。

### ログ・手動デバッグ

```bash
systemctl --user status wheelpad.service
journalctl --user -u wheelpad.service -f
```

`--debug`フラグを付けて手動起動すると、タッチ検出・スクロール方向・速度に加え、開けなかった入力デバイスのパスとエラーがターミナルに出力される。
先にサービスを停止すること。起動中のサービスと同時に実行すると、デバイスの排他取得が `device or resource busy` で失敗する。

```bash
systemctl --user stop wheelpad.service
./wheelpad-go --debug
```

設定ファイルを明示する場合は `--config /path/to/config.toml` を追加する。通常は `sudo` 不要で、root で起動すると通常ユーザーのアクセス権の問題を見逃すことがある。
`開けません（スキップ）` は対象外の入力デバイスでも表示されるため、対象タッチパッドのイベントノードと照合する。

確認後は `Ctrl+C` で手動起動を終了し、サービスを再開する。

```bash
systemctl --user start wheelpad.service
```

## セットアップスクリプトがやっていること

1. バイナリが無ければビルド
2. `~/.config/systemd/user/wheelpad.service` を生成（既存のサービスファイルは上書き）
3. `/etc/udev/rules.d/71-wheelpad.rules` を配置（`sudo` が必要）し、旧 `99-wheelpad.rules` を削除
4. udev ルールをリロードし、input / misc デバイスに変更イベントを送信して処理完了を待機
5. systemd ユーザーサービスをリロードし、自動起動の有効化・失敗状態のリセット・再起動を実行

udev ルールに `TAG+="uaccess"` を使っているため、Python版のように `usermod -aG input,uinput` でグループに追加する必要はない。ローカルのアクティブセッションのユーザーにアクセス権が付く。

`uaccess` の ACL 付与は systemd の `73-seat-late.rules` で実行されるため、タグを付けるルールはそれより辞書順で前に置く必要がある。旧 `99-wheelpad.rules` ではタグの付与が遅く、グループ権限などでアクセスできない環境では起動に失敗する。

セッションのアクティブ化による ACL 付与が起動に間に合わない場合に備え、生成するサービスは `RestartSec=5`、`StartLimitIntervalSec=0` としている。恒久的な設定ミスでも再試行は続くため、起動できない場合はログを確認する。

## アンインストール

導入した通常ユーザーで実行する（`sudo` は記載した箇所のみ）。

### 1. サービスの停止・登録削除

```bash
systemctl --user disable --now wheelpad.service
systemctl --user reset-failed wheelpad.service
rm -f ~/.config/systemd/user/wheelpad.service
systemctl --user daemon-reload
```

失敗状態のリセットはユニットファイルを削除する前に行う。すでにサービスを削除済みの場合は、対応する `systemctl` コマンドが「ユニットが存在しない」旨のエラーになることがある。

### 2. udev ルールの削除

```bash
sudo rm -f /etc/udev/rules.d/71-wheelpad.rules /etc/udev/rules.d/99-wheelpad.rules
```

設定も不要な場合のみ、以下を実行する。再インストール用に残してもよい。

```bash
sudo rm -f /etc/wheelpad/config.toml
sudo rmdir /etc/wheelpad
```

`rmdir` はディレクトリが空の場合のみ削除する。他のファイルが残っている場合は失敗するので、内容を確認し、必要なファイルは残す。

### 3. ソースツリー・バイナリの削除

clone したディレクトリを確認してから、不要なら削除する。導入先は clone 時に選んだ場所であり、`~/wheelpad-go` とは限らない。未コミットの変更など、残したいファイルがないか確認すること。

過去に `go install` を使用した場合は、そのバイナリも不要なら削除する。配置先は `go env GOBIN GOPATH` で確認する（`GOBIN` 未設定時は通常 `~/go/bin/wheelpad-go`）。現在の `setup.sh` はこの場所にはバイナリを配置しない。

### 4. 再起動

削除後は一度再起動する。アンインストール時は `udevadm trigger` での手動再適用は行わず、再起動でデバイスと権限の状態を整える。

ルールを削除しても、付与済みの ACL は直ちに消えるとは限らない。`/dev/uinput` に ACL が残っていることだけでは削除失敗とは判断できない。他のソフトウェアの udev ルールでもアクセス権が付く場合があるため、他のルールや ACL を一括削除しないこと。

再インストールする場合も、セットアップ後にもう一度再起動、またはログアウト・再ログインしてから使用する。

## ライセンス

[MIT License](LICENSE)
