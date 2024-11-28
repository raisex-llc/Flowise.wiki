# Syncについて

当リポジトリは https://github.com/FlowiseAI/Flowise からForkしている。  
mainブランチは定期的に「Sync fork」ボタンを押してFork元のFlowiseと同期を取る。  

<img width="925" alt="スクリーンショット 2024-04-22 18 58 55" src="https://github.com/raisex-llc/Flowise/assets/129368256/4e73a81b-dea8-429d-8fd5-411f6df7994f">


# raisex-mainブランチについて

[4c2ba109fd7cafd4bbeb9a297a489483dcbd757d](https://github.com/raisex-llc/Flowise/commit/4c2ba109fd7cafd4bbeb9a297a489483dcbd757d) のコミットから `raisex-main` ブランチを作成した。  
これをraisexのmainブランチとする。

# バージョンアップ追従フローについて

1. `raisex-main` からmain取込み用のトピックブランチを作成する。
2. トピックブランチに `main` をマージする。
3. トピックブランチと `raisex-main` とのコンフリクトがあれば解決する。
4. トピックブランチを `raisex-main` にマージする。

# raisexでのFlowiseカスタムについて

Githubフローを採用する。  
`raisex-main` ブランチからトピックブランチを作成してカスタムする。