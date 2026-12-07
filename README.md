# <h1 align="center">Laporan Praktikum Modul 10 - Tree (Bagian Pertama)</h1>
<p align="center">AHMAD LUTHFI HABIBIE - 109082500190</p>

## Dasar Teori

### A. Konsep Rekursif<br/>
Secara harfiah, rekursif berarti suatu proses pengulangan dengan cara kesamaan-diri, yaitu proses yang memanggil dirinya sendiri [1]. Sub program rekursif terus memanggil dirinya sendiri selama kondisi pemanggilan dipenuhi, dan prinsipnya berkaitan erat dengan induksi matematika [1]. Pada literatur matematika diskrit, fungsi rekursif didefinisikan oleh dua bagian, yaitu **basis** (kondisi penghentian agar tidak terjadi *loop* tak berujung) dan **rekurens** (proses yang menggunakan hasil langkah sebelumnya) [5]. Dua bagian ini sama dengan kriteria rekursif pada modul: harus ada kondisi khusus (*special condition*) yang menghentikan pemanggilan, dan harus ada pemanggilan diri sendiri ketika kondisi khusus belum terpenuhi [1].

#### 1. Contoh Rekursif: Pangkat 2
Pangkat 2 dapat dirumuskan secara rekursif sebagai `f(0) = 1` dan `f(x) = 2 * f(x - 1)` untuk `x > 0` [1]. Jika dijalankan dengan `x = 4`, pemanggilan akan "turun" sampai `pangkat_2(0)` yang bernilai 1, kemudian hasilnya "naik" kembali dengan dikalikan 2 pada setiap tingkat: `2 * (2 * (2 * (2 * 1)))` = 16 [1].

#### 2. Kelebihan dan Kekurangan Rekursif
Rekursif menyederhanakan solusi sehingga program menjadi lebih singkat dan mudah dimengerti [1]. Kekurangannya, rekursif memerlukan memori lebih banyak untuk menyimpan *activation record* dan variabel lokal, serta waktu lebih banyak untuk mengelola *activation record* tersebut [1]. Modul menyarankan rekursif dipakai jika penyelesaian iteratif sulit dilakukan, efisiensi rekursif sudah memadai, atau efisiensi bukan masalah dibandingkan kejelasan logika program [1].

### B. Konsep Tree<br/>
*Tree* (pohon) adalah struktur data **non-linear**, berbeda dengan *list*, *stack*, dan *queue* yang bersifat linear [1]. Sebuah *tree* T bisa kosong (*empty tree*), atau memiliki tepat satu *node* tanpa pendahulu yang disebut akar (*root*), sedangkan semua *node* lainnya hanya memiliki satu *node* pendahulu [1]. Struktur data pohon biner juga bersifat rekursif karena setiap simpul dapat dianggap sebagai akar dari sebuah subpohon; pohon biner didefinisikan dengan basis "pohon kosong adalah pohon biner" dan rekurens "jika T1 dan T2 adalah pohon biner, maka pohon dengan T1 dan T2 sebagai subpohon juga pohon biner" [5][7]. Karena itulah hampir semua operasi pada *tree* sangat cocok ditulis secara rekursif [3][6].

#### 1. Terminologi Tree
Berdasarkan Gambar 10-1 pada modul, terminologi dasar *tree* adalah sebagai berikut [1].

| Istilah | Penjelasan |
|---|---|
| *Child* dan *parent* | B, C, D adalah anak dari A; A adalah orangtua dari B, C, D |
| *Path* (lintasan) | Lintasan A ke J adalah A, B, E, J dengan panjang lintasan 3 |
| *Sibling* | *Node* yang satu orangtua, misalnya E dan F; G bukan *sibling* E karena orangtuanya berbeda |
| *Degree* | Jumlah anak sebuah *node*; derajat pohon adalah derajat maksimum semua *node* |
| *Leaf* (daun) | *Node* berderajat nol atau tanpa anak |
| *Internal node* | *Node* yang mempunyai anak |
| *Height* / *depth* | Jumlah maksimum *node* pada cabang *tree* (pohon pada Gambar 10-1 bertinggi 4) |

### C. Jenis-Jenis Tree dan Binary Search Tree<br/>
Modul membagi *tree* menjadi beberapa jenis, yaitu *ordered tree*, *binary tree* (*complete*, *extended*, *binary search tree*), *AVL tree*, dan *heap tree* [1]. Pada *binary tree*, setiap *node* hanya boleh memiliki maksimum 2 *child* tanpa pengecualian [1].

*Binary Search Tree* (BST) adalah *binary tree* terurut dengan ketentuan semua *left child* lebih kecil daripada *parent*-nya dan semua *right child* lebih besar daripada *parent*-nya [1]. Sifat ini bisa ditulis sebagai *left child* < *parent* < *right child* [6]. Karena keterurutan itulah BST menjadi pohon yang paling sering dipakai untuk operasi pencarian, penyisipan, dan penghapusan, serta lebih cepat dibandingkan struktur data lain seperti *array* tidak terurut [4]. Pencarian pada BST umumnya ditulis dengan algoritma rekursif untuk menghindari kerumitan algoritma [6], dan dengan pencarian rekursif ini BST dapat dimanfaatkan untuk data yang sangat besar [4]. *AVL tree* merupakan BST yang selisih tinggi *subtree* kiri dan kanannya maksimum 1 [1].

