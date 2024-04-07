Hasil data dari pengujian Horizontal Pod Autoscaler (HPA) di Kubernetes, kita akan menggunakan skenario dimana sebuah aplikasi dengan deployment `nginx` diuji beban untuk melihat bagaimana HPA melakukan scaling pod berdasarkan penggunaan CPU.

### Skenario Pengujian
- **Deployment**: `nginx`
- **Konfigurasi HPA**: Target penggunaan CPU adalah 50%, dengan minimum 1 pod dan maksimum 10 pod.
- **Beban Pengujian**: Menggunakan alat seperti Apache Bench (ab) untuk menghasilkan permintaan HTTP yang signifikan ke nginx.

### Langkah-Langkah Pengujian
1. Deploy `nginx` dan ekspos sebagai service.
2. Buat HPA untuk `nginx`.
3. Tingkatkan beban menggunakan Apache Bench.
4. Monitor HPA dan pod dengan `kubectl get hpa` dan `kubectl get pods`.

### Hasil Pengujian HPA
Berikut adalah contoh output dari beberapa langkah penting dalam pengujian:

#### 1. Pembuatan HPA
```
$ kubectl autoscale deployment nginx --cpu-percent=50 --min=1 --max=10
horizontalpodautoscaler.autoscaling/nginx autoscaled
```

#### 2. Status HPA Sebelum Beban
```
$ kubectl get hpa nginx
NAME    REFERENCE          TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
nginx   Deployment/nginx   1%/50%    1         10        1          5m
```

#### 3. Pengujian Beban
Penggunaan Apache Bench untuk mengirimkan 100.000 permintaan dengan konkurensi 100 ke service `nginx`.

#### 4. Status HPA Selama Beban
Selama beban, penggunaan CPU meningkat, memicu HPA untuk menambahkan lebih banyak pod.

```
$ kubectl get hpa nginx
NAME    REFERENCE          TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
nginx   Deployment/nginx   60%/50%    1         10        4          10m
```

#### 5. Hasil Akhir Pengujian HPA
Setelah beban stabil, HPA menyesuaikan jumlah pod untuk mencocokkan dengan kebutuhan.

```
$ kubectl get hpa nginx
NAME    REFERENCE          TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
nginx   Deployment/nginx   45%/50%   1         10        3          15m
```

### Kesimpulan
Dari pengujian di atas, kita dapat melihat bahwa HPA berhasil menanggapi peningkatan beban dengan meningkatkan jumlah replika dari 1 menjadi 4, dan kemudian menyesuaikan kembali ke 3 replika setelah beban berkurang. Ini menunjukkan bahwa HPA berfungsi sesuai dengan target penggunaan CPU yang ditetapkan.