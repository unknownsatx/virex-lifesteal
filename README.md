export default function VirexLifestealWebsite() {
  return (
    <div className="min-h-screen bg-black text-white font-sans overflow-x-hidden">
      {/* HERO */}
      <section className="relative min-h-screen flex flex-col items-center justify-center text-center px-6 bg-gradient-to-b from-red-950 via-black to-orange-950">
        <div className="absolute inset-0 opacity-20 bg-[radial-gradient(circle_at_center,rgba(255,80,0,0.4),transparent_60%)]" />

        <div className="relative z-10 max-w-4xl">
          <h1 className="text-6xl md:text-8xl font-black tracking-tight bg-gradient-to-r from-red-500 via-orange-400 to-yellow-300 bg-clip-text text-transparent drop-shadow-lg">
            VIREX
          </h1>

          <p className="mt-4 text-2xl md:text-3xl font-semibold text-orange-200">
            Lifesteal • Mace SMP
          </p>

          <p className="mt-6 text-zinc-300 max-w-2xl mx-auto text-lg leading-relaxed">
            Fight, raid, survive, and dominate the ultimate lifesteal experience.
            Custom mace abilities, intense PvP, active events, and nonstop action.
          </p>

          <div className="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
            <button className="px-8 py-4 rounded-2xl bg-gradient-to-r from-red-600 to-orange-500 hover:scale-105 transition-all font-bold shadow-2xl shadow-red-700/40">
              PLAY.VIREXLIFESTEAL.COM
            </button>

            <button className="px-8 py-4 rounded-2xl border border-orange-400 hover:bg-orange-500/10 transition-all font-semibold">
              JOIN DISCORD
            </button>
          </div>
        </div>
      </section>

      {/* FEATURES */}
      <section className="py-24 px-6 bg-zinc-950">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-4xl font-black text-center mb-16">
            WHY PLAY VIREX?
          </h2>

          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {[
              {
                title: 'CUSTOM MACE COMBAT',
                desc: 'Unique mace abilities, powerful PvP mechanics, and crazy fights.',
              },
              {
                title: 'LIFESTEAL SYSTEM',
                desc: 'Kill players to steal hearts and become stronger than everyone else.',
              },
              {
                title: 'ACTIVE COMMUNITY',
                desc: 'Frequent events, giveaways, clans, and competitive gameplay.',
              },
            ].map((feature, i) => (
              <div
                key={i}
                className="rounded-3xl border border-zinc-800 bg-zinc-900/60 p-8 hover:border-orange-500 transition-all hover:-translate-y-1"
              >
                <div className="h-2 w-16 rounded-full bg-gradient-to-r from-red-500 to-yellow-400 mb-6" />

                <h3 className="text-2xl font-bold mb-4 text-orange-300">
                  {feature.title}
                </h3>

                <p className="text-zinc-400 leading-relaxed">
                  {feature.desc}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* STORE */}
      <section className="py-24 px-6 bg-gradient-to-b from-black to-red-950/40">
        <div className="max-w-6xl mx-auto text-center">
          <h2 className="text-5xl font-black mb-6 bg-gradient-to-r from-red-500 to-yellow-300 bg-clip-text text-transparent">
            SERVER STORE
          </h2>

          <p className="text-zinc-400 max-w-2xl mx-auto mb-14">
            Support the server and unlock powerful cosmetics, crates, tags, and ranks.
          </p>

          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            {[
              {
                name: 'BLAZE RANK',
                price: '$4.99',
              },
              {
                name: 'INFERNO RANK',
                price: '$9.99',
              },
              {
                name: 'TITAN RANK',
                price: '$19.99',
              },
            ].map((rank, i) => (
              <div
                key={i}
                className="rounded-3xl bg-zinc-900 border border-orange-500/30 p-8 hover:scale-105 transition-all"
              >
                <h3 className="text-3xl font-black text-orange-300 mb-4">
                  {rank.name}
                </h3>

                <p className="text-5xl font-black mb-8">{rank.price}</p>

                <button className="w-full py-4 rounded-2xl bg-gradient-to-r from-red-600 to-orange-500 font-bold hover:brightness-110 transition-all">
                  BUY NOW
                </button>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* RULES */}
      <section className="py-24 px-6 bg-zinc-950">
        <div className="max-w-4xl mx-auto">
          <h2 className="text-5xl font-black text-center mb-14">
            SERVER RULES
          </h2>

          <div className="space-y-6">
            {[
              'No cheating or hacked clients.',
              'No exploiting bugs or dupes.',
              'No hate speech or excessive toxicity.',
              'Use common sense and respect staff decisions.',
            ].map((rule, i) => (
              <div
                key={i}
                className="rounded-2xl bg-zinc-900 border border-zinc-800 p-6 flex items-center gap-5"
              >
                <div className="h-4 w-4 rounded-full bg-gradient-to-r from-red-500 to-yellow-400" />

                <p className="text-lg text-zinc-300">{rule}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="border-t border-zinc-800 bg-black py-10 px-6 text-center text-zinc-500">
        <p className="text-lg font-semibold text-orange-300 mb-2">
          play.virexlifesteal.com
        </p>

        <p>
          © 2026 Virex Lifesteal. Not affiliated with Mojang or Minecraft.
        </p>
      </footer>
    </div>
  )
}
