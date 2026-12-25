# 기운모꼴 Kiunmo 1.001

![기운모꼴](images/og.png)

픽셀로 짠 한글 이탤릭입니다. 반듯한 픽셀 글자를 나중에 밀어 기울인 것이 아니라, 두 줄마다 한 칸씩 오른쪽으로 밀리는 격자를 먼저 놓고 그 위에 글자를 짰습니다. 그래서 빗금의 계단도 기운 모습 그대로 고르게 이어집니다.

한글 한 글자는 가로 열네 칸, 세로 열다섯 칸에 짰습니다. 왜, 때, 에처럼 기둥이 여럿 서는 글자는 칸을 넓혀 기둥 사이가 막히지 않게 했습니다.

소개와 써 보기: https://notjust.co.kr/kiunmo/

## 내려받기

[Kiunmo.zip](https://github.com/foldedpress/kiunmo/releases/latest/download/Kiunmo.zip): OTF, 웹용 WOFF2, 라이선스 전문

맥의 크롬 브라우저와 인디자인 2027에서 확인했습니다. 종이에 찍어 보거나 일러스트레이터, 포토샵, 윈도에서 써 보지는 못했습니다.

## 1.001에서 바뀐 내용

- 인디자인에서 로마자, 숫자, 문장부호, 띄어쓰기가 한곳에 겹쳐 찍히던 잘못을 고쳤습니다. 글꼴 파일 안쪽에 글자 폭이 0으로 적혀 있던 탓이라, 실제 폭으로 채웠습니다.
- 인디자인 글꼴 메뉴에 한글 이름이 뜨도록 했습니다.
- 세로쓰기에 맞춰 괄호, 줄표, 말줄임표, 따옴표, 쉼표, 마침표를 따로 준비했습니다.
- 글자 모양과 가로 폭, 커닝은 1.000과 같습니다.

전체 기록은 [FONTLOG](FONTLOG.txt)에 있습니다.

## 1.000이나 그 앞 판을 받으셨다면

인디자인을 끄고 앞 판의 파일을 새 파일로 바꿔 설치하면 겹침이 풀립니다. 이미 짜 둔 문서도 그대로 열리지만, 겹쳤던 글자가 벌어지는 만큼 줄이 길어지니 줄바꿈을 한번 살펴봐 주세요.

맥에서 글꼴 이름이 계속 영문으로 보이면 인디자인을 끄고, 파인더의 '폴더로 이동'에서 `~/Library/Caches/Adobe InDesign`을 연 뒤 그 안의 `AdobeFnt_OSFonts.lst`를 찾아 지워 주세요. 지워도 인디자인이 켜지면서 새로 만드는 파일입니다.

## 견본

![Italic](images/styles.png)

![이어 쓴 글](images/text.png)

## 규칙

- 두 줄에 한 칸씩 기울였습니다. 기운 각도는 26.57도입니다. 모든 글자가 같은 자리에서 계단을 꺾습니다.
- 기둥 사이에 빈칸을 남겼습니다. ㅐ와 ㅔ의 안쪽 기둥은 한 칸, 바깥 기둥은 두 칸으로 나눴습니다.
- ㅇ은 모서리를 더 깎았습니다. 기울면 뾰족해지는 두 모서리를 한 칸씩 더 깎아 ㅁ과 갈리게 했습니다.

## 글자

한글 11,172자를 모두 넣었습니다. 여기에 한글 낱자 93자, 로마자와 유럽 글자, 그리스 글자, 숫자, 문장부호와 기호를 더해 모두 12,322자입니다. 한자와 가나, 키릴 글자는 넣지 않았습니다.

## 쓰는 법

화면에서는 16의 배수 크기(16, 32, 48px). 인쇄는 12pt 이상. 한글과 로마자에 커닝을 넣었으니, 쓰는 프로그램에서 커닝을 '메트릭'으로 두세요.

## 라이선스

[SIL 오픈 폰트 라이선스 1.1](OFL.txt)을 따릅니다. 인쇄, 웹, 영상, 로고에 무료로 쓸 수 있고, 고치거나 다시 나눠도 됩니다. 글꼴 파일만 따로 팔 수는 없습니다. 고친 글꼴을 나눌 때는 같은 라이선스를 붙여야 합니다.

## AI 활용

이 글꼴은 AI(Claude)를 써서 만들었습니다. 글자를 그리는 스크립트와 글꼴 파일, 검사, 소개 페이지와 이 문서를 Claude와 함께 작업했습니다. 글꼴의 방향을 잡고 시안을 고르고 고칠 곳을 짚은 사람은 한하람입니다.

이미지 생성 AI는 쓰지 않았습니다. 글자의 윤곽은 모두 [build](build/BUILD.md)의 스크립트로 계산했습니다.

## 함께 만든 여덟 벌

- [세모꼴](https://github.com/foldedpress/semokkol): 곁줄기를 세모로 바꾼 글꼴
- [모깎기체](https://github.com/foldedpress/mokkakgi): 꺾이는 곳마다 45도 틈을 낸 글꼴
- [질주체](https://github.com/foldedpress/jilju): 획의 왼쪽 끝을 칼날로 깎은 기운 글꼴
- [굽은관체](https://github.com/foldedpress/gubeungwan): 둥글게 휜 관에 구슬을 꿴 글꼴
- **기운모꼴**: 두 줄에 한 칸씩 기운 픽셀 이탤릭
- [방울모꼴](https://github.com/foldedpress/bangulmo): 픽셀 칸마다 방울을 놓아 이은 글꼴
- [주사선체](https://github.com/foldedpress/jusaseon): 브라운관의 주사선으로 그은 글꼴
- [오락실체](https://github.com/foldedpress/oraksil): 아래로 갈수록 점이 작아지는 글꼴

## 만든 곳

접힌프레스, 한하람디자인스튜디오 (https://notjust.co.kr)

## English

A pixel italic for Hangul, drawn on a grid that already leans one cell every two rows instead of slanting an upright design.

- All 11,172 modern Hangul syllables, Latin with European accents, Greek, figures, punctuation and symbols: 12,322 characters
- Style: Italic
- 1.001 fixes Latin letters, figures, punctuation and spaces piling up on one spot in InDesign, and adds forms for vertical setting. Letterforms, widths and kerning are the same as 1.000. Checked in Chrome and InDesign 2027 on macOS, not in print, Illustrator, Photoshop or Windows.
- Free for commercial use under the SIL Open Font License 1.1

This font was made with AI. Claude was used for the drawing scripts, font production, checks, web page and this document. Han Haram set the direction, chose between versions and pointed out what to fix. No image-generation AI was used.
