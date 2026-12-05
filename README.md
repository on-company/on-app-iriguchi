# おんアプリの入口（アイコン用）

iPhone のホーム画面に「おんアプリ」を、事業所のロゴ（龍）のアイコンで置くための小さなページです（R8.12.5）。
Google Apps Script のウェブアプリは、iPhone のアイコン（apple-touch-icon）を自分で決められないため、このページを入口にします。

- `index.html` … 入口。`#u=（その人のアプリのURL）` で開くと、すぐアプリへ進む。`#add=1&u=…` のときだけ、ホーム画面に置く手順を出す
- `apple-touch-icon.png`（180）・`icon-192.png`・`icon-512.png` … 事業所ロゴ（on-caremane-mark）を白地にのせたもの（R8.12.5 加藤さんがBを選んだ）
- 名前・専用キーは、このページにもこの棚にも書かない。行き先は URL の「#」のうしろだけ（サーバーに送られない）
- 行き先は `https://script.google.com/.../macros/s/…/exec` だけ受けつける
- だれでも見られる場所（GitHub Pages など）に置く必要がある。置いたら `gas/index_1.html` の `IRIGUCHI_URL` に、その場所（最後は `/`）を入れる
