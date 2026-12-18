# Bubble Sort Nedir?
## Nerede karşılaştım
Bu konuyla Veri Yapıları ve Algoritmalar çalışırken karşılaştım.
## Ne öğrendim?
Bubble Sort en basit sıralama algoritmalarından biridir. Bir listedeki komşu elemanları sürekli karşılaştırarak ve sırası yanlış olanların yerlerini değiştirerek çalışır ancak bu basit yapısı çoğu zaman verimsiz bir algoritma olmasıyla sonuçlanır.

Bu verimsizliğin başlıca sebebi algoritmanın iç içe döngülerle çalışması ve asimetrik bir sıralama yapmasıdır.
## Örnek
```cpp
void bubbleSort(std::vector<int> &arr) {
    bool swapped = false;
    for (int i = 0; i < arr.size() - 1; i++) {
        for (int j = 0; j < arr.size() - i - 1; j++) {
            int temp = 0;
            if (arr[j] > arr[j + 1]) {
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = true;
            }
        }
        if (!swapped) {
            break;
        }
    }
}
```
## Kaynak
[GeeksforGeeks Bubble Sort](https://www.geeksforgeeks.org/dsa/bubble-sort-algorithm/)
