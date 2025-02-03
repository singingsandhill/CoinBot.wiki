# CoinBot

* 2024-12-30. 21:42 : 
![image](https://github.com/user-attachments/assets/352d5072-4c29-4eeb-9e69-77b4287094b9)
    * 트레이딩 봇 v.1 개발 완료
    * 거래 시작
* 2025-01-05
   * 문제 인지 : _**조회 거래 내역과 DB 기록 시간 불일치 확인, 매도 거래에 수수료 비어있음**_
![image](https://github.com/user-attachments/assets/d0f0e584-88e1-4645-9db6-e7ed063b5f98)
![image](https://github.com/user-attachments/assets/9112ce87-7fee-4a55-9a0f-95007869679b)
* 2025-01-10
   * 문제 인지 : -5% 손절 주문 실행 안 됨 <br>
매수 주문 가격 : 147,698,000, 최저 가격 : 139,650,000 미만 -> 마지막 매수 가격 대비 -5.4% 이상 손실이었던 적 있음.
   * 추측 원인 : 
      1) 다른 주문 때문에 직전 주문 계산 안 됨(현재 판단은 BTC만). 
      2) 가격 계산 오류 (분모 확인 필요)
![image](https://github.com/user-attachments/assets/8d55cf69-f711-4b1a-a38c-eca3d7d1e0d8) ![image](https://github.com/user-attachments/assets/59458159-f163-4d9d-8ffd-900a93beb9eb)
* 2025-02-01
   * 화면 수정
   1) 매수, 매도 횟수, 손익 표시
   2) 그래프 수정 (보조지표 통합)
![image](https://github.com/user-attachments/assets/d0227faf-c169-47c1-9bdb-c61e470cc7e0)


 

# Runnning
* 2024-12-22. 23:00 : 
    * 러닝 기록 업데이트 오류 수정 -> Refactor하면서 date누락 수정
    * 20241222 정규런 사진 upload