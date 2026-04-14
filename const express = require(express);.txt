const express = require("express");
const axios = require("axios");
const cheerio = require("cheerio");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

const HEADERS = {
  "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
};

async function scrapeMareduc(site) {
  try {
    const url = `https://www.ma-reduc.com/code-promo-${site.toLowerCase()}.html`;
    const { data } = await axios.get(url, { headers: HEADERS, timeout: 8000 });
    const $ = cheerio.load(data);
    const codes = [];
    $(".code-block, .coupon-code, [class*='code']").each((i, el) => {
      const code = $(el).text().trim().toUpperCase();
      if (code && code.length > 3 && code.length < 25 && /^[A-Z0-9]+$/.test(code)) {
        const parent = $(el).closest("[class*='offer'], [class*='coupon'], article");
        const desc = parent.find("[class*='desc'], [class*='title'], h2, h3").first().text().trim();
        codes.push({ code, discount: desc || "Réduction disponible", source: "Ma-reduc.com" });
      }
    });
    return codes.slice(0, 6);
  } catch { return []; }
}

async function scrapeDealabs(site) {
  try {
    const url = `https://www.dealabs.com/search?q=${encodeURIComponent(site + " code promo")}`;
    const { data } = await axios.get(url, { headers: HEADERS, timeout: 8000 });
    const $ = cheerio.load(data);
    const codes = [];
    $("[class*='thread'], article").each((i, el) => {
      const title = $(el).find("h2, h3, [class*='title']").first().text().trim();
      const code = $(el).find("[class*='code'], code, [class*='voucher']").first().text().trim().toUpperCase();
      if (code && code.length > 2 && /[A-Z0-9]/.test(code)) {
        codes.push({ code, discount: title || "Bon plan Dealabs", source: "Dealabs" });
      }
    });
    return codes.slice(0, 5);
  } catch { return []; }
}

app.get("/codes", async (req, res) => {
  const { site } = req.query;
  if (!site) return res.status(400).json({ error: "Paramètre site manquant" });
  const [mareduc, dealabs] = await Promise.all([
    scrapeMareduc(site),
    scrapeDealabs(site),
  ]);
  const all = [...mareduc, ...dealabs];
  const unique = all.filter((v, i, a) => a.findIndex(t => t.code === v.code) === i);
  res.json({
    site,
    codes: unique,
    found: unique.length > 0,
    count: unique.length,
  });
});

app.listen(3001, () => console.log("✅ Serveur lancé sur http://localhost:3001"));