**Câu 1:** Khi khởi chạy một container, Docker dùng image làm khuôn mẫu. Image được build từ Dockerfile và gồm nhiều layer xếp chồng lên nhau, mỗi layer là kết quả của một bước build. Hình 1 minh họa image `backend:1.0` với bốn layer như vậy, cùng ba container A, B và C được khởi chạy từ chính image này.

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

**Câu 2:** Trong quá trình chạy, ứng dụng có thể ghi dữ liệu vào nhiều thư mục khác nhau, nhưng không phải thư mục nào cũng được lưu ở cùng một nơi. Ở Hình 1, ngoài writable layer riêng, container C còn được mount thêm named volume `model-artifacts` tại thư mục `/models` để lưu các file model.

Giả sử ứng dụng trong container C ghi ra hai file: một file cache trong thư mục tạm `/tmp`, và một file trọng số model trong thư mục `/models`. Sau đó, người dùng xóa container C bằng lệnh `docker rm -f` và không thực hiện thêm thao tác nào khác. Điều gì xảy ra với hai file này?

- A. Cả hai file đều bị xóa, vì chúng cùng nằm bên trong container C.
- B. File cache vẫn còn vì nằm trong writable layer, còn file trọng số model bị xóa vì volume bị xóa theo container.
- C. Cả hai file đều còn, vì Docker tự lưu các thay đổi của container vào image trước khi xóa container.
- D. File cache bị xóa cùng writable layer của container C, còn file trọng số model vẫn được giữ lại trong volume `model-artifacts`.

**Đáp án: D**

**Giải thích:**

- **D đúng.** Writable layer gắn với vòng đời của container nên bị xóa cùng container. Thư mục `/models` là nơi volume được mount vào, và dữ liệu ghi ở đó thực chất nằm trong volume chứ không nằm trong container. Volume chỉ bị xóa khi người dùng chủ động yêu cầu, chẳng hạn bằng lệnh `docker volume rm`.
- **A sai.** Phương án này cho rằng mọi thư mục bên trong container đều thuộc writable layer, trong khi `/models` thực chất trỏ tới volume.
- **B sai.** Phương án này đảo ngược vòng đời của hai nơi lưu trữ.
- **C sai.** Docker không tự ghi thay đổi của container vào image. Muốn tạo image mới từ một container, người dùng phải chủ động chạy `docker commit`, và đây cũng không phải cách làm được khuyến khích.

---

**Câu 3:** Khi đưa image lên registry, nhóm phát triển thường gắn tag như 1.0 hay latest để đánh dấu phiên bản. Bên cạnh tag, mỗi image còn có một digest, là mã định danh mà registry dùng để nhận diện image đó. Hình 2 mô tả một repository trên registry ở hai thời điểm khác nhau, cùng với hai máy pull tag 1.0 vào hai ngày khác nhau.

Một thành viên khác trong nhóm cần chạy **chính xác** phiên bản image mà máy A đang dùng, kể cả khi nhóm tiếp tục push thêm bản mới về sau. Cách tham chiếu nào bảo đảm được điều đó?

- A. Tham chiếu theo tag 1.0, vì một tag sau khi đã push thì luôn gắn cố định với nội dung image tại thời điểm đó.
- B. Tham chiếu theo tag latest, vì tag này luôn trỏ tới phiên bản ổn định đã được kiểm thử.
- C. Tham chiếu theo digest của image mà máy A đã nhận, vì digest được tính từ nội dung image nên chỉ ứng với đúng một nội dung.
- D. Build lại image từ cùng Dockerfile và source code, vì cùng đầu vào thì luôn tạo ra image giống hệt nhau.

**Đáp án: C**

**Giải thích:**

