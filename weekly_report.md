# Báo cáo tuần

## Kế hoạch
{
  "frontend": [
    "Trang chủ tải chậm trên điện thoại",
    "Thêm trang 'Liên hệ' có form"
  ],
  "seo": [
    "Cập nhật meta title và description cho SEO"
  ]
}

## frontend
Chào bạn, với tư cách là Frontend Developer, tôi hiểu vấn đề tải chậm trên mobile ảnh hưởng rất lớn đến trải nghiệm người dùng (UX) và tỷ lệ chuyển đổi (Conversion Rate), đặc biệt là khi chúng ta vừa thêm một tính năng mới (Trang Liên hệ).

Dưới đây là kế hoạch và code đề xuất để tối ưu trang chủ và tạo trang Liên hệ chuẩn mobile-first.

---

### PHẦN 1: Tối ưu tải chậm trên điện thoại (Trang chủ)

**Nguyên nhân chính trên mobile:** Ảnh quá lớn, JavaScript chưa được tối ưu, và render-blocking.

#### Giải pháp & Code đề xuất:

**1. Tối ưu hình ảnh (Lazy Loading & Responsive Images)**
Không bao giờ dùng ảnh desktop cho mobile. Sử dụng thuộc tính `loading="lazy"` và `<picture>`.

```html
<!-- Trước đây -->
<img src="/images/hero-banner.jpg" alt="Banner">

<!-- Đề xuất cải thiện -->
<picture>
  <!-- Ảnh nhỏ cho mobile -->
  <media="(max-width: 768px)" srcset="/images/hero-banner-mobile.webp">
  <!-- Ảnh lớn cho desktop -->
  <srcset="/images/hero-banner-desktop.webp">
  <img src="/images/hero-banner-desktop.jpg" alt="Banner" loading="lazy" width="600" height="400">
</picture>
```

**2. Giảm tải CSS/JS (Critical CSS)**
Chỉ tải các CSS cần thiết cho màn hình đầu tiên (Above the fold), phần còn lại load async.

```html
<link rel="preload" href="/css/critical.css" as="style">
<link rel="stylesheet" href="/css/critical.css">

<!-- Load CSS chính dạng async -->
<link rel="stylesheet" href="/css/main.css" media="print" onload="this.media='all'">
```

---

### PHẦN 2: Thêm trang 'Liên hệ' có form (Responsive & Accessible)

Tạo file `contact.html` (hoặc component tương ứng trong React/Vue). Tôi sẽ cung cấp code HTML/Tailwind CSS chuẩn, nhẹ và tối ưu cho mobile (dễ bấm, input không bị zoom trên iOS).

