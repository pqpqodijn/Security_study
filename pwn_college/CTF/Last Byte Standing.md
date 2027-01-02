<img width="401" height="140" alt="스크린샷 2026-12-31 234610" src="https://github.com/user-attachments/assets/a645cb79-6f47-4c3e-a189-8dd0362c9908" /># [network] Last Byte Standing (medium)

* **Platform / Source**: pwn.college / UTCTF 2026
* **Category**: network
* **Target File / URL**: https://pwn.college/ctf-archive/utctf2026/#lastbytestanding
---


  ### Senario

A midnight network capture from a remote office was marked “routine” and archived without review. Hours later, incident response flagged it for one subtle anomaly that nobody could explain. Find what was missed and recover the flag.


### Answer
    1. 문제에서 뭔가 이상한 부분을 찾으라는 점을 생각하고 파일을 열어보니 last-byte-standing.pcap의 pcap 파일 발견

<img width="377" height="12" alt="image" src="https://github.com/user-attachments/assets/1913e48b-b145-40ba-8d02-3f9080eae673" />

	2. 먼저 pcap의 대략적인 정보들 얻기(capinfos 사용)

<img width="689" height="393" alt="image" src="https://github.com/user-attachments/assets/e74bafa7-9a14-4673-a262-07d5433bb7ad" />

		- 약 1동안의 내용들과 sha256값을 알게됨. 이 값은 추후 손상이 있을 시 기존과 다른지 확인해 보기 위한 용도

	3. 내용을 보던 도중 172.22.0.[]로 GET(http) 요청을 하고 js파일을 계속 받아서 strings명령어로 무슨 내용들인지 확인해봄

<img width="209" height="365" alt="image" src="https://github.com/user-attachments/assets/19891066-9ec2-4eaf-b499-6cb9b387e9a3" />

		- console.log("ok")로 계속 나오고(뜻은 터미널 혹은 콘솔창에 "ok"출력 명령어) 딱히 이상하거나 의미있는 근거를 발견 못함.

	4. 다시 처음부터 보니 같은 인식표인 0xbeef로 DNS 요청을 보내는데 원래 한개 인식표에 하나의 답변이 와야하는데 같은 인식표로 질문만 계속되는 이상한 부분을 발견함
		- 그래서 내부 파일을 보니 Extraneous Data가 있는 것을 발견함. 이는 0 또는 1로 이진수 같아 보임

<img width="1253" height="345" alt="image" src="https://github.com/user-attachments/assets/cefca584-39a4-49d5-bf7c-183cc68f9a18" />

	5. 이를 전부 추출해서 8개씩(1byte)로 묶어서 cyberchef에서 디코딩함

<img width="401" height="140" alt="스크린샷 2026-12-31 234610" src="https://github.com/user-attachments/assets/9fccb1d1-8dba-4c1f-b9b1-d08e479625e6" />




       