#### 1. Operasi pada Binary Search Tree
Operasi-operasi BST yang dibahas pada modul adalah sebagai berikut [1].

| Operasi | Penjelasan |
|---|---|
| *Insert* | Jika nilai yang disisipkan lebih kecil dari *node* saat ini, sisipkan pada *left subtree*; jika lebih besar, sisipkan pada *right subtree* |
| *Update* | Jika posisi *node* setelah diubah tidak sesuai ketentuan BST, dilakukan proses regenerasi agar kriteria BST tetap terpenuhi |
| *Search* | Pointer dimulai dari *root*, lalu pindah ke *child* kiri jika nilai dicari lebih kecil, atau ke *child* kanan jika lebih besar, sampai ketemu atau pointer bernilai `NULL` |
| *Delete* | *Leaf* langsung dihapus; *node* dengan 1 *child* digantikan oleh *child*-nya; *node* dengan 2 *child* digantikan oleh *node* terkecil dari *right subtree* atau *node* terbesar dari *left subtree* |
| *Most-left* | *Node* paling kiri, yaitu nilai terkecil pada BST, diperoleh dengan mengikuti *left child* dari *root* sampai tidak ada *left child* lagi |
| *Most-right* | *Node* paling kanan, yaitu nilai terbesar pada BST, diperoleh dengan mengikuti *right child* dari *root* sampai tidak ada *right child* lagi |

Pada operasi *delete* untuk *node* dengan dua *child*, ada dua pilihan pengganti yang sama-sama menjaga sifat BST: *predecessor* (`mostRight` dari *left subtree*, nilai terbesar di sisi kiri) atau *successor* (`mostLeft` dari *right subtree*, nilai terkecil di sisi kanan). Kode guided pada praktikum ini memakai *successor*.

### D. Traversal pada Binary Tree<br/>
*Traversal* adalah proses mengunjungi setiap *node* pada *tree* dengan urutan tertentu. Jika *root* adalah R, *subtree* kiri T1, dan *subtree* kanan T2, maka modul mendefinisikan tiga jenis *traversal* sebagai berikut [1].

| Traversal | Urutan | Contoh pada Gambar 10-13 modul |
|---|---|---|
| *Pre-order* | R, T1, T2 | 1-2-5-10-7-4-8-9 |
| *In-order* | T1, R, T2 | 10-5-2-7-1-8-4-9 |
| *Post-order* | T1, T2, R | 10-5-7-2-8-9-4-1 |

Struktur *tree* yang rekursif membuat algoritma *traversal* secara alami juga rekursif [8]. Penelitian yang membandingkan kunjungan *pre-order*, *in-order*, dan *post-order* pada pencarian data di *binary tree* [2] menunjukkan bahwa pemilihan urutan kunjungan merupakan bagian penting dalam pemrosesan data pada *tree*. Pada BST, *in-order* menghasilkan data yang terurut menaik, sedangkan *post-order* cocok untuk menghapus seluruh *tree* karena anak dihapus lebih dulu sebelum orangtuanya [7].

Karena `Nil` pada modul didefinisikan sebagai `NULL`, setiap fungsi rekursif pada *tree* memakai pengecekan `root == Nil` sebagai kondisi khusus (basis) yang menghentikan rekursi, sedangkan pemanggilan ke `left` dan `right` menjadi bagian rekurens [1][5].

## Guided 

### Guided 1 - Binary Search Tree (BST) dengan Menu Interaktif

#### 1. bst.h

```C++
//bst.h (GUIDED)
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
File `bst.h` berisi spesifikasi tipe data dan prototipe seluruh primitif BST [1]. `struct BST` menyimpan `angka` sebagai data serta `left` dan `right` sebagai penunjuk ke *child* kiri dan kanan, sedangkan `typedef struct BST *node` membuat `node` menjadi tipe *pointer* ke elemen *tree*. `typedef node BinTree` membuat `BinTree` menjadi alias untuk `node`, sehingga satu variabel `BinTree` cukup untuk mewakili seluruh *tree* karena *tree* diwakili oleh alamat *root*-nya. Makro `#define Nil NULL` menjadi nilai *pointer* kosong, dan baris `#ifndef`, `#define`, `#endif` berfungsi sebagai *header guard*. Parameter `BinTree &tree` pada `createTree`, `insertNode`, `deleteNode`, dan `deleteTree` memakai referensi karena fungsi-fungsi itu dapat mengubah alamat *root*, sedangkan fungsi penelusuran seperti `searchByData`, `preOrder`, `inOrder`, `postOrder`, `size`, dan `height` cukup menerima parameter nilai karena hanya membaca *tree*.

#### 2. bst.cpp