- **C đúng.** Digest được tính từ chính nội dung của image, nên chỉ cần nội dung thay đổi dù rất nhỏ thì digest cũng khác. Khi tham chiếu theo dạng `tên-repository@digest`, người dùng luôn nhận đúng image mà máy A đã dùng, miễn là registry vẫn còn lưu image đó.
- **A sai.** Tag chỉ là một cái tên trỏ tới image và có thể được gán lại. Trong Hình 2, tag 1.0 đã bị push đè sang image mới ở Day 6, nên máy B pull cùng tag vào Day 8 nhưng nhận Digest Y thay vì Digest X như máy A.
- **B sai.** latest chỉ là tag mặc định khi người dùng không ghi tag, bản thân nó không mang ý nghĩa ổn định hay đã kiểm thử. Trong Hình 2, latest đang trỏ tới bản mới nhất chứ không phải bản máy A dùng.
- **D sai.** Base image và các thư viện có thể đã ra phiên bản mới giữa hai lần build. Vì vậy, build lại từ cùng Dockerfile chưa chắc tạo ra image giống hệt bản cũ.

---

**Câu 4:** Dockerfile là chuỗi chỉ dẫn mà Docker đọc từ trên xuống để tạo ra image. Mỗi chỉ dẫn có vai trò và thời điểm thực thi riêng, và hiểu đúng thời điểm này giúp tránh nhiều nhầm lẫn khi build và chạy ứng dụng. Hình 3 trình bày hai Dockerfile A và B cho cùng một ứng dụng web viết bằng Python.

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

**Câu 5:** Ứng dụng web trong Hình 3 đã được cấu hình để lắng nghe request trên port 8000 bên trong container. Tuy vậy, việc ứng dụng lắng nghe trên một port bên trong container chưa có nghĩa là trình duyệt trên máy host có thể truy cập được.

Một học viên build image từ Dockerfile B, rồi khởi chạy container bằng lệnh `docker run` kèm tên image mà không thêm tùy chọn nào khác. Khi mở trình duyệt và truy cập localhost ở port 8000, trang web không phản hồi. Nhận định nào sau đây là **đúng**?

- A. Dòng 6 (chỉ dẫn EXPOSE) đã tự mở port 8000 ra máy host, vì vậy lỗi nằm ở trình duyệt chứ không nằm ở Docker.
- B. Cần thêm tùy chọn `-p` với port trong container đứng trước, port trên host đứng sau, chẳng hạn `-p 8000:9000` để truy cập từ host qua port 9000.
- C. Chỉ dẫn EXPOSE chỉ mô tả port mà ứng dụng sử dụng, nên cần thêm tùy chọn `-p 8000:8000` khi chạy container để publish port ra máy host.
- D. Cần sửa dòng 6 thành EXPOSE 0.0.0.0:8000 thì container mới nhận được request từ bên ngoài.

**Đáp án: C**

**Giải thích:**

- **C đúng.** EXPOSE giống một dòng ghi chú cho người đọc và công cụ, cho biết ứng dụng dùng port nào. Nó không tự mở port ra ngoài. Muốn truy cập từ máy host, cần publish port bằng tùy chọn `-p` khi chạy container.
- **A sai.** Đây là nhầm lẫn phổ biến nhất về EXPOSE. Nếu chỉ có EXPOSE, port vẫn chưa được publish ra host.
- **B sai.** Thứ tự đúng là port trên host đứng trước, port trong container đứng sau. Muốn truy cập qua port 9000 trên host thì phải ghi `-p 9000:8000`.
- **D sai.** EXPOSE không nhận địa chỉ IP, và việc ứng dụng lắng nghe trên địa chỉ nào được quyết định trong cấu hình của chính ứng dụng.

**Câu 6:** Khi build lại một image, Docker có thể dùng lại kết quả của những bước đã thực hiện ở lần build trước, thay vì chạy lại mọi thứ từ đầu. Với ứng dụng dùng nhiều thư viện, bước cài đặt thư viện thường tốn thời gian nhất. Vì vậy, bước này có được dùng lại hay không ảnh hưởng rất lớn đến tốc độ build.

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
  - Ở Dockerfile B, dòng 3 chỉ copy `requirements.txt`. File này không đổi nên bước này khớp cache, và dòng 4 cũng được dùng lại. Thay đổi trong `app.py` chỉ được phát hiện ở dòng 5, nên Docker thực hiện lại từ đó trở xuống.
