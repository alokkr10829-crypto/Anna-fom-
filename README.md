import { useState, useRef, useCallback } from "react";

// ─── ADSENSE CONFIG ────────────────────────────────────────────────────────
// Replace these with your real AdSense publisher ID + slot IDs
// Get them at: https://adsense.google.com
const ADSENSE = {
  publisherId: "ca-pub-XXXXXXXXXX",       // your publisher ID
  topBanner:    "1234567890",             // 728×90 leaderboard slot
  sideRect:     "0987654321",             // 300×250 rectangle slot
  bottomBanner: "1122334455",             // 728×90 bottom slot
  inContent:    "5544332211",             // 336×280 in-content slot
};
// ──────────────────────────────────────────────────────────────────────────

const COLORS = {
  bg: "#07090f", card: "#0f1621", border: "#1e2d45",
  text: "#e8f0fe", muted: "#6b7e99",
};

const MODELS = [
  {
    id: "claude", label: "Claude Sonnet 4.5", badge: "FREE", icon: "✦",
    desc: "Anthropic · No key needed",
    gradient: "linear-gradient(135deg, #c084fc, #818cf8)",
    glow: "#818cf8", accentColor: "#c084fc", badgeColor: "#22c55e",
    requiresKey: false, keyPlaceholder: "", keyLabel: "",
  },
  {
    id: "gemini", label: "Gemini 3 Flash", badge: "KEY", icon: "◈",
    desc: "Google · Paste your API key",
    gradient: "linear-gradient(135deg, #34d399, #06b6d4)",
    glow: "#06b6d4", accentColor: "#34d399", badgeColor: "#f59e0b",
    requiresKey: true, keyPlaceholder: "AIza...", keyLabel: "Google AI API Key",
  },
  {
    id: "gpt", label: "GPT-5.2", badge: "KEY", icon: "⬡",
    desc: "OpenAI · Paste your API key",
    gradient: "linear-gradient(135deg, #4ade80, #86efac)",
    glow: "#4ade80", accentColor: "#4ade80", badgeColor: "#f59e0b",
    requiresKey: true, keyPlaceholder: "sk-...", keyLabel: "OpenAI API Key",
  },
];

const CATEGORY_ICONS = {
  "Food & Cuisine":"🍜","Nature & Landscape":"🌸","Anime & Manga":"⚡",
  "Animals & Pets":"🐾","Architecture":"🏯","Art & Illustration":"🎨",
  "Technology":"💻","Fashion & Style":"✨","Sports & Action":"🏆",
  "People & Portraits":"👤","Abstract & Patterns":"🌀","Vehicles & Transport":"🚀",
};

const TAG_COLORS = [
  {bg:"#c084fc18",border:"#c084fc55",text:"#c084fc"},
  {bg:"#818cf818",border:"#818cf855",text:"#818cf8"},
  {bg:"#06b6d418",border:"#06b6d455",text:"#22d3ee"},
  {bg:"#f59e0b18",border:"#f59e0b55",text:"#fbbf24"},
  {bg:"#4ade8018",border:"#4ade8055",text:"#86efac"},
  {bg:"#f4727218",border:"#f4727255",text:"#fca5a5"},
];

const PROMPT = `Analyze this image and respond ONLY with valid JSON — no markdown, no explanation:
{"name":"descriptive title","category":"one of: Food & Cuisine, Nature & Landscape, Anime & Manga, Animals & Pets, Architecture, Art & Illustration, Technology, Fashion & Style, Sports & Action, People & Portraits, Abstract & Patterns, Vehicles & Transport","style":"visual style in 3-5 words","mood":"emotional tone","colorPalette":["#hex1","#hex2","#hex3"],"ingredients":["tag1","tag2","tag3","tag4","tag5","tag6"],"description":"2-3 sentence vivid description","attractiveness":85,"animeScore":70,"colorfulScore":90,"uniquenessScore":75,"funFact":"one interesting fact"}`;

