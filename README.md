import { useState, useEffect, useRef } from "react";

const NAV_LINKS = ["About", "Services", "Portfolio", "Process", "Contact"];

const SERVICES = [
  { icon: "🎬", title: "AI Video Editing", desc: "Hollywood-grade cuts, color grading, and motion design powered by cutting-edge AI." },
  { icon: "🎵", title: "AI Music Video", desc: "Cinematic music videos with hyper-realistic visuals synchronized to your sound." },
  { icon: "🏛️", title: "AI Historical Reconstruction", desc: "Breathe life into history with photorealistic AI recreations of iconic moments." },
  { icon: "📡", title: "AI Brand Commercials", desc: "Premium brand storytelling that converts viewers into loyal customers." },
  { icon: "🔥", title: "Viral Social Content", desc: "Algorithm-breaking content engineered for maximum reach and engagement." },
  { icon: "🛍️", title: "AI Product Storytelling", desc: "Luxury product showcases with cinematic AI visuals that demand attention." },
  { icon: "✨", title: "Image to Video Animation", desc: "Transform static images into stunning, fluid cinematic sequences." },
  { icon: "🧠", title: "Cinematic Prompt Engineering", desc: "Precision AI direction crafting hyper-realistic outputs no one else can match." },
];

const TESTIMONIALS = [
  { name: "Marcus Chen", role: "CEO, NovaBrand Agency", review: "Visual Studio Vibe delivered beyond imagination. Our campaign got 40M views in 3 days. Blockbuster quality, every single time.", stars: 5 },
  { name: "Aaliya Osei", role: "Music Artist, Universal Records", review: "I've worked with top studios in LA. Nothing compares. Victor creates visuals that make you feel something deep. Pure cinematic art.", stars: 5 },
  { name: "Rafael Torres", role: "Founder, LuxeTech Ventures", review: "Our product launch video broke every internal record. The ROI was 800%. Visual Studio Vibe is in a league of its own.", stars: 5 },
  { name: "Priya Sharma", role: "Creative Director, Stellar Films", review: "The AI historical reconstruction project left our entire team speechless. Photorealistic and emotionally powerful.", stars: 5 },
];

const STATS = [
  { value: 500, label: "Projects Completed", suffix: "+" },
  { value: 47, label: "Countries Served", suffix: "" },
  { value: 2.4, label: "Billion Views Generated", suffix: "B+" },
  { value: 99, label: "Client Satisfaction", suffix: "%" },
];

const PORTFOLIO_ITEMS = [
  { title: "Empire Reborn", category: "Historical AI", gradient: "from-blue-900 to-slate-900" },
  { title: "Neon Genesis", category: "Brand Commercial", gradient: "from-blue-800 to-blue-950" },
  { title: "Phantom Pulse", category: "Music Video", gradient: "from-slate-800 to-blue-900" },
  { title: "Luxe Horizon", category: "Product Story", gradient: "from-blue-950 to-slate-800" },
  { title: "Aurora Protocol", category: "Viral Content", gradient: "from-slate-900 to-blue-800" },
  { title: "Vortex Rising", category: "AI Narrative", gradient: "from-blue-900 to-slate-700" },
];

function useCountUp(target, duration = 2000, start = false) {
  const [count, setCount] = useState(0);
  useEffect(() => {
    if (!start) return;
    let startTime = null;
    const step = (timestamp) => {
      if (!startTime) startTime = timestamp;
      const progress = Math.min((timestamp - startTime) / duration, 1);
      setCount(parseFloat((progress * target).toFixed(target % 1 !== 0 ? 1 : 0)));
      if (progress < 1) requestAnimationFrame(step);
    };
    requestAnimationFrame(step);
  }, [start, target, duration]);
  return count;
}

function StatCard({ value, label, suffix, animate }) {
  const count = useCountUp(value, 2000, animate);
  return (
    <div className="stat-card">
      <div className="stat-value">{count}{suffix}</div>
      <div className="stat-label">{label}</div>
    </div>
  );
}

function Particle({ style }) {
  return <div className="particle" style={style} />;
}

