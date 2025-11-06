# My-choice
Dating app 
import React, { useState } from "react";

// Single-file React component for a 5-page modern, colorful dating app called "MyChoice".
// Tailwind CSS expected in the host project. Drop this component into a Create React App / Vite + React project.

export default function MyChoiceApp() {
  const [page, setPage] = useState("home");
  const [selectedProfile, setSelectedProfile] = useState(null);
  const [messages, setMessages] = useState({});

  const profiles = [
    { id: 1, name: "Ada", age: 24, bio: "Loves books, coffee & Lagos sunsets.", distance: "2 km" },
    { id: 2, name: "Tunde", age: 28, bio: "Foodie, runner, amateur photographer.", distance: "5 km" },
    { id: 3, name: "Rita", age: 23, bio: "Teacher. Plant parent. Karaoke queen.", distance: "3.1 km" },
    { id: 4, name: "Chike", age: 30, bio: "Tech nerd. Weekend hiker.", distance: "7 km" },
  ];

  function sendMessage(toId, text) {
    if (!text) return;
    setMessages((m) => {
      const conv = m[toId] ? [...m[toId]] : [];
      conv.push({ from: "me", text, time: new Date().toLocaleTimeString() });
      return { ...m, [toId]: conv };
    });
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-pink-50 via-purple-50 to-cyan-50 text-slate-900">
      <div className="max-w-5xl mx-auto p-6">
        <Header setPage={setPage} page={page} />

        <main className="mt-6">
          {page === "home" && <Home setPage={setPage} />}
          {page === "discover" && (
            <Discover
              profiles={profiles}
              onOpenProfile={(p) => {
                setSelectedProfile(p);
                setPage("profile");
              }}
            />
          )}
          {page === "matches" && <Matches profiles={profiles} onOpenProfile={(p)=>{setSelectedProfile(p); setPage('profile')}} />}
          {page === "messages" && <Messages profiles={profiles} messages={messages} sendMessage={sendMessage} />}
          {page === "profile" && selectedProfile && (
            <ProfileCard profile={selectedProfile} onMessage={() => setPage("messages")} />
          )}
        </main>

        <FooterNav page={page} setPage={setPage} />
      </div>
    </div>
  );
}

function Header({ setPage, page }) {
  return (
    <header className="flex items-center justify-between">
      <div className="flex items-center gap-3">
        <div className="w-12 h-12 rounded-full bg-gradient-to-tr from-pink-500 to-purple-500 flex items-center justify-center text-white font-bold">MC</div>
        <div>
          <h1 className="text-2xl font-extrabold">MyChoice</h1>
          <p className="text-sm text-slate-600">Find meaningful connections — modern, safe, colorful.</p>
        </div>
      </div>

      <nav className="flex items-center gap-4">
        <button className={`px-3 py-1 rounded-lg ${page==='home'?'bg-white shadow':'hover:bg-white/60'} text-sm`} onClick={()=>setPage('home')}>Home</button>
        <button className={`px-3 py-1 rounded-lg ${page==='discover'?'bg-white shadow':'hover:bg-white/60'} text-sm`} onClick={()=>setPage('discover')}>Discover</button>
        <button className={`px-3 py-1 rounded-lg ${page==='matches'?'bg-white shadow':'hover:bg-white/60'} text-sm`} onClick={()=>setPage('matches')}>Matches</button>
      </nav>
    </header>
  );
}