async function callClaude(b64) {
  const r = await fetch("https://api.anthropic.com/v1/messages",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({model:"claude-sonnet-4-5-20251001",max_tokens:1000,messages:[{role:"user",content:[{type:"image",source:{type:"base64",media_type:"image/jpeg",data:b64}},{type:"text",text:PROMPT}]}]})});
  const d = await r.json(); if(d.error) throw new Error(d.error.message);
  return d.content.map(i=>i.text||"").join("");
}
async function callGemini(b64,key) {
  const r = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${key}`,{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({contents:[{parts:[{inline_data:{mime_type:"image/jpeg",data:b64}},{text:PROMPT}]}]})});
  const d = await r.json(); if(d.error) throw new Error(d.error.message);
  return d.candidates[0].content.parts[0].text;
}
async function callGPT(b64,key) {
  const r = await fetch("https://api.openai.com/v1/chat/completions",{method:"POST",headers:{"Content-Type":"application/json",Authorization:`Bearer ${key}`},body:JSON.stringify({model:"gpt-4o",max_tokens:1000,messages:[{role:"user",content:[{type:"image_url",image_url:{url:`data:image/jpeg;base64,${b64}`}},{type:"text",text:PROMPT}]}]})});
  const d = await r.json(); if(d.error) throw new Error(d.error.message);
  return d.choices[0].message.content;
}

// ── AD COMPONENTS ──────────────────────────────────────────────────────────

/** Leaderboard 728×90 — swap inner div for real <ins class="adsbygoogle"> */
function AdLeaderboard({ isPro }) {
  if (isPro) return null;
  return (
    <div style={{ width:"100%", marginBottom:20, position:"relative" }}>
      <div style={{
        fontSize:9, color:"#6b7e99", letterSpacing:"0.1em",
        textTransform:"uppercase", textAlign:"center", marginBottom:4,
      }}>Advertisement</div>

      {/* ── REAL ADSENSE: replace the mock div below with this block ──
        <ins className="adsbygoogle"
          style={{ display:"block", width:"728px", height:"90px" }}
          data-ad-client={ADSENSE.publisherId}
          data-ad-slot={ADSENSE.topBanner}
          data-ad-format="horizontal" />
        (useEffect: window.adsbygoogle?.push({}))
      ── */}

      <div style={{
        width:"100%", height:90, borderRadius:10,
        background:"linear-gradient(90deg,#0f1621,#141d2e,#0f1621)",
        border:"1px dashed #1e2d45",
        display:"flex", alignItems:"center", justifyContent:"center",
        gap:16, overflow:"hidden", position:"relative",
      }}>
        <div style={{
          position:"absolute",inset:0,
          backgroundImage:"repeating-linear-gradient(90deg,#ffffff03 0,#ffffff03 1px,transparent 1px,transparent 60px)",
        }}/>
        <span style={{fontSize:28}}>🚀</span>
        <div>
          <div style={{fontSize:15,fontWeight:700,color:"#e8f0fe"}}>Promote Your Product Here</div>
          <div style={{fontSize:11,color:"#6b7e99"}}>Leaderboard 728×90 · Google AdSense Slot</div>
        </div>
        <div style={{
          marginLeft:"auto", marginRight:16,
          background:"linear-gradient(135deg,#c084fc,#818cf8)",
          padding:"6px 14px", borderRadius:8,
          fontSize:11, fontWeight:700, color:"#fff", whiteSpace:"nowrap",
        }}>Your Ad</div>
      </div>
    </div>
  );
}

/** Rectangle 300×250 — sidebar ad */
function AdRectangle({ isPro }) {
  if (isPro) return null;
  return (
    <div style={{ width:300, flexShrink:0 }}>
      <div style={{
        fontSize:9, color:"#6b7e99", letterSpacing:"0.1em",
        textTransform:"uppercase", marginBottom:4,
      }}>Advertisement</div>

      {/* ── REAL ADSENSE ──
        <ins className="adsbygoogle"
          style={{ display:"block", width:"300px", height:"250px" }}
          data-ad-client={ADSENSE.publisherId}
          data-ad-slot={ADSENSE.sideRect} />
      ── */}

      <div style={{
        width:300, height:250, borderRadius:12,
        background:"linear-gradient(160deg,#0f1621,#141d2e)",
        border:"1px dashed #1e2d45",
        display:"flex", flexDirection:"column",
        alignItems:"center", justifyContent:"center",
        gap:10, position:"relative", overflow:"hidden",
      }}>
        <div style={{
          position:"absolute",inset:0,
          background:"radial-gradient(circle at 50% 50%,#818cf808,transparent 70%)",
        }}/>
        <span style={{fontSize:36}}>📦</span>
        <div style={{textAlign:"center",padding:"0 20px"}}>
          <div style={{fontSize:13,fontWeight:700,color:"#e8f0fe",marginBottom:4}}>Your Ad Here</div>
          <div style={{fontSize:11,color:"#6b7e99",lineHeight:1.5}}>300×250 Rectangle<br/>Google AdSense Slot</div>
        </div>
        <div style={{
          background:"linear-gradient(135deg,#34d399,#06b6d4)",
          padding:"5px 16px", borderRadius:20,
          fontSize:11, fontWeight:700, color:"#fff",
        }}>Advertise</div>
      </div>

      {/* Stacked second rectangle */}
      <div style={{marginTop:12}}>
        <div style={{
          fontSize:9, color:"#6b7e99", letterSpacing:"0.1em",
          textTransform:"uppercase", marginBottom:4,
        }}>Advertisement</div>
        <div style={{
          width:300, height:250, borderRadius:12,
          background:"linear-gradient(160deg,#0f1621,#141d2e)",
          border:"1px dashed #1e2d45",
          display:"flex", flexDirection:"column",
          alignItems:"center", justifyContent:"center", gap:10,
        }}>
          <span style={{fontSize:36}}>🎯</span>
          <div style={{textAlign:"center",padding:"0 20px"}}>
            <div style={{fontSize:13,fontWeight:700,color:"#e8f0fe",marginBottom:4}}>Sponsored</div>
            <div style={{fontSize:11,color:"#6b7e99",lineHeight:1.5}}>300×250 Rectangle<br/>Google AdSense Slot</div>
          </div>
          <div style={{
            background:"linear-gradient(135deg,#f59e0b,#ef4444)",
            padding:"5px 16px", borderRadius:20,
            fontSize:11, fontWeight:700, color:"#fff",
          }}>Learn More</div>
        </div>
      </div>
    </div>
  );
}

/** In-content native ad — between sections */
function AdInContent({ isPro }) {
  if (isPro) return null;
  return (
    <div style={{margin:"4px 0"}}>
      <div style={{
        fontSize:9, color:"#6b7e99", letterSpacing:"0.1em",
        textTransform:"uppercase", marginBottom:4,
      }}>Sponsored</div>
      <div style={{
        borderRadius:12, padding:"12px 16px",
        background:"linear-gradient(90deg,#0f1621,#141d2e)",
        border:"1px dashed #1e2d45",
        display:"flex", alignItems:"center", gap:12,
      }}>
        <div style={{
          width:44, height:44, borderRadius:10, flexShrink:0,
          background:"linear-gradient(135deg,#c084fc44,#818cf844)",
          display:"flex", alignItems:"center", justifyContent:"center", fontSize:22,
        }}>🛍️</div>
        <div style={{flex:1}}>
          <div style={{fontSize:13,fontWeight:700,color:"#e8f0fe"}}>Sponsored Product Name</div>
          <div style={{fontSize:11,color:"#6b7e99",marginTop:2}}>Short compelling ad copy goes here · native format</div>
        </div>
        <div style={{
          padding:"6px 14px", borderRadius:8,
          background:"#1e2d45", border:"1px solid #2d3f5a",
          fontSize:11, fontWeight:600, color:"#818cf8",
          cursor:"pointer", whiteSpace:"nowrap",
        }}>Visit →</div>
      </div>
    </div>
  );
}

/** Bottom banner */
function AdBottomBanner({ isPro }) {
  if (isPro) return null;
  return (
    <div style={{marginTop:32}}>
      <div style={{
        fontSize:9,color:"#6b7e99",letterSpacing:"0.1em",
        textTransform:"uppercase",textAlign:"center",marginBottom:4,
      }}>Advertisement</div>
      <div style={{
        width:"100%", height:90, borderRadius:10,
        background:"linear-gradient(90deg,#141d2e,#0f1621,#141d2e)",
        border:"1px dashed #1e2d45",
        display:"flex", alignItems:"center", justifyContent:"center", gap:16,
      }}>
        <span style={{fontSize:28}}>💡</span>
        <div>
          <div style={{fontSize:14,fontWeight:700,color:"#e8f0fe"}}>Bottom Leaderboard 728×90</div>
          <div style={{fontSize:11,color:"#6b7e99"}}>High-visibility placement · Replace with AdSense ins tag</div>
        </div>
        <div style={{
          background:"linear-gradient(135deg,#4ade80,#06b6d4)",
          padding:"6px 14px",borderRadius:8,
          fontSize:11,fontWeight:700,color:"#000",whiteSpace:"nowrap",
        }}>Your Ad</div>
      </div>
    </div>
  );
}

/** Remove Ads CTA */
function RemoveAdsBanner({ isPro, onUpgrade }) {
  if (isPro) return null;
  return (
    <div style={{
      display:"flex", alignItems:"center", justifyContent:"space-between",
      padding:"10px 16px", borderRadius:12, marginBottom:16,
      background:"linear-gradient(90deg,#c084fc12,#818cf812)",
      border:"1px solid #c084fc33",
    }}>
      <div style={{display:"flex",alignItems:"center",gap:8}}>
        <span style={{fontSize:16}}>⚡</span>
        <span style={{fontSize:13,color:"#c084fc",fontWeight:600}}>Go Pro — Remove all ads</span>
        <span style={{fontSize:12,color:COLORS.muted}}>+ unlimited analyses · $5/mo</span>
      </div>
      <button onClick={onUpgrade} style={{
        padding:"6px 16px", borderRadius:8, border:"none",
        background:"linear-gradient(135deg,#c084fc,#818cf8)",
        color:"#fff", fontSize:12, fontWeight:700, cursor:"pointer",
      }}>Upgrade →</button>
    </div>
  );
}

function GlowOrb({x,y,color,size}) {
  return <div style={{position:"absolute",left:x,top:y,width:size,height:size,borderRadius:"50%",background:color,filter:"blur(90px)",opacity:0.12,pointerEvents:"none"}} />;
}

function ScoreBar({label,value,color}) {
  return (
    <div style={{marginBottom:14}}>
      <div style={{display:"flex",justifyContent:"space-between",marginBottom:5}}>
        <span style={{color:COLORS.muted,fontSize:11,letterSpacing:"0.1em",textTransform:"uppercase"}}>{label}</span>
        <span style={{color,fontSize:12,fontWeight:800}}>{value}%</span>
      </div>
      <div style={{height:5,borderRadius:99,background:"#ffffff0a",overflow:"hidden"}}>
        <div style={{height:"100%",width:`${value}%`,background:`linear-gradient(90deg,${color}66,${color})`,borderRadius:99,boxShadow:`0 0 10px ${color}88`,transition:"width 1.4s cubic-bezier(0.16,1,0.3,1)"}} />
      </div>
    </div>
  );
}

export default function App() {
  const [selectedModel, setSelectedModel] = useState("claude");
  const [apiKeys, setApiKeys] = useState({gemini:"",gpt:""});
  const [image, setImage] = useState(null);
  const [imageBase64, setImageBase64] = useState(null);
  const [result, setResult] = useState(null);
  const [loading, setLoading] = useState(false);
  const [dragOver, setDragOver] = useState(false);
  const [error, setError] = useState(null);
  const [isPro, setIsPro] = useState(false);
  const [showProModal, setShowProModal] = useState(false);
  const fileRef = useRef();

  const model = MODELS.find(m => m.id === selectedModel);

  const processFile = useCallback((file) => {
    if (!file || !file.type.startsWith("image/")) return;
    const reader = new FileReader();
    reader.onload = (e) => {
      setImage(e.target.result);
      setImageBase64(e.target.result.split(",")[1]);
      setResult(null); setError(null);
    };
    reader.readAsDataURL(file);
  }, []);

  const analyzeImage = async () => {
    if (!imageBase64) return;
    if (model.requiresKey && !apiKeys[model.id]) {
      setError(`Please enter your ${model.keyLabel} to use ${model.label}.`); return;
    }
    setLoading(true); setError(null);
    try {
      let raw = "";
      if (selectedModel==="claude") raw = await callClaude(imageBase64);
      else if (selectedModel==="gemini") raw = await callGemini(imageBase64,apiKeys.gemini);
      else if (selectedModel==="gpt") raw = await callGPT(imageBase64,apiKeys.gpt);
      setResult(JSON.parse(raw.replace(/```json|```/g,"").trim()));
    } catch(err) {
      setError(err.message||"Analysis failed. Check your API key or try another image.");
    }
    setLoading(false);
  };

  return (
    <div style={{minHeight:"100vh",background:COLORS.bg,fontFamily:"'Segoe UI',system-ui,sans-serif",color:COLORS.text,position:"relative",overflowX:"hidden"}}>
      <GlowOrb x="0%" y="0%" color="#818cf8" size="500px" />
      <GlowOrb x="65%" y="50%" color="#06b6d4" size="400px" />
      <GlowOrb x="30%" y="80%" color="#c084fc" size="350px" />
      <div style={{position:"fixed",inset:0,pointerEvents:"none",backgroundImage:"linear-gradient(#ffffff04 1px,transparent 1px),linear-gradient(90deg,#ffffff04 1px,transparent 1px)",backgroundSize:"48px 48px"}} />

      {/* PRO MODAL */}
      {showProModal && (
        <div style={{position:"fixed",inset:0,zIndex:100,display:"flex",alignItems:"center",justifyContent:"center",background:"#000000bb",backdropFilter:"blur(6px)"}}>
          <div style={{background:"#0f1621",borderRadius:20,padding:32,maxWidth:400,width:"90%",border:"1px solid #c084fc44",textAlign:"center",boxShadow:"0 0 60px #c084fc22"}}>
            <div style={{fontSize:40,marginBottom:12}}>⚡</div>
            <h2 style={{margin:"0 0 8px",background:"linear-gradient(135deg,#c084fc,#818cf8)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>Image Intelligence Pro</h2>
            <p style={{color:COLORS.muted,fontSize:14,lineHeight:1.6,margin:"0 0 20px"}}>
              Remove all ads · Unlimited analyses · Priority AI access · Export results as PDF
            </p>
            <div style={{fontSize:28,fontWeight:900,color:"#e8f0fe",marginBottom:4}}>$5<span style={{fontSize:14,color:COLORS.muted,fontWeight:400}}>/month</span></div>
            <div style={{fontSize:11,color:"#22c55e",marginBottom:20}}>or $39/year — save 35%</div>
            <button onClick={()=>{setIsPro(true);setShowProModal(false);}} style={{width:"100%",padding:"13px 0",borderRadius:12,border:"none",background:"linear-gradient(135deg,#c084fc,#818cf8)",color:"#fff",fontSize:15,fontWeight:700,cursor:"pointer",marginBottom:10}}>
              🚀 Start Free 7-Day Trial
            </button>
            <button onClick={()=>setShowProModal(false)} style={{background:"transparent",border:"none",color:COLORS.muted,fontSize:13,cursor:"pointer"}}>No thanks</button>
            <p style={{fontSize:10,color:"#1e2d45",marginTop:12}}>
              Connect Stripe at stripe.com · Add webhook → set isPro state per user
            </p>
          </div>
        </div>
      )}

      <div style={{maxWidth:1020,margin:"0 auto",padding:"30px 20px",position:"relative",zIndex:1}}>

        {/* TOP BANNER AD */}
        <AdLeaderboard isPro={isPro} />

        {/* REMOVE ADS CTA */}
        <RemoveAdsBanner isPro={isPro} onUpgrade={()=>setShowProModal(true)} />

        {/* HEADER */}
        <div style={{textAlign:"center",marginBottom:32}}>
          <div style={{display:"inline-flex",alignItems:"center",gap:8,background:"#818cf812",border:"1px solid #818cf830",borderRadius:99,padding:"5px 14px",marginBottom:14}}>
            <span style={{fontSize:10,letterSpacing:"0.18em",textTransform:"uppercase",color:"#818cf8"}}>✦ Multi-Model AI Vision ✦</span>
          </div>
          <h1 style={{fontSize:"clamp(1.8rem,5vw,3rem)",fontWeight:900,margin:"0 0 8px",background:"linear-gradient(130deg,#fff 0%,#c084fc 55%,#22d3ee 100%)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent",lineHeight:1.1}}>
            Image Intelligence
          </h1>
          <p style={{color:COLORS.muted,fontSize:14,margin:0}}>Choose your AI · Drop an image · Unlock its identity</p>
        </div>

        {/* MODEL SELECTOR */}
        <div style={{marginBottom:22}}>
          <div style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:10}}>
            {MODELS.map(m=>(
              <div key={m.id}
                onClick={()=>{setSelectedModel(m.id);setResult(null);setError(null);}}
                style={{
                  borderRadius:14,padding:"14px 12px",cursor:"pointer",
                  background:selectedModel===m.id?`linear-gradient(135deg,${m.glow}18,${m.glow}08)`:COLORS.card,
                  border:`1.5px solid ${selectedModel===m.id?m.glow+"66":COLORS.border}`,
                  boxShadow:selectedModel===m.id?`0 0 24px ${m.glow}22`:"none",
                  transition:"all 0.25s ease",position:"relative",overflow:"hidden",
                }}
              >
                {selectedModel===m.id&&<div style={{position:"absolute",top:0,left:0,right:0,height:2,background:m.gradient,borderRadius:"14px 14px 0 0"}} />}
                <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:6}}>
                  <span style={{fontSize:20,background:m.gradien 
