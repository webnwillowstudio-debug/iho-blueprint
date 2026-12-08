# Intelligent House Owner Blueprint (AYOK & AYOK)

A single-page client website: the client sets up their house, reviews each phase
(Designing, BOQ, Prior Purchasing, Foundation, Structure) and presses PROCEED or EXIT
while a 3D Kerala house is built on screen.

Everything is in `index.html`. It loads three.js (r128) and the Poppins font from public CDNs,
so there is no build step.

## Deploy on Vercel
1. Push this folder to a GitHub repo, or run `npx vercel` inside this folder.
2. On vercel.com: Add New → Project → import the repo → Framework preset: **Other** → Deploy.
3. Add your domain under Project → Settings → Domains.

## Deploy on Netlify
- Drag and drop this folder on https://app.netlify.com/drop, or
- `npx netlify deploy --prod --dir .`

## Edit content
Phase data (budgets, people, times, questions) is in the `PH` array near the top of the
`<script>` in `index.html`. Captions are in `CAP`.
