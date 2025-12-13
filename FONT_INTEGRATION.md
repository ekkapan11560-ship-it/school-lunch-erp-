การติดตั้งฟอนต์ Sarabun (Thaisarabun)

1) วิธีเร็วที่สุด (Google Fonts CDN)

เพิ่มบรรทัดนี้ใน `<head>` ของ HTML หรือ import ใน CSS ของโปรเจค:

    <link rel="stylesheet" href="/assets/css/fonts.css">

ไฟล์ `assets/css/fonts.css` จะดึงฟอนต์จาก Google Fonts แล้วตั้งเป็นฟอนต์เริ่มต้นของหน้า

2) ถ้าต้องการเก็บฟอนต์ใน repo (ไฟล์ .woff2/.woff/.ttf)

 - วางไฟล์ฟอนต์ไว้ที่ `assets/fonts/`
 - แทนการใช้ `@import` ให้เพิ่ม `@font-face` ตัวอย่างเช่น:

```css
@font-face {
  font-family: 'SarabunLocal';
  src: url('/assets/fonts/Sarabun-Regular.woff2') format('woff2'),
       url('/assets/fonts/Sarabun-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body { font-family: 'SarabunLocal', sans-serif; }
```

3) ทดสอบ

 - เปิดหน้าเว็บในเบราว์เซอร์และเช็คว่าไฟล์ CSS ถูกโหลด (Network → fonts)
 - ถ้าพบปัญหา ส่งไฟล์ `.woff2` มาให้ผม ผมจะช่วยวางและปรับ `@font-face` ให้
