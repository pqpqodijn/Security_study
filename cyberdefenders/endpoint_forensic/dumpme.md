# [endpoint] Dump me (medium)

* **Platform / Source**: cyberdefenders
* **Category**: endpoint(Memory)
* **Target File / URL**: https://cyberdefenders.org/blueteam-ctf-challenges/dumpme/

---


  ### Q1. What is the SHA1 hash of Triage-Memory.mem (memory dump)?
      1. 저장한 파일을 hashcalc 도구로 SHA1을 얻어내면 됨
	  	-> c95e8cc8c946f95a109ea8e47a6800de10a27abd

  ### Q2. What volatility profile is the most appropriate for this machine? (ex: Win10x86_14393)
      1. 처음에 volatility3로 분석을 시도함 -> 분석이 안된다는 오류가 떠서 volatility profile에 대해서 검색해봄
	  		• volatility에서 정한 dump한 파일에 대한 정보 설정 파일이 voaltility profile이라는 것을 알게됨 -> 특히 volatility2로 확인 가능
	  2. volatility2를 다운받아서 분석함
	  		• vol2 -f "/mnt/d/65-DumpMe/temp_extract_dir/Triage-Memory.mem" imageinfo
		-> Win7SP1x64

  ### Q3. What was the process ID of notepad.exe?
      1. PID관련된 명령어들은 pslist, psscan, pstree등이 있어서 여러개로 교차검증 하면서 확인해봄
	  		• 0x000000013e8f9060 notepad.exe        3032   1432 0x000000007de76000 2019-03-22 05:32:22 UTC+0000  (psscan)
			• 0xfffffa80054f9060:notepad.exe        3032   1432      1     60 2019-03-22 05:32:22 UTC+0000(pstree)
			• 0xfffffa80054f9060 notepad.exe        3032   1432      1       60      1      0 2019-03-22 05:32:22 UTC+0000(pslist)
	  	-> 3032

  ### Q4. Name the child process of wscript.exe.
      1. 부모 및 자식 구조를 확인할려면 pstree 사용해야함
	  		• 0xfffffa8004905620:hfs.exe           3952(PID)    1432(PPID)      6    214 2019-03-22 05:34:51 UTC+0000
			• 0xfffffa8005a80060:wscript.exe       5116   		3952      		8    312 2019-03-22 05:35:32 UTC+0000
			• 0xfffffa8005a1d9e0:UWkpjFjDzM.exe    3496   		5116      		5    109 2019-03-22 05:35:33 UTC+0000
	  2. 기준이 되는 PID는 5116이고 이게 PPID인 프로세스를 찾으면 됨
	  	-> UWkpjFjDzM.exe 
		
  ### Q5. What was the IP address of the machine at the time the RAM dump was created?
      1. IP address에 관한 것이니 netscan을 이용해서 당시 관련된 IP address을 분석함
	  2. 확인 할 IP는 local address에 해당하는 값들을 확인하면 됨
	  		• 10.0.0.101, 127.0.0.1 두가지 IP 발견
	  3. UWkpjFjDzM.exe로 이름이 이상함, state 또한 established로 그 당시 살아있는 IP임, OUTLOOK이나 Chrome등 외부랑 연결하는 IP임을 확인함
	  		• 외부에서 dump시도한 것으로 확인
			• 또한 127.0.0.1 같은 127.0.0.0대역은 외부 연결이 아닌 호스트 내부 즉 자기자신과 소통시 사용하는 대역임을 검색해서 확인함
	  	-> 10.0.0.101

  ### Q6. Based on the answer regarding the infected PID, can you determine the IP of the attacker?
      1. 

  ### Q7. How many processes are associated with VCRUNTIME140.dll?
      1. 

  ### Q8. After dumping the infected process, what is its md5 hash?
      1. 
 
  ### Q9. What is the LM hash of Bob's account?
      1. 

  ### Q10. What memory protection constants does the VAD node at 0xfffffa800577ba10 have?
      1. 
        
  ### Q11. What memory protection did the VAD starting at 0x00000000033c0000 and ending at 0x00000000033dffff have?
      1. 

  ### Q12. There was a VBS script that ran on the machine. What is the name of the script? (submit without file extension
      1. 

  ### Q13. An application was run at 2019-03-07 23:06:58 UTC. What is the name of the program? (Include extension)
      1. 

  ### Q14. What was written in notepad.exe at the time when the memory dump was captured?
      1. 
	
  ### Q15. What is the short name of the file at file record 59045?
      1. 
      
  ### Q16. This box was exploited and is running meterpreter. What was the infected PID?
      1. 

 
			

		
  ### 사건 요약(3줄)



  ### 공격 타임라인  



### 소감
1. 127대역은 보통 외부와 연결하지 않는 대역임을 알게됨
2. 


       

