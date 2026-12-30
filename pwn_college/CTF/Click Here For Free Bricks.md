# [network] hireme (medium)

* **Platform / Source**: pwn.college / UMassCTF 2026
* **Category**: network
* **Target File / URL**: https://pwn.college/ctf-archive/umassctf2026/
---


  ### Senario

	Hey! A man was caught with malware on his PC in Lego City. Luckily, we were able to get a packet capture of his device during the download. Help Lego City Police figure out the source of this malicious download.
  The flag for this challenge is the name of this virus on VirusTotal under the details tab with the format UMASS{[String]_[Sha256 Hash]}. For example if your hash is 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824, there will be a virus name under the details tab with a format similar to ForensicsChallenge_2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824, where "ForensicsChallenge" is an arbitrary string.
  Use flagCheck to input the flag you get from the challenge to get the actual flag



### Answer
    1. 먼저 pwn은 challenge 폴더에 문제를 넣기에 가상환경 내부에서 확인해봄.

<img width="365" height="58" alt="image" src="https://github.com/user-attachments/assets/82cdb86b-543a-457c-b06a-a1a2305a3d9e" />

<img width="779" height="96" alt="스크린샷 2026-12-29 131633" src="https://github.com/user-attachments/assets/6ca5bd8d-643e-471a-b2e3-0f902d46475e" />

    - flag를 찾아서 flagCheck를 실행 후 여기다 넣으면 pwn에 맞는 flag를 얻는 방식이고 Click Here For Free Bricks.zip파일을 압축 해제함.
    - thedamage.pcapng라는 파일 발견

    2. 문제에서 악성파일을 다운로드하는 순간에 대한 캡쳐본이라고 했기에 웹에서 다운로드해서 악성프로그램을 다운받고 그 프로그램이 지속성등 필요한 장치들을 설치했을 가능성이 높음.
    3. 분석해야 할 것을 역순으로 생각해보니 "다운로드-> 웹사이트 -> IP확인 필요"로 나옴.
    4. 그럼 IP에 대해서 의심하거나 다운로드랑 관련된 IP를 찾아봐야함.
      - wireshark에서 statics -> IPv4 -> all address로 count수가 제일 많은 2개(10.0.2.15, 162.159.61.4)를 발견함 이 둘을 먼저 조사해야 할 IP로 선정.
      - 162.159.61.4는 사설IP대역에 속하지 않아 외부 ip이고 10.0.2.15는 내부 IP로 추측함.

<img width="854" height="248" alt="image" src="https://github.com/user-attachments/assets/583a751b-76ca-4582-9576-a2ac0de7dfd8" />

      - TLS와 TCP가 있었는데 TCP는 따라가기로 봐도 내부가 해독이 불가능했고 TLS는 key를 문제에서 받은게 없어서 내부를 확인할 수 없었음.
	5. 단순히 횟수가 많은 IP를 의심하는 것은 잘못된 방식인 것 같아 다시 생각해봄.
		- 웹에서 다운로드할려면 네트워크에서는 그 웹에 들어가야하고(dns이용) 그리고 연결(TCP, UDP, TLS 등..) 후 요청과 응답(HTTP)으로 다운로드 받았을 것으로 추측함.
		- filter에 dns를 입력하여 찾아보니 해당 ip(162.159.61.4)가 mozilla.cloudflare-dns.com의 ip이고 해당 되는게 172.64.41.4도 있다는걸 알게됨(특히 내부 서버인 10.0.2.15가 물어본 것을 확인함).

<img width="1268" height="191" alt="image" src="https://github.com/user-attachments/assets/ebe9ffae-0362-4909-9967-8c5fa6655cf6" />

		- 이 사이트를 검색해보니 DOH(Dns over http)로 도메인 이름을 IP 주소로 바꾸는 DNS 질의를 일반 웹 트래픽(HTTPS) 안에 숨겨서 암호화(TLS)해 보내는 방식임을 확인.
		- wireshark에서는 dns필터로 검색해도 관련 내용이 바로 안나오고 tls로 검색해야 나오는 것 또한 알게됨.
		- 그래서 물어본 도메인과 IP는 모르지만 실제로 PC가 접속한 IP기록이 있으니 그것을 살펴보려고 statics -> conversations에서 내부IP로 보낸 파일의 크기가 큰 것(다운로드 했기에)을 기준으로 골라봄

