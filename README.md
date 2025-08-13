# chicchinchinese.com
import React, { useMemo, useState, useEffect, useRef } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Input } from "@/components/ui/input";
import { Badge } from "@/components/ui/badge";
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog";
import { CheckCircle, BookOpen, Plane, Briefcase, Languages, Search, Upload, ShieldCheck, Sparkles, MessageSquare, GraduationCap, HeartHandshake } from "lucide-react";
import { motion } from "framer-motion";

// ------------------------------------------------------------
// THEME
// ------------------------------------------------------------
const THEME = {
  maroon: "#6b0f1a",
  maroonDark: "#4e0b14",
  pastelYellow: "#fff1c1",
  pastelYellowDeep: "#ffe28a",
  offBlack: "#1d1d1d",
  offWhite: "#faf7ef",
};

const gradientBg = {
  background: `radial-gradient(55% 80% at 15% 10%, ${THEME.pastelYellow} 0%, rgba(255, 241, 193, 0.6) 35%, transparent 60%), linear-gradient(135deg, ${THEME.maroon} 0%, ${THEME.maroonDark} 60%)`,
};

// ------------------------------------------------------------
// SAMPLE DATA (Replace/Extend via Upload UI)
// ------------------------------------------------------------
const sampleHSK: Record<string, VocabItem[]> = {
  HSK1: [
    { zh: "你好", pinyin: "nǐ hǎo", en: "hello", th: "สวัสดี", tag: "greeting" },
    { zh: "谢谢", pinyin: "xièxie", en: "thank you", th: "ขอบคุณ", tag: "polite" },
    { zh: "对不起", pinyin: "duìbuqǐ", en: "sorry", th: "ขอโทษ", tag: "polite" },
    { zh: "请", pinyin: "qǐng", en: "please", th: "กรุณา", tag: "polite" },
    { zh: "是", pinyin: "shì", en: "to be", th: "เป็น/คือ", tag: "verb" },
    { zh: "有", pinyin: "yǒu", en: "to have", th: "มี", tag: "verb" },
    { zh: "不", pinyin: "bù", en: "not", th: "ไม่", tag: "adv" },
    { zh: "很", pinyin: "hěn", en: "very", th: "มาก", tag: "adv" },
    { zh: "人", pinyin: "rén", en: "person", th: "คน", tag: "noun" },
    { zh: "中国", pinyin: "Zhōngguó", en: "China", th: "ประเทศจีน", tag: "place" },
  ],
  HSK2: [
    { zh: "因为", pinyin: "yīnwèi", en: "because", th: "เพราะว่า", tag: "conj" },
    { zh: "所以", pinyin: "suǒyǐ", en: "therefore", th: "ดังนั้น", tag: "conj" },
    { zh: "可能", pinyin: "kěnéng", en: "maybe", th: "อาจจะ", tag: "adv" },
  ],
  HSK3: [
    { zh: "影响", pinyin: "yǐngxiǎng", en: "influence", th: "มีอิทธิพล/ผลกระทบ", tag: "verb" },
  ],
  HSK4: [
    { zh: "效率", pinyin: "xiàolǜ", en: "efficiency", th: "ประสิทธิภาพ", tag: "noun" },
  ],
  HSK5: [
    { zh: "策略", pinyin: "cèlüè", en: "strategy", th: "กลยุทธ์", tag: "noun" },
  ],
  HSK6: [
    { zh: "并购", pinyin: "bìnggòu", en: "mergers & acquisitions", th: "การควบรวมกิจการ", tag: "biz" },
  ],
};