- **A sai.** Phương án này chỉ nhìn vào nội dung `requirements.txt` mà bỏ qua thứ tự các bước. Ở Dockerfile A, cache đã bị phá từ dòng 3, trước khi tới bước cài đặt.
- **C sai.** Docker không build lại toàn bộ image. Các bước nằm trước điểm thay đổi, như FROM và WORKDIR, vẫn được dùng lại ở cả hai Dockerfile.
- **D sai.** Số lượng lệnh COPY không quyết định việc dùng lại cache. Điều quan trọng là file nào được copy ở bước nào. Dockerfile B tách riêng file ít thay đổi lên trước, nên đây mới là cách sắp xếp giữ được cache cho bước cài đặt.

---

**Câu 7:** Docker Compose cho phép mô tả nhiều service trong cùng một file cấu hình và khởi chạy chúng cùng lúc. Khi không khai báo network riêng, Compose tự tạo một network mặc định và kết nối mọi service vào đó. Hình 4 minh họa một ứng dụng gồm frontend, backend và init chạy theo cách này.

Sau khi khởi động, người dùng mở trình duyệt trên máy host và truy cập backend qua `http://localhost:8000` thì nhận được phản hồi bình thường. Tuy nhiên, frontend được cấu hình gọi backend tại cùng địa chỉ `http://localhost:8000`, và mọi request từ frontend đều báo lỗi không kết nối được. Nguyên nhân và cách khắc phục nào là **đúng**?

- A. Backend chưa publish port ra máy host, nên cần bổ sung port mapping cho service backend.
- B. Frontend phải gọi backend qua port 3000, vì đây là port đã được publish cho frontend.
- C. Cần tra địa chỉ IP hiện tại của container backend rồi ghi cố định địa chỉ đó vào cấu hình của frontend.
- D. Bên trong container frontend, localhost trỏ về chính container frontend, nên cần đổi địa chỉ thành `http://backend:8000` để gọi backend qua tên service.

**Đáp án: D**

**Giải thích:**

- **D đúng.** Mỗi container có không gian mạng riêng, nên localhost bên trong container frontend chỉ trỏ về chính nó. Trong network mặc định, Compose cho phép các service tìm thấy nhau bằng tên service, nên frontend gọi backend qua địa chỉ có hostname là backend.
- **A sai.** Backend đã publish port 8000, bằng chứng là trình duyệt trên máy host vẫn truy cập được. Hơn nữa, hai container trong cùng network gọi nhau trực tiếp mà không cần đi qua port publish ra host.
- **B sai.** Port 3000 là port mà frontend lắng nghe để phục vụ trình duyệt, không liên quan tới việc frontend gửi request tới backend.
- **C sai.** Địa chỉ IP của container có thể thay đổi mỗi khi container được tạo lại. Ghi cố định IP sẽ khiến cấu hình dễ hỏng, trong khi tên service luôn ổn định.

**Câu 8:** Ngoài kết nối mạng, các service trong Compose còn có quan hệ về thứ tự khởi động. Thứ tự này được mô tả bằng depends_on, kèm theo một trong ba điều kiện: service_started, service_healthy và service_completed_successfully. Trong Hình 4, hai mũi tên nét đứt (1) và (2) biểu diễn hai quan hệ depends_on nhưng chưa ghi điều kiện.

Nhóm phát triển muốn backend chỉ khởi động sau khi init đã tải xong model và kết thúc thành công. Đồng thời, frontend chỉ được khởi động khi backend đã thực sự phản hồi được request, và backend đã khai báo sẵn một healthcheck cho mục đích này. Cặp điều kiện nào phù hợp cho (1) và (2)?

- A. (1) service_completed_successfully và (2) service_healthy
- B. (1) service_started và (2) service_started
- C. (1) service_healthy và (2) service_completed_successfully
- D. (1) service_healthy và (2) service_healthy