function Home({ setPage }) {
  return (
    <section className="bg-white/70 rounded-2xl p-6 shadow-lg backdrop-blur">
      <div className="grid md:grid-cols-2 gap-6 items-center">
        <div>
          <h2 className="text-3xl font-extrabold">Welcome to MyChoice</h2>
          <p className="mt-3 text-slate-700">A colorful, modern place to meet people nearby. Swipe, chat, and build real connections.</p>

          <div className="mt-6 flex gap-3">
            <button onClick={()=>setPage('discover')} className="px-5 py-2 rounded-xl bg-gradient-to-r from-pink-500 to-orange-400 text-white font-semibold shadow">Start Discovering</button>
            <button onClick={()=>setPage('matches')} className="px-5 py-2 rounded-xl border border-slate-200">View Matches</button>
          </div>
        </div>

        <div className="p-4 rounded-xl bg-gradient-to-br from-cyan-50 to-purple-50">
          <div className="flex gap-3">
            <SampleProfileCard name="Ada" age={24} bio="Loves books & coffee" distance="2 km"/>
            <SampleProfileCard name="Tunde" age={28} bio="Foodie & runner" distance="5 km"/>
          </div>
        </div>
      </div>
    </section>
  );
}

function Discover({ profiles, onOpenProfile }) {
  return (
    <section className="mt-6">
      <h3 className="text-xl font-bold mb-4">Discover</h3>
      <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
        {profiles.map(p => (
          <div key={p.id} className="bg-white rounded-2xl p-4 shadow hover:scale-[1.01] transition-transform">
            <div className="flex items-center gap-3">
              <div className="w-16 h-16 rounded-full bg-gradient-to-tr from-purple-400 to-pink-400 flex items-center justify-center text-white font-semibold text-lg">{p.name.charAt(0)}</div>
              <div>
                <div className="font-semibold">{p.name}, <span className="text-slate-500 font-normal">{p.age}</span></div>
                <div className="text-sm text-slate-500">{p.distance} • {p.bio}</div>
              </div>
            </div>

            <div className="mt-4 flex gap-3">
              <button onClick={() => onOpenProfile(p)} className="flex-1 py-2 rounded-lg bg-gradient-to-r from-pink-500 to-purple-500 text-white font-semibold">View</button>
              <button className="py-2 px-3 rounded-lg border">Like</button>
            </div>
          </div>
        ))}
      </div>
    </section>
  );
}

function Matches({ profiles, onOpenProfile }) {
  return (
    <section className="mt-6 bg-white/70 rounded-2xl p-6 shadow-lg">
      <h3 className="text-xl font-bold mb-4">Matches</h3>
      <div className="flex gap-4 overflow-x-auto py-2">
        {profiles.map(p => (
          <div key={p.id} className="min-w-[180px] bg-gradient-to-br from-pink-50 to-purple-50 p-3 rounded-xl shadow-sm">
            <div className="flex items-center gap-3">
              <div className="w-12 h-12 rounded-full bg-pink-400 text-white flex items-center justify-center">{p.name.charAt(0)}</div>
              <div>
                <div className="font-semibold">{p.name}</div>
                <div className="text-sm text-slate-500">{p.age} • {p.distance}</div>
              </div>
            </div>
            <div className="mt-3 flex gap-2">
              <button onClick={()=>onOpenProfile(p)} className="flex-1 py-2 rounded-lg bg-white font-semibold">Open</button>
              <button className="py-2 px-3 rounded-lg border">Message</button>
            </div>
          </div>
        ))}
      </div>
    </section>
  );
}

