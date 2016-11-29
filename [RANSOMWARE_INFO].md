HELLO, (UID 명령어 처리).  
  
지정된 경로 내의 모든 파일들이 암호화되었다.  
(Default path: /Home/(UID 명령어 처리)/Desktop/ransomeware)  
복호화를 원한다면 다음 순서를 진행하라.  
  
Decrypt 방법: 컴파일 후 실행  
  
1번. 컴파일  
gcc decrypt.c -lcrypto -o [파일명]  
  
예시) gcc decrypt.c -lcrypto -o decrypt  
decrypt.c에 해당되는 실행파일 decrypt[파일명] 가 생성됨.  
  
주의사항) 컴파일시, -가 뜨면 '오류'이므로, decrypt.c 파일의 코드를 수정해야할 수 있음  
  
2번. 실행  
2-1. ./decrypt  
2-2. 생성된 decrypt 파일 double click  
  
  
참고) https://www.youtube.com/-  