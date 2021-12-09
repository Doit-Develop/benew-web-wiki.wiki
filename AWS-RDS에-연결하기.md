1. MySQL Client, MySQl Workbench, HeidiSQL 등 선호하는 프로그램을 설치한다.
> ERD 생성 등 다양한 기능을 원하면 MySQL Workbench 추천👍, 가볍게 쓰려면 HeidiSQL 추천👍

2. AWS RDS 보안그룹에 본인의 IP를 추가 혹은 업데이트한다.  
▶ AWS 콘솔 로그인 > EC2 > 네트워크 및 보안  > 보안그룹 > RDS에 해당하는 것 선택 > 인바운드 규칙 편집  
유형: MYSQL/AURORA   
프로토콜: TCP  
포트범위: 3306   
소스: [내 IP]   
설명: 본인 이름

3. RDS의 엔드포인트 IP와 포트를 확인한다.  
▶ RDS > 데이터베이스 > 해당 데이터베이스 선택 > 연결&보안 탭에서 **엔드포인트**와 **포트** 확인

4. 설치한 데이터베이스 관리 프로그램을 실행하고 다음의 정보로 세션을 추가한다.  
네트워크 유형: MySQL(TCP/IP)  
호스트명/IP: RDS 엔드포인트  
포트: RDS 포트  
사용자명: Benew 공용계정정보 확인  
비밀번호: Benew 공용계정정보 확인  
