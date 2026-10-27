**Câu 1** *(Nhận biết – 0,8 điểm)*

Khi khởi chạy một container, Docker dùng image làm khuôn mẫu. Image được build từ Dockerfile và gồm nhiều layer xếp chồng lên nhau, mỗi layer là kết quả của một bước build. Hình 1 minh họa image `backend:1.0` với bốn layer như vậy, cùng ba container A, B và C được khởi chạy từ chính image này.

Dựa vào Hình 1, phát biểu nào mô tả **đúng** quan hệ giữa image và ba container?

- A. Mỗi container giữ một bản sao đầy đủ của image và ghi thay đổi trực tiếp vào bản sao đó.
- B. Ba container dùng chung các layer chỉ đọc của image, còn những thay đổi phát sinh trong lúc chạy được ghi vào writable layer riêng của từng container.
- C. Khi container A tạo một file mới, file đó được ghi thẳng vào image nên container B và C cũng nhìn thấy.
- D. Muốn chạy ba container như trong hình, cần build ba image riêng từ cùng một Dockerfile.

**Đáp án: B**

**Giải thích:**

- **B đúng.** Các layer của image chỉ cho phép đọc và được dùng chung bởi mọi container tạo từ image đó. Mỗi container có thêm một writable layer riêng nằm phía trên, và mọi thay đổi trong lúc chạy đều được ghi vào đây.
- **A sai.** Docker không sao chép image cho từng container. Nhờ dùng chung layer, việc chạy thêm container gần như không tốn thêm dung lượng cho phần image.
- **C sai.** Image không bị thay đổi khi container chạy. File mới chỉ nằm trong writable layer của container A, vì vậy container B và C không nhìn thấy.
- **D sai.** Một image có thể tạo ra nhiều container độc lập, đúng như Hình 1 thể hiện.

---

**Câu 2** *(Nhận biết – 0,8 điểm)*

Trong quá trình chạy, ứng dụng có thể ghi dữ liệu vào nhiều thư mục khác nhau, nhưng không phải thư mục nào cũng được lưu ở cùng một nơi. Ở Hình 1, ngoài writable layer riêng, container C còn được mount thêm named volume `model-artifacts` tại thư mục `/models` để lưu các file model.

Giả sử ứng dụng trong container C ghi ra hai file: một file cache trong thư mục tạm `/tmp`, và một file trọng số model trong thư mục `/models`. Sau đó, người dùng xóa container C bằng lệnh `docker rm -f` và không thực hiện thêm thao tác nào khác. Điều gì xảy ra với hai file này?

- A. Cả hai file đều bị xóa, vì chúng cùng nằm bên trong container C.
- B. File cache bị xóa cùng writable layer của container C, còn file trọng số model vẫn được giữ lại trong volume `model-artifacts`.
- C. Cả hai file đều còn, vì Docker tự lưu các thay đổi của container vào image trước khi xóa container.
- D. File cache vẫn còn vì nằm trong writable layer, còn file trọng số model bị xóa vì volume bị xóa theo container.

**Đáp án: B**

**Giải thích:**

- **B đúng.** Writable layer gắn với vòng đời của container nên bị xóa cùng container. Thư mục `/models` là nơi volume được mount vào, và dữ liệu ghi ở đó thực chất nằm trong volume chứ không nằm trong container. Volume chỉ bị xóa khi người dùng chủ động yêu cầu, chẳng hạn bằng `docker volume rm`.
- **A sai.** Phương án này cho rằng mọi thư mục bên trong container đều thuộc writable layer, trong khi `/models` thực chất trỏ tới volume.
- **C sai.** Docker không tự ghi thay đổi của container vào image. Muốn tạo image mới từ một container, người dùng phải chủ động chạy `docker commit`, và đây cũng không phải cách làm được khuyến khích.
- **D sai.** Phương án này đảo ngược vòng đời của hai nơi lưu trữ.

**Câu 3** *(Nhận biết – 0,8 điểm)*

