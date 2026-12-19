# [endpoint] injector (medium)

* **Platform / Source**: cyberdefenders
* **Category**: injector (Memory)
* **Target File / URL**: https://cyberdefenders.org/blueteam-ctf-challenges/injector/

---
먼저 문제 풀기에 앞서 이번 write up은 cyberdefenders의 문제들을 다 풀어보고 문항들의 흐름을 참고해서 다시 처음부터 분석해보는 식으로 작성되었습니다.(with cluade 조언)

## Senario
  한 회사의 웹 서버가 웹사이트를 통해 해킹당했습니다. 저희 팀은 적시에 현장에 도착하여 실행 중인 시스템과 메모리의 포렌식 이미지를 캡처하여 추가 분석을 진행할 수 있었습니다.
  SOC 분석가로서 당신은 해당 이미지를 마운트하여 시스템이 어떻게 침해되었는지, 그리고 공격자가 어떤 작업/명령을 실행했는지 파악해야 합니다.



	
##  분석 환경 및 자료 (사용한 OS, 도구와 버전, 각 도구를 쓴 용도)
	> FTK imager, RegistryExplorer, volatility3
	> memdump.mem(메모리 파일), s4a-challenge4(캡쳐한 파일)

	
## 분석 과정
 	1. 증거 확인 (받은 파일의 이름·형식·크기, 분석 전후 해시값, 해시를 확인한 이유)
		• sha1sum "/mnt/d/23-Injector/temp_extract_dir/Breach/memdump.mem" 
       		> SHA1 : 5f3fc1682f0cc969240627be9241dd59c1fdb833(분석 전)
			> SHA1 : 5f3fc1682f0cc969240627be9241dd59c1fdb833(분석 후) -> 파일 손상 없음

	   
## 시스템 파악 (컴퓨터 이름·시간대·OS·계정 목록·웹 서버 구성, 각각 찾은 위치와 명령어, 이 정보가 뒤의 분석에 왜 필요한지)
	1. clean하게 만든 SYSTEM, SOFTWARE, SAM registry로 시스템 정보들을 확인함
     	• computername : WIN-L0ZZQ76PMUF
      		> ControlSet001\Control\ComputerName\ComputerName
    	• active Time zone : 420
      		> ControlSet001\Control\TimeZoneInformation
     	• IP : 빈칸(?)
       		> ControlSet001\Services\Tcpip\Parameters\Interfaces
     	• OS : Windows Server (R) 2008 Standard, 6.0 version
       		> Microsoft\Windows NT\CurrentVersion
    	• 종료 시간 : 24-09-82-5F-86-ED-D0-01 -> 2015년 9월 12일 18:10:57 -> 2015년 9월 12일 11:10:57(local time, UTC기준)
       		> ControlSet001\Control\Windows
     	• 유저 : 500, 501(Guest 계정인 듯) 1005(user1), 1006(hacker) 
       		> Domains\Account\Users
			> 1005랑 1006의 생성된 시점이 약 20초 차이로 수상함
			
		+ 시스템 파악을 위해 registry파일들을 clean하게 만들어서 저장해야 분석하기 좋음
    		> ./rla.exe -d "D:\in" --out "D:\out" (log 파일들도 같이 뽑아내야 clean하게 만들 수 있음)

			
