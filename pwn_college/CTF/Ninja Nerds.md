# [steganography] Ninja Nerds (medium)

* **Platform / Source**: pwn.college / UMassCTF 2026
* **Category**: steganography
* **Target File / URL**: https://pwn.college/ctf-archive/umassctf2026/
---


  ### Senario

where are your little ninja-nerds?


### Answer
    1. pwn은 challenge 폴더에 문제를 넣기에 여기 가서 확인하고 새 폴더로 복사함.
	

<img width="614" height="327" alt="스크린샷 2026-12-31 150835" src="https://github.com/user-attachments/assets/151c1de5-91cd-4f1f-85d7-56736eb073ee" />

        - 압축 해제하니 challenge.png라는 파일 발견
        - 이미지 파일이라 pwn.college 하단의 code 탭으로 들어가 visualcode에서 파일을 열고 다운 받아서 실제 노트북에 저장함.

<img width="1271" height="626" alt="스크린샷 2026-12-31 151459" src="https://github.com/user-attachments/assets/3807a550-1bec-4fd5-9063-8294c8eae4c6" />

    2. 시나리오에서는 단순 little ninja-nerds를 찾으라는 것을 보니 특정 힌트는 없고 png문제 특성상 steganography인 것으로 추측함.
        - 총 4가지로 나눠서 의심함.
	  		1. metadata에 숨김.
			2. 파일 내부에 다른 파일을 숨김.
			3. 파일 내부에 글자가 있음.
			4. RGB에 숨기는 LSB를 이용함.

    3. 먼저 파일 자체에 대해서 png가 맞는지 확인하기 위해 file 명령어로 파일 자체를 분석함.

<img width="564" height="26" alt="image" src="https://github.com/user-attachments/assets/a7f5de79-f4d6-4f29-9caf-e6ec17ef1749" />

		- 딱히 이상한 점은 발견 못함.
	
    4. metadata에 숨겼는지 확인(exiftool 사용)

<img width="431" height="299" alt="image" src="https://github.com/user-attachments/assets/c5e72ecd-f64f-4121-b42e-09dca46a6d61" />


		- 특이하게 숨겨놓은 것 발견 못함.

	5. 파일 내부에 다른 파일을 숨긴 것인지 확인하기.(binwalk 명령어와  hxd 프로세스로 이중검증함)

<img width="638" height="93" alt="스크린샷 2026-12-31 153608" src="https://github.com/user-attachments/assets/ef2eba7a-a6dc-4c36-92b8-89ad0abea908" />

		- zlib는 zip과 다르게 png가 자체 데이터들을 저장하는 방식이라 특이사항 아님.
		- hxd에서도 대표 header signature들을 검색했지만 발견 못함(FF D8 FF E0 jpeg, 50 4B 03 04 zip, 50 4B 03 04 docx...)
		- 그 후 png에 footer siganture인 49 45 4E 44 AE 42 60 82를 검색하니 맨 밑에서 확인됨(내부에 파일 없음)

	6. 파일 내부 글자 확인.(strings 사용)

<img width="396" height="303" alt="image" src="https://github.com/user-attachments/assets/a330faa5-747a-41d3-931c-bc23d65b9ae0" />
	
		- 내용은 많지만 딱히 눈에 띄는 것은 없었음.

	7. LSB insertion 확인. (zsteg 사용)

<img width="661" height="169" alt="스크린샷 2026-12-31 154342" src="https://github.com/user-attachments/assets/8f49a46d-ecae-4eed-bbeb-9fcfffcd0be7" />

		- 이 또한 딱히 특이한 부분들이 안보였음.

	8. 지금 시도한 방법들 말고는 png하나에 다르게 숨길 수 있는 방법이 있나 고민하다가 사진 자체에도 숨긴 것도 없어서 따른 방법들을 검색해봄

		- 지금껏 시도한 여러 명령어들의 옵션들을 보다가 zsteg에서 -a(모든 조합 검색)이랑 --limit 0(전 범위 살피기)를 알게됨.

<img width="572" height="373" alt="스크린샷 2026-12-31 160951" src="https://github.com/user-attachments/assets/35e98fe7-695a-433d-8c03-dfc6926d157d" />

		
		- 정답 얻어내서 flagCheck 돌린 후 pwn.college 전용 flag 얻어냄

<img width="558" height="74" alt="스크린샷 2026-12-31 162117" src="https://github.com/user-attachments/assets/3d82a827-dd62-4b94-8cac-2651b37f252e" />



	 
### 소감
1. --limit 0을 사용 안하면 앞 쪽 256bytes만 본다는 것을 알게 되면서 지금껏 알던 명령어들의 옵션들을 처음에 안나오면 찾아보고 재시도 해봐야 할 것 같다고 생각함.
2. 간단한 문제였지만 처음에 했던 시도들이 다 성공하지 못하자 그 다음에는 도저히 어떤 의문을 가져야 할지 모르는 점이 막막했음.
	- forensic 특성상 넓은 지식들을 알고 있어야 하기에 이런부분들은 어쩔 수 없지만 매번 문제를 풀면서 느끼다 보니 내가 제대로 공부하고 있는게 맞나 생각이 들게됨.
	- 이전에 풀었던 문제들을 다시 보고서 형식으로 작성하면서 혼자 분석해보는 경험이 필요할 것 같아서 hacked문제를 혼자서 처음부터 분석해 볼 것임.



       


