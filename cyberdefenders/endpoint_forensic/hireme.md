# [endpoint] hireme (medium)

* **Platform / Source**: cyberdefenders
* **Category**: endpoint(Memory)
* **Target File / URL**: https://cyberdefenders.org/blueteam-ctf-challenges/hireme/

---


  ### Q1. What is the administrator's username?
	1. 일단 user에 관한 정보들이니 2번 partition의 windows\system32\config 에서 SAM, SOFTWARE, SYSTEM, SECURITY, DEFAULT 등 필요한 registry들을 LOG 파일들이랑 뽑아냄
	2. rla.exe를 이용해서 dirty한 상태 -> clean한 상태로 바꾸고 registry explorer로 SAM 파일을 분석함
	3. domains/account/users 에는 해당 컴퓨터의 window 로그인할 수 있는 계정들이 담겨 있음
	4. 그렇기에 여기서 administrator가 적힌 유저를 찾을 수 있음
	  
<img width="463" height="299" alt="image" src="https://github.com/user-attachments/assets/a351054e-9995-4a41-ac53-980e7dc93a43" />
		
	-> Karen
      
  ### Q2. What is the OS's build number?
      1. OS build number은 SYSTEM에 존재함
	  2. 먼저 SOFTWARE에 들어가서 mincrosoft\windowsnt\currentversion에 들어가면 currentbuildnumber의 값으로 알 수 있음
<img width="330" height="287" alt="image" src="https://github.com/user-attachments/assets/dea31920-197f-4c8f-9a8b-c5e6a318e050" />
	  		-> 16299
			

  ### Q3. What is the hostname of the computer?
      1. computer의 hostname에 관해서 물어보니 이 해당 컴퓨터의 이름을 물어보는 것이고 이는 SYSTEM에 들어있음
	  2. 일단 select에 들어가서 current 값이 뭔지 확인하고 해당 번호의 controlset000파일을 분석해야함(그게 실제 사용중인 파일임)
	  3. 그 후 controlset001\control\computername\computername에 들어가면 해당 이름을 알 수 있음
	  
<img width="175" height="64" alt="image" src="https://github.com/user-attachments/assets/6d17faab-e2e2-4b23-9ccb-24572bba04b8" />

<img width="242" height="103" alt="image" src="https://github.com/user-attachments/assets/2e3f65ed-40a2-4751-bb73-e8300b37e9c9" />
			-> TOTALLYNOTAHACK


  ### Q4. A messaging application was used to communicate with a fellow Alpaca enthusiest. What is the name of the software?
      1. 해당 질문은 컴퓨터에 설치된 application에 대해서 살펴봐야 하는데 이에 해당되는 경로를 잘 모르기에 찾아봄
	  	• mincrosoft\windows\currentversion\uninstall(64비트 프로그램)
		• WOW6432Node\mincrosoft\windows\currentverison\uninstall(32비트용 프로그램)
		• mincrosoft\windows\currentversion\app paths(실행파일 주소록)
	  2. 해당 경로로 전부 다 가보니 32비트용 프로그램과 실행파일 주소록에 Skype 존재하는 것 확인(정확히는 서로 다른 프로그램임)
<img width="1220" height="71" alt="image" src="https://github.com/user-attachments/assets/2bfaaf88-0b55-49c3-baac-521079b28093" />
<img width="1269" height="184" alt="image" src="https://github.com/user-attachments/assets/20e522d9-ff4c-45cd-b42a-75e3055588ea" />
			-> skype
	
  ### Q5. What is the zip code of the administrator's post?
      1. zip code(우편번호)는 skype 내용을 통해 알 수 있나 해서 먼저 skype의 분석할 주요 파일들을 검색해보니 pst 혹은 ost 파일들을 가지고 각 해당 viewer로 보면 된다는 것을 알게됨
	  2. 근데 문제는 내용들을 전부 봤는데 zip code에 관해서는 찾아볼 수 없었음
	  3. 그럼 어딘가 zip code를 적거나 사용한 기록을 찾아봐야 한다고 생각 했지만 karen이라는 주어진 유저 폴더에서 어떤 파일에 저장되는지는 잘 모르겠음
	  	• data라 MTF, registry, evtx에는 없고 DB 파일을 찾아야한다고 생각함
	  4. 파일 구조중에 karen\appdata\local\google\chrome이라는 큰 웹을 통해서 여기에 담긴 기록이면 확인할 수 있을 것이라 생각함
	  5. 해당 내부에서 어떤 것들을 봐야하는지 claude에게 물어봄
	  	• 검색, 방문, 다운로드 -> history
		• 입력 칸에 친 내용 -> web data
		• 사이트마다 계정 -> login data 로 많이 찾는 파일들에 대해서 알게됨
	  6. 특히 여기서 web data의 autofill에 주소 관련된 정보들이 있는 것을 확인하고 추출 후 db로 확장자를 바꿔서 DB browser 도구를 통해 분석함(1번 문제를 통해 관리자는 karen이라는 것을 알고 있음)
<img width="557" height="178" alt="image" src="https://github.com/user-attachments/assets/97ab6748-1fcb-4fa1-aeda-9a6732e70b67" />
			-> 19709


  ### Q6. What are the initials of the person who contacted the admin user from TAAUSAI?
      1. 이니셜은 아까 skype로 내용들 볼 때 발견 했기에 skype의 ost파일을 ost viewer도구를 이용해 다시 확인함
<img width="919" height="430" alt="image" src="https://github.com/user-attachments/assets/ef76c84f-cefb-48d8-9a39-cc0d7f2b5bd8" />
	  		-> MS

  ### Q7. How much money was TAAUSAI willing to pay upfront?
      1. 내용을 읽어보다 보면 확인할 수 있음