function Messages({ profiles, messages, sendMessage }) {
  const [toId, setToId] = useState(profiles[0]?.id || null);
  const [text, setText] = useState("");

  return (
    <section className="mt-6 grid md:grid-cols-3 gap-4">
      <div className="md:col-span-1 bg-white rounded-xl p-4 shadow">
        <h4 className="font-bold mb-3">Conversations</h4>
        <div className="flex flex-col gap-2">
          {profiles.map(p => (
            <button key={p.id} onClick={()=>setToId(p.id)} className={`text-left p-2 rounded-lg ${toId===p.id?'bg-pink-50':''}`}>
              <div className="font-semibold">{p.name}</div>
              <div className="text-sm text-slate-500">{p.bio}</div>
            </button>
          ))}
        </div>
      </div>

      <div className="md:col-span-2 bg-white rounded-xl p-4 shadow flex flex-col">
        <div className="flex-1 overflow-y-auto mb-3">
          <h4 className="font-bold">Chat with {profiles.find(p=>p.id===toId)?.name}</h4>
          <div className="mt-3 flex flex-col gap-2">
            {(messages[toId] || []).map((m,i)=> (
              <div key={i} className={`p-2 rounded-lg max-w-[70%] ${m.from==='me'?'self-end bg-pink-50':'self-start bg-slate-100'}`}>
                <div className="text-sm">{m.text}</div>
                <div className="text-xs text-slate-400 mt-1">{m.time}</div>
              </div>
            ))}
          </div>
        </div>

        <div className="flex gap-2">
          <input value={text} onChange={(e)=>setText(e.target.value)} className="flex-1 p-2 rounded-lg border" placeholder="Write a message..." />
          <button onClick={()=>{ sendMessage(toId, text); setText(""); }} className="px-4 py-2 rounded-lg bg-gradient-to-r from-purple-500 to-pink-500 text-white">Send</button>
        </div>
      </div>
    </section>
  );
}

function ProfileCard({ profile, onMessage }) {
  return (
    <section className="mt-6 bg-white rounded-2xl p-6 shadow-lg">
      <div className="flex gap-6 items-center">
        <div className="w-28 h-28 rounded-2xl bg-gradient-to-tr from-purple-400 to-pink-400 flex items-center justify-center text-white text-3xl font-bold">{profile.name.charAt(0)}</div>
        <div>
          <div className="text-2xl font-extrabold">{profile.name}, <span className="font-medium text-slate-600">{profile.age}</span></div>
          <div className="mt-2 text-slate-700">{profile.bio}</div>
          <div className="mt-4 flex gap-3">
            <button onClick={onMessage} className="px-4 py-2 rounded-xl bg-gradient-to-r from-indigo-500 to-violet-500 text-white font-semibold">Message</button>
            <button className="px-4 py-2 rounded-xl border">Save</button>
          </div>
        </div>
      </div>
    </section>
  );
}

function SampleProfileCard({ name, age, bio, distance }) {
  return (
    <div className="bg-white p-3 rounded-xl shadow flex-1">
      <div className="flex items-center gap-3">
        <div className="w-12 h-12 rounded-full bg-gradient-to-tr from-pink-400 to-orange-400 text-white flex items-center justify-center">{name.charAt(0)}</div>
        <div>
          <div className="font-semibold">{name}, {age}</div>
          <div className="text-sm text-slate-500">{distance} • {bio}</div>
        </div>
      </div>
    </div>
  );
}

function FooterNav({ page, setPage }) {
  return (
    <nav className="fixed bottom-6 left-0 right-0 max-w-5xl mx-auto px-6 flex justify-between items-center">
      <div className="w-full bg-white/90 rounded-2xl shadow-lg p-3 flex justify-around">
        <button onClick={()=>setPage('home')} className={`flex flex-col items-center text-xs ${page==='home'?'font-bold':''}`}>
          <span>🏠</span>
          <span>Home</span>
        </button>
        <button onClick={()=>setPage('discover')} className={`flex flex-col items-center text-xs ${page==='discover'?'font-bold':''}`}>
          <span>🔎</span>
          <span>Discover</span>
        </button>
        <button onClick={()=>setPage('matches')} className={`flex flex-col items-center text-xs ${page==='matches'?'font-bold':''}`}>
          <span>💞</span>
          <span>Matches</span>
        </button>
        <button onClick={()=>setPage('messages')} className={`flex flex-col items-center text-xs ${page==='messages'?'font-bold':''}`}>
          <span>💬</span>
          <span>Messages</span>
        </button>
        <button onClick={()=>setPage('profile')} className={`flex flex-col items-center text-xs ${page==='profile'?'font-bold':''}`}>
          <span>👤</span>
          <span>Profile</span>
        </button>
      </div>
    </nav>
  );
}

// End of file
