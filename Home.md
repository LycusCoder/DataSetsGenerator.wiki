
```markdown
# 📚 Wiki AI Dataset Generator Pro

## Daftar Isi
1. [Pengenalan](#pengenalan)
2. [Persyaratan Sistem](#persyaratan-sistem)
3. [Instalasi](#instalasi)
4. [Penggunaan Dasar](#penggunaan-dasar)
5. [Fitur Lanjutan](#fitur-lanjutan)
6. [Struktur Dataset](#struktur-dataset)
7. [Troubleshooting](#troubleshooting)
8. [Kontribusi](#kontribusi)

---

## Pengenalan
AI Dataset Generator Pro adalah alat generasi dataset berbasis AI dengan fitur:
- Pembuatan dataset otomatis menggunakan model `qwen2.5:1.5b`
- 4+ template dataset khusus (Laravel, Chat, Self-Learning, Custom)
- Antarmuka GUI berbasis PyQt6
- Sistem deduplikasi cerdas dengan threshold kontrol

![Antarmuka GUI](assets/gui_screenshot.png)

---

## Persyaratan Sistem
```diff
+ Python 3.8+ (64-bit recommended)
+ Server Ollama v0.2.0+ (berjalan di localhost:11434)
+ Dependencies:
  - PyQt6==6.8.1
  - requests==2.32.3
  - tqdm==4.67.1
```

---

## Instalasi
### 1. Instal Server Ollama
```bash
# Unduh dari https://ollama.com/download
curl -fsSL https://ollama.com/install.sh | sh
ollama serve
```

### 2. Instal Dependencies Python
```bash
git clone https://github.com/LycusCoder/DataSetsGenerator.git
cd DataSetsGenerator
python -m venv venv
source venv/bin/activate  # Linux/MacOS
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

---

## Penggunaan Dasar
### 1. Menjalankan Aplikasi
```bash
python pencari_dataset.py
```

### 2. Parameter Penting
| Parameter | Deskripsi |
|-----------|-----------|
| Jumlah Dataset | 1-1000 (disarankan <500 per batch) |
| Nama File | Nama untuk file output JSON |
| Tipe Dataset | Pilih dari 4 opsi: Laravel/Chat/Self-Learning/Custom |

### 3. Contoh Penggunaan
**Membuat Dataset Laravel:**
1. Pilih tipe "Laravel"
2. Masukkan jumlah 20
3. Klik "Generate Dataset"

**Membuat Dataset Custom:**
1. Pilih tipe "Custom"
2. Masukkan prompt:
   ```
   Buat dataset pertanyaan wawancara untuk senior Python developer
   dengan format: pertanyaan, jawaban, contoh kode, sumber
   ```

---

## Fitur Lanjutan
### 1. Deduplikasi Dataset
```bash
python deduplicateworker.py input.json output.json --threshold 0.85
```

### 2. Kustomisasi AI
```python
# Di file utils.py
def generate_response(...):
    data = {
        "model": "qwen2.5:1.5b",  # Ganti dengan model lain
        "temperature": 0.9,        # Sesuaikan kreativitas (0.0-1.0)
        "max_tokens": 500          # Batasi panjang respons
    }
```

### 3. Integrasi CI/CD
```yaml
# Contoh GitHub Actions untuk test otomatis
name: Dataset Generation Test
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      - name: Run tests
        run: |
          python -m unittest discover tests
```

---

## Struktur Dataset
### Laravel Dataset
```json
{
  "question": "Bagaimana optimasi eager loading?",
  "answer": "Gunakan with() untuk menghindari N+1 queries",
  "code": "<?php $users = User::with('posts')->get(); ?>",
  "source": "https://laravel.com/docs/eloquent-relationships",
  "complexity": "Intermediate"
}
```

### Chat Dataset
```json
{
  "user": "Cara handle error 500 di Laravel?",
  "ai": "1. Periksa log storage/logs/laravel.log\n2. Cek permission folder storage"
}
```

---

## Troubleshooting
| Masalah | Solusi |
|---------|--------|
| `ConnectionError` | Pastikan Ollama server running di port 11434 |
| Dataset kosong | Periksa koneksi internet dan coba turunkan threshold |
| JSON error | Validasi struktur dataset dengan jsonlint |

---

## Kontribusi
1. **Development Standards**  
   - Ikuti PEP8 untuk kode Python
   - Gunakan type hints untuk fungsi baru
2. **Testing Protocol**  
   ```bash
   # Jalankan test suite
   python -m unittest discover tests
   ```
3. **Branching Strategy**  
   - `main`: Stable release
   - `dev`: Development branch
   - `feature/*`: Fitur baru

Untuk pertanyaan lebih lanjut, hubungi [LycusCoder](https://github.com/LycusCoder)
```

