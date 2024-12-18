# Github操作手順

## [Gs 授業資料 GitHubを活用したチーム開発](https://yubase-inc.notion.site/GitHub-8bd419383cd84dcbadd32846261b1911)

## ブランチの命名規則

| ブランチ名  |     役割      | 派生元 | マージ先 |
| --- | ----------- | ------- | ------- |
| main   | 公開するものを置くブランチ |      　　 |          |
| develop-userid-YYYYMMDD    | 開発中のものを置くブランチ |      main |      main |
| release-YYYYMMDD   | 次にリリースするものを置くブランチ |     develop |      develop, main |
| feature-*-YYYYMMDD    | 新機能開発中に使うブランチ |   develop |      develop |
| hotfix-*-YYYYMMDD   | 公開中のもののバグ修正用ブランチ |     main |      develop, main |

feature-*やhotfix-*は、*には機能名等の適当な名前をつける

