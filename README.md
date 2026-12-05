# rabbits_ws
[![CI](https://github.com/rabbits-robotics/rabbits_ws/actions/workflows/ci.yml/badge.svg)](https://github.com/rabbits-robotics/rabbits_ws/actions/workflows/ci.yml)

Rabbits の ROS 2 パッケージを 1 つのワークスペースに集めるリポジトリ。
パッケージの一覧（`.repos`）と開発環境を持ち、コードは置かない。

## パッケージ

| パッケージ | 役割 |
|---|---|
| [rabbits_bringup](https://github.com/rabbits-robotics/rabbits_bringup) | 機体を動かすための横断 launch と、機体ごとのコミット固定版 `.repos` |
| [rabbits_bridge](https://github.com/rabbits-robotics/rabbits_bridge) | 上位コントローラ（ROS 2）と機体のファームウェアをつなぐノード |
| [rabbits_interface](https://github.com/rabbits-robotics/rabbits_interface) | 人の操作（ゲームパッド、ゲーム側の入力）を機体への指令に変換するノード |
| [rabbits_description](https://github.com/rabbits-robotics/rabbits_description) | 機体の URDF（xacro）と rviz での表示 launch |
| [rabbits_gui](https://github.com/rabbits-robotics/rabbits_gui) | 操作者が見るための道具（rviz での指令と実際の重ね表示） |
| [rabbits_sim](https://github.com/rabbits-robotics/rabbits_sim) | ファームウェアの代わりに応答する偽ファーム。実機なしで bridge から先を動かす |
| [rabbits_msgs](https://github.com/rabbits-robotics/rabbits_msgs) | ROS 2 メッセージ定義 |
| [rabcl](https://github.com/rabbits-robotics/rabcl) | 共通ライブラリ。モータ・センサのドライバ、制御器、通信プロトコル |
| [rabcl_ros2](https://github.com/rabbits-robotics/rabcl_ros2) | rabcl の ROS 2 向けラッパー |

## 使い方

Ubuntu 24.04 と ROS 2 Jazzy で使う。

```bash
git clone git@github.com:rabbits-robotics/rabbits_ws.git
cd rabbits_ws
vcs import src < default_package_list.repos
colcon build
```

| ファイル | 内容 |
|---|---|
| `default_package_list.repos` | 開発用。全パッケージの `main` を追う |
| `ci.repos` | 同じ内容の HTTPS 版。CI が使う |
| `beta.repos` | rabbits_bringup ができる前の構成（パッケージ名が `attracts_*`）をコミットで固定したもの。ほかのパッケージと同じ `src` には混ぜず、別のワークスペースに import する |

機体ごとのコミット固定版（`機体名.repos`）は rabbits_bringup にある。

## 開発環境

Dev Container を使う。Windows / macOS / Linux のどれでも、Docker と VS Code があれば CI と同じ環境（`ros:jazzy-ros-base` + colcon / rosdep / vcstool / gtest / lint）で開発できる。

### 準備（Windows）

1. 管理者の PowerShell で `wsl --install -d Ubuntu-24.04` を実行し、再起動する
2. [Docker Desktop](https://www.docker.com/products/docker-desktop/) をインストールし、Settings → Resources → WSL integration で Ubuntu-24.04 を有効にする
3. VS Code に拡張機能 [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) を入れる
4. （任意）コンテナ内から push したい場合は、Windows の OpenSSH Authentication Agent を起動して `ssh-add` で鍵を登録しておく（Dev Containers がエージェントをコンテナへ転送する）

### コンテナを開く

1. このリポジトリを VS Code で開き、コマンドパレットから **Dev Containers: Reopen in Container** を選ぶ
2. 初回はイメージのビルド後に `vcs import src < default_package_list.repos` と `rosdep install` が自動で走る。SSH 鍵が無ければ `ci.repos`（HTTPS）に自動で切り替わる。`src/` にすでにあるパッケージはそのまま使う
3. ターミナルで `colcon build` → `colcon test` → `colcon test-result --verbose`

### GUI（rviz2 など）

Docker Desktop はホスト側の WSLg を `/run/desktop/mnt/host/wslg` に見せているので、devcontainer.json でそれをコンテナにマウントし、`DISPLAY=:0` で X11 として表示する。描画はソフトウェア OpenGL（`LIBGL_ALWAYS_SOFTWARE=1`）。日本語のフォント（`fonts-noto-cjk`）を入れてあり、rviz2 のパネルやテキストの日本語も表示できる。

```bash
ros2 launch rabbits_description display.launch.py use_gui:=true
```

### USB 機器（シリアル変換機、ゲームパッド）をコンテナから使う（Windows）

Docker Desktop は WSL2 の VM で動くので、USB 機器を [usbipd-win](https://github.com/dorssel/usbipd-win) で WSL2 に渡すとコンテナからも見える。devcontainer.json は `--privileged` と `/dev` のマウントで機器を見せている。

1. 管理者の PowerShell で `winget install --interactive --exact dorssel.usbipd-win`。usbipd が機器を渡す先として WSL の配布が 1 つ要る（`wsl --install -d Ubuntu`。ROS 2 はコンテナ内で動かすので、Ubuntu 側には何も入れない）
2. 機器を挿して `usbipd list` で BUSID を確認し、管理者の PowerShell で `usbipd bind --busid <BUSID>` → `usbipd attach --wsl --busid <BUSID>`
3. `wsl -d Ubuntu -e ls -l /dev/ttyUSB0 /dev/input/js0` で見えることを確認してから、Dev Container を開く（開いていた場合は Rebuild / Reopen）

## 運用上の注意

- `colcon build` のあとは、新しいターミナルを開くか `source install/setup.bash` を実行する
- HTTPS で取得したパッケージは、そのままでは push できない。push するなら SSH 鍵を転送したうえで `git remote set-url origin git@github.com:rabbits-robotics/<パッケージ名>.git` に切り替える
- `usbipd attach` は機器を挿し直すたびに要る。`--auto-attach` を付けると、そのウィンドウを占有して挿し直しに自動で追従する。attach には WSL の配布が 1 つ動いている必要があるので、先に `wsl -d Ubuntu` を開いておく
- usbipd 経由のシリアルは、受信がまとまって届く。周期の平均は合うが、間隔はばらつく
- シリアル変換機は、接続先のマイコンの電圧（3.3 V）に合うものを使う
- Linux のホストで使う場合は、devcontainer.json の WSLg 用マウントをホストの `/tmp/.X11-unix` に差し替え、`--privileged` は外して `--device` で必要な機器だけ渡す
- Docker Desktop のコンテナと実機の上位コントローラの間は、DDS の通信に制約がある。実機のトピックは実機側で見る

## ライセンス

MIT。[LICENSE](./LICENSE) を参照。
