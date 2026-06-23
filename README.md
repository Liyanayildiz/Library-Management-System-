# Library-Management-System-
import sqlite3
from datetime import datetime

class VeritabanıYonetimi:
    def __init__(self, db_adi="kutuphane.db"):
        self.db_adi = db_adi
        self.baglanti_kur()

    def baglanti_kur(self):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            # Yabancı anahtar (Foreign Key) desteğini aktif et
            cursor.execute("PRAGMA foreign_keys = ON;")
            
            # 1. Kitaplar Tablosu (CRUD - Read/Write)
            cursor.execute("""
                CREATE TABLE IF NOT EXISTS kitaplar (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    baslik TEXT NOT NULL,
                    yazar TEXT NOT NULL,
                    isbn TEXT UNIQUE NOT NULL,
                    yayin_yili INTEGER,
                    stok_adedi INTEGER DEFAULT 1
                )
            """)
            
            # 2. Üyeler Tablosu
            cursor.execute("""
                CREATE TABLE IF NOT EXISTS uyeler (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    isim TEXT NOT NULL,
                    soyisim TEXT NOT NULL,
                    e_posta TEXT UNIQUE NOT NULL,
                    kayit_tarihi TEXT NOT NULL
                )
            """)
            
            # 3. Ödünç Alma Tablosu (İlişkisel - Foreign Keys)
            cursor.execute("""
                CREATE TABLE IF NOT EXISTS odunc_alma (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    kitap_id INTEGER,
                    uye_id INTEGER,
                    odunc_tarihi TEXT NOT NULL,
                    teslim_tarihi TEXT,
                    FOREIGN KEY (kitap_id) REFERENCES kitaplar(id),
                    FOREIGN KEY (uye_id) REFERENCES uyeler(id)
                )
            """)
            conn.commit()

    # --- KİTAP CRUD İŞLEMLERİ ---
    def kitap_ekle(self, baslik, yazar, isbn, yayin_yili, stok):
        try:
            with sqlite3.connect(self.db_adi) as conn:
                cursor = conn.cursor()
                cursor.execute("INSERT INTO kitaplar (baslik, yazar, isbn, yayin_yili, stok_adedi) VALUES (?, ?, ?, ?, ?)",
                               (baslik, yazar, isbn, yayin_yili, stok))
                conn.commit()
                return True
        except sqlite3.IntegrityError:
            return False  # ISBN benzersiz olmalı

    def kitaplari_listele(self):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            cursor.execute("SELECT * FROM kitaplar")
            return cursor.fetchall()

    def kitap_guncelle(self, kitap_id, yeni_stok):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            cursor.execute("UPDATE kitaplar SET stok_adedi = ? WHERE id = ?", (yeni_stok, kitap_id))
            conn.commit()

    def kitap_sil(self, kitap_id):
        try:
            with sqlite3.connect(self.db_adi) as conn:
                cursor = conn.cursor()
                cursor.execute("DELETE FROM kitaplar WHERE id = ?", (kitap_id,))
                conn.commit()
                return True
        except sqlite3.IntegrityError:
            return False # Ödünçte olan kitap silinemez (FK Kısıtı)

    # --- ÜYE CRUD İŞLEMLERİ ---
    def uye_ekle(self, isim, soyisim, e_posta):
        try:
            tarih = datetime.now().strftime("%Y-%m-%d")
            with sqlite3.connect(self.db_adi) as conn:
                cursor = conn.cursor()
                cursor.execute("INSERT INTO uyeler (isim, soyisim, e_posta, kayit_tarihi) VALUES (?, ?, ?, ?)",
                               (isim, soyisim, e_posta, tarih))
                conn.commit()
                return True
        except sqlite3.IntegrityError:
            return False

    def uyeleri_listele(self):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            cursor.execute("SELECT * FROM uyeler")
            return cursor.fetchall()

    # --- ÖDÜNÇ ALMA SİSTEMİ (İŞ MANTIĞI VE TEST DURUMLARI) ---
    def odunc_ver(self, kitap_id, uye_id):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            
            # Test Durumu 1: Kitap stokta var mı?
            cursor.execute("SELECT stok_adedi FROM kitaplar WHERE id = ?", (kitap_id,))
            kitap = cursor.fetchone()
            if not kitap or kitap[0] <= 0:
                return "HATA: Kitap stokta yok veya bulunamadı!"

            # İşlem: Ödünç kaydı aç ve stoku 1 azalt
            tarih = datetime.now().strftime("%Y-%m-%d %H:%M")
            cursor.execute("INSERT INTO odunc_alma (kitap_id, uye_id, odunc_tarihi) VALUES (?, ?, ?)", 
                           (kitap_id, uye_id, tarih))
            cursor.execute("UPDATE kitaplar SET stok_adedi = stok_adedi - 1 WHERE id = ?", (kitap_id,))
            conn.commit()
            return "BAŞARILI: Kitap ödünç verildi."

    def iade_al(self, odunc_id):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            
            # Test Durumu 2: Böyle bir aktif ödünç işlemi var mı?
            cursor.execute("SELECT kitap_id, teslim_tarihi FROM odunc_alma WHERE id = ?", (odunc_id,))
            kayit = cursor.fetchone()
            if not kayit:
                return "HATA: Ödünç kaydı bulunamadı!"
            if kayit[1] is not None:
                return "HATA: Bu kitap zaten iade edilmiş!"

            # İşlem: Teslim tarihini güncelle ve stoku 1 artır
            tarih = datetime.now().strftime("%Y-%m-%d %H:%M")
            cursor.execute("UPDATE odunc_alma SET teslim_tarihi = ? WHERE id = ?", (tarih, odunc_id))
            cursor.execute("UPDATE kitaplar SET stok_adedi = stok_adedi + 1 WHERE id = ?", (kayit[0],))
            conn.commit()
            return "BAŞARILI: Kitap iade alındı."

    def aktif_oduncleri_listele(self):
        with sqlite3.connect(self.db_adi) as conn:
            cursor = conn.cursor()
            cursor.execute("""
                SELECT o.id, k.baslik, u.isim || ' ' || u.soyisim, o.odunc_tarihi 
                FROM odunc_alma o
                JOIN kitaplar k ON o.kitap_id = k.id
                JOIN uyeler u ON o.uye_id = u.id
                WHERE o.teslim_tarihi IS NULL
            """)
            return cursor.fetchall()
            from veritabani import VeritabanıYonetimi
