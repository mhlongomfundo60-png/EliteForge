# EliteForge
An AI-powered worldbuilding and storytelling platform.
```react
import React, { useState, useEffect, useRef, useContext, createContext, useMemo, useCallback } from 'react';
import { 
  Play, Film, Users, Database, Globe, Settings, Plus, Trash2, Edit3, 
  Sparkles, Save, Eye, EyeOff, Volume2, VolumeX, Code, FolderOpen, 
  ChevronRight, ArrowRight, RefreshCw, Upload, Image as ImageIcon, 
  Check, AlertTriangle, HelpCircle, Layers, Compass, GitBranch, Key,
  Sliders, MessageSquare, Briefcase, Heart, BookOpen, UserPlus
} from 'lucide-react';

import { initializeApp } from 'firebase/app';
import { 
  getFirestore, doc, setDoc, getDoc, collection, query, 
  onSnapshot, updateDoc, deleteDoc, writeBatch 
} from 'firebase/firestore';
import { 
  getAuth, signInWithCustomToken, signInAnonymously, onAuthStateChanged 
} from 'firebase/auth';

// ==========================================
// 1. FIREBASE CONFIG & INITIALIZATION
// ==========================================
const appId = typeof __app_id !== 'undefined' ? __app_id : 'cinematic-rpg-studio';
let firebaseApp = null;
let db = null;
let auth = null;
let firebaseEnabled = false;

if (typeof __firebase_config !== 'undefined' && __firebase_config) {
  try {
    const firebaseConfig = JSON.parse(__firebase_config);
    firebaseApp = initializeApp(firebaseConfig);
    db = getFirestore(firebaseApp);
    auth = getAuth(firebaseApp);
    firebaseEnabled = true;
  } catch (e) {
    console.error("Firebase config failed to parse/initialize: ", e);
  }
}

// ==========================================
// 2. PROCEDURAL SOUND SYNTHESIZER
// ==========================================
class AtmosphericSynth {
  constructor() {
    this.ctx = null;
    this.masterGain = null;
    this.oscillators = [];
    this.filter = null;
    this.isPlaying = false;
    this.currentMood = 'ambient';
  }

  init() {
    if (this.ctx) return;
    try {
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      this.ctx = new AudioContextClass();
      this.masterGain = this.ctx.createGain();
      this.masterGain.gain.setValueAtTime(0.05, this.ctx.currentTime);

      this.filter = this.ctx.createBiquadFilter();
      this.filter.type = 'lowpass';
      this.filter.frequency.setValueAtTime(400, this.ctx.currentTime);
      this.filter.Q.setValueAtTime(1, this.ctx.currentTime);

      this.filter.connect(this.masterGain);
      this.masterGain.connect(this.ctx.destination);
    } catch (e) {
      console.warn("Web Audio API not supported", e);
    }
  }

  setVolume(vol) {
    if (!this.ctx) this.init();
    if (this.masterGain) {
      this.masterGain.gain.setValueAtTime(vol * 0.08, this.ctx.currentTime);
    }
  }

  playMood(mood) {
    this.init();
    if (!this.ctx) return;
    this.stop();
    this.isPlaying = true;
    this.currentMood = mood;

    const baseFreqs = {
      ambient: [110, 165, 220, 330],
      cyberpunk: [73, 110, 146, 220],
      eerie: [80, 123, 154, 210],
      melancholic: [98, 147, 196, 294],
      action: [60, 90, 120, 180]
    };

    const freqs = baseFreqs[mood] || baseFreqs.ambient;

    // Base Pad Drone
    freqs.forEach((freq, idx) => {
      const osc = this.ctx.createOscillator();
      const oscGain = this.ctx.createGain();
      
      osc.type = mood === 'cyberpunk' ? 'sawtooth' : 'triangle';
      osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
      
      // Fine detune
      osc.detune.setValueAtTime((idx - 1.5) * 8, this.ctx.currentTime);

      // Low frequency modulation for filter
      const lfo = this.ctx.createOscillator();
      const lfoGain = this.ctx.createGain();
      lfo.frequency.setValueAtTime(0.1 + idx * 0.05, this.ctx.currentTime);
      lfoGain.gain.setValueAtTime(100, this.ctx.currentTime);
      
      lfo.connect(lfoGain);
      lfoGain.connect(this.filter.frequency);
      
      // Warm Gain
      const targetGain = 0.25 / freqs.length;
      oscGain.gain.setValueAtTime(0, this.ctx.currentTime);
      oscGain.gain.linearRampToValueAtTime(targetGain, this.ctx.currentTime + 3);

      osc.connect(this.filter);
      osc.connect(oscGain);
      oscGain.connect(this.masterGain);

      lfo.start();
      osc.start();

      this.oscillators.push({ osc, lfo, oscGain });
    });

    // Special pulse sequencer for action/cyberpunk
    if (mood === 'cyberpunk' || mood === 'action') {
      this.sequencePulse(mood);
    }
  }

  sequencePulse(mood) {
    if (!this.isPlaying) return;
    const interval = mood === 'cyberpunk' ? 250 : 350;
    
    const playTick = () => {
      if (!this.isPlaying || (this.currentMood !== 'cyberpunk' && this.currentMood !== 'action')) return;
      
      try {
        const pulseOsc = this.ctx.createOscillator();
        const pulseGain = this.ctx.createGain();
        
        pulseOsc.type = 'square';
        const freqs = mood === 'cyberpunk' ? [110, 146, 165] : [60, 90, 120];
        const randomFreq = freqs[Math.floor(Math.random() * freqs.length)];
        
        pulseOsc.frequency.setValueAtTime(randomFreq, this.ctx.currentTime);
        
        pulseGain.gain.setValueAtTime(0.08, this.ctx.currentTime);
        pulseGain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 0.3);
        
        pulseOsc.connect(this.filter);
        pulseOsc.connect(pulseGain);
        pulseGain.connect(this.masterGain);
        
        pulseOsc.start();
        pulseOsc.stop(this.ctx.currentTime + 0.4);
      } catch (err) {}

      setTimeout(playTick, interval);
    };

    playTick();
  }

  playBeep(freq = 600, duration = 0.05) {
    this.init();
    if (!this.ctx) return;
    try {
      const osc = this.ctx.createOscillator();
      const gain = this.ctx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
      gain.gain.setValueAtTime(0.05, this.ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
      
      osc.connect(gain);
      gain.connect(this.ctx.destination);
      osc.start();
      osc.stop(this.ctx.currentTime + duration + 0.1);
    } catch (e) {}
  }

  stop() {
    this.oscillators.forEach(({ osc, lfo, oscGain }) => {
      try {
        osc.stop();
        lfo.stop();
      } catch (e) {}
    });
    this.oscillators = [];
    this.isPlaying = false;
  }
}

const globalSynth = new AtmosphericSynth();

// ==========================================
// 3. PREDEFINED CORE DEFAULT ASSETS & STATE
// ==========================================
const DEFAULT_ACTORS = {
  "actor_koren": {
    id: "actor_koren",
    name: "Koren",
    archetype: "Rogue Detective",
    appearance: {
      height: "185cm",
      hair: "Cyber-silver, messy",
      eyes: "Crimson neon glow",
      style: "Duster coat with high collar",
      colors: { skin: "#3b4252", hair: "#e5e9f0", accent: "#d08770" }
    },
    personality: "Sardonic, sharp-witted, deeply protective of truth.",
    fears: "Being forgotten, corrupt system overrides.",
    goals: "Find the root memory key of Sector 7.",
    relationships: { "actor_leda": "Deep respect tinged with deep skepticism" },
    memories: ["Survived the mainframe collapse of 2081"]
  },
  "actor_leda": {
    id: "actor_leda",
    name: "Leda",
    archetype: "Synthesized Oracle",
    appearance: {
      height: "172cm",
      hair: "Holographic teal, sleek cut",
      eyes: "Soft cyan light fields",
      style: "Monolithic clean robe, pulsing circuits",
      colors: { skin: "#4c566a", hair: "#88c0d0", accent: "#a3be8c" }
    },
    personality: "Pragmatic, detached, hyper-observant of destiny tracks.",
    fears: "Complete digital erasure, losing logic models.",
    goals: "Preserve the organic-synthetic synthesis database.",
    relationships: { "actor_koren": "Essential factor in probability equations" },
    memories: ["Witnessed the first autonomous organic merge"]
  }
};

const DEFAULT_NODES = {
  "node_start": {
    id: "node_start",
    title: "Sector 7 Gates",
    background: "https://images.unsplash.com/photo-1508739773434-c26b3d09e071?auto=format&fit=crop&w=1200&q=80",
    ambience: "cyberpunk",
    music: "cyberpunk",
    weather: "rain",
    camera: "panning",
    narration: "Acid rain bites into the dark chrome framework of Sector 7. The silence here is expensive.",
    dialogues: [
      {
        speaker: "actor_koren",
        text: "Always rains when a lead goes cold. Let's make this quick before my circuits rust.",
        emotion: "contemplative",
        shotType: "medium-close",
        focus: true
      },
      {
        speaker: "actor_leda",
        text: "Rust is the least of your concerns, Koren. The atmospheric readings indicate high-level security sweeps ahead.",
        emotion: "neutral",
        shotType: "medium-wide",
        focus: false
      }
    ],
    choices: [
      { text: "Bribe the gateway patrol", targetNodeId: "node_bribe", stateChanges: { credits: -150 } },
      { text: "Hack the automated mainframe override", targetNodeId: "node_hack", stateChanges: { system_alarm: 1 } }
    ]
  },
  "node_bribe": {
    id: "node_bribe",
    title: "The Patrol Shakedown",
    background: "https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=1200&q=80",
    ambience: "eerie",
    music: "ambient",
    weather: "fog",
    camera: "zoom-in",
    narration: "The guard counts the cold digital credits with slow, metallic fingers. He nods once.",
    dialogues: [
      {
        speaker: "actor_koren",
        text: "Clean transaction. Now open the heavy gate.",
        emotion: "happy",
        shotType: "close-up",
        focus: true
      }
    ],
    choices: [
      { text: "Enter Sector 7 Sub-level", targetNodeId: "node_start", stateChanges: {} }
    ]
  },
  "node_hack": {
    id: "node_hack",
    title: "Mainframe Intrusion",
    background: "https://images.unsplash.com/photo-1510511459019-5dda7724fd87?auto=format&fit=crop&w=1200&q=80",
    ambience: "action",
    music: "action",
    weather: "embers",
    camera: "shake",
    narration: "A high-pitched klaxon wails. Red alarm beams paint the wet asphalt in neon warning light.",
    dialogues: [
      {
        speaker: "actor_leda",
        text: "Warning: Grid security has tracked our intrusion vectors. We have twelve seconds.",
        emotion: "panicked",
        shotType: "extreme-close",
        focus: true
      }
    ],
    choices: [
      { text: "Escape back to perimeter", targetNodeId: "node_start", stateChanges: { health: -10 } }
    ]
  }
};

// ==========================================
// 4. THE MONOLITHIC DECOUPLED CONTEXT
// ==========================================
const StudioContext = createContext();

export function StudioProvider({ children }) {
  // Global App States
  const [user, setUser] = useState(null);
  const [activeTab, setActiveTab] = useState('board'); // board, theater, actors, assets, state, settings
  const [notifications, setNotifications] = useState([]);

  // Auth & Settings Store
  const [apiKey, setApiKey] = useState(() => localStorage.getItem("gemini_api_key") || "");
  const [customEndpoint, setCustomEndpoint] = useState(() => localStorage.getItem("gemini_endpoint") || "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent");

  // Screenplay Store (Normalized Nodes)
  const [nodes, setNodes] = useState(DEFAULT_NODES);
  const [activeNodeId, setActiveNodeId] = useState("node_start");

  // Actor Store
  const [actors, setActors] = useState(DEFAULT_ACTORS);

  // World State & Variables Store
  const [worldState, setWorldState] = useState({
    credits: 500,
    system_alarm: 0,
    health: 100,
    has_keycard: false
  });
  
  const [storyLogs, setStoryLogs] = useState(["Engine initialized. Sector 7 loaded successfully."]);

  // Audio Store
  const [audioVolume, setAudioVolume] = useState(0.5);
  const [isMuted, setIsMuted] = useState(true);

  // Add Notification helper
  const addNotification = useCallback((message, type = 'info') => {
    const id = Date.now();
    setNotifications(prev => [...prev, { id, message, type }]);
    setTimeout(() => {
      setNotifications(prev => prev.filter(n => n.id !== id));
    }, 4000);
  }, []);

  // Sync settings helper
  const updateSettings = (keyVal, endpointVal) => {
    setApiKey(keyVal);
    setCustomEndpoint(endpointVal);
    localStorage.setItem("gemini_api_key", keyVal);
    localStorage.setItem("gemini_endpoint", endpointVal);
    addNotification("AI Settings Updated", "success");
  };

  // Auth effect (RULE 3 Compliance)
  useEffect(() => {
    if (!firebaseEnabled) return;

    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Firebase Auth failed", err);
      }
    };

    initAuth();
    const unsubscribe = onAuthStateChanged(auth, (usr) => {
      setUser(usr);
      if (usr) {
        addNotification(`Connected Securely (UID: ${usr.uid.substring(0, 8)}...)`, "success");
      }
    });
    return () => unsubscribe();
  }, [addNotification]);

  // Sync database with Firestore on Node modification (RULE 1 & 2 Compliance)
  // Save each Node as its own independent document to avoid 50MB massive saves
  const saveNodeToCloud = useCallback(async (nodeId, nodeData) => {
    if (!firebaseEnabled || !user) return;
    try {
      // RULE 1 Strict Path: /artifacts/{appId}/public/data/{collectionName}
      const nodeRef = doc(db, 'artifacts', appId, 'public', 'data', 'nodes', nodeId);
      await setDoc(nodeRef, nodeData);
    } catch (e) {
      console.error("Error saving node granularly", e);
    }
  }, [user]);

  const updateNode = useCallback((nodeId, updatedFields) => {
    setNodes(prev => {
      const updated = {
        ...prev,
        [nodeId]: { ...prev[nodeId], ...updatedFields }
      };
      // Trigger background granular save
      saveNodeToCloud(nodeId, updated[nodeId]);
      return updated;
    });
  }, [saveNodeToCloud]);

  const createNode = useCallback((newId = "") => {
    const id = newId || `node_${Date.now()}`;
    const newNode = {
      id,
      title: "New Sector Node",
      background: "https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=1200&q=80",
      ambience: "ambient",
      music: "ambient",
      weather: "clear",
      camera: "zoom-out",
      narration: "A blank slate in the narrative engine. The atmospheric projectors wait for parameters.",
      dialogues: [],
      choices: []
    };
    setNodes(prev => {
      const updated = { ...prev, [id]: newNode };
      saveNodeToCloud(id, newNode);
      return updated;
    });
    addNotification(`Created screen node: ${id}`, "success");
    return id;
  }, [saveNodeToCloud, addNotification]);

  const deleteNode = useCallback((nodeId) => {
    if (Object.keys(nodes).length <= 1) {
      addNotification("Cannot delete the last remaining node.", "error");
      return;
    }
    setNodes(prev => {
      const copy = { ...prev };
      delete copy[nodeId];
      if (firebaseEnabled && user) {
        const nodeRef = doc(db, 'artifacts', appId, 'public', 'data', 'nodes', nodeId);
        deleteDoc(nodeRef).catch(e => console.error("Cloud delete node failed", e));
      }
      return copy;
    });
    if (activeNodeId === nodeId) {
      setActiveNodeId(Object.keys(nodes).filter(id => id !== nodeId)[0]);
    }
    addNotification(`Deleted node ${nodeId}`, "info");
  }, [nodes, activeNodeId, user, addNotification]);

  // Global Audio Controller triggers
  const setMusicVolume = (vol) => {
    setAudioVolume(vol);
    globalSynth.setVolume(isMuted ? 0 : vol);
  };

  const toggleMute = () => {
    const nextMute = !isMuted;
    setIsMuted(nextMute);
    globalSynth.setVolume(nextMute ? 0 : audioVolume);
    if (!nextMute) {
      globalSynth.playMood(nodes[activeNodeId]?.music || 'ambient');
    } else {
      globalSynth.stop();
    }
  };

  // Change nodes inside the engine simulation
  const transitionToNode = (targetNodeId, stateModifications = {}) => {
    if (!nodes[targetNodeId]) {
      addNotification(`Target node '${targetNodeId}' does not exist!`, "error");
      return;
    }
    
    // Apply state changes
    if (Object.keys(stateModifications).length > 0) {
      setWorldState(prev => {
        const next = { ...prev };
        Object.entries(stateModifications).forEach(([key, val]) => {
          if (typeof val === 'number') {
            next[key] = (next[key] || 0) + val;
          } else {
            next[key] = val;
          }
        });
        return next;
      });
    }

    setStoryLogs(prev => [...prev, `Action: Transitioned to [${nodes[targetNodeId].title}]`]);
    setActiveNodeId(targetNodeId);

    // Dynamic music mood change
    if (!isMuted) {
      globalSynth.playMood(nodes[targetNodeId].music || 'ambient');
    }
    globalSynth.playBeep(440, 0.08);
  };

  return (
    <StudioContext.Provider value={{
      user, activeTab, setActiveTab, notifications, addNotification,
      apiKey, setApiKey, customEndpoint, setCustomEndpoint, updateSettings,
      nodes, activeNodeId, setActiveNodeId, updateNode, createNode, deleteNode,
      actors, setActors, worldState, setWorldState, storyLogs, setStoryLogs,
      audioVolume, isMuted, setMusicVolume, toggleMute, transitionToNode
    }}>
      {children}
    </StudioContext.Provider>
  );
}

// Custom hook to access store
export function useStudio() {
  return useContext(StudioContext);
}

// ==========================================
// 5. WEATHER & EMOTIONAL ATMOSPHERE OVERLAY (Canvas)
// ==========================================
function ClimateSystem({ weatherType }) {
  const canvasRef = useRef(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    let animationFrameId;

    let width = canvas.width = canvas.parentElement.clientWidth;
    let height = canvas.height = canvas.parentElement.clientHeight;

    const handleResize = () => {
      if (!canvas) return;
      width = canvas.width = canvas.parentElement.clientWidth;
      height = canvas.height = canvas.parentElement.clientHeight;
    };
    window.addEventListener('resize', handleResize);

    const particles = [];
    const maxParticles = weatherType === 'heavy-storm' ? 300 : weatherType === 'rain' ? 120 : weatherType === 'embers' ? 60 : weatherType === 'fog' ? 20 : 0;

    for (let i = 0; i < maxParticles; i++) {
      particles.push({
        x: Math.random() * width,
        y: Math.random() * height,
        length: Math.random() * 20 + 10,
        speed: Math.random() * 8 + 4,
        angle: weatherType === 'heavy-storm' ? 15 : 4,
        size: Math.random() * 2 + 0.5,
        alpha: Math.random() * 0.5 + 0.1
      });
    }

    const draw = () => {
      ctx.clearRect(0, 0, width, height);

      if (weatherType === 'clear') return;

      if (weatherType === 'fog') {
        ctx.fillStyle = 'rgba(230, 240, 255, 0.06)';
        ctx.beginPath();
        ctx.arc(width/2, height/2, width * 0.7, 0, Math.PI * 2);
        ctx.fill();
        return;
      }

      particles.forEach(p => {
        ctx.beginPath();
        if (weatherType === 'rain' || weatherType === 'heavy-storm') {
          ctx.strokeStyle = `rgba(136, 192, 208, ${p.alpha})`;
          ctx.lineWidth = p.size;
          ctx.moveTo(p.x, p.y);
          ctx.lineTo(p.x + p.angle, p.y + p.length);
          ctx.stroke();

          p.y += p.speed;
          p.x += p.angle * 0.15;
          if (p.y > height) {
            p.y = -p.length;
            p.x = Math.random() * width;
          }
        } else if (weatherType === 'embers') {
          ctx.fillStyle = `rgba(208, 135, 112, ${p.alpha + 0.2})`;
          ctx.arc(p.x, p.y, p.size * 2, 0, Math.PI * 2);
          ctx.fill();

          p.y -= p.speed * 0.3;
          p.x += Math.sin(p.y * 0.05) * 1.5;
          if (p.y < 0) {
            p.y = height + 10;
            p.x = Math.random() * width;
          }
        }
      });

      animationFrameId = requestAnimationFrame(draw);
    };

    draw();

    return () => {
      cancelAnimationFrame(animationFrameId);
      window.removeEventListener('resize', handleResize);
    };
  }, [weatherType]);

  return <canvas ref={canvasRef} className="absolute inset-0 pointer-events-none z-10" />;
}

// ==========================================
// 6. ANIMATED SVG VECTOR ACTOR
// ==========================================
function ActorSilhouette({ actorId, emotion, scale = 1, focus = false }) {
  const { actors } = useStudio();
  const actor = actors[actorId];
  if (!actor) return null;

  const col = actor.appearance?.colors || { skin: "#3b4252", hair: "#e5e9f0", accent: "#81a1c1" };

  // Set mood facial curves
  let eyeScaleY = "1";
  let browAngle = "0";
  let mouthPath = "M 45 68 Q 50 68 55 68"; // Neutral

  if (emotion === 'happy') {
    mouthPath = "M 42 66 Q 50 75 58 66";
  } else if (emotion === 'sad') {
    mouthPath = "M 43 72 Q 50 63 57 72";
  } else if (emotion === 'angry') {
    browAngle = "15";
    mouthPath = "M 45 70 Q 50 65 55 70";
    eyeScaleY = "0.7";
  } else if (emotion === 'panicked') {
    eyeScaleY = "1.3";
    mouthPath = "M 45 70 Q 50 76 55 70";
  } else if (emotion === 'contemplative') {
    browAngle = "-5";
    mouthPath = "M 45 67 Q 50 69 55 67";
  }

  return (
    <div 
      className={`relative transition-all duration-1000 ease-in-out transform ${
        focus ? 'scale-105 saturate-125 translate-y-0 opacity-100 filter drop-shadow-[0_0_15px_rgba(129,161,193,0.35)]' : 'scale-95 saturate-75 translate-y-4 opacity-75'
      }`}
      style={{ transform: `scale(${scale})` }}
    >
      <svg 
        viewBox="0 0 100 180" 
        className="w-48 h-72 md:w-64 md:h-96 mx-auto drop-shadow-2xl"
      >
        <defs>
          {/* Subtle slow breathing anim */}
          <style>{`
            @keyframes breathe {
              0% { transform: translateY(0px) scale(1); }
              50% { transform: translateY(-2px) scale(1.008); }
              100% { transform: translateY(0px) scale(1); }
            }
            @keyframes blink {
              0%, 90%, 100% { transform: scaleY(1); }
              95% { transform: scaleY(0.1); }
            }
            .breathe-mesh {
              animation: breathe 4s ease-in-out infinite;
              transform-origin: bottom center;
            }
            .eye-blink {
              animation: blink 6s ease-in-out infinite;
              transform-origin: 50% 50px;
            }
          `}</style>
        </defs>

        <g className="breathe-mesh">
          {/* Neon backlighting panel */}
          <ellipse cx="50" cy="90" rx="35" ry="70" fill={col.accent} opacity="0.1" />

          {/* Torso/Clothing */}
          <path d="M 20 180 L 25 110 L 40 85 L 60 85 L 75 110 L 80 180 Z" fill={col.skin} />
          {/* Coat overlay */}
          <path d="M 22 180 L 28 105 L 45 88 L 50 115 L 40 180 Z" fill="#2e3440" />
          <path d="M 78 180 L 72 105 L 55 88 L 50 115 L 60 180 Z" fill="#2e3440" />
          
          {/* Neck */}
          <rect x="44" y="70" width="12" height="18" fill={col.skin} opacity="0.9"/>

          {/* Head base */}
          <ellipse cx="50" cy="55" rx="16" ry="20" fill={col.skin} />

          {/* Dynamic Interactive Eyes */}
          <g className="eye-blink">
            <ellipse cx="43" cy="50" rx="3" ry={3 * parseFloat(eyeScaleY)} fill={col.accent} />
            <ellipse cx="57" cy="50" rx="3" ry={3 * parseFloat(eyeScaleY)} fill={col.accent} />
          </g>

          {/* Dynamic Eyebrows */}
          <line 
            x1="38" y1={44} x2="47" y2={44 + parseFloat(browAngle)*0.3} 
            stroke="#2e3440" strokeWidth="2.5" strokeLinecap="round" 
          />
          <line 
            x1="62" y1={44} x2="53" y2={44 + parseFloat(browAngle)*0.3} 
            stroke="#2e3440" strokeWidth="2.5" strokeLinecap="round" 
          />

          {/* Dynamic Mouth */}
          <path d={mouthPath} stroke="#2e3440" strokeWidth="2" fill="none" strokeLinecap="round" />

          {/* Hair Mesh */}
          <path d="M 32 48 Q 30 20 50 18 Q 70 20 68 48 Q 63 35 50 35 Q 37 35 32 48 Z" fill={col.hair} />
          {/* Accent hair strands */}
          <path d="M 32 40 L 40 25 L 45 35 Z" fill={col.accent} opacity="0.6" />
        </g>
      </svg>
      <div className="text-center mt-2">
        <span className="px-3 py-1 text-xs font-mono rounded bg-slate-900 border border-slate-700 text-slate-300">
          {actor.name} ({emotion})
        </span>
      </div>
    </div>
  );
}

// ==========================================
// 7. CINEMATIC MULTI-SAVED PLAYBACK COMPONENT
// ==========================================
function CinematicTheater() {
  const { 
    nodes, activeNodeId, transitionToNode, worldState, storyLogs, isMuted, toggleMute 
  } = useStudio();
  
  const currentNode = nodes[activeNodeId] || Object.values(nodes)[0];
  const [dialogueIdx, setDialogueIdx] = useState(0);
  const [typedText, setTypedText] = useState("");
  
  const activeDialogue = currentNode.dialogues?.[dialogueIdx];

  // Soft typewriter simulator
  useEffect(() => {
    setTypedText("");
    if (!activeDialogue) return;
    
    let index = 0;
    const interval = setInterval(() => {
      setTypedText(prev => prev + activeDialogue.text.charAt(index));
      index++;
      if (index >= activeDialogue.text.length) {
        clearInterval(interval);
      }
    }, 20);

    return () => clearInterval(interval);
  }, [activeDialogue, dialogueIdx]);

  const handleNextDialogue = () => {
    if (currentNode.dialogues && dialogueIdx < currentNode.dialogues.length - 1) {
      setDialogueIdx(prev => prev + 1);
    }
  };

  const handlePrevDialogue = () => {
    if (dialogueIdx > 0) {
      setDialogueIdx(prev => prev - 1);
    }
  };

  const hasNextDialogue = currentNode.dialogues && dialogueIdx < currentNode.dialogues.length - 1;

  // Custom visual Ken burns zoom styles
  const getCameraClass = () => {
    switch (currentNode.camera) {
      case 'panning': return 'scale-110 translate-x-4 translate-y-2 duration-[10000ms]';
      case 'zoom-in': return 'scale-125 duration-[8000ms]';
      case 'zoom-out': return 'scale-100 duration-[8000ms] scale-115';
      case 'shake': return 'animate-bounce duration-300';
      default: return 'scale-105 duration-1000';
    }
  };

  return (
    <div className="relative w-full aspect-video rounded-xl overflow-hidden bg-black border border-slate-800 shadow-2xl flex flex-col justify-between">
      {/* Dynamic Climate overlay */}
      <ClimateSystem weatherType={currentNode.weather} />

      {/* Dynamic Background Panel */}
      <div className="absolute inset-0 z-0 overflow-hidden">
        <img 
          src={currentNode.background} 
          alt={currentNode.title}
          className={`w-full h-full object-cover filter brightness-[0.4] saturate-[0.8] transition-all transform ease-out ${getCameraClass()}`}
        />
        {/* Soft color grading overlay */}
        <div className="absolute inset-0 bg-gradient-to-t from-slate-950 via-transparent to-transparent opacity-80" />
      </div>

      {/* Top Bar Hud */}
      <div className="relative z-20 p-4 flex justify-between items-center bg-gradient-to-b from-slate-950 to-transparent">
        <div>
          <span className="text-xs uppercase tracking-wider text-emerald-400 font-mono">Location Field</span>
          <h2 className="text-xl font-extrabold text-white">{currentNode.title}</h2>
        </div>

        {/* Real-time World Status Indicators */}
        <div className="flex gap-4 items-center bg-slate-950/80 border border-slate-800/80 px-4 py-2 rounded-lg backdrop-blur-md">
          <div className="flex items-center gap-1.5 font-mono text-xs">
            <CoinsIcon className="w-4 h-4 text-yellow-400" />
            <span className="text-slate-200">{worldState.credits} Cr</span>
          </div>
          <div className="w-px h-4 bg-slate-800" />
          <div className="flex items-center gap-1.5 font-mono text-xs">
            <AlertTriangle className="w-4 h-4 text-rose-500" />
            <span className="text-slate-200">Alert: {worldState.system_alarm}</span>
          </div>
          <button 
            onClick={toggleMute} 
            className="p-1 rounded hover:bg-slate-800 text-slate-300 ml-2"
          >
            {isMuted ? <VolumeX className="w-4 h-4 text-rose-400" /> : <Volume2 className="w-4 h-4 text-emerald-400" />}
          </button>
        </div>
      </div>

      {/* Cinematic Stage Area */}
      <div className="relative z-10 flex-1 flex items-end justify-center px-8 pb-4">
        <div className="flex w-full justify-around items-end">
          {/* Render Active Actor dynamic silhouettes side-by-side */}
          {currentNode.dialogues && currentNode.dialogues.length > 0 ? (
            // Unique dialogue stage setup
            <>
              {currentNode.dialogues.map((dlg, index) => {
                const isFocused = dialogueIdx === index;
                // Render actor on stage if they speak
                return (
                  <ActorSilhouette 
                    key={index} 
                    actorId={dlg.speaker} 
                    emotion={dlg.emotion} 
                    scale={isFocused ? 1.05 : 0.85}
                    focus={isFocused}
                  />
                );
              })}
            </>
          ) : (
            <div className="text-slate-500 italic pb-8 text-sm">No characters on screen. Narrative projection is solo.</div>
          )}
        </div>
      </div>

      {/* Bottom Subtitle / Dialogues Console */}
      <div className="relative z-20 bg-gradient-to-t from-slate-950 via-slate-950/95 to-transparent pt-8 pb-6 px-6 border-t border-slate-900">
        
        {/* Playback progression controls */}
        {currentNode.dialogues && currentNode.dialogues.length > 0 ? (
          <div className="max-w-4xl mx-auto flex flex-col gap-3">
            <div className="flex justify-between items-center">
              <span className="text-xs tracking-widest uppercase text-emerald-400 font-bold font-mono">
                Sub-Unit Dialogue // {dialogueIdx + 1} of {currentNode.dialogues.length}
              </span>
              <div className="flex gap-2">
                <button 
                  onClick={handlePrevDialogue} 
                  disabled={dialogueIdx === 0}
                  className="px-2 py-1 bg-slate-900 border border-slate-800 rounded text-xs text-slate-300 disabled:opacity-40 hover:bg-slate-800"
                >
                  Prev
                </button>
                <button 
                  onClick={handleNextDialogue} 
                  disabled={!hasNextDialogue}
                  className="px-2 py-1 bg-emerald-950 border border-emerald-800 rounded text-xs text-emerald-300 disabled:opacity-40 hover:bg-emerald-900"
                >
                  Next
                </button>
              </div>
            </div>

            {/* Subtitle Dialogue Box */}
            <div className="min-h-[70px] bg-slate-950/40 p-3 rounded border border-slate-900">
              <p className="text-slate-300 font-medium text-base">
                <span className="text-emerald-400 font-bold uppercase mr-2">{activeDialogue?.speaker ? activeDialogue.speaker.replace("actor_", "") : "SYSTEM"}:</span>
                {typedText}
              </p>
            </div>
          </div>
        ) : (
          <div className="max-w-4xl mx-auto min-h-[70px] flex items-center justify-center border border-dashed border-slate-800 rounded p-4 mb-4">
            <p className="text-slate-400 font-mono text-sm text-center">
              [SYSTEM NARRATIVE OVERRIDE]: "{currentNode.narration}"
            </p>
          </div>
        )}

        {/* Choice Engine Selector (Renders after dialogue reaches end) */}
        {(!hasNextDialogue || !currentNode.dialogues?.length) && (
          <div className="max-w-4xl mx-auto mt-4 animate-fade-in">
            <div className="text-center text-xs text-emerald-500 font-mono mb-2 uppercase tracking-widest">
              --- Directorial Decision Pending ---
            </div>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-3">
              {currentNode.choices && currentNode.choices.length > 0 ? (
                currentNode.choices.map((choice, index) => (
                  <button
                    key={index}
                    onClick={() => transitionToNode(choice.targetNodeId, choice.stateChanges)}
                    className="flex items-center justify-between p-4 rounded-lg bg-gradient-to-r from-emerald-950/60 to-slate-950 border border-emerald-900/60 hover:border-emerald-500 text-slate-200 transition-all hover:-translate-y-0.5 shadow-md group"
                  >
                    <div className="flex items-center gap-3">
                      <span className="w-6 h-6 rounded-full bg-emerald-900 flex items-center justify-center font-mono text-xs font-bold text-emerald-300">
                        {index + 1}
                      </span>
                      <span className="font-semibold text-sm group-hover:text-emerald-400 text-left">{choice.text}</span>
                    </div>
                    <div className="flex items-center gap-2">
                      {choice.stateChanges && Object.entries(choice.stateChanges).map(([key, value]) => (
                        <span key={key} className="text-[10px] font-mono bg-slate-900 px-1.5 py-0.5 rounded text-slate-400">
                          {key} {value > 0 ? `+${value}` : value}
                        </span>
                      ))}
                      <ChevronRight className="w-4 h-4 text-emerald-500 group-hover:translate-x-1 transition-transform" />
                    </div>
                  </button>
                ))
              ) : (
                <div className="col-span-2 text-center py-2 text-rose-400 font-mono text-xs border border-dashed border-rose-950 rounded">
                  Dead end. No exit choices found for this screenplay segment.
                </div>
              )}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

// Helper Coin Icon
function CoinsIcon(props) {
  return (
    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" {...props}>
      <circle cx="8" cy="8" r="6" />
      <circle cx="18" cy="18" r="4" />
      <path d="M12 18a6 6 0 0 0-6-6" />
    </svg>
  );
}

// ==========================================
// 8. INTERACTIVE SCHEMATIC BRANCH VISUALIZER
// ==========================================
function NodeBranchVisualizer() {
  const { nodes, activeNodeId, setActiveNodeId, createNode } = useStudio();

  return (
    <div className="w-full bg-slate-950 border border-slate-900 rounded-xl p-6 relative overflow-hidden">
      <div className="flex justify-between items-center mb-6">
        <div>
          <h3 className="text-lg font-bold text-slate-100 flex items-center gap-2">
            <GitBranch className="w-5 h-5 text-emerald-400" /> Screenplay Story Branch Blueprint
          </h3>
          <p className="text-xs text-slate-400 mt-1">
            Visual map of narrative connection nodes. Click to inspect or jump directly.
          </p>
        </div>
        <button 
          onClick={() => createNode()} 
          className="flex items-center gap-2 px-3 py-1.5 bg-emerald-950 border border-emerald-800 hover:border-emerald-500 rounded text-xs font-mono text-emerald-300"
        >
          <Plus className="w-3.5 h-3.5" /> ADD NODE
        </button>
      </div>

      {/* Grid Matrix of active nodes */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4 relative z-20">
        {Object.values(nodes).map((node) => {
          const isActive = node.id === activeNodeId;
          return (
            <div 
              key={node.id}
              onClick={() => setActiveNodeId(node.id)}
              className={`p-4 rounded-xl border cursor-pointer transition-all ${
                isActive 
                  ? 'bg-gradient-to-br from-emerald-950/60 to-slate-900 border-emerald-500 shadow-lg shadow-emerald-950/30 ring-1 ring-emerald-500' 
                  : 'bg-slate-900/60 border-slate-800 hover:border-slate-700'
              }`}
            >
              <div className="flex justify-between items-start mb-2">
                <span className="text-[10px] uppercase tracking-wider text-slate-400 font-mono">
                  {node.id}
                </span>
                <span className={`w-2.5 h-2.5 rounded-full ${isActive ? 'bg-emerald-400' : 'bg-slate-700'}`} />
              </div>
              <h4 className="font-bold text-sm text-slate-100 mb-1">{node.title}</h4>
              <p className="text-xs text-slate-400 line-clamp-2 italic mb-3">
                "{node.narration || "Empty narrative content."}"
              </p>

              {/* Branch Connection Targets */}
              <div className="border-t border-slate-800/80 pt-2">
                <span className="text-[10px] font-mono text-slate-400 block mb-1">DECISIONS:</span>
                {node.choices && node.choices.length > 0 ? (
                  <div className="flex flex-wrap gap-1">
                    {node.choices.map((choice, cIdx) => (
                      <span 
                        key={cIdx} 
                        className="text-[10px] font-mono bg-slate-950 px-2 py-0.5 rounded text-emerald-300 border border-emerald-950"
                      >
                        → {choice.targetNodeId}
                      </span>
                    ))}
                  </div>
                ) : (
                  <span className="text-[10px] text-rose-400 italic font-mono">[TERMINAL NODE / DEAD END]</span>
                )}
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

// ==========================================
// 9. GEMINI PRO AI DIRECTORS & IMAGEN SYSTEM
// ==========================================
function AIStudioTerminal() {
  const { 
    apiKey, customEndpoint, nodes, activeNodeId, updateNode, addNotification, actors, worldState 
  } = useStudio();

  const [promptContext, setPromptContext] = useState("");
  const [isGenerating, setIsGenerating] = useState(false);
  const [promptTheme, setPromptTheme] = useState("Cyber-noir plot twist");

  const triggerGeminiScreenplay = async () => {
    if (!apiKey) {
      addNotification("Please configure your Gemini API Key in the Settings tab first.", "error");
      return;
    }

    setIsGenerating(true);
    addNotification("Summoning AI Creative Director...", "info");

    const activeNode = nodes[activeNodeId];
    
    // Construct rich system instruction prompt taking care of Weaknesses 4, 5, 6, 7
    const systemPrompt = `You are a cinematic RPG and visual novel director engine. 