const sampleCategories: Record<string, VocabItem[]> = {
  Business: [
    { zh: "合同", pinyin: "hétóng", en: "contract", th: "สัญญา", tag: "biz" },
    { zh: "报价", pinyin: "bàojià", en: "quotation", th: "ใบเสนอราคา", tag: "biz" },
    { zh: "利润", pinyin: "lìrùn", en: "profit", th: "กำไร", tag: "finance" },
    { zh: "库存", pinyin: "kùcún", en: "inventory", th: "สต็อกสินค้า", tag: "ops" },
    { zh: "供应链", pinyin: "gōngyìngliàn", en: "supply chain", th: "ซัพพลายเชน", tag: "ops" },
  ],
  Travel: [
    { zh: "地铁", pinyin: "dìtiě", en: "subway", th: "รถไฟใต้ดิน", tag: "transport" },
    { zh: "换乘", pinyin: "huànchéng", en: "transfer (lines)", th: "เปลี่ยนสาย", tag: "transport" },
    { zh: "办理入住", pinyin: "bànlǐ rùzhù", en: "check in (hotel)", th: "เช็คอิน", tag: "hotel" },
    { zh: "打车", pinyin: "dǎchē", en: "hail a taxi", th: "เรียกแท็กซี่", tag: "transport" },
  ],
  HSKK: [
    { zh: "请自我介绍", pinyin: "qǐng zìwǒ jièshào", en: "Please introduce yourself.", th: "กรุณาแนะนำตัวเอง", tag: "prompt" },
    { zh: "谈谈你的学习计划", pinyin: "tántan nǐ de xuéxí jìhuà", en: "Talk about your study plan.", th: "พูดถึงแผนการเรียนของคุณ", tag: "prompt" },
  ],
};

// Types
interface VocabItem {
  zh: string; pinyin: string; en: string; th: string; tag?: string;
}

// ------------------------------------------------------------
// UTIL: CSV/JSON upload parsing
// ------------------------------------------------------------
const parseCSV = (text: string): VocabItem[] => {
  // expected headers: zh,pinyin,en,th,tag (tag optional)
  const lines = text.trim().split(/\r?\n/);
  const header = lines.shift()?.split(",").map((h) => h.trim().toLowerCase()) || [];
  const idx = {
    zh: header.indexOf("zh"),
    pinyin: header.indexOf("pinyin"),
    en: header.indexOf("en"),
    th: header.indexOf("th"),
    tag: header.indexOf("tag"),
  };
  return lines.map((line) => {
    const cols = line.split(",");
    return {
      zh: cols[idx.zh] || "",
      pinyin: cols[idx.pinyin] || "",
      en: cols[idx.en] || "",
      th: cols[idx.th] || "",
      tag: idx.tag >= 0 ? (cols[idx.tag] || "") : "",
    };
  });
};

