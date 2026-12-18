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
				


	
## 공격 종류 분류 (요청들을 SQLi·LFI·파일 업로드·명령 주입 등으로 나눈 기준, 공격별 대표 요청, 인코딩을 푼 방법, 공격 도구를 썼다고 본 근거)
공격 결과 확인 (로그에 나온 파일이 디스크에 실제로 있었는지, 파일 해시, 코드가 하는 일, 웹셸로 실행한 명령과 그 의미)
서버 안에서 한 일 (로그로 알 수 없어 메모리로 넘어간 이유, 그 프로세스를 고른 이유, 덤프·검색 방법과 검색어를 정한 이유, 찾은 명령을 풀어 쓴 결과)
지속성 (공격자가 남긴 계정·권한·방화벽 변경, 공격자 것이라고 판단한 근거 여러 개와 각각이 증명하는 것, 확인하지 못한 부분, 해당 MITRE ATT&CK 기법과 고른 이유)
##  한눈에 보기 (무엇을 분석했고 무엇을 찾았는지 3~5줄, 공격 흐름 한 줄 요약)
	추후에 다 하고 만들기

4. 타임라인 (시각 기준인 시간대, 사건을 시간순으로 정리, 시각이 확인된 것과 추정한 것 구분)

5. 막혔던 점과 해결 (하려던 것, 막힌 것, 처음 생각한 원인, 진짜 원인과 찾은 방법, 다음에 쓸 내 규칙)

6. 취약점 관점에서 본 원인 (각 공격이 가능했던 근본 원인, 한 곳만 막았어도 흐름이 끊겼을 지점, 막는 방법)

7. 배운 점 (새로 알게 된 것, 다시 한다면 바꿀 순서, 다음 랩에서 시도할 것)

8. 참고 자료 (참고한 writeup과 참고한 부분, 그 뒤 직접 확인한 내용)

## 이번에 해볼 문제 분석 흐름
  0. 자주 쓰이는 자료 수집(registry, evtx, MFT 등...)
  1. 시스템 파악(누구인가?)
  2. 공격 표면(어디로 들어왔나?)
  3. 침투(어떻게?)
  4. 실행(무엇을 실행한건가?)
  5. 지속성/권한 상슴(유지하기 위한 행동은 무엇인가?)
  6. 목적 달성(뭘 한건가?)
  7. 타임라인



  ## 2. 공격 표면
  	1. 일단 어느 곳으로 침투가 가능한지 생각해 봤을 때 경험상 IP 혹은 특정 애플리케이션으로 많이 들어왔던 것 같음
	
		• 애플리케이션
			1. Oracle VM VirtualBox Guest Additions 4.3.30, XAMPP, Microsoft Visual C++ 2008 Redistributable - x86 9.0.21022(총 3개 발견)
				> 외부에 입력을 받는 것만 걸러내면 XAMPP만 남음(Apache(웹 서버) + MySQL(DB) + PHP를 한 번에 설치하는 패키지)
				> Microsoft\Windows\CurrentVersion\Uninstall
		• IP(listening, established 찾기)
			1. httpd.exe(appache 관련, PID : 2796) -> listening
			2. FileZilla Server(파일 전송 서버) -> listening
			3. mysqld.exe
			4. svchost.exe는 established인데 이는 윈도우 기본 서비스라 정상으로 추측
				> netscan
		• fDenyTSConnections : 1 -> 원격 데스크톱 접속 거부로 설정됨 확인
				> SYSTEM\ControlSet00X\Contro\Terminal Server
	2. 시나리오에서 웹 사이트를 통해 해킹 당했다고 하니 XAMPP의 Apache(httpd)에서 해킹 당했을 가능성이 높음
			> C:/xampp/apache/conf/httpd.conf
		• XAMPP가 Apache라는 웹 사이트를 띄우는 것이고 httpd에서 실제로 문이 listening 상태로 열려 있기 때문
			> ServerRoot "C:/xampp/apache"
			> DocumentRoot "C:/xampp/htdocs" -> 웹 루트(즉 웹 파일들 분석)
			> ErrorLog "logs/error.log -> C:/xampp/apach/logs/error.log -> 에러 분석시 필요
			> CustomLog "logs/access.log" combined -> C:/xampp/apach/logs/access.log -> 출입 기록
