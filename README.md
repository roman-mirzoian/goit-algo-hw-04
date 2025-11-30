### Висновок із ДЗ:

Експеримент показав, що Insertion Sort працює найповільніше на великих масивах через складність O(n²). Merge Sort демонструє стабільно хорошу швидкість O(n log n), але все одно програє Timsort. Вбудований алгоритм Python sorted() і .sort() - найшвидший, оскільки поєднує сильні сторони сортування злиттям та вставками й адаптується до частково впорядкованих даних. Тому використання стандартних методів сортування в Python є найефективнішим у більшості випадків.

Нижче результат виконання скрипта порівняння:

```
Number of elements: 10
    Merge Sort: 0.000011
    Insertion Sort: 0.000005
    Timsort sorted(): 0.000002
    Timsort sort(): 0.000001


Number of elements: 100
    Merge Sort: 0.000091
    Insertion Sort: 0.000141
    Timsort sorted(): 0.000009
    Timsort sort(): 0.000006


Number of elements: 1000
    Merge Sort: 0.001331
    Insertion Sort: 0.028685
    Timsort sorted(): 0.000081
    Timsort sort(): 0.000083


Number of elements: 10000
    Merge Sort: 0.015525
    Insertion Sort: 1.403475
    Timsort sorted(): 0.001178
    Timsort sort(): 0.000931
```
