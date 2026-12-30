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
    1. 먼저 pwn은 challenge 폴더에 문제를 넣기에 가상환경 내부에서 확인해봄

<img width="365" height="58" alt="image" src="https://github.com/user-attachments/assets/82cdb86b-543a-457c-b06a-a1a2305a3d9e" />

<img width="779" height="96" alt="스크린샷 2026-12-29 131633" src="https://github.com/user-attachments/assets/6ca5bd8d-643e-471a-b2e3-0f902d46475e" />

    - flag를 찾아서 flagCheck를 실행 후 여기다 넣으면 pwn에 맞는 flag를 얻는 방식이고 Click Here For Free Bricks.zip파일을 압축 해제함
    - thedamage.pcapng라는 파일 발견

    2. 문제에서 악성파일을 다운로드하는 순간에 대한 캡쳐본이라고 했기에 웹에서 다운로드해서 악성프로그램을 다운받고 그 프로그램이 지속성등 필요한 장치들을 설치했을 가능성이 높음
    3. 분석해야 할 것을 역순으로 생각해보니 "다운로드(http등..) -> 웹사이트(dns) -> IP확인 필요"로 나옴
    4. 그럼 IP에 대해서 의심하거나 다운로드랑 관련된 IP를 찾아봐야함
      - wireshark에서 statics -> IPv4 -> all address로 count수가 제일 많은 2개(10.0.2.15, 162.159.61.4)를 발견함 이 둘을 먼저 조사해야 할 IP로 선정
      - 162.159.61.4는 사설IP대역에 속하지 않아 외부 ip이고 10.0.2.15는 내부 IP로 추측함

<img width="854" height="248" alt="image" src="https://github.com/user-attachments/assets/583a751b-76ca-4582-9576-a2ac0de7dfd8" />

      - TLS와 TCP가 있었는데 TCP는 따라가기로 봐도 내부가 해독이 불가능했고 TLS는 key를 문제에서 받은게 없어서 내부를 확인할 수 없었음
    
	
	 
### 소감
1. 이전에는 skype를 pst파일로만 분석했는데 ost 파일로도 분석을 체험해 보고 다양한 파일이 있는 것을 알게됨
2. 프로그램 관련해서 레지스트리에 빠르게 살펴볼 3가지의 경로를 알게 되어서 앞으로도 유용하게 쓸 것 같음
3. chrome에서 내가 원하는 정보를 얻을 수 있는 주요 파일들을 알게 되었는데 firefox나 다른 웹 브라우저 폴더 내부에도 비슷한게 있을 것 같아서 공부해야 할 것 같음
• 

       


