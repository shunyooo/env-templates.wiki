開発の対応状況によって移り変わりが激しいのでメモ

設定系メモ

- CPU表示：https://github.com/yuvipanda/nbresuse#cpu-usage
- メモリ監視設定：https://github.com/jtpio/jupyterlab-system-monitor#configuration
- ショートカット用コマンド名一覧: https://github.com/jupyterlab/jupyterlab/blob/7e67f49160e185b93bfc251c05de050dd65524a6/packages/notebook-extension/src/index.ts#L69



# ミドルウェア系

## [ipywidgets](https://github.com/jupyter-widgets/ipywidgets/tree/master/packages/jupyterlab-manager)

グラフの描画、プログレスバーの表示などで必須。

```
pip install ipywidgets
jupyter labextension install @jupyter-widgets/jupyterlab-manager --no-build
jupyter nbextension enable --py --sys-prefix widgetsnbextension
jupyter lab build --minimize False
```

## [ipyvolume](https://github.com/maartenbreddels/ipyvolume)

Plotly等を用いて高度なグラフを描画したいときに必要。

# 必須Util

## [toc](https://github.com/jupyterlab/jupyterlab-toc)

必須。目次表示。

```
jupyter labextension install @jupyterlab/toc
```

## [jupyterlab-lsp](https://github.com/krassowski/jupyterlab-lsp)

TODO: 結構インストールが難しそうなので対応しておく

- カーソルホバー時に説明表示
- Warningの下線表示
- 定義へのジャンプ
- リファレンスのハイライト
- 自動補完
- 引数表示
- 変数名変更

等々の細かいUX向上

[インストール](https://jupyterlab-lsp.readthedocs.io/en/latest/Installation.html#Install-Jupyter[Lab]-LSP)

```bash
# フロント
pip install jupyter-lsp=0.8.0
jupyter labextension install @krassowski/jupyterlab-lsp@1.0.0
# サーバ
pip install python-language-server[all]
```



## [jupyterlab-nvdashboard](https://github.com/rapidsai/jupyterlab-nvdashboard)

GPU含めメモリや使用率を監視。Daskにも対応している。



## [jupyterlab-system-monitor](https://github.com/jtpio/jupyterlab-system-monitor)

メモリ監視。本当は[jupyterlab-nvdashboard](https://github.com/rapidsai/jupyterlab-nvdashboard)が使いたいが、JupyterLab2.0系に対応していないので、とりあえずこちらを採用。 → [対応されたっぽい](https://github.com/rapidsai/jupyterlab-nvdashboard/pull/62)



# ちょっとしたUtil

## [jupyterlab_templates](https://github.com/jpmorganchase/jupyterlab_templates)

テンプレートが作れるやつ。そんなに使ってない。



- git
- code formatter
- https://github.com/aquirdTurtle/Collapsible_Headings

```
jupyter labextension install @aquirdturtle/collapsible_headings
```

![image-20200523040144817](https://tva1.sinaimg.cn/large/007S8ZIlgy1gf1tfvovk7j30db064wg0.jpg)