```C++
//bst.cpp (GUIDED)
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
File `bst.cpp` berisi realisasi seluruh primitif BST. `isEmpty` bernilai benar jika `tree == Nil`, `createTree` mengisi `tree` dengan `Nil` sehingga terbentuk *tree* kosong, `alokasi` membuat `node` baru dengan `new` lalu mengisi `angka` dan mengosongkan `left` serta `right`, dan `dealokasi` mengembalikan memori dengan `delete` [1].

**Insert.** `insertNode` bersifat rekursif. Kondisi khusus (basis) adalah `tree == Nil`: pada posisi kosong itulah `nodeBaru` dipasang dan pesan sukses dicetak. Jika belum kosong, nilai `nodeBaru` dibandingkan dengan `tree->angka`; nilai yang lebih kecil dikirim ke `insertNode(tree->left, ...)` dan yang lebih besar ke `insertNode(tree->right, ...)` sesuai aturan *insert* BST pada modul [1]. Karena parameter `tree` berupa referensi, pada pemanggilan `insertNode(tree->left, ...)` yang diubah adalah *pointer* `left` milik *parent* itu sendiri, sehingga tidak perlu mengembalikan nilai seperti contoh `insert` pada modul. Nilai yang sama dengan `tree->angka` tidak masuk ke cabang manapun sehingga data duplikat diabaikan.

**Search.** `searchByData` memakai perulangan `while` (iteratif), bukan rekursif. *Pointer* `nodeBantu` dimulai dari *root*, lalu berpindah ke kiri jika angka dicari lebih kecil dan ke kanan jika lebih besar, sama seperti algoritma pencarian pada modul [1]. Di setiap perpindahan, `parent` menyimpan *node* sebelumnya sehingga setelah data ketemu program dapat menampilkan *parent*, *sibling* (anak lain dari *parent* yang sama), serta *child* kiri dan kanan. Jika `parent == Nil` berarti data yang dicari adalah *root*, dan jika *child* atau *sibling* tidak ada, program menampilkan tanda `-`.

**Traversal.** `preOrder`, `inOrder`, dan `postOrder` hanya berbeda pada posisi baris `cout` terhadap dua pemanggilan rekursifnya. *Pre-order* mencetak *root* lebih dulu (root - kiri - kanan), *in-order* mencetak *root* di antara kedua *subtree* (kiri - root - kanan), dan *post-order* mencetak *root* paling akhir (kiri - kanan - root), sesuai definisi pada modul [1]. Pada ketiganya, `tree == Nil` menjadi basis yang menghentikan rekursi.

**Delete.** `deleteNode` mencari *node* secara rekursif dengan membandingkan `angka` dan `tree->angka`; jika sampai `Nil` fungsi mengembalikan `false` karena data tidak ada. Setelah ditemukan, ada empat kasus. Kasus 1 (*leaf*): *node* dilepas dan `tree = Nil`. Kasus 2 (hanya punya *right child*) dan kasus 3 (hanya punya *left child*): *child* langsung menggantikan posisi *parent*, sesuai ketentuan *delete* pada modul [1]. Kasus 4 (dua *child*): program mengambil `mostLeft(tree->right)` sebagai *successor*, menyalin nilainya ke *node* saat ini, lalu menghapus *successor* tersebut dari *right subtree* melalui pemanggilan rekursif. Karena *successor* adalah *node* paling kiri, ia paling banyak memiliki satu *right child*, sehingga penghapusannya pasti jatuh ke kasus 1 atau kasus 2. `dealokasi(tmp)` dipanggil setelah `tree` dialihkan agar memori tidak bocor.

**Fungsi lain.** `mostRight` menelusuri `right` sampai *node* tanpa *right child* (nilai terbesar), sedangkan `mostLeft` menelusuri `left` sampai *node* tanpa *left child* (nilai terkecil) [1]. Keduanya mengasumsikan `tree` tidak kosong, sehingga pemanggilnya (`main.cpp`) harus mengecek `isEmpty` lebih dulu. `deleteTree` menghapus seluruh *tree* secara *post-order*: *subtree* kiri dan kanan dihapus dulu, baru *root*-nya, supaya anak tidak hilang sebelum orangtuanya dilepas [7]. `size` menghitung jumlah *node* dengan rumus rekursif `1 + size(kiri) + size(kanan)`, dan `height` mengembalikan `1 + max(height(kiri), height(kanan))` dengan nilai `-1` untuk *tree* kosong, sehingga satu *node* tunggal memiliki `height` 0 (tinggi dihitung dalam jumlah sisi/*edge*). Perlu diperhatikan bahwa modul menghitung tinggi dalam jumlah *node* (Gambar 10-1 bertinggi 4), sehingga hasil `height` pada program ini selalu lebih kecil 1 dari penghitungan versi modul. Baris `cout << endl;` setelah blok `if-else` pada `size` dan `height` tidak pernah dieksekusi karena berada setelah `return`, sehingga tidak berpengaruh pada keluaran.

#### 3. main.cpp

```C++
//main.cpp (GUIDED)
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
### Output Guided 1 :

