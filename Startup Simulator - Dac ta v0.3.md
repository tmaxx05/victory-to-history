# Startup Simulator – Đặc tả sản phẩm và kỹ thuật (v0.3)

Nhóm 4 · Bản v0.3 ngày 01/12/2026 · Tài liệu chuẩn để build.
Thay thế v0.2 ngày 28/11/2026.

## 0. Thay đổi của v0.3

### 0.1 Quy ước “Must + Cổng”

- **Must**: bắt buộc cho v1.0. Không cắt khỏi sản phẩm.
- Không dùng mức ưu tiên nào khác ngoài Must. Nếu một việc chưa làm ở M1, nó vẫn là Must và có cổng M2/M3.

## 1. Mục tiêu và phạm vi

### 1.1 Mục tiêu

Web app cho sinh viên và người mới khởi nghiệp điều hành startup ảo theo kỳ (1 kỳ = 1 tháng), thấy hệ quả quyết định, hiểu vì sao, và chơi lại với chiến lược khác.

Vòng lặp lõi: **Chọn chiến lược → Chạy mô phỏng → Xem kết quả → Nhận giải thích → Điều chỉnh → Thử lại.**

### 1.2 Nền tảng

- Song ngữ Việt/Anh, giao diện Sáng/Tối/Theo hệ thống.
- Web-app first
- Mobile.
- Kết quả là mô phỏng học tập, không phải dự báo kinh doanh.

### 1.3 Năm nguyên tắc thiết kế

1. **Engine tách khỏi giao diện.** Công thức nằm trong module JS thuần; không DB, không HTTP, không `Date.now`, không `Math.random`.
2. **Tất định theo seed.** Cùng state + decisions + config + seed → cùng kết quả.
3. **Giải thích được.** Mỗi kết quả truy ngược được về hệ số.
4. **Một nguồn sự thật.** Config đã publish nằm trong DB; trang Giả định sinh từ chính config đó.
5. **Trung thực.** Luôn cho xem giả định; không giấu rằng đây là mô phỏng.


> **Must nghĩa là gì?** Mọi dòng trong M1/M2/M3 đều là Must cho v1.0. Không có mục nào được phép bỏ. Cột cổng chỉ nói thứ tự làm.

---

## 2. Người dùng và user story

### 2.1 Vai trò

| Vai trò | Mục tiêu | Quyền chính | Cổng |
|---------|----------|-------------|------|
| Người chơi (student) | Học bằng cách làm | Tạo run, chơi, xem báo cáo của mình 
| Giảng viên (instructor) | Dùng trong lớp | Tạo lớp, phát mã, xem tiến độ/điểm học viên trong lớp 
| Quản trị nội dung (admin) | Duy trì kịch bản, gói, người dùng | Quản lý kịch bản/bản dịch, duyệt giảng viên, xem số liệu ẩn danh; **không đọc run cá nhân** 

### 2.2 User story (tất cả là Must)

| ID | Là một… tôi muốn… | Cổng |
|----|-------------------|------|
| US-01 | Người chơi: đăng ký, đăng nhập bằng email or google or số điện thoại
| US-02 | Người chơi: chọn kịch bản và dựng startup (sản phẩm, khách hàng, mô hình B2C; B2B, đội ngũ, chi phí khởi động)
| US-03 | Người chơi: mỗi kỳ đặt giá, marketing, nhân sự, vận hành rồi chạy mô phỏng 
| US-04 | Người chơi: thấy KPI và cảnh báo trước khi quyết định 
| US-05 | Người chơi: đọc lời giải thích vì sao có kết quả đó 
| US-06 | Người chơi: xử lý biến cố bằng lựa chọn có đánh đổi 
| US-07 | Người chơi: gọi vốn hoặc từ chối và thấy hệ quả (tiền mặt, sở hữu) 
| US-08 | Người chơi: xem báo cáo cuối với điểm bền vững, mục tiêu, chất lượng quyết định
| US-09 | Người chơi: quay lại kỳ k, đổi quyết định và so sánh hai nhánh 
| US-10 | Người chơi: làm quiz ngắn để kiểm tra mức hiểu 
| US-11 | Giảng viên: tạo lớp, xem tiến độ và điểm học viên 
| US-12 | Admin: chỉnh tham số kịch bản và xuất bản phiên bản mới 
| US-13 | Người chơi hoặc Giảng viên: trả tiền cho các gói phù hợp
| US-14 | Người chơi: dùng thử Pro, xem hạn mức, nâng cấp và thanh toán sandbox
| US-15 | Giảng viên: xuất bảng điểm CSV của lớp 
| US-16 | Admin: duyệt yêu cầu làm giảng viên và quản lý gói/mã/đơn 

---

## 3. Luồng game và state machine

### 3.1 Vòng đời run

```
setup → active → completed
                 ↘ bankrupt
```

- `setup`: đã tạo run, chưa xác nhận wizard xong.
- `active`: đang chơi, `current_turn` 0..11 (số kỳ đã resolve); kỳ đang chơi = `current_turn + 1`.
- `completed`: đã resolve kỳ 12 và không thỏa luật phá sản.
- `bankrupt`: thỏa luật phá sản (mục 4.10).

### 3.2 Vòng đời kỳ

Mỗi kỳ có trạng thái `draft → resolved`.

1. **Bắt đầu kỳ (`startTurn`)**
   - Xác định biến cố lịch của kỳ.
   - Đánh giá điều kiện biến cố ngẫu nhiên trên **state đầu kỳ**.
   - Rút tối đa 1 biến cố ngẫu nhiên (thứ tự ID, dừng ở lần thành công đầu).
   - Mở cửa sổ gọi vốn của kỳ (nếu đủ điều kiện theo 4.7); người chơi có thể gọi vốn **trước khi** chốt quyết định.
   - Trả dashboard + biến cố báo trước + biến cố bất ngờ (chỉ lưu, chưa hiện).
2. **Quyết định**
   - 4 tab: Giá & sản phẩm; Marketing; Nhân sự & vận hành; Tài chính.
   - Chọn phương án cho biến cố báo trước.
   - Autosave draft sau mỗi thay đổi (debounce 500ms).
3. **Preview**
   - Server tính chi phí cam kết + khoảng tiền mặt; không chạy RNG, không ghi turn.
4. **Xác nhận**
   - Hộp thoại tóm tắt; cảnh báo; nút “Chạy kỳ này”.
5. **Tính kết quả**
   - Khóa run (`SELECT ... FOR UPDATE`), kiểm tra `turn_no`, validate, chạy engine, ghi `turns`, cập nhật `runs` trong cùng transaction.
6. **Kết quả + giải thích**
   - Lãi lỗ, dòng tiền, KPI, factors, tối đa 4 giải thích.
7. **Cuối kỳ**
   - Áp dụng luật phá sản (mục 4.10).
   - Nếu chưa kết thúc, sang kỳ kế tiếp và mở cửa sổ gọi vốn cho kỳ đó (nếu đủ điều kiện).

### 3.3 Thứ tự áp dụng trong một kỳ (chuẩn để test)

1. Lấy state đầu kỳ, decisions, event đã rút. Nếu `staff_pending > 0`: `staff += staff_pending`, reset `staff_pending = 0`.
2. Áp dụng hiệu ứng biến cố lên **hệ số**: `f_event`, `cogs_mult`, `q_delta`, `staff_delta`, `staff_pending_delta`, `capacity_flat`, `capacity_pct`, `a_mult`, `a_delta`, `salary_mult`, `rent_mult`.
3. Tính `q = clamp(...)`, `Cap = ...`; clamp `q ∈ [0,1]`, `Cap ≥ 0`.
4. Áp dụng `price_delta`/`price_override` (clamp 15.000–80.000), rồi tính `gain` từ marketing, `A_base`, `A_eff = clamp(A_base × a_mult + a_delta, 0, 1)`, `D_raw`, `D = min(D_raw, M_cap)`, `Sales = floor(min(D, Cap))`, `Unmet`.
5. Áp dụng `sales_override` (EV-02 nghỉ Tết) sau khi có Sales; khi đó `Unmet = 0` và không phạt awareness vì thiếu công suất.
6. Cộng vốn đã gọi ở đầu kỳ: `cash_start = cash_start_pre + funding`; cập nhật `loan_schedule`/equity trước khi tính lãi.
7. Tính doanh thu, COGS, opex, lãi vay (trên dư nợ mới), lãi ròng.
8. Tính tiền thu/chi và `cash_end`; xét phá sản theo 4.10.
9. Tính KPI, factors, giải thích.
10. Trả `TurnResult`; không mutate state đầu vào.

### 3.4 Bất biến

- `Sales ≤ D` và `Sales ≤ Cap`.
- `cash_start = cash_start_pre + funding`.
- `cash_end = cash_start + receipts − payments`.
- `A ∈ [0,1]`; `equity_player + Σ equity_investor = 1`.
- Kỳ `resolved` không sửa được; gửi lại trả 409.
- Không có `Math.random`, `Date.now`, DB, HTTP trong `lib/engine`.

---

