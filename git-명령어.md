## 문제 올리는 과정
### 1. 먼저 로컬 디렉토리를 최신화시킨다.
```
$ git pull origin main
```
### 2. 내 소스코드 파일들을 추가한 후 명령어를 통해 Staging Area로 commit할 파일들을 이동시킨다.
```
$ git add *
```
### 3. Staging Area에 있는 모든 파일들을 commit하여 변경사항을 반영한다.
```
$ git commit -m "programmes_문제번호_문제이름"
```
### 4. github repository에 push한다.
```
$ git push origin main
```

## 커밋 되돌리기
### 1. git log로 되돌리고 싶은 커밋의 id를 찾는다
```
$ git log
```
### 2. 되돌리고 싶은 커밋을 가리키게 한다
hard옵션은 되돌리고 싶은 커밋 이후의 커밋내용을 완전히 삭제
```
$ git reset --hard 커밋id(6글자)
or
$ git reset --soft 커밋id(6글자)
```
### 3. 이미 github에 push한 경우
이미 원격저장소에 push한 상태에서 커밋을 되돌리는 경우 커밋 싱크가 맞지 않아 push할 수 없다
이 경우 force 옵션으로 원격저장소 커밋내용을 복원한 커밋내용으로 전부 갈아끼운다.
```
$ git push -f origin main
```

되돌리려는 커밋 내용이 남겨져도 되는 내용이라면 reset대신 revert를 사용하자.
[참고링크](https://gitabout.com/8)



