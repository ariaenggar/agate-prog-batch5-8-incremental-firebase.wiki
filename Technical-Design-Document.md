# **Technical Design Document**

## **The Incremental Coin**

### **Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **8 Dec 2021** | 1 | Aria Enggar Pamungkas |


### **1. Introduction**

The Incremental Coin merupakan sebuah casual idle game di mana pemain bisa mendapatkan koin baik secara otomatis atau menyentuh layar. Seiring berjalan waktu, koin-koin yang terkumpul dapat digunakan untuk membali tambahan sumber daya untuk meningkatkan pendapatan koin setiap waktunya.

#### **1.1 Purpose &amp; Objective**

The Incremental Coin ditargetkan untuk pemain casual yang ingin merasakan sensasi mendapatkan sesuatu dalam bermain game dengan cara yang sangat sederhana. Pada game ini bahkan resource dapat bertambah sendiri tanpa perlu menyentuh layar, namun yang didapatkan jika menyentuh layar akan lebih besar. Setelah sejumlah koin didapatkan, pemain bisa meng-unlock resource baru yang dapat mendatangkan koin lebih banyak atau menaikkan level resource yang sudah dimiliki.

##### **1.2 Project Scope**

Pada game ini akan mengimplementasikan fitur-fitur berikut:

* UI tombol resource
* Sistem pengumpul koin otomatis
* Sistem pengumpul koin dengan menyentuh layar
* Unlock resource baru
* Menaikkan level resource yang sudah dimiliki
* Pop-Up achievement
* Load &amp; save data pada storage lokal
* Load &amp; save data pada firebase storage

### **2. Technical Overview**
#### **2.1 Target System Requirements**

**Platform/OS** : Android 4.1 API Level 16
**RAM** : 512 MB

#### **2.2 Tools Used**

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programmer** | Java SDK | **JDK 1.8 &amp; JRE 1.8** |
| **Programmer** | Unity | **Ver 2018.3.3f1** |

####  **2.3 Engines &amp; Middleware**

Game ini akan dibuat dengan menggunakan Unity game engine. Pemanfaatan prefab, sistem komponen, dan scripting, dan fitur lainnya akan memudahkan pengembangan game ini.

####  **2.4 File Format**

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| Assets | .png | Image used in game |
| Code Script | .cs | Game script |
| Game Scene | .unity | Unity scene file |

#### **2.5 Technical Code**
##### **2.5.1 Technical specification**

| **Type** | **Description** |
| --- | --- |
| Platform | Android Mobile |
| Programming Language | C# |

### **3. Technical Feature**
#### **3.1 Resource**

Bermacam resource yang digunakan sebagai faktor pengali jumlah koin yang didapatkan.

###### **3.1.1 Solution 1**

Terdapat berbagai beberapa resource yang didefinisikan oleh array pada game object Game Manager. Semua resource ini kemudian akan ditampilkan sebagai UI.Button yang bisa diklik untuk upgrade atau unlock jika belum dimiliki.

###### **3.1.2 Selected Implementation**

Solusi pertama yang dipilih

#### **3.2 Auto Collect**

Pemain otomatis mendapatkan koin tanpa melakukan apapun setiap sekian satu detik.

##### **3.2.1 Solution 1**

Terdapat script GameManager.cs yang pada fungsi Update yang menghitung jika sudah lebih dari satu detik sejak delta waktu terakhir, maka akan memanggil fungsi CollectPerSecond().

#### **3.2.2 Selected Implementation**

Solusi pertama yang dipilih

#### **3.3 Collect By Click/Tap**

Pemain mendapatkan koin setiap mengklik Tap Area

##### **3.3.1 Solution 1**

Terdapat UI Panel _Tap Area_ yang akan menambahkan koin ke total koin yang kita miliki. Tap Area ini dipasangi handler pointer down untuk membaca saat tombol mouse diklik atau pemain melakukan tap.

##### **3.3.2 Selected Implementation**

Solusi pertama dipilih

#### **3.4 Upgrade Level**

Resource yang sudah dimiliki bisa diupgrade levelnya untuk menjadi faktor pengali mendapatkan koin lebih banyak.

##### **3.4.1 Solution 1**

Pada game object Game Manager terdapat bagian skrip yang membaca jumlah koin yang dimiliki dibandingkan dengan harga upgrade resource. Jika resource sudah dimiliki, dan koin yang dimiliki lebih dari harga upgrade. Maka tombol resource tersebut bisa diklik untuk melakukan upgrade.

##### **3.4.2 Selected Implementation**

Solusi pertama dipilih

#### **3.5 Unlock Resource**

Pemain bisa mendapatkan resource baru yang bisa memiliki faktor pengali lebih besar sehingga bisa mendapatkan koin lebih banyak.

##### **3.5.1 Solution 1**

Pada game object Game Manager terdapat bagian skrip yang membaca jumlah koin yang dimiliki dibandingkan dengan harga resource yang belum ter-unlock. Jika koin yang dimiliki lebih dari harga unlock. Maka tombol resource tersebut bisa diklik untuk melakukan unlock.

##### **3.5.2 Selected Implementation**

Solusi pertama dipilih

### **4. Technical Design**
#### **4.1 Class Diagram**

![incremental class diagram](https://user-images.githubusercontent.com/3667474/146309242-88f70c65-e56e-45df-ac55-acbc52715247.png)

#### **4.2 Activity Diagram**

![incremental class diagram](https://user-images.githubusercontent.com/3667474/146383946-c751edc6-07ba-4a15-82ce-7400a3e3d2a7.png)

### **5. Administrative Data**
#### **5.1 Firebase**

| Item | Value | Note |
| --- | --- | --- |
| Email | a\*\*\*\*\*\*\*\*\*@gmail.com |
 |
| Project name | DILo - Incremental Game |
 |
| Project ID | dilo-incremental-ariaenggar |
 |
| Project Number | 972865344568 |
 |
| Package Name | com.ariaenggar.incremental |
 |

### **6. Reusable Codes**

Tidak ada Reusable Code pada project ini

### **7. Other Notes**