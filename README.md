[index.html](https://github.com/user-attachments/files/23230502/index.html)
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fati-T Designs | Interior & Architectural Studio</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@3.4.4/dist/tailwind.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
    .hero-bg { background: linear-gradient(to bottom right, #f8fafc, #e2e8f0); }
    .gold { color: #d4af37; }
  </style>
</head>
<body class="hero-bg text-gray-900">

  <!-- Header -->
  <header class="max-w-6xl mx-auto p-6 flex items-center justify-between">
    <div class="flex items-center gap-3">
      <div class="w-12 h-12 rounded-lg bg-gradient-to-br from-gray-800 to-gray-600 flex items-center justify-center text-white font-bold text-lg">FT</div>
      <div>
        <h1 class="text-2xl font-extrabold">Fati-T Designs</h1>
        <p class="text-sm text-gray-500">Interior & Architectural Studio</p>
      </div>
    </div>
    <nav class="space-x-6 hidden md:flex">
      <a href="#services" class="text-sm hover:underline">خدمات</a>
      <a href="#portfolio" class="text-sm hover:underline">نمونه‌کار</a>
      <a href="#contact" class="text-sm hover:underline">تماس</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-8 items-center py-20">
    <div>
      <h2 class="text-4xl md:text-5xl font-extrabold leading-tight">فضاهای مدرن و شیک برای خانه و دفتر شما</h2>
      <p class="mt-4 text-gray-600">من طراحی می‌کنم، رندر می‌سازم و پروژه‌ها را از کانسپت تا اجرا به بهترین شکل تحویل می‌دهم.</p>
      <div class="mt-6 flex gap-4">
        <a href="#contact" class="inline-block px-6 py-3 rounded-lg bg-gray-900 text-white font-medium shadow">شروع رایگان</a>
        <a href="#portfolio" class="inline-block px-6 py-3 rounded-lg border border-gray-900 text-gray-900 font-medium">نمونه‌کارها</a>
      </div>
    </div>
    <div class="flex items-center justify-center">
      <div class="w-full max-w-md bg-white rounded-2xl shadow-lg p-6">
        <img src="https://via.placeholder.com/600x360?text=Architectural+Render" alt="hero" class="rounded-lg w-full h-auto shadow-sm" />
        <div class="mt-4">
          <h3 class="font-semibold">پروژه اخیر</h3>
          <p class="text-sm text-gray-500">روند طراحی از کانسپت تا اجرای کامل.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Services -->
  <section id="services" class="max-w-6xl mx-auto px-6 py-12">
    <h3 class="text-2xl font-bold">خدمات</h3>
    <div class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
      <div class="p-6 bg-white rounded-xl shadow hover:shadow-xl transition">
        <h4 class="font-semibold">طراحی داخلی</h4>
        <p class="mt-2 text-sm text-gray-500">طراحی فضاهای مدرن و شیک مطابق سلیقه شما.</p>
      </div>
      <div class="p-6 bg-white rounded-xl shadow hover:shadow-xl transition">
        <h4 class="font-semibold">رندر معماری</h4>
        <p class="mt-2 text-sm text-gray-500">رندرهای واقع‌گرایانه از پروژه‌ها برای ارائه و بازاریابی.</p>
      </div>
      <div class="p-6 bg-white rounded-xl shadow hover:shadow-xl transition">
        <h4 class="font-semibold">مشاوره طراحی</h4>
        <p class="mt-2 text-sm text-gray-500">راهنمایی برای انتخاب بهترین سبک و چیدمان برای فضا.</p>
      </div>
    </div>
  </section>

  <!-- Portfolio -->
  <section id="portfolio" class="max-w-6xl mx-auto px-6 py-12">
    <h3 class="text-2xl font-bold">نمونه‌کارها</h3>
    <div class="mt-6 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <div class="bg-white rounded-lg shadow overflow-hidden">
        <img src="https://via.placeholder.com/600x360?text=Project+1" alt="project-1" class="w-full h-40 object-cover" />
        <div class="p-4">
          <h5 class="font-semibold">پروژه ۱</h5>
          <p class="text-sm text-gray-500 mt-2">طراحی داخلی مدرن یک خانه مسکونی.</p>
        </div>
      </div>
      <div class="bg-white rounded-lg shadow overflow-hidden">
        <img src="https://via.placeholder.com/600x360?text=Project+2" alt="project-2" class="w-full h-40 object-cover" />
        <div class="p-4">
          <h5 class="font-semibold">پروژه ۲</h5>
          <p class="text-sm text-gray-500 mt-2">رندر واقع‌گرایانه یک دفتر کاری مدرن.</p>
        </div>
      </div>
      <div class="bg-white rounded-lg shadow overflow-hidden">
        <img src="https://via.placeholder.com/600x360?text=Project+3" alt="project-3" class="w-full h-40 object-cover" />
        <div class="p-4">
          <h5 class="font-semibold">پروژه ۳</h5>
          <p class="text-sm text-gray-500 mt-2">چیدمان داخلی با رنگ‌بندی مدرن و مینیمال.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="max-w-6xl mx-auto px-6 py-12">
    <h3 class="text-2xl font-bold">تماس</h3>
    <div class="mt-6 max-w-2xl bg-white rounded-xl shadow p-6">
      <p class="text-sm text-gray-600">فرم زیر را پر کنید یا ایمیل بزنید: <span class="font-medium">you@example.com</span></p>
      <form class="mt-4 grid grid-cols-1 gap-3">
        <input class="border rounded-md p-3" placeholder="نام" />
        <input class="border rounded-md p-3" placeholder="ایمیل" />
        <textarea class="border rounded-md p-3" rows="4" placeholder="پیام شما"></textarea>
        <div class="flex gap-3">
          <button type="button" class="px-4 py-2 rounded-md bg-gray-900 text-white">ارسال</button>
          <button type="reset" class="px-4 py-2 rounded-md border">پاک کردن</button>
        </div>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="py-10 text-center text-sm text-gray-500">
    © <span id="year"></span> Fati-T Designs — طراحی و توسعه توسط Fati-T
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>

</body>
</html>
