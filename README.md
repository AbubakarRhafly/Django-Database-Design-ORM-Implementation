# Simple LMS dengan Django ORM

Sebuah sistem **Learning Management System (LMS)** sederhana yang dibangun menggunakan **Django ORM** dengan relasi model yang tepat, konfigurasi Django Admin, custom QuerySet/Manager, serta optimasi query menggunakan `select_related()` dan `prefetch_related()`.

---

## Tujuan Proyek

Tujuan dari proyek ini adalah merancang model database LMS sederhana menggunakan Django ORM dengan relasi yang benar dan query yang dioptimalkan.  
Proyek ini menunjukkan:

- Perancangan skema database LMS
- Implementasi model Django dengan berbagai relasi
- Optimasi query menggunakan `select_related` dan `prefetch_related`
- Konfigurasi Django Admin
- Migration file dan initial data fixtures

---

## Fitur

### 1. Data Model
Proyek ini memiliki model berikut:

- **User** dengan role:
  - Admin
  - Instructor
  - Student

- **Category**
  - mendukung relasi hirarki dengan self-referencing

- **Course**
  - terhubung ke instructor
  - terhubung ke category

- **Lesson**
  - terhubung ke course
  - memiliki field urutan

- **Enrollment**
  - menghubungkan student dengan course
  - menggunakan unique constraint agar satu student tidak bisa mendaftar course yang sama lebih dari satu kali

- **Progress**
  - melacak penyelesaian lesson untuk setiap enrollment

---

## Relasi Model

### User
Digunakan sebagai model user utama dengan role:
- `admin`
- `instructor`
- `student`

### Category
Model self-referencing:
- satu category dapat memiliki parent category
- satu category dapat memiliki banyak child category

### Course
Setiap course:
- dimiliki oleh satu instructor
- berada dalam satu category
- memiliki banyak lesson
- memiliki banyak enrollment

### Lesson
Setiap lesson:
- terhubung ke satu course
- memiliki field `order` untuk menentukan urutan lesson

### Enrollment
Setiap enrollment:
- terhubung ke satu student
- terhubung ke satu course
- memiliki unique constraint pada kombinasi student dan course

### Progress
Setiap progress:
- terhubung ke satu enrollment
- terhubung ke satu lesson
- menyimpan status selesai atau belum selesai

---

## Optimasi Query

Proyek ini menggunakan custom QuerySet/Manager untuk optimasi query.

### `Course.objects.for_listing()`
Digunakan untuk menampilkan daftar course.  
Optimasi yang digunakan:
- `select_related("instructor", "category", "category__parent")`
- `prefetch_related("lessons")`

### `Enrollment.objects.for_student_dashboard()`
Digunakan untuk tampilan dashboard student.  
Optimasi yang digunakan:
- `select_related("student", "course", "course__instructor", "course__category")`
- `prefetch_related("progress_records__lesson")`

### Perbandingan Query
Terdapat custom management command bernama `demo_queries` untuk membandingkan:

- query biasa
- query yang sudah dioptimasi

Hal ini menunjukkan pengurangan jumlah query dan penyelesaian masalah **N+1 Query Problem**.

---

## Konfigurasi Django Admin

Django Admin dikonfigurasi dengan:

- `list_display` yang informatif
- fitur pencarian melalui `search_fields`
- fitur filter melalui `list_filter`
- inline model untuk lesson di dalam form course

Konfigurasi ini memudahkan pengelolaan data melalui admin panel.

---

## Struktur Proyek

```text
project_root/
│
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── lms/
│   ├── fixtures/
│   │   └── initial_data.json
│   ├── management/
│   │   ├── __init__.py
│   │   └── commands/
│   │       ├── __init__.py
│   │       └── demo_queries.py
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── managers.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
├── manage.py
├── requirements.txt
└── README.md
```
### Cara Instalasi dan Menjalankan Proyek
## 1. Clone repository
```
git clone <url-repository-kamu>
cd <nama-folder-project>
```
## 2. Buat virtual environment
```
python -m venv venv
```
## 3. Aktifkan virtual environment
Windows
```
venv\Scripts\activate
```
macOS/Linux
```
source venv/bin/activate
```
## 4. Install dependency
```
pip install -r requirements.txt
```
Jika requirements.txt belum tersedia:
```
pip install django
```
## 5. Jalankan migration
```
python manage.py makemigrations
python manage.py migrate
```
## 6. Buat superuser
```
python manage.py createsuperuser
```
## 7. Jalankan server
```
python manage.py runserver
```
## 8. Buka Django Admin
```
http://127.0.0.1:8000/admin/
```

