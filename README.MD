# Tugas Eksperimen 1: Persistence Test
- Cookies: masih ada -LocalStorage: masih ada -SessionStorage: hilang

# Eksperimen 2: Tab Isolation
- Berapa nilai counter di tab baru? 3 -Berapa nilai counter di tab lama? 5 Kesimpulan: SessionStorage adalah tab-isolated

# Eksperimen 3: Storage Size Comparison
quota yang tersedia untuk: - Cookies: 4 KB - LocalStorage: 5-10 MB - SessionStorage: 5-10 MB

# Eksperimen 4: Decision Quiz
Decision Helper:
# Skenario 1: User Theme Preference
LocalStorage
Alasan: Karena preferensi tema harus tetap tersimpan walaupun browser ditutup.
# Skenario 2: Multi-step Form (Wizard)
SessionStorage
Alasan: Karena data form cukup tersimpan selama tab masih dibuka, dan boleh hilang saat tab ditutup.
# Skenario 3: Session Authentication Token
Cookies (HttpOnly)
Alasan: Karena token harus aman dari XSS dan cookie HttpOnly tidak bisa diakses JavaScript serta otomatis terkirim ke server.

# Skenario 4: Shopping Cart (tanpa login)
LocalStorage
Alasan: Karena cart harus tetap ada walaupun browser ditutup dan tidak perlu dikirim ke server.

# Pertanyaan Refleksi 
1. Mengapa session token TIDAK boleh disimpan di LocalStorage? Session token tidak boleh disimpan di LocalStorage karena LocalStorage bisa diakses oleh JavaScript. Jika terjadi XSS, token bisa dicuri dan akun pengguna bisa diambil alih.
2. apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage? SessionStorage lebih cocok untuk multi-step form karena datanya hanya tersimpan selama tab masih terbuka dan tidak bercampur dengan tab lain (tab-isolated). Jadi aman untuk data sementara.
3. Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa? Untuk aplikasi todo list offline-first, saya memilih LocalStorage karena datanya harus tetap tersimpan walaupun browser ditutup, sehingga todo tidak hilang.

# Bonus: Buat summary 1 paragraf tentang kapan menggunakan masing-masing storage type...
-Cookies digunakan ketika data perlu ikut terkirim ke server pada setiap request (misalnya session ID) dan cocok untuk data kecil.
-LocalStorage digunakan ketika ingin menyimpan data yang bersifat permanen di browser, tetap ada walaupun browser ditutup (misalnya preferensi user atau data todo sederhana).
-SessionStorage digunakan untuk menyimpan data sementara yang hanya dibutuhkan selama tab masih terbuka dan tidak ingin bercampur dengan tab lain, seperti data multi-step form atau state sementara.