**Đáp án: A**

**Giải thích:**

- **A đúng.**
  - init là service chạy một lần rồi kết thúc, nên điều kiện phù hợp là chờ nó kết thúc với trạng thái thành công.
  - backend là service chạy lâu dài và có healthcheck, nên frontend chờ backend chuyển sang trạng thái healthy.
- **B sai.** service_started chỉ chờ container được khởi chạy. Backend có thể khởi động khi init vẫn đang tải model, và frontend có thể khởi động khi backend chưa sẵn sàng nhận request.
- **C sai.** Backend là service chạy liên tục và không bao giờ tự kết thúc, nên frontend sẽ chờ mãi một điều kiện không xảy ra. init thì không có healthcheck, nên không thể dùng service_healthy cho nó.
- **D sai.** Phần (2) đúng, nhưng phần (1) không phù hợp vì init không khai báo healthcheck và kết thúc ngay sau khi tải xong model, nên không bao giờ đạt trạng thái healthy.

---

**Câu 9:** Trong quá trình build, nhiều ứng dụng cần dùng thông tin nhạy cảm như token hay mật khẩu, chẳng hạn để tải model từ một kho lưu trữ có yêu cầu xác thực. Cách đưa thông tin này vào quá trình build sẽ quyết định nó có bị lưu lại trong image hay không. Ở Hình 5, dòng 3 của Dockerfile khai báo token bằng chỉ dẫn ENV để script ở dòng 6 dùng khi tải model.

Trước khi chia sẻ image cho đối tác, một thành viên đề xuất thêm dòng `ENV API_TOKEN=` vào cuối Dockerfile để gán giá trị rỗng cho biến này, rồi build lại. Nhận định nào sau đây là **đúng**?

- A. Cách này đủ an toàn, vì giá trị cuối cùng của biến là rỗng nên token không còn nằm trong image.
- B. Chỉ cần đổi ENV thành ARG là đủ, vì ARG chỉ tồn tại trong lúc build và không để lại dấu vết nào trong image.
- C. Cách này chưa an toàn, vì dòng 3 vẫn được ghi lại trong lịch sử build và token có thể xem lại bằng lệnh như `docker history`.
- D. Không cần xử lý gì thêm nếu đẩy image lên một repository private, vì token chỉ bị lộ khi image được công khai.

**Đáp án: C**

**Giải thích:**

- **C đúng.** Mỗi chỉ dẫn trong Dockerfile được ghi nhận trong lịch sử build của image. Dòng ENV ở cuối chỉ tạo thêm một thay đổi mới, còn dòng 3 với giá trị token thật vẫn nằm nguyên trong lịch sử. Cách xử lý đúng là đưa token vào qua cơ chế secret của BuildKit, vốn chỉ gắn token tạm thời vào đúng bước RUN cần dùng và không ghi vào layer nào. Một cách khác là chuyển việc tải model sang lúc chạy và truyền token vào container như một biến môi trường khi khởi động.
- **A sai.** Phương án này nhầm giữa giá trị hiện tại của biến và những gì image lưu lại. Gán rỗng ở cuối không xóa được dấu vết ở các bước trước.
- **B sai.** Tài liệu Docker cảnh báo rõ rằng giá trị của ARG vẫn có thể xem lại qua `docker history`, nên ARG không phải nơi để truyền secret.
- **D sai.** Repository private chỉ giới hạn ai được pull image. Bất kỳ ai có quyền pull, kể cả đối tác trong tình huống này, vẫn đọc được token. Ngoài ra, image còn có thể bị chia sẻ tiếp ra ngoài.

**Câu 10:** Dockerfile trong Hình 5 giúp ứng dụng chạy được, nhưng nhóm phát triển đang gặp nhiều vấn đề cùng lúc như bảng tình trạng bên phải cho thấy. Trước khi phát hành, nhóm đặt ra bốn mục tiêu:

