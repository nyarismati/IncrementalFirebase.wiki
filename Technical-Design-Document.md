# Content version history
|      Time      |    Version    | Author  |                                  Changes                                       |
| ---------------|---------------|---------|--------------------------------------------------------------------------------|
| 11/09/2021     |      0.0      |   Adam  |  Initial document                                                              |
| 02/10/2021     |      0.1      |   Adam  |  Penambahan fitur: Save progress game local                                    |
| 03/10/2021     |      0.2      |   Adam  |  Penambahan fitur: Save progress dan analytics game dengan cloud firebase      |

# Table of Content
Table of content bisa dilihat pada bagian page di sebelah kanan layar wiki ini.

# 1. Introduction
Incremental game adalah sebuah game clicker incremental, dimana player dibisa menekan layar untuk mendapatkan gold, serta mengupgrade dan unlock resource-resource yang bisa menaikkan pemasukan gold. Game ini akan mengimplementasikan perhitungan matematis didalamnya untuk menghitung gold yang didapatkan oleh player, serta implementasi Firebase untuk menyimpan progress dan analytics ke cloud.
## 1.1 Purpose & Objective
Incremental game ini ditargetkan pada orang yang menyukai permainan incremental atau clicker atau idle game, dan dapat dimainkan pada saat istirahat aktivitas maupun pada saat bersamaan dengan aktivitas lainnya. Tujuan utama atau objective dari game ini adalah untuk mendapatkan gold setinggi-tingginya, dengan meng-upgrade dan unlock resource-resource yang telah disediakan. Pemain dapat melakukan tap pada layarnya untuk mendapatkan gold, serta mendapatkannya secara pasif setiap detiknya dari 10% tap gold tersebut.
## 1.2 Project Scope
Pada Incremental Game ini akan diimplementasikan fitur-fitur sebagai berikut:

* Mendapat gold dari tap mouse / touch
* Mendapat gold pasif
* Visualisasi text gold yang didapat dari tap
* Menampilkan resource pada interface
* Animasi coin
* Upgrade & unlock resource
* Load save progress secara local
* Load save progress dan analytics dengan cloud

# 2. Technical Overview
## 2.1 Target System Requirements
Platform/OS: Android Minimum 4.1 API Level 16 RAM: 512MB
## 2.2 Tools Used
|      Users    |   Tools     |           Use             |
| --------------|-------------|---------------------------|
| Programmer    | Java SDK    | jdk_v1.8.0 and jre_v1.8.0 |
| Programmer    | Unity       | Version 2018.3.3f1        |
| Programmer    | Android SDK | Version API 30            |
## 2.3 Engines & Middleware
Game ini akan dibuat menggunakan game engine Unity dengan workspace 2D. Sehingga semua UI dan gameobject yang ada berasal dari Unity.
## 2.4 File Format
|     Type      |   Format    |           Description             |
| --------------|-------------|-----------------------------------|
| Sprites       | .png        | Image/picture in game             |
| Code Script   | .cs         | Game script                       |
| Game Scene    | .unity      | Game scene to store game object   |
## 2.5 Technical Code
|             -         |            -          |
| ----------------------|-----------------------|
| Platform              | Android phone/mobile  |
| Programming language  | C#                    |

# 3. Technical Feature
## 3.1 Mendapat gold dari tap mouse / touch
Pada game, player bisa mendapatkan gold dari mentap layar, dan gold dihitung berdasarkan resource output yang terunlock.
### * 3.1.1 Solution 1
Area tap akan dibuat dalam bentuk UI dengan area yang stretch dan mengimplement interface IPointerDownHandler pada classnya. Setelah itu melakukan perhitungan gold pada output resource yang ada.
### * 3.1.2 Solution 2
Area tap dibuat dalam bentuk GameObject dengan memasang collider dan menggunakan fungsi OnMouseDown pada classnya. Setelah itu melakukan perhitungan gold pada output resource yang ada.
### * 3.1.3 Selected Implementation
Implementasi dengan interface IPointerDownHandler dengan UI strectch akan digunakan karena UI tersebut akan secara otomatis menyesuaikan dengan layar. Selain itu, menggunakan collider tambahan juga akan memakan power lebih banyak ketimbang menggunakan eventsystem.

## 3.2 Mendapat gold pasif
Dalam game, player akan mendapatkan gold pasif dari sebagian kecil pendapatan gold aktifnya.
### * 3.2.1 Solution 1
Gold pasif akan diberikan timer untuk menambah goldnya, dan menggunakan Time.unscaledDeltaTime untuk perhitungan timer. Gold akan dihitung dari x persen dari pendapatan gold tap.
### * 3.2.2 Solution 2
Memberi player gold pasif menggunakan InvokeRepeating dengan selang waktu tertentu. Gold akan dihitung dari x persen dari pendapatan gold tap.
### * 3.2.3 Selected Implementation
Implementasi dengan menggunakan library Time yang disediakan unity dipilih dikarenakan cara tersebut lebih efisien dibanding menggunakan Invoke.

