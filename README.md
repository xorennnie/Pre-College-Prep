import { useState, useRef, useEffect } from "react";

/* â”€â”€â”€ DATA â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
const MAJORS = [
  { id:1,  name:"Computer Science",         cat:"Technology",    emoji:"ðŸ’»", tagline:"Build the software that powers the world" },
  { id:2,  name:"Electrical Engineering",   cat:"Engineering",   emoji:"âš¡", tagline:"Design circuits, chips, and power systems" },
  { id:3,  name:"Mechanical Engineering",   cat:"Engineering",   emoji:"âš™ï¸",  tagline:"Create machines that move and function" },
  { id:4,  name:"Civil Engineering",        cat:"Engineering",   emoji:"ðŸŒ‰", tagline:"Build bridges, roads, and cities" },
  { id:5,  name:"Chemical Engineering",     cat:"Engineering",   emoji:"ðŸ§ª", tagline:"Transform raw materials into useful products" },
  { id:6,  name:"Biomedical Engineering",   cat:"Engineering",   emoji:"ðŸ¦¾", tagline:"Merge medicine with engineering to save lives" },
  { id:7,  name:"Aerospace Engineering",    cat:"Engineering",   emoji:"ðŸš€", tagline:"Design aircraft, rockets, and spacecraft" },
  { id:8,  name:"Biology",                  cat:"Science",       emoji:"ðŸ§¬", tagline:"Study all living things from cells to ecosystems" },
  { id:9,  name:"Chemistry",                cat:"Science",       emoji:"âš—ï¸",  tagline:"Understand matter and how it changes" },
  { id:10, name:"Physics",                  cat:"Science",       emoji:"ðŸ”­", tagline:"Unlock the fundamental laws of the universe" },
  { id:11, name:"Mathematics",              cat:"Science",       emoji:"ðŸ“", tagline:"The language that describes everything" },
  { id:12, name:"Statistics",               cat:"Science",       emoji:"ðŸ“Š", tagline:"Make sense of data and probability" },
  { id:13, name:"Data Science",             cat:"Technology",    emoji:"ðŸ¤–", tagline:"Turn raw data into powerful decisions" },
  { id:14, name:"Cybersecurity",            cat:"Technology",    emoji:"ðŸ”", tagline:"Protect systems from hackers and threats" },
  { id:15, name:"Artificial Intelligence",  cat:"Technology",    emoji:"ðŸ§ ", tagline:"Build machines that think and learn" },
  { id:16, name:"Environmental Science",    cat:"Science",       emoji:"ðŸŒ¿", tagline:"Understand and protect our planet" },
  { id:17, name:"Neuroscience",             cat:"Science",       emoji:"ðŸ§ ", tagline:"Decode how the brain works" },
  { id:18, name:"Genetics",                 cat:"Science",       emoji:"ðŸ§«", tagline:"Study DNA, genes, and heredity" },
  { id:19, name:"Astronomy",                cat:"Science",       emoji:"ðŸŒŒ", tagline:"Explore stars, galaxies, and the cosmos" },
  { id:20, name:"Geology",                  cat:"Science",       emoji:"ðŸª¨", tagline:"Read the history written in Earth's rocks" },
  { id:21, name:"Pre-Medicine",             cat:"Health",        emoji:"ðŸ©º", tagline:"The road to becoming a doctor" },
  { id:22, name:"Nursing",                  cat:"Health",        emoji:"ðŸ’‰", tagline:"Provide hands-on care to patients" },
  { id:23, name:"Public Health",            cat:"Health",        emoji:"ðŸ¥", tagline:"Improve the health of entire communities" },
  { id:24, name:"Pharmacy",                 cat:"Health",        emoji:"ðŸ’Š", tagline:"Medicines, dosages, and patient safety" },
  { id:25, name:"Nutrition & Dietetics",    cat:"Health",        emoji:"ðŸ¥—", tagline:"Food science and how diet affects health" },
  { id:26, name:"Physical Therapy",         cat:"Health",        emoji:"ðŸ‹ï¸", tagline:"Help people recover movement and strength" },
  { id:27, name:"Occupational Therapy",     cat:"Health",        emoji:"ðŸ¤²", tagline:"Help people live independently again" },
  { id:28, name:"Pre-Dental",               cat:"Health",        emoji:"ðŸ¦·", tagline:"Oral health, procedures, and patient care" },
  { id:29, name:"Veterinary Science",       cat:"Health",        emoji:"ðŸ¾", tagline:"Medicine for animals of all kinds" },
  { id:30, name:"Kinesiology",              cat:"Health",        emoji:"ðŸƒ", tagline:"The science of human movement" },
  { id:31, name:"Business Administration",  cat:"Business",      emoji:"ðŸ’¼", tagline:"Lead organizations and make strategic decisions" },
  { id:32, name:"Finance",                  cat:"Business",      emoji:"ðŸ’°", tagline:"Manage money, investments, and markets" },
  { id:33, name:"Accounting",               cat:"Business",      emoji:"ðŸ§¾", tagline:"Track, report, and audit financial records" },
  { id:34, name:"Marketing",                cat:"Business",      emoji:"ðŸ“£", tagline:"Connect products to the people who need them" },
  { id:35, name:"Economics",                cat:"Business",      emoji:"ðŸ“ˆ", tagline:"How people and nations make decisions with resources" },
  { id:36, name:"Entrepreneurship",         cat:"Business",      emoji:"ðŸš€", tagline:"Build your own company from scratch" },
  { id:37, name:"Supply Chain Management",  cat:"Business",      emoji:"ðŸ“¦", tagline:"Get products from factories to customers" },
  { id:38, name:"Human Resources",          cat:"Business",      emoji:"ðŸ‘¥", tagline:"Hire, support, and develop people at work" },
  { id:39, name:"International Business",   cat:"Business",      emoji:"ðŸŒ", tagline:"Trade and business across the globe" },
  { id:40, name:"Real Estate",              cat:"Business",      emoji:"ðŸ ", tagline:"Property markets, investing, and development" },
  { id:41, name:"English Literature",       cat:"Humanities",    emoji:"ðŸ“š", tagline:"Analyze stories and how language shapes culture" },
  { id:42, name:"History",                  cat:"Humanities",    emoji:"ðŸ›ï¸", tagline:"Understand the past to make sense of today" },
  { id:43, name:"Philosophy",               cat:"Humanities",    emoji:"ðŸ¤”", tagline:"Think deeply about life, truth, and ethics" },
  { id:44, name:"Psychology",               cat:"Social Science",emoji:"ðŸ§©", tagline:"Understand why people think and act the way they do" },
  { id:45, name:"Sociology",                cat:"Social Science",emoji:"ðŸ‘«", tagline:"Study how society and groups shape behavior" },
  { id:46, name:"Political Science",        cat:"Social Science",emoji:"ðŸ—³ï¸", tagline:"Governments, power, and policy" },
  { id:47, name:"Anthropology",             cat:"Social Science",emoji:"ðŸ—¿", tagline:"Study human cultures throughout history" },
  { id:48, name:"Communications",           cat:"Humanities",    emoji:"ðŸ“¡", tagline:"How ideas and messages spread in society" },
  { id:49, name:"Journalism",               cat:"Humanities",    emoji:"ðŸ“°", tagline:"Report stories that inform and hold power accountable" },
  { id:50, name:"Linguistics",              cat:"Humanities",    emoji:"ðŸ—£ï¸", tagline:"How language works and how we learn it" },
  { id:51, name:"Graphic Design",           cat:"Arts",          emoji:"ðŸŽ¨", tagline:"Communicate visually through design" },
  { id:52, name:"Fine Arts",                cat:"Arts",          emoji:"ðŸ–Œï¸", tagline:"Express ideas through painting, sculpture, and more" },
  { id:53, name:"Film & Cinema Studies",    cat:"Arts",          emoji:"ðŸŽ¬", tagline:"Create and analyze storytelling through film" },
  { id:54, name:"Music",                    cat:"Arts",          emoji:"ðŸŽµ", tagline:"Performance, theory, and the art of sound" },
  { id:55, name:"Theater & Performing Arts",cat:"Arts",          emoji:"ðŸŽ­", tagline:"Act, direct, and bring stories to life on stage" },
  { id:56, name:"Photography",              cat:"Arts",          emoji:"ðŸ“·", tagline:"Capture moments and tell stories through images" },
  { id:57, name:"Fashion Design",           cat:"Arts",          emoji:"ðŸ‘—", tagline:"Design clothing and shape the fashion industry" },
  { id:58, name:"Interior Design",          cat:"Arts",          emoji:"ðŸ›‹ï¸", tagline:"Shape how spaces look, feel, and function" },
  { id:59, name:"Architecture",             cat:"Arts",          emoji:"ðŸ—ï¸", tagline:"Design buildings that stand for generations" },
  { id:60, name:"Game Design",              cat:"Arts",          emoji:"ðŸŽ®", tagline:"Build interactive worlds and game experiences" },
  { id:61, name:"Education (K-12)",         cat:"Education",     emoji:"ðŸŽ", tagline:"Shape the next generation as a teacher" },
  { id:62, name:"Special Education",        cat:"Education",     emoji:"â™¿", tagline:"Support students with diverse learning needs" },
  { id:63, name:"Early Childhood Ed.",      cat:"Education",     emoji:"ðŸ§¸", tagline:"Develop young minds in their most critical years" },
  { id:64, name:"Educational Technology",   cat:"Education",     emoji:"ðŸ’¡", tagline:"Use tech to make learning better" },
  { id:65, name:"Pre-Law / Legal Studies",  cat:"Law",           emoji:"âš–ï¸", tagline:"Understand justice, law, and legal systems" },
  { id:66, name:"Criminal Justice",         cat:"Law",           emoji:"ðŸ”", tagline:"Law enforcement, courts, and criminology" },
  { id:67, name:"International Relations",  cat:"Social Science",emoji:"ðŸŒ", tagline:"Diplomacy, global politics, and foreign policy" },
  { id:68, name:"Public Administration",    cat:"Law",           emoji:"ðŸ›ï¸", tagline:"Run government programs and public services" },
  { id:69, name:"Social Work",              cat:"Social Science",emoji:"ðŸ¤", tagline:"Help vulnerable people and communities thrive" },
  { id:70, name:"Religious Studies",        cat:"Humanities",    emoji:"ðŸ•Šï¸", tagline:"Explore world religions, beliefs, and ethics" },
  { id:71, name:"Urban Planning",           cat:"Social Science",emoji:"ðŸ™ï¸", tagline:"Design better cities and communities" },
  { id:72, name:"Agricultural Science",     cat:"Science",       emoji:"ðŸŒ¾", tagline:"Feed the world through modern farming" },
  { id:73, name:"Marine Biology",           cat:"Science",       emoji:"ðŸ‹", tagline:"Life beneath the ocean's surface" },
  { id:74, name:"Biochemistry",             cat:"Science",       emoji:"ðŸ”¬", tagline:"Chemistry inside living organisms" },
  { id:75, name:"Microbiology",             cat:"Science",       emoji:"ðŸ¦ ", tagline:"The invisible world of bacteria and viruses" },
  { id:76, name:"Software Engineering",     cat:"Technology",    emoji:"ðŸ‘¨â€ðŸ’»", tagline:"Build large, reliable software systems" },
  { id:77, name:"Web Development",          cat:"Technology",    emoji:"ðŸŒ", tagline:"Create websites and web applications" },
  { id:78, name:"Cloud Computing",          cat:"Technology",    emoji:"â˜ï¸", tagline:"Run the internet's infrastructure" },
  { id:79, name:"Robotics",                 cat:"Engineering",   emoji:"ðŸ¦¿", tagline:"Build machines that move and think" },
  { id:80, name:"Nuclear Engineering",      cat:"Engineering",   emoji:"â˜¢ï¸", tagline:"Harness nuclear energy safely" },
  { id:81, name:"Materials Science",        cat:"Engineering",   emoji:"ðŸ”©", tagline:"Discover and design new materials" },
  { id:82, name:"Industrial Engineering",   cat:"Engineering",   emoji:"ðŸ­", tagline:"Make systems faster, safer, and smarter" },
  { id:83, name:"Environmental Engineering",cat:"Engineering",   emoji:"â™»ï¸", tagline:"Engineering solutions for clean air and water" },
  { id:84, name:"Culinary Arts",            cat:"Arts",          emoji:"ðŸ‘¨â€ðŸ³", tagline:"Master the craft of cooking and gastronomy" },
  { id:85, name:"Hospitality Management",   cat:"Business",      emoji:"ðŸ¨", tagline:"Run hotels, resorts, and tourism businesses" },
  { id:86, name:"Sports Management",        cat:"Business",      emoji:"ðŸ†", tagline:"Run athletic organizations and teams" },
  { id:87, name:"Speech-Language Pathology",cat:"Health",        emoji:"ðŸ—¨ï¸", tagline:"Help people communicate more effectively" },
  { id:88, name:"Health Informatics",       cat:"Health",        emoji:"ðŸ“±", tagline:"Merge healthcare with technology and data" },
  { id:89, name:"Radiologic Technology",    cat:"Health",        emoji:"ðŸ©»", tagline:"Medical imaging and diagnostics" },
  { id:90, name:"Gender & Women's Studies", cat:"Humanities",    emoji:"â™€ï¸", tagline:"Examine gender, identity, and equity" },
  { id:91, name:"African American Studies", cat:"Humanities",    emoji:"âœŠ", tagline:"History and culture of the African diaspora" },
  { id:92, name:"Latin American Studies",   cat:"Humanities",    emoji:"ðŸŒŽ", tagline:"Politics, history, and culture of Latin America" },
  { id:93, name:"Asian Studies",            cat:"Humanities",    emoji:"ðŸ¯", tagline:"East and Southeast Asian societies and culture" },
  { id:94, name:"Library Science",          cat:"Humanities",    emoji:"ðŸ“–", tagline:"Organize and preserve human knowledge" },
  { id:95, name:"Information Technology",   cat:"Technology",    emoji:"ðŸ–¥ï¸", tagline:"Keep technology systems running smoothly" },
  { id:96, name:"Forensic Science",         cat:"Science",       emoji:"ðŸ”Ž", tagline:"Use science to solve crimes" },
  { id:97, name:"Immunology",               cat:"Science",       emoji:"ðŸ›¡ï¸", tagline:"How the body fights disease" },
  { id:98, name:"Construction Management",  cat:"Engineering",   emoji:"ðŸ—ï¸", tagline:"Oversee building projects from start to finish" },
  { id:99, name:"Paralegal Studies",        cat:"Law",           emoji:"ðŸ“‹", tagline:"Support lawyers and navigate the legal system" },
  { id:100,name:"Event Planning",           cat:"Business",      emoji:"ðŸŽ‰", tagline:"Organize unforgettable events and experiences" },
  { id:101,name:"Sports Medicine",          cat:"Health",        emoji:"âš½", tagline:"Keep athletes healthy and performing" },
  { id:102,name:"Audiology",                cat:"Health",        emoji:"ðŸ‘‚", tagline:"Diagnose and treat hearing disorders" },
  { id:103,name:"Forestry",                 cat:"Science",       emoji:"ðŸŒ²", tagline:"Manage and protect our forests" },
  { id:104,name:"Middle Eastern Studies",   cat:"Humanities",    emoji:"ðŸ•Œ", tagline:"History and culture of the MENA region" },
  { id:105,name:"Astronomy & Astrophysics", cat:"Science",       emoji:"ðŸŒ ", tagline:"Understand the origin and future of the universe" },
];

const CATEGORIES = ["All", ...Array.from(new Set(MAJORS.map(m => m.cat)))];

const STEPS = [
  { icon:"ðŸ—ºï¸", label:"What Is This Major?" },
  { icon:"ðŸ§±", label:"Core Concepts (Plain English)" },
  { icon:"ðŸ› ï¸", label:"Skills You Will Build" },
  { icon:"ðŸ’¼", label:"Jobs & Salaries" },
  { icon:"ðŸ“…", label:"A Real Day In This Field" },
  { icon:"ðŸ«", label:"Top Programs & Schools" },
  { icon:"ðŸ“", label:"How To Prepare Right Now" },
  { icon:"ðŸ“š", label:"Best Resources To Study" },
];

const FREE_STEPS = [0]; // only step 0 is free

/* â”€â”€â”€ PRICING â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
const PLANS = [
  {
    id:"monthly",
    name:"Monthly",
    price:"$4.99",
    period:"/month",
    badge:null,
    desc:"Full access to all 105 majors and all 8 lesson steps. Cancel anytime.",
    perks:["All 105+ majors unlocked","All 8 lesson steps per major","AI-powered explanations","New majors added monthly"],
  },
  {
    id:"annual",
    name:"Annual",
    price:"$29.99",
    period:"/year",
    badge:"Best Value â€” Save 50%",
    desc:"Everything in Monthly, billed once a year. That's just $2.50/month.",
    perks:["Everything in Monthly","Only $2.50/month","Priority access to new features","Cancel anytime"],
  },
];

/* â”€â”€â”€ COLORS / TOKENS â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
const C = {
  bg:     "#F7F5F0",
  surface:"#FFFFFF",
  border: "#E5E0D8",
  ink:    "#1A1814",
  muted:  "#6B6560",
  accent: "#2D6A4F",   // deep forest green â€” trustworthy, premium
  accentL:"#52B788",
  accentBg:"#EAF4EE",
  gold:   "#C9974A",
  goldBg: "#FDF3E3",
  danger: "#C0392B",
};

/* â”€â”€â”€ GLOBAL STYLES â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
const G = `
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@300;400;500;600&display=swap');
  *, *::before, *::after { box-sizing: border-box; margin:0; padding:0; }
  body { background:${C.bg}; font-family:'DM Sans', sans-serif; color:${C.ink}; }
  input, button, select { font-family:inherit; }
  ::-webkit-scrollbar { width:6px; } ::-webkit-scrollbar-track { background:transparent; }
  ::-webkit-scrollbar-thumb { background:${C.border}; border-radius:3px; }
  @keyframes fadeUp { from{opacity:0;transform:translateY(16px)} to{opacity:1;transform:none} }
  @keyframes spin { to{transform:rotate(360deg)} }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.4} }
`;

/* â”€â”€â”€ HELPERS â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
function Tag({ children, color = C.accent }) {
  return (
    <span style={{
      display:"inline-block", padding:"2px 10px", borderRadius:99,
      background: color === C.accent ? C.accentBg : C.goldBg,
      color: color, fontSize:11, fontWeight:600, letterSpacing:"0.5px", textTransform:"uppercase"
    }}>{children}</span>
  );
}

function Btn({ children, onClick, variant="primary", disabled, style={} }) {
  const base = {
    display:"inline-flex", alignItems:"center", justifyContent:"center", gap:8,
    padding:"12px 28px", borderRadius:10, fontWeight:600, fontSize:15,
    cursor: disabled ? "not-allowed" : "pointer", border:"none", transition:"all .18s",
    opacity: disabled ? .5 : 1, ...style
  };
  const styles = {
    primary:  { background:C.accent, color:"#fff" },
    outline:  { background:"transparent", color:C.accent, border:`1.5px solid ${C.accent}` },
    ghost:    { background:"transparent", color:C.muted },
    gold:     { background:C.gold, color:"#fff" },
  };
  return <button style={{...base,...styles[variant]}} onClick={onClick} disabled={disabled}>{children}</button>;
}

function renderMd(text) {
  if (!text) return null;
  return text.split("\n").map((line, i) => {
    if (!line.trim()) return <div key={i} style={{height:10}} />;
    const parts = line.split(/(\*\*[^*]+\*\*)/g).map((p,j)=>
      p.startsWith("**")&&p.endsWith("**")
        ? <strong key={j} style={{color:C.accent,fontWeight:600}}>{p.slice(2,-2)}</strong>
        : p
    );
    return <p key={i} style={{lineHeight:1.85, marginBottom:2, fontSize:15, color:"#2a2621"}}>{parts}</p>;
  });
}

/* â”€â”€â”€ CHECKOUT MODAL â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
function CheckoutModal({ plan, onClose, onSuccess }) {
  const [step, setStep] = useState("plan"); // plan | card | done
  const [chosenPlan, setChosenPlan] = useState(plan || PLANS[1]);
  const [form, setForm] = useState({ name:"", email:"", card:"", expiry:"", cvc:"" });
  const [errors, setErrors] = useState({});
  const [loading, setLoading] = useState(false);

  function fmt(field, val) {
    if (field === "card") return val.replace(/\D/g,"").slice(0,16).replace(/(.{4})/g,"$1 ").trim();
    if (field === "expiry") {
      val = val.replace(/\D/g,"").slice(0,4);
      return val.length > 2 ? val.slice(0,2)+"/"+val.slice(2) : val;
    }
    if (field === "cvc") return val.replace(/\D/g,"").slice(0,4);
    return val;
  }

  function validate() {
    const e = {};
    if (!form.name.trim()) e.name = "Required";
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) e.email = "Valid email required";
    if (form.card.replace(/\s/g,"").length < 16) e.card = "Enter a 16-digit card number";
    if (form.expiry.length < 5) e.expiry = "MM/YY required";
    if (form.cvc.length < 3) e.cvc = "3-4 digits required";
    setErrors(e);
    return Object.keys(e).length === 0;
  }

  async function handlePay() {
    if (!validate()) return;
    setLoading(true);
    await new Promise(r => setTimeout(r, 1800));
    setLoading(false);
    setStep("done");
  }

  const Field = ({ label, id, placeholder, maxLen }) => (
    <div style={{marginBottom:16}}>
      <label style={{fontSize:12,fontWeight:600,color:C.muted,display:"block",marginBottom:6,letterSpacing:"0.4px",textTransform:"uppercase"}}>{label}</label>
      <input
        value={form[id]}
        onChange={e => setForm(f=>({...f,[id]:fmt(id,e.target.value)}))}
        placeholder={placeholder}
        maxLength={maxLen}
        style={{
          width:"100%", padding:"12px 14px", borderRadius:8,
          border: errors[id] ? `1.5px solid ${C.danger}` : `1.5px solid ${C.border}`,
          fontSize:15, outline:"none", background:"#FAFAF8", color:C.ink
        }}
      />
      {errors[id] && <div style={{fontSize:12,color:C.danger,marginTop:4}}>{errors[id]}</div>}
    </div>
  );

  return (
    <div style={{
      position:"fixed", inset:0, background:"rgba(26,24,20,.55)", backdropFilter:"blur(6px)",
      zIndex:200, display:"flex", alignItems:"center", justifyContent:"center", padding:20
    }} onClick={e=>{if(e.target===e.currentTarget)onClose()}}>
      <div style={{
        background:C.surface, borderRadius:20, width:"100%", maxWidth:520,
        boxShadow:"0 32px 80px rgba(0,0,0,.18)", overflow:"hidden",
        animation:"fadeUp .25s ease"
      }}>
        {/* Header */}
        <div style={{padding:"28px 32px 20px", borderBottom:`1px solid ${C.border}`, display:"flex", alignItems:"center", justifyContent:"space-between"}}>
          <div>
            <div style={{fontFamily:"'Playfair Display',serif", fontSize:22, fontWeight:700}}>
              {step==="done" ? "ðŸŽ‰ You're In!" : "Unlock MajorPath"}
            </div>
            {step!=="done" && <div style={{fontSize:13,color:C.muted,marginTop:4}}>Full access to 105+ majors Â· Cancel anytime</div>}
          </div>
          <button onClick={onClose} style={{background:"none",border:"none",cursor:"pointer",fontSize:22,color:C.muted}}>Ã—</button>
        </div>

        <div style={{padding:"24px 32px 32px"}}>

          {/* STEP: pick plan */}
          {step==="plan" && <>
            <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:24}}>
              {PLANS.map(p=>(
                <div key={p.id} onClick={()=>setChosenPlan(p)} style={{
                  border:`2px solid ${chosenPlan.id===p.id ? C.accent : C.border}`,
                  borderRadius:12, padding:"18px 16px", cursor:"pointer",
                  background: chosenPlan.id===p.id ? C.accentBg : "#FAFAF8",
                  position:"relative", transition:"all .15s"
                }}>
                  {p.badge && <div style={{
                    position:"absolute", top:-11, left:"50%", transform:"translateX(-50%)",
                    background:C.gold, color:"#fff", fontSize:10, fontWeight:700,
                    padding:"3px 10px", borderRadius:99, whiteSpace:"nowrap", letterSpacing:"0.4px"
                  }}>{p.badge}</div>}
                  <div style={{fontWeight:700, fontSize:17, color:C.ink}}>{p.price}</div>
                  <div style={{fontSize:12,color:C.muted}}>{p.period}</div>
                  <div style={{fontSize:13,fontWeight:600,color:C.ink,marginTop:8}}>{p.name}</div>
                </div>
              ))}
            </div>
            <ul style={{listStyle:"none",marginBottom:24}}>
              {chosenPlan.perks.map((pk,i)=>(
                <li key={i} style={{display:"flex",alignItems:"center",gap:10,marginBottom:10,fontSize:14,color:C.muted}}>
                  <span style={{color:C.accent,fontWeight:700,fontSize:16}}>âœ“</span> {pk}
                </li>
              ))}
            </ul>
            <Btn style={{width:"100%"}} onClick={()=>setStep("card")}>Continue â†’</Btn>
            <div style={{textAlign:"center",marginTop:12,fontSize:12,color:C.muted}}>ðŸ”’ Secure checkout Â· No hidden fees</div>
          </>}

          {/* STEP: card */}
          {step==="card" && <>
            <div style={{
              background:C.accentBg, borderRadius:10, padding:"12px 16px",
              marginBottom:24, display:"flex", justifyContent:"space-between", alignItems:"center"
            }}>
              <div style={{fontSize:14,fontWeight:600,color:C.accent}}>{chosenPlan.name} Plan</div>
              <div style={{fontSize:14,fontWeight:700,color:C.accent}}>{chosenPlan.price}{chosenPlan.period}</div>
            </div>
            <Field label="Full Name" id="name" placeholder="Jane Smith" />
            <Field label="Email" id="email" placeholder="jane@example.com" />
            <Field label="Card Number" id="card" placeholder="1234 5678 9012 3456" maxLen={19} />
            <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:12}}>
              <Field label="Expiry" id="expiry" placeholder="MM/YY" maxLen={5} />
              <Field label="CVC" id="cvc" placeholder="123" maxLen={4} />
            </div>
            {/* Card logos */}
            <div style={{display:"flex",gap:8,marginBottom:20,alignItems:"center"}}>
              {["VISA","MC","AMEX","DISC"].map(b=>(
                <div key={b} style={{
                  border:`1px solid ${C.border}`, borderRadius:4, padding:"3px 8px",
                  fontSize:10, fontWeight:700, color:C.muted, letterSpacing:"0.5px"
                }}>{b}</div>
              ))}
              <div style={{fontSize:11,color:C.muted,marginLeft:4}}>Debit & credit accepted</div>
            </div>
            <Btn style={{width:"100%"}} onClick={handlePay} disabled={loading}>
              {loading ? <><span style={{animation:"spin 1s linear infinite",display:"inline-block"}}>âŸ³</span> Processingâ€¦</> : `Pay ${chosenPlan.price} â†’`}
            </Btn>
            <div style={{textAlign:"center",marginTop:12,fontSize:12,color:C.muted}}>
              ðŸ”’ Encrypted Â· SSL secure Â· Cancel anytime in settings
            </div>
          </>}

          {/* STEP: done */}
          {step==="done" && <>
            <div style={{textAlign:"center",padding:"16px 0"}}>
              <div style={{fontSize:56,marginBottom:16}}>ðŸŽ“</div>
              <div style={{fontSize:16,color:C.muted,lineHeight:1.7,marginBottom:28}}>
                Welcome to MajorPath. Every major, every lesson â€” now fully unlocked. Start learning right now.
              </div>
              <Btn onClick={onSuccess} style={{width:"100%"}}>Start Learning â†’</Btn>
            </div>
          </>}
        </div>
      </div>
    </div>
  );
}

