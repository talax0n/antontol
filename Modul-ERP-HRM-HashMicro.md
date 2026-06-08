# Modul Tutorial ERP — Human Resource Management (MGMT6012)

> Adaptasi Markdown dari modul **Enterprise Resource Planning – Human Resource Management** (BINUS Business School & HashMicro, September 2022).
> Aplikasi yang digunakan: **HashMicro / Equip ERP**.
> Penyusun asli: Synthia Atas Sari, Diena Dwidienawati, Ami Fitri Utami, Novia Andini, Vincent Andrianto, Kartika Aprilia Benhardy.

Panduan ini disusun sebagai pegangan langkah-demi-langkah berbahasa Indonesia untuk menyelesaikan **seluruh modul**. Ikuti urutan modul dari atas ke bawah — banyak data saling bergantung (master data harus dibuat dulu sebelum dipakai modul berikutnya).

---

## Daftar Isi

- [Panduan Pembuatan User Awal](#panduan-pembuatan-user-awal)
- [Modul 1 – Recruitment Management](#modul-1--recruitment-management)
- [Modul 2 – Employee Management I](#modul-2--employee-management-i)
- [Modul 3 – Employee Management II (Attendance & Overtime)](#modul-3--employee-management-ii)
- [Modul 4 – Employee Management III & Performance Appraisal](#modul-4--employee-management-iii--performance-appraisal)
- [Modul 5 – Payroll Management](#modul-5--payroll-management)

---

## Tips Umum Sebelum Mulai

- **Field bergaris bawah biru tebal = wajib diisi.**
- Tombol umum: `CREATE` (buat baru), `SAVE` (simpan), `DISCARD` (batal), `EDIT`, `CONFIRM`.
- **Smartbutton** = tombol di kanan atas form record yang terhubung ke menu lain (mis. Applications, Documents, Contracts).
- Fitur tampilan: List, Kanban, Calendar, Pivot, Graph (ikon kanan atas).
- Fitur pencarian: Quick Search, Advanced Search (Filters, Group By, Favorites).
- Beberapa kolom punya **Create and Edit** — bisa membuat data master langsung dari field tanpa pindah menu.

---

## Panduan Pembuatan User Awal

Sebelum masuk modul, siapkan database & akun login.

1. Buka `http://10.240.200.54/web/database/manager` (sesuaikan alamat dengan yang diberikan dosen).
2. Pada baris `hm-academy-new` klik **Duplicate**.
3. Isi form **Duplicate Database**:
   - **Master Password**: (diinfokan di kelas).
   - **New Name**: tidak boleh pakai spasi — gunakan `-` atau `_`.
     - Dosen: `KodeKelas_KodeDosen_NamaDosen`
     - Mahasiswa: `KodeKelas_NIMMahasiswa_NamaMahasiswa`
4. Klik **Continue**, lalu klik nama database yang sudah dibuat.
5. Login awal:
   - **Username**: `admin`
   - **Password**: `Hash912020Micro#`
6. Akan muncul halaman **Announcement**.
7. Klik dropdown menu utama → **Settings**.
8. Bagian **Users** → klik nama **Administrator**.
9. Klik **Edit**.
10. Ubah **Email Address** menjadi nama depan Anda (ini akan jadi username login). Klik **SAVE** → **Ok** (session expired).
11. Login ulang pakai username baru + password lama `Hash912020Micro#`.
12. Kembali ke halaman User → **ACTION** → **Change Password**.
13. Buat password baru minimal **8 karakter** → **Change Password**.
14. Login ulang dengan username & password baru.

---

# Modul 1 – Recruitment Management

**Tujuan modul**: mengelola proses rekrut karyawan baru — dari konfigurasi job position sampai mengelola pelamar.

> **Assignment Modul 1**: Perusahaan berkembang, butuh tambahan SDM di Head Office. Rencana 6 bulan ke depan:
> - Business Development – Staff: 10
> - Accounting Staff: 20
>
> Buat dulu master data tiap job position & applicant question yang dibutuhkan, dan **HR Years** terlebih dahulu.

## 1.1 HashMicro Introduction (Dasar)

### Login & Logout
- Login lewat URL yang dimiliki sebagai administrator.
- Logout: klik **Profile** (pojok kanan atas) → **Log out**.
- Di menu Profile juga ada pilihan bahasa (**Indonesian / Bahasa Indonesia**) dan developer mode.

### User Management
Menu untuk mendaftarkan pengguna & mengatur hak akses (otorisasi) per modul.

**Change Password by Admin**
1. Centang user yang dituju.
2. **Action > Change Password**.
3. Isi password baru → **Change Password**.

**Change Password by Account Owner**
1. Login dengan akun sendiri.
2. **Profile > My Profile**.
3. Tab **Account Security** → section **Authentication** → **Change Password**.
4. Isi Old/New/Confirm Password → **Change Password**.

**Delete User**
1. Centang akun yang akan dihapus.
2. **Action > Delete** → **OK**.

### General Features (fitur umum)
- **Quick Search**: pencarian otomatis pada kolom search.
- **Advanced Search**: tampilkan/sembunyikan Filter, Group By, Favorites.
- **Filter**: filter sesuai opsi; bisa **Add Custom Filter**.
- **Group By**: kelompokkan data; bisa **Add Custom Group**.
- **Favorites**: Save current search / Import records / Add to my dashboard.
- **View**: list, Kanban, calendar, pivot, grafik.
- **Shortcut**: field dengan *Create and Edit* membuat data langsung; ikon panah lihat detail.
- **Action Button**: delete & duplicate data.
- **Export Data**: pastikan tampilan diubah ke **list** dulu.

## 1.2 Configuration Recruitment

Menu: **Recruitment > Configurations > ...**

### Stages (tahapan rekrut)
1. **Recruitment > Configurations > Stages** → **Create**.
2. Isi: **Stage Name** (nama tahapan), **Job Specific** (spesifikasi pekerjaan).
3. **Save**.
   > Contoh stage: Initial Qualification, First Interview, Second Interview, Technical Test, Contract Proposal, Contract Signed, Shortlist Qualified Candidates.

### Tags
1. **Configurations > Tags** → **Create**.
2. Isi langsung pada kolom **Tag Name** (mis. Reserve, Manager, IT, Sales).
3. **Save**.

### Degrees (tingkatan pendidikan)
1. **Configurations > Degrees** → **Create**.
2. Isi **Degree Name** (mis. Graduate, Bachelor Degree, Master Degree, Doctoral Degree).
3. **Save**.

### Job Position
1. **Configurations > Job Positions** → **Create**.
2. Isi field: **Job Title**, **Job Classification**, **Department**, **Recruiter**, **Expected New Employee**, **Training Required**, **Job Location**, **Job Description**.
3. Tab **Applicant Question**: daftar pertanyaan untuk pelamar (Global + Specific). Untuk specific question klik **Add a line**, isi Question, Validation Type, centang Mandatory / Show in Job Portal → **Save & Close**.
4. Tab **Stages**: tahapan yang harus dilalui pelamar (tentukan First Stage, PIC, Minimum Score, If Fail Move To).
5. Tab **Cash Advance Limit**: batas biaya kas yang diberikan (mis. Rp200.000).
6. **Save**.
7. **Smartbutton** terintegrasi: **Applications** (pelamar), **Documents**, **Trackers**, **Go to Website** (tampil di website perusahaan).

### Refuse Reasons (alasan penolakan)
1. **Configurations > Refuse Reasons** → **Create**.
2. Isi **Description** (mis. *Doesn't fit the job requirements*, *The applicant gets a better offer*).
3. **Save**.

### Departments
1. **Configurations > Departments** → **Create**.
2. Isi: **Department Name**, **Parent Department** (relasi parent-child), **Company**, tab **Expense Limit** (opsional).
3. **Save**.

### Work Location
1. **Human Resource > Employee > Configurations > Work Location** → **Create**.
2. Isi **Name** (mis. Head Office – Jakarta, Operasional – Surabaya).
3. **Save**.

### Activity Types
1. **Configurations > Activity Types** → **Create**.
2. Isi: Name, Action to perform, Default user, Default Summary, Target net follow up, Default/Recommended Next Follow Up, Next Follow Up Email, Scheduled Date.
3. **Save**.

### Religion
1. **Configurations > Religions** → **Create**.
2. Isi **Name** (agama) → **Save**.

### Email Template
1. **Configurations > Email Template** → **Create**.
2. Isi **Name**, **Applies to**; tab **Content** (isi pesan), tab **Email Configuration** (From, To, Cc, Reply-To), tab **Advanced Settings** (Language, Mail Server, Auto Delete).
3. **Save**.

### WhatsApp Template
1. **Configurations > WhatsApp Template** → **Create**.
2. Isi **Name** dan **Message**; tab **Variables** menampilkan variabel seperti `${applicant_name}`, `${survey_url}`, `${br}`.
3. **Save**.

### Applicant Question
1. **Configuration > Applicant Question** → **Create**.
2. Isi: **Question**, **Type** (Textfield, Round/Decimal Number, Multiple Choice, Dropdown/Other Object, Headline, Text Area, Date, Description), **Description**, centang **Global Specific Qualification** bila ingin dipakai lintas job position.
3. **Save**.

## 1.3 Application (lamaran)

### By Job Positions
1. **Recruitment > Application > By Job Positions** → **Create**.
2. Isi field job position (sama seperti Job Position di atas) + **Skill Required**.
3. Tab Applicant Question & Stages seperti sebelumnya → **Save**.

### All Application
1. **Recruitment > Application > All Application**.
2. Sistem menampilkan pelamar dikelompokkan per tahapan (Kanban).
3. Klik salah satu pelamar untuk detail. Tersedia tombol: **Create Employee**, **Assign to Self**, **Pass to Next Stage**, **Refuse**, dan smartbutton Test Result / Meetings / Start Interview / Qualification Answer.

## 1.4 HR Years
1. **Human Resources > Organizations > Configuration > HR Years** → **Create**.
2. Isi: **HR Year**, **Start Date**, **End Date**.
3. Klik **Created Monthly Periods** untuk membentuk periode bulanan.
4. Klik **Open Periods** untuk mengaktifkan HR Years → **Save**.

## 1.5 Man Power Planning Management

Mengelola rencana penambahan karyawan baru.

### Man Power Planning Request
1. **Recruitment > Man Power Planning > Man Power Planning Request** → **Create**.
2. Isi: **MPP Year**, **MPP Type**, **MPP Period**, **Work Location**, **All Department** (boolean), **Department**.
3. Tab **MPP Lines** otomatis menampilkan job position sesuai department.
4. **Save**.

### Man Power Planning Lines
- **Recruitment > Man Power Planning > Man Power Planning Lines** → menampilkan data permintaan penambahan karyawan.

### Man Power Planning To Approve
1. **Recruitment > Man Power Planning > Man Power Planning To Approve**.
2. Buka data → klik **Approve** (setujui) / **Reject** (tolak).
3. Isi **Feedback** → **Submit**. Status berubah jadi **Approved**, smartbutton MPP Lines muncul otomatis.

### Man Power Planning Type
1. **Man Power Planning > Man Power Planning Type** → **Create**.
2. Isi **Name** (Monthly, Quarterly, Semesterly, Yearly) → **Save**.

### Man Power Planning Period
1. **Man Power Planning > Man Power Planning Period** → **Create**.
2. Isi: **Year**, **MPP Type**, **Start Period**, **End Period** → **Save**.

### Man Power Planning Approval Matrix
1. **Man Power Planning > Man Power Planning Approval Matrix** → **Create**.
2. Isi: **Name**, **Apply To** (By Employee / By Department / By Job Position), **Department**.
3. Tab **Approver Lines**: isi nama approver (boleh multi-level) → **Save**.

---

# Modul 2 – Employee Management I

**Tujuan**: mengelola data karyawan dari konfigurasi, database karyawan, kontrak, hingga program training.

> **Assignment Modul 2**:
> 1. Kelompokkan employee grade berdasarkan rentang gaji (buat **Employee Grade**).
> 2. Isi seluruh data karyawan termasuk data pribadi: marital status, mobile, info bank, BPJS, NPWP, manager, department, info pajak, employee grade, dll.
> 3. Buat **contract** untuk karyawan dan **aktifkan**.
> 4. Setelah kontrak, buat **checklist entry process** untuk karyawan baru (lalu update ke employee database).

## 2.1 Create User (dengan Access Right)
1. Menu utama → **Settings**.
2. **Create** (buat user) atau update user existing.
3. Isi **Name** & **Email Address**.
4. Tab **Access Rights**: tentukan hak akses per modul (Purchase, Sales, Services, Accounting, Inventory, Manufacturing, Website, Marketing, **Human Resources** [Employees, Contracts, Time Off, Recruitment, Expenses, Announcement], Administration, dll). Kosongkan agar modul tidak tampil bagi user tsb.
   - Bagian bawah: Report creator permissions, Accounting & Finance access, Fiscal Year Approval, HR Dashboard, Attendances, Sales, Purchases, dll (centang sesuai kebutuhan).
5. Tab **Preferences**: Language, Timezone, Warehouse Restrictions, Notification, **Signature** (tanda tangan digital — Draw/Load).
6. Tab **Point of Sale**: PIN akses kasir (Badge ID, POS Security PIN, dll).
7. Tab **Face Recognition**: foto untuk scan wajah.
8. **Save**.
9. Klik **Send an Invitation Email** agar user dapat link untuk set password & login.
10. Bisa juga **Send Password Reset Instructions** atau **Change Password** manual via Action.

## 2.2 Sub-Topic: Organization

Menu: **Human Resource > Organizations > Configuration > ...**

### Company Public Holiday
1. **Configuration > Company Public Holiday** → **Create**.
2. Isi **Name** (nama tahun), **Year list**.
3. Tab **Resource Calendar Holiday** → **Add a line**: Reason, Start Date, End Date.
4. **Save** → **Confirm**.

### Organisation Chart Configuration
1. **Configuration > Org Chart Configuration**.
2. Pilih **Default Direction** (Vertical/Horizontal) & **Default Vertical Level** → **Save**.

### HR Years
1. **Configuration > HR Years** → **Create**.
2. Isi HR Year, Start Date, End Date.
3. **Created Monthly Period** → **Open Periods** → **Save**.

### Announcement
1. **Organizations > Announcements** → **Create**.
2. Isi: **Title**, **Start Date**, **End Date**, tab **Letter** (isi pengumuman), Attachment.
3. **Save** (opsional **Send for Approval**).

### Employee Hierarchy
1. **Organizations > Employee Hierarchy**.
2. **Export** untuk unduh bagan; **Switch** untuk ubah vertical/horizontal.

## 2.3 Sub-Topic: Employee Management — Configuration

Menu: **Employee > Configurations > ...**

| Menu | Field penting |
|------|---------------|
| **Work Location** | Name (lokasi kerja) |
| **Departments** | Department Name, Parent Department, Manager, tab Expense Limit |
| **Job Experience Level** | Job Experience Level, Description (Entry Level, Intermediate, Advanced, Expert) |
| **Job Classification** | Job Classification (otomatis), Description, Job Allowance; tab Job Classification Detail (Experience Level, Allowance per level, Employee Grade) |
| **Job Positions** | Job Position, Company, Job Classification, Department, Job Location, Expected New Employee, Recruiter, Training Required, Job Description + tab Applicant Question/Stages/Cash Advance |
| **Employee Grade** | Grade, Minimum Salary, Maximum Salary (mis. A1: 13.000.000–15.500.000) |
| **Race** | Name (suku, mis. Jawa) |
| **Religion** | Name (agama) |
| **Skills (Skill Types)** | Name (skill type) + section Skills (Add a line) |
| **Document Types** | Name (Driving License, Passport, ID Card, Kartu Keluarga) |
| **Checklist** | Name + Checklist Type (Entry Process / Exit Process / Other) |
| **Orientation Checklist** | Name, Department, Active, tab Checklist Lines |

> Catatan: kolom Employee Grade & Job Classification saling terhubung. Buat Job Experience Level dulu sebelum Job Classification.

## 2.4 Employee Data Base

1. **Human Resource > Employee > Employee** → **Create**.
2. **Field utama**: Name, Job position, Employee ID, Work Mobile, Work Phone, Work Email, Company, Department, Manager, Coach, Date of joining; boolean **Certificate** & **Allow multiple Loans**.
3. **Tab Resume**: Experience (Add) & Skills (Create a new entry → Skill Type, Skill, Skill Level → Save & Close).
4. **Tab Loan Details**: history pinjaman (otomatis dari menu Loans).
5. **Tab Loan Policies**: Add a line (data dibuat dulu di menu Loans).
6. **Tab Work Information**:
   - *Job*: Job Position, Job Experience Level, Grade.
   - *Location*: Work Address, Active Location, Work Location, Province Wage.
   - *Schedule*: Working Hours, Timezone.
7. **Tab Private Information**:
   - *Private Contact & Status*: Address, Current Address, Email, Phone, Home-Work Distance, Religion, Race, Gender, Marital Status.
   - *Citizenship*: Nationality, Province, Identification No, Identity Address, Passport No, Date of Birth, Country of Birth.
   - *Medical Information*: Blood Type, Height, Weight.
   - *Work Permit*: Visa No, Work Permit No, Visa Expire Date.
   - *BPJS Information*: No & tanggal BPJS Ketenagakerjaan + BPJS Kesehatan.
   - *Tax Information*: Have NPWP?, NPWP No, Employee Tax Category (Non PNS/PNS), Tax Status (Pegawai Tetap/Tidak Tetap/Harian Lepas), Tax Calculation Method (Gross/Gross-Up/Nett), PTKP, KPP.
   - *Emergency*: kontak darurat. *Bank Account Information*: rekening. *Dependence Detail*: keluarga. *Education Detail*: pendidikan. *Health Record*: riwayat kesehatan.
8. **Tab Disciplinary**: surat peringatan (data dari menu Employee Disciplinary).
9. **Tab HR Settings**: First Contract Date, Related User, **Leave Structure** (buat dulu di menu Leaves), Attendance (PIN Code, Badge ID), Timesheet Cost, Security POS Screen.
10. **Tab Checklist**: Entry Checklist (Orientation) & Exit Checklist (Hand Over).
11. **Tab Contract History**: kontrak (dari menu Contracts).
12. **Tab Transition History**: perpindahan karir (dari menu Career Transition).
13. **Tab Expense Limit**: limit expense (dari menu Expenses).
14. **Save**.

### Employee Documents
1. **Human Resource > Employee > Documents** → **Create**.
2. Isi: Document number, Checklist Document, Employee, Attachment, Issue Date (otomatis), Expiry Date, Description, **Notification type** (on expiry date / before few days / everydate till expiry / on and after expiry), **Days**.
3. **Save**.

## 2.5 Sub-Topic: Contracts

Pembuatan kontrak bisa dari **menu utama Contract** atau **smartbutton Contract** di menu Employee.

### Contract dari Menu Utama
1. **Human Resources > Employees > Contracts** → **Create**.
2. Isi: Contract Reference, Employee, Department (otomatis), Company, Contract Type, **Salary Structure**, Start Date, End Date, Working Schedule, HR Responsible.
3. Tab **Contract Details**: Wage (gaji pokok), Daily Wage, Allowance 1–10.
4. Tab **Salary Information**: menampilkan seluruh salary rules sesuai salary structure terpilih.
5. **Save**. (Untuk mengaktifkan, ubah status ke **Running**.)

### Contract dari Smartbutton Employee
1. Buka karyawan → klik smartbutton **Contracts** → **Create**.
2. Isi field sama seperti di atas → **Save**.

## 2.6 Employee Training Program
1. **Human Resource > Employee > Employee Training Program** → **Create**.
2. Isi: Training Program, Time Period, Department, Responsible User.
3. Tab **Employee Details** terisi otomatis sesuai department.
4. **Save** → **Confirm Event**.

---

# Modul 3 – Employee Management II

**Tujuan**: manajemen presensi/absensi (Attendance) dan lembur (Overtime).

> **Assignment Attendance**:
> 1. Buat working time untuk shift schedule (waktu beda tiap hari, multiple variation — Fixed & Shift).
> 2. Buat **late rule**: potong Rp50.000 jika telat 30 menit, berlaku kelipatan (multiple), maksimum telat 2 jam. Lalu update late deduction di working time.
> 3. Tentukan employee working time di master data karyawan.
> 4. Generate working calendar untuk alokasi working time (cek di kalender).
>
> **Assignment Overtime**: SOP lembur minimum 3 jam, rounding 40 menit, dapat meal allowance IDR 50.000 jika mencapai 4 jam lembur.

## 3.1 Attendance — Configuration

### Working Times — Fixed Schedule
1. **Human Resource > Attendances > Configuration > Working Times** → **Create**.
2. Isi: **Name**, **Schedule Type** (Fixed Schedule), **Number of working days**, **Overtime rules**, **Late Deduction Rules**, **Timezone**.
3. Tab **Working Hours**: isi manual per hari (work from, work to, tolerance for late, break from, break to, minimum hours) — atau klik **Mass Update** untuk isi banyak hari sekaligus.
   - Mass Update fields: Work From, Work To, Tolerance for Late, Break From, Break To, Minimum Hours → **Update**.
4. Tab **Public Holidays** terisi otomatis dari Company Public Holidays.
5. **Save**.

### Working Times — Shift Schedule
1. **Attendances > Configuration > Working Times** → **Create**.
2. Isi: Name, **Schedule Type = Shift Schedule**, Number of working days, **Interval** (Weekly/Monthly), **Number of variations** (variasi hari libur & masuk), Overtime rules, Late Deduction Rules, Timezone.
3. Tab **Working Hours**: isi tiap variasi (Variations 1, Variations 2, dst) — manual atau **Mass Update** per variasi.
4. Tab **Public Holidays** otomatis terisi.
5. **Save**.

### Late Deduction Rules
1. **Human Resource > Attendances > Settings > Late Deduction Rules** → **Create**.
2. Isi: **Time** (menit keterlambatan), **Amount** (denda), **Is Multiple** (dikalikan kelipatan), **Maximum Time** (maks waktu telat).
   > Contoh assignment: Time 30 menit, Amount Rp50.000, Is Multiple ✔, Maximum Time 120 menit.

### Employee Working Hours
1. **Human Resources > Employees > Employee** → pilih karyawan.
2. **Work Information > Schedule > Working Hours** → tentukan jam kerja → Save.

## 3.2 Working Calendar

### Generate Working Calendar
1. **Human Resource > Attendances > Manage Attendance > Generate Working Calendar** → **Create**.
2. Isi **Generate Type** & boolean **Follow Contract Period**.
3. Section Employee → **Add a line** → pilih karyawan → **Select**.
4. **Save** → **Confirm** → **Generate**.

### Employee Working Calendar
- **Attendances > Manage Attendance > Employee Working Calendar** → tampilan kalender jadwal kerja karyawan (bisa filter per employee).

## 3.3 Sub-Topic: Overtime

### Overtime Approval Matrix
1. **Human Resource > Overtimes > My Overtime > Configuration > Overtime Approval Matrix** → **Create**.
2. Isi: **Name**, **Apply to** (By Employee/Department/Job Position), **Department**.
3. Tab **Approver Lines** → **Add an Item**: **Sequence** (urutan), **Approver** (boleh >1), **Minimum Approver**.
   > Contoh multi-level:
   > - Sequence 1: disetujui Administrator & Andreas R (Min Approver 1 → salah satu cukup).
   > - Sequence 2: disetujui Anne Carlson & Arjun (Min Approver 2 → keduanya harus).
4. **Meal Allowance** (bagian bawah) → **Add a line**: **Minimum Hours** (jam lembur minimal) & **Meal Allowance** (besar uang).
5. **Save**.

### Overtime Rules
1. **Overtimes > My Overtime > Configuration > Overtime Rules** → **Create**.
2. Isi: **Name**, **Code**, **Minimum Time** (menit minimal), **Overtime Rounding** (pembulatan).
3. Tab **Work Days**: penghitungan overtime hari kerja (Hours, Coefficient Hours, Fix Amount, Amount → Add a line).
4. Tab **Off Days (5 working days per week)**: sesuai aturan pemerintah.
5. Tab **Off Days (6 working days per week)**: sesuai aturan pemerintah.
6. Tab **Public Holidays (short day)**: sesuai aturan pemerintah.
7. **Save**.

---

# Modul 4 – Employee Management III & Performance Appraisal

## 4.1 Sub-Topic: Leave (Cuti)

> **Assignment Leave**: buat leave type dengan:
> - Cuti 12 hari.
> - Extra leave setelah 3 tahun kerja, +1 hari/tahun, maksimum extra 5 hari.
> - Dialokasikan jika karyawan sudah 1 tahun.
> - Saat request: divalidasi manager, maks 5 hari, harus submit 7 hari sebelumnya.
> - Sisa cuti tahun lalu bisa dibawa (carry forward) maks 3 hari, expired 3 bulan.
> Lalu buat leave structure, set di master data karyawan, generate allocation, cek leave balance.

### Leave Types
1. **Human Resource > Leaves > Configurations > Leave Types** → **Create**.
2. Isi: **Name**, **Code**, **Entitlement Leave** (jumlah cuti).
   - *Options*: Take Leave in (Day/Half Day/Hours), Day Count By (Work Day/Calendar Day).
   - *Extra Leaves*: Extra Leave After, Extra Leave per Frequency, Interval Unit, Maximum Extra Leave.
   - *Allocation Requests*: Mode (No Limit / Allow Employees Requests / Set by Leave Officer), Leave Method, Leave Month Appear.
   - *Leave Requests*: Leave Validation (By Approval Matrix / Manager), Limit Days to Apply, Minimum Days Before Application, Required Attachment, Allow Minus.
   - *Notification*: Leave & Allocation Notification Subtype.
   - *Carry Forward*: Carry Forward (Remaining Amount), Carry Forward Expiry, Rounding.
3. **Save**.

### Leave Structure
1. **Leaves > Configurations > Leave structure** → **Create**.
2. Isi **Name**; tab **Leave Type** → Add a line (pilih tipe leaves).
3. **Save**.

### Leave Approval Matrix
1. **Leaves > Configurations > Leave Approval Matrix** → **Create**.
2. Isi: **Name**, **Department**, **Apply To** (By Employee/Department/Job Position).
3. Tab **Approver Matrix Lines** → isi approver.
4. **Save**.

### Employee Leave Structure
1. **Human Resources > Employees > Employee** → pilih karyawan.
2. **HR Settings > Status > Leave Structure** → pilih struktur → Save.

### Generate Leave Allocations
1. **Human Resources > Leaves > Manage Leaves > Generate Allocations** → **Create**.
2. Isi nama alokasi, **HR Years**, **Mode** (Employee/Company/Department), **Employee** (Add a line).
3. **Confirm** → **Generate**.

### Leave Balance
- **Leaves > Manage Leaves > Leave Balance** → menampilkan jumlah cuti karyawan (muncul setelah Generate Allocations).

### Report Leave
- **Leaves > Reporting > By Employee** — pivot table per karyawan, download xls, chart.
- **Leaves > Reporting > By Type** — pivot per jenis cuti.
- **Leaves > Reporting > Leave Balance Report** — saldo cuti.

## 4.2 Sub-Topic: Appraisal Management (Penilaian Kinerja / KPI)

> **Assignment Appraisal**: appraisal kini per 6 bulan; definisikan evaluasi kualitatif & kuantitatif per job position (Key Performance Template, approval matrix, evaluation period, competencies template).
> - Key performance Business Development: Product Knowledge. Competencies: Time management, leadership, teamwork, negotiation, sales pitching.
> - Key performance Finance staff: Accounting Technical knowledge. Competencies: Time management, teamwork, accuracy.
> Lalu input ke job position Business Development & Finance Staff.

### Key Performance Template (kuantitatif)
1. **Appraisals > Configuration > Key Performance Template** → **Create**.
2. Isi **Name**; tab **Key Performance** → Add a line: Key Performance Areas (drag & drop), Description, Hint, **Weightage** (nilai maksimal).
3. **Save**.

### Competencies Template (kualitatif)
1. **Appraisals > Configuration > Competencies Template** → **Create**.
2. Isi **Name**; tab **Competencies** → Add a line: Key Performance Areas, Description.
3. **Save**.

### Job Position (Appraisal)
1. **Appraisals > Configuration > Job Position** → **Create**.
2. Isi: **Job Position**, **Template ID** (Key Performance Template), **Competencies Template**.
3. **Save**.

### Evaluation Period
1. **Human Resources > Appraisals > Configuration > Evaluation Period** → **Create**.
2. Isi: **Period Name**, **Start date**, **End date** → **Save**.

### Performance Evaluation
**Generate Performance Evaluation**
1. **Appraisals > Performance Evaluations > Generate Performance Evaluations**.
2. Isi **Period** & tab **Employee** (Add a line) → **Add Employee** → **Save**.

**My Performance Evaluations** (self-assessment)
1. **Appraisals > Performance Evaluations > My Performance Evaluations**.
2. Pilih data yang sudah di-generate HR.
3. Section Employee Details & Period sudah terisi otomatis.
4. Tab **Key Performance Areas**: isi **Employee Self-Assessment** (maks = weightage) — bersifat kuantitatif.
5. Tab **Competencies**: isi **Score** — bersifat kualitatif.
6. **Save**.
7. Penilaian dilanjut manager via menu **Team Performance Evaluations**.

### Report Appraisal
- **Appraisals > Reporting > Employee Performance** — pivot rating karyawan, download xls.
- **Appraisals > Reporting > Competencies** — pivot score kompetensi.

---

# Modul 5 – Payroll Management

**Tujuan**: penggajian karyawan — menentukan aturan & struktur gaji setiap karyawan.

> **Assignment Payroll**:
> 1. Semua karyawan dapat fixed allowance Rp200.000/bulan (buat salary type, set account debit & credit).
> 2. Buat other input untuk bonus tahunan karyawan.
> 3. Generate other input bonus tahunan.
> 4. Buat salary structure berisi salary rule yang dibuat.
> 5. Update salary structure & other input ke contract karyawan.
> 6. Buat Pay Slip Period.
> 7. Generate payslip karyawan.
> 8. Kirim payslip ke karyawan & cetak.

## 5.1 Salary Rules
1. **Payroll > Configurations > Salary Rules** → **Create**.
2. Isi: **Name**, **Category** (basic, allowance, deduction, addition, dll), **Code** (unik), **Active**, **Apply to Overtime Calculation**, **Appears on Payslip**, **Payslip Type**, **Category on Payslip** (Income / Deduction).
3. Tab **General**: *Conditions* (Condition Based on, mis. Always True) & *Computation* (Amount Type: Percentage / Fixed Amount / **Python Code**).
   > Contoh Python THR: `if inputs.THR: amount = inputs.THR.amount else: amount = 0; result = amount`
4. Tab **Child Rules**: aturan tambahan (Children Definition → Add a line).
5. Tab **Worked Days**: referensi object untuk python code (sudah ada default: WORK100, CALDAYS, GLOBAL).
6. Tab **Tax & BPJS**: Tax Configuration (Tax Category), SPT Category, BPJS Configuration (BPJS Kesehatan/Ketenagakerjaan Report).
7. Tab **Accounting**: **Debit Account**, **Credit Account**, **Analytic Account**, **Tax** (jurnal otomatis untuk salary rule tsb).
8. **Save**.

## 5.2 Salary Structure
1. **Payroll > Configurations > Salary Structure** → **Create**.
2. Isi: **Name**, **Parent** (relasi parent-child), **Reference**, **Company**.
3. Tab **Salary Rules**: berisi seluruh salary rule (Basic Salary, Daily Wage, UMP, Job Allowance, Allowance 1, Tunjangan Pajak Reguler/Irreguler, Overtime, Overtime Meal, THR, dll).
4. **Save**.

## 5.3 Payslip Period
1. **Payroll > Configurations > Payslip Period** → **Create**.
2. Isi: **Period Name**, **Code**, **Start Date**, **End Date**, **Period Based on**.
3. Klik **Created Monthly Periods** → **Open Periods** → **Save**.

## 5.4 Other Inputs
1. **Human Resources > Payroll > Other inputs** → **Create**.
2. Isi: **Description**, **Code**, **Input type** (Manual Entries / Get from Other Object).
3. **Save** → **Confirm**.

## 5.5 Other Inputs Entries
1. **Human Resources > Payroll > Other Input Entries** → **Create**.
2. Isi: **Employee**, **Other Input** (yang dibuat sebelumnya), **Payslip Period**, **Month**, **Amount** (besar bonus).
3. **Save** → **Confirm**.

## 5.6 Employee Salary Structure (update ke contract)
1. **Human Resources > Employees > Employee** → pilih karyawan.
2. Klik smartbutton **Contract** → **Edit Contract**.
3. Ubah field **Salary Structure** sesuai struktur yang dibuat → **Save**.

## 5.7 Payslips Batches (banyak slip sekaligus)
1. **Human Resources > Payroll > Payslips Batches** → **Create**.
2. Isi: **Name**, **Payslip Period**, **Month**.
3. Klik **Generate Payslips**.
4. Pop up muncul → **Add a line** → pilih karyawan → **Select**.
5. Setelah karyawan ditambahkan → **Generate**.
6. Section Payslips menampilkan data ter-generate → **Save**.
7. Klik **Confirm All Payslips** untuk konfirmasi.

## 5.8 Employee Payslips (slip per karyawan)
1. **Human Resources > Payroll > Employee Payslips** → **Create**.
2. Isi: **Employee**, **Payslip Period**, **Month**, **Payslip Name** (otomatis), **Contract** (otomatis), **Structure** (Salary Structure), **Currency**.
3. Tab **Worked Days & Inputs**: data dari salary structure (WORK100, CALDAYS, COUNT_PRESENT, dll).
4. Tab **Salary Computation**: penghitungan gaji otomatis.
5. Tab **Accounting Information**: Salary Journal (jurnal pencatat gaji), Salary Batches.
6. Tab **Tax Calculation**: penghitungan pajak (Income Regular).
7. Tab **Late Check-in Details**: terkait keterlambatan kehadiran.
8. **Save** → **Confirm** → **Compute Sheet** (membuat perhitungan; pajak otomatis terhitung).
9. Klik **Print** → pilih: **Payslip** (gaji), **Bonus Payslip**, **THR Payslip**.

### Contoh Hasil Pay Slip
```
Pay Slip — Gemma Galgani (Product Manager, Pegawai Tetap)
Periode: 01/12/2021 – 31/12/2021

INCOME                          DEDUCTION
Basic Salary   Rp 14.000.000    BPJS Kesehatan Employee   Rp 120.000
Job Allowance  Rp 15.000.000    JHT Employee              Rp 280.000
                                Jaminan Pensiun Employee  Rp 120.000
Total Income   Rp 29.000.000    Total Deduction           Rp 520.000

Take Home Pay  Rp 28.480.000
```

---

## Ringkasan Urutan Pengerjaan (alur logis antar-modul)

1. **Setup**: buat database → user awal → ganti username & password.
2. **Modul 1**: HR Years → master data Recruitment (Stages, Degrees, Departments, Job Position, Applicant Question) → Man Power Planning → kelola Application.
3. **Modul 2**: Configuration Employee (Work Location, Job Experience Level, Job Classification, Employee Grade, dst) → Employee Database → Contract (aktifkan) → Checklist/Orientation → Training Program.
4. **Modul 3**: Working Times (Fixed/Shift) → Late Deduction Rules → Overtime Rules & Approval Matrix → set Working Hours karyawan → Generate Working Calendar.
5. **Modul 4**: Leave Types → Leave Structure → set di karyawan → Generate Allocations → cek Leave Balance. Appraisal: Key Performance & Competencies Template → Job Position → Evaluation Period → Generate & My Performance Evaluations.
6. **Modul 5**: Salary Rules → Salary Structure → Payslip Period → Other Inputs & Entries → update Contract karyawan → Payslips Batches / Employee Payslips → Compute → Print.

> **Catatan ketergantungan data**: Leave Structure & Salary Structure harus dibuat sebelum dipasang di kontrak/master karyawan. Loan/Disciplinary/Career Transition dibuat di menunya masing-masing sebelum muncul di tab Employee. Working Calendar baru bisa di-generate setelah Working Times & kontrak (Working Schedule) terisi.

---

# Lampiran — Screenshot Modul (Asli PDF)

Setiap gambar = satu halaman PDF asli (nomor = halaman cetak). Cross-reference dengan langkah di atas.

## Lampiran: Setup & Panduan User Awal

![Halaman 5](images/hal-006.png)

![Halaman 6](images/hal-007.png)

![Halaman 7](images/hal-008.png)

![Halaman 8](images/hal-009.png)

![Halaman 9](images/hal-010.png)

![Halaman 10](images/hal-011.png)

![Halaman 11](images/hal-012.png)

![Halaman 12](images/hal-013.png)

## Lampiran: Modul 1 – Recruitment Management

![Halaman 13](images/hal-014.png)

![Halaman 14](images/hal-015.png)

![Halaman 15](images/hal-016.png)

![Halaman 16](images/hal-017.png)

![Halaman 17](images/hal-018.png)

![Halaman 18](images/hal-019.png)

![Halaman 19](images/hal-020.png)

![Halaman 20](images/hal-021.png)

![Halaman 21](images/hal-022.png)

![Halaman 22](images/hal-023.png)

![Halaman 23](images/hal-024.png)

![Halaman 24](images/hal-025.png)

![Halaman 25](images/hal-026.png)

![Halaman 26](images/hal-027.png)

![Halaman 27](images/hal-028.png)

![Halaman 28](images/hal-029.png)

![Halaman 29](images/hal-030.png)

![Halaman 30](images/hal-031.png)

![Halaman 31](images/hal-032.png)

![Halaman 32](images/hal-033.png)

![Halaman 33](images/hal-034.png)

![Halaman 34](images/hal-035.png)

![Halaman 35](images/hal-036.png)

![Halaman 36](images/hal-037.png)

![Halaman 37](images/hal-038.png)

![Halaman 38](images/hal-039.png)

![Halaman 39](images/hal-040.png)

![Halaman 40](images/hal-041.png)

![Halaman 41](images/hal-042.png)

![Halaman 42](images/hal-043.png)

![Halaman 43](images/hal-044.png)

![Halaman 44](images/hal-045.png)

![Halaman 45](images/hal-046.png)

![Halaman 46](images/hal-047.png)

![Halaman 47](images/hal-048.png)

![Halaman 48](images/hal-049.png)

![Halaman 49](images/hal-050.png)

![Halaman 50](images/hal-051.png)

![Halaman 51](images/hal-052.png)

## Lampiran: Modul 2 – Employee Management I

![Halaman 52](images/hal-053.png)

![Halaman 53](images/hal-054.png)

![Halaman 54](images/hal-055.png)

![Halaman 55](images/hal-056.png)

![Halaman 56](images/hal-057.png)

![Halaman 57](images/hal-058.png)

![Halaman 58](images/hal-059.png)

![Halaman 59](images/hal-060.png)

![Halaman 60](images/hal-061.png)

![Halaman 61](images/hal-062.png)

![Halaman 62](images/hal-063.png)

![Halaman 63](images/hal-064.png)

![Halaman 64](images/hal-065.png)

![Halaman 65](images/hal-066.png)

![Halaman 66](images/hal-067.png)

![Halaman 67](images/hal-068.png)

![Halaman 68](images/hal-069.png)

![Halaman 69](images/hal-070.png)

![Halaman 70](images/hal-071.png)

![Halaman 71](images/hal-072.png)

![Halaman 72](images/hal-073.png)

![Halaman 73](images/hal-074.png)

![Halaman 74](images/hal-075.png)

![Halaman 75](images/hal-076.png)

![Halaman 76](images/hal-077.png)

![Halaman 77](images/hal-078.png)

![Halaman 78](images/hal-079.png)

![Halaman 79](images/hal-080.png)

![Halaman 80](images/hal-081.png)

![Halaman 81](images/hal-082.png)

![Halaman 82](images/hal-083.png)

![Halaman 83](images/hal-084.png)

![Halaman 84](images/hal-085.png)

![Halaman 85](images/hal-086.png)

![Halaman 86](images/hal-087.png)

![Halaman 87](images/hal-088.png)

![Halaman 88](images/hal-089.png)

![Halaman 89](images/hal-090.png)

![Halaman 90](images/hal-091.png)

![Halaman 91](images/hal-092.png)

![Halaman 92](images/hal-093.png)

![Halaman 93](images/hal-094.png)

![Halaman 94](images/hal-095.png)

![Halaman 95](images/hal-096.png)

![Halaman 96](images/hal-097.png)

![Halaman 97](images/hal-098.png)

![Halaman 98](images/hal-099.png)

## Lampiran: Modul 3 – Employee Management II

![Halaman 99](images/hal-100.png)

![Halaman 100](images/hal-101.png)

![Halaman 101](images/hal-102.png)

![Halaman 102](images/hal-103.png)

![Halaman 103](images/hal-104.png)

![Halaman 104](images/hal-105.png)

![Halaman 105](images/hal-106.png)

![Halaman 106](images/hal-107.png)

![Halaman 107](images/hal-108.png)

![Halaman 108](images/hal-109.png)

![Halaman 109](images/hal-110.png)

![Halaman 110](images/hal-111.png)

![Halaman 111](images/hal-112.png)

![Halaman 112](images/hal-113.png)

![Halaman 113](images/hal-114.png)

## Lampiran: Modul 4 – Employee Mgmt III & Appraisal

![Halaman 114](images/hal-115.png)

![Halaman 115](images/hal-116.png)

![Halaman 116](images/hal-117.png)

![Halaman 117](images/hal-118.png)

![Halaman 118](images/hal-119.png)

![Halaman 119](images/hal-120.png)

![Halaman 120](images/hal-121.png)

![Halaman 121](images/hal-122.png)

![Halaman 122](images/hal-123.png)

![Halaman 123](images/hal-124.png)

![Halaman 124](images/hal-125.png)

![Halaman 125](images/hal-126.png)

![Halaman 126](images/hal-127.png)

![Halaman 127](images/hal-128.png)

![Halaman 128](images/hal-129.png)

![Halaman 129](images/hal-130.png)

![Halaman 130](images/hal-131.png)

![Halaman 131](images/hal-132.png)

![Halaman 132](images/hal-133.png)

![Halaman 133](images/hal-134.png)

## Lampiran: Modul 5 – Payroll Management

![Halaman 134](images/hal-135.png)

![Halaman 135](images/hal-136.png)

![Halaman 136](images/hal-137.png)

![Halaman 137](images/hal-138.png)

![Halaman 138](images/hal-139.png)

![Halaman 139](images/hal-140.png)

![Halaman 140](images/hal-141.png)

![Halaman 141](images/hal-142.png)

![Halaman 142](images/hal-143.png)

![Halaman 143](images/hal-144.png)

![Halaman 144](images/hal-145.png)

![Halaman 145](images/hal-146.png)

![Halaman 146](images/hal-147.png)

![Halaman 147](images/hal-148.png)

![Halaman 148](images/hal-149.png)

![Halaman 149](images/hal-150.png)

![Halaman 150](images/hal-151.png)

![Halaman 151](images/hal-152.png)

![Halaman 152](images/hal-153.png)

![Halaman 153](images/hal-154.png)

