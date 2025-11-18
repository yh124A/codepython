# Batasi input hanya 5 sampai 10
batas = int(input("Masukkan batas (5 sampai 10): "))
while not(batas > 4 and batas < 11):
    batas = int(input("Masukkan batas (5 sampai 10): "))

# Masukkan nama kota dan jumlah penduduknya
nama_kota, jumlah_penduduk = [], []
for i in range(batas):
    nama_kota.append(input(f"Masukkan nama kota ke {i + 1}: "))
    jumlah_penduduk.append(int(input(f"Masukkan jumlah penduduk {nama_kota[i]}: ")))

# Tampilkan sebelum disorting
print("\nUrutan kota saat ini:")
for i in range(batas):
    print(f"{i + 1}. {nama_kota[i]}, {jumlah_penduduk[i]} orang")

# Selection sort
for i in range(batas):
    terkecil, index = jumlah_penduduk[i], i
    for j in range(i + 1, batas):
        if terkecil > jumlah_penduduk[j]:
            terkecil = jumlah_penduduk[j]
            index = j
            
    if i != index:
        nama_kota[i], nama_kota[index] = nama_kota[index], nama_kota[i]
        jumlah_penduduk[i], jumlah_penduduk[index] = jumlah_penduduk[index], jumlah_penduduk[i]

# Tampilkan sesudah disorting
print("\nUrutan kota sudah disorting:")
for i in range(batas):
    print(f"{i + 1}. {nama_kota[i]}, {jumlah_penduduk[i]} orang")
