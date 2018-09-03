Pull Request시 Conflict상황에서 Rebase하며 실습하는 과정을 설명합니다.
```
충돌 났을 때 해결하는 방법
1.  git add remote upstream https://github.com/BPF-team-A/test-repo-TeamA.git
2.  git fetch upstream master
3.  git rebase upstream/master
4.  vi Read.md 들어가서 Read.md를 수정한다
5.  git add .
6.  git rebase --continue
7. git push origin master -f
```