## 첫 단서 찾기 ("웹사이트로 침해됨"이라는 설명을 보고 처음 의심한 곳, 그곳을 고른 이유, 처음 "이상하다"고 느낀 결과)
	1. 먼저 지금까지 문제 푼 경우 IP쪽이나 application에서 침투가 발생했을 것 같고 여기서 웹사이트랑 연관된 것을 확인해보면 될 것 같다고 생각함
		• Application
			1. application은 SOFTWARE 레지스트리 내부 어디에 있는지 몰라서 검색하여 루트를 찾아보니 Microsoft\Windows\CurrentVersion\Uninstall에 있는 것을 확인
				> Oracle VM VirtualBox Guest Additions 4.3.30, XAMPP, Microsoft Visual C++ 2008 Redistributable - x86 9.0.21022(총 3개 발견)
			2. 이중에서 검색하여서 인터넷에 연관된 것은 XAMPP 한개로 좁혀짐
		• IP
			1. volatility3를 이용해 windows.netscan 플러그인을 사용하여 캡쳐 한 당시의 상태를 확인함
				1. httpd.exe(PID : 2796) -> listening
				2. FileZilla Server(파일 전송 서버) -> listening
				3. mysqld.exe(데이터 관리)
				4. svchost.exe는 established인데 이는 윈도우 기본 서비스라 정상으로 추측
			2. 여기서도 동일하게 인터넷에 검색해보니 웹이랑 관련된 것은 httpd.exe(appache 관련), FileZilla Server, mysqld.exe로 확인됨
	2. XAMPP에 대해서 찾아보니 웹 사이트 만들 때 사용하는 종합 파일이고 이 안에 Appache가 중요하게 엮여있는 것을 확인!
	3. httpd.exe라는 열려있는 문을 통해 들어온 것인가 추측
	4. httpd는 찾아보니 웹 서버 프로그램이고 이를 확인할 때 로그들을 보면 좋은데 로그들의 경로는 httpd.conf라는 설정 파일에 있는 것을 알게됨
	5. httpd.conf를 찾아서 보니 error.log랑 access.log에 대해서 봐야 할 것 같음
		<img width="377" height="80" alt="image" src="https://github.com/user-attachments/assets/21e03e05-b020-44a6-bb83-e8d0242a9118" />
		<img width="291" height="102" alt="image" src="https://github.com/user-attachments/assets/1b204750-daf6-4d1a-b305-792fde3e435c" />
	


	
## 공격자 특정 (공격자 IP를 골라낸 방법, 정상 요청과 구분한 기준, 그 IP의 요청을 시간순으로 본 결과)
	1. access.log를 봤는데 여러 IP가 있었고 똑같은 IP가 중복으로 많이 있는 것들을 추려보니 192.168.56.102로 확인됨
	2. claude를 통해 해당 ip만 나오게 출력했고 시간, 시(긴 공백) · 누(ip 혹은 도구 변화) · 어(공격 페이지 변화)를 가지고 로그들의 큰 틀을 나눔
		> 		1  처음 접속
				2  시간대 변경(날짜가 바뀜)
				3  사용한 도구가 msie로 바뀜
				4  사용하는 도구가 다시 firefox로 바뀜
				5  "어"에 해당되는 분석하는 파일이 /fi로 바뀜
				6  분석하는 파일이 /sqli로 바뀜
				7  사용하는 도구가 sqlmap으로 바뀜
				8  분석하는 파일이 /login.php -> /sqli로 바뀜
				9  시간대 변경 + 사용하는 도구 firefox로 변경
				10  사용하는 도구 sqlmap으로 바뀜
				11  사용하는 도구 firefox로 바뀜

