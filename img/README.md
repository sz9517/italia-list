# Product photos

Optional 56 px thumbnails shown next to each item in the list, so you can match the thing on the shelf against what you meant to buy.

## How it works

Drop a photo into this folder named after the item's `id` — the path is derived automatically, **no JSON editing needed**:

```
img/sm-pocket-coffee.jpg
img/flo-smn-soap.jpg
```

- `.webp` and `.jpg` are auto-detected (webp is tried first). For `.png`, add an explicit `"img": "img/xxx.png"` to that item in `data.json`.
- Items with no matching file simply show no thumbnail — every photo is optional.
- Roughly 400×400 and under 200 KB is plenty; they render at ~62 px and are cached for offline use.
- Tap a thumbnail in the app to view it full-size.

### Fastest way to populate this folder

**Desktop Chrome / Edge — save straight into this folder (recommended).** Open **明細 → 🔗 連結本機 img/ 資料夾**, pick this `img/` folder once (grant write permission). From then on, tapping a box next to an item / sight and choosing a photo writes it here directly as `<id>.webp` (e.g. `flo-smn-soap.webp`, `sg-d5-0-1.webp`) — no zip, no unzip. Just `git add img/`, commit, and push. The in-app copy (IndexedDB) is kept too, so the photo also shows on the device you uploaded from.