Never contradict established canon. Maintain absolute narrative continuity.
Your response MUST be valid JSON matching the following structure:
{
  "title": "String",
  "background": "Unsplash absolute image URL or keep existing",
  "ambience": "ambient" | "cyberpunk" | "eerie" | "melancholic" | "action",
  "music": "ambient" | "cyberpunk" | "eerie" | "melancholic" | "action",
  "weather": "clear" | "rain" | "heavy-storm" | "embers" | "fog",
  "camera": "panning" | "zoom-in" | "zoom-out" | "shake",
  "narration": "Descriptive narrative backdrop",
  "dialogues": [
    {
      "speaker": "actor_koren" | "actor_leda",
      "text": "Dialogue text matching personality",
      "emotion": "neutral" | "happy" | "sad" | "angry" | "panicked" | "contemplative",
      "shotType": "establishing" | "medium-wide" | "medium-close" | "close-up" | "extreme-close"
    }
  ],
  "choices": [
    { "text": "Choice Action text", "targetNodeId": "valid node_id to link", "stateChanges": { "credits": -50 } }
  ]
}`;

    const currentScreenplayContext = {
      active_node: activeNode,
      all_character_profiles: actors,
      world_state_vars: worldState,
      director_direction: promptContext || promptTheme
    };

    // Retry engine with exponential backoff
    const callWithBackoff = async (retries = 5, delay = 1000) => {
      try {
        const response = await fetch(`${customEndpoint}?key=${apiKey}`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            contents: [{ parts: [{ text: JSON.stringify(currentScreenplayContext) }] }],
            systemInstruction: { parts: [{ text: systemPrompt }] },
            generationConfig: {
              responseMimeType: "application/json"
            }
          })
        });

        if (!response.ok) {
          throw new Error(`HTTP Error Status: ${response.status}`);
        }

        const data = await response.json();
        return data;
      } catch (err) {
        if (retries > 0) {
          await new Promise(res => setTimeout(res, delay));
          return callWithBackoff(retries - 1, delay * 2);
        }
        throw err;
      }
    };

    try {
      const result = await callWithBackoff();
      const rawText = result.candidates?.[0]?.content?.parts?.[0]?.text;
      const parsed = JSON.parse(rawText);

      updateNode(activeNodeId, {
        title: parsed.title || activeNode.title,
        background: parsed.background || activeNode.background,
        ambience: parsed.ambience || activeNode.ambience,
        music: parsed.music || activeNode.music,
        weather: parsed.weather || activeNode.weather,
        camera: parsed.camera || activeNode.camera,
        narration: parsed.narration || activeNode.narration,
        dialogues: parsed.dialogues || activeNode.dialogues,
        choices: parsed.choices || activeNode.choices
      });

      addNotification("Screenplay updated with AI Generated content!", "success");
    } catch (error) {
      console.error(error);
      addNotification("AI Generation failed. Check API key/endpoint structure.", "error");
    } finally {
      setIsGenerating(false);
    }
  };

  return (
    <div className="bg-slate-900 border border-slate-800 rounded-xl p-5 mt-4">
      <div className="flex items-center gap-2 mb-3">
        <Sparkles className="w-5 h-5 text-emerald-400" />
        <h4 className="font-bold text-slate-100 text-sm">Gemini AI Cinematic Director</h4>
      </div>
      <p className="text-xs text-slate-400 mb-4">
        Direct Gemini to generate branching dialogue, lighting changes, camera instructions, and consequences dynamically based on world context.
      </p>

      <div className="space-y-3">
        <div>
          <label className="text-[10px] font-mono text-slate-400 uppercase">Director Directions / Subplot Injector</label>
          <textarea
            value={promptContext}
            onChange={(e) => setPromptContext(e.target.value)}
            placeholder="e.g. Koren discovers a secret terminal. Introduce high-stakes security hack decision."
            className="w-full mt-1 bg-slate-950 border border-slate-800 rounded p-2.5 text-xs text-slate-200 font-mono focus:border-emerald-500 outline-none"
            rows={3}
          />
        </div>

        <div className="flex gap-2">
          {['Cyber-noir plot twist', 'Emotional revelation', 'Ambush & Combat sequence'].map(theme => (
            <button
              key={theme}
              onClick={() => setPromptContext(`Create a screenplay node with theme: ${theme}`)}
              className="px-2.5 py-1 bg-slate-950 border border-slate-800 rounded text-[10px] text-slate-400 hover:text-emerald-400 hover:border-emerald-950"
            >
              {theme}
            </button>
          ))}
        </div>

        <button
          onClick={triggerGeminiScreenplay}
          disabled={isGenerating}
          className="w-full mt-2 py-2 bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 rounded text-xs font-bold text-white font-mono flex items-center justify-center gap-2 disabled:opacity-50"
        >
          {isGenerating ? <RefreshCw className="w-4 h-4 animate-spin" /> : <Sparkles className="w-4 h-4" />}
          GENERATE CINEMATIC SCREENPLAY
        </button>
      </div>
    </div>
  );
}

// ==========================================
// 10. REAL-TIME ACTOR PROFILE STUDIO
// ==========================================
function ActorProfileStudio() {
  const { actors, setActors, addNotification } = useStudio();
  const [editingActorId, setEditingActorId] = useState("actor_koren");
  const actor = actors[editingActorId];

  const updateActorField = (field, value) => {
    setActors(prev => ({
      ...prev,
      [editingActorId]: {
        ...prev[editingActorId],
        [field]: value
      }
    }));
  };

  const updateActorAppearance = (subfield, value) => {
    setActors(prev => ({
      ...prev,
      [editingActorId]: {
        ...prev[editingActorId],
        appearance: {
          ...prev[editingActorId].appearance,
          [subfield]: value
        }
      }
    }));
  };

  const updateActorColor = (colorKey, hex) => {
    setActors(prev => ({
      ...prev,
      [editingActorId]: {
        ...prev[editingActorId],
        appearance: {
          ...prev[editingActorId].appearance,
          colors: {
            ...prev[editingActorId].appearance.colors,
            [colorKey]: hex
          }
        }
      }
    }));
  };

  return (
    <div className="bg-slate-950 border border-slate-900 rounded-xl p-6">
      <div className="flex justify-between items-center mb-6">
        <div>
          <h3 className="text-lg font-bold text-slate-100 flex items-center gap-2">
            <Users className="w-5 h-5 text-emerald-400" /> Dynamic Actor Database
          </h3>
          <p className="text-xs text-slate-400 mt-1">
            Build and edit complete cast profiles. Vectors will update styling and shapes in real-time.
          </p>
        </div>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-12 gap-6">
        {/* Left Side: Select Actor & Vector Avatar */}
        <div className="md:col-span-4 bg-slate-900/60 border border-slate-850 p-4 rounded-xl flex flex-col items-center">
          <div className="w-full flex gap-2 mb-4">
            {Object.keys(actors).map(id => (
              <button
                key={id}
                onClick={() => setEditingActorId(id)}
                className={`flex-1 py-1.5 rounded text-xs font-mono border ${
                  id === editingActorId ? 'bg-emerald-950 text-emerald-300 border-emerald-800' : 'bg-slate-950 text-slate-400 border-slate-800'
                }`}
              >
                {actors[id].name}
              </button>
            ))}
          </div>

          <div className="bg-slate-950 p-4 rounded-lg w-full border border-slate-900 flex justify-center">
            <ActorSilhouette actorId={editingActorId} emotion="contemplative" scale={1.1} focus={true} />
          </div>
        </div>

        {/* Right Side: Detailed Parameters (Weakness 5 Resolved) */}
        <div className="md:col-span-8 space-y-4">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Actor Codename</label>
              <input
                type="text"
                value={actor.name}
                onChange={(e) => updateActorField('name', e.target.value)}
                className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              />
            </div>
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Narrative Archetype</label>
              <input
                type="text"
                value={actor.archetype}
                onChange={(e) => updateActorField('archetype', e.target.value)}
                className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              />
            </div>
          </div>

          <div>
            <label className="text-[10px] font-mono text-slate-400 uppercase">Personality Matrix</label>
            <textarea
              value={actor.personality}
              onChange={(e) => updateActorField('personality', e.target.value)}
              className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              rows={2}
            />
          </div>

          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Core Goal</label>
              <input
                type="text"
                value={actor.goals}
                onChange={(e) => updateActorField('goals', e.target.value)}
                className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              />
            </div>
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Primary Fear</label>
              <input
                type="text"
                value={actor.fears}
                onChange={(e) => updateActorField('fears', e.target.value)}
                className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              />
            </div>
          </div>

          <div className="border-t border-slate-900 pt-4">
            <h4 className="text-xs font-mono font-bold text-slate-300 mb-3">Appearance Vector Config</h4>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Skin / Light tone</label>
                <div className="flex gap-2 items-center mt-1">
                  <input
                    type="color"
                    value={actor.appearance?.colors?.skin || "#3b4252"}
                    onChange={(e) => updateActorColor('skin', e.target.value)}
                    className="w-8 h-8 rounded border border-slate-800 bg-transparent cursor-pointer"
                  />
                  <span className="text-xs font-mono text-slate-400">{actor.appearance?.colors?.skin}</span>
                </div>
              </div>
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Hair Palette</label>
                <div className="flex gap-2 items-center mt-1">
                  <input
                    type="color"
                    value={actor.appearance?.colors?.hair || "#e5e9f0"}
                    onChange={(e) => updateActorColor('hair', e.target.value)}
                    className="w-8 h-8 rounded border border-slate-800 bg-transparent cursor-pointer"
                  />
                  <span className="text-xs font-mono text-slate-400">{actor.appearance?.colors?.hair}</span>
                </div>
              </div>
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Neon Accent Eye Color</label>
                <div className="flex gap-2 items-center mt-1">
                  <input
                    type="color"
                    value={actor.appearance?.colors?.accent || "#81a1c1"}
                    onChange={(e) => updateActorColor('accent', e.target.value)}
                    className="w-8 h-8 rounded border border-slate-800 bg-transparent cursor-pointer"
                  />
                  <span className="text-xs font-mono text-slate-400">{actor.appearance?.colors?.accent}</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  );
}

// ==========================================
// 11. CENTRALIZED ASSET DATABASE MANAGER
// ==========================================
function AssetDatabaseManager() {
  const { nodes, updateNode, addNotification } = useStudio();
  const [selectedBackground, setSelectedBackground] = useState("https://images.unsplash.com/photo-1508739773434-c26b3d09e071?auto=format&fit=crop&w=1200&q=80");

  const assetLibrary = [
    { name: "Sector Gate Dark", url: "https://images.unsplash.com/photo-1508739773434-c26b3d09e071?auto=format&fit=crop&w=1200&q=80" },
    { name: "Mainframe Terminal", url: "https://images.unsplash.com/photo-1510511459019-5dda7724fd87?auto=format&fit=crop&w=1200&q=80" },
    { name: "Neon Market Alleyway", url: "https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=1200&q=80" },
    { name: "Cyber Apartment Room", url: "https://images.unsplash.com/photo-1507679799987-c73779587ccf?auto=format&fit=crop&w=1200&q=80" }
  ];

  return (
    <div className="bg-slate-950 border border-slate-900 rounded-xl p-6">
      <div className="flex justify-between items-center mb-6">
        <div>
          <h3 className="text-lg font-bold text-slate-100 flex items-center gap-2">
            <Database className="w-5 h-5 text-emerald-400" /> Digital Asset Library
          </h3>
          <p className="text-xs text-slate-400 mt-1">
            Preloaded backdrop vectors and lighting projections for dynamic cinematic placement.
          </p>
        </div>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        {assetLibrary.map((asset, index) => (
          <div 
            key={index}
            onClick={() => {
              setSelectedBackground(asset.url);
              addNotification(`Selected asset: ${asset.name}`, "info");
            }}
            className={`p-2 rounded-lg border cursor-pointer transition-all ${
              selectedBackground === asset.url ? 'bg-slate-900 border-emerald-500' : 'bg-slate-900/40 border-slate-800 hover:border-slate-700'
            }`}
          >
            <div className="aspect-video w-full rounded overflow-hidden mb-2">
              <img src={asset.url} alt={asset.name} className="w-full h-full object-cover" />
            </div>
            <span className="text-xs font-mono font-bold text-slate-300">{asset.name}</span>
          </div>
        ))}
      </div>
    </div>
  );
}

// ==========================================
// 12. WORLD STATE STATE MATRIX BOARD
// ==========================================
function StateMatrixBoard() {
  const { worldState, setWorldState, storyLogs } = useStudio();

  const handleStateChange = (key, value) => {
    setWorldState(prev => ({ ...prev, [key]: value }));
  };

  return (
    <div className="bg-slate-950 border border-slate-900 rounded-xl p-6">
      <div className="flex justify-between items-center mb-6">
        <div>
          <h3 className="text-lg font-bold text-slate-100 flex items-center gap-2">
            <Globe className="w-5 h-5 text-emerald-400" /> World Simulation Matrix
          </h3>
          <p className="text-xs text-slate-400 mt-1">
            Real-time visual novel world state parameters, inventory, and logic flags.
          </p>
        </div>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        {/* World Vars Setup */}
        <div className="bg-slate-900/50 p-4 rounded-xl border border-slate-800">
          <h4 className="text-sm font-mono font-bold text-slate-200 mb-4 uppercase">Simulated Parameters</h4>
          <div className="space-y-4">
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Credits Core Wallet</label>
              <input
                type="number"
                value={worldState.credits}
                onChange={(e) => handleStateChange('credits', parseInt(e.target.value) || 0)}
                className="w-full mt-1 bg-slate-950 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none"
              />
            </div>
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Mainframe Security Alert Index</label>
              <input
                type="number"
                value={worldState.system_alarm}
                onChange={(e) => handleStateChange('system_alarm', parseInt(e.target.value) || 0)}
                className="w-full mt-1 bg-slate-950 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none"
              />
            </div>
          </div>
        </div>

        {/* Real-time Narrative Progression Event Logs */}
        <div className="bg-slate-900/50 p-4 rounded-xl border border-slate-800 flex flex-col h-[280px]">
          <h4 className="text-sm font-mono font-bold text-slate-200 mb-2 uppercase">Narrative Log Stream</h4>
          <div className="flex-1 bg-slate-950 p-3 rounded border border-slate-900 overflow-y-auto font-mono text-xs text-emerald-400 space-y-1.5">
            {storyLogs.map((log, index) => (
              <div key={index} className="border-b border-slate-900 pb-1">
                <span className="text-slate-500 mr-2">[{index}]</span>
                {log}
              </div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

// ==========================================
// 13. SETTINGS & AI CONFIG DASHBOARD
// ==========================================
function SettingsPanel() {
  const { apiKey, customEndpoint, updateSettings } = useStudio();
  const [localKey, setLocalKey] = useState(apiKey);
  const [localEndpoint, setLocalEndpoint] = useState(customEndpoint);

  const handleSave = () => {
    updateSettings(localKey, localEndpoint);
  };

  return (
    <div className="bg-slate-950 border border-slate-900 rounded-xl p-6 max-w-2xl mx-auto">
      <h3 className="text-lg font-bold text-slate-100 flex items-center gap-2 mb-2">
        <Settings className="w-5 h-5 text-emerald-400" /> AI Core Configuration Dashboard
      </h3>
      <p className="text-xs text-slate-400 mb-6">
        Configure the Gemini AI model parameters. Your key is stored securely in your local browser instance.
      </p>

      <div className="space-y-4">
        <div>
          <label className="text-[10px] font-mono text-slate-400 uppercase flex items-center gap-1">
            <Key className="w-3.5 h-3.5 text-emerald-400" /> Gemini API Key
          </label>
          <input
            type="password"
            value={localKey}
            onChange={(e) => setLocalKey(e.target.value)}
            placeholder="Paste your Gemini API key here..."
            className="w-full mt-1.5 bg-slate-900 border border-slate-800 rounded p-2.5 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
          />
        </div>

        <div>
          <label className="text-[10px] font-mono text-slate-400 uppercase">Gemini Endpoint Model URL</label>
          <input
            type="text"
            value={localEndpoint}
            onChange={(e) => setLocalEndpoint(e.target.value)}
            className="w-full mt-1.5 bg-slate-900 border border-slate-800 rounded p-2.5 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
          />
          <span className="text-[9px] font-mono text-slate-500 mt-1 block">
            Default endpoint: gemini-2.5-flash-preview-09-2025
          </span>
        </div>

        <button
          onClick={handleSave}
          className="w-full py-2 bg-emerald-950 border border-emerald-800 hover:border-emerald-500 rounded text-xs font-mono text-emerald-300 font-bold"
        >
          SAVE PARAMETERS TO CACHE
        </button>
      </div>
    </div>
  );
}

// ==========================================
// 14. DYNAMIC SCREENPLAY WORKSPACE WRAPPER
// ==========================================
function DirectorStudioBoard() {
  const { 
    nodes, activeNodeId, setActiveNodeId, updateNode, deleteNode, actors 
  } = useStudio();
  
  const currentNode = nodes[activeNodeId] || Object.values(nodes)[0];

  const handleDialogueFieldChange = (idx, field, value) => {
    const updatedDialogues = [...currentNode.dialogues];
    updatedDialogues[idx] = {
      ...updatedDialogues[idx],
      [field]: value
    };
    updateNode(activeNodeId, { dialogues: updatedDialogues });
  };

  const addDialogueLine = () => {
    const defaultSpeaker = Object.keys(actors)[0] || "";
    const updatedDialogues = [
      ...(currentNode.dialogues || []),
      { speaker: defaultSpeaker, text: "New narrative projection.", emotion: "neutral", shotType: "medium-wide", focus: false }
    ];
    updateNode(activeNodeId, { dialogues: updatedDialogues });
  };

  const deleteDialogueLine = (idx) => {
    const updatedDialogues = (currentNode.dialogues || []).filter((_, i) => i !== idx);
    updateNode(activeNodeId, { dialogues: updatedDialogues });
  };

  const handleChoiceFieldChange = (idx, field, value) => {
    const updatedChoices = [...currentNode.choices];
    updatedChoices[idx] = {
      ...updatedChoices[idx],
      [field]: value
    };
    updateNode(activeNodeId, { choices: updatedChoices });
  };

  const addChoiceNode = () => {
    const updatedChoices = [
      ...(currentNode.choices || []),
      { text: "Take action.", targetNodeId: "node_start", stateChanges: {} }
    ];
    updateNode(activeNodeId, { choices: updatedChoices });
  };

  const deleteChoiceNode = (idx) => {
    const updatedChoices = (currentNode.choices || []).filter((_, i) => i !== idx);
    updateNode(activeNodeId, { choices: updatedChoices });
  };

  return (
    <div className="grid grid-cols-1 md:grid-cols-12 gap-6">
      
      {/* Visual Director Map Top panel */}
      <div className="md:col-span-12">
        <NodeBranchVisualizer />
      </div>

      {/* Dynamic Screenplay Form fields Left Side */}
      <div className="md:col-span-6 space-y-4">
        <div className="bg-slate-950 border border-slate-900 rounded-xl p-6">
          <div className="flex justify-between items-center mb-4">
            <h3 className="text-md font-bold text-slate-100 flex items-center gap-2">
              <Edit3 className="w-4 h-4 text-emerald-400" /> Screenplay Parameters for Node: [{currentNode.id}]
            </h3>
            <button 
              onClick={() => deleteNode(currentNode.id)}
              className="p-1 hover:bg-rose-950 text-slate-500 hover:text-rose-400 rounded transition-colors"
            >
              <Trash2 className="w-4 h-4" />
            </button>
          </div>

          <div className="space-y-4">
            <div>
              <label className="text-[10px] font-mono text-slate-400 uppercase">Visual Scene Title</label>
              <input
                type="text"
                value={currentNode.title}
                onChange={(e) => updateNode(currentNode.id, { title: e.target.value })}
                className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
              />
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Backdrop Projection URL</label>
                <input
                  type="text"
                  value={currentNode.background}
                  onChange={(e) => updateNode(currentNode.id, { background: e.target.value })}
                  className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
                />
              </div>
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Ambient Climate Generator</label>
                <select
                  value={currentNode.weather}
                  onChange={(e) => updateNode(currentNode.id, { weather: e.target.value })}
                  className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
                >
                  <option value="clear">Clear Skies</option>
                  <option value="rain">Light Rain</option>
                  <option value="heavy-storm">Heavy Storm</option>
                  <option value="embers">Solar Embers</option>
                  <option value="fog">Thick Fog</option>
                </select>
              </div>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Music Theme Loop</label>
                <select
                  value={currentNode.music}
                  onChange={(e) => updateNode(currentNode.id, { music: e.target.value })}
                  className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
                >
                  <option value="ambient">Standard Drone</option>
                  <option value="cyberpunk">Cyber-saw Drone</option>
                  <option value="eerie">Eerie Chord Loop</option>
                  <option value="melancholic">Slow Melancholy Loop</option>
                  <option value="action">High-pulse Sequencer</option>
                </select>
              </div>
              <div>
                <label className="text-[10px] font-mono text-slate-400 uppercase">Camera Placement Directive</label>
                <select
                  value={currentNode.camera}
                  onChange={(e) => updateNode(currentNode.id, { camera: e.target.value })}
                  className="w-full mt-1 bg-slate-900 border border-slate-800 rounded p-2 text-xs text-slate-200 font-mono outline-none focus:border-emerald-500"
                >
                  <option value="panning">Ken Burns Pan</option>
                  <option value="zoom-in">Slow Dynamic Zoom-in</option>
                  <option value="zoom-out">Slow Dynamic Zoom-out</option>
                  <option value="shake">Direct Action Shake</option>
                </select>
              </div>
            </div>

            {/* dialogues editor */}
            <div className="border-t border-slate-900 pt-4">
              <div className="flex justify-between items-center mb-3">
                <span className="text-xs font-mono font-bold text-slate-300">Dialogue Blocks ({currentNode.dialogues?.length || 0})</span>
                <button
                  onClick={addDialogueLine}
                  className="flex items-center gap-1 px-2 py-1 bg-slate-900 border border-slate-800 text-slate-300 hover:text-emerald-400 rounded text-[10px] font-mono"
                >
                  <Plus className="w-3 h-3" /> ADD LINE
                </button>
              </div>

              <div className="space-y-4 max-h-[300px] overflow-y-auto pr-2">
                {currentNode.dialogues?.map((dlg, idx) => (
                  <div key={idx} className="p-3 rounded bg-slate-900/50 border border-slate-800 relative space-y-2">
                    <button
                      onClick={() => deleteDialogueLine(idx)}
                      className="absolute top-2 right-2 text-slate-600 hover:text-rose-400"
                    >
                      <Trash2 className="w-3.5 h-3.5" />
                    </button>

                    <div className="grid grid-cols-2 gap-2">
                      <div>
                        <label className="text-[9px] font-mono text-slate-500">SPEAKER</label>
                        <select
                          value={dlg.speaker}
                          onChange={(e) => handleDialogueFieldChange(idx, 'speaker', e.target.value)}
                          className="w-full mt-0.5 bg-slate-950 border border-slate-850 rounded p-1.5 text-[11px] text-slate-300 font-mono"
                        >
                          {Object.keys(actors).map(actId => (
                            <option key={actId} value={actId}>{actors[actId].name}</option>
                          ))}
                        </select>
                      </div>
                      <div>
                        <label className="text-[9px] font-mono text-slate-500">EMOTION & EXPRESSION</label>
                        <select
                          value={dlg.emotion}
                          onChange={(e) => handleDialogueFieldChange(idx, 'emotion', e.target.value)}
                          className="w-full mt-0.5 bg-slate-950 border border-slate-850 rounded p-1.5 text-[11px] text-slate-300 font-mono"
                        >
                          <option value="neutral">Neutral</option>
                          <option value="happy">Happy</option>
                          <option value="sad">Sad</option>
                          <option value="angry">Angry</option>
                          <option value="panicked">Panicked</option>
                          <option value="contemplative">Contemplative</option>
                        </select>
                      </div>
                    </div>

                    <div>
                      <label className="text-[9px] font-mono text-slate-500">SPEECH SUBTITLE TEXT</label>
                      <textarea
                        value={dlg.text}
                        onChange={(e) => handleDialogueFieldChange(idx, 'text', e.target.value)}
                        className="w-full mt-0.5 bg-slate-950 border border-slate-850 rounded p-1.5 text-[11px] text-slate-300 font-mono"
                        rows={2}
                      />
                    </div>
                  </div>
                ))}
              </div>
            </div>

            {/* Choice Decision targets list */}
            <div className="border-t border-slate-900 pt-4">
              <div className="flex justify-between items-center mb-3">
                <span className="text-xs font-mono font-bold text-slate-300">Choice Directives ({currentNode.choices?.length || 0})</span>
                <button
                  onClick={addChoiceNode}
                  className="flex items-center gap-1 px-2 py-1 bg-slate-900 border border-slate-800 text-slate-300 hover:text-emerald-400 rounded text-[10px] font-mono"
                >
                  <Plus className="w-3 h-3" /> ADD CHOICE
                </button>
              </div>

              <div className="space-y-3">
                {currentNode.choices?.map((choice, idx) => (
                  <div key={idx} className="p-3 bg-slate-900/40 rounded border border-slate-850 flex flex-col gap-2 relative">
                    <button
                      onClick={() => deleteChoiceNode(idx)}
                      className="absolute top-2 right-2 text-slate-600 hover:text-rose-400"
                    >
                      <Trash2 className="w-3.5 h-3.5" />
                    </button>

                    <div className="grid grid-cols-2 gap-2">
                      <div>
                        <label className="text-[9px] font-mono text-slate-500">DECISION BUTTON TEXT</label>
                        <input
                          type="text"
                          value={choice.text}
                          onChange={(e) => handleChoiceFieldChange(idx, 'text', e.target.value)}
                          className="w-full mt-0.5 bg-slate-950 border border-slate-850 rounded p-1.5 text-[11px] text-slate-300 font-mono"
                        />
                      </div>
                      <div>
                        <label className="text-[9px] font-mono text-slate-500">TARGET NODE ID</label>
                        <select
                          value={choice.targetNodeId}
                          onChange={(e) => handleChoiceFieldChange(idx, 'targetNodeId', e.target.value)}
                          className="w-full mt-0.5 bg-slate-950 border border-slate-850 rounded p-1.5 text-[11px] text-slate-300 font-mono"
                        >
                          {Object.keys(nodes).map(nodeId => (
                            <option key={nodeId} value={nodeId}>{nodeId}</option>
                          ))}
                        </select>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            </div>

          </div>
        </div>

        {/* AI Generator Terminal */}
        <AIStudioTerminal />
      </div>

      {/* Theater View Right Side */}
      <div className="md:col-span-6 space-y-4">
        <div className="bg-slate-950 border border-slate-900 rounded-xl p-4">
          <div className="flex justify-between items-center mb-4">
            <span className="text-xs uppercase font-mono tracking-wider text-slate-400">Cinematic Simulator Live Preview</span>
          </div>
          <CinematicTheater />
        </div>
      </div>

    </div>
  );
}

// ==========================================
// 15. MAIN ENGINE CONTAINER (App Shell)
// ==========================================
function MainStudioLayout() {
  const { activeTab, setActiveTab, notifications } = useStudio();

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 flex flex-col">
      {/* Dynamic Notifications System overlay */}
      <div className="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm pointer-events-none">
        {notifications.map(n => (
          <div 
            key={n.id}
            className={`p-3 rounded-lg border shadow-lg flex items-center gap-3 transition-all duration-300 transform translate-y-0 opacity-100 ${
              n.type === 'success' ? 'bg-emerald-950 border-emerald-800 text-emerald-300' :
              n.type === 'error' ? 'bg-rose-950 border-rose-800 text-rose-300' :
              'bg-slate-900 border-slate-800 text-slate-200'
            }`}
          >
            {n.type === 'success' ? <Check className="w-4 h-4 shrink-0" /> : <AlertTriangle className="w-4 h-4 shrink-0" />}
            <span className="text-xs font-mono font-medium">{n.message}</span>
          </div>
        ))}
      </div>

      {/* Navigation Topbar */}
      <header className="border-b border-slate-900 bg-slate-950 px-6 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
        <div className="flex items-center gap-3">
          <div className="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-500 flex items-center justify-center text-white shadow-lg">
            <Film className="w-5 h-5" />
          </div>
          <div>
            <h1 className="text-lg font-black tracking-wider text-slate-100 flex items-center gap-2">
              NEBULA CINEMATIC RPG STUDIO <span className="text-[10px] bg-emerald-950 border border-emerald-800 px-2 py-0.5 rounded text-emerald-300">v3.0 PRO</span>
            </h1>
            <p className="text-xs text-slate-400 font-mono">Normalized Decentralized Visual Novel Engine</p>
          </div>
        </div>

        {/* Global Tab Controller */}
        <nav className="flex items-center gap-1.5 bg-slate-900/60 p-1 rounded-xl border border-slate-850">
          {[
            { id: 'board', name: 'Director Studio', icon: Edit3 },
            { id: 'actors', name: 'Actor Vault', icon: Users },
            { id: 'assets', name: 'Digital Library', icon: Database },
            { id: 'state', name: 'State Matrix', icon: Globe },
            { id: 'settings', name: 'AI Config', icon: Settings }
          ].map(tab => {
            const Icon = tab.icon;
            return (
              <button
                key={tab.id}
                onClick={() => {
                  setActiveTab(tab.id);
                  globalSynth.playBeep(520, 0.05);
                }}
                className={`flex items-center gap-2 px-3 py-2 rounded-lg text-xs font-medium font-mono transition-all ${
                  activeTab === tab.id 
                    ? 'bg-emerald-950 border border-emerald-800/60 text-emerald-300' 
                    : 'text-slate-400 hover:text-slate-200'
                }`}
              >
                <Icon className="w-4 h-4" />
                <span className="hidden md:inline">{tab.name}</span>
              </button>
            );
          })}
        </nav>
      </header>

      {/* Main workspace panels renderer */}
      <main className="flex-1 p-6 md:p-8 max-w-7xl w-full mx-auto">
        {activeTab === 'board' && <DirectorStudioBoard />}
        {activeTab === 'actors' && <ActorProfileStudio />}
        {activeTab === 'assets' && <AssetDatabaseManager />}
        {activeTab === 'state' && <StateMatrixBoard />}
        {activeTab === 'settings' && <SettingsPanel />}
      </main>

      {/* Custom footer overlay */}
      <footer className="border-t border-slate-900 bg-slate-950/40 py-4 text-center text-[10px] font-mono text-slate-500">
        Nebula Framework © 2026 // Real-time procedural atmosphere synthesizer active.
      </footer>
    </div>
  );
}

export default function App() {
  return (
    <StudioProvider>
      <MainStudioLayout />
    </StudioProvider>
  );
}

```
