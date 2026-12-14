# Bài làm Ngày 27 · FinOps

Họ tên: Phan Trung Hieu
Mã sinh viên: 2A202603763

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call, B (Haiku, $0.0005) rẻ hơn A (Sonnet, $0.0100) **20 lần**. Per resolved ticket, B ($0.6486) lại đắt hơn A ($0.1652) khoảng **3.9 lần**. Term chiếm phần lớn cost của B là escalation sang người: 30 ticket × $1.50 = $45 trên tổng $45.4 (khoảng 99%).
2. Gọi H là cost mỗi lần escalate. A: (3.2 + 8H) / 92; B: (0.4 + 30H) / 70. Cho hai vế bằng nhau được **H ≈ $0.085**. Chỉ khi một lần escalate rẻ hơn khoảng 8.5 cent thì B mới có lợi.
3. "Requests served" và "per token" tính cả request không giải quyết được việc gì, và không thấy số call mỗi ticket (B gọi 4 lần, A gọi 3 lần) hay chi phí người xử lý phần thất bại. Đội vận hành sẽ thấy B rẻ đi trong khi tổng tiền cho mỗi việc hoàn thành tăng.

## Bài 2 · Visibility & attribution

1. Theo report (chỉ prod), **acme** tốn nhất: $0.1320 (40.8%), tiếp theo là lawfirm $0.1160 (35.8%). Câu trả lời này chưa chắc chắn: khoảng cách chỉ $0.016, trong khi nhóm `(untagged)` theo tenant là $0.0270 (8.3%). Nếu phần lớn số đó thuộc lawfirm thì lawfirm mới đứng đầu. (Tỉ lệ spend thiếu tag bắt buộc `user_id`/`feature`/`model` là một chỉ số khác: 5.8%.)
2. Mỗi virtual key ở gateway gắn sẵn `tenant`, `env` và giá trị mặc định cho `feature`; client phải gửi `user` (job nền dùng một service user). Request prod vẫn thiếu tag sau bước tự điền thì bị từ chối kèm thông báo tên tag thiếu. Để không chặn nhầm: chạy chế độ chỉ cảnh báo vài tuần, sửa hết client còn thiếu rồi mới bật chặn.
3. Bắt đầu bằng **showback**, vì dữ liệu còn phần `(untagged)` và tenant chưa có cơ hội kiểm tra số. Rủi ro: không ai thực sự trả tiền nên ít động lực giảm cost, report dễ bị bỏ qua.

## Bài 3 · Routing & cascade theo Pareto

1. Ngưỡng **0.6** được chọn: resolution 90.5%, escalate 17.4%, $0.00199/resolved. So với gọi thẳng Sonnet ($0.00819, resolution 98.3%) tiết kiệm khoảng **76%**, đổi lại resolution thấp hơn 7.8 điểm.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu tăng từ 0.6 lên **1.0** ($0.03454/resolved). Gọi thẳng Sonnet còn rẻ hơn chút ($0.03413). Lý do: một ticket không giải quyết được tốn $1.50, lớn hơn rất nhiều tiền model (dưới 1 cent), nên mọi điểm resolution mất đi đều đắt hơn phần tiết kiệm được.
3. Ở ngưỡng **1.0**: $0.00860 so với $0.00819 của Sonnet. Mọi ticket đều escalate nên trả cả call Haiku lẫn call Sonnet, trong khi câu trả lời dùng vẫn là của Sonnet. Tiền Haiku là phần trả thêm vô ích.
4. Cần kiểm trên ticket thật đã gắn nhãn (tỉ lệ dễ/khó có thể khác 70/30); độ calibrate của confidence (confidence cao có đúng là trả lời đúng không); resolution theo từng nhóm intent và tenant, không chỉ trung bình; p95 latency của các ticket phải gọi hai lần; chạy shadow/canary và theo dõi drift.

## Bài 4 · Prompt caching