##### Output 1
![Screenshot Output Guided 1_1](guided1.png)

File `main.cpp` berperan sebagai *driver* berbentuk menu interaktif dengan perulangan `do-while` yang berhenti ketika pengguna memilih `0`. Program diawali dengan `createTree(tree)` sehingga *tree* kosong, lalu setiap pilihan menu ditangani oleh `switch`. Hampir semua pilihan mengecek `isEmpty(tree)` terlebih dahulu dan menampilkan "Tree kosong!" jika belum ada data. Pengecekan ini wajib khususnya untuk `mostRight` dan `mostLeft` karena keduanya langsung membaca `tree->right` dan `tree->left` dan akan *error* jika `tree` bernilai `Nil`. Pada pilihan 1, `insertNode(tree, alokasi(angka))` mengalokasikan *node* lalu langsung menyisipkannya.

Program dikompilasi dengan `g++ bst.cpp main.cpp -o bst` tanpa pesan *error*, lalu dijalankan dengan `./bst`. Pengujian memasukkan angka 50, 30, 70, 20, 40, 60, 80 berurutan sehingga terbentuk BST seimbang dengan 50 sebagai *root*, 30 dan 70 sebagai anaknya, serta 20, 40, 60, 80 sebagai daun. Agar ringkas, tampilan daftar menu yang berulang tidak ditulis ulang pada hasil di bawah; hanya baris `pilihan anda` dan hasil tiap pilihan yang ditampilkan.

```
pilihan anda : 1   -> Masukkan angka: 50
Node 50 berhasil ditambahkan ke dalam tree!
(angka 30, 70, 20, 40, 60, 80 dimasukkan dengan cara yang sama,
 masing-masing menampilkan "Node ... berhasil ditambahkan ke dalam tree!")

pilihan anda : 4
PreOrder : 50 - 30 - 20 - 40 - 70 - 60 - 80 - 

pilihan anda : 5
InOrder : 20 - 30 - 40 - 50 - 60 - 70 - 80 - 

pilihan anda : 6
PostOrder : 20 - 40 - 30 - 60 - 80 - 70 - 50 - 

pilihan anda : 7
Size Tree = 7

pilihan anda : 8
Height Tree = 2

pilihan anda : 9
Mostright : 80

pilihan anda : 10
Mostleft : 20

pilihan anda : 3   -> Masukkan angka yang ingin dicari: 30
Data ditemukan didalam tree!
Data Angka : 30
Parent : 50
Sibling : 70
Child kiri : 20
Child kanan : 40

pilihan anda : 3   -> Masukkan angka yang ingin dicari: 99
Data tidak ditemukan

pilihan anda : 2   -> Masukkan angka yang ingin dihapus: 50
Data 50 berhasil dihapus!

pilihan anda : 5
InOrder : 20 - 30 - 40 - 60 - 70 - 80 - 

pilihan anda : 2   -> Masukkan angka yang ingin dihapus: 99
Data 99 tidak ditemukan!

pilihan anda : 11
Seluruh tree berhasil dihapus!

pilihan anda : 4
Tree kosong!

pilihan anda : 0
Keluar dari program...
```

Hasil *traversal* sesuai dengan teori. *In-order* menghasilkan data terurut menaik `20 - 30 - 40 - 50 - 60 - 70 - 80`, yang membuktikan sifat BST bahwa *left child* < *parent* < *right child* [1][7]. `Height Tree = 2` karena jalur terpanjang dari 50 ke daun (misalnya 50 → 30 → 20) memiliki dua sisi; dalam penghitungan modul berbasis jumlah *node* nilainya 3. `Mostleft = 20` dan `Mostright = 80` sesuai konsep nilai terkecil dan terbesar pada BST [1]. Pada pencarian angka 30, *parent*-nya 50, *sibling*-nya 70, dan *child*-nya 20 serta 40, sesuai bentuk *tree*. Pada penghapusan angka 50 yang merupakan *root* dengan dua *child* (kasus 4), `mostLeft` dari *right subtree* adalah 60 sehingga 60 menggantikan 50, dan *in-order* sesudahnya menjadi `20 - 30 - 40 - 60 - 70 - 80`, yaitu tetap terurut. Penghapusan angka 99 mengembalikan `false` karena tidak ada di *tree*. Satu hal yang perlu diperhatikan: jika pengguna memasukkan angka duplikat pada menu 1, `insertNode` mengabaikannya tanpa pesan, sedangkan *node* hasil `alokasi` tidak pernah dipasang atau dilepas sehingga memori tersebut bocor; hal ini tidak berpengaruh pada keluaran program tetapi dapat diperbaiki dengan memanggil `dealokasi` pada kasus duplikat.

### Guided 2 - Fungsi Rekursif Pangkat 2

#### 1. rekursif.h

