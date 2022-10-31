Welcome to the teamwork01 wiki!

```mermaid
gitGraph
	commit id: "commit 1"
	branch dev
	commit id: "dev 개발자 브랜치"
	branch Hana
	branch Yujin
    branch Jeongik
    branch Sanghyun
    checkout Hana
	commit id: "정하나 최초커밋"
    checkout Yujin
	commit id: "박유진 최초커밋"
    checkout Jeongik
	commit id: "이정익 최초커밋"
    checkout Sanghyun
    commit id: "김상현 최초커밋"
    checkout dev
    commit id: "merge 준비"
    merge Hana tag:"기능추가-1"
    merge Yujin tag:"기능추가-1"
    merge Jeongik tag:"기능추가-1"
    merge Sanghyun tag:"기능추가-1"




```