# Cấu trúc dự án tối thiểu

Framework FullSoak hỗ trợ [Deno](https://github.com/fullsoak/deno-examples), [Bun](https://github.com/fullsoak/bun-examples), [Node.js](https://github.com/fullsoak/nodejs-examples) và [Cloudflare Workers](https://github.com/fullsoak/cloudflare-workers-examples). Dưới đây là cấu trúc thư mục tối giản cho Deno:

```
fullsoak-example
|_ src
|  |_ components
|  |  |_ Shared
|  |  |  |_ styles.css
|  |  |_ MyComponent
|  |     |_ index.tsx
|  |     |_ styles.css
|  |_ main.ts
|_ deno.jsonc
```

# Live Demo

https://fullsoak.deno.dev/lab | https://fullsoak.up.railway.app

![ssr-60-large-min](https://github.com/user-attachments/assets/00d72afd-d777-4712-bb76-84141c5eb2ad)

# Ví dụ tài liệu HTML tạo ra
<img width="850" alt="fullsoak-generated-html" src="https://github.com/user-attachments/assets/2b72bfef-6d18-4743-b9a6-5b08a28e77a3" />

# Ví dụ điểm gắn kết JS (mount point) cho mỗi trang HTML được tạo
<img width="935" alt="fullsoak-generated-js-mount" src="https://github.com/user-attachments/assets/4c88d6b2-c871-419d-aea9-9676adad10df" />

# Ví dụ component TSX tải xuống trình duyệt trực tiếp thông qua "tải sau" - lazy loading
<img width="1000" alt="fullsoak-lazyloaded-tsx-component" src="https://github.com/user-attachments/assets/b6794424-d796-446b-957f-96c4866bfe6a" />

# Framework Registry

https://jsr.io/@fullsoak/fullsoak

# Diễn Giải các Khái Niệm

## nobuild

Điều này có nghĩa là "không đóng gói" (no bundling): chúng ta không đóng gói ứng dụng thành một bundle client duy nhất (và/hoặc bundle server) - chúng ta loại bỏ tất cả các cấu hình build (webpack.client.config, webpack.server.config, tsconfig, presets, plugins, v.v.). Thay vào đó, chúng ta chạy một tệp `main.ts` nguyên trạng. Mỗi trang web được render như một tài liệu HTML riêng biệt, tự tải tệp `.js` riêng của nó (được phục vụ bởi chính framework), giống như các trang web trong những năm 90.
Các component (các tệp `.tsx`) có thể được yêu cầu trực tiếp theo thời gian thực (ví dụ: cho "tải sau" - lazy loading - nếu chúng ta chọn làm như vậy), nhờ vào đặc tả (spec) import map:

Lưu ý rằng chúng ta vẫn giữ các kỹ thuật sau:
* chuyển đổi từ JSX sang JS thuần túy (có thể bỏ qua nếu chúng ta không muốn sử dụng JSX)
* thu nhỏ (minify) / làm xấu (uglify) / xáo trộn mã code (mangling)

## SSR

Server-side rendering (Render phía máy chủ): khái niệm đến từ những năm 90 - mỗi yêu cầu (request) HTTP được phục vụ bởi một phản hồi duy nhất với nội dung `text/html` từ máy chủ. Các tệp JavaScript và CSS được liên kết theo các đặc tả HTML tiêu chuẩn.
Hydration: thêm tính tương tác cho nội dung HTTP thuần túy. Khái niệm này phổ biến trong cộng đồng React / Preact nhưng về cơ bản là một khái niệm chung.

\* ghi chú: từ "Hydration" khó dịch sang tiếng Việt một cách gẫy gọn đươc, nhưng xét ngữ cảnh, có thể dịch thoáng thành "sinh động hóa" - tuy nhiên tác giả quyết định giữ tiếng Anh gốc cho đời đơn giản 😀

## Môi trường chạy TypeScript (runtimes)

Các môi trường mà chúng ta có thể gọi trực tiếp một tệp TypeScript (`.ts`) mà không cần chuyển đổi nó thành JavaScript thuần túy trước đó. Tại thời điểm viết tài liệu này, các giải pháp cây đa cây đề trên thị trường là:

- [Deno](https://deno.com/)
- [Bun](https://bun.sh/)
- [Node.js](https://nodejs.org/en/learn/typescript/run-natively) (các phiên bản sau này và/hoặc với [tsx](https://tsx.is/))

Framework FullSoak nhắm đến mục tiêu hỗ trợ tất cả các môi trường chạy chủ đạo: [Deno](https://github.com/fullsoak/deno-examples), [Node.js](https://github.com/fullsoak/nodejs-examples), [Bun](https://github.com/fullsoak/bun-examples) và [Cloudflare Workers](https://github.com/fullsoak/cloudflare-workers-examples) (hiện trong giai đoạn thử nghiệm). Lý tưởng "**không cấu hình build**" (nobuild) là dành cho môi trường Deno, tuy nhiên sẽ được đảm bảo trên cơ sở "cố gắng hết sức có thể" cho các môi trường khác.