```C++
//rekursif.h (GUIDED)
#ifndef REKURSIF_H
#define REKURSIF_H

// Deklarasi fungsi rekursif pangkat 2
int pangkat_2(int x);

#endif
```
File `rekursif.h` hanya berisi satu prototipe, yaitu `int pangkat_2(int x)`, beserta *header guard* `#ifndef`, `#define`, `#endif`. Fungsi ini merupakan versi C++ dari algoritma `pangkat_2` pada modul yang menerima pangkat `x` dan mengembalikan hasil 2 pangkat `x` [1].

#### 2. rekursif.cpp

```C++
//rekursif.cpp (GUIDED)
#include "rekursif.h"

//Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case).
    if (x == 0) {
        return 1;
    }
    //Pemanggilan fungsi itu sendiri (recursive case).
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```
File `rekursif.cpp` menerapkan rumus `f(0) = 1` dan `f(x) = 2 * f(x - 1)` untuk `x > 0` [1]. Bagian `if (x == 0) return 1;` adalah kondisi khusus (*base case*) yang menghentikan pemanggilan, sedangkan `return 2 * pangkat_2(x - 1);` adalah pemanggilan diri sendiri (*recursive case*) dengan parameter yang makin mendekati basis, sehingga kedua kriteria rekursif pada modul terpenuhi [1][5]. Jika dijalankan dengan `x = 4`, urutan pemanggilannya adalah `pangkat_2(4)` → `2 * pangkat_2(3)` → `2 * (2 * pangkat_2(2))` → `2 * (2 * (2 * pangkat_2(1)))` → `2 * (2 * (2 * (2 * pangkat_2(0))))`, kemudian setelah `pangkat_2(0)` mengembalikan 1, nilai dihitung dari dalam: `2 * 1 = 2`, `2 * 2 = 4`, `2 * 4 = 8`, `2 * 8 = 16`, persis seperti penelusuran pada modul [1]. Setiap pemanggilan menyimpan *activation record* pada *stack*, sehingga untuk `x` sangat besar rekursif ini memakai memori sebanding dengan `x` [1].

#### 3. main.cpp

```C++
//main.cpp (GUIDED)
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;
    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x: ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
    } else {
        cout << "2^" << x << " = " << pangkat_2(x) << endl;
    }

    return 0;
}
```
### Output Guided 2 :

##### Output 2
![Screenshot Output Guided 2_1](guided2.png)

File `main.cpp` membaca nilai `x` dari pengguna. Pengecekan `x < 0` diperlukan karena rumus pada modul hanya didefinisikan untuk `x >= 0`; tanpa pengecekan ini, `pangkat_2` dengan `x` negatif tidak akan pernah mencapai `x == 0` sehingga rekursi tidak berhenti dan program *crash* karena *stack overflow*. Program dikompilasi dengan `g++ rekursif.cpp main.cpp -o rekursif` tanpa pesan *error* dan dijalankan dengan `./rekursif`. Tiga pengujian yang dilakukan menghasilkan keluaran berikut.

```
Menghitung pangkat 2 secara rekursif
Masukkan nilai x: 4
2^4 = 16

Menghitung pangkat 2 secara rekursif
Masukkan nilai x: 10
2^10 = 1024

Menghitung pangkat 2 secara rekursif
Masukkan nilai x: -3
Nilai x harus lebih besar atau sama dengan 0.
```

Hasil `2^4 = 16` sama dengan hasil penelusuran manual pada modul [1]. Tipe `int` hanya cukup untuk `x` sampai 30 karena `2^31` melebihi batas `int` 32-bit, sehingga untuk `x` yang lebih besar perlu tipe `long long`.

## Unguided 

### 1. ADT Binary Search Tree menggunakan Linked List (Insert, Find, dan Print In-order)

**bstree.h**
```C++
//bstree.h soal_1 (UNGUIDED)
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);

void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

#endif
```

**bstree.cpp**
```C++
//bstree.cpp soal_1 (UNGUIDED)
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info  = x;
    p->left  = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}
```

**main.cpp**
```C++
//main.cpp soal_1 (UNGUIDED)
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    cout << endl;
    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Screenshot Output Unguided 1_1](soal1.png)

Program ini mengerjakan soal latihan nomor 1 modul 10, yaitu membuat ADT *Binary Search Tree* dengan *linked list* pada file `bstree.h` dan `bstree.cpp`, lalu mengujinya pada `main.cpp` [1]. Pada `bstree.h`, `infotype` didefinisikan sebagai `int`, `address` sebagai *pointer* ke `Node`, dan `struct Node` berisi `info`, `left`, dan `right`, sesuai spesifikasi ADT pada soal. Prototipe yang dideklarasikan adalah `alokasi`, `insertNode`, `findNode`, dan `printInorder` sebagaimana diminta soal, ditambah satu fungsi pembungkus `InOrder` karena `main.cpp` pada modul (Gambar 10-14) memanggil `InOrder(root)`, sedangkan ADT pada soal bernama `printInorder`.

Di `bstree.cpp`, `alokasi` membuat `Node` baru dengan `info = x` dan kedua *child* `Nil`. `insertNode` bersifat rekursif dengan parameter `address &root`: jika `root == Nil` (basis), *node* baru dialokasikan dan dipasang pada posisi tersebut; jika `x < root->info`, *insert* dilanjutkan ke `root->left`; jika `x > root->info`, dilanjutkan ke `root->right` [1]. Nilai yang sama tidak dimasukkan lagi sehingga BST tidak memiliki data ganda. `findNode` juga rekursif dan mengikuti algoritma pencarian pada modul: jika `root == Nil` atau `root->info == x` fungsi mengembalikan `root` (alamat *node* yang ditemukan atau `Nil` jika tidak ada), jika `x` lebih kecil pencarian dilanjutkan ke kiri, dan jika lebih besar ke kanan [1][6]. `printInorder` mencetak *subtree* kiri, lalu `info` *root*, lalu *subtree* kanan, sehingga data tampil terurut menaik [1][7]. `InOrder` hanya meneruskan pemanggilan ke `printInorder`.

Pada `main.cpp`, delapan angka dimasukkan berurutan: 1, 2, 6, 4, 5, 3, 6, 7. Bentuk *tree* yang terbentuk adalah sebagai berikut.

```
1
 \
  2
   \
    6
   / \
  4   7
 / \
