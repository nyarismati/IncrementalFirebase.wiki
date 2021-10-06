# Content version history
|     Time      |    Version    | Author  |                                  Changes                                       |
| ------------- |---------------|---------|--------------------------------------------------------------------------------|
| 10/4/2021     |      0.0      |   Adam  |  Initial document                                                              |
| 10/5/2021     |      0.1      |   Adam  |  Penambahan fitur: Save progress game local                                    |
| 10/5/2021     |      0.2      |   Adam  |  Penambahan fitur: Save progress dan analytics game dengan cloud firebase      |

# Table of Content
Table of content bisa dilihat pada bagian page di sebelah kanan layar wiki ini.

# 1. Introduction
Incremental game adalah sebuah game clicker incremental, dimana player dibisa menekan layar untuk mendapatkan gold, serta mengupgrade dan unlock resource-resource yang bisa menaikkan pemasukan gold. Game ini akan mengimplementasikan perhitungan matematis didalamnya untuk menghitung gold yang didapatkan oleh player, serta implementasi Firebase untuk menyimpan progress dan analytics ke cloud.
### 1.1 Purpose & Objective
Incremental game ini ditargetkan pada orang yang menyukai permainan incremental atau clicker atau idle game, dan dapat dimainkan pada saat istirahat aktivitas maupun pada saat bersamaan dengan aktivitas lainnya. Tujuan utama atau objective dari game ini adalah untuk mendapatkan gold setinggi-tingginya, dengan meng-upgrade dan unlock resource-resource yang telah disediakan. Pemain dapat melakukan tap pada layarnya untuk mendapatkan gold, serta mendapatkannya secara pasif setiap detiknya dari 10% tap gold tersebut.
### 1.2 Project Scope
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
### 2.1 Target System Requirements
Platform/OS: Android Minimum 4.1 API Level 16 RAM: 512MB
### 2.2 Tools Used
|      Users    |   Tools     |           Use             |
| --------------|-------------|---------------------------|
| Programmer    | Java SDK    | jdk_v1.8.0 and jre_v1.8.0 |
| Programmer    | Unity       | Version 2018.3.3f1        |
| Programmer    | Android SDK | Version API 30            |
### 2.3 Engines & Middleware
Game ini akan dibuat menggunakan game engine Unity dengan workspace 2D. Sehingga semua UI dan gameobject yang ada berasal dari Unity.
### 2.4 File Format
|     Type      |   Format    |           Description             |
| --------------|-------------|-----------------------------------|
| Sprites       | .png        | Image/picture in game             |
| Code Script   | .cs         | Game script                       |
| Game Scene    | .unity      | Game scene to store game object   |
### 2.5 Technical Code
|             -         |            -          |
| ----------------------|-----------------------|
| Platform              | Android phone/mobile  |
| Programming language  | C#                    |



