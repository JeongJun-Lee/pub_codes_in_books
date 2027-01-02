# 《첫 번째 엔트리 AI & 데이터 실험실》 실습 데이터 (`entry-ai/`)

이 폴더에는 《인터넷 없이 내 손으로 깨치는 엔트리 AI & 데이터 실험실》 교재의 실습 데이터가 있습니다. 인터넷이 없는 교실에서도 데스크톱 엔트리(`[데이터 분석] → [테이블 불러오기] → [파일 올리기]`)에서 바로 열어 실습할 수 있는 CSV 파일 11종이 들어 있습니다. (6장의 텍스트 분류용 클래스별 파일 2종은 `[AI 모델 학습하기]` 학습 창의 각 클래스에서 `파일 올리기`로 엽니다.) 모든 소재는 국가와 문화에 관계없이 이해하고 현지어로 번역하기 쉬운 보편적인 주제로 구성했습니다.

## 내려받는 방법

- **파일 하나만 받기**: 아래 표에서 파일 이름을 누른 뒤, 열린 화면 오른쪽 위의 내려받기 단추(`Download raw file`)를 누릅니다.
- **한꺼번에 받기**: [저장소 첫 화면](https://github.com/JeongJun-Lee/pub_codes_in_books)에서 `Code → Download ZIP`을 눌러 받고, 압축을 푼 뒤 `entry-ai` 폴더만 꺼내 씁니다.
- **인터넷이 없는 교실**: 인터넷이 되는 곳에서 미리 한 번 받아 `entry-ai` 폴더를 USB 메모리에 담아 가세요. 실습할 때는 인터넷이 필요하지 않습니다.

## 파일 목록

| 파일명                                                                                                                                       |     사용 단원     | 용도 및 특징                                                                                                |
| :------------------------------------------------------------------------------------------------------------------------------------------- | :---------------: | :---------------------------------------------------------------------------------------------------------- |
| [`ch06_class1_caring.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch06_class1_caring.csv)                     |        6장        | `[분류: 텍스트]` 클래스 1 `배려하는말` 학습용 문장 12건 (제목 줄 없이 한 줄에 한 문장, 학습 창에 바로 올림) |
| [`ch06_class2_hurtful.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch06_class2_hurtful.csv)                   |        6장        | `[분류: 텍스트]` 클래스 2 `상처주는말` 학습용 문장 12건 (제목 줄 없이 한 줄에 한 문장, 학습 창에 바로 올림) |
| [`ch07_school_snacks.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch07_school_snacks.csv)                     |        7장        | 테이블 `행`과 `열(속성)` 읽기 실습용 간식·식품 영양표 (15행)                                                |
| [`ch08_class_records.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch08_class_records.csv)                     |        8장        | `합·최대·최소·평균·표준편차` 블록 및 산점도 시각화용 체력·습관 표 (20행)                                    |
| [`ch09_dirty_health_data.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch09_dirty_health_data.csv)             |        9장        | 입력 오타 이상치(`키 1480cm`, `운동 999분`) 정제 실습 표 (16행)                                             |
| [`ch09_heatwave_map.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch09_heatwave_map.csv)                       | 3부 종합 프로젝트 | 2024년 도시별 폭염일수와 엔트리 지도 좌표 표 (도시 17행 + 연습용으로 남겨 둔 `전국평균` 1행)                |
| [`ch10_crop_recommend.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch10_crop_recommend.csv)                   |       10장        | `[분류: 숫자]` `kNN` & `결정 트리` 실습용 텃밭 작물 추천 표 (24행, 토마토·감자·상추)                        |
| [`ch11_stage_clear.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch11_stage_clear.csv)                         |       11장        | `[분류: 숫자]` `로지스틱 회귀`·`SVM` 및 모델 비교용 스테이지 통과 표 (24행)                                 |
| [`ch12_icecream_weather.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch12_icecream_weather.csv)               |       12장        | `[예측: 숫자 (선형 회귀)]` 날씨·장날별 시원한 음료 판매량 예측 표 (20행)                                    |
| [`ch13_hero_clustering.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch13_hero_clustering.csv)                 |       13장        | `[군집: 숫자 (k-평균)]` 정답 열 없이 운동 능력치로 3가지 선수 유형 묶기 표 (24행)                           |
| [`ch14_smart_classroom_starter.csv`](https://github.com/JeongJun-Lee/pub_codes_in_books/blob/main/entry-ai/ch14_smart_classroom_starter.csv) |       14장        | 종합 프로젝트 '스마트 교실 도우미' 집중도 예측 기초 학습 표 (18행)                                          |

> **현지어 번역 및 엑셀 편집 시 인코딩 주의사항**
>
> - 모든 CSV 파일은 **UTF-8** 인코딩으로 저장되어 있어 엔트리에서 바로 열립니다.
> - Windows 엑셀(Excel)에서 열 때 글자가 깨져 보이면 엑셀에서 `[데이터] → [텍스트/CSV에서]` 메뉴로 원본 인코딩을 `65001: 유니코드(UTF-8)`로 선택하거나, 저장할 때 **`CSV UTF-8(쉼표로 분리)`** 형식으로 저장하세요.

## 공공데이터 출처

`ch09_heatwave_map.csv`의 `관측소번호`, `도시`, `폭염일수`는 기상청이 발표한 실제 기록입니다.

- **출처**: 기상청, [2024년 연 기후특성 보도자료(2025. 1. 9.)](https://www.kma.go.kr/kma/flexer/html/press/2025/01/09/ATC202501090914272_ecf71522-0d6b-4881-925a-8330dd5407bb.hwp.files/Sections1.html)의 `연 폭염일수 최다 순위` 표와 전국 평균값
- **같은 데이터를 직접 찾는 곳**: [기상자료개방포털 폭염일수](https://data.kma.go.kr/climate/heatWave/selectHeatWaveChart.do) (공공누리 제1유형: 출처표시)
- **폭염일수**: 하루 최고기온이 33℃ 이상인 날의 수입니다.
- **다듬은 내용**: 보도자료의 여러 관측 지점 중 지도에서 서로 겹치지 않는 17곳을 골랐습니다. `지도x`, `지도y`는 데스크톱 엔트리의 `지도 - 대한민국` 오브젝트를 `x: 0`, `y: 0`, 크기 `230`으로 놓았을 때의 위치이며, 이 책에서 계산해 넣은 값입니다. 다른 지도 그림(예: 온라인 엔트리의 `지도 - 대한민국(1)`)을 쓰면 점을 먼저 찍어 보고 지도의 위치와 크기를 조절해 맞춥니다.

## 라이선스

이 폴더의 실습 데이터는 교재와 같은 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)을 따릅니다. 기상청 자료를 옮긴 `ch09_heatwave_map.csv`를 다시 쓸 때는 위의 출처도 함께 적어 주세요.