3   5
```

Angka 1 menjadi *root*, 2 menjadi *right child* 1, 6 menjadi *right child* 2, 4 menjadi *left child* 6 (karena 4 < 6), 5 menjadi *right child* 4, 3 menjadi *left child* 4, dan 7 menjadi *right child* 6. `insertNode(root, 6)` yang kedua diabaikan karena 6 sudah ada. Program dikompilasi dengan `g++ bstree.cpp main.cpp -o bstree` tanpa pesan *error*, lalu dijalankan dengan `./bstree`. Hasil keluarannya adalah sebagai berikut.

```
Hello world!
1 - 2 - 3 - 4 - 5 - 6 - 7 - 
```

Hasil ini sama dengan contoh keluaran pada modul (Gambar 10-15) [1]. Data muncul terurut menaik walaupun urutan *insert*-nya acak, dan angka 6 yang diinput dua kali hanya muncul sekali, yang membuktikan sifat BST bahwa hasil *in-order* selalu terurut dan tidak menyimpan data ganda pada implementasi ini.

### 2. Menghitung Jumlah Node, Total Info, dan Kedalaman BST

**bstree.h**
```C++
//bstree.h soal_2 (UNGUIDED)
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);
int hitungNode(address root);
int hitungTotal(address root);

#endif
```

**bstree.cpp**
```C++
//bstree.cpp soal_2 (UNGUIDED)
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info  = x;
    p->left  = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    start += root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);
    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri  = hitungKedalaman(root->left,  start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri > kanan) ? kiri : kanan;
}

int hitungNode(address root)  { return hitungJumlahNode(root); }
int hitungTotal(address root) { return hitungTotalInfo(root, 0); }
```

**main.cpp**
```C++
//main.cpp soal_2 (UNGUIDED)
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungNode(root) << endl;
    cout << "total : " << hitungTotal(root) << endl;
    return 0;
}
```
### Output Unguided 2 :

##### Output 2
![Screenshot Output Unguided 2_1](soal2.png)

Program ini mengerjakan soal latihan nomor 2 modul 10, yaitu menambahkan fungsi rekursif untuk menghitung jumlah *node*, total nilai `info`, dan kedalaman maksimal BST [1]. Struktur data dan fungsi dasar (`alokasi`, `insertNode`, `findNode`, `printInorder`) sama dengan soal 1; yang bertambah hanya tiga fungsi hitung beserta dua fungsi pembungkus `hitungNode` dan `hitungTotal`. Pembungkus ini dibuat karena `main.cpp` pada modul (Gambar 10-16) memanggil `hitungNode(root)` dan `hitungTotal(root)`, sedangkan soal mendefinisikan fungsinya dengan nama `hitungJumlahNode` dan `hitungTotalInfo(root, start)`.

`hitungJumlahNode` menerapkan rumus rekursif yang sama dengan `size` pada guided: basisnya `root == Nil` mengembalikan 0, dan rekurensnya `1 + hitungJumlahNode(kiri) + hitungJumlahNode(kanan)`, yaitu satu untuk *node* saat ini ditambah jumlah *node* kedua *subtree* [1][5]. `hitungTotalInfo` memakai parameter `start` sebagai penampung akumulasi: ketika `root == Nil` fungsi mengembalikan `start` apa adanya, dan jika tidak, `info` *node* saat ini ditambahkan ke `start`, lalu nilai itu diteruskan ke penelusuran *subtree* kiri dan hasilnya diteruskan lagi ke *subtree* kanan. Dengan begitu `start` selalu membawa jumlah sementara sepanjang penelusuran, dan pemanggilan awal harus memakai `start = 0` (pada `hitungTotal`). `hitungKedalaman` juga memakai `start` sebagai penghitung tingkat: ketika `root == Nil` fungsi mengembalikan `start`, dan jika tidak, kedalaman *subtree* kiri dan kanan dihitung dengan `start + 1`, lalu hasil yang lebih besar yang dikembalikan. Karena dipanggil dengan `start = 0`, nilai yang dikembalikan adalah jumlah *node* pada jalur terpanjang dari *root* ke daun. Ini sama dengan definisi tinggi pada modul (jumlah maksimum *node* pada cabang *tree*) [1], sehingga satu *node* tunggal berkedalaman 1, berbeda dengan fungsi `height` pada guided yang menghitung jumlah sisi.

`main.cpp` memakai 8 `insertNode` yang sama dengan soal 1, sehingga *tree*-nya sama (lihat gambar pada soal 1). Program dikompilasi dengan `g++ bstree.cpp main.cpp -o bstree` tanpa pesan *error*, lalu dijalankan dengan `./bstree`. Hasil keluarannya adalah sebagai berikut.

```
Hello world!
1 - 2 - 3 - 4 - 5 - 6 - 7 - 
kedalaman : 5
jumlah node : 7
total : 28
```

Hasil ini sama dengan contoh keluaran pada modul (Gambar 10-17) [1]. Jumlah *node* 7 sesuai dengan tujuh angka unik yang tersimpan (angka 6 kedua tidak disimpan). Total `info` adalah 1 + 2 + 3 + 4 + 5 + 6 + 7 = 28. Kedalaman 5 berasal dari jalur terpanjang 1 → 2 → 6 → 4 → 5 (atau 1 → 2 → 6 → 4 → 3), yaitu lima *node*. Nilai ini juga menunjukkan bahwa *tree* hasil urutan *insert* tersebut tidak seimbang: 7 *node* yang pada *tree* seimbang cukup bertinggi 3 justru bertinggi 5, sehingga operasi pencarian dan *insert* yang bergantung pada tinggi pohon menjadi lebih lambat dibanding *tree* seimbang [9].

### 3. Print Tree secara Pre-order dan Post-order

**bstree.h**
```C++
//bstree.h soal_3 (UNGUIDED)
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void printPreorder(address root);
void printPostorder(address root);

