**Pwrake** - Rakeの並列分散拡張

## 特徴
* Rakefile を書き換えずに、すべてのタスクを並列実行。 `multitask` は不要。
* 並列に実行する最大プロセス数を指定。
* SSHにより、リモートホスト上で分散実行。
* RubyのオープンクラスによるRakeへの機能拡張であるため、Rakeとの共存が可能。
* Gfarmファイルシステムを用いることにより、高いI/O性能を発揮。

## インストール
ソースコード(tgz/zip)をダウンロードし、サブディレクトリに移って次のコマンドを実行:

    $ ruby setup.rb

あるいは、RubyGems でインストール:

    $ gem install pwrake

## 使い方
### ローカルホストで最大4プロセスで並列実行:

    $ pwrake -j 4

### ローカルホストのコア数を最大プロセス数として並列実行:

    $ pwrake -j

### リモートホストを用いて並列実行：
1. 実行ホスト間で、Rakefileのあるディレクトリを、NFSやGfarmのような分散ファイルシステムで共有する。
2. 次のいずれかの方法で、実行ホストにSSHでパスフレーズなしでログインできるようにする。
  * `ssh-keygen` でパスフレーズを入力せずに作成した鍵を登録する
  * `ssh-add` でエージェントにパスフレーズを登録する
3. 実行ホスト名と使用コア数を、ホストファイルに記述する:

        $ cat hosts
        host1 2
        host2 2

4. オプション `--hostfile` か `-F` でホストファイルを指定して、 `pwrake` を実行:

        $ pwrake --hostfile=hosts

## その他のオプション

    -L, --logfile [FILE]                [Pw] Write log to FILE
        --ssh-opt, --ssh-option OPTION  [Pw] Option passed to SSH
        --pwrake-conf [FILE]            Pwrake configuation file in YAML:

* `pwrake_conf.yaml` : このファイルが当該ディレクトリに存在すれば、これを読んでオプションを設定する。これによりPwrakeオプションをコマンドラインに記述する手間を省くことができる。詳細は...

## Gfarm 関連

## Tested Platform
* Ruby 1.9.3, 2.0.0-preview1
* Rake 0.9.2.2
* Fedora 16 / Debian 5.0.7