<img width="1196" height="424" alt="image" src="https://github.com/user-attachments/assets/46702731-b8ad-4c10-9061-51f016b05222" />

		- 그 후 대화내용이 큰 74.125.0.170이 있어서 확인해보니 이를 가서 내용 처음에 사이트 이름이 보임.(그러나 이또한 찾는 다운로드 사이트는 아님)
		- claude에게 이러한 형식들만 나오게 필터링 가능하냐고 물어보니 "tls.handshake.extensions_server_name"라는 필터를 알려줌.

<img width="1149" height="433" alt="image" src="https://github.com/user-attachments/assets/d51411f3-deaf-4a14-b863-d6527107b283" />

		- 그러나 막상 의심할만한 사이트를 발견 못함. 다시 처음부터 생각해 봐야 할 것 같음

	6. 시나리오에서는 어디 사이트인지 안 물어보고 다운로드한 파일 자체에 대한 내용이 필요하기에  다운로드에 대해서 집중해보기로 함.
		- 다운로드를 하는 순간을 capture 한 것이니 다운로드는 했을 것이고 그럼 아까 추측한 대로 http의 응답이 200인 것이 있을 거임. 이를 기준으로 찾기로 함.(추후 찾아보니 file -> export object -> 원하는 프로토콜 선택하면 파일들이 wireshark에서 나온다는 것을 알게됨.....)

<img width="713" height="144" alt="image" src="https://github.com/user-attachments/assets/0a04be95-0155-42ef-b4a5-b615f4c7079c" />

    	- 정답과 거리가 먼 것들은 치우면 python관련된 파일이 한 개랑 아무것도 안 적힌 두개가 남음
		- 두개 다 http 따라가기로 내용을 보니 installer.py 와 luncher에 관한 것으로 확인됨..

<img width="1050" height="245" alt="image" src="https://github.com/user-attachments/assets/145e00af-79aa-44c1-a019-e6fcd10b51a6" />

<img width="1180" height="176" alt="image" src="https://github.com/user-attachments/assets/1fc793ac-834c-4723-972a-444e9b9cc8f5" />

		- file -> export object로 두개의 파일들을 추출함
		- installer.py는 내용이 무언가 다른 파일을 디코딩 하는 형식이였음.(이 가상서버에서는 네트워크 연결이 안되어 여기에 필요한 도구를 pip로 설치 못해 claude에게 같은 과정인 코드를 만들어 달라고함)
		- launcher를 리눅스에서 file로 분석하니 그냥 data라고 나오는 것을 보고 claude에게 물어보니 암호화가 되어 있어 이 형식으로 나온다고 답변받음....!!!!
	7.  installer.py를 이용해 lancher를 복호화 한 뒤 hash를 추출한 뒤 대회랑 관련된 이름을 virustotal에서 발견 후 flagCheck에 입력하면 결과가 나옴.
		- 해쉬는 sha256sum을 사용해 e7a09064fc40dd4e5dd2e14aa8dad89b328ef1b1fdb3288e4ef04b0bd497ccae 얻어냄.
		- 이름은 TheZoo_e7a09064fc40dd4e5dd2e14aa8dad89b328ef1b1fdb3288e4ef04b0bd497ccae로 정답 형식과 비슷해서 발견함.

<img width="1366" height="639" alt="image" src="https://github.com/user-attachments/assets/b970c396-1c29-46b6-9f6b-4c74322d1a06" />

	 
### 소감
1. 처음에 이런 문제들을 cyberdefenders에서 풀 때는 ip부터 다 찾아야 하기에 익숙하게 접근했지만 다른 방법이 있었고 이를 처음부터 생각 못해낸 것이 아쉬웠음..
2. wireshark에서 파일 추출하는 법을 배웠지만 모든 내용의 파일들이 목록에 뜨지는 않는 단점을 배움



       


