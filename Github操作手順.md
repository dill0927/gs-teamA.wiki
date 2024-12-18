# Github操作手順

## [Gs 授業資料 GitHubを活用したチーム開発](https://yubase-inc.notion.site/GitHub-8bd419383cd84dcbadd32846261b1911)

## ブランチの命名規則
ブランチ名	役割	派生元	マージ先
master	公開するものを置くブランチ		
develop	開発中のものを置くブランチ	master	master
release	次にリリースするものを置くブランチ	develop	develop, master
feature-*	新機能開発中に使うブランチ	develop	develop
hotfix-*	公開中のもののバグ修正用ブランチ	master	develop, master


| ブランチ名  |     役割      | 派生元 | マージ先 |
| --- | ----------- | ------- | ------- |
| master   | 公開するものを置くブランチ |      　　 |          |
| develop    | 開発中のものを置くブランチ |      master |      master |
| release    | 次にリリースするものを置くブランチ |     develop |      develop, master |
| feature-*    | 新機能開発中に使うブランチ |   develop |      develop |
| hotfix-*    | 公開中のもののバグ修正用ブランチ |     master |      develop, master |

feature-*やhotfix-*は、*には適当な名前をつける