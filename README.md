# Notes
#STRİNGLER

#print("Merhaba Dünya!")

#Kesme işareti kullanımı print("Ali'nin Evi")
#'\' Kendinden sonraki karakterin özel bir illevi olmadığını belirtir. print('Ali\'nin Evi')

#Sınırsız boşluk kullanımı
#     print("""Merhba        Dünya!""")

#Yeni satır karakteri '\n' print
#     ("Merhaba\nDünya!)

#Tab karakteri '\t' print
#     ("Merhaba\tDünya")

#Değiisken atama
#     Mesaj = "Merhaba"
#     Mesaj2= "Dünya!"
#     print(Mesaj + " " + Mesaj2")          Çıktısı => Merhaba Dünya!

#Değşişken içinden belirli karakter/karakterler seçme
#     Mesaj = "Merhaba"         print(Mesaj[1])         Çıktısı => e
#                               print(Mesaj[-2])        Çıktısı => b
#                               print(Mesaj[0:4])       Çıktısı => Merh
#                               print(Mesaj[::2])       Çıktısı => Mraa
#                               print(Mesaj[::-1])      Çıktısı => abahreM

#Degişken içindeki metin yazısının karakter boyutlarını değiştirme
#     Mesaj = "merhaba"         print(Mesaj.upper())    Çıktısı => MERHABA
#                               print(Mesaj.lower())    Çıktısı => merhaba
#                               print(Mesaj.capitalize)  Çıktısı => Merhaba

#Startswith&Endswith
#    Mesaj = "Merhaba"          print(mesaj.starts(Me)) Çıktısı => true
#                               print(mesaj.endswith(c))Çıktısı => false

#Değişkenin karakter sayısını belirleme
#    Mesaj = "Merhaba"          print(len(mesaj))       Çıktısı => 7

#Format fonksiyonu
#    İsim = "Ali"
#    Yaş  = "20"
#                               print("{} , {} yaşındadır".format (İsim,Yaş))
#                                                       Çıktısı => Ali , 20 yaşındadır
#fstring metodu
#                               print(f"{İsim} , {Yaş} yaşındadır")
#                                                       Çıktısı => Ali , 20 yaşındadır

#İnteger,Float ve Type Fonksiyonu
#İnteger'lar tam sayıları Float'lar ondalık sayıları ifade eder. Type fonksiyonu değiskenin türünü belirler.
#    Sayı1 = 5
#    Sayı2 = 3.8                print(type(Sayı1))      Çıktısı => integer
#                               print(type(Sayı2))      Çıktısı => float

#Matematiksel işlemler
#Toplama                                                    " + "
#Çıkarma                                                    " - "
#Çarpma                                                     " * "
#Bölme                                                      " / "
#Tam sayı bölmesi(bölme islemi sonucunun tam kısmını verir) " // "
#Kuvvet alma                                                " ** "
#Mutlak değer                                               " abs "
#Yuvarlama                                                  "round"
#Bu tür işlemlerde işlem önceliği gecerlidir.
#round fonksiyonu örnekleri:
#     Sayı = 22/ 7  (İşlemin sonucu = 3,142857...
#                               print(round(Sayı))     Çıktısı => 3
#                               print(round(Sayı,3))   Çıktısı => 3,14

#Karşılaştırma operatörleri

#Eşittir                        " == "
#Küçüktür                       " < "
#Büyüktür                       " > "
#Küçük eşittir                  " <= "
#Büyük eşittir                  " >0 "
#Eşit değildir                  " ! "

#String ve integerları birbirine çevirme
#     Sayı1 = "100"
#     Sayı2 =  100
#     Sayı3 = int(Sayı1)        print(Sayı3 == Sayı2)  Çıktısı => true
#
#     Sayı1 = 123
#     Sayı2 = str(Sayı1)        print(Sayı2)           Çıktısı => 123
#                               print(type(Sayı2))     Çıktısı => class str

