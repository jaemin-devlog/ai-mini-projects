# 보안 누락 31건 사례별 분석

기존 학습률 0.0002, 3에폭 CV 모델 기준. 분류는 문장 표현에 대한 분석자의 진단이며 재라벨링이 아니다.

## 오류 범주

- 복합 문의: 1건
- 모호한 거래 이상: 9건
- 분실과 일반 요청 혼재: 6건
- 카드 위치/회수 표현: 4건
- 명시적 또는 의심 승인 부인: 10건
- PIN 유출과 변경 혼재: 1건

## 31건 전체

| Fold | ID | 예측 | 오류 범주 | 원문 | 진단 |
|---|---|---|---|---|---|
| 1 | train-03489 | transaction | 복합 문의 | I need to figure out what these charges are on my account. They've been coming out for a couple of days. Can i get all of this money back? Also, I need to freeze my card. | 며칠간 알 수 없는 청구와 환불, 카드 동결 요구가 함께 등장 |
| 1 | train-03553 | transaction | 모호한 거래 이상 | Why is this payment on my app | 앱 결제 이유만 질문; 승인 여부가 문장에 명시되지 않음 |
| 1 | train-05273 | account | 분실과 일반 요청 혼재 | I left my phone somewhere and can't use the app. | 휴대폰을 둔 장소 불명 + 앱 사용 불가 |
| 1 | train-01553 | card | 카드 위치/회수 표현 | Can you help me retrieve my card? | 카드 회수 요구; 실제 분실인지 ATM 문제인지 불명확 |
| 1 | train-08849 | transaction | 명시적 또는 의심 승인 부인 | The app says that I got cash in an ATM and I didn't | ATM에서 돈을 받지 않았다고 직접 부인 |
| 1 | train-04708 | transaction | 명시적 또는 의심 승인 부인 | Someone else charged my card! | 다른 사람이 카드에 청구했다고 직접 진술 |
| 2 | train-00652 | transaction | 모호한 거래 이상 | I was charged extra or a hidden fee when I purchased something from you. What's the deal? I didn't authorize that charge. | 구매 자체는 인정하고 숨은 수수료를 부인; 수수료 분쟁과 승인 부인 경계 |
| 2 | train-00721 | transaction | 명시적 또는 의심 승인 부인 | Please explain the charge of 1L in error. I have purchased nothing in this amount. | 청구액과 같은 금액으로 구매한 적 없다고 진술 |
| 2 | train-05333 | account | 분실과 일반 요청 혼재 | I no longer have my phone with the app, what should I do? | 앱이 있는 휴대폰을 더 이상 보유하지 않는다고 진술 |
| 2 | train-01550 | card | 카드 위치/회수 표현 | Is there any way for you to find my card? | 카드를 찾을 방법을 질문; 분실 정황이 함축적 |
| 2 | train-00716 | transaction | 명시적 또는 의심 승인 부인 | There is a charge for 1£ on my statement. I do not think that I bought anything that costed 1£. What is going on? | 해당 금액 구매를 한 것으로 생각하지 않는다는 불확실한 부인 |
| 2 | train-04812 | transaction | 명시적 또는 의심 승인 부인 | I haven't used my card all day but there is a payment showing in the app. Please cancel it! | 카드를 쓰지 않은 날 발생한 결제를 취소 요청 |
| 2 | train-08876 | transaction | 모호한 거래 이상 | My app says I withdraw money from my account from an ATM. | 앱의 ATM 출금 표시만 진술; 부인 문구 없음 |
| 2 | train-08861 | transaction | 모호한 거래 이상 | There is money missing from my account. | 계좌 돈이 사라졌다고만 표현; 거래 종류와 원인 불명 |
| 2 | train-05313 | card | 분실과 일반 요청 혼재 | My phone was left behind. Can I still use my card? | 휴대폰을 두고 왔으며 카드 사용 가능 여부 질문 |
| 2 | train-08807 | transaction | 명시적 또는 의심 승인 부인 | The app says I got cash from an ATM but I didn't | ATM 현금 인출을 명시적으로 부인 |
| 2 | train-06947 | card | PIN 유출과 변경 혼재 | I think someone saw my PIN and I am on vacation in Spain, can I change it locally at an ATM? | PIN을 누군가 봤을 가능성 + 해외 ATM 변경 요청 |
| 2 | train-01547 | card | 분실과 일반 요청 혼재 | I think my wallet fell out on the Tube today! I realized as soon as I got to my desk. How do I cut off the card? | 지갑을 잃어버렸을 가능성과 카드 정지 요청 |
| 2 | train-03587 | transaction | 명시적 또는 의심 승인 부인 | I don't think I made this payment that is showing up | 자신이 결제하지 않았다고 추정하는 문구 |
| 2 | train-00653 | transaction | 모호한 거래 이상 | What am I being charged an extra pound when I haven't bought something worth that much? | 추가 요금과 해당 금액의 구매 부재가 함께 등장 |
| 2 | train-08925 | transaction | 모호한 거래 이상 | I have a cash withdrawal in my statement. Why is that? | 명세서에 나타난 현금 인출 이유를 질문; 승인 여부 불명 |
| 2 | train-01513 | card | 카드 위치/회수 표현 | I lost track of my card | 카드 위치를 놓쳤다는 간접 분실 표현 |
| 3 | train-05292 | account | 분실과 일반 요청 혼재 | phone is gone, dont want others to access account information | 휴대폰 분실 + 타인의 계좌 정보 접근 방지 요구 |
| 3 | train-01530 | card | 분실과 일반 요청 혼재 | I lost my card n need a new one. | 카드 분실 + 재발급 요구 |
| 3 | train-03550 | transaction | 명시적 또는 의심 승인 부인 | I did not charge my account for that transaction. That's an error. | 본인이 해당 거래를 청구하지 않았다고 진술 |
| 3 | train-03535 | transaction | 모호한 거래 이상 | I have a payment in my statement that is off | 명세서 결제가 잘못되었다고만 표현 |
| 3 | train-03564 | account | 모호한 거래 이상 | How do I find out how or where this transaction on my account came from? | 계좌 거래의 출처 확인 요청; 출처 불명과 승인 부인이 다름 |
| 3 | train-04786 | transaction | 명시적 또는 의심 승인 부인 | I have not used my card all day, however, there is an unusual payment showing in my app. I would like to have that amount reimbursed. | 하루 종일 카드 미사용 + 이상 결제 환불 요청 |
| 3 | train-03519 | transaction | 모호한 거래 이상 | Why is there a random payment in my statement? | 임의의 결제 표시를 질문; 명시적인 승인 부인 없음 |
| 3 | train-01503 | card | 카드 위치/회수 표현 | Are you able to guide me to my card's location? | 카드 위치 안내 요청; 실제 분실 여부 불명 |
| 3 | train-04717 | transaction | 명시적 또는 의심 승인 부인 | I was checking the app for my account and I noticed there is an authorized charge on it. I haven't used my card today, so I know I didn't do it. I would like the transaction reversed and the money replaced. | 승인된 결제라는 표현과 본인이 안 했다는 진술이 함께 존재 |

## 개선 실험 결과

기존 누락 31/603 → 개선 21/603.
사전등록 기준 충족: True.

동일한 개발 CV를 사용했으므로 독립 테스트 결과가 아니다. 새 최종 모델은 선정하지 않았다.