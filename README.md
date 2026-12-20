# 부동산개발 및 투자분석 엑셀 과제

**과목** 부동산개발 및 투자분석 (2026-2) · **형태** 개인 주차별 엑셀 과제 6개

부동산 사업의 타당성을 숫자로 판단하는 방법을 주차별로 엑셀 모델로 직접 만들었어요. 입력값(주황색 셀)을 바꾸면 결과가 다시 계산되도록 수식으로 짰어요.

| 주차 | 파일 | 내용 |
|---|---|---|
| 1주차 | [week01-npv-irr-pi.xlsx](week01-npv-irr-pi.xlsx) | 7년 현금흐름으로 NPV·IRR·PI 계산 (할인율 10%: NPV 약 200, IRR 약 17.9%, PI 약 1.21) |
| 2주차 | [week02-sensitivity-base-date.xlsx](week02-sensitivity-base-date.xlsx) | 1차년도 현금유입 변화에 따른 민감도 분석, 기준시점을 옮겼을 때의 현재가치 변화 |
| 8주차 | [week08-commercial-valuation-jk4455.xlsx](week08-commercial-valuation-jk4455.xlsx) | 상업용 부동산 가치평가 기초(DCF, Cap Rate)와 JK4455 빌딩 사례 모델 |
| 9주차 | [week09-commercial-valuation-jk4455-rev.xlsx](week09-commercial-valuation-jk4455-rev.xlsx) | JK4455 사례 보완: Cap Rate 가치와 DCF 가치 비교, LTV·DSCR 기준 대출 가능액, 민감도 분석 |
| 10주차 | [week10-land-development-cost-guri.xlsx](week10-land-development-cost-guri.xlsx) | 구리 건원지구(144만㎡) 토지이용계획부터 용지비·조성비·기반시설비를 쌓아 ㎡당 조성원가 산정, 연도별 현금유출과 분양수입 |
| 11주차 | [week11-huff-model-songpa.xlsx](week11-huff-model-songpa.xlsx) | Huff 모형으로 송파구 27개 행정동 주민이 잠실 백화점과 새 후보지(복정역세권) 중 어디로 갈 확률을 계산하고, 이용객과 연매출 추정 |

## 배운 것
- 같은 사업도 할인율, 기준시점, 첫해 현금흐름 가정에 따라 판단이 바뀐다는 걸 민감도 분석으로 확인했어요.
- 대출 가능액은 자산가치(LTV)와 임대수입으로 갚을 수 있는 능력(DSCR) 중 작은 쪽으로 정해져요.
- Huff 모형은 거리와 매장 면적만으로 상권을 나누는 단순한 모형이에요. 거리 저항 계수(λ=2)와 1인당 구매단가는 과제용 가정값이에요.

> 금액과 면적은 교재 사례와 과제용 가정값이에요. 실제 사업의 수치가 아니에요.

[다른 과제 보기](https://github.com/yubee925)
