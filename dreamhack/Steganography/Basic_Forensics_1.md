
# [endpoint] Basic_Forensics_1 (easy, s3)(10분 소요)

* **Platform / Source**: dreamhack
* **Category**: steganography
* **Target File / URL**: https://dreamhack.io/wargame/challenges/518

---


  ### Q1. 이미지 파일안에 Hidden 메세지가 숨어있다.
     1. steganography이니 Hxd랑 binwalk 명령어 두 방식으로 구조를 분석하니 png파일 그 자체임 -> 딱히 숨겨진 것 없음
     2. 이런 경우에 대부분 픽셀 값에 넣는 LSB(least significant bit) 방식으로 숨김
        
			

		
  ### 사건 요약
		1. 파일 종료부분 이후는 컴퓨터가 신경 안쓰는 점을 이용한 steganography문제인 것 같다.



### 소감
1. steganography 문제들 중에서 기본 문제인 것 같다.


       