// ------------------------------------------------------------
// COMPONENT: VocabTable
// ------------------------------------------------------------
function VocabTable({ data, query, langOrder }: { data: VocabItem[]; query: string; langOrder: (keyof VocabItem)[]; }) {
  const filtered = useMemo(() => {
    const q = query.trim().toLowerCase();
    if (!q) return data;
    return data.filter((d) =>
      [d.zh, d.pinyin, d.en, d.th, d.tag || ""].some((x) => (x || "").toLowerCase().includes(q))
    );
  }, [data, query]);

  return (
    <div className="w-full overflow-x-auto rounded-2xl border" style={{ borderColor: THEME.maroon }}>
      <table className="w-full text-left min-w-[700px]">
        <thead style={{ background: THEME.pastelYellow }}>
          <tr>
            <th className="p-3">#</th>
            {langOrder.map((k) => (
              <th key={String(k)} className="p-3 font-semibold">
                {k === "zh" && "中文"}
                {k === "pinyin" && "Pinyin"}
                {k === "en" && "English"}
                {k === "th" && "ภาษาไทย"}
                {k === "tag" && "Tag"}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {filtered.map((row, i) => (
            <tr key={i} className="odd:bg-white even:bg-neutral-50 hover:bg-neutral-100 transition">
              <td className="p-3 text-neutral-500">{i + 1}</td>
              {langOrder.map((k) => (
                <td key={String(k)} className="p-3">
                  {row[k] as string}
                </td>
              ))}
            </tr>
          ))}
          {filtered.length === 0 && (
            <tr><td className="p-4 text-neutral-500" colSpan={langOrder.length + 1}>No results.</td></tr>
          )}
        </tbody>
      </table>
    </div>
  );
}

// ------------------------------------------------------------
// MAIN APP
// ------------------------------------------------------------
export default function App() {
  const [query, setQuery] = useState("");
  const [langOrder, setLangOrder] = useState<(keyof VocabItem)[]>(["zh", "pinyin", "th", "en"]);
  const [hskData, setHskData] = useState<Record<string, VocabItem[]>>(sampleHSK);
  const [catData, setCatData] = useState<Record<string, VocabItem[]>>(sampleCategories);
  const fileRef = useRef<HTMLInputElement | null>(null);

  const levels = ["HSK1", "HSK2", "HSK3", "HSK4", "HSK5", "HSK6"] as const;
  const categories = ["Business", "Travel", "HSKK"] as const;

  const handleUpload = (e: React.ChangeEvent<HTMLInputElement>, target: "HSK" | "CAT", key: string) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const text = String(reader.result || "");
        let items: VocabItem[] = [];
        if (file.name.endsWith(".json")) {
          const parsed = JSON.parse(text);
          if (Array.isArray(parsed)) items = parsed as VocabItem[];
          else if (Array.isArray(parsed.items)) items = parsed.items as VocabItem[];
        } else {
          items = parseCSV(text);
        }
        if (!items.length) return alert("No items parsed. Ensure headers zh,pinyin,en,th,tag");
        if (target === "HSK") setHskData((prev) => ({ ...prev, [key]: items }));
        else setCatData((prev) => ({ ...prev, [key]: items }));
        alert(`Loaded ${items.length} items into ${key}`);
      } catch (err) {
        console.error(err);
        alert("Failed to parse file.");
      }
    };
    reader.readAsText(file);
    if (fileRef.current) fileRef.current.value = "";
  };

  const LangOrderControl = () => (
    <div className="flex flex-wrap items-center gap-2">
      <span className="text-sm">Display order:</span>
      <Select onValueChange={(v) => setLangOrder(v.split(",") as (keyof VocabItem)[])}>
        <SelectTrigger className="w-[260px]">
          <SelectValue placeholder="中文 · Pinyin · ไทย · EN" />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="zh,pinyin,th,en">中文 · Pinyin · ไทย · EN</SelectItem>
          <SelectItem value="zh,pinyin,en,th">中文 · Pinyin · EN · ไทย</SelectItem>
          <SelectItem value="th,zh,pinyin,en">ไทย · 中文 · Pinyin · EN</SelectItem>
          <SelectItem value="en,zh,pinyin,th">EN · 中文 · Pinyin · ไทย</SelectItem>
        </SelectContent>
      </Select>
    </div>
  );

  return (
    <div className="min-h-screen" style={{ background: THEME.offWhite, color: THEME.offBlack }}>
      {/* NAV */}
      <nav className="sticky top-0 z-40 border-b backdrop-blur" style={{ background: "rgba(255, 250, 240, 0.7)", borderColor: THEME.pastelYellowDeep }}>
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 rounded-2xl flex items-center justify-center font-bold" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>CC</div>
            <div>
              <div className="font-extrabold tracking-wide" style={{ color: THEME.maroon }}>ChicChinChinese</div>
              <div className="text-xs">HSK • HSKK • Business • Travel</div>
            </div>
          </div>
          <div className="hidden sm:flex items-center gap-6 text-sm">
            <a href="#courses" className="hover:underline">Courses</a>
            <a href="#vocab" className="hover:underline">Vocab Explorer</a>
            <a href="#trust" className="hover:underline">Why Us</a>
            <a href="#contact" className="hover:underline">Contact</a>
          </div>
          <Button className="rounded-2xl px-4 py-2" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>Join Now</Button>
        </div>
      </nav>

      {/* HERO */}
      <header className="relative overflow-hidden">
        <div className="max-w-6xl mx-auto px-4 py-16">
          <div className="grid md:grid-cols-2 gap-8 items-center">
            <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
              <h1 className="text-4xl md:text-5xl font-extrabold leading-tight mb-4" style={{ color: THEME.maroon }}>
                Learn Chinese with Confidence
              </h1>
              <p className="text-lg md:text-xl mb-6">
                Designed for Thai learners. Master HSK1–6, HSKK, Business Chinese, and Travel Chinese with a premium, trustworthy learning experience.
              </p>
              <div className="flex flex-wrap gap-3">
                <Button className="rounded-2xl px-5 py-6 text-base" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>
                  <Sparkles className="mr-2 h-4 w-4" /> Start Free Placement Test
                </Button>
                <Button variant="outline" className="rounded-2xl px-5 py-6 text-base border-2" style={{ borderColor: THEME.maroon, color: THEME.maroon, background: THEME.pastelYellow }}>
                  <BookOpen className="mr-2 h-4 w-4" /> Explore Vocabulary
                </Button>
              </div>
              <div className="mt-6 flex flex-wrap items-center gap-4 text-sm">
                <div className="flex items-center gap-2"><ShieldCheck size={18} style={{ color: THEME.maroon }} /> Trusted by 5,000+ Thai learners</div>
                <div className="flex items-center gap-2"><GraduationCap size={18} style={{ color: THEME.maroon }} /> 7+ years teaching experience</div>
              </div>
            </motion.div>
            <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6, delay: 0.1 }}>
              <div className="rounded-3xl p-1 shadow-2xl" style={gradientBg}>
                <div className="rounded-3xl p-8 bg-white/80">
                  <div className="grid grid-cols-2 gap-4">
                    <FeatureTile icon={<Languages />} title="HSK 1–6" desc="Step-by-step mastery for beginners to advanced" />
                    <FeatureTile icon={<MessageSquare />} title="HSKK" desc="Speaking-focused drills & prompts" />
                    <FeatureTile icon={<Briefcase />} title="Business" desc="Real contracts, quoting & trade terms" />
                    <FeatureTile icon={<Plane />} title="Travel" desc="Survival phrases for real trips" />
                  </div>
                </div>
              </div>
            </motion.div>
          </div>
        </div>
      </header>

      {/* SOCIAL PROOF / TRUST */}
      <section id="trust" className="py-10 md:py-16" style={{ background: THEME.pastelYellow }}>
        <div className="max-w-6xl mx-auto px-4">
          <div className="grid md:grid-cols-3 gap-6">
            {[
              { kpi: "95%", txt: "of students pass target HSK within 6–12 months" },
              { kpi: "4.9/5", txt: "average rating from 800+ verified reviews" },
              { kpi: "#1–2", txt: "ambition for nationwide market share" },
            ].map((x, i) => (
              <Card key={i} className="rounded-3xl border-2" style={{ borderColor: THEME.maroon }}>
                <CardContent className="py-6">
                  <div className="text-4xl font-extrabold" style={{ color: THEME.maroon }}>{x.kpi}</div>
                  <div className="mt-2 text-sm text-neutral-700">{x.txt}</div>
                </CardContent>
              </Card>
            ))}
          </div>

          <div className="grid md:grid-cols-3 gap-6 mt-6">
            {[
              { name: "Golf · Bangkok", quote: "เรียนแล้วกล้าพูดจริงในชีวิตประจำวัน ครูเข้าใจบริบทคนไทย" },
              { name: "Mint · Chiang Mai", quote: "เนื้อหาครบทั้ง HSK และภาษาจีนธุรกิจ เห็นผลการทำงานทันที" },
              { name: "Beam · Zhejiang", quote: "เตรียม HSKK ได้ตรงจุด ได้ใช้จริงในมหาวิทยาลัยจีน" },
            ].map((t, i) => (
              <Card key={i} className="rounded-3xl border-2 bg-white" style={{ borderColor: THEME.maroon }}>
                <CardContent className="pt-6">
                  <div className="font-semibold">{t.name}</div>
                  <p className="text-neutral-700 mt-2">“{t.quote}”</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* COURSES */}
      <section id="courses" className="py-14">
        <div className="max-w-6xl mx-auto px-4">
          <h2 className="text-3xl font-extrabold mb-6" style={{ color: THEME.maroon }}>Programs Tailored for Thai Learners</h2>
          <div className="grid md:grid-cols-4 gap-6">
            <CourseCard icon={<Languages />} title="HSK 1–6" bullets={["Grammar by pattern, not memorization", "Exam tactics & mock tests", "Vocabulary decks with Thai"]} />
            <CourseCard icon={<MessageSquare />} title="HSKK" bullets={["Speaking drills & prompts", "Pronunciation fixes", "Interview-style practice"]} />
            <CourseCard icon={<Briefcase />} title="Chinese for Business" bullets={["1688 / Taobao terms", "Trade & logistics", "Negotiation phrases"]} />
            <CourseCard icon={<Plane />} title="Chinese for Travel" bullets={["Metro & transport", "Dining & hotel", "Emergencies"]} />
          </div>
        </div>
      </section>

      {/* VOCAB EXPLORER */}
      <section id="vocab" className="py-14">
        <div className="max-w-6xl mx-auto px-4">
          <div className="flex items-end justify-between gap-4 flex-wrap">
            <div>
              <h2 className="text-3xl font-extrabold" style={{ color: THEME.maroon }}>Vocabulary Explorer</h2>
              <p className="text-neutral-700">Full HSK 1–6 lists and practical sets for Business, Travel, and HSKK speaking. Upload your own CSV/JSON to load complete data.</p>
            </div>
            <LangOrderControl />
          </div>

          <div className="mt-5 flex items-center gap-3">
            <div className="relative w-full md:w-1/2">
              <Search className="absolute left-3 top-1/2 -translate-y-1/2" />
              <Input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="ค้นหา: 中文 / Pinyin / ไทย / EN / tag" className="pl-10 rounded-2xl" />
            </div>

            <input ref={fileRef} type="file" accept=".csv,.json" className="hidden" onChange={(e) => { /* handled per-button */ }} />
          </div>

          <Tabs defaultValue="HSK" className="mt-6">
            <TabsList className="rounded-2xl">
              <TabsTrigger value="HSK">HSK 1–6</TabsTrigger>
              <TabsTrigger value="CAT">Business / Travel / HSKK</TabsTrigger>
            </TabsList>

            {/* HSK TABS */}
            <TabsContent value="HSK" className="mt-6">
              <div className="grid md:grid-cols-3 gap-4">
                {levels.map((lv) => (
                  <Card key={lv} className="rounded-3xl border-2" style={{ borderColor: THEME.maroon }}>
                    <CardHeader className="pb-2">
                      <CardTitle className="flex items-center justify-between">
                        <span>{lv}</span>
                        <Badge className="rounded-xl" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>{hskData[lv]?.length || 0}</Badge>
                      </CardTitle>
                    </CardHeader>
                    <CardContent>
                      <VocabTable data={hskData[lv] || []} query={query} langOrder={langOrder} />
                      <div className="flex justify-end mt-3">
                        <Dialog>
                          <DialogTrigger asChild>
                            <Button variant="outline" className="rounded-xl border-2" style={{ borderColor: THEME.maroon }}>
                              <Upload className="mr-2 h-4 w-4" /> Load {lv}
                            </Button>
                          </DialogTrigger>
                          <DialogContent className="sm:max-w-md">
                            <DialogHeader>
                              <DialogTitle>Upload {lv} (CSV / JSON)</DialogTitle>
                            </DialogHeader>
                            <UploadHelper />
                            <Input type="file" accept=".csv,.json" onChange={(e) => handleUpload(e, "HSK", lv)} />
                          </DialogContent>
                        </Dialog>
                      </div>
                    </CardContent>
                  </Card>
                ))}
              </div>
            </TabsContent>

            {/* CATEGORY TABS */}
            <TabsContent value="CAT" className="mt-6">
              <div className="grid md:grid-cols-3 gap-4">
                {categories.map((cat) => (
                  <Card key={cat} className="rounded-3xl border-2" style={{ borderColor: THEME.maroon }}>
                    <CardHeader className="pb-2">
                      <CardTitle className="flex items-center justify-between">
                        <span>{cat}</span>
                        <Badge className="rounded-xl" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>{catData[cat]?.length || 0}</Badge>
                      </CardTitle>
                    </CardHeader>
                    <CardContent>
                      <VocabTable data={catData[cat] || []} query={query} langOrder={langOrder} />
                      <div className="flex justify-end mt-3">
                        <Dialog>
                          <DialogTrigger asChild>
                            <Button variant="outline" className="rounded-xl border-2" style={{ borderColor: THEME.maroon }}>
                              <Upload className="mr-2 h-4 w-4" /> Load {cat}
                            </Button>
                          </DialogTrigger>
                          <DialogContent className="sm:max-w-md">
                            <DialogHeader>
                              <DialogTitle>Upload {cat} (CSV / JSON)</DialogTitle>
                            </DialogHeader>
                            <UploadHelper />
                            <Input type="file" accept=".csv,.json" onChange={(e) => handleUpload(e, "CAT", cat)} />
                          </DialogContent>
                        </Dialog>
                      </div>
                    </CardContent>
                  </Card>
                ))}
              </div>
            </TabsContent>
          </Tabs>

          {/* FAQ */}
          <div className="mt-10">
            <Accordion type="single" collapsible className="w-full">
              <AccordionItem value="item-1">
                <AccordionTrigger>How do I load the full HSK wordlists?</AccordionTrigger>
                <AccordionContent>
                  Prepare a CSV or JSON file with headers: <code>zh,pinyin,en,th,tag</code>. Click “Load HSKx” then upload. The table will replace with your complete list instantly.
                </AccordionContent>
              </AccordionItem>
              <AccordionItem value="item-2">
                <AccordionTrigger>Can I reorder languages (Thai/English)?</AccordionTrigger>
                <AccordionContent>Yes. Use “Display order” above the search box to switch column order.</AccordionContent>
              </AccordionItem>
              <AccordionItem value="item-3">
                <AccordionTrigger>Do you provide 1688/商务必备 vocabulary?</AccordionTrigger>
                <AccordionContent>Yes. Use the Business category. You can upload your own 1688 CSV to expand.</AccordionContent>
              </AccordionItem>
            </Accordion>
          </div>
        </div>
      </section>

      {/* CONTACT / LEAD */}
      <section id="contact" className="py-14" style={{ background: THEME.pastelYellow }}>
        <div className="max-w-6xl mx-auto px-4">
          <div className="grid md:grid-cols-2 gap-8 items-center">
            <div>
              <h2 className="text-3xl font-extrabold mb-2" style={{ color: THEME.maroon }}>Start Learning with Us</h2>
              <p className="text-neutral-700">รับแผนการเรียนเฉพาะคุณ + คลาสทดลอง 30 นาที</p>
              <ul className="mt-4 space-y-2 text-sm">
                {[
                  "Personalized study plan",
                  "Thai-first explanations, Chinese accuracy",
                  "Weekly progress report",
                ].map((s, i) => (
                  <li key={i} className="flex items-center gap-2"><CheckCircle style={{ color: THEME.maroon }} size={18} /> {s}</li>
                ))}
              </ul>
            </div>
            <Card className="rounded-3xl border-2" style={{ borderColor: THEME.maroon }}>
              <CardContent className="p-6">
                <form onSubmit={(e) => e.preventDefault()} className="space-y-3">
                  <Input placeholder="ชื่อ / Name" className="rounded-2xl" />
                  <Input type="email" placeholder="อีเมล / Email" className="rounded-2xl" />
                  <Input placeholder="เป้าหมาย (เช่น HSK4 6 เดือน)" className="rounded-2xl" />
                  <Button className="w-full rounded-2xl py-6 font-semibold" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>Get My Plan</Button>
                </form>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="py-10">
        <div className="max-w-6xl mx-auto px-4 grid md:grid-cols-3 gap-6 items-start">
          <div>
            <div className="font-extrabold text-lg" style={{ color: THEME.maroon }}>ChicChinChinese</div>
            <p className="text-sm mt-2 text-neutral-700">Premium Chinese learning for Thai students — HSK, HSKK, Business & Travel.</p>
          </div>
          <div className="text-sm">
            <div className="font-semibold mb-2">Programs</div>
            <ul className="space-y-1">
              <li>HSK 1–6</li>
              <li>HSKK</li>
              <li>Business Chinese</li>
              <li>Travel Chinese</li>
            </ul>
          </div>
          <div className="text-sm">
            <div className="font-semibold mb-2">Contact</div>
            <ul className="space-y-1">
              <li>Email: chicchinchinese@gmail.com</li>
              <li>IG/TikTok: @chicchinchinese</li>
            </ul>
          </div>
        </div>
        <div className="text-center text-xs text-neutral-500 mt-6">© {new Date().getFullYear()} ChicChinChinese. All rights reserved.</div>
      </footer>
    </div>
  );
}