1. Giảm đáng kể kích thước image.
2. Rút ngắn thời gian build lại khi chỉ sửa source code.
3. Không để token nằm trong image.
4. Không chạy ứng dụng bằng quyền root.

Phương án nào sau đây đáp ứng được **cả bốn** mục tiêu?

- A. Đổi base image sang `python:alpine`, đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, dùng bản PyTorch dành cho CPU, và thêm chỉ dẫn USER để chạy bằng user thường.
- B. Dùng bản PyTorch dành cho CPU, chuyển việc tải model sang một service riêng ghi vào volume và truyền token khi chạy service đó, luôn build với tùy chọn `--no-cache` để bảo đảm image sạch, và giữ base image latest để luôn có bản vá mới nhất.
- C. Đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, đổi token từ ENV sang ARG, gộp tất cả lệnh RUN thành một lệnh duy nhất, và thêm chỉ dẫn USER để chạy bằng user thường.
- D. Đưa bước copy `requirements.txt` và cài thư viện lên trước bước copy toàn bộ project, dùng bản PyTorch dành cho CPU, chuyển việc tải model sang một service riêng ghi vào volume và truyền token khi chạy service đó, và thêm chỉ dẫn USER để chạy bằng user thường.

**Đáp án: D**

**Đối chiếu bốn phương án với bốn mục tiêu:**

| Phương án | (1) Kích thước | (2) Thời gian build | (3) Token | (4) Không root |
|-----------|----------------|---------------------|-----------|----------------|
| A         | Chưa chắc      | Đạt                 | Không đạt | Đạt            |
| B         | Đạt            | Không đạt           | Đạt       | Không đạt      |
| C         | Không đạt      | Đạt                 | Không đạt | Đạt            |
| **D**     | **Đạt**        | **Đạt**             | **Đạt**   | **Đạt**        |

**Giải thích:**

- **D đúng.**
  - Image giảm mạnh nhờ hai thay đổi. Thứ nhất, khi cài torch theo mặc định trên Linux, pip tải về bản kèm các thư viện CUDA rất nặng, trong khi ứng dụng chỉ chạy trên CPU nên bản dành cho CPU là đủ và nhẹ hơn nhiều. Thứ hai, model không còn nằm trong image mà được lưu ở volume.
  - Thời gian build giảm vì bước cài thư viện được đặt trước bước copy code, nên giữ được cache khi chỉ sửa code. Đây chính là quy tắc ở câu 6. Bước tải model cũng không còn chạy lại mỗi lần build.
  - Token chỉ được truyền khi chạy service tải model, nên không đi vào image.
  - Chỉ dẫn USER giúp ứng dụng không chạy bằng root.
- **A sai.** Phương án này bỏ sót token. Dòng 3 vẫn còn nên token vẫn lộ. Ngoài ra, nhiều thư viện machine learning như PyTorch không có sẵn bản cài đặt dựng sẵn cho alpine, nên phải tự biên dịch, build lâu hơn và có thể không cài được. Model vẫn nằm trong image nên kích thước cũng chưa chắc giảm đáng kể.
- **B sai.** Build với `--no-cache` khiến Docker chạy lại mọi bước ở mỗi lần build, đi ngược mục tiêu 2. Phương án này cũng không thêm USER nên vẫn chạy bằng root. Giữ base image latest còn khiến mỗi lần build có thể nhận về môi trường khác nhau, như câu 3 đã chỉ ra.
- **C sai.** ARG vẫn để lại giá trị trong lịch sử build như câu 9 đã phân tích. Gộp các lệnh RUN chỉ giảm số layer chứ không loại bỏ được model hay bản PyTorch kèm CUDA, nên kích thước gần như không đổi.

*Ghi chú cho người chấm:* Phương án D chưa bao gồm việc pin base image về một phiên bản cụ thể như `python:3.11-slim`. Đây là cải tiến nên làm thêm, nhưng không nằm trong bốn mục tiêu của đề.

---

## Bảng đáp án

| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Đáp án | B | D | C | A | C | B | D | A | C | D |
