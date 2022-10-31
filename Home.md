Welcome to the teamwork01 wiki!

```mermaid
gitGraph
	commit id: "commit 1"
	branch dev
	commit id: "dev 2-1"
	branch feature-1
	commit id: "f-1 1"
	commit id: "f-1 2"
	branch feature-2
	commit id: "f-2 1"

	checkout feature-1

	checkout dev
	merge feature-1 tag:"기능추가-1"
	checkout feature-2
	commit id: "f-2 2"
	checkout dev
	merge feature-2 tag:"기능추가-2"

	branch staging
	commit id: "테스트-1"
	commit id: "테스트-2"
	checkout main
	merge staging tag: "배포"

```