Khi đưa image lên registry, nhóm phát triển thường đặt tag như 1.0 hay latest để đánh dấu phiên bản. Bên cạnh tag, registry còn gán cho mỗi image một digest, là chuỗi bắt đầu bằng sha256. Hình 2 cho thấy repository `aivn/backend` tại hai thời điểm, cùng với hai máy pull image ở hai ngày khác nhau.

Một đồng đội cần chạy **chính xác** phiên bản image mà máy A đang dùng, kể cả khi nhóm còn push thêm các bản mới về sau. Cách tham chiếu nào bảo đảm được điều đó?

- A. Dùng `aivn/backend:1.0`, vì một tag sau khi đã push thì luôn gắn cố định với nội dung image tại thời điểm đó.
- B. Dùng `aivn/backend:latest`, vì tag này luôn trỏ tới phiên bản ổn định đã được kiểm thử.
- C. Dùng `aivn/backend@sha256:4f2a…c81`, vì digest được tính từ nội dung image nên chỉ trỏ tới đúng một nội dung duy nhất.
- D. Lấy cùng Dockerfile và source code rồi build lại, vì cùng đầu vào thì luôn tạo ra image giống hệt nhau.

**Đáp án: C**

**Giải thích:**

- **C đúng.** Digest được tính từ chính nội dung của image. Chỉ cần nội dung thay đổi dù rất nhỏ thì digest cũng khác. Vì vậy, tham chiếu theo digest luôn trả về đúng image mà máy A đã nhận, miễn là registry vẫn còn lưu image đó.
- **A sai.** Tag chỉ là một cái tên trỏ tới image và có thể được gán lại. Hình 2 cho thấy ngày 08/10 tag 1.0 đã bị push đè sang image mới, nên máy B pull cùng tag nhưng nhận nội dung khác máy A.
- **B sai.** latest chỉ là tag mặc định khi người dùng không ghi tag, bản thân nó không mang ý nghĩa ổn định hay đã kiểm thử. Trong Hình 2, latest đang trỏ tới bản mới nhất chứ không phải bản máy A dùng.
- **D sai.** Base image và các thư viện có thể đã ra phiên bản mới giữa hai lần build. Vì vậy, build lại từ cùng Dockerfile chưa chắc tạo ra image giống hệt bản cũ.

**Câu 4** *(Nhận biết – 0,8 điểm)*

Dockerfile là chuỗi chỉ dẫn mà Docker đọc từ trên xuống để tạo ra image. Mỗi chỉ dẫn có vai trò và thời điểm thực thi riêng, và hiểu đúng thời điểm này giúp tránh nhiều nhầm lẫn khi build và chạy ứng dụng. Hình 3 trình bày hai Dockerfile A và B cho cùng một ứng dụng web viết bằng Python.

Xét Dockerfile B, phát biểu nào mô tả **đúng** về dòng 4 (chỉ dẫn RUN) và dòng 7 (chỉ dẫn CMD)?

- A. Dòng 4 được thực thi khi build image và kết quả cài đặt được lưu vào một layer của image, còn dòng 7 chỉ khai báo lệnh mặc định sẽ chạy khi container khởi động.
- B. Cả dòng 4 và dòng 7 đều được thực thi trong quá trình build, theo đúng thứ tự từ trên xuống.
- C. Dòng 4 được thực thi lại mỗi khi một container mới khởi động, để bảo đảm thư viện luôn ở phiên bản mới nhất.
- D. Nếu Dockerfile có nhiều dòng CMD, Docker sẽ lần lượt chạy tất cả các lệnh đó khi container khởi động.

**Đáp án: A**

**Giải thích:**

- **A đúng.** RUN được thực thi ngay trong lúc build, và những thay đổi nó tạo ra, ở đây là các thư viện vừa cài, được lưu thành một layer của image. CMD không chạy lúc build mà chỉ ghi lại lệnh mặc định để Docker dùng khi khởi chạy container từ image.
- **B sai.** Docker có đọc dòng 7 trong lúc build, nhưng chỉ để ghi nhận cấu hình chứ không thực thi lệnh đó.
- **C sai.** Thư viện đã nằm sẵn trong image sau khi build. Container khởi động chỉ dùng lại kết quả đó chứ không cài đặt lại.
- **D sai.** Khi Dockerfile có nhiều dòng CMD, chỉ dòng cuối cùng có hiệu lực.