## 4. Mô hình mô phỏng (engine)

### 4.1 Quy ước tính toán

- Tiền lưu bằng số nguyên VNĐ (`BIGINT`); trong JS dùng `Number` (an toàn tới 2^53).
- Số lượng bán: `Math.floor`. Tiền: `Math.round` tại **từng dòng** (doanh thu, COGS, từng khoản opex, lãi vay), không làm tròn ở tổng.
- Hệ số trung gian: giữ đủ double; **lưu** 6 chữ số thập phân trong `factors`, không làm tròn trước khi tính.
- `NUMERIC` (equity, tỉ lệ) do `pg` trả dạng chuỗi; lớp Repo phải chuyển sang `Number`.
- Mỗi kỳ là hàm thuần: `resolveTurn(state, decisions, config, rng) → TurnResult`.
- Mọi hệ số trung gian trả trong `result.factors`.
- Không dùng `Math.random`; RNG là mulberry32 seeded bằng FNV-1a của `run_seed:turn_no:purpose[:sub]`.
- Chỉ chạy engine ở server; client chỉ hiển thị kết quả.

- Mặc định `stack_rule = 'refresh'`: gặp lại thì làm mới thời hạn, không nhân dồn.
- `stack`: với hệ số nhân (`cogs_mult`, `a_mult`, `salary_mult`, `rent_mult`) thì nhân dồn; với đại lượng cộng (`q_delta`, `a_delta`, `capacity_flat`, `capacity_pct`, `staff_delta`, `price_delta`) thì cộng dồn. `max`/`min`: giữ giá trị lớn nhất/nhỏ nhất và làm mới thời hạn.
- `remaining_turns` giảm 1 sau khi resolve kỳ; effect hết hiệu lực khi về 0.
- `applies_from = 'start'` (mặc định): áp trước khi tính. `after_decisions` dành cho hiệu ứng phát sinh sau khi chốt quyết định (8 biến cố M1 không dùng). Biến cố bất ngờ vẫn áp ở `start`; khác biệt chỉ là UI không báo trước.
- `f_event` và `cogs_mult` được phép `stack` nếu config khai báo; mặc định vẫn `refresh`.
- `capacity_flat` dùng giá trị tuyệt đối (ví dụ +1.800 ly); `capacity_pct` dùng tỉ lệ (ví dụ −0,30).
- `price_delta` cộng vào giá người chơi đã chọn; `price_override` thay bằng giá tuyệt đối. Cả hai clamp về  **trước khi** tính `D`.
- `sales_override` đặt thẳng `Sales` sau khi có `D`/`Cap`; không dùng để đổi giá.
- `staff_delta` đổi `staff` ngay trong kỳ; `staff_pending_delta` cộng vào `staff_pending` cho kỳ sau. `staff` luôn clamp ≥ 0.
- Thứ tự áp dụng: `f_event` → `cogs_mult` → `q_delta` → `staff_delta` → `staff_pending_delta` → `capacity_flat` → `capacity_pct` → `a_mult` → `a_delta` → `salary_mult` → `rent_mult` → `price_delta` → `price_override` → `sales_override`.
- Clamp sau mỗi bước: `A∈[0,1]`, `q∈[0,1]`, `Cap≥0`, `price∈[15000,80000]`.
  
- Tuyển: `staff_pending += hires`; đầu kỳ sau `staff += staff_pending` rồi reset `staff_pending = 0`.
- Cho nghỉ: `staff -= fires` ngay trong kỳ; trả trợ cấp 1 tháng lương/người; lương kỳ này chỉ tính trên `staff` còn lại. Không cho `fires > staff`.
- `staff` không âm; nếu `staff = 0`, công suất = 0 và không bán được hàng.
- Gọi vốn được ghi thành `funding_rounds` cho **kỳ đang chơi**; tiền vào trước khi tính, nên preview phải cộng khoản vốn đã chọn.

### 4.4 Công thức

**Nhu cầu và bán hàng**

```
F_price   = (p_ref / p) ^ ε
F_quality = 0,7 + 0,6 × q
D_raw     = M × A_eff × F_price × F_quality × F_season × F_event
D         = min(D_raw, M_cap)          // M_cap = M (trần nhu cầu nền)
Cap       = max(0, staff × cap_per_staff + Σ capacity_flat) × Π(1 + capacity_pct)
Sales     = floor(min(D, Cap))
Unmet     = max(0, D − Cap)
```

- `M`, `p_ref`, `cogs` lấy từ `config.products[state.product_key]` (sản phẩm đã chọn ở wizard); 
- `M` là **nhu cầu nền tối đa**, không phải “quy mô thị trường” theo nghĩa mọi người đều mua. `A` là mức thâm nhập được nhận biết. Cặp `M`/`A` được ghi rõ ở trang Giả định.
- `D` bị chặn trên bởi `M`; nhờ vậy giá thấp không tạo ra nhu cầu vượt quy mô nền. Nếu config đặt `cap_demand_at_M: false`, `M_cap = ∞` và bỏ chặn này.
- Nếu `sales_override` được áp dụng: `Sales = override`, `Unmet = 0`.

**Nhận biết thương hiệu**

```
gain_c = 1 − exp(−k × (spend_c / 1.000.000) × eff_c × fit_c)
gain   = 1 − Π(1 − gain_c)
A_base = A × (1 − d) + (1 − A) × gain
A_eff  = clamp(A_base × a_mult + a_delta, 0, 1)
A_next = clamp(A_eff × (1 − 0,10 × min(1, Unmet / D)), 0, 1)
```

- `a_mult` mặc định 1, `a_delta` mặc định 0; chỉ khác khi có biến cố.
- `fit_c = channel_fit(customer, channel) × message_fit(customer, message)`.
- Nếu `D = 0` thì `Unmet/D = 0`.
- `eff_c` của KOL có variance ±40%, rút bằng RNG purpose `kol`; giá trị sau variance được ghi vào `factors` để giải thích.

**Chất lượng**

```
q = clamp(q_tier + min(R&D / 1.000.000 × 0,01; 0,10) + Σ q_delta, 0, 1)
```

**Tài chính**

```
Cash_start_pre = state.cash
Funding        = vốn nhận ở đầu kỳ (0 nếu không gọi)
Cash_start     = Cash_start_pre + Funding
Revenue      = Sales × p
COGS         = Sales × cogs_unit(tier) × cogs_mult
Gross        = Revenue − COGS
Opex         = staff × salary_per_staff × salary_mult + rent × rent_mult + other
               + marketing + R&D + event_cost + severance
Interest     = debt × r_loan + overdraft_interest
Net          = Gross − Opex − Interest
Receipts     = Revenue × (1 − share_AR) + receivable_prev
Payments     = COGS + Opex + Interest + principal_due
Cash_end     = Cash_start + Receipts − Payments
```

- `overdraft_interest = max(0, −cash_start) × overdraft_rate` (mặc định 2%/kỳ).
- `event_cost` và `severance` là chi phí một lần trong kỳ (không nhân với số kỳ).
- `receivable_next = Revenue × share_AR`; B2C có `share_AR = 0`. `receivable_prev = state.receivable`.
- Khi `cash_start < 0`, không được tăng marketing/R&D/tuyển mới; chỉ được giảm chi, đổi giá; vẫn có thể gọi vốn ở đầu kỳ.
- `Funding` đã nằm trong `Cash_start`; không cộng lại vào `Cash_end`.

**KPI**

```
Gross margin = Gross / Revenue                 (Revenue = 0 → null)
Burn         = max(0, −(Cash_end − Cash_start))
Runway       = max(0, Cash_end / avg_burn(last min(3, n) turns))
               (burn = 0 → ∞)
Break-even   = fixed_cost / (p − cogs_unit × cogs_mult)    (p ≤ cogs hiệu dụng → null)
CAC          = Marketing / max(1, M × max(0, A_eff − A × (1−d)))
MoM          = Revenue_t / Revenue_{t−1} − 1   (Revenue_{t−1}=0 → null)
```

- `fixed_cost = staff × salary_per_staff + rent + other` (không gồm marketing/R&D/event).
- `avg_burn` lấy trung bình các kỳ đã có, tối đa 3; kỳ 1 dùng burn kỳ 1.
- `Runway = max(0, Cash_end / avg_burn)`; hiển thị `∞` khi burn = 0; tooltip giải thích.
- CAC = 0 khi marketing = 0; nếu không có nhận biết mới thì mẫu số = 1 để tránh chia 0 và CAC phản ánh đúng chi phí đã bỏ ra.


```
ARR       = max(0, avg_revenue_3) × 12
MoM_avg   = trung bình các MoM đã có; nếu Revenue_{t−1}=0 → bỏ qua kỳ đó
multiple  = 1,5 nếu MoM_avg < 5% · 2,0 nếu 5% ≤ MoM_avg ≤ 15% · 3,0 nếu > 15%
pre_money = max(200.000.000, multiple × ARR)
equity_investor = I / (pre_money + I)
equity_player'  = equity_player × (1 − equity_investor)
P(accept) = clamp(0,15 + 0,35g + 0,30u + 0,20r; 0,05; 0,90)
  g = clamp(MoM_avg / 0,15; 0; 1)
  u = clamp(gross_margin / 0,5; 0; 1)   // gross_margin null → 0
  r = runway ∞ ? 1 : clamp(runway / 6; 0; 1)
```

