# Iris Veri Seti – Sınıflandırma Projesi

## 1. Proje Hakkında
Bu proje, klasik **Iris veri seti** kullanılarak **çok sınıflı sınıflandırma** problemini çözmeyi amaçlamaktadır.  
Hedef, verilen çiçek özellikleri ile çiçeğin türünü tahmin etmektir.

---

## 2. Veri Seti
- **Kaynak:** [UCI Machine Learning Repository – Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)  
- **Özellikler:**  
  1. Sepal.Length (cm)  
  2. Sepal.Width (cm)  
  3. Petal.Length (cm)  
  4. Petal.Width (cm)  
- **Sınıflar (target):**  
  - Setosa  
  - Versicolor  
  - Virginica  
- **Toplam örnek sayısı:** 150  
- **Eksik değer:** Yok  

---

## 3. Veri Analizi ve Görselleştirme
- Temel özet tablolar ve scatter plotlar ile özellikler incelendi.  
- Özellikle Petal.Length ve Petal.Width, tür ayrımı için güçlü sinyal sağlıyor.  

---

## 4. Kullanılan Modeller
- **Logistic Regression (Multinomial)**  
- **Support Vector Machine (Linear Kernel)**  
- **Random Forest Classifier**  

Tüm modeller R’ın **caret paketi** kullanılarak 5-katlı cross-validation ile eğitildi.  

---

## 5. Model Performansları

| Model                | Accuracy |
|----------------------|----------|
| Logistic Regression  | 0.978    |
| SVM                  | 0.956    |
| Random Forest        | 0.933    |

**Yorumlar:**  
- Logistic Regression en yüksek doğruluk verdi (%97.8).  
- Hatalar genellikle **versicolor ↔ virginica** sınıfları arasında gerçekleşti.  
- Setosa sınıfı tüm modellerde %100 doğru sınıflandırıldı.  

---

## 6. Kullanılan R Paketleri
- `caret` – Model eğitimi ve cross-validation  
- `nnet` – Multinomial Logistic Regression  
- `e1071` – SVM  
- `randomForest` – Random Forest  
- `ggplot2` – Görselleştirme  

---

## 7. Çalıştırma Talimatları
1. Gerekli paketleri yükleyin:  

```r
install.packages(c("caret", "nnet", "e1071", "randomForest", "ggplot2"))
