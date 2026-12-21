# 사진관

사진·영상을 옛날 사진, 픽셀, 인쇄물, 그림, 디지털 효과로 바꿔 주는 웹앱입니다.
AI로 다시 그리지 않고, 브라우저 안에서 코드로만 변환합니다. 파일은 서버로 보내지 않습니다.

## 영상 예시: 캠코더
위가 원본, 아래가 캠코더 효과입니다. 누르면 소리가 있는 영상이 열립니다.

| 브이로그 | 자동차 | 해변 |
|---|---|---|
| [![브이로그: 원본과 캠코더 비교](examples/camcorder-vlog.webp)](examples/camcorder-vlog.mp4) | [![자동차: 원본과 캠코더 비교](examples/camcorder-car.webp)](examples/camcorder-car.mp4) | [![해변: 원본과 캠코더 비교](examples/camcorder-beach.webp)](examples/camcorder-beach.mp4) |

## 사진 예시

<table>
<tr><td align="center" width="25%"><img src="examples/photo/original.jpg" alt="원본"><br>원본</td><td align="center" width="25%"><img src="examples/photo/film70.jpg" alt="70년대 필름"><br>70년대 필름</td><td align="center" width="25%"><img src="examples/photo/polaroid.jpg" alt="폴라로이드"><br>폴라로이드</td><td align="center" width="25%"><img src="examples/photo/cyanotype.jpg" alt="청사진"><br>청사진</td></tr>
<tr><td align="center" width="25%"><img src="examples/photo/px-retro.jpg" alt="레트로 게임"><br>레트로 게임</td><td align="center" width="25%"><img src="examples/photo/bricks.jpg" alt="블록 모자이크"><br>블록 모자이크</td><td align="center" width="25%"><img src="examples/photo/comic.jpg" alt="만화책 망점"><br>만화책 망점</td><td align="center" width="25%"><img src="examples/photo/silkscreen.jpg" alt="실크스크린"><br>실크스크린</td></tr>
<tr><td align="center" width="25%"><img src="examples/photo/pencil.jpg" alt="연필 스케치"><br>연필 스케치</td><td align="center" width="25%"><img src="examples/photo/watercolor.jpg" alt="수채화"><br>수채화</td><td align="center" width="25%"><img src="examples/photo/camcorder.jpg" alt="캠코더"><br>캠코더</td><td align="center" width="25%"><img src="examples/photo/thermal.jpg" alt="열화상"><br>열화상</td></tr>
</table>

## 쓰는 법
`index.html`을 브라우저(크롬 추천)로 열기 → 사진이나 영상 넣기 → 효과 고르기 → 저장

## 효과 (35개)
1. 옛날 사진: 세피아, 70년대 필름, 바랜 컬러, 흑백 필름, 일회용 카메라, 폴라로이드, 날짜 도장, 청사진, 은판 사진
2. 도트·게임: 픽셀 5종, 글자 그림, 블록 모자이크, 십자수, 비즈 공예
3. 인쇄물: 만화책 망점, 신문 인쇄, 실크스크린, 리소 인쇄, 복사기
4. 그림: 연필 스케치, 색연필, 만화풍, 유화, 수채화, 포스터
5. 디지털: 캠코더, 옛날 TV, VHS 비디오, 글리치, 열화상, 야간투시경

영상은 가벼운 효과만 쓸 수 있고, 재생하면서 녹화해 저장합니다. 긴 변은 720픽셀이며, 캠코더 효과만 960×720입니다.

## 출처
- 예시 원본(Pexels): [브이로그 – Mizuno K](https://www.pexels.com/video/a-woman-doing-vlogging-13929590/), [자동차 – Taryn Elliott](https://www.pexels.com/video/luxury-sports-cars-passing-on-the-street-5309381/), [해변 – Aleksandr Morozov](https://www.pexels.com/video/vertical-video-of-stony-beach-11611363/), [골목 사진 – Eva Bronzini](https://www.pexels.com/photo/old-wooden-houses-with-an-empty-street-5778478/)
- 캠코더 글꼴: 나눔고딕 ExtraBold, SIL Open Font License 1.1 ([전문](fonts/OFL.txt))
- 캠코더 효과의 초기 시제품 영상: [브이로그 v2](examples/7%ED%8E%B8_%EC%BA%A0%EC%BD%94%EB%8D%94_%EC%8B%9C%EC%A0%9C%ED%92%88v2_%EB%B8%8C%EC%9D%B4%EB%A1%9C%EA%B7%B8_%EC%A0%84%ED%9B%84%EB%B9%84%EA%B5%90.mp4), [자동차 v2](examples/7%ED%8E%B8_%EC%BA%A0%EC%BD%94%EB%8D%94_%EC%8B%9C%EC%A0%9C%ED%92%88v2_%EC%9E%90%EB%8F%99%EC%B0%A8_%EC%A0%84%ED%9B%84%EB%B9%84%EA%B5%90.mp4), [해변 v1](examples/7%ED%8E%B8_%EC%BA%A0%EC%BD%94%EB%8D%94_%EC%8B%9C%EC%A0%9C%ED%92%88v1_%ED%95%B4%EB%B3%80_%EC%A0%84%ED%9B%84%EB%B9%84%EA%B5%90.mp4)