---

## Initial Data Fixtures
Proyek ini memiliki file fixture awal:
```
lms/fixtures/initial_data.json
```
Export fixture
```
python manage.py dumpdata lms --indent 2 > lms/fixtures/initial_data.json
```
Load fixture
```
python manage.py loaddata lms/fixtures/initial_data.json
```

---

## Demo Optimasi Query
Untuk membandingkan query biasa dan query yang sudah dioptimasi, jalankan:
```
python manage.py demo_queries
```

Command ini akan menampilkan:
* perbandingan query untuk daftar course
* perbandingan query untuk dashboard student
* jumlah query biasa
* jumlah query yang sudah dioptimasi

---

## Data Contoh yang Digunakan
Data contoh dimasukkan melalui Django Admin lalu diexport ke fixtures, meliputi:
* users dengan role berbeda
* categories bertingkat
* courses dan lessons
* enrollments
* progress penyelesaian lesson

--- 

### Screenshot
## 1. Dashboard Django Admin
Menampilkan seluruh model LMS yang sudah terdaftar di Django Admin.
<img width="1918" height="1028" alt="Screenshot 2026-04-14 231825" src="https://github.com/user-attachments/assets/208fbc59-f55c-4a4c-a168-007bae1cd2e6" />

## 2. Daftar User
Menampilkan custom user model beserta field role.
<img width="1918" height="1019" alt="Screenshot 2026-04-14 232050" src="https://github.com/user-attachments/assets/5eee1142-8657-45bf-91a0-c3d98ad1ba75" />

## 3. Daftar Categories
Menampilkan struktur category bertingkat.
<img width="1917" height="1024" alt="Screenshot 2026-04-14 232150" src="https://github.com/user-attachments/assets/6a759029-0c8c-490b-acaf-8def4c34219e" />

## 4. Daftar Courses
Menampilkan course yang terhubung ke instructor dan category.
<img width="1919" height="1013" alt="Screenshot 2026-04-14 232140" src="https://github.com/user-attachments/assets/5c79cbe3-a182-42fb-aef6-63da65148aae" />

## 5. Form Course dengan Inline Lessons
Menampilkan konfigurasi inline lesson pada Django Admin.
<img width="1918" height="1020" alt="Screenshot 2026-04-14 232115" src="https://github.com/user-attachments/assets/8c4d6791-224d-4cec-9b56-52112d93cac3" />

## 6. Daftar Enrollments
Menampilkan relasi antara student dan course.
<img width="1915" height="1023" alt="Screenshot 2026-04-14 232124" src="https://github.com/user-attachments/assets/c004463d-220d-4617-b196-891db41f39eb" />

## 7. Daftar Progress
Menampilkan progress penyelesaian lesson oleh student.
<img width="1915" height="1021" alt="Screenshot 2026-04-14 232059" src="https://github.com/user-attachments/assets/0fc3080b-d9ec-42d5-aade-2c4f057c31ff" />

## 8. Demo Optimasi Query
Menampilkan perbandingan query biasa dan query yang sudah dioptimasi.
<img width="1615" height="977" alt="Screenshot 2026-04-14 233125" src="https://github.com/user-attachments/assets/ccd2fedd-fbcf-43b2-8ab8-2ce21dcc84ef" />

## 9. Struktur project
<img width="346" height="930" alt="Screenshot 2026-04-14 232546" src="https://github.com/user-attachments/assets/46c5e7df-9968-4851-8831-bf8a7496c4d6" />

---

## Kesesuaian dengan Kriteria Penilaian
Proyek ini telah memenuhi kriteria berikut:
* Kelengkapan model dan relasi
* Implementasi optimasi query
* Konfigurasi Django Admin
* Migration files dan fixtures
* Dokumentasi query comparison

---

## Teknologi yang Digunakan
* Python
* Django
* Django ORM
* SQLite3
* Django Admin

---

## Kesimpulan
Proyek ini berhasil menunjukkan bagaimana membangun Simple LMS menggunakan Django ORM dengan desain database yang baik, relasi model yang tepat, kustomisasi Django Admin, serta teknik optimasi query.
Dengan demikian, proyek ini dapat menjadi contoh implementasi Django ORM yang efisien dalam pengembangan aplikasi nyata.

---
