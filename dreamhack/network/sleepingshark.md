
# [endpoint] sleepingshark (medium , g2)

* **Platform / Source**: dreamhack
* **Category**: network
* **Target File / URL**: https://dreamhack.io/wargame/challenges/605?writeup_page=1

---


  ### Q1. flag찾기
    1. pcap파일이라 Statistics에서 conversation 부분으로 어떤 IP들이 대화한건지 확인함
        • 172.28.0.1, 172.28.0.2, 172.28.0.3, 239.255.255.250, 224.0.0.251 발견
        
    2. 패킷의 수가 제일 많은 172.28.0.2와 172.28.0.3 내역 말고는 SSDP(Simple Service Discovery Protocol), mdns(Multicast DNS)같은 정답과 거리가 먼 protocol이라 버림
           아래 내용은 인터넷으로 검색해 보며 알게됨
        • SSDP : 같은 네트워크(같은 공유기에 묶인 것 처럼..)에 연결된 기기나 서비스가 서로를 자동으로 찾고 알리는 프로토콜
        • MDNS : DNS 서버 없이 같은 LAN에서 호스트 이름을 ip로 바꿔줌
        
    3. 172.28.0.2와 172.28.0.3 둘의 내역을 보니 post 형식으로 SQL명령어들을 보내는 SQL Injection을 발견
        • q=SELECT%20IF%28ASCII%28SUBSTRING%28%28SELECT%20flag%20FROM%20s3cr3t%20LIMIT%201%29%2C1%2C1%29%29%3D71%2C%20SLEEP%283%29%2C%200%29
        • 해석해보면 SELECT IF(ASCII(SUBSTRING((SELECT flag FROM s3cr3t LIMIT 1),X,1))=N, SLEEP(3),  0) 형식임
          즉 s3cr3t 테이블에서 flag 값 1개를 가져옴(flag 값에서 n부분부터 1만큼 만 추출함). 이 값이 N이랑 일치하면 3초 쉬고 보내고 아니면 바로 응답 보내기
          
    4. 그래서 3초 쉬고 보내는 값은 어디에 있나 claude에 물어보니 http.time값이 있다는 것을 알고 http.time >=3 필터를 추가해서 모아서 확인해봄
    
    5. N 부분들을 모으면 무언가 문장이 나올 것 같음(10진법을 ascii로 변환해야함)
        • 71 95 111 66 109 110 49 95 95 53 119 104 55 123 73 51 51 105 76 52 106 115 73 125 99 55 100 84 95 69 110 81 80 78 95 112 48 99 52
        • 근데 정답 모양이 이상함..... -> x부분이 해당 글자의 순서로 추측하고 그 순서대로 다시 맞춰봄
      -> GoN{T1mE_B4s3d_5QL_Inj3c7i0n_wI7h_Pc4p}

  ### 사건 요약
		1. 172.28.0.2가 Time-based Blind SQL Injection기술로 172.28.0.3에다가 DB의 적힌 정보를 빼오는 시도를 한 것으로 추측(3초 이상시 필요한 단어임)
    2. 필요한 정보는 s3cr3t 테이블의 flag값으로 추측
    3. 200 ok를 통한 http 답변이 온 것으로 보아 공격이 정상적으로 들어감



### 소감
1. 처음에는 대화나 http의 답변 내용중에 답이 있을 거라 추측했지만 sql을 분석하면서 http.time값에 대해서 알게됨.
2. sql 분석할 때도 %[숫자]부분이 16진수 이니 이를 10진수로 바꾸고 마지막으로 ASCII로 바꿔야 하는 과정에서 SQL injection에서 주로 쓰이는 16진수를 알게됨.
3. sql을 분석하고 http.time을 이해하는 과정이 떠오르지 못해서 claude에 물어보며 푼 것이 아쉬움.


       

