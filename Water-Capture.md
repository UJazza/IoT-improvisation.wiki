# Water Capture
Deniz suyu kirliliğini ölçümlemek için [farklı bir çok test](http://www.andanaliz.com/hizmetlerimiz/deniz-suyu-analizleri/) kullanılmaktadır. [Bulanıklık Analizi](http://www.yesilaski.com/bulaniklik-analizi.html) ise bunlardan bir tanesidir.

>**Water Capture** projesi deniz suyunu fotoğraflayarak, sayısal bir değere dönüştürecek ve anlık veriyi aktaracak bir IoT prototipleme çalışmasıdır.

Water Capture adlı proje, _"denize kıyısı olan bir lokasyonda"_ insanların her gün sürekli birbirlerine _"Bugün deniz nasıl komşu? Gittiniz mi?"_ sorusuna verilen cevaplardan ilham almıştır. Cevap verecek komşu denize girmese bile cevabı ilk göz verisi olmaktadır. Yani bu soruya karşı insanların genel olarak verdiği cevaplar **gözleme dayalıdır.** _"Denize girmedim ama pırıl pırıl balıklar gözüküyordu."_ Veya _"Girmedim. Bugün deniz çok bulanıktı."_

Günlük pratikte bu sorunun karşılığını bilmek önemli bir ihtiyaç olarak gözlemlenmektedir. Deniz suyunun temiz olması ya da olmaması pozitif ve negatif geri bildirimler doğurmaktadır. _"Buranın denizi bitti"_ ya da _"Denizi güzeldir buranın..."_ 
>**Hatta deniz güzel gözüktüğü zaman sosyal medya paylaşımlarında denizden görüntüler çoğalır. Ve bu fotoğraflar gözleme dayalı yapılan bir testin sonucu olarak paylaşılır. Beğeni dahi alabilir.**

![Sosyal foto paylaşımı](http://www.teyid.org/ujazza/water-capture-1.png)

***

## Water Capture taslak çizimi ve ilk öneri materyalleri
Proje taslak çiziminde, fotoğrafçıların kullandıkları [beyaz dengesi ayarı](http://fotopanorama360.com/fotografta-renk-ekran-monitor-kalibrasyonu/) kartını kullanma ilkesi rehber olarak alınmıştır. **Beyaz dengesi ayarı (White Balance);** fotoğraftaki doğru olan renkleri sensör‘e yansıtabilmek için, özel olarak olarak üretilmiş renk kartları ile yapılan ayarlar ile çekilen fotoğrafların renk sıcaklığının doğru renkte olmasını sağlamak. 
![Renk kartı](http://fotopanorama360.com/wp-content/uploads/color-checker_be.jpg)

Renk kartı resmi

***

## Water Capture taslak çizimi
![Water Capture taslak çizimi](http://www.teyid.org/ujazza/water-capture-2.png)

***

## Güncel çalışmalar

Suda bulanıklığa neden olan maddeler; askıda maddeler, planktonlar ve diğer organik maddelerdir. Bulanıklık suyun optik özelliğini etkiler. [Bulanıklık ölçümünün temel prensibi](http://www.yesilaski.com/bulaniklik-analizi.html), numuneye gelen ışığın, bulanıklık tarafından absorbe edilmesine ve dağılmasına dayanır.

[Yurtdışında yapılan güncel analiz çalışmaları belirlenen standartlar doğrultusunda ortaya çıkan cihazlar/ürünler](https://publiclab.org/wiki/water-sensors) kullanımı ile laboratuvar ortamında yapılmaktadır. [Her cihaz öncelikle benzer bir "kalibrasyon ayarı" yapıldıktan](https://www.youtube.com/watch?v=4277NIHZn68) sonra "bulanıklık analizi" edilmesi gereken suyun küçük şişelere alınmasıyla cihazdan veri alınmaktadır. Ülkemizde yapılan "bulanık testleri" de aynı işlemle laboratuvarlarda yapılmaktadır.

[Bulanık sensörleri olarak tabir edilen bu cihazlarda](https://www.vernier.com/products/sensors/trb-bta/) NTU denilen "Nefelometrik Türbidite Birim" değeri kullanılmaktadır. [40 NTU hassasiyet değeri karşılığı 1'dir.](http://www.yesilaski.com/bulaniklik-analizi.html) Ve 100'e doğru büyüyen bu hassasiyet değeri "çok bulanık su" anlamına gelmektedir.

[İnsan gözü kabaca 5 veya 10 NTU'ya kadar bulanıklık seviyelerini tespit edebilir.](https://github.com/wash4all/open-turbidimeter-project#measuring-turbidity) Bulanıklıkları bundan daha düşük su numuneleri açık gözükebilir, ancak yine de dezenfeksiyon çabalarını etkilemek için yeterli miktarda kolloidal partiküller içerebilir ve ağır insan hastalıklarına neden olacak kadar yüksek miktarda kontaminant veya patojen taşıyabilir. Mevcut EPA yönetmelikleri, ABD'de konvansiyonel olarak işlemden geçirilmiş yüzey sularının belirli bir ay içindeki örneklerin sadece% 5'inde 0.3 NTU'dan daha yüksek bulanıklık gösterebileceğini ve hiçbir numunenin 1.0 NTU'dan daha yüksek bulanıklık gösterebileceğini şart koştuğu şart koşulmaktadır. Diğer ülkeler farklı standartlar kullanmaktadır ve Dünya Sağlık Örgütü (WHO) dezenfeksiyon öncesinde bulanıklık düzeylerinin 0,1 NTU'dan düşük olmasını önermektedir.

Bu cihazlar, su kalitesi çalışmalarına ek olarak, aynı zamanda kimya ve biyoloji sınıflarında çökelti oluşumunu veya yosun ve maya popülasyonlarını izlemek için kullanılabilir. Bulanıklık Sensörü hızlı kalibrasyon için yüksek kaliteli Hach StablCal ™ 100 NTU standardı ve su numuneniz için yüksek dereceli cam küvet içerir.

[Bazı cihazlar ise oldukça pahallıdır.](https://www.grainger.com/product/EXTECH-LCD-Turbidity-Meter-with-0-25KC71)

**[Türbidimetre maliyetini aşağıya çekmek, yani daha az maliyetli bir yapı için açık kaynak kodlu farklı Github çalışmasında şu not belirtilmiştir:](https://github.com/wash4all/open-turbidimeter-project#goals-for-the-turbidimeter)** Tasarım hedeflerini karşılayan açık kaynaklı bir türbidimetre, EPA'nın sıkı teknik şartlarını tam olarak karşılamayacak, ancak kırsal ve küçük ölçekli su arıtma izleme durumunu gerçekçi bir maliyetle büyük bir gelişme sağlayacaktır... Amaç, bu cihazların, daha kentsel alanlardan gelen mühendisler ve düzenleyiciler tarafından nadiren ziyaret edilen muhtemelen çok uzak bölgelerdeki nehirler, kuyular ve arıtma tesislerinde konuşlandırılması içindir. Bu nedenle, cihaz, kayıt kalımı, sorun giderme ve [su kalitesinin gerçek zamanlı gözlemlenmesini sağlamak için uzaktan bir veri toplama sistemi](https://github.com/wash4all/open-turbidimeter-project#connectivity) ile entegre olacak. Cihazdan kablosuz veri almak için birkaç farklı yol keşfediyoruz. **[Bu projede direkt mobil cihaz ile veri akışı için Ardunio çalışması yapılmaktadır.](https://www.circuitsathome.com/mcu/programming/interfacing-arduino-to-a-cellular-phone/)**

> **Water Capture** laboratuvar ortamı gerektirmeyecek bir prensibe dayalı bir prototip oluşturma çalışmasıdır.