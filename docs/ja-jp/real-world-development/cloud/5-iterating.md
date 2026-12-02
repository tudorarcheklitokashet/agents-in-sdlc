---
title: "演習 5: GitHub Copilot の作業を反復的に改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関するいくつかのタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザイン チームが改善に使う関連ゲーム機能の作成、ハイ コントラストとライト モードを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善してもらいましょう。

### シナリオ

何度も説明したように、生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは必ずレビューし、通常の DevOps プロセスに沿って進めます。チーム全体によるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は非同期に、監視なしでタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリに対する読み取りアクセスのみを持ち、書き込みアクセスはコードを作成するブランチに限定されます。
- Cloud agent は GitHub Actions 内で実行され、作業用の独立した一時環境を作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加から確認しましょう。GitHub.com の通常の PR 画面を使います。

> [!NOTE]
> PR を確認するときに、ファイアウォールによって GitHub Copilot がブロックされたという警告が表示されることがあります。Copilot は MCP サーバーなどの外部リソースに対するアクセスが既定で制限されているため、これは**想定される動作**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択してプルリクエスト一覧を開きます。
3. **Add missing documentation** などのタイトルのプルリクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストに **[WIP]** が付いています。その場合は作業の完了を待ちます。数分かかることがあるので、休憩を取ったり、ここまでに学んだことを振り返ったりしてください。

4. プルリクエストの準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![「Files changed」タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc のドキュメント コメントなど、更新されたコードを確認します。具体的な変更内容は状況によって異なります。

    差分を見ながら、TSDoc のドキュメント コメント、TypeScript の規約、ファイル コメント ヘッダーを確認します。これらは演習 2 の最初に確認したカスタム命令ファイルによって追加されたものです。

6. 更新内容に問題がないことを確認したら、**Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示す状態を確認します。
8. ワークフローの承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

Copilot とのプルリクエスト作業は一方通行ではありません。チーム メンバーと同じように、プルリクエストのコメントやコード内のインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、それに対応する新しいセッションを開始します。結果は確率的に変わるため、特定の文面を指定することはできません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、役割を説明する短いコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc のドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. **@copilot** をほかのユーザーと同じようにメンションし、生成されたドキュメントの変更をコメントで依頼します。上記の案や、コードベースに必要なドキュメントに関する別の提案を使ってください。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は更新を行う新しいセッションを開始します。
3. **Back to pull request** を選択してプルリクエストに戻れます。

    ![「Back to pull request」ボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業完了後、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

満足するまで反復できます。問題がなければ、ドラフトからレビュー可能な状態に変更して、main ブランチにマージします。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲームの詳細ページに関連ゲームを表示する issue を解決するため、Copilot が作成した PR を確認しましょう。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容に問題がないことを確認したら、**Conversation** タブに戻り、下へスクロールします。
6. ワークフローの承認待ちを示す状態を確認します。
7. ワークフローの承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストすることもできます。Codespace に移動し、ターミナルを開いて、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に `<branch-name>` を置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を実装しました。これまでと同様に、Copilot cloud agent に追加の変更を依頼して反復できます。たとえば、表示する関連ゲームの数を調整することや、カスタム命令を更新する前に割り当てた issue なので、コメント ヘッダーや TSDoc コメントを追加することを依頼できます。**Conversation** タブでコメントを追加すると、Copilot がそれを確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタム エージェントを使って実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストに **[WIP]** が付いています。その場合は作業が完了するまで待ちます。数分かかることがあります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モード切り替え用の UI コンポーネント。
   - 利用者の設定を保存する local storage の使用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更。
   - アクセシビリティ属性 (ARIA label、キーボード ナビゲーションなど)。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容に問題がないことを確認したら、**Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示す状態を確認します。
8. ワークフローの承認待ちがある場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック セクションにワークフローがキューに登録されたことが表示されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルを開いて、Copilot が作成したブランチ名に `<branch-name>` を置き換え、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードを切り替えます。ページを再読み込みしても設定が維持されることを確認してください。

アクセシビリティ カスタム エージェントは、アクセシビリティのベスト プラクティスに沿って機能を実装するよう Copilot を導きました。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

Cloud agent は、実際のバックログ項目を任せ、その間に別の作業を進めるときに効果を発揮します。習慣にするため、リポジトリに issue をいくつか作成して Copilot に割り当ててみてください。たとえば次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。各レッスンで、次のことを行いました。

- **このリポジトリに用意されたカスタム命令ファイルを確認し、cloud agent の出力への影響を確認しました。**
- **issue を Copilot cloud agent に割り当て、環境のセットアップ、計画、非同期の実行を確認しました。**
- **アクセシビリティ用のカスタム エージェントを作成して使い、ハイ コントラストとライト モードの切り替えを追加しました。**
- **Copilot agents page を mission control として使い、実行中のアクセシビリティ セッションを監視して案内しました。**
- **cloud agent のプルリクエストをレビューして反復し、変更を依頼するために `@copilot` にメンションし、ワークフローを承認しました。**

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学びたい場合は、別のハーネスで今回の経験を補えます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE 内で Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、agent skill、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 件リリースします。

自分のリポジトリでは、次のアイデアを試してください。

- リファクタリングやテスト範囲の拡充に関する issue を cloud agent に割り当てます。
- 別の分野向けのカスタム エージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの構成][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