- `MoM_avg` null (chưa đủ dữ liệu) → 0.
- `avg_revenue_3` là trung bình tối đa 3 kỳ đã resolve gần nhất.

Luật bổ sung:

- Mỗi kỳ chỉ được **một hành động gọi vốn** (vay hoặc thiên thần), không cả hai, và phải thực hiện trước khi gửi quyết định.
- Mỗi hành động ghi một dòng `funding_rounds` cho kỳ đang chơi; gửi lặp cùng `(run_id, turn_no, type)` trả kết quả cũ, không tạo vòng mới.
- Bị từ chối → cooldown 2 kỳ cho **loại đó**; lưu trong `funding.cooldowns`.
- RNG purpose `funding:loan` hoặc `funding:angel`, seed `run_seed:turn_no:funding:<type>`. Cùng kỳ, cùng loại → cùng “tâm trạng nhà đầu tư” dù đổi số tiền; điều kiện và số tiền vẫn có thể làm đổi kết quả.
- `equity_investor` tối đa 49%/vòng; nếu vượt, hệ thống từ chối và gợi ý giảm số tiền.
- Nếu `pre_money + I = 0` hoặc `I ≤ 0` → 422.
- Gọi vốn ở kỳ 12 được phép ở đầu kỳ, trước khi chạy quyết định. Nếu `cash_end` vẫn < 0 và đây là kỳ âm thứ 2 liên tiếp → `bankrupt`; nếu là kỳ âm đầu tiên → `completed` nhưng điểm Bền vững = 0 cho cash/runway.

Ví dụ: doanh thu TB 60 triệu/kỳ → ARR 720 triệu; MoM 10% → multiple 2,0 → pre-money 1,44 tỷ; huy động 200 triệu → nhà đầu tư 12,2%, người chơi còn 87,8%.

### 4.8 Điểm cuối game (0–100)

| Nhóm | Điểm | Cách tính |
|------|------|-----------|
| Bền vững | 40 | Cash cuối > 0: 10 · Runway ≥ 3: 10 · Lãi ròng TB `min(3,n)` kỳ cuối > 0: 20 |
| Đạt mục tiêu | 30 | Doanh thu kỳ cuối ≥ 90M: 15 · Bán ≥ 2.500: 10 · Awareness ≥ 0,45: 5 |
| Chất lượng quyết định | 30 | 6 quy tắc, mỗi quy tắc 5 × (số kỳ đạt / n) |

- Nếu `bankrupt`: Bền vững = 0 cho cash/runway; lãi ròng vẫn tính trên `min(3,n)` kỳ đã chơi.
- `Cash cuối` và `Runway` dùng `cash_end` **đã gồm** vốn gọi ở đầu kỳ cuối.
- Nếu `n < 12`: điểm mục tiêu nhân `n/12` để không thưởng cho việc phá sản sớm; ghi rõ trong báo cáo.
- Nếu `D = 0`: quy tắc `Unmet/D` coi như đạt (không có nhu cầu bị bỏ lỡ).

Sáu quy tắc:

1. Biên gộp mỗi kỳ ≥ 20%.
2. `cash_end ≥ fixed_cost` của 1 kỳ, trong ≥ 80% số kỳ.
3. Marketing không vượt 40% doanh thu quá 3 kỳ liên tiếp.
4. `Unmet / D ≤ 20%` trong ≥ 80% số kỳ (D=0 → đạt).
5. Khi runway < 2 ở cuối kỳ, kỳ kế tiếp phải có ít nhất một hành động: giảm (marketing + R&D) ≥ 10% so với kỳ trước, đổi giá ≥ 5%, hoặc nhận vốn. Không có kỳ kế tiếp → đạt.
6. Gọi vốn hợp lý: không gọi khi runway > 9 **và** lãi ròng kỳ trước > 0; phải gọi khi runway < 2 **và** có lựa chọn đủ điều kiện (trong vòng 1 kỳ). Không có lựa chọn → đạt.

Huy hiệu (ngưỡng trong config):

- **Bền vững:** điểm bền vững ≥ 30.
- **Tăng trưởng nhanh:** MoM trung bình ≥ 10% và doanh thu kỳ cuối ≥ 60M.
- **Kỷ luật chi phí:** quy tắc 2 và 3 đạt 100% số kỳ.

Ba bài học chính: chọn 3 `explanation.id` có tổng `|impact|` lớn nhất toàn run; nếu thiếu, bổ sung EXP-00 và mẫu “bài học” trong config.

### 4.9 Engine giải thích

```
ln(D_t / D_{t−1}) = Σ ln(factor_t / factor_{t−1})
contribution_i = ln(factor_i,t / factor_i,t−1) / ln(D_t / D_{t−1})
```

- Chọn tối đa 3 nhân tố có `|ln| ≥ 0,03`; tối đa 4 lời giải thích/kỳ.
- Nếu `D_t = D_{t−1}` hoặc mẫu số ≈ 0: không phân rã; trả EXP-00 hoặc mẫu “ổn định”.
- Nếu công suất chặn (`Unmet > 0`): luôn thêm EXP-03; ghi rõ phân rã là của **nhu cầu**, không phải doanh số.
- Kỳ 1: EXP-00 + các hệ số nền.

| ID | Điều kiện | Mẫu câu (vi; có bản en) |
|----|-----------|--------------------------|
| EXP-00 | Kỳ 1 / không đủ dữ liệu | “Kỳ khai trương: nhu cầu đến từ {A} nhận biết, giá {p}, chất lượng {q}.” |
| EXP-01 | Doanh số giảm, F_price chính | “Doanh số giảm {x}% chủ yếu vì giá tăng từ {p0} lên {p1}…” |
| EXP-02 | Doanh số tăng, A_eff chính | “Doanh số tăng {x}% nhờ nhận biết tăng từ {a0}% lên {a1}% sau khi chi {m}…” |
| EXP-03 | Unmet > 10% | “Bạn bỏ lỡ khoảng {u} ly vì chỉ có {staff} nhân viên (công suất {cap})…” |
| EXP-04 | F_season ≠ 1 | “Kỳ này là {sự kiện mùa vụ}, nhu cầu thay đổi {x}%…” |
| EXP-05 | Có biến cố | “{Tên biến cố} làm {tác động}. Bạn đã chọn {phương án}.” |
| EXP-06 | Doanh thu tăng, lãi không tăng | “Doanh thu tăng {x}% nhưng lãi ròng không tăng vì opex tăng {y}đ…” |
| EXP-07 | Lãi > 0 nhưng tiền giảm | “Bạn có lãi {x}đ nhưng tiền mặt giảm {y}đ do trả gốc vay…” |
| EXP-08 | Runway < 2 | “Với mức đốt tiền hiện tại, tiền chỉ đủ {r} kỳ…” |
| EXP-09 | Doanh thu giảm, lãi tăng | “Doanh thu giảm {x}% nhưng lãi tăng {y}đ vì bán ít ly hơn…” |

Engine chỉ trả `{ id, params, impact }`; câu chữ nằm trong `messages/vi.json` và `messages/en.json`.

### 4.10 Kết thúc, tiền mặt âm và phá sản

State machine cuối kỳ:

```
resolve turn
  → cash_end < 0 ?
      yes: flags.insolvent_turns += 1; flags.distress = true
      no:  flags.insolvent_turns = 0; flags.distress = false
  → nếu flags.insolvent_turns >= 2: bankrupt
  → nếu turn_no == 12: completed
  → còn lại: active; sang kỳ sau và mở cửa sổ gọi vốn
```

- Gọi vốn ở đầu kỳ **không** reset `insolvent_turns`; chỉ một kỳ kết thúc với `cash_end ≥ 0` mới reset.
- Tiền mặt âm được phép **1 kỳ**; chịu `overdraft_rate` 2%/kỳ.
- Khi `cash_start < 0`: chặn tăng marketing/R&D/tuyển mới; chỉ được giảm chi, đổi giá; vẫn có thể gọi vốn ở đầu kỳ.
- `bankrupt` thắng `completed` nếu cùng thỏa ở kỳ 12.
- Âm 1 kỳ duy nhất ở kỳ 12 vẫn là `completed`; điểm Bền vững = 0 cho cash/runway.
- Run cũ được giữ để so sánh; chơi lại tạo run mới, seed mới.
- Báo cáo cuối của run bankrupt vẫn có điểm chất lượng quyết định và 3 bài học.

---

### 5.4 Biến cố: schema và timing

```js
Event = {
  id: 'EV-03',
  kind: 'scheduled' | 'random',
  announce: 'advance' | 'surprise',
  from_turn: 3,
  to_turn: 12,
  probability: 0.20,
  condition: { field: 'quality_last', op: '>=', value: 0.60, source: 'state_start' },
  duration: 2,
  stack_rule: 'refresh',
  choice_turn: 'same' | 7,
  title: { vi: '...', en: '...' },
  options: [
    { id: 'A', label: { vi: '...', en: '...' }, cost: 0,
      effects: [{ type: 'f_event', value: 1.00 }] }
  ]
}
```
### 5.5 Tám biến cố