## 3. 발견한 로그들 분석
	1. access.log 부터 분석하기
		• 기본적으로 이런 GET, POST같은 경우 SQL injection인 경우를 겪어봐서 %28(== "(")와 같은 keyword를 기준으로 검색해봄
			> 192.168.56.102 이놈이 범인일 확률 높으니 이 IP를 토대로 분석하기(claude를 통해 해당 IP만 필터링 해서 출력함)
			> 시(긴 공백) · 누(ip 혹은 도구 변화) · 어(공격 페이지 변화)를 가지고 로그들의 큰 틀을 나눔

				1. 처음 접속
				2. 시간대 변경(날짜가 바뀜)
				3. 사용한 도구가 msie로 바뀜
				4. 사용하는 도구가 다시 firefox로 바뀜
				5. "어"에 해당되는 분석하는 파일이 /fi로 바뀜
				6. 분석하는 파일이 /sqli로 바뀜
				7. 사용하는 도구가 sqlmap으로 바뀜
				8. 분석하는 파일이 /login.php -> /sqli로 바뀜
				9. 시간대 변경 + 사용하는 도구 firefox로 변경
				10. 사용하는 도구 sqlmap으로 바뀜
				11. 사용하는 도구 firefox로 바뀜
		
		• 큰 틀은 구분 했지만 내용 해석이 힘들어서 cluade에게 부탁하니 msie를 사용하는 곳에서 크롤링(페이지 분석)이 발생했는데 이때 없던 새로 생기고 지운 파일들과 새로 만든 폴더를 중점으로 알려줌
			1	tmpukudk.php	C:\xampp\htdocs\	sqlmap이 만든 업로더 (삭제됨)
			2	tmpbiwuc.php	C:\xampp\htdocs\	sqlmap이 만든 웹셸 (삭제됨)
			3	tmpudvfh.php	C:\xampp\htdocs\	sqlmap 2회차 업로더 (삭제됨)
			4	tmpbrjvl.php	C:\xampp\htdocs\	sqlmap 2회차 웹셸 (삭제됨)
			5	phpshell.php	C:\xampp\htdocs\dvwa\hackable\uploads\	업로드한 웹셸, dir·mkdir 실행
			6	c99.php	C:\xampp\htdocs\dvwa\	가장 중요. 만든 요청이 로그에 없음 → 출처 확인 필요
			7	phpshell2.php	C:\xampp\htdocs\dvwa\hackable\uploads\	마지막으로 업로드한 웹셸
				+	abc (폴더)	…\uploads\abc (추정)	mkdir 성공 증거
			이고 FTK imager를 통해 각 파일 위치에 가서 실제로 있는지랑 생성 시간을 로그랑 비교해보니 tmp*.php는 사라져서 그런지 확인 안되고(추후 의심스러우면 $MFT파일로 확인하기) C99.php는 동일 폴더 내부에 있는 것들보다 훨씬 이른 2012/06/09로 수상함. 마지막으로 phpshell2.php는 creation 시간이 맞음
			
		

			

























  ### Q1. What is the SHA1 hash of Triage-Memory.mem (memory dump)?
      1. 저장한 파일을 hashcalc 도구로 SHA1을 얻어내면 됨
	  	-> c95e8cc8c946f95a109ea8e47a6800de10a27abd

  ### Q2. What volatility profile is the most appropriate for this machine? (ex: Win10x86_14393)
      1. 처음에 volatility3로 분석을 시도함 -> 분석이 안된다는 오류가 떠서 volatility profile에 대해서 검색해봄
	  		• volatility에서 정한 dump한 파일에 대한 정보 설정 파일이 voaltility profile이라는 것을 알게됨 -> 특히 volatility2로 확인 가능
	  2. volatility2를 다운받아서 분석함
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" imageinfo
		-> Win7SP1x64

  ### Q3. What was the process ID of notepad.exe?
      1. PID관련된 명령어들은 pslist, psscan, pstree등이 있어서 여러개로 교차검증 하면서 확인해봄
	  		• 0x000000013e8f9060 notepad.exe        3032   1432 0x000000007de76000 2019-03-22 05:32:22 UTC+0000  (psscan)
			• 0xfffffa80054f9060:notepad.exe        3032   1432      1     60 2019-03-22 05:32:22 UTC+0000(pstree)
			• 0xfffffa80054f9060 notepad.exe        3032   1432      1       60      1      0 2019-03-22 05:32:22 UTC+0000(pslist)
	  	-> 3032

  ### Q4. Name the child process of wscript.exe.
      1. 부모 및 자식 구조를 확인할려면 pstree 사용해야함
	  		• 0xfffffa8004905620:hfs.exe           3952(PID)    1432(PPID)      6    214 2019-03-22 05:34:51 UTC+0000
			• 0xfffffa8005a80060:wscript.exe       5116   		3952      		8    312 2019-03-22 05:35:32 UTC+0000
			• 0xfffffa8005a1d9e0:UWkpjFjDzM.exe    3496   		5116      		5    109 2019-03-22 05:35:33 UTC+0000
	  2. 기준이 되는 PID는 5116이고 이게 PPID인 프로세스를 찾으면 됨
	  	-> UWkpjFjDzM.exe 
		
  ### Q5. What was the IP address of the machine at the time the RAM dump was created?
      1. IP address에 관한 것이니 netscan을 이용해서 당시 관련된 IP address을 분석함
	  2. 확인 할 IP는 local address에 해당하는 값들을 확인하면 됨
	  		• 10.0.0.101, 127.0.0.1 두가지 IP 발견
	  3. UWkpjFjDzM.exe로 이름이 이상함, state 또한 established로 그 당시 살아있는 IP임, OUTLOOK이나 Chrome등 외부랑 연결하는 IP임을 확인함
	  		• 외부에서 dump시도한 것으로 확인
			• 또한 127.0.0.1 같은 127.0.0.0대역은 외부 연결이 아닌 호스트 내부 즉 자기자신과 소통시 사용하는 대역임을 검색해서 확인함
	  	-> 10.0.0.101

  ### Q6. Based on the answer regarding the infected PID, can you determine the IP of the attacker?
      1. 5번 문제의 정답을 확인 한 부분에서 외부 IP address까지 확인할 수 있음
	  		• 0x13e397190  TCPv4  10.0.0.101:49217(local address)   10.0.0.106:4444(foreign address)    ESTABLISHED    3496   UWkpjFjDzM.exe
	  	-> 10.0.0.106

  ### Q7. How many processes are associated with VCRUNTIME140.dll?
      1. dll(dynamic-link-library)에 관한 명령어는 dlllist가 있어서 이를 활용하면됨
	  2. 먼저  vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 dlllist | grep -i VCRUNTIME140.dll 명령어를 통해 찾아본 결과 프로세스가 1개만 나옴
	  		• 정답이 아님. 다른 write up에서도 명령어는 같은데 5개 나오는 것을 보고 claude에게 물어봄(내꺼는 단일 실행파일이라 volatility2 버전이 다른 듯 함...)
			• 그래서 대안으로 ldrmodules명령어를 배움 -> 32비트 프로그램은 64비트 윈도우에서 32비트와 64비트를 서로 통역하는 64비트 명부가 있는데 여기에 32비트 프로그램의 모든게 들어있지는 않고 통역부분만 들어가 있어서 dlllist가 이 통역 64비트부분만 보고 넘겨서 확인을 못한다는 점을 알게됨
	  3.  vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 ldrmodules | grep -i VCRUNTIME140.dll로 다시 실행함
	  	-> 5
				
  ### Q8. After dumping the infected process, what is its md5 hash?
      1. dump할려면 PID를 알아야하는데 6번 문제에서 이미 확인함
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 procdump --pid 3496 -D /mnt/d 로 dump함
			• 그런데 컴퓨터에서 악성파일로 해석하고 자동으로 계속 지워서 직접 MD5해석을 못함 -> wirte up참고함
	  	-> 690ea20bc3bdfb328e23005d9a80c290
 
  ### Q9. What is the LM hash of Bob's account?
      1. LM을 몰라서 검색함
	  		• (LAN Manager)윈도우에서 옛날에 사용하던 비밀번호 저장 방식인데 SAM에 저장함
			• vol2에서는 SYSTEM이랑 SAM의 virtual주소를 hivelist를 통해 구하고 hashdump에서 주소들을 이용해 dump할 수 있음
	  2. vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 hashdump -y 0xfffff8a000024010 -s 0xfffff8a000e66010 | grep -i Bob로 정답 구함
			• 3번째 칸이 LM hash임
		-> aad3b435b51404eeaad3b435b51404ee

  ### Q10. What memory protection constants does the VAD node at 0xfffffa800577ba10 have?
      1. 먼저 VAD란 virtual address descriptor로 프로세스마다 가상영역 주소범위, 매핑된 파일, 메모리 보호속성(읽고 쓰기 가능여부 등..)이 저장된 kernal 구조체임(hardware를 도와주는 느낌)
	  2. 근데 PID를 이용해야 특정 프로세스를 보는데 주소만 알고 있으니 이를 이용해 확인해보기
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 vadinfo | grep 0xfffffa800577ba10 -C 5(-C는 위아래 내용이고 5줄 씩 보기)
		-> PAGE_READONLY
	  
        
  ### Q11. What memory protection did the VAD starting at 0x00000000033c0000 and ending at 0x00000000033dffff have?
      1. 구간으로 구하는 방법은 몰라서 claude에게 물어봄
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 vadinfo | grep "START 0x00000000033c0000 END 0x00000000033dffff" -C 4
		-> PAGE_NOACCESS

  ### Q12. There was a VBS script that ran on the machine. What is the name of the script? (submit without file extension)
      1. 먼저 VBS를 몰라 검색해보니 mincrosoft에서 만든 (visual basic script)로 바로 실행되는 스크립트 언어이다.
	  		• 컴파일 없이 바로 실행되는 script임
	  2. 아무래도 파일이니 filesacn으로 검색해봄
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" --profile=Win7SP1x64 filescan | grep -iE "\.vbs" -> 결과가 안나옴
	  3. 애초에 메모리에 저장이 안되어 있던 것 같아서 파일을 실행했다는 점을 보아 cmdline으로 검색해봄
	  		• Command line : "C:\Windows\System32\wscript.exe" //B //NOLOGO %TEMP%\vhjReUDEuumrX.vbs
		-> vhjReUDEuumrX
		
  ### Q13. An application was run at 2019-03-07 23:06:58 UTC. What is the name of the program? (Include extension)
      1. psscan, pslist, pstree로는 문제에 나온 시간대에 실행된 프로그램이 안나옴
	  2. 이것 말고는 시간이 나오는 프로세스관련 명령어를 몰라서 claude에게 물어보니 shimcache를 알려줌
	  		• shimcache는 실행 기록에 집중해서 지운 파일도 기록을 해둔다는 차이점이 있음
			• 2019-03-07 23:06:58 UTC+0000   \??\C:\Program Files (x86)\Microsoft\Skype for Desktop\Skype.exe
	  	-> Skype.exe

  ### Q14. What was written in notepad.exe at the time when the memory dump was captured?
      1. pslist에서 찾은 notepad.exe의 pid를 기준으로 dump 후 내용을 확인해봄
	  	-> flag<REDBULL_IS_LIFE> (strings 사용시 -e l로 유니코드도 해석하게 하기)
	
  ### Q15. What is the short name of the file at file record 59045?
      1. 파일의 약칭을 보는 법은 모르기에 찾아보니 mtfparser명령어를 사용하면 된다고 함
	  		• 타임스탬프, 권한, 플래그, 약칭, 실제 파일 내용 등이 mtf 레코드들이고 이것들을 모아서 보여주는게 mftparser라고 함
			• python2 volatility/vol.py -f Triage-Memory.mem — profile=Win7SP1x64 mftparser|grep 59045 
		-> EMPLOY~1.XLS
      
  ### Q16. This box was exploited and is running meterpreter. What was the infected PID?
      1. EMPLOY~1.XLS의 PID를 말하는 것
	  		• meterpreter은 후속 침투 페이로드이며 대화 shell이라 자주 쓰이는 악성 코드인 것을 검색을 통해 확인함
	  	-> 3496

 
			

		
  ### 사건 요약(3줄)
		1. hfs.exe(파일 공유 프로그램)에서 wscript.exe(12번 문제)vbs를 실행했고 UWkpjFjDzM.exe가 생긴 듯
		2. 악성 코드로 인해서 피해자가 공격자 IP에 접근(10.0.0.106) 즉 reverse shell임
				• port가 4444명 공격자로 의심해볼 가치 있음
		3. meterpreter로 공격당함



### 소감
1. 127대역은 보통 외부와 연결하지 않는 대역임을 알게됨.
2. mftparser, vad(visual address descriptor), shimcache등 새로운 명령어와 분석 방법을 알게됨.
3. 아직도 모르는게 많아서 검색을 통해 풀어야 한다는게 아쉬움..


       

