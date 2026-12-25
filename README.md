# KWANG Online Menu

Static free site. No prices yet. Delivery intentionally left out for now.

## Files
- `index.html` webpage
- `menu.json` EDIT THIS for prices/names. Set `"price": 12000` instead of `null`. Currency `KHR` or `USD`.
- `images/dish-01.jpg` to `dish-17.jpg` cropped sample photos from printed menu. Replace with better food photos later, keep same filenames.

## Business
- KWANG, phone 069 232 143
- Address/hours found matching phone: Street 113, 304, Phnom Penh, daily 10:00 AM - 1:00 AM. Confirm with owner.
- Google Maps: https://maps.app.goo.gl/9BPDencFPTpTCimB8?g_st=ac
- Google Reviews button currently opens same Maps listing. Direct write-a-review link needs verified Google Place ID, do not guess.

## Update price with AI Studio / GitHub
1. Open Google AI Studio, upload/paste `index.html` + `menu.json`, ask edit only prices in menu.json.
2. Or edit `menu.json` directly in GitHub web editor, commit.
3. Cloudflare Pages auto redeploys after GitHub commit.

## Deploy free: GitHub + Cloudflare Pages
1. Create GitHub repo e.g. `kwang-menu`, upload all files in this folder.
2. Cloudflare Dashboard > Workers & Pages > Create > Pages > Connect to Git > select repo.
3. Framework preset: None. Build command: blank. Build output directory: `/` or blank/root.
4. Deploy. Free link like `kwang-menu.pages.dev`.
5. Later custom domain optional, domain itself may cost money.

## Local preview
`python3 -m http.server 8000` then open http://localhost:8000

## To confirm
- Dish 13 Khmer name read as frog larb, uncertain.
- Dish 5 and 10 both read fried chicken wings, may be duplicate/different style.
- Dish 1 omelette wording, dish 8 flat noodle wording, dish 16 chicken feet full name.
- Address, hours, direct Google review link, delivery details later.
