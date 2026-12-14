# data/ — 화면 자료(JSON)

`index.html` 안에 있던 `const DATA` 를 2026-12-14 에 밖으로 뺀 파일입니다.
(Googlebot 이 URL 하나를 2MB까지만 읽어서, 3MB짜리 index.html 이 잘리던 문제 대응)
`index.html` 이 `fetch()` 로 이 파일들을 읽어 `DATA` 에 채운 뒤 첫 화면을 그립니다.

| 파일 | 내용 |
|---|---|
| `places-1.json` · `places-2.json` | 장소 목록(`DATA.places`) — 파일 순서대로 이어 붙입니다 |
| `kids-1.json` · `kids-2.json` | 아이 나들이 목록(`DATA.kids`) — 파일 순서대로 이어 붙입니다 |
| `rest.json` | `events`·`deals`·`meta` 등 나머지 (내주변할인은 `deals.brands`) |

- 자료를 고칠 때는 `index.html` 이 아니라 **이 파일들**을 고치세요.
- 파일 하나가 1MB 를 넘지 않게 나눠 두었습니다(2MB 를 넘으면 구글이 자릅니다).
- `guide/` 페이지를 다시 만들 때는 `python3 tools/gen_guide.py` — 이 JSON 을 읽습니다.