#Liste nedir nasıl oluşturulur?/Len fonksiyonu/Liste elemanlarına erişim/Liste nasıl parçalanır?
#     renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
#                               print(type(renkler))   Çıktısı => class list
#
#Len fonksiyonu stringin eleman sayısını verir.(0'dan başlayarak.)
#                               print(len(renkler))    Çıktısı => 5
#
#Liste elemanlarına erişim
#                               print(renkler[1])      Çıktısı => Beyaz
#                               print(renkler[:4])     Çıktısı => ['Siyah', 'Beyaz', 'Sarı', 'Mavi'],
#                               print(renkler[::2])    Çıktısı => ['Siyah', 'Sarı', 'Yeşil']

#append metodu                  Listenin sonuna eleman eklemek için kullanılır.
#insert metodu                  Listenin herhangibir yerine eleman eklemek için kullanılır.
#extend metodu                  Listeye birden fazla eleman eklemek için kullanılır.
#remove metodu                  Listeden eleman silmek için kullanılır.
#pop metodu                     Listenin en son elemanınını silmek için kullanılır.
#reverse metodu                 Listedeki elemanların sırasını tersine çevirir.
#sort ve sorted metodu          Listedeki elemanları alfabetik ya da sayısal olarak kücükten büyüğe sıralar.
#
#     renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]     renkler2 = ["Turuncu", "Pembe"]
#                renkler.append("Gri")     print(renkler)         Çıktısı => ['Siyah', 'Beyaz', 'Sarı', 'Mavi', 'Yeşil', 'Gri']
#                renkler.insert(0,"Gri")   print(renkler)         Çıktısı => ['Gri', 'Siyah', 'Beyaz', 'Sarı', 'Mavi', 'Yeşil']
#                renkler.extend(renkler2)  print(renkler)         Çıktısı => ['Siyah', 'Beyaz', 'Sarı', 'Mavi', 'Yeşil', 'Turuncu', 'Pembe']
#                renkler.remove("Sarı")    print(renkler)         Çıktısı => ['Siyah', 'Beyaz', 'Mavi', 'Yeşil']
#                renkler.reverse()         print(renkler)         Çıktısı => ['Yeşil', 'Mavi', 'Sarı', 'Beyaz', 'Siyah']
#                renkler.sort              print(renkler)         Çıktısı => ['Beyaz', 'Mavi', 'Sarı', 'Siyah', 'Yeşil']
#                renkler2 = sorted(renkler)print(renkler2)        Çıktısı => ['Beyaz', 'Mavi', 'Sarı', 'Siyah', 'Yeşil']

#min, max ve in fonksiyonlarının kullanımı                Listedeki elemanların alfabetik ya da sayısal olarak en küçük ya da en büyük olanını verir. in fonksiyonu ise listede girilen elemanın olup oladığını belirtir.
#sum fonksiyonunun kullanımı                              İçerisinde sayı matematiksel ifade olan bir listenin tüm elemanlarını toplar.
#for döngüsü ile listeyi yazdırmak                        Bir listedeki elemanları teker teker verir.
#enumerate                                                Listedeki elemanları numaralandırır.
#listeyi stringe çevirmek  ve join metodu                 Listeyi tek bir metin dosyasının içine taşır.
#stringi listeye çevirmek ve split metodu                 Bir metin dosyasını belirlenen bir karaktere göre listeye çevirir.
#
#     renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
#     sayılar = [1,2,39,4,3,7,8]
#                               print(min(renkler))     Çıktısı => Beyaz  /  print(max(renkler))   Çıktısı => Yeşil
#                               print(min(sayılar))     Çıktısı=> 1      /  print(max(sayılar))   Çıktısı => 39
#                               print("Gri" in renkler) Çıktısı=> false
#                               print(sum(sayılar))     Çıktısı => 64
#renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
#for renk in renkler:
#    print(renk)
#    Çıktısı = >Siyah
#              Beyaz
#              Sarı
#              Mavi
#              Yeşil
#
#renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
#print(list(enumerate(renkler)))
#                               Çıktısı => [(0, 'Siyah'), (1, 'Beyaz'), (2, 'Sarı'), (3, 'Mavi'), (4, 'Yeşil')]
#    print(list(enumerate(renkler,start=1)))
#                               Çıktısı => [(1, 'Siyah'), (2, 'Beyaz'), (3, 'Sarı'), (4, 'Mavi'), (5, 'Yeşil')]
#
#renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
#stringrenkler = " ".join(renkler)
#print(stringrenkler)
#                               Çıktısı => Siyah Beyaz Sarı Mavi Yeşil
#
#renkler = ["Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"]
##stringrenkler = "-".join(renkler)
#print(stringrenkler)
#renkler2 = stringrenkler.split("-")
#print(renkler2)
#                               Çıktısı => Siyah-Beyaz-Sarı-Mavi-Yeşil
#                                          ['Siyah', 'Beyaz', 'Sarı', 'Mavi', 'Yeşil']