---

**Câu 5** *(Nhận biết – 0,8 điểm)*

Ứng dụng web trong Hình 3 đã được cấu hình để lắng nghe request trên port 8000 bên trong container. Tuy vậy, việc ứng dụng lắng nghe trên một port bên trong container chưa có nghĩa là trình duyệt trên máy host có thể truy cập được.

Một học viên build image từ Dockerfile B, rồi khởi chạy container bằng lệnh `docker run` kèm tên image mà không thêm tùy chọn nào khác. Khi mở trình duyệt và truy cập localhost ở port 8000, trang web không phản hồi. Nhận định nào sau đây là **đúng**?

- A. Dòng 6 (chỉ dẫn EXPOSE) đã tự mở port 8000 ra máy host, vì vậy lỗi nằm ở trình duyệt chứ không nằm ở Docker.
- B. Chỉ dẫn EXPOSE chỉ mô tả port mà ứng dụng dự kiến sử dụng, nên cần thêm tùy chọn `p 8000:8000` khi chạy container để publish port ra máy host.
- C. Cần thêm tùy chọn -p, trong đó port bên trong container đứng trước và port trên máy host đứng sau. Ví dụ, muốn truy cập từ host qua port 9000 thì ghi -p 8000:9000.
- D. Cần sửa dòng 6 thành EXPOSE 0.0.0.0:8000 thì container mới nhận được request từ bên ngoài.

**Đáp án: B**

**Giải thích:**

- **B đúng.** EXPOSE giống một dòng ghi chú cho người đọc và công cụ, cho biết ứng dụng dùng port nào. Nó không tự mở port ra ngoài. Muốn truy cập từ máy host, cần publish port bằng tùy chọn -p khi chạy container.
- **A sai.** Đây là nhầm lẫn phổ biến nhất về EXPOSE. Nếu chỉ có EXPOSE, port vẫn chưa được publish ra host.
- **C sai.** Thứ tự đúng là port trên host đứng trước, port trong container đứng sau. Muốn truy cập qua port 9000 trên host thì phải ghi -p 9000:8000.
- **D sai.** EXPOSE không nhận địa chỉ IP, và việc ứng dụng lắng nghe trên địa chỉ nào được quyết định trong cấu hình của chính ứng dụng.

**Câu 6** *(Thông hiểu – 1,0 điểm)*

Khi build lại một image, Docker có thể dùng lại kết quả của những bước đã thực hiện ở lần build trước, thay vì chạy lại mọi thứ từ đầu. Với ứng dụng dùng nhiều thư viện, bước cài đặt thư viện thường tốn thời gian nhất. Vì vậy, bước này có được dùng lại hay không ảnh hưởng rất lớn đến tốc độ build.

Giả sử image từ cả hai Dockerfile A và B trong Hình 3 đều đã được build xong một lần. Sau đó, lập trình viên chỉ sửa một dòng trong file `app.py`, còn file `requirements.txt` giữ nguyên, rồi build lại cả hai image. Nhận định nào **đúng** về bước cài đặt thư viện ở dòng 4 của hai Dockerfile?

- A. Ở cả hai Dockerfile, bước cài đặt thư viện đều được dùng lại từ cache, vì danh sách thư viện trong `requirements.txt` không thay đổi.
- B. Dockerfile A phải cài đặt lại thư viện, còn Dockerfile B dùng lại kết quả cài đặt từ cache và chỉ thực hiện lại từ dòng 5 trở xuống.
- C. Cả hai Dockerfile đều phải cài đặt lại thư viện, vì mỗi khi source code thay đổi thì Docker luôn build lại toàn bộ image.
- D. Dockerfile B phải cài đặt lại thư viện vì có tới hai lệnh COPY, còn Dockerfile A dùng lại được kết quả cài đặt từ cache.

**Đáp án: B**

**Giải thích:**

