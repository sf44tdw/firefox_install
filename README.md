# firefox_install
flatpakからのfirefoxのインストールの設定をする。

## uBlock Originをコマンドラインで追加する

以下は、FirefoxとuBlock Originを使用するカレントユーザで実行する。
`sudo`やrootユーザでは実行しない。

最初に、Firefoxを一度起動してプロファイルを作成し、その後Firefoxを終了する。

次のコマンドをカレントユーザのシェルで実行すると、Firefoxの既定プロファイルに
Mozilla Add-onsから署名済みのuBlock Originをダウンロードして追加する。

```bash
firefox_dir="$HOME/.var/app/org.mozilla.firefox/config/mozilla/firefox"
profiles_ini="$firefox_dir/profiles.ini"

if [ ! -f "$profiles_ini" ]; then
    echo "Firefoxのプロファイルが見つかりません。Firefoxを一度起動して終了してください。" >&2
    exit 1
fi

profile_path="$(
    awk -F= '
        /^\[Install/ { in_install = 1; next }
        /^\[/ { in_install = 0 }
        in_install && $1 == "Default" { print $2; exit }
    ' "$profiles_ini"
)"

if [ -z "$profile_path" ]; then
    echo "Firefoxの既定プロファイルを特定できません。" >&2
    exit 1
fi

extensions_dir="$firefox_dir/$profile_path/extensions"
mkdir -p "$extensions_dir"
curl --fail --location --retry 3 \
    --output "$extensions_dir/uBlock0@raymondhill.net.xpi" \
    https://addons.mozilla.org/firefox/downloads/latest/ublock-origin/latest.xpi
```

Firefoxを起動し、`about:addons`でuBlock Originが追加されていることを確認する。
初回起動直後に無効になっている場合は、uBlock OriginのトグルをONにする。
プロファイルへの書き込みは、Firefoxを終了した状態で行うこと。

### 任意のアドオンのURLを調べる

上記のURLは、uBlock OriginのMozilla Add-onsのアドオンページ
<https://addons.mozilla.org/firefox/addon/ublock-origin/> のスラッグ
`ublock-origin`から組み立てた「最新版のXPIを返すURL」である。

ほかのアドオンの場合も、Mozilla Add-onsで対象のアドオンページを開き、
`/addon/`の直後にある値をスラッグとして次のURLを組み立てる。

```text
https://addons.mozilla.org/firefox/downloads/latest/<スラッグ>/latest.xpi
```

リダイレクト先の現在バージョンのURLと、アドオンの拡張機能ID（GUID）を
APIから取得することもできる。次の`addon_slug`だけを対象のスラッグに変更する。

```bash
addon_slug="ublock-origin"
addon_info="$(
    curl --fail --silent --show-error \
        "https://addons.mozilla.org/api/v5/addons/addon/$addon_slug/"
)"

addon_id="$(
    printf '%s' "$addon_info" |
        python3 -c 'import json, sys; print(json.load(sys.stdin)["guid"])'
)"
xpi_url="$(
    printf '%s' "$addon_info" |
        python3 -c 'import json, sys; print(json.load(sys.stdin)["current_version"]["file"]["url"])'
)"

printf '拡張機能ID: %s\nXPI URL: %s\n' "$addon_id" "$xpi_url"
```

任意のアドオンを上のuBlock Originの手順と同じ場所へ配置する場合は、保存先を
`"$extensions_dir/$addon_id.xpi"`とし、`$xpi_url`をダウンロードする。