#Tuple(Demet) nedir?
#Tuple ve list yapılarının farklılıkları ve benzerlikleri
#        Demetler elemanlarında herhangibir değişiklik yapılamayan listelerdir. Bu nedenle append, insert gibi fonksiyonlar dmetlerde çalısmaz. Ek olarak listeler köşeli parantez ile göstrilirken demetler normal parantez ile gösterilir.

#Küme nedir ve nasıl tanımlanır?
#Kümelerde elemanlara tanımlanmış indeksler bulunmaz yani sırasız veri gruplarıdır. Küme işareti ile gösterilirler. Ek olarak bir küme içinde aynı elemandan iki tane olamaz.
#for/in fonksiyonu kümelerde kullanıldığında kod çalıştırıldığı her seferinde elemanların çıktı sıraları değişir. Bunun nedeni kümelerde elemanlara tanımlanmış indekslerin bulunmamasıdır.
#
#küme = {"Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"}
#for renk in küme:
#print(renk)
#                İlk çıktı => Beyaz         İkinci çıktı => Yeşil
#                             Mavi                          Mavi
#                             Siyah                         Beyaz
#                             Sarı                          Sarı
#                             Yeşil                         Siyah
#Kümeye eleman ekleme/çıkarma
#Kümeye eleman eklemekm için add, kümeden eleman çıkarmak için remove ya da discard fonksiyonları kullanılır. Discard fonksiyonu kullanılıdığında kümede olmayan bir eleman çıkartılmak istendiğinde hata almayız.
#kume = {"Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"}
#kume.add("Pembe")
#print(kume)                     İlk çıktı    => {'Beyaz', 'Mavi', 'Sarı', 'Yeşil', 'Pembe', 'Siyah'}
#                                İkinci çıktı => {'Mavi', 'Beyaz', 'Yeşil', 'Siyah', 'Pembe', 'Sarı'}
#kume = {"Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"}
#kume.remove("Sarı")
#print(kume)                      Çıktısı => {'Beyaz', 'Siyah', 'Yeşil', 'Mavi'}

#Kümelerde kesişim ve birleşim işlemleri
#Kesişim işlemi için intersection fonksiyonu, birleşim işlemi için union fonksiyonu kullanılır.

