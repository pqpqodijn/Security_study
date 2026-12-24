# [endpoint] hireme (medium)

* **Platform / Source**: cyberdefenders
* **Category**: endpoint(Memory)
* **Target File / URL**: https://cyberdefenders.org/blueteam-ctf-challenges/hireme/

---


  ### Q1. What is the administrator's username?
      1. 일단 user에 관한 정보들이니 2번 partition의 windows\system32\config 에서 SAM, SOFTWARE, SYSTEM, SECURITY, DEFAULT 등 필요한 registry들을 LOG 파일들이랑 뽑아냄
	  2. rla.exe를 이용해서 dirty한 상태 -> clean한 상태로 바꾸고 registry explorer로 SAM 파일을 분석함
	  3. domains/account/users 에는 해당 컴퓨터의 window 로그인할 수 있는 계정들이 담겨 있음
	  	<img width="463" height="299" alt="image" src="https://github.com/user-attachments/assets/a351054e-9995-4a41-ac53-980e7dc93a43" />
	  4. 그렇기에 여기서 administrator가 적힌 유저를 찾을 수 있음
	  		-> Karen
      
  ### Q2. What is the OS's build number?
      1. OS build number은 SYSTEM에 존재함
	  2. 먼저 SOFTWARE에 들어가서 mincrosoft\windowsnt\currentversion에 들어가면 currentbuildnumber의 값으로 알 수 있음
	  	<img width="330" height="287" alt="image" src="https://github.com/user-attachments/assets/dea31920-197f-4c8f-9a8b-c5e6a318e050" />
	  		-> 16299
			

  ### Q3. What is the hostname of the computer?
      1. computer의 hostname에 관해서 물어보니 이 해당 컴퓨터의 이름을 물어보는 것이고 이는 SYSTEM에 들어있음
	  2. 일단 select에 들어가서 current 값이 뭔지 확인하고 해당 번호의 controlset000파일을 분석해야함(그게 실제 사용중인 파일임)
	  	<img width="175" height="64" alt="image" src="https://github.com/user-attachments/assets/6d17faab-e2e2-4b23-9ccb-24572bba04b8" />
	  3. 그 후 controlset001\control\computername\computername에 들어가면 해당 이름을 알 수 있음
	  	<img width="242" height="103" alt="image" src="https://github.com/user-attachments/assets/2e3f65ed-40a2-4751-bb73-e8300b37e9c9" />
			-> TOTALLYNOTAHACK


  ### Q4. A messaging application was used to communicate with a fellow Alpaca enthusiest. What is the name of the software?
      1. 해당 질문은 컴퓨터에 설치된 application에 대해서 살펴봐야 하는데 이에 해당되는 경로를 잘 모르기에 찾아봄
	  	• mincrosoft\windows\currentversion\uninstall(64비트 프로그램)
		• WOW6432Node\mincrosoft\windows\currentverison\uninstall(32비트용 프로그램)
		• mincrosoft\windows\currentversion\app paths(실행파일 주소록)
	  2. 

		
  ### Q5. What is the zip code of the administrator's post?
      1. 

  ### Q6. What are the initials of the person who contacted the admin user from TAAUSAI?
      1. 

  ### Q7. How much money was TAAUSAI willing to pay upfront?
      1. 
				
  ### Q8. What country is the admin user meeting the hacker group in?
      1. 
 
  ### Q9. What is the machine's timezone? (Use the three-letter abbreviation)
      1. 

  ### Q10. When was AlpacaCare.docx last accessed?
      1. 
	        
  ### Q11. There was a second partition on the drive. What is the letter assigned to it?
      1. 
      
  ### Q12. What is the answer to the question Company's manager asked Karen?
      1. 
		
  ### Q13. What is the job position offered to Karen? (3 words, 2 spaces in between)
      1. 

  ### Q14. When was the admin user password last changed?
      1. 
	
  ### Q15. What version of Chrome is installed on the machine?
      1. 
      
  ### Q16. What is the URL used to download Skype?
      1. 

  ### Q17. What is the domain name of the website Karen browsed on Alpaca care that the file AlpacaCare.docx is based on?
      1. 

 
			

		
  ### 사건 요약(3줄)
		1. hfs.exe(파일 공유 프로그램)에서 wscript.exe(12번 문제)vbs를 실행했고 UWkpjFjDzM.exe가 생긴 듯
		2. 악성 코드로 인해서 피해자가 공격자 IP에 접근(10.0.0.106) 즉 reverse shell임
				• port가 4444명 공격자로 의심해볼 가치 있음
		3. meterpreter로 공격당함



### 소감
1. 127대역은 보통 외부와 연결하지 않는 대역임을 알게됨.
2. mftparser, vad(visual address descriptor), shimcache등 새로운 명령어와 분석 방법을 알게됨.
3. 아직도 모르는게 많아서 검색을 통해 풀어야 한다는게 아쉬움..
• 

       