import sys

def menu():
    db = VeritabanıYonetimi()
    
    while True:
        print("\n--- KÜTÜPHANE YÖNETİM SİSTEMİ CLI ---")
        print("1. Yeni Kitap Ekle")
        print("2. Kitapları Listele")
        print("3. Kitap Sil")
        print("4. Yeni Üye Ekle")
        print("5. Üyeleri Listele")
        print("6. Kitap Ödünç Ver (Test Durumu İçerir)")
        print("7. Kitap İade Al (Test Durumu İçerir)")
        print("8. Aktif Ödünç Listesi")
        print("0. Çıkış")
        
        secim = input("Lütfen bir işlem seçin: ")
        
        if secim == "1":
            baslik = input("Kitap Adı: ")
            yazar = input("Yazar: ")
            isbn = input("ISBN: ")
            yayin_yili = input("Yayın Yılı: ")
            stok = input("Stok Adedi: ")
            if db.kitap_ekle(baslik, yazar, isbn, int(yayin_yili), int(stok)):
                print("Kitap başarıyla eklendi!")
            else:
                print("Hata: Bu ISBN numarası zaten kayıtlı.")
                
        elif secim == "2":
            kitaplar = db.kitaplari_listele()
            print("\nID | Başlık | Yazar | ISBN | Yıl | Stok")
            for k in kitaplar:
                print(f"{k[0]} | {k[1]} | {k[2]} | {k[3]} | {k[4]} | {k[5]}")
                
        elif secim == "3":
            k_id = input("Silinecek Kitap ID: ")
            if db.kitap_sil(int(k_id)):
                print("Kitap silindi.")
            else:
                print("Hata: Kitap silinemedi (Ödünç alınmış olabilir).")

        elif secim == "4":
            isim = input("Üye Adı: ")
            soyisim = input("Üye Soyadı: ")
            e_posta = input("E-Posta: ")
            if db.uye_ekle(isim, soyisim, e_posta):
                print("Üye başarıyla kaydedildi.")
            else:
                print("Hata: Bu e-posta adresi zaten kullanımda.")

        elif secim == "5":
            uyeler = db.uyeleri_listele()
            print("\nID | İsim | Soyisim | E-Posta | Kayıt Tarihi")
            for u in uyeler:
                print(f"{u[0]} | {u[1]} | {u[2]} | {u[3]} | {u[4]}")

        elif secim == "6":
            print("\n--- Kitap Ödünç Verme ---")
            k_id = input("Kitap ID: ")
            u_id = input("Üye ID: ")
            sonuc = db.odunc_ver(int(k_id), int(u_id))
            print(sonuc)

        elif secim == "7":
            print("\n--- Kitap İade Alma ---")
            o_id = input("Ödünç İşlem ID: ")
            sonuc = db.iade_al(int(o_id))
            print(sonuc)

        elif secim == "8":
            aktifler = db.aktif_oduncleri_listele()
            print("\nİşlem ID | Kitap Adı | Üye Ad Soyad | Ödünç Tarihi")
            for a in aktifler:
                print(f"{a[0]} | {a[1]} | {a[2]} | {a[3]}")

        elif secim == "0":
            print("Sistemden çıkılıyor. İyi günler!")
            sys.exit()
        else:
            print("Geçersiz seçim, tekrar deneyin.")

if __name__ == "__main__":
    menu()
