# sasana-pemula
memudahkan atlet pemula untuk berlatih di rumah teknik muay thai
const CACHE_NAME = 'sasana-pemula-v1';
const ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './icon.svg'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS))
  );
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => {
      return cached || fetch(event.request).catch(() => caches.match('./index.html'));
    })
  );
});<img width="150" height="150" alt="icon" src="https://github.com/user-attachments/assets/f5284d9b-08ec-4e86-96b8-a06c0f9000b7" />
{
  "name": "Sasana Pemula: Latihan Muay Thai",
  "short_name": "Sasana Pemula",
  "description": "Aplikasi latihan Muay Thai untuk pemula: teknik dasar, timer ronde dengan bel, program 4 minggu, dan panduan keselamatan.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0d1730",
  "theme_color": "#12408f",
  "lang": "id",
  "icons": [
    {
      "src": "icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