<img width="1176" height="496" alt="image" src="https://github.com/user-attachments/assets/855e9ceb-f1d0-41ce-b0a3-4f3d92445c74" />
			-> 150000
				
  ### Q8. What country is the admin user meeting the hacker group in?
      1. 만나는 위치를 도분초로 표현한 것을 알 수 있음 -> 인터넷에 검색하면 위치 나옴
<img width="1180" height="570" alt="image" src="https://github.com/user-attachments/assets/a7bbb2bd-b22b-427b-9977-28b9e2594acb" />
			-> Egypt

  ### Q9. What is the machine's timezone? (Use the three-letter abbreviation)
      1. 기계의 timezone은 SYSTEM 레지스트리의 controlset001\control\timezoneinformation에서 확인 가능
<img width="1256" height="482" alt="image" src="https://github.com/user-attachments/assets/e843a69d-ad78-4259-9d69-e67fc8c6d558" />
			-> UTC

  ### Q10. When was AlpacaCare.docx last accessed?
      1. AlpacaCare.docx는 문서이니 FTK imager에서 쉽게 찾을 수 있을 것임
	  2. 다만 FTK imager는 이름을 가지고 파일이 저장된 위치로 이동 및 발견이 안됨
	  3. 해당 왼쪽 tree 맨 위 폴더를 우클릭후 Export directory listing.. 버튼을 통해 리스트들을 csv파일로 확인 가능함(생성 시간도 확인 가능)
	  	<img width="328" height="266" alt="image" src="https://github.com/user-attachments/assets/3c505e12-2362-414c-9b1f-56837a93fc37" />
			-> 2019-03-17 21:52
	        
  ### Q11. There was a second partition on the drive. What is the letter assigned to it?
      1. drive이니 SYSTEM registry에 있을 것으로 추측함
	  2. 예전에 KAPE사용하면서 mount한다는 용어가 기억나 관련 용어를 처음부터 찾아보니 mounteddrive라는 폴더 발견
<img width="788" height="319" alt="image" src="https://github.com/user-attachments/assets/089d346a-e97e-4de0-803c-b8021516ee9f" />
	  3. second partition이니 기존 C랑 D를 제외하고 새롭게 이름이 붙여진 것으로 입력해봄
	  		-> A
      
  ### Q12. What is the answer to the question Company's manager asked Karen?
      1. Skype 내용에 있음
<img width="1128" height="430" alt="image" src="https://github.com/user-attachments/assets/863aca58-3c0c-4e2a-b10c-166a8f39a8c4" />
			-> TheCardCriesNoMore
		
  ### Q13. What is the job position offered to Karen? (3 words, 2 spaces in between)
      1. Skype 내용에 있음	
<img width="910" height="196" alt="image" src="https://github.com/user-attachments/assets/b04e2c6e-d9e8-4547-a586-3d67c0e34fd9" />
			-> Cyber Security Analyst


  ### Q14. When was the admin user password last changed?
      1. 유저와 관련된 것이니 SAM registry에 들어가서 domains\user에서 확인할 수 있음
<img width="642" height="354" alt="image" src="https://github.com/user-attachments/assets/8c3af9a7-2e6e-406d-82aa-f163fe5f30f0" />

  ### Q15. What version of Chrome is installed on the machine?
      1. 4번 문제에서 언급한 3가지의 경로를 통해 가보면 됨
	  2. 다만 app path는 실제 없는데 존재하는 경우도 있고 불확실해서 나머지 2개를 우선순위로 봐야할 것 같음
	  3. 32비트용 프로그램 경로에서 찾음
<img width="474" height="326" alt="image" src="https://github.com/user-attachments/assets/9c184003-b45e-4b97-8b83-3ce563a785dd" />
	  		-> 72.0.3626.121
      
  ### Q16. What is the URL used to download Skype?
      1. 다운로드 기록이니 5번 문제에서 공부한 history 파일을 통해 볼 수 있을 거라고 생각함
<img width="725" height="205" alt="image" src="https://github.com/user-attachments/assets/81b42c6e-6a4c-4f6e-a401-757f0c69da8b" />
	  		-> https://download.skype.com/s4l/download/win/Skype-8.41.0.54.exe

  ### Q17. What is the domain name of the website Karen browsed on Alpaca care that the file AlpacaCare.docx is based on?
      1. AlpacaCare.docx랑 관련된 것이니 이를 FTK imager에서 추출 후 파일을 열어서 분석함
	  2. 파일 상단에 
	  		Home
			About Us
			Contact Us
			About Alpacas
			FAQ
			On-line Store 라는 문구에 URL이 하이퍼링크로 걸린 것 발견
<img width="512" height="161" alt="image" src="https://github.com/user-attachments/assets/ad795128-3998-4230-8ac3-2c27dec6b7a7" />
	  		-> palominoalpacafarm.com



### 소감
1. 이전에는 skype를 pst파일로만 분석했는데 ost 파일로도 분석을 체험해 보고 다양한 파일이 있는 것을 알게됨
2. 프로그램 관련해서 레지스트리에 빠르게 살펴볼 3가지의 경로를 알게 되어서 앞으로도 유용하게 쓸 것 같음
3. chrome에서 내가 원하는 정보를 얻을 수 있는 주요 파일들을 알게 되었는데 firefox나 다른 웹 브라우저 폴더 내부에도 비슷한게 있을 것 같아서 공부해야 할 것 같음
• 

       

