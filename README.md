# 📊 Laporan Praktikum: Analisis Data dan Visualisasi Nilai Siswa

**Nama:** Mochamad Rafa Firbiansya  
**Kelas:** XI RPL 4  
**Mata Kuliah:** Koding Kecerdasan Artifisial  
**Tanggal:** Juni 2026  
**Dataset:** nilai_siswa.xlsx

---

## Langkah Kerja Praktikum

### 1. Import Library
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
data = pd.read_excel('nilai_siswa.xlsx')
data.info()
data.head()
data.describe()
print("Rata-rata:", data['Nilai'].mean())
print("Median:", data['Nilai'].median())
print("Modus:", data['Nilai'].mode()[0])
data.groupby('Matpel')['Nilai'].agg(['max', 'min'])