| ID | Biến cố | Loại / kỳ | Hiệu ứng | Phương án |
|----|---------|-----------|----------|-----------|
| EV-01 | Tựu trường | Lịch, báo trước, kỳ 2 | Đã nằm trong `F_season = 1,15` | A) Thuê 1 nhân viên thời vụ: −5M, `capacity_flat +1.800` kỳ này. B) Không làm gì |
| EV-02 | Tết | Lịch, báo trước từ kỳ 6, chọn ở kỳ 7 | `F_season = 0,70` | A) Mở cửa: `salary_mult 1,5` kỳ này (thưởng 50% lương). B) Nghỉ: `sales_override = 0`, `salary_mult 0,5`, `rent_mult 0,5`, `a_mult 0,95`, `Unmet = 0` |
| EV-03 | Đối thủ giảm giá | Ngẫu nhiên, báo trước, 20%/kỳ từ kỳ 3, 2 kỳ | `F_event ×0,85` (mặc định) | A) Giảm 5.000đ so với giá đã chọn (`price_delta −5.000`, clamp ≥15.000đ): `f_event 1,00`. B) Thêm 3M marketing: `f_event 0,93`. C) Bỏ qua: `f_event 0,85` |
| EV-04 | Nhà cung cấp tăng giá | Ngẫu nhiên, báo trước, 15%/kỳ từ kỳ 3, 3 kỳ | `cogs_mult ×1,15` | A) Chấp nhận. B) Tăng giá bán **+5.000đ** so với giá đã chọn (`price_delta +5.000`, clamp ≤80.000đ). C) Đổi nhà cung cấp: −5M một lần, `cogs_mult 1,05`, `q_delta −0,05`, 3 kỳ |
| EV-05 | Review lan truyền | Ngẫu nhiên, bất ngờ, 10%/kỳ từ kỳ 3 khi `quality_last ≥ 0,6` | `a_delta +0,08`, clamp 1,0 | Không có lựa chọn |
| EV-06 | Nhân viên xin nghỉ | Ngẫu nhiên, báo trước, 12%/kỳ từ kỳ 3 khi `staff ≥ 2` | `staff_delta −1` | A) Tuyển gấp: −3M, `staff_pending_delta +1` (người mới vào kỳ sau); công suất kỳ này thiếu 1 người. B) Tăng ca: `salary_mult 1,2`, `capacity_pct +0,30` kỳ này |
| EV-07 | Hỏng thiết bị | Ngẫu nhiên, bất ngờ, 8%/kỳ từ kỳ 4 | −4M; `capacity_pct −0,30` kỳ này | Không có lựa chọn |
| EV-08 | Kiểm tra an toàn thực phẩm | Ngẫu nhiên, báo trước, 8%/kỳ từ kỳ 5 | Bắt buộc đạt chuẩn | A) Chi 4M nâng cấp. B) Không chi: phạt 6M, `a_delta −0,03` (clamp 0) |

Ghi chú:

- EV-02: thông báo ở kỳ 6, **chọn ở đầu kỳ 7**; lựa chọn lưu trong draft kỳ 7.
- EV-03 A và EV-04 B là `price_delta`; nếu người chơi đã đặt giá khác trong kỳ, delta cộng lên giá người chơi chọn. UI phải hiện giá sau điều chỉnh trước khi xác nhận.
- EV-06 B: `staff` giảm 1; lương của người còn lại ×1,2 trong kỳ; capacity mỗi người ×1,3 trong kỳ; hết kỳ trở lại bình thường.
- Mọi hiệu ứng `a_delta`/`q_delta` đều clamp; ghi giá trị sau clamp vào `factors`.
- **Hiệu ứng cấp biến cố là mặc định.** Nếu phương án chọn khai báo hiệu ứng cùng `type`, hiệu ứng của phương án **thay thế** hiệu ứng mặc định cùng type (không nhân/cộng thêm); các type khác vẫn áp dụng bình thường.

---

## 6. Yêu cầu chức năng (FR)

### 6.1 Tài khoản, gói dịch vụ, ngôn ngữ, giao diện

| ID | Yêu cầu | Ưu tiên | Cổng | Tiêu chí chấp nhận |
|----|---------|---------|------|---------------------|
| FR-01 | Đăng ký/đăng nhập email + mật khẩu; tick đồng ý thu thập dữ liệu | Must | M1 | Mật khẩu ≥ 8 ký tự; Argon2id; email trùng báo lỗi rõ; chưa tick không tạo được tài khoản |
| FR-02 | Xác minh email | Must | M1 | Token một lần, hết hạn 24h; chưa xác minh vẫn chơi được nhưng nhắc ở Cài đặt |
| FR2-03| Đăng xuất, quên mật khẩu, đổi mật khẩu, xóa tài khoản | Must | M1 | Xóa = soft-delete + xóa PII; run giữ dạng giả danh; phiên bị hủy ngay |
| FR-04 | Quên mật khẩu qua email | Must | M1 | Token băm, hết hạn 30 phút, dùng một lần; email gửi qua `EmailProvider` |
| FR-05 | Đăng nhập/đăng ký Google (OIDC + PKCE) | Must | M1 | Chỉ nhận email `email_verified=true`; kiểm state/nonce; không tự gộp tài khoản |
| FR-06 | Đăng nhập bằng số điện thoại (OTP) | Must | M1 | E.164; mã 6 số, hết hạn 5 phút, tối đa 5 lần thử; 3 mã/giờ/số và /IP; captcha |
| FR-07 | Liên kết/gỡ phương thức đăng nhập | Must | M1 | Phải xác thực lại; không gỡ được phương thức cuối |
| FR-08 | Chuyển ngôn ngữ Việt/Anh | Must | M1 | Nút ở header mọi màn hình; URL `/vi` `/en`; đổi giữa chừng không mất draft, không tính lại kết quả; nhớ cookie + `users.locale` |
| FR-09 | Mọi nội dung đủ hai ngôn ngữ | Must | M1 | UI, kịch bản, biến cố, giải thích, quiz, trang Giả định; CI báo lỗi nếu thiếu khóa |
| FR-10 | Sáng/Tối/Theo hệ thống | Must | M1 | Mặc định theo hệ thống; nhớ lựa chọn; không nháy sai màu |
| FR-11 | Tương phản và biểu đồ đúng cả hai theme | Must | M1 | Chữ ≥ 4,5:1; biểu đồ đổi màu không reload; cảnh báo có biểu tượng, không chỉ màu |
| FR-12 | Định dạng số/tiền/ngày theo ngôn ngữ | Must | M1 | vi: 35.000đ, 48,3 triệu; en: 35,000 VND, 48.3 million; luôn VNĐ |
| FR-13 | Chọn kịch bản, tạo run mới | Must | M1 | Seed sinh bằng crypto, lưu cố định; mở lại đúng kỳ |
| FR-11 | Wizard dựng startup 5 bước | Must | M1 | Đủ 5 bước; không sang bước thiếu; có Quay lại; draft lưu |
| FR-12 | Tóm tắt startup trước kỳ 1 | Must | M1 | Hiện loại hình, khách hàng, mô hình, đội ngũ, tiền mặt còn lại |

| FR-16 | Gói Free/Pro, hạn mức, dùng thử, mã ưu đãi | Must | M1 | Theo bảng 6.7; kiểm ở server; 403 `plan_required`/`quota_exceeded`; hết hạn không xóa dữ liệu |
| FR-17 | Thanh toán sandbox + webhook | Must | M1 | Chữ ký hợp lệ; webhook lặp không tạo thêm gói; số tiền tính ở server |
| FR-18 | Admin quản lý gói/mã/đơn/hoàn tiền | Must | M1 | Danh tính che bớt; mọi thao tác ghi `audit_logs` |
| FR-19 | Màn hình Gói & nâng cấp; danh sách chờ | Must | M1 | Hiện hạn mức còn lại theo bảng 6.7, quyền lợi Pro, nút nâng cấp; ghi nhận waitlist |

### 6.2 Chơi, kết quả, gọi vốn, báo cáo