## 3.3 Visualisasi text gold yang didapat dari tap
Dalam game, akan ada visualisasi text muncul setelah player melakukan tap pada layar.
### * 3.3.1 Solution 1
Tap text di inisiasi pada awalnya, dan setelah beberapa detik akan di destroy untuk dihilangkan dari scene.
### * 3.3.2 Solution 2
Inisiasi tap text menggunakan pattern object pool dengan menggunakan kembali text yang sudah diinisiasi sebelumnya.
### * 3.3.3 Selected Implementation
Implementasi dengan object pool pattern dipilih untuk menampilkan text setelah player tap. Hal ini dikarenakan harga inisiasi dan destroy object yang mahal, tiap kali playernya tap pada layar harus membuat dan menghilangkan object itu.

## 3.4 Menampilkan resource pada interface
Didalam game, resource akan ditampilkan pada User Interface pada kanan layar.
### * 3.4.1 Solution 1
Untuk setiap object resource, akan dibuat (Instatntiate) UI dari prefab yang sudah didefinisikan sebelumnya, dan ditaruh di container canvas.
### * 3.4.2 Solution 2
Meletakkan button-button di user interface terlebih dahulu sebelum play, lalu set fungsi dari button satu per satu untuk setiap resource.
### * 3.4.3 Selected Implementation
Inisiasi UI dari prefab dari script akan digunakan untuk menampilkan resource yang ada karena lebih mudah jika ingin menambahkan resource baru. Selain itu, jika set satu per satu akan memakan waktu yang sangat lama dan memperpanjang kodingan.

## 3.5 Animasi coin
Coin didalam game akan memiliki animasi jika player melakukan tap pada layar.
### * 3.5.1 Solution 1
Coin dianimasikan menggunakan animator yang disediakan unity, dengan set keyframe dan memainkan dari script.
### * 3.5.2 Solution 2
Coin akan dianimasikan dengan menggunakan script seluruhnya, dengan menggunakan fungsi lerp dan rotasi.
### * 3.5.3 Selected Implementation
Animasi dengan menggunakan script seluruhnya akan diimplementasikan karena animasi tidak terlalu kompleks. Jika menggunakan animator, akan menambah file-file yang akan memakan space lebih banyak.

## 3.6 Upgrade & unlock resource
Resource yang tersedia dalam game bisa diupgrade levelnya dan diunlock jika masih terkunci, dengan menggunakan coin.
### * 3.6.1 Solution 1
Resource yang akan diupgrade akan dinaikkan output dan harganya, dan pada unlock akan dimasukkan kedalam resource yang aktif, jika gold yang dimiliki mencukupi
### * 3.6.2 Selected Implementation
Solusi pertama dipilih karena tidak ada cara lain untuk mengimplementasikannya.

## 3.7 Load save progress secara local
Progress player dalam game ini akan bisa disimpan dalam tempat penyimpanan, sehingga ketika menutup game tidak kehilangan progressnya.
### * 3.7.1 Solution 1
Progress player dimasukkan kedalam PlayerPref setelah diconvert menjadi JSON. Untuk load akan diconvert kembali menjadi object dan di set pada kodingan.
### * 3.7.2 Solution 2
Progress player diserialize menjadi binary dengan BinaryFormater dan disimpan dalam file dengan FileStream. Untuk load akan di deserialize dan dikembalikan pada object pada kodingan.
### * 3.7.3 Selected Implementation
Implementasi dengan convert menjadi JSON dan disimpan dalam PlayerPref dipilih, karena variable yang ingin disimpan masih sedikit dan simple, sehingga solusi dengan binary terlihat overkill.

## 3.8 Load save progress dan analytics dengan cloud
Progress player dalam game ini akan bisa disimpan dalam tempat penyimpanan dalam cloud, sehingga ketika membuka kembali sistem merequest file progress dari cloud.
### * 3.8.1 Solution 1
Progress player akan diencode menjadi tipe data bytes dan dikirimkan ke Firebase. Untuk load akan didecode kembali menjadi object dan di set pada kodingan.
### * 3.8.2 Selected Implementation
Solusi pertama dipilih karena Firebase adalah salah satu tempat penyimpanan yang memiliki kompatibilitas dengan unity yang sangat baik.

# 4. Technical Design
## 4.1 Class Diagram
Class diagram yang akan digunakan dalam game Incremental ini adalah sebagai berikut:
![](https://github.com/nyarismati/IncrementalFirebase/blob/main/ClassDiagram.png)
## 4.2 Activity Diagram
Activity diagram untuk menggambarkan flow dari game Incremental ini adalah sebagai berikut:
![](https://github.com/nyarismati/IncrementalFirebase/blob/main/ActivityDiagram.png)

# 5. Administrative Data
## 5.1 Firebase
|           Item         |                  Value                     |
| -----------------------|--------------------------------------------|
| Email used             | kwolkwolfski22@gmail.com                   |
| Password               | *********                                  |
| Project number	 | 658475549300                               |
| Project id             | dilo---incremental-game-c526b              |
| Storage Bucket         | dilo---incremental-game-c526b.appspot.com  |
| Package name           | com.dilo.incrementalgame                   |

# 6. Reusable Codes
Tidak code yang reusable pada project ini untuk sementara.

# 7. Other Notes
Tidak ada notes lainnya untuk permainan ini sementara.