1. Hoà vốn: **20.8%** với TTL 5 phút và **51.3%** với TTL 1 giờ (Sonnet 5.5). TTL 1 giờ chỉ đáng khi nó tăng hit rate đủ nhiều: cần h(1h) > (0.75 + 1.2 × h(5m)) / 1.95. Ví dụ h(5m) = 50% thì h(1h) phải trên khoảng 69%. Trường hợp điển hình là request thưa, thường cách nhau hơn 5 phút nhưng dưới 1 giờ.
2. Cache khớp theo prefix từ đầu prompt. Order ID đổi theo đơn mà đứng đầu thì prefix khác ngay từ token đầu, 8,000 token system/policy/tools phía sau không tái sử dụng được. Mỗi miss vẫn ghi cache với giá 1.25×. Trong mô phỏng, layout này chỉ được 2 hit / 8 miss (2 hit là do order ID lặp lại), so với 9 hit / 1 miss khi prefix ổn định đứng trước. Traffic thật ít lặp mã đơn hơn nên hit rate gần 0.
3. Ở hit rate 80%, output là $0.005 trên $0.01004, khoảng **50%**. Đòn bẩy tiếp theo là giảm output (câu trả lời ngắn hơn, `max_tokens`, output có cấu trúc), rồi đến route phần dễ sang model rẻ và dùng Batch cho việc không cần trả lời ngay.
4. (tuỳ chọn) Chưa làm thí nghiệm llama.cpp.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85: 8 hit thì 7 là false hit, false-hit rate **88%**. Khách nhận câu trả lời của đơn hàng, số điện thoại hoặc mã giảm giá khác: thông tin sai, có thể lộ dữ liệu của người khác, hoặc khiến khách hành động sai (tưởng đã hoàn tiền).
2. Ở 0.95 không còn hit nào (0 hit, 0 false hit), cache thành vô dụng. Cặp near-miss cao nhất (0.930, SALE50/SALE20) còn giống hơn cặp paraphrase cao nhất (0.924), nên không ngưỡng nào tách được hai loại.
3. Guard chỉ so các từ có chữ số nên bỏ sót: phủ định ("có" và "không"), ngày tháng hay số lượng viết bằng chữ ("thứ hai", "hai món"), tên sản phẩm, địa danh, size/màu, và thao tác ngược nhau ("hủy đơn" và "đặt lại đơn"). Guard cũng không kiểm ngữ cảnh người hỏi: hai khách hỏi cùng câu không có mã vẫn có thể cần đáp án khác.
4. (tuỳ chọn, **suy luận, chưa đo** vì không dùng API key) Embedding thật cho paraphrase điểm cao hơn, nhưng các câu chỉ khác mã số gần như cùng nghĩa nên cũng rất có thể được điểm rất cao. Mình dự đoán bẫy near-miss không nhẹ đi, nên vẫn cần entity guard.

## Bài 6 · Log sampling

1. Đo được giảm **5.9 lần** (50,000 xuống 8,538 log); giữ đủ 98/98 ERROR. Thấp hơn 10–100× vì 567 trace thuộc diện phải giữ (11.3%) giữ toàn bộ 10 log, tức 5,670 log, chiếm 66% số log được giữ. Chỉ phần này đã chặn mức giảm tối đa ở khoảng 8.8 lần.
2. Một `bucket(trace_id)` chung làm cho trace được giữ hay bỏ có hệ thống: trace nằm trong mẫu có đủ các bước INFO để dựng lại luồng agent. Tung đồng xu riêng từng log sẽ cho các mảnh rời rạc, không debug được.
3. Head sampling quyết định khi trace mới bắt đầu, lúc chưa biết latency, cost hay có lỗi. Với tỉ lệ 10%, nó bỏ mất khoảng 90% trace chậm, trace đắt (ví dụ agent loop) và trace lỗi.
4. Giữ thêm một mẫu nhỏ trọn trace bình thường (gồm cả DEBUG), có thể theo từng feature/tenant; tăng tỉ lệ tạm thời khi đang debug và có hạn tự tắt; đẩy log ít dùng vào object storage thay vì index. Đặt trần số event mỗi ngày để không vượt ngân sách.

## Bài 7 · Cut-validation gate

1. Rẻ nhất là **100% Haiku 5.5** (cost giảm 94%). Bị loại vì eval 0.818 thấp hơn mức tối thiểu 0.90 và giảm 0.102 so với baseline 0.920 (cho phép 0.02).
2. Giữ **một replica nhỏ luôn ấm** vào ban đêm và chỉ scale phần còn lại về 0, hoặc bật trước giờ cao điểm theo lịch. Cold start làm p95 TTFT lên 8,900 ms (SLO 800 ms). Phương án này giữ được phần lớn tiền tiết kiệm (hiện là 17%) nhưng phải chạy lại gate để xác nhận.
3. Thay đổi này làm cost per resolved ticket tăng 11% (trả write premium mà gần như không có hit). Mục đích của lần cắt là tiết kiệm; không tiết kiệm thì chỉ còn rủi ro khi ship.
4. Gắn vào CI, chạy bắt buộc cho mọi PR đổi cấu hình router, model, prompt hoặc hạ tầng serving, trước khi rollout canary. Override chỉ dành cho owner của sản phẩm cùng người chịu trách nhiệm SLO (on-call/SRE), phải ghi lý do, có thời hạn và kế hoạch rollback. Người đề xuất cắt cost không được tự duyệt override.