#### Code `contact.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Liên hệ với chúng tôi</title>
    <!-- Sử dụng Tailwind CSS qua CDN cho nhanh, hoặc import CSS dự án -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Ngăn iOS zoom khi focus input (font-size phải >= 16px) */
        @media screen and (max-width: 768px) {
            input, textarea, select {
                font-size: 16px !important;
            }
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <main class="max-w-xl mx-auto px-4 py-8 md:py-16">
        <div class="bg-white p-6 md:p-8 rounded-2xl shadow-sm border border-gray-100">
            <h1 class="text-2xl md:text-3xl font-bold mb-2 text-gray-900">Liên hệ</h1>
            <p class="text-gray-600 mb-6 text-sm md:text-base">Hãy để lại thông tin, chúng tôi sẽ phản hồi trong 24h.</p>

            <form id="contactForm" action="/api/contact" method="POST" class="space-y-4">
                <!-- Họ tên -->
                <div>
                    <label for="name" class="block text-sm font-medium text-gray-700 mb-1">Họ và tên *</label>
                    <input type="text" id="name" name="name" required
                        class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none transition"
                        placeholder="Nguyễn Văn A">
                </div>

                <!-- Email -->
                <div>
                    <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Email *</label>
                    <input type="email" id="email" name="email" required
                        class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none transition"
                        placeholder="email@example.com">
                </div>

                <!-- Số điện thoại (Tối ưu bàn phím số trên mobile) -->
                <div>
                    <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">Số điện thoại</label>
                    <input type="tel" id="phone" name="phone" inputmode="tel"
                        class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none transition"
                        placeholder="0912345678">
                </div>

                <!-- Nội dung -->
                <div>
                    <label for="message" class="block text-sm font-medium text-gray-700 mb-1">Nội dung *</label>
                    <textarea id="message" name="message" rows="4" required
                        class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-blue-500 focus:outline-none transition"
                        placeholder="Bạn cần hỗ trợ gì?"></textarea>
                </div>

                <!-- Nút Submit (Tăng kích thước tap target trên mobile: min-height 44px) -->
                <button type="submit" 
                    class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-3.5 px-6 rounded-lg transition duration-200 flex items-center justify-center min-h-[48px]">
                    Gửi yêu cầu
                </button>
            </form>
        </div>
    </main>

    <!-- Script xử lý nhẹ nhàng -->
    <script>
        const form = document.getElementById('contactForm');
        form.addEventListener('submit', async (e) => {
            e.preventDefault();
            const submitBtn = form.querySelector('button[type="submit"]');
            submitBtn.disabled = true;
            submitBtn.textContent = 'Đang gửi...';

            // Giả lập gửi API (Thay bằng fetch thực tế của bạn)
            setTimeout(() => {
                alert('Gửi liên hệ thành công!');
                form.reset();
                submitBtn.disabled = false;
                submitBtn.textContent = 'Gửi yêu cầu';
            }, 1000);
        });
    </script>
</body>
</html>
```

### Checklist tiếp theo cho bạn:
1. **Chạy thử Google Lighthouse** trên điện thoại để check điểm Performance của trang chủ.
2. **Nén ảnh** về định dạng `.webp` cho toàn bộ trang chủ.
3. Đảm bảo form liên hệ đã được kết nối với Backend hoặc dịch vụ bên thứ 3 (như Formspree, EmailJS nếu chưa có API riêng).

## seo
Chào bạn! Với tư cách là chuyên gia SEO và nội dung website, tôi rất sẵn lòng giúp bạn tối ưu hóa **Meta Title** và **Meta Description** để cải thiện tỷ lệ nhấp chuột (CTR) và thăng hạng trên trang kết quả tìm kiếm (SERP).

Để tôi có thể viết những thẻ chuẩn SEO, thu hút và đúng trọng tâm nhất, bạn vui lòng cung cấp cho tôi các thông tin sau nhé:

1. **URL hoặc Chủ đề/Nội dung chính** của trang web đó là gì?
2. **Từ khóa chính** (Focus Keyword) bạn muốn nhắm tới là gì?
3. **Đối tượng mục tiêu** của trang này là ai? (Ví dụ: khách hàng mua sắm, người tìm kiếm thông tin, B2B...)
4. **Kêu gọi hành động (CTA)** bạn muốn hướng tới là gì? (Ví dụ: Mua ngay, Xem chi tiết, Đăng ký nhận tư vấn...)
5. **Giới hạn ký tự** (nếu có yêu cầu riêng, thông thường Title < 60 ký tự và Description < 150-160 ký tự).

---
*💡 Trong lúc chờ bạn gửi thông tin, đây là công thức chuẩn mà tôi thường áp dụng:*
* **Meta Title:** `[Từ khóa chính] - [USP/Lợi ích nổi bật] | [Tên thương hiệu]`
* **Meta Description:** `[Từ khóa chính] + [Mô tả nội dung/Giải quyết vấn đề] + [Kêu gọi hành động hấp dẫn (CTA)].`

Bạn hãy gửi thông tin chi tiết cho tôi nhé!

## QA review
Chào bạn, với tư cách là **QA (Quality Assurance)**, tôi đã review kỹ phần đóng góp của team (Frontend và SEO). Dưới đây là các lỗi, rủi ro cần khắc phục trước khi đưa code này lên môi trường Staging/Production:

---

### 1. REVIEW PHẦN FRONTEND

#### 🔴 Lỗi cú pháp (Syntax Error) nghiêm trọng trong HTML:
* **Vị trí:** Đoạn code `<picture>` ở Phần 1 (Tối ưu hình ảnh).
* **Chi tiết lỗi:** 
  1. Thẻ `<media="...">` không hợp lệ trong HTML. Đúng chuẩn phải là `<source media="(max-width: 768px)" srcset="/images/hero-banner-mobile.webp">`.
  2. Thuộc tính `srcset` bị đặt nhầm trực tiếp vào thẻ `>` hoặc thiếu thẻ `<source>` cho desktop.
* **Đề xuất sửa lại:**
  ```html
  <picture>
    <source media="(max-width: 768px)" srcset="/images/hero-banner-mobile.webp" type="image/webp">
    <source media="(min-width: 769px)" srcset="/images/hero-banner-desktop.webp" type="image/webp">
    <img src="/images/hero-banner-desktop.jpg" alt="Banner" loading="lazy" width="600" height="400">
  </picture>
  ```

#### ⚠️ Rủi ro về Hiệu năng & Bảo mật (Performance & Security Risks):
1. **Sử dụng Tailwind CSS qua CDN (`script src="https://cdn.tailwindcss.com"`):**
   * *Rủi ro:* CDN của Tailwind bản script-based (Play CDN) chỉ dùng cho mục đích phát triển (Development). Nó làm trình duyệt phải biên dịch CSS ở phía client (runtime), gây **tụt điểm Performance (LCP, TBT) trên Google Lighthouse** và có thể bị chặn bởi một số chính sách CSP (Content Security Policy) ngặt nghèo trên Production.
   * *Giải pháp:* Cần build CSS production bằng PostCSS/CLI thay vì dùng CDN script.
2. **Thiếu xử lý lỗi (Error Handling) khi gọi API form:**
   * *Rủi ro:* Trong phần script xử lý submit form, team dùng `setTimeout` giả lập và luôn báo thành công (`alert('Gửi liên hệ thành công!')`). Khi tích hợp API thật, nếu mạng lỗi hoặc server trả về mã lỗi 500/400, người dùng sẽ không biết vì nút bấm cứ bị kẹt ở trạng thái "Đang gửi..." hoặc báo thành công ảo.
   * *Giải pháp:* Cần bọc trong khối `try/catch` với `fetch()`, và xử lý hiển thị thông báo lỗi cụ thể cho người dùng (ví dụ: "Gửi thất bại, vui lòng thử lại sau").
3. **Trải nghiệm người dùng (UX) với `alert()`:**
   * *Rủi ro:* Dùng hàm `alert()` mặc định của trình duyệt trông rất thiếu chuyên nghiệp và UX kém trên mobile.
   * *Giải pháp:* Thay thế bằng một toast message hoặc modal thông báo nội bộ của trang web.

#### 🔎 Thiếu sót về Functional & Accessibility Testing Checklist:
* **Validation phía Client:** Các input như `email` và `phone` mới chỉ dựa vào HTML5 validation cơ bản (`required`, `type="email"`). Cần test xem định dạng số điện thoại Việt Nam (10 chữ số, bắt đầu bằng số 0) có cần Regex chặn từ đầu hay không.
* **Accessibility (a11y):** Khi form đang submit, ngoài việc disable nút, cần thêm thuộc tính `aria-busy="true"` hoặc thông báo cho trình đọc màn hình (Screen Reader) biết trạng thái đang xử lý.

---

### 2. REVIEW PHẦN SEO

* **Trạng thái:** Thành viên SEO đang ở bước **chờ input từ người dùng** để viết Meta Title và Meta Description cho trang Liên hệ.
* **Rủi ro/Nhắc nhở cho QA:** 
  * Hiện tại trang `contact.html` do Frontend cung cấp đang có title chung chung: `<title>Liên hệ với chúng tôi</title>`. 
  * Cần đảm bảo khi SEO team đưa ra Title/Description chính thức, Frontend phải tích hợp ngay vào thẻ `<head>` của trang `contact.html`, kèm theo các thẻ Open Graph (OG tags) để khi chia sẻ link lên Facebook/Zalo hiển thị đúng chuẩn.

---

### 📋 KẾT LUẬN & QUYẾT ĐỊNH CỦA QA:
* **Trạng thái:** **REJECTED (Yêu cầu sửa đổi)**
* **Hành động tiếp theo:** 
  1. Frontend bắt buộc phải fix lỗi cú pháp thẻ `<picture>`.
  2. Thay thế Tailwind CDN bằng file CSS build production.
  3. Bổ sung `try/catch` xử lý API thật cho form liên hệ và thay thế `alert()`.
  4. Sau khi fix xong, mời team gửi lại bản update để QA tiến hành test lại (Re-test) trên thiết bị mobile thực tế.