| ID | Yêu cầu | Ưu tiên | Cổng | Tiêu chí chấp nhận |
|----|---------|---------|------|---------------------|
| FR-20 | Bảng quyết định 4 tab | Must | M1 | Giá & sản phẩm; Marketing; Nhân sự & vận hành; Tài chính; autosave draft |
| FR-21 | Kiểm tra quyết định ở server | Must | M1 | Giá ngoài khoảng, marketing vượt trần, kỳ đã tính → 422/409; không tin client |
| FR-22 | Preview chi phí cam kết | Must | M1 | Chỉ hiện chi phí cam kết + khoảng tiền mặt theo 7.1; không hiện doanh thu/COGS dự phóng |
| FR-23 | Cảnh báo trước khi gửi | Must | M1 | Giá < cogs + 20%; khoảng tiền mặt có thể < 0; marketing vượt 40% tiền mặt đầu kỳ; staff = 0 |
| FR-24 | Tính kết quả và lưu bất biến | Must | M1 | Gửi lại cùng kỳ → 409; reload không đổi kết quả |
| FR-25 | Màn hình kết quả kỳ | Must | M1 | Lãi lỗ, dòng tiền, KPI, thay đổi so với kỳ trước |
| FR-26 | Lịch sử kỳ + biểu đồ xu hướng | Must | M1 | Doanh thu, lãi ròng, tiền mặt, awareness; đủ 12 điểm |
| FR-27 | Draft autosave | Must | M1 | Lưu sau 500ms; reload khôi phục đúng quyết định + phương án biến cố |
| FR-30 | Biến cố báo trước ở đầu kỳ | Must | M1 | Không gửi được nếu chưa chọn phương án (trừ biến cố không có lựa chọn) |
| FR-31 | Biến cố bất ngờ sau khi tính | Must | M1 | Hiện trong màn kết quả kèm giải thích |
| FR-40 | Dashboard KPI | Must | M1 | Doanh thu, lãi gộp, lãi ròng, tiền mặt, burn, runway, biên gộp, hòa vốn, awareness, CAC; tooltip định nghĩa |
| FR-41 | Cảnh báo dashboard | Must | M1 | Runway < 2; lỗ 2 kỳ liên tiếp; vượt công suất; tiền mặt âm |
| FR-42 | So sánh với mục tiêu kịch bản | Must | M1 | Thanh tiến độ từng mục tiêu |
| FR-50 | Màn hình gọi vốn | Must | M1 | Hiện điều khoản + pha loãng trước xác nhận; kết quả kèm lý do |
| FR-51 | Cập nhật tiền/nợ/sở hữu sau gọi vốn | Must | M1 | Khớp công thức 4.7; equity + investor = 1 |
| FR-60 | Giải thích sau mỗi kỳ | Must | M1 | Tối đa 4 mục; có nút Xem giả định; engine chỉ trả id + params + impact |
| FR-61 | Báo cáo cuối game | Must | M1 | Điểm 3 nhóm, biểu đồ, 3 bài học; bản Pro thêm phân rã nhân tố từng kỳ; định nghĩa 4.8 |
| FR-62 | Chơi lại | Must | M1 | Run mới cùng kịch bản, seed mới; run cũ giữ |
| FR-63 | Trang Giả định công khai | Must | M1 | Sinh tự động từ config đã publish; liệt kê tham số, công thức, giới hạn |
| FR-70 | Fork từ kỳ k | Must | M2 | `parent_run_id`, copy state, cùng seed; run con độc lập |
| FR-71 | So sánh hai run | Must | M2 | Bảng KPI, biểu đồ chồng, danh sách quyết định khác |
| FR-72 | Quiz đo mức hiểu | Must | M2 | 3 câu sau kỳ 1 + 3 câu cuối; lưu kết quả |
| FR-73 | Analytics sự kiện | Must | M2 | Đủ sự kiện mục 12.5; không chứa PII |
| FR-74 | B2B đầy đủ | Must | M2 | `share_AR`, receivable kỳ sau; công thức 4.4 |
| FR-75 | Xuất PDF/CSV kết quả (Pro) | Must | M3 | Chỉ chủ run; file có ngôn ngữ hiện tại |

### 6.3 Lớp học, quản trị, cấu hình

| ID | Yêu cầu | Ưu tiên | Cổng | Tiêu chí chấp nhận |
|----|---------|---------|------|---------------------|
| FR-80 | Giảng viên tạo lớp + mã tham gia | Must | M1 | Mã 6–8 ký tự, hết hạn 14 ngày, thu hồi được |
| FR-81 | Dashboard tiến độ lớp | Must | M1 | Kỳ hiện tại, điểm, cảnh báo từng học viên; chỉ lớp của mình |
| FR-82 | Xuất bảng điểm CSV | Must | M1 | Chỉ tên trong lớp + điểm; không PII |
| FR-83 | Học viên vào/rời lớp | Must | M1 | Thông báo rõ giảng viên thấy gì; rời lớp mất quyền xem ngay |
| FR-90 | Kịch bản bằng config có phiên bản | Must | M1 | Publish thành `scenario_versions` bất biến; run cũ giữ bản cũ |
| FR-91 | Mặc định từ chối ở mọi Route Handler | Must | M1 | Mỗi endpoint khai báo vai trò; thiếu khai báo → CI fail |
| FR-92 | Truy cập theo quyền sở hữu | Must | M1 | Truy vấn kèm `user_id`/`instructor_id`; không thuộc quyền → 404 |
| FR-93 | Yêu cầu làm giảng viên | Must | M1 | Admin duyệt; đổi vai trò; hủy phiên cũ; audit |
| FR-94 | Chơi cá nhân hoặc trong lớp | Must | M1 | Run cá nhân không hiện với giảng viên |
| FR-95 | Quản lý lớp | Must | M1 | Thu hồi mã, xóa học viên, lưu trữ lớp |
| FR-96 | Nhật ký kiểm toán | Must | M1 | Đủ hành động mục 6.6; không chứa PII/nội dung quyết định |
| FR-97 | Admin publish/diff/rollback kịch bản | Must | M1 | Publish tạo version mới; diff config; rollback không sửa version cũ |
| FR-98 | CSRF double-submit | Must | M1 | Cookie `csrf_token` + header; login/register cũng kiểm |
| FR-99 | Rate limit dùng chung | Must | M1 | Bảng `rate_limits`; login 5/phút/IP+email; OTP 3/giờ/số+IP |
| FR-100 | Xóa tài khoản kiểu tombstone | Must | M1 | Ẩn email/tên; giữ `user_id`; không cascade xóa run |
| FR-101 | Health + observability | Must | M1 | `/health`; log có request id; không log mật khẩu/token |
| FR-102 | TOTP cho admin | Must | M1 | Bắt buộc với admin; secret mã hóa; có backup code |
| FR-103 | RLS cho runs/turns | Must | M1 |; `app.user_id` mỗi transaction; test IDOR vẫn xanh |
| FR-106 | Nhắc hết hạn gói | Must | M1 | Trước 3 ngày qua email/SMS; không tự gia hạn |

### 6.4 Ma trận quyền

| Endpoint | Người chơi | Giảng viên | Admin |
|----------|------------|------------|-------|
| GET /scenarios, /scenarios/{id} | ✓ bản đã publish | ✓ bản đã publish | ✓ cả bản nháp |
| GET, PATCH, DELETE /me | ✓ của mình | ✓ của mình | ✓ của mình |
| POST /auth/register, /auth/login, /auth/forgot-password, /auth/reset-password, /auth/verify-email, /auth/resend-verification | công khai (rate limit) | công khai | công khai |
| GET /auth/csrf | công khai | công khai | công khai |
| GET, POST, DELETE /me/identities, /me/identities/link, /me/identities/{id} | ✓ của mình | ✓ của mình | – |
| POST /runs | ✓ | ✓ | – |
| GET /runs, /runs/{id}, /runs/{id}/report | ✓ của mình | ✓ của mình | – |
| GET, POST /runs/{id}/turns, /preview, /funding, /fork | ✓ của mình | ✓ của mình | – |
| GET /compare | ✓ cả hai run của mình | ✓ cả hai run của mình | – |
| GET, POST /quiz, POST /events | ✓ | ✓ | – |
| POST /instructor-requests | ✓ | – | – |
| POST /classes/join | ✓ | – | – |
| POST /classes/{id}/leave | ✓ | – | – |
| POST /classes | – | ✓ | – |
| GET /classes/{id}/progress, /students/{uid} | – | ✓ lớp do mình tạo | – |
| PATCH /classes/{id} | – | ✓ lớp do mình tạo | – |
| GET /classes/{id}/export.csv | – | ✓ lớp do mình tạo | – |
| GET /plans | ✓ | ✓ | ✓ |
| GET /me/subscription, POST /me/trial, /coupons/redeem, /orders | ✓ của mình | ✓ của mình | – |
| GET /orders/{id} | ✓ của mình | ✓ của mình | – |
| POST /payments/{provider}/webhook | – | – | – (chữ ký) |
| POST /waitlist | ✓ | ✓ | – |
| GET, PATCH /admin/instructor-requests | – | – | ✓ |
| /admin/scenarios, /admin/coupons, /admin/orders, /admin/metrics | – | – | ✓ |
| GET /health | công khai | công khai | công khai |
| POST /auth/totp/setup, /auth/totp/verify | – | – | ✓ |

Quy tắc:

