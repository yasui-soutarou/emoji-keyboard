# Emoji Palette 導入手順

対象はMicrosoft 365デスクトップ版のPowerPointです。アドインの起動と絵文字の挿入にはインターネット接続を使います。個人のPCで試すための手動登録で、証明書のインストールは不要です。PowerPointが［サインインする必要があります］と表示したときは、Microsoft 365の本人確認を済ませてからアドインの一覧を開き直してください。

## 登録ファイルを用意する

配布された `EmojiPalette.xml` を使います。手元にない場合は、次のリンクを右クリック（MacではControl＋クリック）し、リンク先を `EmojiPalette.xml` という名前で保存してください。[登録ファイルをダウンロード](https://yasui-soutarou.github.io/emoji-keyboard/manifest.xml)

## Windowsで初回登録する

1. エクスプローラーで自分のユーザーフォルダーに `EmojiPaletteCatalog` という専用フォルダーを作り、`EmojiPalette.xml` を入れます。
2. フォルダーを右クリックし、［プロパティ］→［共有］→［共有］を開きます。**共有先を自分のWindowsアカウントだけ**にして、読み取り・書き込みできることを確認します。［共有］を押し、表示されたネットワークパス（例 `\\MY-PC\EmojiPaletteCatalog`）をコピーします。
3. PowerPointで新しいプレゼンテーションを開きます。［ファイル］→［オプション］→［トラスト センター］（または［セキュリティ センター］）→［トラスト センターの設定］→［信頼されているアドイン カタログ］を開きます。
4. ［カタログ URL］に手順2の**ネットワークパス**を貼り付けます。［カタログの追加］を押し、追加した行の［メニューに表示する］をオンにします。［OK］で閉じてPowerPointを終了し、起動し直します。
5. ［ホーム］→［アドイン］→［詳細設定］→［共有フォルダー］で **Emoji Palette** を選び、［追加］を押します。以後は［ホーム］タブの［Emoji Palette］グループにある［絵文字を挿入］から開きます。

［共有フォルダー］が表示されない場合は、手順2のパスをエクスプローラーのアドレス欄に貼り、XMLが見えるか確認してください。組織が管理するPCでは、共有やカタログ登録を管理者が制限している場合があります。Microsoftはこの登録方式をテスト用としており、リボンを変更する更新では再登録が必要です。[Windowsの公式手順](https://learn.microsoft.com/ja-jp/office/dev/add-ins/testing/create-a-network-shared-folder-catalog-for-task-pane-and-content-add-ins)

## Macで登録・再登録する

1. PowerPointを終了します（⌘Q）。Finderで⇧⌘Gを押し、`~/Library/Containers/com.microsoft.Powerpoint/Data/Documents` を開きます。
2. 中の `wef` フォルダーに `EmojiPalette.xml` をコピーします。`wef` がない場合は作成し、再登録する場合は前回の同名ファイルを置き換えます。
3. PowerPointを起動し、プレゼンテーションを開きます。［ホーム］→［アドイン］→［開発者向けアドイン］の **Emoji Palette** を選択します。クリックで開かないときは、アドインの検索欄から Tab キーで Emoji Palette に移動し、Return キーを押します。[Macの公式手順](https://learn.microsoft.com/ja-jp/office/dev/add-ins/testing/sideload-an-office-add-in-on-mac)

PowerPointの再起動後に［絵文字を挿入］ボタンが見当たらないときは、手順3だけを繰り返します。XMLは登録済みのままです。画像を挿入した直後に［Designer］が開いたら、右側の［Emoji Palette］タブを選ぶと絵文字の一覧に戻れます。

## 絵文字を使う

- ［ホーム］の［絵文字を挿入］からパネルを開き、日本語・英語で検索するか、カテゴリのアイコンを選びます。
- 標準では幅約1.7 cmのSVG画像が入ります。非対応の環境ではPNGに切り替わります。［テキスト］を使うときは、先にスライド内のテキストボックスに入力カーソルを置きます。
- 絵文字にポインターを合わせて星を押すと、お気に入りに登録できます。右上の丸いボタンで肌の色を選べます。設定では配色を変更したり、資料の配布時に使う画像のクレジットをコピーしたりできます。
- 履歴とお気に入りは端末ごとに保存します。アドインは検索語や選んだ絵文字、スライドを外部に送信しません。アドインの配信時にGitHub Pagesがセキュリティ目的で接続元IPを記録します。[GitHub Pagesのデータ収集](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)

## 動作を確認する

1. ［絵文字を挿入］で証明書の警告なくパネルが開き、「電球」と「light bulb」のどちらでも💡が見つかることを確認します。
2. 標準の画像形式で💡をクリックします。スライドに入った画像をドラッグして移動し、角のハンドルで拡大します。
3. `.pptx` として保存してPowerPointを終了します。オフラインで開き直し、挿入した画像を編集できることを確認します。オンラインに戻し、新規プレゼンテーションでもパネルを開ければ登録完了です。

## アンインストールする

- **Windows** ではPowerPointを閉じ、専用フォルダーから `EmojiPalette.xml` を削除します。PowerPointの［信頼されているアドイン カタログ］で追加した行を削除し、PowerPointを再起動します。専用フォルダーの共有も解除できます。
- **Mac** ではPowerPointを終了し、上記の `wef` フォルダーから `EmojiPalette.xml` を削除してPowerPointを起動し直します。
- 削除後もボタンが残る場合は、Microsoftのキャッシュ消去手順を確認してください。Officeのキャッシュを消去すると、ほかのアドインの登録や端末に保存した履歴・お気に入りにも影響する場合があります。スライドに挿入済みの画像はファイルに残ります。[Microsoftのキャッシュ消去手順](https://learn.microsoft.com/ja-jp/office/dev/add-ins/testing/clear-cache)