#endif
```

**bstree.cpp**
```C++
//bstree.cpp soal_3 (UNGUIDED)
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info  = x;
    p->left  = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}
```

**main.cpp**
```C++
//main.cpp soal_3 (UNGUIDED)
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    printPreorder(root);
    cout << endl;

    cout << "Post-order : ";
    printPostorder(root);
    cout << endl;
    return 0;
}
```
### Output Unguided 3 :

##### Output 3
![Screenshot Output Unguided 3_1](soal3.png)

Program ini mengerjakan soal latihan nomor 3 modul 10, yaitu mencetak *tree* pada Gambar 10-18 secara *pre-order* dan *post-order* [1]. `bstree.h` dan `bstree.cpp` pada soal ini sama dengan ADT soal 1, dengan dua fungsi tambahan, yaitu `printPreorder` dan `printPostorder`. Kedua fungsi ini rekursif dan hanya berbeda pada posisi `cout`: `printPreorder` mencetak `info` *root* lebih dulu, lalu menelusuri *subtree* kiri, lalu kanan (R, T1, T2), sedangkan `printPostorder` menelusuri *subtree* kiri, lalu kanan, baru mencetak `info` *root* (T1, T2, R), sesuai definisi *traversal* pada modul [1][8]. Basis keduanya adalah `root == Nil` sehingga rekursi berhenti di ujung cabang.

Pada `main.cpp`, urutan *insert* dipilih agar BST yang terbentuk sama dengan Gambar 10-18, yaitu 6, 4, 7, 2, 5, 1, 3. Angka 6 menjadi *root*, 4 menjadi *left child* 6, 7 menjadi *right child* 6, 2 menjadi *left child* 4, 5 menjadi *right child* 4, 1 menjadi *left child* 2, dan 3 menjadi *right child* 2. Bentuk *tree*-nya adalah sebagai berikut.

```
        6
       / \
      4   7
     / \
    2   5
   / \
  1   3
