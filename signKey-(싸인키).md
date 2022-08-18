signKey 란?
---
* PC(웹표준) 결제 모듈에서 사용되는 고유의 키 값입니다. <br>
* 구모듈(TX), 모바일, INIAPI 에서는 사용되지 않습니다. <br>
* 결제정보데이터의 위변조 방지를 위해 hash 값을 생성하여 비교/검증할 때 사용됩니다.<br>
* signkey 는 반드시 상점아이디(MID)와 매칭되는 key로 세팅하셔야 합니다.<br><br>

설정 방법
---
결제요청페이지(INIStdPayRequest 페이지) "signkey" 파라미터에 설정하실 수 있습니다. <br>
웹표준 샘플에는 테스트 상점아이디(INIpayTest) 의 signKey 가 미리 설정되어 있습니다. <br><br>

테스트를 완료하고 운영 환경으로 변경할 때, <br> 
실제 계약하신 상점아이디에 매칭되는 signKey 를 확인하셔서 설정해 주시면 됩니다. 

![image](https://user-images.githubusercontent.com/100749490/185270493-62ef5803-07ce-4677-a9be-05bdcf8ae345.png)