/* â”€â”€â”€ MAIN APP â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ */
export default function App() {
  const [view, setView]           = useState("home");
  const [isPro, setIsPro]         = useState(false);
  const [showPaywall, setShowPaywall] = useState(false);
  const [paywallPlan, setPaywallPlan] = useState(null);
  const [search, setSearch]       = useState("");
  const [activeCat, setActiveCat] = useState("All");
  const [major, setMajor]         = useState(null);
  const [step, setStep]           = useState(0);
  const [text, setText]           = useState("");
  const [loading, setLoading]     = useState(false);
  const contentRef                = useRef(null);

  const filtered = MAJORS.filter(m => {
    const q = search.toLowerCase();
    return (activeCat === "All" || m.cat === activeCat)
      && (m.name.toLowerCase().includes(q) || m.cat.toLowerCase().includes(q) || m.tagline.toLowerCase().includes(q));
  });

  async function openLesson(m, s = 0) {
    if (s > 0 && !isPro) { setShowPaywall(true); return; }
    setMajor(m); setStep(s); setText(""); setView("lesson");
    await fetchStep(m, s);
  }

  async function goStep(s) {
    if (s > 0 && !isPro) { setShowPaywall(true); return; }
    setStep(s); setText("");
    contentRef.current?.scrollTo({ top:0, behavior:"smooth" });
    await fetchStep(major, s);
  }

  async function fetchStep(m, s) {
    setLoading(true); setText("");
    const stepLabel = STEPS[s].label;
    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method:"POST",
        headers:{"Content-Type":"application/json"},
        body: JSON.stringify({
          model:"claude-sonnet-4-20250514",
          max_tokens:1000,
          stream:true,
          system:`You are an expert academic advisor and professor who explains college majors to complete beginners in simple, clear, exciting language. Avoid jargon. When you must use a technical term, immediately explain it in plain English in parentheses. Use short paragraphs (2-3 sentences max). Use **bold** for key terms. Use real-world examples that anyone can relate to. Be encouraging, honest, and specific. No filler phrases.`,
          messages:[{ role:"user", content:
            `Teach me about the "${m.name}" major. This is lesson step ${s+1} of 8: "${stepLabel}".

Write a thorough, beginner-friendly lesson on ONLY this step. Requirements:
- Assume the reader knows NOTHING about this field
- Explain every term in plain English right when you use it
- Include specific, real numbers (salaries, percentages, timelines) where relevant
- Short paragraphs â€” no walls of text
- Use **bold** for important words or concepts
- Be like a brilliant friend who knows this field deeply and explains it clearly
- Around 280-340 words` }]
        })
      });
      const reader = res.body.getReader();
      const dec = new TextDecoder();
      let full = "";
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        for (const line of dec.decode(value).split("\n")) {
          if (!line.startsWith("data: ")) continue;
          const d = line.slice(6);
          if (d === "[DONE]") break;
          try {
            const p = JSON.parse(d);
            if (p.type === "content_block_delta" && p.delta?.text) {
              full += p.delta.text;
              setText(full);
            }
          } catch {}
        }
      }
    } catch { setText("Couldn't load this lesson â€” please try again."); }
    setLoading(false);
  }

  const catCounts = Object.fromEntries(
    CATEGORIES.filter(c=>c!=="All").map(c=>[c, MAJORS.filter(m=>m.cat===c).length])
  );

  return (
    <>
      <style>{G}</style>
      {showPaywall && (
        <CheckoutModal
          plan={paywallPlan}
          onClose={()=>setShowPaywall(false)}
          onSuccess={()=>{ setIsPro(true); setShowPaywall(false); }}
        />
      )}

      {/* NAV */}
      <nav style={{
        position:"sticky", top:0, zIndex:100,
        background:"rgba(247,245,240,.92)", backdropFilter:"blur(12px)",
        borderBottom:`1px solid ${C.border}`,
        display:"flex", alignItems:"center", justifyContent:"space-between",
        padding:"0 40px", height:64
      }}>
        <div style={{display:"flex",alignItems:"center",gap:10,cursor:"pointer"}} onClick={()=>setView("home")}>
          <div style={{
            width:36, height:36, borderRadius:9,
            background:`linear-gradient(135deg, ${C.accent}, ${C.accentL})`,
            display:"flex", alignItems:"center", justifyContent:"center", fontSize:18
          }}>ðŸŽ“</div>
          <span style={{fontFamily:"'Playfair Display',serif", fontWeight:700, fontSize:20, color:C.ink}}>MajorPath</span>
        </div>
        <div style={{display:"flex",alignItems:"center",gap:12}}>
          {isPro
            ? <Tag color={C.accent}>Pro Member</Tag>
            : <>
                <Btn variant="ghost" onClick={()=>setShowPaywall(true)} style={{fontSize:14,padding:"8px 16px"}}>Sign In</Btn>
                <Btn onClick={()=>setShowPaywall(true)} style={{fontSize:14,padding:"9px 20px"}}>Get Full Access</Btn>
              </>
          }
        </div>
      </nav>

      {/* â”€â”€ HOME â”€â”€ */}
      {view==="home" && (
        <div>
          {/* Hero */}
          <div style={{
            maxWidth:960, margin:"0 auto", padding:"80px 40px 60px",
            display:"grid", gridTemplateColumns:"1fr 1fr", gap:60, alignItems:"center"
          }}>
            <div>
              <Tag color={C.gold}>105+ College Majors</Tag>
              <h1 style={{
                fontFamily:"'Playfair Display',serif", fontSize:"clamp(36px,5vw,52px)",
                fontWeight:700, lineHeight:1.12, margin:"16px 0 20px", color:C.ink
              }}>
                Learn any college major,<br/>step by step.
              </h1>
              <p style={{fontSize:17, color:C.muted, lineHeight:1.8, maxWidth:440, marginBottom:32}}>
                Written in plain English for complete beginners. Whether you're picking a major or already enrolled, MajorPath gives you the knowledge to succeed â€” before you even step foot in class.
              </p>
              <div style={{display:"flex",gap:12,flexWrap:"wrap"}}>
                <Btn onClick={()=>setView("explore")}>Explore Majors â†’</Btn>
                <Btn variant="outline" onClick={()=>setShowPaywall(true)}>View Plans</Btn>
              </div>
              <div style={{display:"flex",gap:24,marginTop:32}}>
                {[["105+","Majors"],["8","Lessons Each"],["$4.99","Per Month"]].map(([n,l])=>(
                  <div key={l}>
                    <div style={{fontFamily:"'Playfair Display',serif",fontSize:24,fontWeight:700,color:C.accent}}>{n}</div>
                    <div style={{fontSize:12,color:C.muted,fontWeight:500}}>{l}</div>
                  </div>
                ))}
              </div>
            </div>
            {/* Preview card */}
            <div style={{
              background:C.surface, borderRadius:20, border:`1px solid ${C.border}`,
              padding:28, boxShadow:"0 12px 48px rgba(0,0,0,.07)"
            }}>
              <div style={{display:"flex",alignItems:"center",gap:14,marginBottom:20}}>
                <div style={{fontSize:36,width:52,height:52,background:C.accentBg,borderRadius:12,display:"flex",alignItems:"center",justifyContent:"center"}}>ðŸ’»</div>
                <div>
                  <div style={{fontWeight:700,fontSize:17}}>Computer Science</div>
                  <div style={{fontSize:12,color:C.muted}}>Technology Â· Lesson 1 of 8</div>
                </div>
              </div>
              <div style={{fontSize:14,color:"#3a3530",lineHeight:1.8,marginBottom:20}}>
                <strong style={{color:C.accent}}>Computer Science</strong> is the study of how computers work and how to make them do useful things. Think of it like learning the rules of a game â€” once you know the rules, you can play in any way you want. Programmers write instructions (called <strong style={{color:C.accent}}>code</strong>) that tell computers exactly what to do...
              </div>
              <div style={{display:"flex",gap:8}}>
                <Btn onClick={()=>openLesson(MAJORS[0],0)} style={{fontSize:13,padding:"9px 18px"}}>Try Free Preview</Btn>
                <Btn variant="outline" onClick={()=>setShowPaywall(true)} style={{fontSize:13,padding:"9px 18px"}}>Unlock All</Btn>
              </div>
            </div>
          </div>

          {/* How it works */}
          <div style={{background:C.surface,borderTop:`1px solid ${C.border}`,borderBottom:`1px solid ${C.border}`,padding:"60px 40px"}}>
            <div style={{maxWidth:960,margin:"0 auto"}}>
              <div style={{textAlign:"center",marginBottom:40}}>
                <h2 style={{fontFamily:"'Playfair Display',serif",fontSize:30,fontWeight:700}}>How MajorPath works</h2>
                <p style={{color:C.muted,marginTop:8,fontSize:15}}>8 lessons per major, written for real beginners</p>
              </div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(4,1fr)",gap:20}}>
                {STEPS.map((s,i)=>(
                  <div key={i} style={{
                    background:C.bg, borderRadius:14, padding:"20px 18px",
                    border:`1px solid ${C.border}`, opacity: i>0&&!isPro?.8:1
                  }}>
                    <div style={{fontSize:26,marginBottom:10}}>{s.icon}</div>
                    <div style={{fontSize:12,color:C.accent,fontWeight:700,marginBottom:4}}>Step {i+1}</div>
                    <div style={{fontSize:14,fontWeight:600,color:C.ink}}>{s.label}</div>
                    {i===0 && <div style={{marginTop:8}}><Tag>Free Preview</Tag></div>}
                    {i>0 && !isPro && <div style={{marginTop:8,fontSize:11,color:C.gold,fontWeight:600}}>ðŸ”’ Pro</div>}
                  </div>
                ))}
              </div>
            </div>
          </div>

          {/* Pricing */}
          <div style={{padding:"64px 40px",maxWidth:800,margin:"0 auto"}}>
            <div style={{textAlign:"center",marginBottom:40}}>
              <h2 style={{fontFamily:"'Playfair Display',serif",fontSize:30,fontWeight:700}}>Simple, honest pricing</h2>
              <p style={{color:C.muted,marginTop:8,fontSize:15}}>No ads. No fluff. Just real learning.</p>
            </div>
            <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:24}}>
              {PLANS.map(p=>(
                <div key={p.id} style={{
                  background:C.surface, borderRadius:18,
                  border:`2px solid ${p.id==="annual" ? C.accent : C.border}`,
                  padding:32, position:"relative"
                }}>
                  {p.badge && <div style={{
                    position:"absolute",top:-14,left:"50%",transform:"translateX(-50%)",
                    background:C.gold,color:"#fff",fontSize:11,fontWeight:700,
                    padding:"4px 14px",borderRadius:99,whiteSpace:"nowrap"
                  }}>{p.badge}</div>}
                  <div style={{fontFamily:"'Playfair Display',serif",fontSize:28,fontWeight:700,color:C.ink}}>{p.price}</div>
                  <div style={{fontSize:13,color:C.muted,marginBottom:16}}>{p.period}</div>
                  <div style={{fontSize:16,fontWeight:600,marginBottom:8}}>{p.name} Plan</div>
                  <p style={{fontSize:14,color:C.muted,lineHeight:1.7,marginBottom:20}}>{p.desc}</p>
                  <ul style={{listStyle:"none",marginBottom:24}}>
                    {p.perks.map((pk,i)=>(
                      <li key={i} style={{display:"flex",alignItems:"center",gap:10,marginBottom:10,fontSize:14,color:C.muted}}>
                        <span style={{color:C.accent,fontWeight:700}}>âœ“</span>{pk}
                      </li>
                    ))}
                  </ul>
                  <Btn
                    variant={p.id==="annual"?"primary":"outline"}
                    style={{width:"100%"}}
                    onClick={()=>{setPaywallPlan(p);setShowPaywall(true)}}
                  >Get {p.name} Access</Btn>
                </div>
              ))}
            </div>
            <p style={{textAlign:"center",color:C.muted,fontSize:13,marginTop:20}}>
              ðŸ”’ Accepts Visa, Mastercard, Amex, Discover, and debit cards. Encrypted & secure.
            </p>
          </div>
        </div>
      )}

      {/* â”€â”€ EXPLORE â”€â”€ */}
      {view==="explore" && (
        <div style={{maxWidth:1100,margin:"0 auto",padding:"40px 40px"}}>
          <div style={{display:"flex",alignItems:"flex-start",justifyContent:"space-between",marginBottom:28,flexWrap:"wrap",gap:16}}>
            <div>
              <h1 style={{fontFamily:"'Playfair Display',serif",fontSize:30,fontWeight:700}}>Explore Majors</h1>
              <p style={{color:C.muted,marginTop:4,fontSize:15}}>{MAJORS.length} majors Â· 8 lessons each</p>
            </div>
            <input
              value={search}
              onChange={e=>setSearch(e.target.value)}
              placeholder="Search majors..."
              style={{
                padding:"11px 18px", borderRadius:10, border:`1.5px solid ${C.border}`,
                fontSize:14, width:260, outline:"none", background:C.surface
              }}
            />
          </div>

          {/* Category pills */}
          <div style={{display:"flex",gap:8,flexWrap:"wrap",marginBottom:28}}>
            {CATEGORIES.map(c=>(
              <button key={c} onClick={()=>setActiveCat(c)} style={{
                padding:"6px 16px", borderRadius:99, border:`1.5px solid`,
                borderColor: activeCat===c ? C.accent : C.border,
                background: activeCat===c ? C.accentBg : C.surface,
                color: activeCat===c ? C.accent : C.muted,
                fontSize:13, fontWeight:500, cursor:"pointer"
              }}>
                {c}{c!=="All"&&` (${catCounts[c]})`}
              </button>
            ))}
          </div>

          <div style={{fontSize:13,color:C.muted,marginBottom:16}}>{filtered.length} results</div>

          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(300px,1fr))",gap:16}}>
            {filtered.map(m=>(
              <div key={m.id} onClick={()=>openLesson(m,0)} style={{
                background:C.surface, borderRadius:14, border:`1px solid ${C.border}`,
                padding:"20px 22px", cursor:"pointer", display:"flex", gap:16,
                alignItems:"flex-start", transition:"all .15s"
              }}
                onMouseEnter={e=>{e.currentTarget.style.borderColor=C.accent;e.currentTarget.style.boxShadow=`0 4px 20px rgba(45,106,79,.1)`;}}
                onMouseLeave={e=>{e.currentTarget.style.borderColor=C.border;e.currentTarget.style.boxShadow="none";}}
              >
                <div style={{
                  width:48,height:48,borderRadius:12,background:C.accentBg,
                  display:"flex",alignItems:"center",justifyContent:"center",fontSize:26,flexShrink:0
                }}>{m.emoji}</div>
                <div style={{flex:1}}>
                  <div style={{fontWeight:700,fontSize:15,marginBottom:3}}>{m.name}</div>
                  <div style={{fontSize:11,color:C.accent,fontWeight:600,textTransform:"uppercase",letterSpacing:"0.5px",marginBottom:6}}>{m.cat}</div>
                  <div style={{fontSize:13,color:C.muted,lineHeight:1.6}}>{m.tagline}</div>
                  <div style={{marginTop:10,fontSize:13,color:C.accent,fontWeight:600}}>Start Free Lesson â†’</div>
                </div>
              </div>
            ))}
          </div>
        </div>
      )}

      {/* â”€â”€ LESSON â”€â”€ */}
      {view==="lesson" && major && (
        <div style={{display:"flex",height:"calc(100vh - 64px)"}}>
          {/* Sidebar */}
          <div style={{
            width:260,flexShrink:0,background:C.surface,
            borderRight:`1px solid ${C.border}`,overflowY:"auto",padding:"24px 0"
          }}>
            <div style={{padding:"0 20px 20px",borderBottom:`1px solid ${C.border}`}}>
              <button onClick={()=>setView("explore")} style={{
                background:"none",border:"none",color:C.muted,cursor:"pointer",fontSize:13,
                display:"flex",alignItems:"center",gap:4,marginBottom:16,padding:0
              }}>â† All Majors</button>
              <div style={{fontSize:30,marginBottom:8}}>{major.emoji}</div>
              <div style={{fontFamily:"'Playfair Display',serif",fontWeight:700,fontSize:16,color:C.ink}}>{major.name}</div>
              <div style={{fontSize:11,color:C.accent,fontWeight:600,textTransform:"uppercase",letterSpacing:"0.5px",marginTop:4}}>{major.cat}</div>
            </div>

            {/* Progress */}
            <div style={{padding:"16px 20px",borderBottom:`1px solid ${C.border}`}}>
              <div style={{display:"flex",justifyContent:"space-between",fontSize:12,color:C.muted,marginBottom:6}}>
                <span>Progress</span><span>{step+1} / {STEPS.length}</span>
              </div>
              <div style={{height:5,background:C.border,borderRadius:3}}>
                <div style={{
                  height:"100%",width:`${((step+1)/STEPS.length)*100}%`,
                  background:`linear-gradient(90deg,${C.accent},${C.accentL})`,
                  borderRadius:3,transition:"width .3s"
                }}/>
              </div>
            </div>

            <div style={{padding:"12px 12px"}}>
              {STEPS.map((s,i)=>{
                const locked = i>0 && !isPro;
                return (
                  <button key={i} onClick={()=>goStep(i)} style={{
                    width:"100%",display:"flex",alignItems:"center",gap:10,
                    padding:"10px 12px",borderRadius:9,border:"none",cursor:"pointer",
                    background: step===i ? C.accentBg : "transparent",
                    color: step===i ? C.accent : locked ? C.border : C.muted,
                    textAlign:"left",marginBottom:2,fontSize:13,fontWeight: step===i ? 600:400
                  }}>
                    <div style={{
                      width:24,height:24,borderRadius:"50%",flexShrink:0,
                      background: step===i ? C.accent : locked ? C.border : "rgba(0,0,0,.06)",
                      color: step===i ? "#fff" : locked ? C.muted : C.muted,
                      fontSize:11,display:"flex",alignItems:"center",justifyContent:"center",fontWeight:700
                    }}>{locked ? "ðŸ”’" : i+1}</div>
                    <span>{s.label}</span>
                  </button>
                );
              })}
            </div>

            {!isPro && (
              <div style={{margin:"12px 16px",background:C.goldBg,borderRadius:12,padding:"16px",border:`1px solid #e8c88a`}}>
                <div style={{fontSize:13,fontWeight:700,color:C.gold,marginBottom:6}}>ðŸ”’ Unlock all 8 lessons</div>
                <div style={{fontSize:12,color:C.muted,marginBottom:12,lineHeight:1.6}}>Get full access for just $4.99/month</div>
                <Btn variant="gold" style={{width:"100%",fontSize:13,padding:"9px 16px"}} onClick={()=>setShowPaywall(true)}>Upgrade Now</Btn>
              </div>
            )}
          </div>

          {/* Content */}
          <div ref={contentRef} style={{flex:1,overflowY:"auto",background:C.bg,padding:"40px 48px"}}>
            <div style={{maxWidth:680,margin:"0 auto"}}>
              <div style={{marginBottom:32}}>
                <div style={{display:"flex",alignItems:"center",gap:12,marginBottom:12}}>
                  <span style={{fontSize:22}}>{STEPS[step].icon}</span>
                  <div>
                    <div style={{fontSize:12,color:C.muted,fontWeight:500,textTransform:"uppercase",letterSpacing:"0.5px"}}>
                      {major.name} Â· Step {step+1} of {STEPS.length}
                    </div>
                    <h1 style={{fontFamily:"'Playfair Display',serif",fontSize:26,fontWeight:700,color:C.ink,marginTop:2}}>
                      {STEPS[step].label}
                    </h1>
                  </div>
                </div>
                {step===0 && <Tag>Free Preview</Tag>}
              </div>

              {/* Lesson card */}
              <div style={{
                background:C.surface,borderRadius:18,border:`1px solid ${C.border}`,
                padding:"32px 36px",minHeight:280,
                boxShadow:"0 2px 16px rgba(0,0,0,.04)"
              }}>
                {loading && !text && (
                  <div style={{display:"flex",alignItems:"center",gap:12,color:C.muted,padding:"20px 0"}}>
                    <span style={{animation:"spin 1s linear infinite",display:"inline-block",fontSize:20}}>âŸ³</span>
                    Generating your lessonâ€¦
                  </div>
                )}
                {text && renderMd(text)}
              </div>

              {/* Nav buttons */}
              <div style={{display:"flex",justifyContent:"space-between",marginTop:24,gap:12}}>
                <Btn variant="outline" onClick={()=>goStep(step-1)} disabled={step===0||loading}
                  style={{fontSize:14,padding:"11px 22px"}}>â† Previous</Btn>
                {step < STEPS.length-1
                  ? <Btn onClick={()=>goStep(step+1)} disabled={loading}
                      style={{fontSize:14,padding:"11px 22px"}}>
                      {step===0&&!isPro ? "ðŸ”’ Unlock Next Lesson" : "Next Lesson â†’"}
                    </Btn>
                  : <Btn onClick={()=>setView("explore")} style={{fontSize:14,padding:"11px 22px",background:C.accent}}>
                      Complete âœ“
                    </Btn>
                }
              </div>
            </div>
          </div>
        </div>
      )}
    </>
  );
}
