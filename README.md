# aging-prediction
Aging Prediction on Facial Images Benchmarking Repository

## Docker ile Çalıştırma
- İmajı inşa et: `docker build -t aging-prediction -f .devcontainer/Dockerfile .`
- Çalıştır (GPU ve büyük shared memory ile):  
  `docker run --gpus all --shm-size 8g -it --rm -v %CD%:/workspace aging-prediction /bin/bash`
- Konteyner içinde kod `/workspace` altında olacak; `pip list` ile kurulumları görebilirsin.

## Git ile Gönderim (örnek adımlar)
1. Değişiklikleri kontrol et: `git status`
2. Dosyaları ekle: `git add .`
3. Commit oluştur: `git commit -m "Açıklayıcı bir mesaj"`
4. Uzak depo ayarlıysa gönder: `git push origin main` (veya ilgili branch adı)

> Not: Uzak repoya gönderim için erişim anahtarının/credential’ın tanımlı olması gerekir.
