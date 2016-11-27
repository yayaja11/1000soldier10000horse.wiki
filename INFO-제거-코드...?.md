http://shaeod.tistory.com/320 참조 or  
  
#include <stdio.h>  
  
main()  
{  
 char name[50];  //파일의 이름을 저장할 변수  
 printf("enter remove file name\n");  
 scanf("%s",&name);  //파일이름을 입력받아 name에 저장  
   
   
 int nResult = remove(name); //해당 파일을 지운다.  
   
 if(nResult == 0)  
 {  
  printf("succes");  //지우기 성공  
 } else if (nResult == -1)  
 {  
  printf("fail");  //지우기 실패  
 }  
}  
[출처] C언어 파일삭제 함수 remove|작성자 Marbong