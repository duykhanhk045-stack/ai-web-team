# Báo cáo tuần

## Kế hoạch
{
  "frontend": [
    "Trang chủ tải chậm trên điện thoại",
    "Thêm trang Liên hệ có form"
  ],
  "seo": [
    "Cập nhật meta title và description cho SEO"
  ]
}

## frontend
Chào bạn, với tư cách là Frontend Developer, tôi đề xuất giải pháp xử lý 2 vấn đề trên như sau:

---

### PHẦN 1: Khắc phục tải chậm trên Mobile (Performance Optimization)

**Nguyên nhân chính thường do:** Ảnh nặng, chưa tối ưu code JavaScript, và chưa lazy-load tài nguyên.

**Giải pháp đề xuất:**
1. Thêm `loading="lazy"` cho tất cả các thẻ `<img>` không nằm trong màn hình đầu tiên (Above-the-fold).
2. Nén ảnh sang định dạng WebP.
3. Chia nhỏ bundle JS (nếu dùng React/Vue) hoặc tối ưu CSS.

**Code cụ thể (HTML/React):**
```html
<!-- Tối ưu hình ảnh trên mobile -->
<img 
  src="/images/hero-mobile.webp" 
  alt="Banner Trang Chủ" 
  width="600" 
  height="400"
  fetchpriority="high" <!-- Ưu tải ảnh đầu trang -->
>

<img 
  src="/images/product-1.webp" 
  alt="Sản phẩm 1" 
  loading="lazy" <!-- Tải chậm các ảnh bên dưới -->
  width="300" 
  height="300"
>
```

---

### PHẦN 2: Thêm trang Liên hệ có Form (Contact Page)

Tôi sẽ cung cấp một Component Form Liên hệ chuẩn UI/UX, responsive tốt trên mobile, kèm validate cơ bản bằng Tailwind CSS (hoặc CSS thuần tương đương).

**Code Component (React / JSX):**

```jsx
import React, { useState } from 'react';

export default function ContactPage() {
  const [formData, setFormData] = useState({ name: '', email: '', message: '' });
  const [status, setStatus] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    setStatus('Đang gửi...');
    
    // Giả lập gọi API gửi form
    setTimeout(() => {
      setStatus('Gửi liên hệ thành công! Chúng tôi sẽ phản hồi sớm.');
      setFormData({ name: '', email: '', message: '' });
    }, 1500);
  };

  return (
    <main className="max-w-xl mx-auto px-4 py-12">
      <h1 className="text-3xl font-bold mb-6 text-center">Liên hệ với chúng tôi</h1>
      
      <form onSubmit={handleSubmit} className="space-y-4 bg-white p-6 rounded-lg shadow-md">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Họ tên</label>
          <input 
            type="text" 
            required
            className="w-full px-4 py-2 border rounded-md focus:ring-2 focus:ring-blue-500 outline-none"
            value={formData.name}
            onChange={(e) => setFormData({...formData, name: e.target.value})}
            placeholder="Nguyễn Văn A"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Email</label>
          <input 
            type="email" 
            required
            className="w-full px-4 py-2 border rounded-md focus:ring-2 focus:ring-blue-500 outline-none"
            value={formData.email}
            onChange={(e) => setFormData({...formData, email: e.target.value})}
            placeholder="email@example.com"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Nội dung</label>
          <textarea 
            rows="4" 
            required
            className="w-full px-4 py-2 border rounded-md focus:ring-2 focus:ring-blue-500 outline-none"
            value={formData.message}
            onChange={(e) => setFormData({...formData, message: e.target.value})}
            placeholder="Nhập nội dung cần hỗ trợ..."
          />
        </div>

        <button 
          type="submit" 
          className="w-full bg-blue-600 text-white py-2 rounded-md font-medium hover:bg-blue-700 transition"
        >
          Gửi liên hệ
        </button>

        {status && <p className="text-center text-sm mt-3 text-green-600 font-medium">{status}</p>}
      </form>
    </main>
  );
}
```

### Đề xuất tiếp theo cho bạn:
1. Bạn đang dùng framework nào cho dự án (React/Next.js, Vue/Nuxt, hay HTML/WordPress)? Tôi có thể tinh chỉnh lại code chuẩn xác hơn.
2. Có cần tích hợp sẵn API gửi mail (như EmailJS hoặc Formspree) vào form liên hệ trên không?

## seo
Chào bạn! Tôi đã sẵn sàng hỗ trợ bạn tối ưu hóa **Meta Title** và **Meta Description** chuẩn SEO để tăng tỷ lệ nhấp chuột (CTR) và cải thiện thứ hạng trên Google.

Để bắt đầu, bạn vui lòng cung cấp cho tôi các thông tin sau nhé:

1. **URL hoặc Chủ đề/Nội dung chính** của trang web bạn muốn tối ưu.
2. **Từ khóa chính** (Focus Keyword) bạn muốn nhắm đến.
3. **Từ khóa phụ** (nếu có).
4. **Đối tượng mục tiêu** hoặc thông điệp đặc biệt bạn muốn truyền tải (ví dụ: giảm giá, miễn phí vận chuyển, cam kết chất lượng...).
5. **Thương hiệu** của bạn (để tôi căn chỉnh độ dài hiển thị trên SERP nếu cần).

Ngay khi nhận được thông tin, tôi sẽ gửi cho bạn một vài lựa chọn Meta Title (dưới 60 ký tự) và Meta Description (dưới 150-160 ký tự) được tối ưu tốt nhất!

