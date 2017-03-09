# Visual Studio 2017 Community

Visual Studio 2017 (以下VS2017)のインストール時に遭遇するエラーとその対策です。

エラーは「ログの表示」をクリックすると見れます。

！ここに画像！

# エラー一覧と対処法

## https://aka.ms/VSSetupErrorReports?q=PackageId=Microsoft.IntelliTrace.CollectorCab;PackageAction=Install;ReturnCode=-2147024864

以下のようなログが表示された場合の対処法です。

```
この製品では、1 つ以上のパッケージ エラーにより、一覧表示されているワークロードとコンポーネントをインストールできませんでした。

不完全なワークロード
    C++ によるゲーム開発 (Microsoft.VisualStudio.Workload.NativeGame,version=15.0.26228.0)

不完全なコンポーネント
    C++ のプロファイル ツール (Microsoft.VisualStudio.Component.VC.DiagnosticTools,version=15.0.26208.0)
    DirectX 用グラフィックス デバッガーおよび GPU プロファイラー (Microsoft.VisualStudio.Component.Graphics.Tools,version=15.0.26208.0)
    Visual Studio C++ コア機能 (Microsoft.VisualStudio.Component.VC.CoreIde,version=15.0.26208.0)

以下の情報を使用してソリューションを検索し、上記のワークロードとコンポーネントの選択内容を変更してインストールを再試行するか、またはコンピューターから製品を削除することができます。

上記の不完全なワークロードとコンポーネントの原因となった個々のパッケージ エラーのコレクションを次に示します。これらの特定の問題に関する既存のレポートを検索するには、各パッケージ エラーから URL をコピーして Web プラウザーに貼り付けます。問題が既に報告されている場合は、ソリューションまたは回避策をその URL で見つけることができます。問題が報告されていない場合は、他のユーザーがソリューションまたは回避策を見つけることのできるように新しい問題を作成することができます。

パッケージ 'Microsoft.IntelliTrace.CollectorCab,version=15.0.26208.0' のインストールに失敗しました。
    検索 URL: https://aka.ms/VSSetupErrorReports?q=PackageId=Microsoft.IntelliTrace.CollectorCab;PackageAction=Install;ReturnCode=-2147024864
    影響を受けたワークロード
        C++ によるゲーム開発 (Microsoft.VisualStudio.Workload.NativeGame,version=15.0.26228.0)
    影響を受けたコンポーネント
        C++ のプロファイル ツール (Microsoft.VisualStudio.Component.VC.DiagnosticTools,version=15.0.26208.0)
        DirectX 用グラフィックス デバッガーおよび GPU プロファイラー (Microsoft.VisualStudio.Component.Graphics.Tools,version=15.0.26208.0)
        Visual Studio C++ コア機能 (Microsoft.VisualStudio.Component.VC.CoreIde,version=15.0.26208.0)
    ログ
        C:\Users\tf-miyaoka\AppData\Local\Temp\dd_setup_20170308094019_054_Microsoft.IntelliTrace.CollectorCab.log
    詳細
        リターン コード: -2147024864
        リターン コードの詳細: 別のプロセスで使用されているため、プロセスはファイル 'C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\CommonExtensions\Microsoft\IntelliTrace\IntelliTraceCollection.cab' にアクセスできません。
```

### 対処法

アンチウイルスソフトが起動している場合は、インストール中のみ無効化、もしくは終了してください。

### 原因

このログの肝は一番最後の `プロセスはファイル ... 省略 ...IntelliTraceCollection.cab にアクセスできません` の部分です。

これは何者かがファイルをロックした状態で読み込んでいるため、インストーラーがファイルにアクセスできずに発生しています。
この場合大抵アンチウイルスソフトでしょう。

cabファイルは圧縮されたファイルで、有名どころではZIPの仲間です。
これの中には有害な実行ファイルを含めることができるので、アンチウイルスソフトはそういうファイルを見つけたら調べます。

調べるだけなら良いのですが、調べている最中に解凍され、中身が実行された場合調べる意味がありません。
なので、恐らくアンチウイルスソフトはこのファイルを他のプログラムが読めないようにロックした上で検査するはずです。

そのためにこのエラーが発生していると考えられます。

似たようなファイルにアクセスできないエラーが発生した場合は、ファイルが存在しているか、邪魔をする存在がいないか調べて対処すれば大丈夫な可能性があります。