Docker kiểm tra từng bước theo thứ tự từ trên xuống. Với lệnh COPY, Docker so sánh nội dung các file được copy với lần build trước. Khi một bước không còn khớp với cache, bước đó và **mọi bước phía sau** đều phải thực hiện lại.

- **B đúng.**
    - Ở Dockerfile A, dòng 3 copy toàn bộ project, trong đó có `app.py` vừa bị sửa. Bước này không khớp cache, kéo theo dòng 4 phải cài đặt lại thư viện dù danh sách thư viện không đổi.
    - Ở Dockerfile B, dòng 3 chỉ copy `requirements.txt`, file này không đổi nên bước này khớp cache, và dòng 4 cũng được dùng lại. Thay đổi trong `app.py` chỉ được phát hiện ở dòng 5, nên Docker thực hiện lại từ đó trở xuống.
- **A sai.** Phương án này chỉ nhìn vào nội dung `requirements.txt` mà bỏ qua thứ tự các bước. Ở Dockerfile A, cache đã bị phá từ dòng 3, trước khi tới bước cài đặt.
- **C sai.** Docker không build lại toàn bộ image. Các bước nằm trước điểm thay đổi, như FROM và WORKDIR, vẫn được dùng lại ở cả hai Dockerfile.
- **D sai.** Số lượng lệnh COPY không quyết định việc dùng lại cache. Điều quan trọng là file nào được copy ở bước nào. Dockerfile B tách riêng file ít thay đổi lên trước, nên đây mới là cách sắp xếp giữ được cache cho bước cài đặt.

**Câu 9** *(Thông hiểu – 1,0 điểm)*

Trong quá trình build, nhiều ứng dụng cần dùng thông tin nhạy cảm như token hay mật khẩu, chẳng hạn để tải model từ một kho lưu trữ có yêu cầu xác thực. Cách đưa thông tin này vào quá trình build sẽ quyết định nó có bị lưu lại trong image hay không. Ở Hình 5, dòng 3 của Dockerfile khai báo token bằng chỉ dẫn ENV để script ở dòng 6 dùng khi tải model.

Trước khi chia sẻ image cho đối tác, một thành viên đề xuất thêm dòng `ENV API_TOKEN=` vào cuối Dockerfile để gán giá trị rỗng cho biến này, rồi build lại. Nhận định nào sau đây là **đúng**?

- A. Cách này đủ an toàn, vì giá trị cuối cùng của biến là rỗng nên token không còn nằm trong image.
- B. Cách này chưa an toàn, vì token vẫn được lưu trong lịch sử build của image và có thể xem lại bằng lệnh như `docker history`. Nên đưa token vào qua cơ chế secret của BuildKit chỉ cho bước cần dùng, hoặc truyền token khi chạy container.
- C. Chỉ cần đổi ENV thành ARG là đủ, vì ARG chỉ tồn tại trong lúc build và không để lại dấu vết nào trong image.
- D. Không cần xử lý gì thêm nếu đẩy image lên một repository private, vì token chỉ bị lộ khi image được công khai.

**Đáp án: B**

**Giải thích:**

- **B đúng.** Mỗi chỉ dẫn trong Dockerfile được ghi nhận trong lịch sử build của image. Dòng ENV ở cuối chỉ tạo thêm một thay đổi mới, còn dòng 3 với giá trị token thật vẫn nằm nguyên trong lịch sử. Cơ chế secret của BuildKit chỉ gắn token tạm thời vào đúng bước RUN cần dùng, và token không được ghi vào bất kỳ layer nào. Nếu việc tải model được chuyển sang lúc chạy, token có thể truyền vào container như một biến môi trường khi khởi động.
- **A sai.** Phương án này nhầm giữa giá trị hiện tại của biến và những gì image lưu lại. Gán rỗng ở cuối không xóa được dấu vết ở các bước trước.
- **C sai.** Tài liệu Docker cảnh báo rõ rằng giá trị của ARG vẫn có thể xem lại qua `docker history`, nên ARG không phải nơi để truyền secret.
- **D sai.** Repository private chỉ giới hạn ai được pull image. Bất kỳ ai có quyền pull, kể cả đối tác trong tình huống này, vẫn đọc được token. Ngoài ra, image còn có thể bị chia sẻ tiếp ra ngoài.