## 공격 종류 분류 (요청들을 SQLi·LFI·파일 업로드·명령 주입 등으로 나눈 기준, 공격별 대표 요청, 인코딩을 푼 방법, 공격 도구를 썼다고 본 근거)				
	1.  큰 틀은 구분 했지만 내용 해석이 힘들어서 cluade에게 해석을 부탁하니 msie를 사용하는 곳에서 크롤링(페이지 분석)이 발생했는데 이때 없던 새로 생기고 지운 파일들과 새로 만든 폴더를 중점으로 알려줌
			1	tmpukudk.php	C:\xampp\htdocs\	sqlmap이 만든 업로더 (삭제됨)
			2	tmpbiwuc.php	C:\xampp\htdocs\	sqlmap이 만든 웹셸 (삭제됨)
			3	tmpudvfh.php	C:\xampp\htdocs\	sqlmap 2회차 업로더 (삭제됨)
			4	tmpbrjvl.php	C:\xampp\htdocs\	sqlmap 2회차 웹셸 (삭제됨)
			5	phpshell.php	C:\xampp\htdocs\dvwa\hackable\uploads\	업로드한 웹셸, dir·mkdir 실행
			6	c99.php	C:\xampp\htdocs\dvwa\	가장 중요. 만든 요청이 로그에 없음 → 출처 확인 필요
			7	phpshell2.php	C:\xampp\htdocs\dvwa\hackable\uploads\	마지막으로 업로드한 웹셸
			8	abc (폴더)	…\uploads\abc (추정)	mkdir 성공 증거
			9 	LFI(local File Inclusion)이라고 웹에서 입력하는 요청을 변형하여 내부 파일들을 볼 수 있는 방식도 사용됨
				<img width="1243" height="149" alt="image" src="https://github.com/user-attachments/assets/cd9bb196-7558-44eb-9f6e-991ae0827f3a" />
			10 SQL Injectino 발생

	2. 새로 생긴 파일들의 상위 폴더들이 신기한게 많아서 검색해봄
		> htdocs는 XAMPP 웹 서버가 웹 사이트 파일들을 불러오는 기본 폴더(웹 루트)이며, DVWA는 이 폴더 안에 넣어서 실행하는 모의해킹 실습용 웹 애플리케이션인 것을 알게됨

	3. 그 다음에는 뭐를 분석할지 몰라서 cyberdefenders의 질문을 보니 명령어와 관련된 것을 발견함
		<img width="1216" height="90" alt="image" src="https://github.com/user-attachments/assets/a1a9d7b9-7207-4621-a0b3-56ed21aab94d" />
		> 해당 내용들을 보면 dvwa에서의 exec는 명령어를 실행해주는 페이지 이고 여기에 여러 값들을 넣어서 POST로 명령어를 실행했다는 것을 cluade에게 물어봐서 알게됨
		
		  그래서 access.log는 httpd.conf 즉 httpd의 설정 내부의 내용이니 httpd.exe에서 명령어를 실행했을 것이고 해당 PID를 가지고 dump한 뒤 vol.py에서 무슨 내용들이 있었는지 확인해봄
		  <img width="584" height="145" alt="image" src="https://github.com/user-attachments/assets/e04fcff6-195d-4675-b0b3-35d29c124cc2" />
		  	• 해당 내용은 문제에서 hacker에 사용자에 대한 질문이 있기도 하고 앞서 찾은 정보에 hacker라는 수상한 유저가 있어서 hacker로 정했음

		  Zp6.102+%26%26+net+user+hacker+hacker+/add&submit=submit
		  ip=192.168.56.102+%26%26+net+localgroup+%22Remote+Desktop+Users%22+hacker+%2Fadd&submit=submit$
		  해당 두개의 내용을 확인하니 hacker라는 유저를 만들고(net user)  원격 데스크톱 사용자 그룹에 넣는 명령이라는 것을 claude를 통해 알게됨
		  	-> 지속성을 위한 방식으로 (MITRE ID : T1136.001)
		  이중 검증을 위한 방식이 뭐가 있나 검색하니 hashdump라는 volatility 플러그인을 알게됨
		  <img width="857" height="266" alt="image" src="https://github.com/user-attachments/assets/6836142d-fde3-4566-a021-11997422c675" />
		 	 -> 실제로 있음

	4. 딱히 그 이후는 뭔가 연관이 없는 것 같아서 access.log로 돌아와서 살펴보니 이상하게 긴 16진수로 인코딩 된 로그가 하나 있어서 cyberchef로 인코딩 해봄
		<img width="1256" height="200" alt="image" src="https://github.com/user-attachments/assets/4c58bae0-dbf6-41b5-a518-2c9d8815e1e5" />
		<img width="634" height="547" alt="image" src="https://github.com/user-attachments/assets/340323a4-2d6c-4f06-9742-0162849122ca" />
		내용은 sqlmap이 만든 파일 업로더였음. 업로드된 파일을 지정한 폴더(기본값: 웹 루트)에 저장하고 실행 권한을 주는 기능만 있었고 이를 이용해 파일을 올리고 지운 흔적을 확인하게 됨
		


## 결론
	결국 이 사고는 외부에 공개된 웹 서버(XAMPP)에 실습용 취약 웹 앱인 DVWA가 있었고 이를 이용함.
	공격자(192.168.56.102)는 DVWA의 Command Injection, SQL Injection, 파일 업로드 취약점을 이용해 서버에서 명령을 실행했다.
	Command Injection으로 net user, net localgroup 명령을 실행해 hacker 계정을 만들고 원격 데스크톱 사용자 그룹에 넣었다.(지속성)
	sqlmap으로 SQL Injection을 자동화해 웹 루트에 업로더를 심고, 이를 통해 웹셸을 올려 명령을 실행한 뒤 두 파일을 삭제했다. 같은 과정이 두 번 반복됐다.
		-> 즉 RDP(Remote Desktop Protocol)을 만들어 계속 해킹하려는 것이 중점인 것 같다.

## 후기
	1. 솔직히 cyberdfenders의 문제들은 무엇을 구해야 하는지 알기에 쉽게 풀지만 풀고 나서도 이렇게 혼자 스스로 분석하려고 하면 이걸 어떤 것 부터 시작해서 연관지어서 풀어내야하는지는 지금도 잘 모르겠다.
		(지금 이 writeup이 엉망인 이유...)
	

       

