# MyList
public class MyList<T> {
    private T[] array;   // Elemanları tutacak dizi
    private int size;    // Şu anki eleman sayısı

    // Boş constructor -> başlangıç kapasitesi 10
    public MyList() {
        this.array = (T[]) new Object[10];
        this.size = 0;
    }

    // Kapasiteyi dışarıdan alan constructor
    public MyList(int capacity) {
        this.array = (T[]) new Object[capacity];
        this.size = 0;
    }

    // Eleman sayısını döndürür
    public int size() {
        return this.size;
    }

    // Dizinin kapasitesini döndürür
    public int getCapacity() {
        return this.array.length;
    }

    // Eleman ekleme
    public void add(T data) {
        if (size == array.length) {
            // kapasiteyi 2 katına çıkar
            T[] newArray = (T[]) new Object[array.length * 2];
            for (int i = 0; i < array.length; i++) {
                newArray[i] = array[i];
            }
            array = newArray;
        }
        array[size++] = data;
    }

    // Belirtilen indisteki değeri döndürür
    public T get(int index) {
        if (index < 0 || index >= size) {
            return null;
        }
        return array[index];
    }

    // Belirtilen indisteki değeri siler
    public T remove(int index) {
        if (index < 0 || index >= size) {
            return null;
        }
        T removed = array[index];
        for (int i = index; i < size - 1; i++) {
            array[i] = array[i + 1];
        }
        size--;
        return removed;
    }

    // Belirtilen indisteki değeri günceller
    public T set(int index, T data) {
        if (index < 0 || index >= size) {
            return null;
        }
        T oldValue = array[index];
        array[index] = data;
        return oldValue;
    }

    // Listedeki elemanları string olarak döndürür
    @Override
    public String toString() {
        if (size == 0) {
            return "[]";
        }
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < size; i++) {
            sb.append(array[i]);
            if (i != size - 1) sb.append(",");
        }
        sb.append("]");
        return sb.toString();
    }

    // Elemanın ilk bulunduğu indeksi döndürür
    public int indexOf(T data) {
        for (int i = 0; i < size; i++) {
            if (array[i].equals(data)) {
                return i;
            }
        }
        return -1;
    }

    // Elemanın son bulunduğu indeksi döndürür
    public int lastIndexOf(T data) {
        for (int i = size - 1; i >= 0; i--) {
            if (array[i].equals(data)) {
                return i;
            }
        }
        return -1;
    }

    // Liste boş mu?
    public boolean isEmpty() {
        return size == 0;
    }

    // Diziyi array olarak döndürür
    public T[] toArray() {
        T[] result = (T[]) new Object[size];
        for (int i = 0; i < size; i++) {
            result[i] = array[i];
        }
        return result;
    }

    // Listeyi temizler
    public void clear() {
        this.array = (T[]) new Object[10];
        this.size = 0;
    }

    // Alt liste oluşturur
    public MyList<T> subList(int start, int finish) {
        if (start < 0 || finish > size || start > finish) {
            return null;
        }
        MyList<T> sub = new MyList<>(finish - start);
        for (int i = start; i < finish; i++) {
            sub.add(array[i]);
        }
        return sub;
    }

    // Eleman içeriyor mu?
    public boolean contains(T data) {
        return indexOf(data) != -1;
    }

    // === Test için main metodu ===
    public static void main(String[] args) {
        MyList<Integer> liste = new MyList<>();
        System.out.println("Liste Durumu : " + (liste.isEmpty() ? "Boş" : "Dolu"));
        liste.add(10);
        liste.add(20);
        liste.add(30);
        liste.add(40);
        liste.add(20);
        liste.add(50);
        liste.add(60);
        liste.add(70);

        System.out.println("Liste Durumu : " + (liste.isEmpty() ? "Boş" : "Dolu"));
        System.out.println("Indeks : " + liste.indexOf(20));
        System.out.println("Indeks :" + liste.indexOf(100));
        System.out.println("Indeks : " + liste.lastIndexOf(20));

        Object[] dizi = liste.toArray();
        System.out.println("Object dizisinin ilk elemanı :" + dizi[0]);

        MyList<Integer> altListem = liste.subList(0, 3);
        System.out.println(altListem.toString());

        System.out.println("Listemde 20 değeri : " + liste.contains(20));
        System.out.println("Listemde 120 değeri : " + liste.contains(120));

        liste.clear();
        System.out.println(liste.toString());
    }
}
