# [steganography] Snowing! (silver4)

* **Platform / Source**: Dreamhack
* **Category**: whitespace steghide
* **Target File / URL**:https://dreamhack.io/wargame/challenges/241

---


  ### Q 드림이 : 우와! 밖에 눈이 많이와요!, 드림맘 : 그렇네~, 드림이 : 거의 모두 하얀공간뿐이네요.
	1. 먼저 파일 압축을 해제하니 Snow.jpeg와 flag.txt 파일을 확인함
    2. steghide가 주제이니 Snow.jpeg를 hxd를 통해서 구조 분석해봄
    3. jpeg에 맞게 헤더들이 잘 설정 되어 있고 의심되는 다른 헤더들을 검색해보니 내용에는 나오지 않음(3-1)
	4. Linux에서 binwalk로 교차검증을 해도 딱히 의심되는 부분은 발견 못함(4-1)
	5. RGB에 숨기는 LSB Steganography일 수도 있으니 zsteg로 확인해봐도 뭔가 특이한 건 없음(5-1)
	6. flag.txt에 들어가서 이것저것 만지다보니 드래그 했을 때 뭔가 내용이 있는 것 같았음, 그러나 메모장에서 글자 색이 바꾸는 기능은 없어서 인터넷에 찾아봄
	7. whitespace steghide라는 기술로 space나 tab으로 0과 1을 표현하는 등 신기한 방식이였고 해석하는 법은 stegsnow로 암호화한 방식을 찾아 그대로 디코딩하면 됨
	8. 처음에는 그냥 사용해 봤는데 이상하게 나옴(8-1), 그래서 압축 방식으로 디코딩 해보니 결과가 나옴(8-2)


### (3-1)
<img width="521" height="281" alt="image" src="https://github.com/user-attachments/assets/24eace1f-736f-4246-85cc-fe1e99c3a987" />

### (4-1)
<img width="679" height="89" alt="image" src="https://github.com/user-attachments/assets/e978d269-9db1-4505-a93b-2fd17394b9aa" />

### (5-1)
<img width="851" height="221" alt="image" src="https://github.com/user-attachments/assets/1f310f24-f233-42c8-8b7a-7fc457b3a8b2" />

### (8-1)
<img width="846" height="137" alt="image" src="https://github.com/user-attachments/assets/b78bfb1c-0f7d-4826-862a-935a0750b6d7" />

### (8-2)
<img width="847" height="42" alt="image" src="https://github.com/user-attachments/assets/6bfe7edf-cc7f-4f72-984e-df079c3ed038" />






### 소감
1. 처음에는 당연히 사진에 대한 것 인줄 알았는데 steganography의 새로운 방식에 대해서 알게 되어서 신기했음.
2. 다음부터는 당연하게 여기지 않고 좀 더 다양한 시각으로 시도해 봐야 할 것 같음.
3. 이러한 방식에서는 원본 파일에 시도하면 분석 과정에서 손상되어 질 수 있으니 복사본을 통해 봐야 한다는 것을 알게됨.      