export default function App() {
  const [activeSection, setActiveSection] = useState("hero");
  const [statsVisible, setStatsVisible] = useState(false);
  const [mousePos, setMousePos] = useState({ x: 0, y: 0 });
  const [menuOpen, setMenuOpen] = useState(false);
  const statsRef = useRef(null);
  const heroRef = useRef(null);

  const particles = Array.from({ length: 30 }, (_, i) => ({
    style: {
      left: `${Math.random() * 100}%`,
      top: `${Math.random() * 100}%`,
      animationDelay: `${Math.random() * 4}s`,
      animationDuration: `${3 + Math.random() * 4}s`,
      width: `${2 + Math.random() * 3}px`,
      height: `${2 + Math.random() * 3}px`,
      opacity: 0.3 + Math.random() * 0.5,
    }
  }));

  useEffect(() => {
    const handleMouse = (e) => setMousePos({ x: e.clientX, y: e.clientY });
    window.addEventListener("mousemove", handleMouse);
    return () => window.removeEventListener("mousemove", handleMouse);
  }, []);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) setStatsVisible(true);
    }, { threshold: 0.3 });
    if (statsRef.current) observer.observe(statsRef.current);
    return () => observer.disconnect();
  }, []);

  const scrollTo = (id) => {
    document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
    setMenuOpen(false);
  };

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;900&family=Syne:wght@400;600;700;800&family=Inter:wght@300;400;500&display=swap');

        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }

        :root {
          --blue: #1d6fe8;
          --blue-bright: #3b9eff;
          --blue-glow: #00aaff;
          --blue-deep: #0a1628;
          --black: #050810;
          --glass: rgba(255,255,255,0.03);
          --glass-border: rgba(29,111,232,0.2);
        }

        body {
          background: var(--black);
          color: #fff;
          font-family: 'Inter', sans-serif;
          overflow-x: hidden;
        }

        /* NAVBAR */
        .nav {
          position: fixed; top: 0; left: 0; right: 0; z-index: 100;
          display: flex; align-items: center; justify-content: space-between;
          padding: 20px 48px;
          background: rgba(5,8,16,0.7);
          backdrop-filter: blur(20px);
          border-bottom: 1px solid var(--glass-border);
        }
        .nav-logo {
          font-family: 'Orbitron', monospace;
          font-size: 18px; font-weight: 700;
          background: linear-gradient(90deg, #fff, var(--blue-bright));
          -webkit-background-clip: text; -webkit-text-fill-color: transparent;
          letter-spacing: 2px;
        }
        .nav-links { display: flex; gap: 36px; }
        .nav-link {
          font-size: 13px; font-weight: 500; letter-spacing: 1px;
          color: rgba(255,255,255,0.6); cursor: pointer; text-transform: uppercase;
          transition: color 0.3s; position: relative;
        }
        .nav-link:hover { color: var(--blue-bright); }
        .nav-link::after {
          content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 1px;
          background: var(--blue-glow); transition: width 0.3s;
        }
        .nav-link:hover::after { width: 100%; }
        .nav-cta {
          background: linear-gradient(135deg, var(--blue), #0a4fa8);
          border: 1px solid var(--blue-bright);
          color: #fff; padding: 10px 24px;
          border-radius: 4px; cursor: pointer; font-size: 13px;
          font-weight: 600; letter-spacing: 1px; text-transform: uppercase;
          transition: all 0.3s; box-shadow: 0 0 20px rgba(29,111,232,0.3);
        }
        .nav-cta:hover { box-shadow: 0 0 40px rgba(59,158,255,0.5); transform: translateY(-1px); }
        .hamburger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
        .hamburger span { width: 24px; height: 2px; background: #fff; transition: all 0.3s; }

        /* HERO */
        .hero {
          min-height: 100vh; position: relative; overflow: hidden;
          display: flex; align-items: center; justify-content: center;
          background: radial-gradient(ellipse at 50% 50%, #0a1e42 0%, #050810 70%);
        }
        .hero-bg-grid {
          position: absolute; inset: 0;
          background-image: linear-gradient(rgba(29,111,232,0.08) 1px, transparent 1px),
            linear-gradient(90deg, rgba(29,111,232,0.08) 1px, transparent 1px);
          background-size: 60px 60px;
        }
        .hero-orb {
          position: absolute; border-radius: 50%;
          filter: blur(80px); animation: pulse 4s ease-in-out infinite;
        }
        .hero-orb-1 { width: 600px; height: 600px; background: rgba(29,111,232,0.15); top: -100px; left: -100px; }
        .hero-orb-2 { width: 400px; height: 400px; background: rgba(0,170,255,0.1); bottom: 0; right: -50px; animation-delay: 2s; }
        .hero-orb-3 { width: 300px; height: 300px; background: rgba(59,158,255,0.08); top: 40%; left: 60%; }
        
        @keyframes pulse {
          0%, 100% { transform: scale(1); opacity: 0.7; }
          50% { transform: scale(1.1); opacity: 1; }
        }

        .particle {
          position: absolute; border-radius: 50%;
          background: var(--blue-bright);
          animation: float linear infinite;
        }
        @keyframes float {
          0% { transform: translateY(0) scale(1); opacity: 0; }
          10% { opacity: 1; }
          90% { opacity: 1; }
          100% { transform: translateY(-120px) scale(0.5); opacity: 0; }
        }

        .hero-content {
          position: relative; z-index: 10;
          text-align: center; max-width: 900px; padding: 0 24px;
          animation: heroReveal 1.2s cubic-bezier(0.16,1,0.3,1) both;
        }
        @keyframes heroReveal {
          from { opacity: 0; transform: translateY(40px); }
          to { opacity: 1; transform: translateY(0); }
        }
        .hero-eyebrow {
          display: inline-flex; align-items: center; gap: 10px;
          font-family: 'Orbitron', monospace; font-size: 11px; font-weight: 600;
          letter-spacing: 4px; text-transform: uppercase; color: var(--blue-bright);
          border: 1px solid rgba(59,158,255,0.3); padding: 8px 20px;
          border-radius: 40px; margin-bottom: 32px;
          background: rgba(29,111,232,0.1);
        }
        .hero-eyebrow::before { content: '●'; font-size: 8px; animation: blink 1.5s infinite; }
        @keyframes blink { 0%,100% { opacity: 1; } 50% { opacity: 0.2; } }

        .hero-title {
          font-family: 'Syne', sans-serif;
          font-size: clamp(42px, 7vw, 96px);
          font-weight: 800; line-height: 1.02;
          margin-bottom: 28px;
          background: linear-gradient(135deg, #ffffff 0%, #a8d4ff 50%, var(--blue-bright) 100%);
          -webkit-background-clip: text; -webkit-text-fill-color: transparent;
          filter: drop-shadow(0 0 60px rgba(29,111,232,0.3));
        }
        .hero-sub {
          font-size: clamp(16px, 2vw, 20px); color: rgba(255,255,255,0.55);
          font-weight: 300; line-height: 1.7; max-width: 680px;
          margin: 0 auto 48px; letter-spacing: 0.3px;
        }
        .hero-buttons { display: flex; gap: 16px; justify-content: center; flex-wrap: wrap; }
        .btn-primary {
          background: linear-gradient(135deg, var(--blue) 0%, #0a4fa8 100%);
          color: #fff; padding: 16px 40px; border-radius: 4px; border: none;
          font-size: 14px; font-weight: 600; letter-spacing: 1px; cursor: pointer;
          text-transform: uppercase; transition: all 0.3s;
          box-shadow: 0 0 40px rgba(29,111,232,0.4), inset 0 1px 0 rgba(255,255,255,0.1);
        }
        .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 0 60px rgba(59,158,255,0.6); }
        .btn-secondary {
          background: transparent; color: #fff;
          padding: 16px 40px; border-radius: 4px;
          border: 1px solid rgba(255,255,255,0.2);
          font-size: 14px; font-weight: 600; letter-spacing: 1px;
          cursor: pointer; text-transform: uppercase; transition: all 0.3s;
        }
        .btn-secondary:hover { border-color: var(--blue-bright); color: var(--blue-bright); transform: translateY(-3px); }

        .scroll-indicator {
          position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%);
          display: flex; flex-direction: column; align-items: center; gap: 8px;
          color: rgba(255,255,255,0.3); font-size: 11px; letter-spacing: 3px;
          text-transform: uppercase; animation: bounce 2s ease-in-out infinite;
        }
        @keyframes bounce { 0%,100% { transform: translateX(-50%) translateY(0); } 50% { transform: translateX(-50%) translateY(8px); } }
        .scroll-line { width: 1px; height: 50px; background: linear-gradient(to bottom, rgba(59,158,255,0.6), transparent); }

        /* SECTIONS */
        section { padding: 120px 48px; }
        .section-eyebrow {
          font-family: 'Orbitron', monospace; font-size: 11px;
          letter-spacing: 4px; text-transform: uppercase;
          color: var(--blue-bright); margin-bottom: 16px;
        }
        .section-title {
          font-family: 'Syne', sans-serif;
          font-size: clamp(32px, 5vw, 60px); font-weight: 800;
          line-height: 1.1; margin-bottom: 20px;
        }
        .section-sub {
          font-size: 17px; color: rgba(255,255,255,0.5);
          line-height: 1.8; max-width: 600px; font-weight: 300;
        }
        .gradient-text {
          background: linear-gradient(135deg, #fff, var(--blue-bright));
          -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }
        .blue-text { color: var(--blue-bright); }

        /* ABOUT */
        .about { background: linear-gradient(180deg, #050810 0%, #080d1a 100%); }
        .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; max-width: 1200px; margin: 0 auto; }
        .about-image {
          position: relative; border-radius: 8px; overflow: hidden;
          border: 1px solid var(--glass-border);
        }
        .about-image img { width: 100%; display: block; }
        .about-image-overlay {
          position: absolute; inset: 0;
          background: linear-gradient(135deg, rgba(29,111,232,0.2), transparent);
        }
        .about-glow {
          position: absolute; inset: -2px; border-radius: 10px; z-index: -1;
          background: linear-gradient(135deg, var(--blue), transparent, var(--blue));
          opacity: 0.4; filter: blur(8px);
        }
        .about-tags { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 32px; }
        .about-tag {
          font-size: 12px; letter-spacing: 1px; text-transform: uppercase;
          color: var(--blue-bright); border: 1px solid rgba(59,158,255,0.3);
          padding: 6px 16px; border-radius: 40px;
          background: rgba(29,111,232,0.08);
        }

        /* SERVICES */
        .services { background: #050810; }
        .services-header { text-align: center; max-width: 700px; margin: 0 auto 80px; }
        .services-header .section-sub { margin: 0 auto; }
        .services-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; max-width: 1200px; margin: 0 auto; }
        .service-card {
          background: var(--glass);
          border: 1px solid var(--glass-border);
          border-radius: 8px; padding: 36px 28px;
          transition: all 0.4s; cursor: default; position: relative; overflow: hidden;
        }
        .service-card::before {
          content: ''; position: absolute; inset: 0;
          background: linear-gradient(135deg, rgba(29,111,232,0.08), transparent);
          opacity: 0; transition: opacity 0.4s;
        }
        .service-card:hover::before { opacity: 1; }
        .service-card:hover {
          transform: translateY(-6px);
          border-color: rgba(59,158,255,0.5);
          box-shadow: 0 0 40px rgba(29,111,232,0.2), 0 20px 60px rgba(0,0,0,0.3);
        }
        .service-icon { font-size: 36px; margin-bottom: 20px; display: block; }
        .service-title {
          font-family: 'Syne', sans-serif; font-size: 16px; font-weight: 700;
          margin-bottom: 12px; color: #fff;
        }
        .service-desc { font-size: 13px; color: rgba(255,255,255,0.45); line-height: 1.7; }
        .service-num {
          position: absolute; top: 24px; right: 24px;
          font-family: 'Orbitron', monospace; font-size: 11px;
          color: rgba(59,158,255,0.3); letter-spacing: 1px;
        }

        /* PORTFOLIO */
        .portfolio { background: linear-gradient(180deg, #050810 0%, #080d1a 100%); }
        .portfolio-header { text-align: center; max-width: 700px; margin: 0 auto 80px; }
        .portfolio-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; max-width: 1200px; margin: 0 auto; }
        .portfolio-card {
          position: relative; border-radius: 8px; overflow: hidden;
          aspect-ratio: 16/10; border: 1px solid var(--glass-border);
          cursor: pointer; transition: all 0.4s;
        }
        .portfolio-card:hover { transform: scale(1.02); border-color: rgba(59,158,255,0.5); }
        .portfolio-card:hover .portfolio-overlay { opacity: 1; }
        .portfolio-card:hover .portfolio-play { transform: translate(-50%,-50%) scale(1); }
        .portfolio-bg { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; }
        .portfolio-overlay {
          position: absolute; inset: 0;
          background: linear-gradient(135deg, rgba(29,111,232,0.6), rgba(5,8,16,0.8));
          opacity: 0; transition: opacity 0.4s;
          display: flex; flex-direction: column;
          align-items: flex-start; justify-content: flex-end; padding: 28px;
        }
        .portfolio-cat {
          font-size: 11px; letter-spacing: 2px; text-transform: uppercase;
          color: var(--blue-bright); margin-bottom: 8px;
        }
        .portfolio-title { font-family: 'Syne', sans-serif; font-size: 20px; font-weight: 700; }
        .portfolio-play {
          position: absolute; top: 50%; left: 50%;
          transform: translate(-50%,-50%) scale(0.8);
          width: 60px; height: 60px; border-radius: 50%;
          background: rgba(29,111,232,0.8); border: 2px solid var(--blue-bright);
          display: flex; align-items: center; justify-content: center;
          font-size: 20px; transition: transform 0.3s;
          box-shadow: 0 0 30px rgba(29,111,232,0.6);
        }
        .portfolio-num {
          position: absolute; bottom: 12px; right: 16px;
          font-family: 'Orbitron', monospace; font-size: 40px; font-weight: 900;
          color: rgba(255,255,255,0.04); line-height: 1;
        }

        /* STATS */
        .stats-section {
          background: linear-gradient(135deg, #080d1a, #050810);
          border-top: 1px solid var(--glass-border);
          border-bottom: 1px solid var(--glass-border);
          padding: 80px 48px;
        }
        .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 40px; max-width: 1000px; margin: 0 auto; }
        .stat-card { text-align: center; }
        .stat-value {
          font-family: 'Orbitron', monospace;
          font-size: clamp(36px, 5vw, 64px); font-weight: 900;
          background: linear-gradient(135deg, #fff, var(--blue-bright));
          -webkit-background-clip: text; -webkit-text-fill-color: transparent;
          line-height: 1;
        }
        .stat-label {
          font-size: 13px; color: rgba(255,255,255,0.4); margin-top: 12px;
          text-transform: uppercase; letter-spacing: 2px;
        }

        /* TESTIMONIALS */
        .testimonials { background: #050810; }
        .testimonials-header { text-align: center; max-width: 600px; margin: 0 auto 80px; }
        .testimonials-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 24px; max-width: 1000px; margin: 0 auto; }
        .testimonial-card {
          background: var(--glass); border: 1px solid var(--glass-border);
          border-radius: 8px; padding: 40px; transition: all 0.3s;
          position: relative; overflow: hidden;
        }
        .testimonial-card::before {
          content: '"'; position: absolute; top: 16px; right: 24px;
          font-size: 100px; font-family: 'Syne', sans-serif; font-weight: 900;
          color: rgba(29,111,232,0.08); line-height: 1;
        }
        .testimonial-card:hover { border-color: rgba(59,158,255,0.4); transform: translateY(-4px); }
        .stars { color: #fbbf24; font-size: 14px; margin-bottom: 20px; letter-spacing: 2px; }
        .testimonial-text { font-size: 15px; line-height: 1.8; color: rgba(255,255,255,0.7); margin-bottom: 28px; font-style: italic; }
        .testimonial-author { display: flex; align-items: center; gap: 16px; }
        .author-avatar {
          width: 48px; height: 48px; border-radius: 50%;
          background: linear-gradient(135deg, var(--blue), #0a4fa8);
          border: 2px solid rgba(59,158,255,0.3);
          display: flex; align-items: center; justify-content: center;
          font-family: 'Orbitron', monospace; font-size: 14px; font-weight: 700;
        }
        .author-name { font-family: 'Syne', sans-serif; font-size: 15px; font-weight: 700; }
        .author-role { font-size: 12px; color: rgba(255,255,255,0.4); margin-top: 2px; }

        /* PROCESS */
        .process { background: linear-gradient(180deg, #050810 0%, #080d1a 100%); }
        .process-header { text-align: center; max-width: 600px; margin: 0 auto 80px; }
        .process-steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0; max-width: 1100px; margin: 0 auto; position: relative; }
        .process-steps::before {
          content: ''; position: absolute; top: 32px; left: 10%; right: 10%;
          height: 1px; background: linear-gradient(90deg, transparent, var(--blue), var(--blue-bright), var(--blue), transparent);
        }
        .process-step { text-align: center; padding: 0 20px; position: relative; }
        .step-num {
          width: 64px; height: 64px; border-radius: 50%;
          background: linear-gradient(135deg, var(--blue), #0a4fa8);
          border: 2px solid var(--blue-bright);
          display: flex; align-items: center; justify-content: center;
          margin: 0 auto 28px;
          font-family: 'Orbitron', monospace; font-size: 16px; font-weight: 900;
          box-shadow: 0 0 30px rgba(29,111,232,0.5);
        }
        .step-title { font-family: 'Syne', sans-serif; font-size: 16px; font-weight: 700; margin-bottom: 12px; }
        .step-desc { font-size: 13px; color: rgba(255,255,255,0.45); line-height: 1.7; }

        /* CONTACT */
        .contact { background: #050810; }
        .contact-inner { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: start; max-width: 1100px; margin: 0 auto; }
        .contact-form { display: flex; flex-direction: column; gap: 16px; }
        .form-group { display: flex; flex-direction: column; gap: 8px; }
        .form-label { font-size: 12px; letter-spacing: 2px; text-transform: uppercase; color: rgba(255,255,255,0.5); }
        .form-input, .form-textarea {
          background: rgba(255,255,255,0.03); border: 1px solid var(--glass-border);
          border-radius: 4px; padding: 14px 18px; color: #fff;
          font-family: 'Inter', sans-serif; font-size: 14px;
          transition: border-color 0.3s; outline: none; width: 100%;
        }
        .form-textarea { min-height: 120px; resize: vertical; }
        .form-input:focus, .form-textarea:focus { border-color: var(--blue-bright); box-shadow: 0 0 20px rgba(29,111,232,0.15); }
        .form-input::placeholder, .form-textarea::placeholder { color: rgba(255,255,255,0.2); }
        .contact-socials { display: flex; flex-direction: column; gap: 16px; margin-top: 40px; }
        .social-link {
          display: flex; align-items: center; gap: 16px;
          padding: 16px 20px; border-radius: 6px;
          border: 1px solid var(--glass-border);
          background: var(--glass); cursor: pointer;
          transition: all 0.3s; text-decoration: none; color: #fff;
        }
        .social-link:hover { border-color: rgba(59,158,255,0.5); transform: translateX(6px); background: rgba(29,111,232,0.08); }
        .social-icon { font-size: 22px; width: 32px; text-align: center; }
        .social-info { flex: 1; }
        .social-name { font-size: 13px; font-weight: 600; }
        .social-handle { font-size: 12px; color: rgba(255,255,255,0.4); margin-top: 2px; }

        /* FOOTER */
        footer {
          background: #030508;
          border-top: 1px solid var(--glass-border);
          padding: 60px 48px 40px;
          text-align: center;
        }
        .footer-logo {
          font-family: 'Orbitron', monospace; font-size: 22px; font-weight: 900;
          background: linear-gradient(90deg, #fff, var(--blue-bright));
          -webkit-background-clip: text; -webkit-text-fill-color: transparent;
          letter-spacing: 3px; margin-bottom: 16px;
        }
        .footer-tagline { font-size: 14px; color: rgba(255,255,255,0.3); margin-bottom: 40px; font-style: italic; }
        .footer-line { width: 60px; height: 1px; background: var(--blue); margin: 0 auto 32px; }
        .footer-copy { font-size: 12px; color: rgba(255,255,255,0.2); letter-spacing: 1px; }

        /* GLOW LINE */
        .glow-divider {
          height: 1px;
          background: linear-gradient(90deg, transparent, var(--blue), var(--blue-bright), var(--blue), transparent);
          opacity: 0.4;
        }

        /* RESPONSIVE */
        @media (max-width: 1024px) {
          .services-grid { grid-template-columns: repeat(2, 1fr); }
          .portfolio-grid { grid-template-columns: repeat(2, 1fr); }
          .stats-grid { grid-template-columns: repeat(2, 1fr); }
          .process-steps { grid-template-columns: repeat(2, 1fr); gap: 40px; }
          .process-steps::before { display: none; }
          .about-grid { grid-template-columns: 1fr; gap: 48px; }
          .contact-inner { grid-template-columns: 1fr; gap: 48px; }
          .testimonials-grid { grid-template-columns: 1fr; }
        }
        @media (max-width: 768px) {
          nav.nav { padding: 16px 24px; }
          .nav-links { display: none; }
          .hamburger { display: flex; }
          section { padding: 80px 24px; }
          .services-grid { grid-template-columns: 1fr; }
          .portfolio-grid { grid-template-columns: 1fr; }
          .stats-grid { grid-template-columns: repeat(2, 1fr); }
          .process-steps { grid-template-columns: 1fr; }
          footer { padding: 40px 24px 32px; }
          .stats-section { padding: 60px 24px; }
        }
        .mobile-menu {
          display: none; position: fixed; inset: 0; z-index: 99;
          background: rgba(5,8,16,0.97); backdrop-filter: blur(20px);
          flex-direction: column; align-items: center; justify-content: center; gap: 32px;
        }
        .mobile-menu.open { display: flex; }
        .mobile-menu .nav-link { font-size: 22px; letter-spacing: 3px; color: rgba(255,255,255,0.8); }
        .mobile-close { position: absolute; top: 24px; right: 24px; font-size: 28px; cursor: pointer; color: rgba(255,255,255,0.5); }
      `}</style>

      {/* NAVBAR */}
      <nav className="nav">
        <div className="nav-logo">VSV</div>
        <div className="nav-links">
          {NAV_LINKS.map(l => (
            <div key={l} className="nav-link" onClick={() => scrollTo(l.toLowerCase())}>{l}</div>
          ))}
        </div>
        <button className="nav-cta" onClick={() => scrollTo("contact")}>Get Started</button>
        <div className="hamburger" onClick={() => setMenuOpen(true)}>
          <span /><span /><span />
        </div>
      </nav>

      {/* MOBILE MENU */}
      <div className={`mobile-menu ${menuOpen ? "open" : ""}`}>
        <div className="mobile-close" onClick={() => setMenuOpen(false)}>✕</div>
        {NAV_LINKS.map(l => (
          <div key={l} className="nav-link" onClick={() => scrollTo(l.toLowerCase())}>{l}</div>
        ))}
        <button className="nav-cta" onClick={() => scrollTo("contact")}>Get Started</button>
      </div>

      {/* HERO */}
      <section id="hero" className="hero">
        <div className="hero-bg-grid" />
        <div className="hero-orb hero-orb-1" />
        <div className="hero-orb hero-orb-2" />
        <div className="hero-orb hero-orb-3" />
        {particles.map((p, i) => <Particle key={i} style={p.style} />)}

        {/* Mouse glow */}
        <div style={{
          position: "absolute", pointerEvents: "none",
          width: 300, height: 300, borderRadius: "50%",
          background: "radial-gradient(circle, rgba(29,111,232,0.08), transparent 70%)",
          left: mousePos.x - 150, top: mousePos.y - 150,
          transition: "left 0.1s, top 0.1s",
        }} />

        <div className="hero-content">
          <div className="hero-eyebrow">AI Cinematic Production Studio</div>
          <h1 className="hero-title">Where AI Meets<br />Cinematic Reality</h1>
          <p className="hero-sub">
            We create hyper-realistic AI videos so powerful, your audience won't believe they were generated.
          </p>
          <div className="hero-buttons">
            <button className="btn-primary" onClick={() => scrollTo("portfolio")}>View Our Work</button>
            <button className="btn-secondary" onClick={() => scrollTo("contact")}>Start a Project</button>
          </div>
        </div>

        <div className="scroll-indicator">
          <div className="scroll-line" />
          <span>Scroll</span>
        </div>
      </section>

      <div className="glow-divider" />

      {/* ABOUT */}
      <section id="about" className="about">
        <div className="about-grid">
          <div style={{ position: "relative" }}>
            <div className="about-glow" />
            <div className="about-image">
              <img src="https://images.unsplash.com/photo-1536240478700-b869ad10e9be?w=800&q=80" alt="Visual Studio Vibe Studio" />
              <div className="about-image-overlay" />
            </div>
          </div>
          <div>
            <div className="section-eyebrow">About Visual Studio Vibe</div>
            <h2 className="section-title">
              <span className="gradient-text">We Don't Create Videos.<br />We Create</span>{" "}
              <span className="blue-text">Experiences.</span>
            </h2>
            <p className="section-sub" style={{ marginBottom: 20 }}>
              Visual Studio Vibe is an elite AI cinematic studio operating at the intersection of technology and art. Founded by Victor B., we craft visual stories that move people, convert audiences, and define brands.
            </p>
            <p className="section-sub">
              From Hollywood-grade brand commercials to faceless viral content, AI historical reconstructions to product storytelling — every frame is a masterpiece engineered for impact.
            </p>
            <div className="about-tags">
              {["Advanced AI Production","Cinematic Storytelling","Brand Commercials","Viral Content","Historical AI","Prompt Engineering"].map(t => (
                <span key={t} className="about-tag">{t}</span>
              ))}
            </div>
          </div>
        </div>
      </section>

      <div className="glow-divider" />

      {/* SERVICES */}
      <section id="services" className="services">
        <div className="services-header">
          <div className="section-eyebrow">What We Create</div>
          <h2 className="section-title"><span className="gradient-text">Premium AI Services</span></h2>
          <p className="section-sub">Every service is engineered to deliver cinematic excellence and real-world results for your brand.</p>
        </div>
        <div className="services-grid">
          {SERVICES.map((s, i) => (
            <div key={s.title} className="service-card">
              <span className="service-num">0{i + 1}</span>
              <span className="service-icon">{s.icon}</span>
              <div className="service-title">{s.title}</div>
              <div className="service-desc">{s.desc}</div>
            </div>
          ))}
        </div>
      </section>

      <div className="glow-divider" />

      {/* PORTFOLIO */}
      <section id="portfolio" className="portfolio">
        <div className="portfolio-header">
          <div className="section-eyebrow">Featured Work</div>
          <h2 className="section-title"><span className="gradient-text">Award-Winning</span> <span className="blue-text">Portfolio</span></h2>
          <p className="section-sub">Every project is a cinematic statement. Hover to preview the stories we've brought to life.</p>
        </div>
        <div className="portfolio-grid">
          {PORTFOLIO_ITEMS.map((item, i) => (
            <div key={item.title} className="portfolio-card">
              <div className={`portfolio-bg bg-gradient-to-br ${item.gradient}`} style={{
                background: `linear-gradient(135deg, #0a1628, #1d6fe820)`,
                minHeight: 200,
              }}>
                <div style={{
                  width: "100%", height: "100%",
                  background: `
                    radial-gradient(ellipse at ${30 + i * 15}% 40%, rgba(29,111,232,0.25), transparent 60%),
                    radial-gradient(ellipse at 70% 70%, rgba(0,170,255,0.1), transparent 50%)
                  `,
                  display: "flex", alignItems: "center", justifyContent: "center",
                  minHeight: 200,
                }}>
                  <div style={{
                    fontFamily: "'Syne', sans-serif", fontSize: 48, fontWeight: 900,
                    color: "rgba(255,255,255,0.04)",
                    letterSpacing: 4,
                  }}>PLAY</div>
                </div>
              </div>
              <div className="portfolio-play">▶</div>
              <div className="portfolio-overlay">
                <div className="portfolio-cat">{item.category}</div>
                <div className="portfolio-title">{item.title}</div>
              </div>
              <div className="portfolio-num">0{i + 1}</div>
            </div>
          ))}
        </div>
      </section>

      <div className="glow-divider" />

      {/* STATS */}
      <div ref={statsRef} className="stats-section">
        <div className="stats-grid">
          {STATS.map(s => (
            <StatCard key={s.label} {...s} animate={statsVisible} />
          ))}
        </div>
      </div>

      <div className="glow-divider" />

      {/* TESTIMONIALS */}
      <section className="testimonials">
        <div className="testimonials-header">
          <div className="section-eyebrow">Client Reviews</div>
          <h2 className="section-title"><span className="gradient-text">What Our Clients</span> <span className="blue-text">Say</span></h2>
        </div>
        <div className="testimonials-grid">
          {TESTIMONIALS.map(t => (
            <div key={t.name} className="testimonial-card">
              <div className="stars">{"★".repeat(t.stars)}</div>
              <div className="testimonial-text">{t.review}</div>
              <div className="testimonial-author">
                <div className="author-avatar">{t.name[0]}</div>
                <div>
                  <div className="author-name">{t.name}</div>
                  <div className="author-role">{t.role}</div>
                </div>
              </div>
            </div>
          ))}
        </div>
      </section>

      <div className="glow-divider" />

      {/* PROCESS */}
      <section id="process" className="process">
        <div className="process-header">
          <div className="section-eyebrow">How We Work</div>
          <h2 className="section-title"><span className="gradient-text">Our Cinematic</span> <span className="blue-text">Process</span></h2>
          <p className="section-sub" style={{ margin: "0 auto" }}>From concept to screen — every step is precision-engineered for maximum visual impact.</p>
        </div>
        <div className="process-steps">
          {[
            { num: "01", title: "Concept", desc: "We dissect your vision, audience, and goals to craft a cinematic strategy." },
            { num: "02", title: "AI Design", desc: "Advanced prompt engineering and AI direction to prototype your visual world." },
            { num: "03", title: "Cinematic Build", desc: "Frame-by-frame crafting with precision editing, color, and motion design." },
            { num: "04", title: "Final Production", desc: "Delivery-ready exports optimized for every platform and maximum impact." },
          ].map(step => (
            <div key={step.num} className="process-step">
              <div className="step-num">{step.num}</div>
              <div className="step-title">{step.title}</div>
              <div className="step-desc">{step.desc}</div>
            </div>
          ))}
        </div>
      </section>

      <div className="glow-divider" />

      {/* CONTACT */}
      <section id="contact" className="contact">
        <div className="contact-inner">
          <div>
            <div className="section-eyebrow">Get In Touch</div>
            <h2 className="section-title" style={{ marginBottom: 16 }}>
              <span className="gradient-text">Ready to Create</span><br />
              <span className="blue-text">Something Legendary?</span>
            </h2>
            <p className="section-sub" style={{ marginBottom: 40 }}>
              Tell us about your project. We respond within 24 hours and deliver beyond expectations.
            </p>
            <div className="contact-socials">
              {[
                { icon: "💬", name: "WhatsApp", handle: "Direct Message", link: "#" },
                { icon: "📧", name: "Email", handle: "studio@visualstudiovibe.com", link: "mailto:studio@visualstudiovibe.com" },
                { icon: "📸", name: "Instagram", handle: "@visualstudiovibe", link: "#" },
                { icon: "🛒", name: "Fiverr Portfolio", handle: "View Our Gigs", link: "#" },
              ].map(s => (
                <a key={s.name} className="social-link" href={s.link}>
                  <span className="social-icon">{s.icon}</span>
                  <div className="social-info">
                    <div className="social-name">{s.name}</div>
                    <div className="social-handle">{s.handle}</div>
                  </div>
                  <span style={{ color: "rgba(59,158,255,0.5)", fontSize: 18 }}>→</span>
                </a>
              ))}
            </div>
          </div>

          <div className="contact-form">
            <div className="form-group">
              <label className="form-label">Full Name</label>
              <input className="form-input" type="text" placeholder="Your name" />
            </div>
            <div className="form-group">
              <label className="form-label">Email Address</label>
              <input className="form-input" type="email" placeholder="your@email.com" />
            </div>
            <div className="form-group">
              <label className="form-label">Project Type</label>
              <input className="form-input" type="text" placeholder="e.g. Brand Commercial, Music Video..." />
            </div>
            <div className="form-group">
              <label className="form-label">Tell Us Your Vision</label>
              <textarea className="form-textarea" placeholder="Describe your project, goals, and budget..." />
            </div>
            <button className="btn-primary" style={{ marginTop: 8 }}>
              Send Message →
            </button>
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer>
        <div className="footer-logo">VISUAL STUDIO VIBE</div>
        <div className="footer-tagline">"Crafting the future of cinematic AI storytelling."</div>
        <div className="footer-line" />
        <div className="footer-copy">© 2025 Visual Studio Vibe · All rights reserved · Victor B.</div>
      </footer>
    </>
  );
}