#küme1 = {"Siyah", "Beyaz", "Sarı", "Mavi", "Yeşil"}
#küme2 = {"Siyah", "Mavi", "Gri", "Pembe"}
#print(küme1.intersection(küme2))       Çıktısı => {'Siyah', 'Mavi'}
#print(küme1.union(küme2))              Çıktısı => {'Sarı', 'Yeşil', 'Gri', 'Mavi', 'Pembe', 'Beyaz', 'Siyah'}
#
#Kümelerde fark işlemi
#Kümelerde fark işlemi için difference fonksiyonu kullanılır.
#print(küme1.difference(küme2))         Çıktısı => {'Beyaz', 'Yeşil', 'Sarı'}
#print(küme2.difference(küme1))         Çıktısı => {'Pembe', 'Gri'}
#
#in fonksiyonu
#Bir elemanın bir küme içinde olup olmadığını anlamak için kullanılır.
#print("Sarı" in küme1)                 Çıktısı => True
#
#Boş liste, boş demet ve boş küme olusturulması
#
#boşliste1 = []
#boşliste2 = list()
#boşdemet1 = ()
#boşdemet2 = tuple()
#boşküme1  = set()
#boşküme2  = {} => Bu ifade boş kümeye eşit değildir, boş küme anlamına gelmez. Bu ifade sözlük türündedir.
#
#Sözlük nedir?
#Girilen verileri keys ve value(anahtar ve değer) seklinde tanımlayarak depolayan veri yapılarıdır.
#Sözlüklerde anahtarlar string veya integer olmak zorundadır.
#
#Sözlüklerde veri görüntüleme
#Kişi = {"İsim" : "Ali" , "Yaş" : 20 , "Cinsiyet" : "M" , "Hobiler" : ["Sinema", "Konser", "Yazılım"]}
#print(Kişi)                    Çıktısı => {'isim': 'Ali', 'Yaş': 20, 'Cinsiyet': 'M', 'Hobiler': ['Sinema', 'Konser', 'Yazılım']}
#
#Anahtara karşılık gelen veri yazılmak istendiğinde
#print(Kişi["İsim"])            Çıktısı => Ali
#
#Bir anahtarın değer kısmı güncellenmek istendiğinde
#Kişi["İsim"] = "Ahmet"
#print(Kişi["İsim"])            Çıktısı => Ahmet
#
#Aynı anda iki değer güncellenmmek istendiğinde
#Kişi.update({"İsim" : "Ahmet" ,"Yaş" : 30})
#print(Kişi)                    Çıktısı => {'İsim': 'Ahmet', 'Yaş': 30, 'Cinsiyet': 'M', 'Hobiler': ['Sinema', 'Konser', 'Yazılım']}
#
#Sözlükten alan ekleyip çıkarma
#Ekleme
#Kişi["ID"] = 12345
#print(Kişi)                    Çıktısı => {'İsim': 'Ali', 'Yaş': 20, 'Cinsiyet': 'M', 'Hobiler': ['Sinema', 'Konser', 'Yazılım'], 'ID': 12345}
#Cıkarma
#Sözlükten bir anahtar silinmek istendiğinde del fonksiyonu kullanılır
#del Kişi["ID"]
#print(Kişi)                    Çıktısı => {'İsim': 'Ali', 'Yaş': 20, 'Cinsiyet': 'M', 'Hobiler': ['Sinema', 'Konser', 'Yazılım']}
#
#Sözlüklerde for döngüsü
#for x in Kişi:
#    print(x)                   Çıktısı => İsim
#                                          Yaş
#                                          Cinsiyet
#                                          Hobiler
#for x in Kişi:
#    print(Kişi[x])             Çıktısı => Ali
#                                          20
#                                          M
#                                          ['Sinema', 'Konser', 'Yazılım']
#Sözlükten sadece anahtar veriler alınmak istendiğinde keys fonksiyonu, değer verileri alınmak istendiğinde value fonksiyonu kullanılır.
#print(Kişi.keys())              Çıktısı => dict_keys(['İsim', 'Yaş', 'Cinsiyet', 'Hobiler'])
#print(Kişi.values())            Çıktısı => dict_values(['Ali', 20, 'M', ['Sinema', 'Konser', 'Yazılım']])
#
#Hem anahtar hem verileri alinmak istendiğinde items fonksiyonu kullanılır.
#print(Kişi.items())             Çıktısı => dict_items([('İsim', 'Ali'), ('Yaş', 20), ('Cinsiyet', 'M'), ('Hobiler', ['Sinema', 'Konser', 'Yazılım'])])
#for k in Kişi.items():
#   print(k)                     Çıktısı => ('İsim', 'Ali')
#                                           ('Yaş', 20)
#                                           ('Cinsiyet', 'M')
#                                           ('Hobiler', ['Sinema', 'Konser', 'Yazılım'])
#for k,v in Kişi.items():
#   print(k,v)                   Çıktısı => İsim Ali
#                                           Yaş 20
#                                           Cinsiyet M
#                                           Hobiler ['Sinema', 'Konser', 'Yazılım']
#
#Hata almadan sözlük içinde olmayan bir veriyi almak için get fonksiyonu kullanılır.
#print(Kişi.get("ID"))               Çıktısı => None
#print(Kişi.get("ID","Bulunamadı"))  Çıktısı => Bulunamadı