```

Program dikompilasi dengan `g++ bstree.cpp main.cpp -o bstree` tanpa pesan *error*, lalu dijalankan dengan `./bstree`. Hasil keluarannya adalah sebagai berikut.

```
Pre-order  : 6 - 4 - 2 - 1 - 3 - 5 - 7 - 
Post-order : 1 - 3 - 2 - 5 - 4 - 7 - 6 - 
```

Hasil ini dapat diverifikasi secara manual. Pada *pre-order*, *root* 6 dicetak dahulu, lalu *subtree* kiri yang berakar di 4 (4, lalu *subtree* 2 yaitu 2-1-3, lalu 5), kemudian *subtree* kanan (7), sehingga hasilnya `6 - 4 - 2 - 1 - 3 - 5 - 7`. Pada *post-order*, *subtree* kiri berakar di 4 dicetak lebih dulu dengan anak mendahului orangtuanya (1, 3, 2, lalu 5, lalu 4), kemudian *subtree* kanan (7), dan *root* 6 dicetak paling akhir, sehingga hasilnya `1 - 3 - 2 - 5 - 4 - 7 - 6`. Pada kedua hasil, 6 muncul paling awal pada *pre-order* dan paling akhir pada *post-order*, yang menunjukkan perbedaan utama kedua jenis *traversal* tersebut [1][2].

## Kesimpulan
Dari praktikum Modul 10 dapat disimpulkan bahwa fungsi rekursif adalah fungsi yang memanggil dirinya sendiri dan harus memiliki dua bagian, yaitu kondisi khusus (basis) yang menghentikan pemanggilan dan pemanggilan diri sendiri (rekurens) dengan parameter yang makin mendekati basis. Rekursif membuat kode lebih ringkas, tetapi memerlukan memori dan waktu tambahan untuk *activation record*. *Tree* adalah struktur data non-linear yang secara alami bersifat rekursif, sehingga hampir seluruh operasinya ditulis secara rekursif. *Binary Search Tree* adalah *binary tree* terurut dengan aturan *left child* lebih kecil dan *right child* lebih besar dari *parent*-nya, sehingga operasi *insert*, *search*, dan *delete* dapat mengikuti satu cabang saja pada tiap tingkat. Pada bagian guided, BST berhasil mengelola operasi *insert*, *search*, *delete* (empat kasus), *traversal*, `size`, `height`, `mostLeft`, `mostRight`, dan `deleteTree` melalui menu interaktif, dan fungsi rekursif `pangkat_2` berhasil menghitung 2 pangkat `x`. Pada bagian unguided, ADT BST berhasil diimplementasikan dengan `alokasi`, `insertNode`, `findNode`, dan `printInorder`, fungsi rekursif `hitungJumlahNode`, `hitungTotalInfo`, dan `hitungKedalaman` menghasilkan keluaran yang sama dengan contoh pada modul (Gambar 10-17), serta *traversal pre-order* dan *post-order* berhasil mencetak *tree* pada Gambar 10-18 dengan urutan yang sesuai teori. Praktikum ini juga menunjukkan bahwa bentuk BST bergantung pada urutan *insert*, sehingga urutan data yang sudah hampir terurut menghasilkan *tree* yang tinggi dan kurang efisien.

## Referensi
[1] Laboratorium Informatika, Fakultas Informatika, Telkom University. (t.t.). "Modul 10: Tree (Bagian Pertama)", Modul Praktikum Struktur Data. Bandung: Telkom University.
<br>[2] Side, S. (2014). "Comparison of Pre Order, In Order, and Post Order Visits on Searching Data on Binary Tree". Jurnal Matematika dan Statistika serta Aplikasinya (Jurnal MSA), 2(2). Jurusan Matematika FMIPA Universitas Negeri Makassar. Diakses melalui https://garuda.kemdiktisaintek.go.id/documents/detail/388635.
<br>[3] Hakim, L. (t.t.). "Operasi Logika pada General Tree Menggunakan Fungsi Rekursif". Politeknik Negeri Banyuwangi. Diakses melalui https://poliwangi.academia.edu/LutfiHakim.
<br>[4] Program Studi Teknik Informatika, STEI Institut Teknologi Bandung. (2018). "Makalah Matematika Diskrit: Binary Search Tree dan Pencarian Rekursif pada Kamus", Makalah-Matdis-2018-016. Diakses melalui https://informatika.stei.itb.ac.id/~rinaldi.munir/Matdis/2018-2019/Makalah/Makalah-Matdis-2018-016.pdf.
<br>[5] Program Studi Teknik Informatika, STEI Institut Teknologi Bandung. (2024). "Makalah IF1220 Matematika Diskrit: Rekursi dan Struktur Rekursif", Makalah-IF1220-Matdis-2024 (135). Diakses melalui https://informatika.stei.itb.ac.id/~rinaldi.munir/Matdis/2024-2025/Makalah/Makalah-IF1220-Matdis-2024%20(135).pdf.
<br>[6] Erzed, N. (2019). "Pohon Biner dan Pohon Pencarian Biner", Modul Struktur Data, Pertemuan XIII. Teknik Informatika, Universitas Esa Unggul. Diakses melalui https://lms-paralel.esaunggul.ac.id/mod/resource/view.php?id=124708.
<br>[7] Department of Computer Science, University of Maryland. (t.t.). "CMSC 420: Trees", Lecture Notes. Diakses melalui https://www.math.umd.edu/~immortal/CMSC420/notes/trees.pdf.
<br>[8] School of Computer Science, University of Central Florida. (t.t.). "Trees 1: Traversal of Binary Trees", COP 3502H. Diakses melalui https://www.cs.ucf.edu/courses/cop3502h.02/trees1.pdf.
<br>[9] Program Studi Teknik Informatika, STEI Institut Teknologi Bandung. (2017). "Makalah Matematika Diskrit: Pohon AVL dan Pohon Merah-Hitam", Makalah-Matdis-2017-144. Diakses melalui https://informatika.stei.itb.ac.id/~rinaldi.munir/Matdis/2017-2018/Makalah-2017/Makalah-Matdis-2017-144.pdf.