---

**Câu 10** *(Vận dụng / Phân tích – 2,0 điểm)*

Dockerfile trong Hình 5 giúp ứng dụng chạy được, nhưng nhóm phát triển đang gặp nhiều vấn đề cùng lúc như bảng tình trạng bên phải cho thấy. Trước khi phát hành, nhóm đặt ra bốn mục tiêu:

1. Giảm đáng kể kích thước image.
2. Rút ngắn thời gian build lại khi chỉ sửa source code.
3. Không để token nằm trong image.
4. Không chạy ứng dụng bằng quyền root.

Phương án nào sau đây đáp ứng được **cả bốn** mục tiêu?

- A. Đổi base image sang python:alpine, đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, dùng bản PyTorch dành cho CPU, và thêm chỉ dẫn USER để chạy bằng user thường.
- B. Đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, dùng bản PyTorch dành cho CPU, chuyển việc tải model sang một service riêng ghi vào volume và truyền token khi chạy service đó, và thêm chỉ dẫn USER để chạy bằng user thường.
- C. Đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, đổi token từ ENV sang ARG, gộp tất cả lệnh RUN thành một lệnh duy nhất, và thêm chỉ dẫn USER để chạy bằng user thường.
- D. Dùng bản PyTorch dành cho CPU, chuyển việc tải model sang một service riêng ghi vào volume và truyền token khi chạy service đó, luôn build với tùy chọn `-no-cache` để bảo đảm image sạch, và giữ base image latest để luôn có bản vá mới nhất.

**Đáp án: B**

**Đối chiếu bốn phương án với bốn mục tiêu:**

| Phương án | (1) Kích thước | (2) Thời gian build | (3) Token | (4) Không root |
| --- | --- | --- | --- | --- |
| A | Chưa chắc | Đạt | **Không đạt** | Đạt |
| **B** | **Đạt** | **Đạt** | **Đạt** | **Đạt** |
| C | **Không đạt** | Đạt | **Không đạt** | Đạt |
| D | Đạt | **Không đạt** | Đạt | **Không đạt** |

**Giải thích:**

- **B đúng.**
    - Image giảm mạnh nhờ hai thay đổi. Bản PyTorch cho CPU nhẹ hơn nhiều so với bản kèm CUDA, và ứng dụng vốn chỉ chạy trên CPU. Model cũng không còn nằm trong image mà được lưu ở volume.
    - Thời gian build giảm vì bước cài thư viện được đặt trước bước copy code, nên giữ được cache khi chỉ sửa code. Đây chính là quy tắc ở câu 6. Bước tải model cũng không còn chạy lại mỗi lần build.
    - Token chỉ được truyền khi chạy service tải model, nên không đi vào image.
    - Chỉ dẫn USER giúp ứng dụng không chạy bằng root.
- **A sai.** Phương án này bỏ sót token: dòng 3 vẫn còn nên token vẫn lộ. Ngoài ra, nhiều thư viện machine learning như PyTorch không có sẵn bản cài đặt dựng sẵn cho alpine. Kết quả là phải tự biên dịch, build lâu hơn, và có thể không cài được. Model vẫn nằm trong image nên kích thước cũng chưa chắc giảm đáng kể.
- **C sai.** ARG vẫn để lại giá trị trong lịch sử build như câu 9 đã phân tích. Gộp các lệnh RUN chỉ giảm số layer chứ không loại bỏ được model hay bản PyTorch kèm CUDA, nên kích thước gần như không đổi.
- **D sai.** Build với `-no-cache` khiến Docker chạy lại mọi bước ở mỗi lần build, đi ngược mục tiêu 2. Phương án này cũng không thêm USER nên vẫn chạy bằng root. Giữ base image latest còn khiến mỗi lần build có thể nhận về môi trường khác nhau, như câu 3 đã chỉ ra.