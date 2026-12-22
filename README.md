# CGV TTT 도감 — GitHub 데이터 패치 저장소

이 폴더의 내용물을 **Public 저장소**에 그대로 올리면, 앱에서 새 TTT를 받아 볼 수 있습니다.

## 처음 올리기

1. <https://github.com/new> 에서 새 저장소를 만듭니다. 공개 범위는 **Public** 으로 고릅니다.
2. 이 폴더 안의 두 가지(`ttt-data.json`, `posters/`)를 저장소 첫 화면에 올립니다.
   - GitHub 웹: **Add file → Upload files** 로 `ttt-data.json` 과 `posters/README.txt` 를 끌어다 놓고 **Commit changes**.
3. 저장소 주소를 복사합니다. 예: `https://github.com/내아이디/cgv-ttt-data`
4. 앱 아래쪽 **데이터 패치** → 주소 붙여넣기 → **주소 저장** → **지금 확인/패치**.

주소는 `https://github.com/아이디/저장소` 모양이면 됩니다. 앱이 알아서
`https://raw.githubusercontent.com/아이디/저장소/main/` 로 바꿔서 `ttt-data.json` 을 확인합니다.

## 새 TTT가 나오면 (앱 재빌드 없이)

1. `ttt-data.json` 의 `items` 맨 끝에 한 줄을 추가합니다.
   ```json
   { "id": "n163", "cat": "regular", "badge": "TTT", "num": "163", "order": 163, "title": "새 영화 제목", "date": "2027.01.01" }
   ```
   - `id` 는 영문 소문자·숫자만 씁니다 (예: `n163`).
   - `cat` 은 `regular` · `special` · `icecon` · `encore` 중 하나입니다.
2. 같은 파일의 `posterIds` 에 `"n163"` 을 추가합니다. (포스터가 없으면 추가하지 않아도 됩니다.)
3. 포스터 이미지가 있으면 `posters/n163.jpg` 로 올립니다. (가로 220px 안팎 JPEG 권장)
4. `version` 을 하나 올리고(예: `2`), `updatedAt` 을 바꿔서 저장(Commit)합니다.
5. 앱에서 **데이터 패치 → 지금 확인/패치** 를 누르면 새 TTT가 들어옵니다.
   앱은 껐다 켜도 마지막으로 받은 목록을 기억하므로 인터넷이 없어도 보입니다.

## 참고

- 보유 체크(`ttt_owned_*`)는 앱 안에만 저장되며, 이 저장소로 올라가지 않습니다.
- `ttt-data.json` 이 잘못되면 앱은 지금 쓰던 목록을 그대로 유지합니다.
