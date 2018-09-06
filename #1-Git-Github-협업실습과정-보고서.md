## Pull Request시 Conflict상황에서 각자 Rebase 하는 법

팀 Repository를 생성하여 각자 Fork 후 Pull-request를 보내고, Conflict 이후 각자 Rebase하여 Pull-request를 최신 프로젝트에 맞게 갱신하는 방법을 알아본다.

### git사용

1. repository를 생성한다.
2. git clone으로 복사한다   
  예시) `git clone https://github.com/BPF-team-A/test-repo-TeamA.git`
3. cd를 이용하여 디렉토리변경  
  예시) `cd test-repo-TeamA`
4. `vi Read.md`를 클릭하여 안에 파일생성 wq를 마지막에 누르면 저장 후 나온다.
5. `git add Read.md` 또는 `git add .`를 이용해 스테이지에 올린다.
6. `git commit -m "First Commit"` 커밋시킨다.
7. `git push origin master`를 통해서 push한다.

### fork 떠서 쓰는법(바탕화면에 디렉토리하나 만들기:mkdir testfork, cd testfork)

1. 원래 파일이 있는곳으로 가서 fork를 한다.
2. fork해서 나온 주소를 git clone을 통해서 복사한다.  
  예시) `git clone https://github.com/HongSeongGi/test-repo-TeamA.git`
3. `cd test-refo-TeamA`를 사용해서 디렉토리 변경 후 거기에 있는 Read.md 파일을 수정한다.
4. `git add .` 또는 `git test-refo-TeamA` 로 add한다.
5. 커밋을 한다. 예시) `git commit -m "HongSeongGi Commit"`
6. push 한다. 예시) `git push origin master`
7. git-hub에서 pull-request를 한다.
8. 이미 원래파일이 수정되었으면 충돌이 발생하여 오류가 날 것이다.


#### Pull-request 진행 화면.
![](https://user-images.githubusercontent.com/30695823/44985408-3d7ac000-afbb-11e8-8bd1-ae954e9145fc.JPG)

### Pull request 충돌 시 해결 시나리오.
1. First Commit 제출 및 push.
![](https://user-images.githubusercontent.com/42794371/44985900-f7bef700-afbc-11e8-8672-5261bddec31e.PNG)
1. 다른 사람이 PR 한 뒤 Pull Request하여, conflict 발생.

![](https://user-images.githubusercontent.com/42794371/44985969-3c4a9280-afbd-11e8-8952-3eb3cd2a94cd.PNG)


### 해결 과정.
1. `git add remote upstream https://github.com/BPF-team-A/test-repo-TeamA.git`
2. `git fetch upstream master`
3. `git rebase upstream/master`
4. `vi Read.md` 들어가서 Read.md를 수정한다
5. `git add .`
6. `git rebase --continue`
7. `git push origin master -f`

![](https://user-images.githubusercontent.com/42794371/44986003-4d939f00-afbd-11e8-8e07-d3c71f50aa13.PNG)

