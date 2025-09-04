# Reqres Stress Test with JMeter

Project ini berisi skenario stress test menggunakan **Apache JMeter** terhadap API publik [Reqres.in](https://reqres.in).

## 📂 Struktur Repo
```
reqres-jmeter-stresstest/
│── README.md
│── test-plans/
│   ├── reqres_test_5.jmx
│   ├── reqres_test_10.jmx
│   └── reqres_test_30.jmx
│── results/
│   ├── result_5.jtl
│   ├── result_10.jtl
│   └── result_30.jtl
│── reports/
│   ├── report_5/
│   ├── report_10/
│   └── report_30/
└── .gitignore
```

## 🎯 Tujuan
- Menguji **respon API Reqres** pada beban berbeda (5, 20, 50 user).
- Mengetahui **response time, throughput, dan error rate**.
- Menentukan titik awal bottleneck.

## ⚙️ Konfigurasi Skenario
| Skenario | Users | Ramp-up (s) | Loop Count | Total Request |
|----------|-------|-------------|-------------|---------------|
| 1        | 5     | 20          | 5           | 25            |
| 2        | 10    | 20          | 5           | 50           |
| 3        | 30    | 20          | 5           | 150           |

- **Ramp-up 20 detik** → user ditambah bertahap dalam 20 detik.
- **Loop Count 5** → setiap user mengirim 5 request.

## 🚀 Cara Menjalankan
### 1. Jalankan di GUI (Debug)
1. Buka JMeter.
2. Load salah satu file di folder `test-plans/`.
3. Klik **Start (▶)**.
4. Lihat hasil via listener (Summary Report, Aggregate Report, dll).

### 2. Jalankan di CLI (Disarankan untuk Report)
```bash
jmeter -n -t test-plans/reqres_test_5.jmx -l results/result_5.jtl -e -o reports/report_5
jmeter -n -t test-plans/reqres_test_10.jmx -l results/result_10.jtl -e -o reports/report_10
jmeter -n -t test-plans/reqres_test_30.jmx -l results/result_30.jtl -e -o reports/report_30
```

### 3. Lihat Report
Buka file:
```
reports/report_5/index.html
reports/report_10/index.html
reports/report_30/index.html
```

## 📊 Analisis
- **Skenario 5 user** → baseline (server normal).  
- **Skenario 10 user** → lihat apakah response time meningkat wajar.  
- **Skenario 30 user** → kemungkinan muncul bottleneck (stress test).  

## 📝 Catatan
- Endpoint yang digunakan berasal dari API publik `https://reqres.in/api/`.  
- Hasil test bisa berbeda tergantung koneksi internet dan kondisi server Reqres saat itu.  
