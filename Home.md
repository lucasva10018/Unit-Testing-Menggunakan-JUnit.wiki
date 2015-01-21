Welcome to the Unit-Testing-Menggunakan-JUnit wiki!
#  Judul : 
# Unit Testing Menggunakan JUnit

Pembahasan   :

Dengan  menggunakan JUnit kita dapat mengetahui error dan running, Junit tersebut digunakan untuk static unit testing yang dapat mengeksekusi unit individual tersebut tetapi akan melalukan review terhadap source code tersebut dengan melihat isi skript.


C:\Documents and Settings\Student>  ant -version
Apache Ant(TM) version 1.8.2 compiled on December 20 2010
>>Perintah untuk memeriksa instalan apache ant,  kalau sudah benar instalnya maka shell akan mengenali ant yang telah terinstal tersebut,hasilnya akan menampilkan tanggal,bulan, dan tahun instalanya seperti ini  : Apache Ant(TM) version 1.8.2 compiled on December 20 2010
C:\Documents and Settings\Student>  cd "My documents"
>>Perintah untuk menggunakan atau masuk pada memori yang berada di “My documen”
C:\Documents and Settings\Student\My Documents>  cd lukasva18
>>Perintah untuk menggunakan atau masuk ke dalam data dengan memanggil data Pertemuan5.

C:\Documents and Settings\Student\My Documents\ lukasva18> dir
>>dir merupakan  singkatan dari direktory atau disebut  dengan folder,yang fungsinya untuk melihat isi suatu folder.

Skript sebelumnya ketika di ketikan perintah >ant test akan running tests dengan jUnit , pada tests run  : 2 , disitu ubahlah tests run nya menjadi : 4.
Bicycle Test.java
package tests;
import vehicles.*;
import org.junit.*;
import static org.junit.Assert.*;
public class BicycleTest {
  @Test
  public void test_applyBrake() {
    System.out.println("Test applyBrake method ...");
    Bicycle Bike = new Bicycle(10, 20, 1);
    assertEquals(Bike.getGear(), 1);
    assertEquals(Bike.getSpeed(), 20);
	 assertEquals(Bike.getCadence(), 10);
    // testing setter
    Bike.setGear(2);
    Bike.setSpeed(30);
    Bike.setCadence(5);
    assertEquals(Bike.getGear(), 2);
    assertEquals(Bike.getSpeed(), 30);
    assertEquals(Bike.getCadence(), 5);
    Bike.applyBrake(10);
    assertEquals(Bike.getSpeed(), 20);
  }	@Test
  public void test_speedUp() {
    System.out.println("Test speedUp method ...") ;
    Bicycle Bike = new Bicycle(10, 20, 1);
    assertEquals(Bike.getGear(), 1);
    assertEquals(Bike.getSpeed(), 20);
    assertEquals(Bike.getCadence(), 10);
    // testing setter
    Bike.setGear(2);
    Bike.setSpeed(30);
    Bike.setCadence(5);
    assertEquals(Bike.getGear(), 2);
    assertEquals(Bike.getSpeed(), 30);
    assertEquals(Bike.getCadence(), 5);
    Bike.speedUp(5);
    assertEquals(Bike.getSpeed(), 35);
 }


>>Skript diatas ketika diketikan perintah  >ant test maka akan running dan kompile skript yang terjadi error diatas terdapat error 2 karena ada 2 kesalahan pada 2 metod


Bicycle Test.java
@Test
  public void test_lukas () {
    System.out.println("Test lukas method ...");
    Bicycle Bike = new Bicycle(10, 20, 1);
    assertEquals(Bike.getGear(), 1);
    assertEquals(Bike.getSpeed(), 20);
	 assertEquals(Bike.getCadence(), 10);
    // testing setter
    Bike.setGear(2);
    Bike.setSpeed(30);
    Bike.setCadence(5);
    assertEquals(Bike.getGear(), 2);
    assertEquals(Bike.getSpeed(), 30);
    assertEquals(Bike.getCadence(), 5);
    Bike.applyBrake(10);
    assertEquals(Bike.getSpeed(), 20);
  }
	@Test
  public void test_vandohop() {
    System.out.println("Test vandohop method ...") ;
    Bicycle Bike = new Bicycle(10, 20, 1);
    assertEquals(Bike.getGear(), 1);
    assertEquals(Bike.getSpeed(), 20);
    assertEquals(Bike.getCadence(), 10);
    // testing setter
    Bike.setGear(2);
    Bike.setSpeed(30);
    Bike.setCadence(5);
    assertEquals(Bike.getGear(), 2);
    assertEquals(Bike.getSpeed(), 30);
    assertEquals(Bike.getCadence(), 5);
    Bike.speedUp(5);
    assertEquals(Bike.getSpeed(), 35);
 }



>>Skript diatas merupakan sekrip tambahan dengan membuat method baru yang sama seperti metod yang ke 2 tadi, ketika diketikan perintah  >ant test maka akan running dan kompile skript yang terjadi error diatas terdapat error 4 karena ada 4 kesalahan pada 4 metod yang baru dibuat ini.

C:\Documents and Settings\Student\My Documents\pertemuan5> ant test
>>Perintah ant test digunakan untuk proses running juga sekaligus dapat melakukan kompile,seperti diatas dapan ran dan mendeteksi error pada skrip.

 
Sekian dulu postingannya, Terimaksih.
 