// ------------------------------------------------------------
// Subcomponents
// ------------------------------------------------------------
function FeatureTile({ icon, title, desc }: { icon: React.ReactNode; title: string; desc: string; }) {
  return (
    <div className="rounded-2xl p-4 border bg-white/80" style={{ borderColor: THEME.pastelYellowDeep }}>
      <div className="flex items-center gap-3">
        <div className="p-2 rounded-xl" style={{ background: THEME.pastelYellow }}>
          <div style={{ color: THEME.maroon }}>{icon}</div>
        </div>
        <div>
          <div className="font-semibold" style={{ color: THEME.maroon }}>{title}</div>
          <div className="text-xs text-neutral-700">{desc}</div>
        </div>
      </div>
    </div>
  );
}

function CourseCard({ icon, title, bullets }: { icon: React.ReactNode; title: string; bullets: string[]; }) {
  return (
    <Card className="rounded-3xl border-2 hover:shadow-xl transition" style={{ borderColor: THEME.maroon }}>
      <CardHeader>
        <CardTitle className="flex items-center gap-3" style={{ color: THEME.maroon }}>
          <span className="p-2 rounded-xl" style={{ background: THEME.pastelYellow }}>{icon}</span>
          {title}
        </CardTitle>
      </CardHeader>
      <CardContent>
        <ul className="space-y-2 text-sm text-neutral-700">
          {bullets.map((b, i) => (
            <li key={i} className="flex items-center gap-2"><HeartHandshake style={{ color: THEME.maroon }} size={16} /> {b}</li>
          ))}
        </ul>
        <div className="mt-4 flex gap-2">
          <Button className="rounded-2xl" style={{ background: THEME.maroon, color: THEME.pastelYellow }}>View Syllabus</Button>
          <Button variant="outline" className="rounded-2xl border-2" style={{ borderColor: THEME.maroon }}>Enroll</Button>
        </div>
      </CardContent>
    </Card>
  );
}

function UploadHelper() {
  return (
    <div className="text-sm text-neutral-700 space-y-2 mb-3">
      <p>CSV header example: <code>zh,pinyin,en,th,tag</code></p>
      <div className="rounded-xl p-3 bg-neutral-50 border">
        <pre className="text-xs whitespace-pre-wrap">{"zh,pinyin,en,th,tag\n你好,ni hao,hello,สวัสดี,greeting\n效率,xiaolü,efficiency,ประสิทธิภาพ,noun"}</pre>
      </div>
      <p>JSON example:</p>
      <div className="rounded-xl p-3 bg-neutral-50 border">
        <pre className="text-xs whitespace-pre-wrap">{`[{"zh":"合同","pinyin":"hetong","en":"contract","th":"สัญญา","tag":"biz"}]`}</pre>
      </div>
    </div>
  );
}