## QA review
Chào bạn, với tư cách là **QA (Quality Assurance)**, tôi đã review phần đề xuất và code của team (gồm Frontend và SEO). Nhìn chung, các giải pháp đưa ra khá cơ bản và đúng hướng, tuy nhiên vẫn còn tồn tại một số **lỗi kỹ thuật (bugs)**, **rủi ro tiềm ẩn về trải nghiệm người dùng (UX)** và **thiếu sót về mặt kiểm thử (Testing gaps)** cần phải khắc phục trước khi đưa vào code base chính thức.

Dưới đây là chi tiết các lỗi và rủi ro cần xử lý:

---

### PHẦN 1: REVIEW CODE FRONTEND

#### 1. Lỗi cú pháp (Syntax Error) trong HTML snippet
*   **Vị trí:** Đoạn code HTML tối ưu ảnh.
*   **Vấn đề:** Đặt comment HTML nằm *bên trong* thẻ tag `<img ... >`.
    ```html
    <img 
      src="/images/hero-mobile.webp" 
      alt="Banner Trang Chủ" 
      width="600" 
      height="400"
      fetchpriority="high" <!-- LỖI: Comment kiểu này làm hỏng HTML attribute -->
    >
    ```
*   **Rủi ro:** Trình duyệt sẽ hiểu sai cú pháp, gây ra lỗi parse HTML, ảnh hưởng đến việc hiển thị ảnh hoặc làm mất attribute `fetchpriority`.
*   **Khắc phục:** Sửa lại vị trí comment ra ngoài thẻ `<img>`.
    ```html
    <!-- Ưu tiên tải ảnh đầu trang -->
    <img 
      src="/images/hero-mobile.webp" 
      alt="Banner Trang Chủ" 
      width="600" 
      height="400"
      fetchpriority="high"
    >
    ```

#### 2. Rủi ro UX/UI & Trạng thái lỗi (Error State) trong Form Liên Hệ
*   **Vị trí:** Component `ContactPage`.
*   **Vấn đề:** 
    *   **Thiếu xử lý lỗi API (Error Handling):** Trong hàm `handleSubmit`, chỉ viết code `setTimeout` trả về thành công giả lập (`1500ms`). Trong thực tế, API gọi backend hoàn toàn có thể thất bại (lỗi mạng, lỗi 500 từ server). Form hiện tại không có biến `error` hay UI thông báo khi gửi thất bại.
    *   **Double Submit (Gửi trùng lặp):** Khi người dùng bấm nút "Gửi liên hệ", nút bấm không bị disable (`disabled={true}`) và trạng thái `status` chỉ hiện chữ "Đang gửi...". Người dùng thiếu kiên nhẫn có thể bấm liên tục nhiều lần, dẫn đến việc bắn nhiều request lên server.
    *   **Accessibility (a11y) & Screen Reader:** Thẻ `<p>{status}</p>` thông báo kết quả nhưng không có thuộc tính `role="status"` hoặc `aria-live="polite"`, người dùng khiếm thị sử dụng trình đọc màn hình sẽ không nhận được thông báo khi form submit thành công.
*   **Khắc phục đề xuất cho Dev:**
    *   Thêm `disabled={status === 'Đang gửi...'}` vào nút Submit.
    *   Bổ sung state `error` để catch lỗi khi gọi API thực tế.
    *   Thêm `role="status"` cho thẻ hiển thị thông báo.

#### 3. Rủi ro về Performance (Performance Pitfall)
*   Frontend đề xuất nén ảnh sang WebP và thêm `loading="lazy"`. Đây là việc tốt, tuy nhiên QA cần lưu ý team:
    *   Việc dùng `loading="lazy"` cho ảnh quá gần màn hình đầu tiên (near above-the-fold) có thể gây ra hiện tượng **CLS (Cumulative Layout Shift)** hoặc làm chậm quá trình hiển thị nếu không định nghĩa sẵn `width` và `height` rõ ràng. (May mắn là đoạn code mẫu đã có `width` và `height`, cần đảm bảo CSS không ghi đè làm méo ảnh).

---

### PHẦN 2: REVIEW PHẦN SEO

*   **Vấn đề:** Phần SEO mới chỉ dừng lại ở bước "đặt câu hỏi/yêu cầu user cung cấp thông tin" chứ chưa có sản phẩm bàn giao cụ thể.
*   **Rủi ro:** Chậm tiến độ công việc nếu người quản lý/khách hàng chưa cung cấp ngay thông tin, dẫn đến việc thiếu Meta Tags khi triển khai code.
*   **Khắc phục:** Yêu cầu bộ phận SEO ngay lập tức đưa ra một **Template/Mockup ví dụ** (ví dụ cho một trang Thương mại điện tử hoặc Trang chủ cụ thể) thay vì chờ đợi, để Frontend có chỗ tích hợp sẵn các thẻ `<title>`, `<meta name="description">`, và các thẻ Open Graph (OG tags).

---

### 📋 KẾT LUẬN & YÊU CẦU CHO TEAM:
1. **Frontend Dev:** Sửa lại lỗi cú pháp HTML ở thẻ `<img>` và cập nhật lại logic xử lý nút bấm (chống double-click) + trạng thái lỗi cho Form liên hệ.
2. **SEO:** Cần cung cấp sẵn khung chuẩn (template) ngay trong hôm nay để không block tiến độ tích hợp của Frontend.