- Mặc định từ chối; mỗi Route Handler khai báo vai trò; thiếu khai báo → CI fail.
- Truy vấn luôn kèm `user_id`/`instructor_id`; tài nguyên không thuộc quyền trả 404, kể cả admin với run cá nhân.
- Sai vai trò ở endpoint (ví dụ người chơi gọi `/admin/*`) trả 403.
- Admin **không** đọc run cá nhân; chỉ số liệu tổng hợp ẩn danh.
- Giảng viên chỉ xem run gắn với lớp mình; mất quyền ngay khi học viên rời lớp.
- CSRF áp dụng cho mọi write, **kể cả login/register**; token lấy từ `GET /auth/csrf`. Chỉ webhook thanh toán được miễn (xác thực chữ ký).

### 6.5 Quy tắc giảng viên – học viên

- Học viên chủ động vào lớp bằng mã; thấy thông báo rõ giảng viên sẽ xem tiến độ, điểm, quyết định của run gắn với lớp.
- Mỗi run chọn **chơi trong lớp** (`class_id`) hoặc **cá nhân** (`class_id` rỗng). Giảng viên không thấy run cá nhân.
- Giảng viên thấy: tên trong lớp, kỳ hiện tại, trạng thái, điểm 3 nhóm, KPI tổng hợp, cảnh báo, quiz, quyết định từng kỳ của run trong lớp.
- Giảng viên không thấy: email, số điện thoại, hồ sơ, run cá nhân, cài đặt tài khoản.
- Giảng viên không sửa run, không chơi thay, không đổi điểm.
- Học viên rời/bị xóa: mất quyền xem ngay; chỉ giữ dòng điểm tổng hợp trong bảng điểm lớp.
- Mã lớp 6–8 ký tự, hết hạn 14 ngày, thu hồi được; giới hạn nhập sai theo tài khoản + IP.
- Một lớp thuộc một giảng viên; trợ giảng để sau. Giảng viên bị xóa tài khoản → lớp lưu trữ, học viên giữ run.
- Lớp thử nghiệm có thể cấp Pro cho học viên (`source = class`); quyền hết khi rời lớp, không xóa dữ liệu.
- CSV chỉ gồm tên trong lớp + điểm.

### 6.6 Nhật ký kiểm toán

Ghi: đổi/thu hồi vai trò, duyệt/từ chối giảng viên, publish kịch bản, giảng viên mở chi tiết học viên, tạo/thu hồi mã lớp, xóa học viên, xóa tài khoản, hoàn tiền đơn, tạo mã ưu đãi, admin xem đơn.

Mỗi dòng: actor, action, target_type, target_id, meta_json, created_at. Không chứa PII hay nội dung quyết định. Giữ 12 tháng. `actor_id` nullable để không chặn xóa tài khoản.

### 6.7 Gói Free/Pro và hạn mức

Giá và hạn mức dưới đây là **giả định**, nằm trong bảng `plans` + config; Finance-2 chốt sau khảo sát giá. Không hard-code.

| Gói | Mã | Giá | Thời hạn | Ghi chú |
|-----|----|-----|----------|---------|
| Free | `free` | 0đ | Không giới hạn | Mặc định khi đăng ký |
| Pro 1 tháng | `pro_1m` | 59.000đ | 30 ngày | Trả trước, không tự gia hạn |
| Pro 6 tháng | `pro_6m` | 299.000đ | 180 ngày | Khoảng 50.000đ/tháng |
| Startup Lab | `startup_lab` | 149.000đ/tháng (dự kiến) | – | Chưa bán ở Alpha; chỉ thẻ “Sắp ra mắt” + waitlist |

| Tính năng | Free | Pro |
|-----------|------|-----|
| Kịch bản | 1 | Tất cả kịch bản đã publish |
| Run mới mỗi tháng | 3 | Không giới hạn |
| Fork/what-if | 1 lần/tháng | Không giới hạn |
| Báo cáo cuối | Cơ bản: điểm + 3 bài học | Chuyên sâu: phân rã nhân tố từng kỳ |
| Xuất PDF/CSV | Không | Có |
| Dashboard KPI, giải thích từng kỳ, quiz | Có | Có |
| Vào lớp học | Miễn phí | Quyền lớp = Pro khi lớp cấp (`source = class`) |

Nguyên tắc:

- Vòng lặp học cốt lõi (quyết định, kết quả, giải thích) luôn miễn phí.
- Quyền hiệu lực = mức cao nhất giữa gói cá nhân còn hạn và quyền do lớp mang lại.
- Hết hạn Pro **không xóa dữ liệu**; run đang chơi vẫn chơi tiếp; chỉ chặn hành động mới vượt hạn mức Free (tạo run, fork, xuất).
- Kiểm tra ở server bằng `requireEntitlement(feature)`; vượt hạn mức trả 403 `plan_required`/`quota_exceeded`.
- Hạn mức đếm theo tháng lịch, múi giờ Việt Nam.

---

## 7. Màn hình và UX

### 7.1 Nguyên tắc

- Song ngữ Việt/Anh; đổi ngay trên header; định dạng theo ngôn ngữ.
- web-app first 
- Sáng/Tối/Theo hệ thống; mọi màu lấy từ biến thiết kế; không hard-code.
- Mỗi con số quan trọng có tooltip + liên kết trang Giả định.
- Màu không là kênh duy nhất báo trạng thái; tương phản ≥ 4,5:1; dùng được bằng bàn phím.
- Onboarding 3 bước ở kỳ 1: đọc KPI → đặt quyết định chính → chạy kỳ.
- Không lộ kết quả: preview chỉ hiện `committed_costs` và `cash_range`; không hiện doanh thu/COGS dự phòng.
  - `funding_chosen` = vốn đã gọi ở đầu kỳ (0 nếu không gọi).
  - `committed_costs` = marketing + R&D + payroll (staff × salary_per_staff) + rent + other + event_cost + interest + principal_due + severance.
  - `cash_start = state.cash + funding_chosen`.
  - `cash_range = [cash_start − committed_costs + receivable_prev, cash_start − committed_costs + receivable_prev + Cap × p × (1 − share_AR)]`.
  - Vốn gọi không phải chi phí; chỉ cộng vào `cash_start`.
  - Không dùng `A`, `D` hay RNG trong preview; nếu cận dưới < 0 thì cảnh báo.
- Draft được autosave; rời trang không mất.

### 7.2 Danh sách màn hình (tất cả Must)

| ID | Màn hình | Nội dung chính | Cổng |
|----|----------|----------------|------|
| S01 | Trang chủ | Giá trị sản phẩm, nút Chơi (dẫn đăng ký), đăng nhập | M1 |
| S02 | Đăng ký/Đăng nhập | Form, đồng ý dữ liệu, quên mật khẩu | M1 |
| S03 | Chọn kịch bản | Thẻ kịch bản, mô tả, thời lượng | M1 |
| S04 | Wizard 5 bước |  | M1 |
| S05 | Dashboard kỳ | Kỳ, tháng, tiền mặt, runway, KPI, biểu đồ, cảnh báo, banner biến cố | M1 |
| S06 | Bảng quyết định | 4 tab + thanh tóm tắt + Chạy kỳ | M1 |
| S07 | Hộp thoại biến cố | Mô tả, phương án, đánh đổi | M1 |
| S08 | Kết quả kỳ | Lãi lỗ, dòng tiền, KPI, giải thích, Kỳ tiếp/Gọi vốn | M1 |
| S09 | Gọi vốn | Thẻ lựa chọn, mô phỏng pha loãng | M1 |
| S10 | Báo cáo cuối | Điểm, biểu đồ, bài học, Chơi lại; quiz ở M1 | M1 |
| S11 | So sánh 2 run | Bảng KPI, biểu đồ chồng | M1 |
| S12 | Lớp học (giảng viên) | Danh sách học viên, tiến độ, xuất CSV | M1 |
| S13 | Trang Giả định | Tham số, công thức, giới hạn — sinh từ config | M1 |
| S14 | Admin – Kịch bản | Publish, diff, rollback | M1 |
| S15 | Admin – Giảng viên | Duyệt/từ chối yêu cầu | M1 |
| S16 | Admin – Gói & đơn | Plans, coupons, orders, refund | M1 |
| S17 | Cài đặt tài khoản | Phương thức đăng nhập, ngôn ngữ, theme, xóa tài khoản | M1 |
| S18 | Gói & nâng cấp | Hạn mức, Pro | M1 |
| S19 | Lớp của tôi (học viên) | Nhập mã, trạng thái lớp | M1 |
| S20 | Thanh toán | Chuyển cổng, trạng thái đơn | M1 |

---

## 8. Kiến trúc kỹ thuật

### 8.3 Hợp đồng engine

```js
resolveTurn(state, decisions, config, rng) -> TurnResult

TurnResult = {
  stateAfter,
  financials: { revenue, cogs, gross_profit, opex, interest, net_profit,
                cash_start_pre, funding, cash_start, receipts, payments, cash_end },
  kpis: { gross_margin, burn, runway, break_even, cac, awareness, mom },
  eventsApplied: [ { id, option, effects } ],
  factors: { A_eff, F_price, F_quality, F_season, F_event, D_raw, D, cap, sales, unmet },
  explanations: [ { id, params, impact } ],
  warnings: [ { code, params } ],
  meta: { engine_version, config_version, turn_no }
}
```