#if-elif-else yapılarının kullanımları
#a = 5
#b = 7
#if a==b:
#   print("a b'ye eşittir.")
#else:
#   print("a b'ye eşit değildir.")          Çıktısı => a b'ye eşit değildir.
#if a != b:
#   print("a b'ye eşit değildir.")
#else:
#   print("a b'ye eşittir.")                Çıktısı => a b'ye eşit değildir.
#
#a = 7
#if a > 7:
#   print("a sayısı 7 sayısından büyüktür.")
#elif a == 7:
#  print("a sayısı 7 sayısına eşittir.")# Açıklama:if bloğundaki ifade doğru olmadığında bir sonraki bloğa geçer. Eğer ikici bloktaki ifade doğru ise bu bloğun kodunu çalıştırır, eğer doğru değilse bir sonraki bloğa geçer ve bu bu şekikde devam eder.
#elif a < 7:
#   print("a sayıı 7 sayısından küçüktür.")
#                                           Çıktısı => a sayısı 7 sayısına eşittir.
#
#renk = "sarı"
#if renk == "siyah":
#   print("siyah")
#elif renk == "beyaz":
#   print("beyaz")
#elif renk == "mavi":
#   print("mavi")
#else:
#   print("hiçbiri")                        Çıktısı => hiçbiri
#
#and ve or bağlaçları
#and ve or bağlaçları matematikte kullanılan mantıksal bağlaçlarla atnı işlevi görür. and bağlacının kullanıldığı ifadenin doğru olabilmesi için her iki koşulunda doğru olması gerekir.
#a = 5
#b = 8
#c = 10
#if a < b and c < b:
#    print("Koşul doğru.")
#else:
#    print("Koşul yanlış.")                 Çıktısı => Koşul yanlış.
#
#if a == b or c > b:
#   print("Koşul doğru.")
#else:
#   print("Koşul yanlış.")                  Çıktısı => Koşul doğru.
#
#in anahtar kelimesinin kullanımı
#liste = [1,2,3,4,6,7,8,9]
#a = 4
#if a in liste:
#   print("Listede var.")
#else:
#   print("Listede yok.")                   Çıktısı => Listede var.
#isim = "python"
#a = "p"
#if a in isim:
#   print("İsimde var.")
#else:
#   print("İsimde yok.")                    Çıktısı => İsimde var.
#
#not anahtar kelimesinin kullanımı
#a = 8
#b = 10
#if not a == b:
#   print("Koşul doğru.")
#else:
#   print("Koşul yanlış.")                  Çıktısı => Koşul doğru.
#
#is anahtar kelimesinin kullanımı. Değişkenlerin hafızada kaydedildiği kendilerine özel adresleri vardır. is anahtar kelimesi verilen iki değiskenin tamamen aynı olup olmadığını(hafızada aynı yerde depolanıp depolanmadığını) kontrol etmek için kullanılır.
#a = "python"
#b = "pytho"
#b += "n"
#if a == b:
#   print("a=b")
#else:print("a!=b")                         Çıktısı => a=b
#if a is b:
#   print("a=b")
#else:
#   print("a!=b")                           Çıktısı => a!=b
#print(id(a))                               Çıktısı => 9749184 (a değişkeninin adresi)
#print(id(b))                               Çıktısı => 10013792(b değişkeninin adresi)

#DÖNGÜLER

