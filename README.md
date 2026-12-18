# 잿빛 심연 · 대검 모션 라이브러리

게임 동작 43개와 참고 영상에서 추정한 동작 25개를 프레임 단위로 비교합니다.

[모션 목록](https://bear2u.github.io/monster-hunter-clone-motion-capture/) · [타격 전후 비교](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie) · [스킬별 비교](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G05) · [게임 실행](https://bear2u.github.io/monster-hunter-clone-motion-capture/Cinder_v2_9_10_Hunt.html) · [사용 방법](https://bear2u.github.io/monster-hunter-clone-motion-capture/README.html)

## V2.9.10 대검 타격 전후 비교

[수정한 13개 구간](https://bear2u.github.io/monster-hunter-clone-motion-capture/#updated)에서 **수정 전후**를 누르면 같은 입력에서 기록한 두 동작이 나란히 나타납니다. **원본 비교**는 게임 화면과 분리한 모션을 보여 줍니다. **타격만 반복**으로 명중 전후를 재생하거나 화살표 키로 한 프레임씩 움직일 수 있습니다.

| 동작 | 주목할 부분 | 전투 비교 |
|---|---|---|
| [G05 단발 모아찍기](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G05) | 4를 끝까지 모아 놓으면 F114에 맞고 F123에 박힙니다. 명중부터 지면까지 23프레임에서 9프레임으로 줄었습니다. | [00:09](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie/3) |
| [G09 기본 가로베기](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G09) | 2를 눌러 벨 때 닿은 뒤에도 검이 같은 방향으로 빠져나갑니다. | [00:27](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie/8) |
| [G07 회전 가로베기](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G07) | 단발 뒤 2를 누르면 쓰러진 보스의 턱이 밀리고 갈기가 뒤따릅니다. | [00:33](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie/10) |
| [G15 참 모아베기](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G15) | 첫 타에서 검이 되돌아가던 부분을 고쳤습니다. 끝 타는 명중 10프레임 뒤 지면에 닿습니다. | [00:40](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie/12) |
| [G08 3연타 후 회전베기](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#G08) | 같은 시점에서 두 버전의 칼날을 비교할 수 있습니다. | [00:51](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#movie/15) |

[실시간 플레이](https://bear2u.github.io/monster-hunter-clone-motion-capture/impact.html#play) · [프레임 측정표](https://bear2u.github.io/monster-hunter-clone-motion-capture/Motion_Review_43.csv) · [비교 영상 원본](https://github.com/bear2u/monster-hunter-clone-motion-capture/releases/download/motion-v3.2/Cinder_Impact_Review.mp4) · [플레이 영상 원본](https://github.com/bear2u/monster-hunter-clone-motion-capture/releases/download/motion-v3.2/Cinder_Play_60fps.mp4)

## V2.9.9 구르기와 도약 내려베기

[이전 비교 영상](https://bear2u.github.io/monster-hunter-clone-motion-capture/comparison.html) · [이전 게임](https://bear2u.github.io/monster-hunter-clone-motion-capture/Cinder_v2_9_9_Hunt.html)

| 동작 | 게임 기록 | 참고 영상 |
|---|---|---|
| 구르기 | [G31](https://bear2u.github.io/monster-hunter-clone-motion-capture/Motions/G31/G31.html?frame=29) | [V18](https://bear2u.github.io/monster-hunter-clone-motion-capture/Motions/V18/V18.html) |
| 도약 내려베기 | [G28](https://bear2u.github.io/monster-hunter-clone-motion-capture/Motions/G28/G28.html?frame=64) | [V14](https://bear2u.github.io/monster-hunter-clone-motion-capture/Motions/V14/V14.html) |

![구르기 수정 전후](G31_Before_After.jpg)

## 목록에서 한 동작 고르기

썸네일을 누르면 분리한 동작이 반복됩니다. 원본 구간은 게임 화면이나 참고 영상 버튼을 누르세요. 나란히 비교에서는 원본과 모션을 함께 실시간으로 한 번, 반속으로 한 번 재생합니다. 게임 구간에는 소리가 있습니다. 참고 영상 구간과 분리 영상, 기존 원본 대조 영상에는 소리가 없습니다. V2.9.10의 전투 비교 영상에는 게임 소리가 있습니다.

## 3D 보기

드래그로 회전하고 휠로 확대합니다. Shift를 누르고 드래그하면 화면을 옮길 수 있습니다. 스페이스로 재생과 정지를 바꾸고 ← 또는 →로 한 프레임씩 이동합니다. 대검만을 선택하거나 두 각도를 켜면 몸에 가려진 검의 방향을 볼 수 있습니다. R을 누르면 시점이 초기화됩니다.

## 관절과 검의 위치 읽기

G는 실제 게임에서 기록한 60 fps의 관절과 검 좌표입니다. V는 참고 영상의 초당 30000/1001프레임을 기준으로 추정한 자세입니다. 영상에서 가려진 검과 깊이는 오차가 있습니다. RGB MoCap은 인체 추정 결과로, 검의 위치는 별도로 계산합니다. 게임의 주황 표시는 명중과 방어 같은 사건, 민트색 구간은 검이 지면에 고정된 시점입니다.

## 게임에서 직접 해 보기

키보드로 플레이할 때는 다음 순서를 이용하세요. 게임을 열고 G를 누르면 근접전이 시작됩니다. Space로 구르고, 탑승한 상태에서는 1로 도약 내려베기를 사용합니다. 지상에서는 1을 끝까지 모았다 놓으면 3연속 모아찍기, 4를 모았다 놓으면 단발입니다. 회수가 끝난 뒤 2로 회전 가로베기를 이어갑니다.

## V2.9.9에서 바뀐 점

구르기에서는 검을 몸 옆으로 펼칩니다. 도약 내려베기에서는 검날 아래쪽까지 지형에 맞게 기울기를 조절합니다. 같은 입력을 녹화한 G31은 61프레임 중 21프레임, G28은 82프레임 중 13프레임에서 검이 지면 아래로 내려갔습니다. 수정 후 두 구간 모두 0프레임입니다. 명중 시점과 피해량, 모아찍기 후의 지면 고정은 유지했습니다.

## 자료 받기

각 모션에서 분리 영상과 원본 구간, 나란히 비교한 장면, 주요 프레임을 열 수 있습니다. GLB에는 22개 관절과 대검 또는 대검만 들어 있습니다. BVH는 인체 추정, JSON은 3D 좌표, CSV는 프레임별 기록, NPZ는 인체 추정 데이터입니다. 목록의 다운로드에서 원본 비교 영상과 플레이 영상, 동작별 MP4 묶음, 3D 자료와 Blender 장면을 받을 수 있습니다. 전체 오프라인 ZIP은 이전 V2.9.9 보관본입니다. 오프라인 ZIP은 압축을 풀고 폴더 안의 index.html을 열면 됩니다.

## 참고 영상

V01–V25는 대검 무기 소개 영상에서 발췌한 25개 동작입니다. 같은 연계의 일부 구간은 서로 겹칩니다. 공개한 클립은 웹 재생에 맞춰 해상도와 용량을 조정했습니다. 각 모션의 원본 프레임 범위는 동작 목록 CSV에서 볼 수 있습니다.

[Monster Hunter Wilds · 무기 소개 영상 대검 (한글 자막) · © CAPCOM](https://www.youtube.com/watch?v=PujB28TOG-I)

[V2.9.9 전체 오프라인 ZIP · 1.86 GB](https://github.com/bear2u/monster-hunter-clone-motion-capture/releases/download/motion-v3.1/Cinder_Motion_4.zip) · [이전 릴리스와 체크섬](https://github.com/bear2u/monster-hunter-clone-motion-capture/releases/tag/motion-v3.1)

## 로컬에서 실행하기

저장소 루트에서 아래 명령어를 실행하고 [로컬 페이지](http://127.0.0.1:8000/)를 열어 주세요. 페이지에서 3D 보기와 원본의 프레임 대조 기능은 HTTP로 데이터를 읽습니다.

~~~sh
python3 -m http.server 8000 --bind 127.0.0.1
~~~

[제삼자 라이선스](THIRD_PARTY_LICENSES.txt)
