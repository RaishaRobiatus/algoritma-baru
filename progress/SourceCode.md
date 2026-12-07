```
#include <stdio.h>
#include <time.h>

int ruangKelas[100];
int n = 100;

int linear(int cari) {
    for (int i = 0; i < n; i++) {
        if (ruangKelas[i] == cari)
        {
            return i;
        }
    }
    return -1;
}

int binary(int cari) {
    int kiri = 0;
    int kanan = n - 1;
    while (kiri <= kanan) {
        int tengah = (kiri + kanan) / 2;
        if (ruangKelas[tengah] == cari)
        {
            return tengah;
        }
        if (ruangKelas[tengah] < cari)
        {
            kiri = tengah + 1;
        }
        else
        {
            kanan = tengah - 1;
        }
    }
    return -1;
}

int main() {
    int cari;

    for (int i = 0; i < n; i++) {
        ruangKelas[i] = 100 + i;
    }

    printf("Cari ruang kelas nomor: ");
    scanf("%d", &cari);

    if (linear(cari) != -1) {
        printf("Ruang kelas %d Tersedia\n", cari);
    }
    else {
        printf("Ruang kelas %d Tidak tersedia\n", cari);
    }

    printf("\nWaktu (1000000x cari)\n");

    double mulai = clock();
    for (int i = 0; i < 10000; i++) {
        for (int j = 0; j < n; j++)
        {
            linear(ruangKelas[j]);
        }
    }
    double selesai = clock();
    double waktuLinear = (selesai - mulai) / CLOCKS_PER_SEC;

    mulai = clock();
    for (int i = 0; i < 10000; i++){
        for (int j = 0; j < n; j++)
        {
            binary(ruangKelas[j]);
        }
    }
    selesai = clock();
    double waktuBinary = (selesai - mulai) / CLOCKS_PER_SEC;

    printf("linear : %f detik\n", waktuLinear);
    printf("binary : %f detik\n", waktuBinary);
    
    printf("\nMemori tambahan\n");
    printf("linear : 4 byte\n");
    printf("binary : 12 byte\n");
    return 0;
}
```
