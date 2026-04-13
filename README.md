export default function TrainerPage() {
  return (
    <div className="bg-[#0d0f14] text-white font-sans">

      {/* NAV */}
      <nav className="fixed top-0 left-0 right-0 z-50 flex justify-between items-center px-6 py-4 bg-black/70 backdrop-blur">
        <div className="font-bold text-lg">
          VP<span className="text-orange-500">.</span>
        </div>
        <a href="#booking" className="bg-orange-500 px-5 py-2 text-sm font-bold uppercase">
          Rezervovat
        </a>
      </nav>

      {/* HERO */}
      <section className="min-h-screen flex items-center px-6">
        <div>
          <p className="text-orange-400 mb-4">📍 Winning Fitness Praha</p>

          <h1 className="text-5xl md:text-7xl font-extrabold leading-tight">
            VOJTĚCH <br />
            <span className="text-orange-500">PROKEŠ</span> <br />
            <span className="text-gray-500">TRENÉR</span>
          </h1>

          <p className="mt-6 text-gray-400 max-w-md">
            Osobní & online trenér. Individuální přístup a výsledky, které opravdu vidíš.
          </p>

          <div className="mt-8 flex gap-4">
            <a href="#booking" className="bg-orange-500 px-6 py-3 font-bold">
              Začít
            </a>
            <a href="#services" className="text-gray-400">
              Služby →
            </a>
          </div>
        </div>
      </section>

      {/* ABOUT */}
      <section id="about" className="px-6 py-20 bg-[#13161e]">
        <h2 className="text-4xl font-bold mb-6">
          TVŮJ TRENÉR <span className="text-orange-500">NA CESTĚ</span>
        </h2>

        <p className="text-gray-400 max-w-xl">
          Jsem Vojtěch Prokeš, certifikovaný trenér. Každý klient dostane plán přesně na míru.
        </p>
      </section>

      {/* SERVICES */}
      <section id="services" className="px-6 py-20">
        <h2 className="text-4xl font-bold mb-10">SLUŽBY</h2>

        <div className="grid md:grid-cols-3 gap-6">
          <div className="bg-[#181c27] p-6">
            <h3 className="text-xl font-bold mb-2">Osobní trénink</h3>
            <p className="text-gray-400">1 na 1 ve fitku</p>
            <p className="text-orange-500 mt-4 font-bold">800 Kč</p>
          </div>

          <div className="bg-[#181c27] p-6">
            <h3 className="text-xl font-bold mb-2">Online coaching</h3>
            <p className="text-gray-400">Kompletní vedení</p>
            <p className="text-orange-500 mt-4 font-bold">2500 Kč</p>
          </div>

          <div className="bg-[#181c27] p-6">
            <h3 className="text-xl font-bold mb-2">Tréninkový plán</h3>
            <p className="text-gray-400">Na míru</p>
            <p className="text-orange-500 mt-4 font-bold">1200 Kč</p>
          </div>
        </div>
      </section>

      {/* PROCESS */}
      <section className="px-6 py-20 bg-[#13161e]">
        <h2 className="text-4xl font-bold mb-10">
          4 KROKY <span className="text-orange-500">K VÝSLEDKŮM</span>
        </h2>

        <div className="grid md:grid-cols-4 gap-6">
          <div>Kontakt</div>
          <div>Analýza</div>
          <div>Plán</div>
          <div>Trénink</div>
        </div>
      </section>

      {/* BOOKING */}
      <section id="booking" className="px-6 py-20">
        <h2 className="text-4xl font-bold mb-6">
          ZAČNI <span className="text-orange-500">DNES</span>
        </h2>

        <form className="max-w-xl flex flex-col gap-4">
          <input placeholder="Jméno" className="p-3 bg-black border border-gray-700" />
          <input placeholder="Email" className="p-3 bg-black border border-gray-700" />
          <textarea placeholder="Tvůj cíl..." className="p-3 bg-black border border-gray-700" />

          <button className="bg-orange-500 py-3 font-bold">
            Odeslat
          </button>
        </form>
      </section>

      {/* FOOTER */}
      <footer className="px-6 py-10 bg-[#13161e] text-gray-400 text-sm">
        © 2025 Vojtěch Prokeš
      </footer>

    </div>
  )
}# Vojt-ch-Proke-
