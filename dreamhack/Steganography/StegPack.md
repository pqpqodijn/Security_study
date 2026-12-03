
# [endpoint] stegpack (easy, s3)(20분 소요)

* **Platform / Source**: dreamhack
* **Category**: steganography
* **Target File / URL**: https://dreamhack.io/wargame/challenges/1676

---


  ### Q1. 가짜 flag를 피해서 진짜 flag를 찾아라!@
     1. 일단 문제 유형이 steganography이니 HXD로 파일을 바이트 단위로 분석해봄
     2. 0x466E 위치에서 PNG의 footer signature(49 45 4E 44 AE 42 60 82)를 발견 -> 이 이후에도 뭔가 있는 것을 보아 여기에 숨겨진 것 같음
     3. 0x4680부터 50 4B 03 04라는 zip header signature을 발견 -> 이에 맞는 footer(50 4B 05 06)을 찾아보니 0x71E4에서 발견
     4. 교차 검증을 위해서 binwalk랑 unzip(zip파일 형식이라 분석가능)으로도 확인해봄
           • binwalk
             18048         0x4680          Zip archive data, at least v2.0 to extract, name: App Data/
             18087         0x46A7          Zip archive data, at least v2.0 to extract, name: Application Data/
             18134         0x46D6          Zip archive data, at least v2.0 to extract, name: Download/
             18173         0x46FD          Zip archive data, at least v2.0 to extract, name: E-mail/
             18210         0x4722          Zip archive data, at least v2.0 to extract, name: Music/
             18246         0x4746          Zip archive data, at least v2.0 to extract, name: Pictures/
             18285         0x476D          Zip archive data, at least v2.0 to extract, compressed size: 9918, uncompressed size: 11779, name: Pictures/flag.PNG
             28250         0x6E5A          Zip archive data, at least v2.0 to extract, name: Video/
             28286         0x6E7E          Zip archive data, at least v2.0 to extract, name: Video/GNS3/
             29156         0x71E4          End of Zip archive, footer length: 22
           • unzip
              0  2025-01-01 23:54   App Data/
              0  2025-01-01 22:57   Application Data/
              0  2025-01-01 23:22   Download/
              0  2025-01-01 22:57   E-mail/
              0  2025-01-01 22:57   Music/
              0  2025-01-01 23:00   Pictures/
              11779  2025-01-01 23:00   Pictures/flag.PNG
              0  2025-01-01 23:03   Video/
              0  2025-01-01 23:54   Video/GNS3/
      5. 여러개의 폴더들이 존재하는 걸 확인하고 그 안에 flag.PNG라는 똑같은 제목의 다른 파일이 존재하는 것을 확인
      6. "unzip /mnt/d/out/flag.png -d /mnt/d/out"으로 파일 압축해제하면서 flag.PNG 파일 확인
        -> DH{Picture_iN_fl@g?}

			

		
  ### 사건 요약
		1. 파일 종료부분 이후는 컴퓨터가 신경 안쓰는 점을 이용한 steganography문제인 것 같다.



### 소감
1. steganography 문제들 중에서 기본 문제인 것 같다.


       