- Engine không chứa câu chữ; chỉ `id + params`.
- `cash_end` trong `TurnResult` là tiền cuối kỳ **đã gồm** vốn gọi ở đầu kỳ; `funding` là số vốn đó.
- Engine không mutate `state` đầu vào; trả `stateAfter` mới.
- Không đọc `Date.now`, `Math.random`, DB, HTTP, biến toàn cục.

### 8.4 Tất định

- RNG: mulberry32; seed = FNV-1a 32-bit của `run_seed:turn_no:purpose[:sub]`.
- Purpose: `event`, `kol`, `funding:loan`, `funding:angel`.
- Đổi quyết định không làm đổi biến cố đã rút.
- Số dùng double; tiền nguyên; test so sánh sai số `1e-9`.
- Chỉ chạy engine ở server; client hiển thị kết quả server.
- Mỗi turn lưu `engine_version` + `config_version`.

### 8.5 Luồng gửi một kỳ

1. Nếu kỳ này có gọi vốn: gọi `POST /funding` trước; vốn và pha loãng đã ghi vào run.
2. Kiểm tra phiên, `Origin`, CSRF, quyền sở hữu run.
3. Validate Zod.
4. Mở transaction; `SELECT ... FOR UPDATE` run.
5. Kiểm tra `turn_no` = `runs.current_turn + 1`; sai → 409.
6. Kiểm tra quyết định theo config; sai → 422.
7. Chạy engine; ghi `turns`, cập nhật `runs`; xóa draft; COMMIT.
8. Trả `TurnResult` + `next` (pre-events, funding window).

- Client chỉ gửi decisions + event choices; không gửi số liệu tài chính.
- `POST /turns` idempotent theo `(run_id, turn_no)`; gửi lặp → 409.
- Preview không ghi turn, không chạy RNG.

### 8.6 Song ngữ

- Locale: `vi` mặc định, `en`. URL `/vi`, `/en`.
- Middleware: cookie `NEXT_LOCALE` → `Accept-Language` → `vi`; bỏ qua `/api`, `/_next`, file tĩnh.
- Đổi ngôn ngữ giữ nguyên route và draft; lưu cookie + `users.locale`.
- Chuỗi UI trong `messages/vi.json`, `messages/en.json`; CI so khóa.
- Nội dung kịch bản dạng `{ vi, en }`.
- Định dạng bằng `Intl.NumberFormat`/`Intl.DateTimeFormat`; tiền luôn VNĐ.

### 8.7 Sáng/Tối

- Ba chế độ: light, dark, system (mặc định system).
- `next-themes` + script trước khi vẽ để không nháy.
- Tokens: `--bg`, `--surface`, `--text`, `--muted`, `--primary`, `--success`, `--warning`, `--danger`, `--chart-1..6`.
- Component không ghi màu trực tiếp.
- Biểu đồ đọc token; đổi theme không reload.
- `color-scheme` đặt đúng cho input/scrollbar.
- Playwright chụp S04–S10 ở 2 ngôn ngữ × 2 theme + axe.

---

## 9. Mô hình dữ liệu

### 9.1 Bảng chính

| Bảng | Cột chính | Ghi chú |
|------|-----------|---------|
| users | id, email, password_hash, display_name, role, locale, theme, consent_at, created_at, deleted_at, anonymized_at | Soft-delete; email có thể NULL; `UNIQUE(email) WHERE deleted_at IS NULL` |
| sessions | id (hash), user_id, expires_at, created_at, revoked_at | Token thô không lưu |
| scenario_versions | id, code, version, config_json, config_hash, published_at, published_by, is_active | **Nguồn chạy thật**; bất biến; UNIQUE(code, version); chỉ 1 bản active/code |
| runs | id, user_id, scenario_version_id, config_version, seed, business_model, setup_json, status, current_turn, parent_run_id, fork_turn, engine_version | Thêm `scenario_version_id` |
| turns | id, run_id, turn_no, state_before_json, decisions_json, events_json, result_json, explanations_json, state_after_json, revenue, net_profit, cash_end, config_version, engine_version | Unique (run_id, turn_no) |
| turn_drafts | run_id, turn_no, decisions_json, event_choices_json, updated_at | PK (run_id, turn_no) |
| funding_rounds | id, run_id, turn_no, type, amount, equity_pct, status, terms_json, created_at | status: offered/accepted/rejected; UNIQUE(run_id, turn_no, type) |
| scores | run_id, sustain_score, goals_score, decision_score, total, turns_played, is_bankrupt, breakdown_json | UNIQUE(run_id) |
| classes | id, instructor_id, name, join_code, join_code_expires_at, scenario_version_id, archived_at | join_code UNIQUE khi `archived_at IS NULL`; hạn dùng kiểm ở app |
| class_members | class_id, user_id, class_display_name, joined_at, left_at | PK (class_id, user_id); rời lớp set `left_at`, vào lại set NULL |
| quiz_questions | id, scenario_version_id, trigger_point, text_json, options_json, correct_idx, explanation_json | |
| quiz_attempts | id, run_id, question_id, answer_idx, is_correct, created_at | |
| analytics_events | id, anon_id, run_id, name, props_json, created_at | anon_id = hash có muối |
| instructor_requests | id, user_id, full_name, institution, evidence_note, status, reviewed_by, reviewed_at | |
| audit_logs | id, actor_id, action, target_type, target_id, meta_json, created_at | actor_id nullable; giữ 12 tháng |
| auth_identities | id, user_id, provider, provider_user_id, email, phone_e164, verified_at | UNIQUE(provider, provider_user_id) |
| otp_codes | id, phone_e164, code_hash, purpose, expires_at, attempts, consumed_at, ip_hash | |
| password_reset_tokens | id, user_id, token_hash, expires_at, used_at, created_at | Mới |
| email_verification_tokens | id, user_id, token_hash, expires_at, used_at, created_at | Mới |
| rate_limits | key, window_start, count, updated_at | PK (key, window_start) |
| plans | code, tier, name_json, price_vnd, duration_days, is_active | code là khóa chính |
| subscriptions | id, user_id, plan_code, status, source, starts_at, ends_at, order_id | |
| orders | id, user_id, plan_code, amount_vnd, discount_vnd, coupon_id, provider, provider_txn_id, status, created_at, paid_at | |
| payment_events | id, provider, event_id, payload_json, signature_ok, processed_at | UNIQUE(provider, event_id) |
| coupons | id, code, kind, value, plan_code, max_redemptions, redeemed_count, valid_until, created_by | code UNIQUE |
| feature_waitlist | id, user_id, feature, created_at | |

### 9.3 Quy tắc dữ liệu

- Tiền `BIGINT`; `NUMERIC`/`BIGINT` từ `pg` trả chuỗi → Repo chuyển `Number`.
- Tỉ lệ sở hữu `NUMERIC(7,6)`; tổng player + investor = 1.
- `state_after_json` là nguồn tái lập; các cột `revenue/net_profit/cash_end` chỉ để vẽ nhanh.
- `config_version = '<code>@<version>'` (ví dụ `healthy-drink@1`); run lưu cả `scenario_version_id` và chuỗi này.
- `runs.current_turn` = số turn đã resolve; bất biến kiểm bằng test.
- Xóa user: `deleted_at`, `anonymized_at`; email/display_name thay bằng tombstone; không xóa run.
- Xóa user cũng xóa/ẩn `auth_identities`, `otp_codes`, `password_reset_tokens`, `email_verification_tokens`; giữ `users` tombstone để `runs.user_id` không mồ côi.
- Audit log giữ 12 tháng; analytics 24 tháng; token hết hạn xóa sau 24h.
- `updated_at` cập nhật trong code hoặc trigger.

---

## 10. API

### 10.1 Quy ước

- Gốc `/api/v1`; JSON UTF-8.
- Xác thực bằng cookie phiên `oc_session` (HttpOnly, Secure, SameSite=Lax).
- Mọi write kiểm tra `Origin` + `X-CSRF-Token` (double-submit cookie `csrf_token`), trừ webhook có chữ ký.
- Zod validate; lỗi dạng `{ error: { code, fields } }`; `code` là khóa dịch.
- Phân trang: `?limit=&cursor=`; mặc định 20, tối đa 100.
- Không trả câu chữ giải thích; chỉ `id + params`.

### 10.2 Endpoint

