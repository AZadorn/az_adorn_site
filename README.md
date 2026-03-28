# az_adorn_site
Az adorn luxury jewellery website 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AZ Adorn | Luxury Jewellery</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    html { scroll-behavior: smooth; }
  </style>
</head>
<body class="bg-white text-zinc-900">
  <header class="sticky top-0 z-50 bg-white/90 backdrop-blur border-b border-rose-100">
    <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <div class="text-2xl font-serif tracking-[0.2em] text-rose-600">AZ ADORN</div>
      <nav class="hidden md:flex gap-6 text-sm font-medium text-zinc-700">
        <a href="#home" class="hover:text-rose-600">Home</a>
        <a href="#shop" class="hover:text-rose-600">Shop</a>
        <a href="#new-arrivals" class="hover:text-rose-600">New Arrivals</a>
        <a href="#packaging" class="hover:text-rose-600">Gift Packaging</a>
        <a href="#about" class="hover:text-rose-600">About</a>
        <a href="#contact" class="hover:text-rose-600">Contact</a>
      </nav>
      <a href="https://wa.me/919238969705?text=Hello%20AZ%20Adorn%2C%20I%20want%20to%20place%20an%20order%20%E2%9C%A8" target="_blank" class="bg-rose-600 text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-rose-700 transition">WhatsApp Us</a>
    </div>
  </header>

  <section id="home" class="relative overflow-hidden">
    <div class="absolute inset-0 bg-gradient-to-br from-rose-50 via-white to-amber-50"></div>
    <div class="relative max-w-7xl mx-auto px-6 py-24 md:py-32 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <p class="uppercase tracking-[0.3em] text-xs text-rose-500 font-semibold mb-4">Luxury • Handmade • Timeless</p>
        <h1 class="text-5xl md:text-7xl font-serif leading-tight text-zinc-900">Adorn Every Moment With Elegance</h1>
        <p class="mt-6 text-lg text-zinc-600 max-w-xl">Premium jewellery curated with a soft feminine luxury touch. Discover statement pieces, gifting elegance, and timeless charm only at AZ Adorn.</p>
        <div class="mt-8 flex flex-wrap gap-4">
          <a href="#shop" class="bg-zinc-900 text-white px-6 py-3 rounded-full font-medium hover:bg-zinc-800 transition">Shop Collection</a>
          <a href="https://wa.me/919238969705?text=Hello%20AZ%20Adorn%2C%20I%20want%20to%20order%20a%20jewellery%20piece%20%E2%9C%A8" target="_blank" class="border border-zinc-300 px-6 py-3 rounded-full font-medium hover:border-rose-500 hover:text-rose-600 transition">Order on WhatsApp</a>
        </div>
      </div>
      <div class="grid grid-cols-2 gap-4">
        <div class="h-72 md:h-96 rounded-3xl bg-[linear-gradient(135deg,#fce7f3,#fde68a)] shadow-2xl"></div>
        <div class="h-72 md:h-96 rounded-3xl bg-[linear-gradient(135deg,#fff1f2,#fbcfe8)] shadow-2xl mt-10"></div>
      </div>
    </div>
  </section>

  <section id="shop" class="max-w-7xl mx-auto px-6 py-20">
    <div class="flex items-end justify-between mb-10">
      <div>
        <p class="text-sm uppercase tracking-[0.3em] text-rose-500 font-semibold">Shop By Collection</p>
        <h2 class="text-4xl font-serif mt-2">Signature Pieces</h2>
      </div>
    </div>
    <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <div class="rounded-3xl border border-rose-100 p-5 shadow-sm hover:shadow-xl transition"><div class="h-56 rounded-2xl bg-gradient-to-br from-rose-100 to-amber-100"></div><h3 class="mt-4 text-xl font-semibold">Rings</h3><p class="text-zinc-600 mt-2">Elegant statement rings for every mood.</p></div>
      <div class="rounded-3xl border border-rose-100 p-5 shadow-sm hover:shadow-xl transition"><div class="h-56 rounded-2xl bg-gradient-to-br from-amber-50 to-rose-100"></div><h3 class="mt-4 text-xl font-semibold">Bracelets</h3><p class="text-zinc-600 mt-2">Graceful wristwear with premium finishing.</p></div>
      <div class="rounded-3xl border border-rose-100 p-5 shadow-sm hover:shadow-xl transition"><div class="h-56 rounded-2xl bg-gradient-to-br from-rose-50 to-pink-100"></div><h3 class="mt-4 text-xl font-semibold">Necklaces</h3><p class="text-zinc-600 mt-2">Timeless pieces that elevate every outfit.</p></div>
      <div class="rounded-3xl border border-rose-100 p-5 shadow-sm hover:shadow-xl transition"><div class="h-56 rounded-2xl bg-gradient-to-br from-pink-50 to-amber-100"></div><h3 class="mt-4 text-xl font-semibold">Couple Jewellery</h3><p class="text-zinc-600 mt-2">Meaningful matching pieces for your special bond.</p></div>
    </div>
  </section>

  <section id="new-arrivals" class="bg-rose-50/60 py-20">
    <div class="max-w-7xl mx-auto px-6">
      <p class="text-sm uppercase tracking-[0.3em] text-rose-500 font-semibold">Fresh Drop</p>
      <h2 class="text-4xl font-serif mt-2 mb-10">New Arrivals</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-rose-100"><div class="h-72 rounded-2xl bg-gradient-to-br from-rose-100 to-white"></div><h3 class="mt-4 text-xl font-semibold">Blush Pearl Set</h3><p class="text-zinc-600 mt-2">Soft luxe finish for special occasions.</p></div>
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-rose-100"><div class="h-72 rounded-2xl bg-gradient-to-br from-amber-50 to-rose-100"></div><h3 class="mt-4 text-xl font-semibold">Golden Aura Chain</h3><p class="text-zinc-600 mt-2">Minimal, premium and effortlessly classy.</p></div>
        <div class="bg-white rounded-3xl p-5 shadow-sm border border-rose-100"><div class="h-72 rounded-2xl bg-gradient-to-br from-pink-100 to-white"></div><h3 class="mt-4 text-xl font-semibold">Forever Charm Bracelet</h3><p class="text-zinc-600 mt-2">A delicate touch of romance and elegance.</p></div>
      </div>
    </div>
  </section>

  <section id="packaging" class="max-w-7xl mx-auto px-6 py-20">
    <div class="grid md:grid-cols-2 gap-10 items-center">
      <div class="h-96 rounded-3xl bg-gradient-to-br from-rose-100 via-white to-amber-100 shadow-xl"></div>
      <div>
        <p class="text-sm uppercase tracking-[0.3em] text-rose-500 font-semibold">Luxury Experience</p>
        <h2 class="text-4xl font-serif mt-2">Gift Packaging Available</h2>
        <p class="mt-5 text-lg text-zinc-600">Every order can be wrapped with a premium gifting touch — perfect for birthdays, anniversaries, surprises and special moments. AZ Adorn makes every piece feel unforgettable.</p>
        <ul class="mt-6 space-y-3 text-zinc-700">
          <li>• Premium aesthetic wrapping</li>
          <li>• Customized note option</li>
          <li>• Perfect for PR packages & gifting</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="about" class="bg-zinc-900 text-white py-20">
    <div class="max-w-5xl mx-auto px-6 text-center">
      <p class="text-sm uppercase tracking-[0.3em] text-rose-300 font-semibold">About The Brand</p>
      <h2 class="text-4xl md:text-5xl font-serif mt-3">Where Luxury Meets Emotion</h2>
      <p class="mt-6 text-zinc-300 text-lg leading-relaxed">AZ Adorn is crafted for those who believe jewellery is more than an accessory — it is a feeling, a memory, and a personal statement. From elegant daily wear to thoughtful gifting, every piece is chosen to make you shine beautifully.</p>
    </div>
  </section>

  <section id="contact" class="max-w-7xl mx-auto px-6 py-20">
    <div class="rounded-3xl border border-rose-100 bg-rose-50/50 p-8 md:p-12 flex flex-col md:flex-row items-center justify-between gap-6">
      <div>
        <p class="text-sm uppercase tracking-[0.3em] text-rose-500 font-semibold">Contact AZ Adorn</p>
        <h2 class="text-3xl font-serif mt-2">Ready to place your order?</h2>
        <p class="mt-3 text-zinc-600">DM us on Instagram or connect directly on WhatsApp for quick orders & custom requests.</p>
      </div>
      <div class="flex flex-wrap gap-4">
        <a href="https://wa.me/919238969705?text=Hello%20AZ%20Adorn%2C%20I%20want%20to%20place%20an%20order%20%E2%9C%A8" target="_blank" class="bg-rose-600 text-white px-6 py-3 rounded-full font-semibold hover:bg-rose-700 transition">WhatsApp Now</a>
        <a href="https://instagram.com/az_.adorn" target="_blank" class="border border-zinc-300 px-6 py-3 rounded-full font-semibold hover:border-rose-500 hover:text-rose-600 transition">Instagram</a>
      </div>
    </div>
  </section>

  <footer class="border-t border-rose-100 py-8 px-6 text-center text-zinc-500 text-sm">
    © 2026 AZ Adorn • Luxury Jewellery • Made with elegance.
  </footer>
</body>
</html>
