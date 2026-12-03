
# [endpoint] Basic_Forensics_1 (easy, s3)(10분 소요)

* **Platform / Source**: dreamhack
* **Category**: steganography
* **Target File / URL**: https://dreamhack.io/wargame/challenges/518

---


  ### Q1. 이미지 파일안에 Hidden 메세지가 숨어있다.
     1. steganography이니 Hxd랑 binwalk 명령어 두 방식으로 구조를 분석하니 png파일 그 자체임 -> 딱히 숨겨진 것 없음
     2. 이런 경우에 대부분 픽셀 값에 넣는 LSB(least significant bit) 방식으로 숨김
        	• LSB란 말 그대로 최하위 비트를 수정해서 값을 숨기는 방식인데 이는 이미지에서 픽셀(rgb값)이 아주 티끌만큼 변해도 눈으로 확인하기 어렵기 때문에 rgb값들의 최하위 비트들을 연속적으로 연결해 사용함
	 3. 관련 명령어인 zsteg를 이용해 분석함 -> "zsteg -a /mnt/d/out/whitebear.png"
			• b1,rgb,lsb,xy       .. text: "DH{Wh!te_Be4r_In_Dream_4ack}W4!teBear"	발견
	 	-> DH{Wh!te_Be4r_In_Dream_4ack}

		
  ### 사건 요약
		1. LSB를 이용한 Steganography문제 인 것 같다.



### 소감
1. steganography 문제들 중에서 기본 문제인 것 같다.


       