| Method | Đường dẫn | Mô tả | Cổng |
|--------|-----------|-------|------|
| POST | /auth/register, /auth/login, /auth/logout | Tài khoản | M1 |
| POST | /auth/forgot-password, /auth/reset-password | Quên/đặt lại mật khẩu | M1 |
| POST | /auth/verify-email, /auth/resend-verification | Xác minh email | M1 |
| GET | /auth/csrf | Cấp/rotate cookie `csrf_token` | M1 |
| POST | /auth/totp/setup, /auth/totp/verify | Bật/xác minh TOTP cho admin | M1 |
| GET, POST, DELETE | /me/identities, /me/identities/link, /me/identities/{id} | Liệt kê/liên kết/gỡ phương thức | M1 |
| GET, PATCH, DELETE | /me | Xem/sửa locale, theme; xóa tài khoản | M1 |
| GET | /scenarios, /scenarios/{id} | Danh sách/chi tiết bản đã publish | M1 |
| POST | /runs | Tạo run | M1 |
| GET | /runs, /runs/{id} | Danh sách/chi tiết run | M1 |
| GET, PUT | /runs/{id}/turns/{turn}/draft | Đọc/ghi draft | M1 |
| POST | /runs/{id}/turns/preview | Chi phí cam kết + khoảng tiền mặt | M1 |
| POST | /runs/{id}/turns | Gửi quyết định, nhận TurnResult | M1 |
| GET, POST | /runs/{id}/funding | Xem lựa chọn/gọi vốn cho kỳ hiện tại | M1 |
| GET | /runs/{id}/report | Báo cáo cuối + điểm | M1 |
| POST | /runs/{id}/fork | Tạo run con | M1 |
| GET | /compare?a=&b= | So sánh 2 run | M1 |
| GET, POST | /quiz, /quiz/answers | Quiz | M1 |
| POST | /events | Analytics | M1 |
| POST, GET | /classes, /classes/{id}/progress | Tạo/lấy lớp và tiến độ | M1 |
| POST | /classes/join, /classes/{id}/leave | Vào/rời lớp bằng mã | M1 |
| GET | /classes/{id}/students/{uid} | Chi tiết học viên trong lớp | M1 |
| PATCH | /classes/{id} | Thu hồi mã, xóa học viên, lưu trữ | M1 |
| GET | /classes/{id}/export.csv | Xuất bảng điểm | M3 |
| POST | /instructor-requests | Gửi yêu cầu làm giảng viên | M1 |
| GET | /plans, /me/subscription | Gói/hạn mức | M1 |
| POST | /me/trial, /coupons/redeem, /orders | mã/đơn | M1 |
| GET | /orders/{id} | Trạng thái đơn | M1 |
| POST | /payments/{provider}/webhook | Webhook (chữ ký) | M1 |
| POST | /waitlist | Danh sách chờ | M1 |
| GET, POST | /admin/scenarios | Danh sách/tạo bản nháp kịch bản | M1 |
| GET | /admin/scenarios/{id}, /admin/scenarios/{id}/diff | Chi tiết/so sánh config | M1 |
| POST | /admin/scenarios/{id}/publish, /admin/scenarios/{id}/rollback | Publish/rollback (tạo version mới) | M1 |
| GET, PATCH | /admin/instructor-requests | Duyệt giảng viên | M1 |
| GET, POST | /admin/coupons, /admin/orders, /admin/orders/{id}/refund | Gói/đơn | M1 |
| GET | /admin/metrics | Số liệu tổng hợp ẩn danh | M1 |
| GET | /health | Health check | M1 |

`GET /runs/{id}/funding?turn_no=` trả các lựa chọn đủ điều kiện + hạn mức. `POST` nhận `{ turn_no, type, amount? }`, chỉ chấp nhận `turn_no = current_turn + 1`; gọi lặp cùng `(turn_no, type)` trả kết quả cũ.

### 10.3 Mã lỗi

`401` chưa đăng nhập · `403` sai vai trò/gói (`plan_required`, `quota_exceeded`) · `404` không tìm thấy/không thuộc quyền · `409` sai `turn_no`/kỳ đã tính · `422` quyết định không hợp lệ (kèm fields; gồm `marketing_cap_exceeded` khi vượt trần marketing) · `429` quá tần suất.

## 11. Yêu cầu phi chức năng và bảo mật

| Hạng mục | Yêu cầu |
|----------|---------|
| Hiệu năng | Tính 1 kỳ ≤ 200ms ở server; trang tải ≤ 3s trên 4G; chịu 200 người đồng thời (k6) |
| Sao lưu | PostgreSQL backup hằng ngày, giữ 7 ngày; diễn tập khôi phục trước M2 và M3 |
| Bảo mật ứng dụng | Argon2id; truy vấn tham số hóa; React escape; CSP; CSRF double-submit; cookie HttpOnly/Secure/SameSite; rate limit; HTTPS + HSTS; kiểm tra quyền sở hữu; secret trong env; không log PII; `npm audit` |
| Phiên | Token 32 byte, hash SHA-256; 7 ngày không hoạt động, tối đa 30 ngày; admin 8 giờ; rotate khi login/đổi quyền |
| Email | Resend qua `EmailProvider`; template vi/en; dev in log; bounce/complaint theo dõi |
| Rate limit | Bảng `rate_limits`; login 5/phút/IP+email; OTP 3/giờ/số+IP; preview 30/phút/user |
| Quyền riêng tư | Chỉ thu email/số điện thoại + tên hiển thị; consent; analytics ẩn danh; xóa tài khoản; **có privacy notice ở M1** (không đợi Beta) |
| Dữ liệu | Audit 12 tháng; analytics 24 tháng; token hết hạn xóa sau 24h; không lưu số thẻ |
| Khả năng truy cập | WCAG 2.1 AA cả hai theme: tương phản, bàn phím, nhãn biểu đồ, focus visible |
| Ngôn ngữ | Song ngữ theo 8.6; CI chặn thiếu khóa |
| Giao diện | Sáng/Tối/System |
| Trình duyệt | 2 phiên bản mới nhất Chrome, Edge, Firefox, Safari |
| Observability | Log JSON có `request_id`, `user_id` (không PII); Sentry ; `/health` |
| Kết nối CSDL |

---

## 12. Kiểm thử và đo lường

### 12.1 Unit (Vitest)

- Golden test 4.6 + 2 biến thể giá + ví dụ gọi vốn 4.7.
- Property test: tất định; `Sales ≤ D`, `Sales ≤ Cap`; cân tiền; tăng giá → D không tăng; tăng marketing → A_eff không giảm; `A∈[0,1]`; equity tổng = 1.
- Event test: từng biến cố, từng phương án, stack/refresh, clamp, EV-02 sales_override, EV-06 capacity.
- Funding test: ARR 0, pre-money sàn, equity 49%, cooldown, RNG cùng kỳ; vốn vào `cash_start` và lãi vay tính trên dư nợ mới.
- Scoring test: bankrupt sớm, n=0..12, D=0, quy tắc 5/6.
- Config schema test: thiếu khóa, sai kiểu, version/hash.

### 12.2 Integration (Vitest + PostgreSQL)

- Đăng ký, login, reset mật khẩu, verify email, CSRF, rate limit.
- Tạo run, draft, preview, gửi kỳ, gửi lặp 409, reload không đổi.
- Gọi vốn đầu kỳ: vốn cộng vào `cash_start`; gọi vốn sau khi đã resolve kỳ đó → 409; gọi lặp cùng `(run_id, turn_no, type)` trả kết quả cũ.
- Xóa tài khoản: PII biến mất, run còn, login không được.
- IDOR: user A gọi run B → 404; admin gọi run cá nhân → 404 (không lộ tồn tại).
- Publish config: run cũ giữ config cũ; publish version mới không ảnh hưởng.
- Webhook lặp, sai chữ ký, sai số tiền.

### 12.3 E2E (Playwright)

- Chơi đủ 12 kỳ → báo cáo.
- Phá sản → báo cáo + điểm chất lượng.
- Gọi vốn vay/thiên thần, accepted/rejected.
- Fork kỳ k → so sánh.
- Admin publish → user thấy version mới.
- Lớp: tạo, join, rời, mất quyền xem.
- Thanh toán sandbox → Pro.
- S04–S10 ở 2 ngôn ngữ × 2 theme + axe.

### 12.4 Cân bằng (bot)

5 chiến lược: cân bằng, giá cao, marketing ồ ạt, tiết kiệm tối đa, gọi vốn sớm; chạy ≥ 100 seed.

### 12.5 Analytics

| Sự kiện | Thuộc tính | Dùng cho |
|---------|------------|----------|
| signup, login_succeeded | method | Tăng trưởng, phương thức |
| run_started | scenario, model, locale, theme | Chơi lại |
| turn_started, turn_submitted | turn_no, thời gian | Hoàn thành kỳ 1 |
| help_opened | màn hình | Mức cần trợ giúp |
| quiz_submitted | điểm | Mức hiểu |
| fork_created, run_restarted | – | Chơi lại |
| run_completed | status, điểm | Tỉ lệ hoàn thành |
| plan_viewed, upgrade_clicked, trial_started, checkout_started, payment_succeeded, waitlist_joined | plan_code, provider, amount | Chuyển đổi Pro |
---

### 15.3 Definition of Done (mỗi hạng mục)

1. Code được review; test xanh trên CI.
2. Tham số mới có trong config + trang Giả định.
3. Chuỗi UI đủ vi/en; nội dung kịch bản đủ vi/en.
4. Không hard-code màu; đúng cả light/dark.
5. Đúng 360px; không lỗi console.
6. Có test cho hành vi mới; không giảm coverage engine.
7. Không log PII/token; không thêm secret vào repo.
8. Mọi FR (đều Must): có test ma trận quyền + IDOR nếu liên quan tài nguyên.