#Listeler ile for döngüsü
#liste = [1,2,3,4,5,6]
#for rakam in liste:
#   print(rakam)                            Çıktısı => 1⏎2⏎3⏎4⏎5⏎6
#
#range fonksiyonu kullanımı
#range belirlenen iki sayı rasındaki değerleri tek tek verir.
#for i in range(0,10):
#  print(i)                                 Çıktısı => 0⏎1⏎2⏎3⏎4⏎5⏎6⏎7⏎8⏎9
#for i in range(0,10,2):
#  print(i)                                 Çıktısı => 0⏎2⏎4⏎6⏎8
#2 üzeri 10 hesaplamak içi bir örnek
#sonuç = 1
#for i in range(0,10):
#   sonuç *= 2
#print(sonuç)                               Çıktısı => 1024
#
#liste1 = ["a", "b", "c"]
#liste2 = [1,2,3]
#for harf in liste1:
#   for rakam in liste2:
#       print(harf,rakam)                   Çıktısı => a 1⏎a 2⏎a 3⏎b 1⏎b 2⏎b 3⏎c 1⏎c 2⏎c 3,
#
#break ve continue anahtar kelimeleri
#Çalıştırılan döngünün belirlenen bir elemanda durması veya o elemanı atlayıp döngüye devam etmesini sağlamak için break ve continue anahtar kelimeleri kullanılır.
#liste = [1,2,3,4,5,6,7,8,9,]
#for i in liste:
#   if i ==3:
#       continue
#   print(i)                                Çıktısı => 1⏎2⏎4⏎5⏎6⏎7⏎8⏎9
#liste = [1,2,3,4,5,6,7,8,9]
#for i in liste:
#   if i == 3:
#       break
#   print(i)                                Çıktısı => 1⏎2
#
#Sadece 3'e bölünen sayıları yazdırmak içi örnek
#liste = range(100)
#for i in liste:
#    if i %3 != 0:
#        continue
#    if i == 81:
#        break
#    print(i)                               Çıktısı => 0⏎3⏎6⏎9⏎12⏎15⏎18............72⏎75⏎78
#
#while döngüsü
#while döngüsü belirli koşullar sağlandığı sürece çalışan döngüdür.
#
#x = 2
#while x < 10:
#    print(x)
#    x += 1                                 Çıktısı => 2⏎3⏎4⏎5⏎6⏎7⏎8⏎9
#
#x = 2
#y = 3
#while x * y < 1000:
#    print(x,y)
#    x += 1
#    y += 1                                 Çıktısı => 2 3⏎3 4⏎4 5⏎5 6⏎...........30 31⏎31 31
#
#i = 1
#while True:
#    print(i)
#    i += 1
#    if i == 1356:
#        break                              Çıktısı => 1⏎2⏎3⏎4⏎5⏎6⏎7⏎8............1353⏎1354⏎1355
#
#i = 1
#while True:
#    if i %2 == 0:
#        i += 1
#        continue
#    print(i)
#    i += 1
#    if i == 1000:
#        break                              Çıktısı => 1⏎3⏎5⏎7⏎9⏎11......997⏎999
#
#input fonksiyonu
#input fonksiyonu kullanıcıdan veri alabilmeyi sağlar.
#
#sayı = input("Bir sayı giriniz:")
#print(sayı)                                Çıktısı => Bir sayı giriniz:
#Eğer alınacak olan veriyle matematiksel bir işlem yapılacaksa input fonksiyonunu integera çevirmek gerekir.
#
#for ve while döngüleriyle faktöriyel örnekleri
#
#sayı = int(input("Bir sayı giriniz: "))
#faktöriyel = 1
#for i in range(1, sayı + 1):
#    faktöriyel *= i
#print(f"{sayı}! = {faktöriyel}")           Çıktısı => Bir sayı giriniz: 5⏎5! = 120
#
#sayı = int(input("Bir sayı giriniz: "))
#faktöriyel = 1
#i = 2
#while i <= sayı:
#    faktöriyel *= i
#    i += 1
#print(f"{sayı}! = {faktöriyel}")