**No folder linked — automatic download.** If no folder is linked (or writing to it fails), choosing a photo also downloads a copy already named `<id>.webp` (or `<id>.jpg` if the browser can't make webp) into the browser's Downloads folder. Move those files into this folder, commit, and push — no renaming needed. Chrome may ask once whether the site can download multiple files; allow it. If a file with the same name is already in Downloads, the browser adds ` (1)` to the new one, so remove old copies before replacing a photo.

**Any other browser (incl. mobile) — zip export.** Upload photos in the app, then open **明細 → ⬇ 匯出所有圖片**. You get `italia-img.zip` with every photo already named by `id`. Unzip the files straight into this folder, commit, and push — then the photos show on **every** device, not just the one you uploaded from.

Sight photos use the key `sg-<dayId>-<sightIndex>-<itemIndex>`.

> **Copyright:** product shots of branded goods are usually someone else's copyright. Photos you take yourself are the safe option — and more useful anyway, since a shelf photo shows the packaging as you'll actually meet it.

## Filenames

Every list item and the `.jpg` to drop in for it. 146 items total.

### D2 維洛納 — 貝加莫 · 維洛納

| 檔名 | 項目 |
|---|---|
| `img/ver-amarone.jpg` | Amarone della Valpolicella 紅酒 |
| `img/ber-polenta-osei.jpg` | 貝加莫 Polenta e Osei |
| `img/ver-pandoro.jpg` | 維洛納 Pandoro |
| `img/ber-sbrisolona.jpg` | Sbrisolona 碎屑蛋糕 |
| `img/ver-nadalin.jpg` | Nadalin 維洛納蛋糕 |
| `img/ver-baci-giulietta.jpg` | Baci di Giulietta 茱麗葉之吻 |
| `img/ber-stracciatella.jpg` | Stracciatella 巧克力碎片冰淇淋 |

### D3 威尼斯 — 威尼斯本島

| 檔名 | 項目 |
|---|---|
| `img/ven-florian-goods.jpg` | 花神咖啡館自家商品 |
| `img/ven-murano.jpg` | 穆拉諾玻璃小飾品 |
| `img/ven-paper.jpg` | 大理石紋手工紙製品 |
| `img/ven-bussolai.jpg` | Bussolai 環形奶油餅 |
| `img/ven-baicoli.jpg` | Baicoli 威尼斯薄餅 |
| `img/ven-cicchetti.jpg` | Cicchetti + Spritz |
| `img/ven-frittelle.jpg` | Frittelle 嘉年華炸甜點 |
| `img/ven-mozzarella-carrozza.jpg` | Mozzarella in carrozza 炸起司三明治 |
| `img/ven-tramezzino.jpg` | Tramezzino 三角軟三明治 |
| `img/ven-castagnole.jpg` | Castagnole 嘉年華小炸球 |

### D4 比薩 — 比薩 · 前往佛羅倫斯

| 檔名 | 項目 |
|---|---|
| `img/pis-cecina.jpg` | Cecina 鷹嘴豆薄餅 |

### D5 佛羅倫斯 — 佛羅倫斯

| 檔名 | 項目 |
|---|---|
| `img/flo-smn-soap.jpg` | Santa Maria Novella 手工香皂 |
| `img/flo-leather.jpg` | 手工皮件 |
| `img/flo-smn-rosewater.jpg` | SMN 玫瑰水化妝水 |
| `img/flo-venchi.jpg` | Venchi 巧克力 |
| `img/flo-magnets.jpg` | 十元店磁鐵 |
| `img/flo-ferragamo.jpg` | Ferragamo |
| `img/flo-leather-notebook.jpg` | 皮革筆記本 / 書衣 |
| `img/flo-fabriano.jpg` | Fabriano 紙品 |
| `img/flo-textile.jpg` | 義大利製桌布 / 圍裙 |
| `img/flo-deruta.jpg` | Deruta 手繪陶瓷 |
| `img/flo-nesti-dante.jpg` | Nesti Dante 手工皂 |
| `img/flo-erbario.jpg` | Erbario Toscano |
| `img/flo-pineider.jpg` | Pineider 文具紙品 |
| `img/flo-carpisa.jpg` | Carpisa 包袋 |
| `img/flo-gelato.jpg` | Gelato |
| `img/flo-mercato.jpg` | 中央市場二樓美食街 |
| `img/flo-cornetto.jpg` | Cornetto 可頌（現場吃） |
| `img/flo-schiacciata-fiorentina.jpg` | Schiacciata alla fiorentina 嘉年華橙香蛋糕 |
| `img/flo-coccoli.jpg` | Coccoli 炸麵糰球 |
| `img/flo-budino-riso.jpg` | Budino di riso 米布丁塔 |
| `img/flo-cioccolata-calda.jpg` | Cioccolata calda 濃熱巧克力 |

### D6 托斯卡尼 — 托斯卡尼

| 檔名 | 項目 |
|---|---|
| `img/tos-vino-nobile.jpg` | Vino Nobile di Montepulciano 紅酒 |
| `img/tos-olive-oil.jpg` | 托斯卡尼橄欖油 |
| `img/tos-truffle.jpg` | 松露醬（小罐） |
| `img/tos-cantucci.jpg` | Cantucci 杏仁脆餅 |
| `img/tos-panforte.jpg` | Panforte 錫耶納香料蛋糕 |
| `img/tos-ricciarelli.jpg` | Ricciarelli 錫耶納杏仁餅 |
| `img/tos-cavallucci.jpg` | Cavallucci 茴香核桃餅 |
| `img/tos-pici.jpg` | Pici 手搓粗麵（乾麵） |

### D7 羅馬 — 羅馬 · 梵蒂岡

| 檔名 | 項目 |
|---|---|
| `img/rom-maritozzo.jpg` | Maritozzo 生乳包 |
| `img/rom-tartufo.jpg` | Tartufo 巧克力冰球 |
| `img/rom-espresso.jpg` | 站著喝 Espresso |
| `img/rom-tazzadoro-choc.jpg` | 金杯咖啡巧克力球 |
| `img/rom-vatican-stamps.jpg` | 梵蒂岡郵票 + 明信片 |
| `img/rom-sfogliatella.jpg` | Sfogliatella 貝殼酥（現場吃） |
| `img/rom-pizza-taglio.jpg` | Pizza al taglio 切塊披薩 |
| `img/rom-granita-caffe.jpg` | Granita di caffè con panna 咖啡冰沙 |
| `img/rom-carciofo-giudia.jpg` | Carciofo alla giudia 猶太式炸朝鮮薊 |
| `img/rom-rosario.jpg` | Rosario 玫瑰念珠 |
| `img/rom-tazzina.jpg` | Tazzina 濃縮咖啡小杯 |

### D8 米蘭 — 米蘭

| 檔名 | 項目 |
|---|---|
| `img/mil-galleria.jpg` | 精品 · 艾曼紐二世拱廊 |
| `img/mil-saldi.jpg` | 冬季折扣季（Saldi） |
| `img/mil-bottegaverde.jpg` | Bottega Verde 天然保養 |
| `img/mil-alessi.jpg` | Alessi 設計小物 |
| `img/mil-moleskine.jpg` | Moleskine 筆記本 |
| `img/mil-superga.jpg` | Superga 帆布鞋 |
| `img/mil-furla.jpg` | Furla 包 |
| `img/mil-falconeri.jpg` | Falconeri 喀什米爾針織 |
| `img/mil-ovs.jpg` | OVS 平價服飾 |
| `img/mil-savetheduck.jpg` | Save The Duck 羽絨外套 |
| `img/mil-aurora.jpg` | Aurora 鋼筆 |
| `img/mil-bitossi.jpg` | Bitossi 陶瓷 |
| `img/mil-panettone.jpg` | Panettone 潘娜朵尼 |
| `img/mil-legami.jpg` | Legami 動物造型可擦筆 |
| `img/mil-panzerotto.jpg` | Panzerotto 炸披薩餃 |
| `img/mil-cannoncini.jpg` | Cannoncini 奶油酥捲 |
| `img/mil-marocchino.jpg` | Marocchino 可可奶泡小咖啡 |
| `img/mil-dm-multi.jpg` | dm 綜合維他命發泡錠（熱帶水果味，20 錠） |
| `img/mil-dm-b12.jpg` | dm B12 發泡錠（覆盆莓草莓味） |
| `img/mil-dm-magb.jpg` | dm 鎂＋B 群（30 錠） |
| `img/mil-dm-24.jpg` | dm 24 種綜合維他命礦物質（100 錠） |
| `img/mil-dm-sambuco.jpg` | dm 接骨木莓熱飲粉 |

### 超市 — 超市採買

| 檔名 | 項目 |
|---|---|
| `img/sm-pocket-coffee.jpg` | Pocket Coffee |
| `img/sm-vicenzi.jpg` | Matilde Vicenzi 長條千層酥 |
| `img/sm-kinder.jpg` | Kinder 系列 / Baci 巧克力 |
| `img/sm-sancarlo.jpg` | San Carlo 1936 洋芋片 |
| `img/sm-mulino.jpg` | Mulino Bianco 餅乾（多口味） |
| `img/sm-amedei.jpg` | Amedei 巧克力 |
| `img/sm-caffarel.jpg` | Caffarel 榛果巧克力 |
| `img/sm-leone.jpg` | Pastiglie Leone 復古鐵盒糖 |
| `img/sm-loacker.jpg` | Loacker 威化餅（Wafer） |
| `img/sm-amaretti.jpg` | Amaretti 杏仁餅 |
| `img/sm-torrone.jpg` | Torrone 牛軋糖 |
| `img/sm-nutella.jpg` | Nutella 義大利限定罐 |
| `img/sm-lemon-candy.jpg` | 卡布里檸檬糖 |
| `img/sm-chiacchiere.jpg` | Chiacchiere 嘉年華炸甜片 |
| `img/sm-carnival-pack.jpg` | 嘉年華限定包裝糖果 |
| `img/sm-perle-di-sole.jpg` | Perle di Sole 檸檬糖 |
| `img/sm-fatina.jpg` | Fatina 綜合堅果 |
| `img/sm-truffle-chips.jpg` | 松露口味洋芋片 |
| `img/sm-pandistelle.jpg` | Pan di Stelle 星星餅乾 |
| `img/sm-ringo.jpg` | Ringo 夾心餅 |
| `img/sm-fonzies.jpg` | Fonzies 起司玉米棒 |
| `img/sm-lemon-choc.jpg` | 檸檬巧克力 |
| `img/sm-baci-valentine.jpg` | Baci Perugina 情人節限定 |
| `img/sm-pistachio-cream.jpg` | 開心果醬 Crema di Pistacchio |
| `img/sm-bocconcini.jpg` | Bocconcini 小泡芙餅乾（白巧克力） |
| `img/sm-novi.jpg` | Novi 巧克力 |
| `img/sm-orange-choc.jpg` | 橙皮巧克力 Cioccolato all'arancia |
| `img/sm-piugusto.jpg` | PiùGusto 洋芋片（檸檬胡椒） |
| `img/sm-modica.jpg` | Modica 巧克力 |
| `img/sm-gianduia-cream.jpg` | Gianduia 榛果抹醬 |
| `img/sm-brutti-buoni.jpg` | Brutti ma Buoni 醜但好吃餅 |
| `img/sm-taralli.jpg` | Taralli 環形鹹餅 |
| `img/sm-amarelli.jpg` | Amarelli 甘草糖 |
| `img/sm-galatine.jpg` | Galatine 牛奶糖片 |
| `img/sm-rummo.jpg` | Rummo 義大利麵 |
| `img/sm-barilla.jpg` | Barilla 義大利麵 |
| `img/sm-dececco.jpg` | De Cecco 義大利麵 |
| `img/sm-truffle-salt.jpg` | 松露鹽 / 松露油 |
| `img/sm-pesto.jpg` | 青醬 Pesto |
| `img/sm-bio-jam.jpg` | 有機（BIO）果醬 |
| `img/sm-lamolisana.jpg` | La Molisana 義大利麵 |
| `img/sm-gragnano.jpg` | Gragnano 產區麵 |
| `img/sm-farchioni.jpg` | Farchioni 橄欖油 |
| `img/sm-sundried-tomato.jpg` | 油漬番茄乾 |
| `img/sm-chili-oil.jpg` | 辣油 Olio piccante |
| `img/sm-zafferano.jpg` | 番紅花 Zafferano |
| `img/sm-chestnut-honey.jpg` | 栗子蜜 Miele di castagno |
| `img/sm-cedrata.jpg` | Cedrata Tassoni 香櫞汽水 |
| `img/sm-orzo.jpg` | Caffè d'orzo 大麥咖啡 |
| `img/sm-crodino.jpg` | Crodino 無酒精開胃酒 |
| `img/sm-sanbitter.jpg` | Sanbittèr 無酒精餐前飲 |
| `img/sm-estathe.jpg` | Estathé 檸檬紅茶 |
| `img/sm-chinotto.jpg` | Chinotto 苦橙汽水 |
| `img/sm-asti.jpg` | Martini Asti 氣泡白酒 |
| `img/sm-limoncello.jpg` | Limoncello 檸檬酒 |
| `img/sm-grappa.jpg` | Grappa 渣釀白蘭地 |
| `img/sm-prosecco.jpg` | Prosecco 氣泡酒 |
| `img/sm-amaro-averna.jpg` | Amaro Averna 苦酒 |
| `img/sm-marvis.jpg` | Marvis 牙膏 |
| `img/sm-erbolario.jpg` | L'Erbolario 蕾莉歐 |
| `img/sm-bialetti.jpg` | Bialetti 摩卡壺 |
| `img/sm-collistar.jpg` | Collistar 保養 / 防曬 |
| `img/sm-borotalco.jpg` | Borotalco 體香 / 爽身 |
| `img/sm-biorepair.jpg` | Biorepair 貝利達牙膏 |
| `img/sm-acca-kappa.jpg` | Acca Kappa 白麝香 |
| `img/sm-capitano.jpg` | Pasta del Capitano 船長牙膏 |
