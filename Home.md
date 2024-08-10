![image](https://github.com/user-attachments/assets/eb83ff32-fdf8-4a7a-9f64-dafd2e9d756b)  
레포에 공식 Docs로 커밋하기는 애매한데,  
"어? 이 부분은 왜 이렇게 되어있지?"하고 궁금해할만한 것들을 모아보아요.  
     
## Index
- [링크명](링크URL)
- [링크명](링크URL)
- [링크명](링크URL)
  
  
## Wiki 작성방법 가이드

### 마크다운 문법에 익숙하지 않다면?
이 링크를 참조! [github| ihoneymon/how-to-write-by-markdown.md](https://gist.github.com/ihoneymon/652be052a0727ad59601)
   
### 위키에서 마크다운을 적기가 영 불편하다면?
위키는 마크다운 문법으로 작성하면 되는데    
로컬에서는 Typora, VScode 편집기를 추천드리고,   
혹은 notion으로 작성한 다음 마크다운으로 추출해도 됩니다.   
    
### 다른 레포에서 작성한 위키를 옮기고 싶다면?
다른 레포지토리에서 작성한 위키는 아래 방법으로 옮길 수 있대요.  
```shell
# 레포지토리의 위키를 클론하고 
git clone --mirror https://github.com/your-namespace/your-project.wiki.git
# 해당 디렉토리로 이동한 다음
cd your-project
# 푸시해주면 됩니다
git puth --mirror https://github.com/your-namespace/your-project.wiki.git
```

