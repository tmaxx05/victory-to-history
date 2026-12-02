# Startup Simulator – Đặc tả sản phẩm và kỹ thuật (v0.3)

Nhóm 4 · Bản v0.3 ngày 01/12/2026 · Tài liệu chuẩn để build.
Thay thế v0.2 ngày 28/11/2026.

## 0. Thay đổi của v0.3

1. **Chốt toàn bộ 10 quyết định P0** của buổi review v0.2 (xem mục 0.2).
2. **Không còn mức ưu tiên thấp hơn Must.** Mọi hạng mục từng ở mức thấp hơn (kể cả Alpha/Beta) nay là **Must**. Cột “Cổng” chỉ là **thứ tự phát hành** (M1 MVP · M2 Alpha · M3 Beta), không phải mức ưu tiên. Mọi hạng mục Must phải xong trước v1.0.
3. Sửa 12 mâu thuẫn của v0.2 (xem mục 0.3).
4. Khóa stack kỹ thuật và các lựa chọn từng để mở (mục 8.1).
5. Thêm schema `state`, `effect`, `event`; config kịch bản được **publish thành bản bất biến trong PostgreSQL**.
6. Thêm state machine cuối kỳ, luật phá sản, luật chấm điểm khi kết thúc sớm.
7. Lộ trình 12 tháng: M1 (T1–4/2027), M2 (T5–8/2027), M3 (T9–12/2027), v1.0 cuối 2027.

### 0.1 Quy ước “Must + Cổng”

- **Must**: bắt buộc cho v1.0. Không cắt khỏi sản phẩm.
- **M1 – MVP**: bắt buộc trong tháng 1–4/2027.
- **M2 – Alpha**: bắt buộc trong tháng 5–8/2027.
- **M3 – Beta**: bắt buộc trong tháng 9–12/2027.
- Không dùng mức ưu tiên nào khác ngoài Must. Nếu một việc chưa làm ở M1, nó vẫn là Must và có cổng M2/M3.

> **Hệ quả cần biết:** v0.2 có 31 FR Must, 20 FR ở mức thấp hơn và 1 FR chưa từng là Must. v0.3 nâng **toàn bộ 52 FR gốc lên Must**, trong đó 20 FR chuyển sang M2/M3 và FR-106 nâng lên Must-M3; đồng thời thêm các FR mới cho quyết định P0. Không thể nhét tất cả vào 8 sprint MVP. Vì vậy v0.3 giữ 8 sprint MVP cho nhóm FR Must-M1 và đưa phần còn lại vào M2/M3. Đây là cách duy nhất để “tất cả là Must” mà lộ trình còn khả thi.


## 1. Mục tiêu và phạm vi

### 1.1 Mục tiêu

Web app cho sinh viên và người mới khởi nghiệp điều hành startup ảo theo kỳ (1 kỳ = 1 tháng), thấy hệ quả quyết định, hiểu vì sao, và chơi lại với chiến lược khác.

Vòng lặp lõi: **Chọn chiến lược → Chạy mô phỏng → Xem kết quả → Nhận giải thích → Điều chỉnh → Thử lại.**

### 1.2 Nền tảng

- Web app Next.js + JavaScript, dữ liệu PostgreSQL.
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

### 1.4 Phạm vi theo cổng phát hành

| Cổng | Nội dung | Thời gian |
|------|----------|-----------|
| **M1 – MVP** | Tài khoản email; xác minh email; reset mật khẩu; song ngữ; sáng/tối; 1 kịch bản đồ uống; 12 kỳ; wizard; quyết định giá/marketing/nhân sự/vận hành/chất lượng; engine; 8 biến cố; KPI + cảnh báo; gọi vốn (tự tài trợ, vay, thiên thần); giải thích; báo cáo + điểm; chơi lại; trang Giả định; admin publish bằng script | T1–4/2027 |
| **M2 – Alpha** | Fork/what-if; so sánh 2 run; kịch bản 2 (cửa hàng trực tuyến); quiz; analytics; B2B đầy đủ; Google + số điện thoại; Free/Pro + dùng thử + mã ưu đãi + thanh toán sandbox; admin UI publish kịch bản; duyệt giảng viên; audit log | T5–8/2027 |
| **M3 – Beta** | Lớp học + dashboard giảng viên; kịch bản 3; thanh toán thật; xuất PDF/CSV; nhắc hết hạn; TOTP admin; RLS cho runs/turns | T9–12/2027 |
| **Ngoài phạm vi v1.0** | Giấy phép tổ chức (để v1.1); dự báo kinh doanh thực; tiền thật quy mô lớn; thuế chi tiết; app mobile gốc; AI tư vấn; nhiều người chơi; bảng xếp hạng; quỹ VC | – |

> **Must nghĩa là gì?** Mọi dòng trong M1/M2/M3 đều là Must cho v1.0. Không có mục nào được phép bỏ. Cột cổng chỉ nói thứ tự làm.

---

## 2. Người dùng và user story

### 2.1 Vai trò

| Vai trò | Mục tiêu | Quyền chính | Cổng |
|---------|----------|-------------|------|
| Người chơi (student) | Học bằng cách làm | Tạo run, chơi, xem báo cáo của mình | M1 |
| Giảng viên (instructor) | Dùng trong lớp | Tạo lớp, phát mã, xem tiến độ/điểm học viên trong lớp | M3 |
| Quản trị nội dung (admin) | Duy trì kịch bản, gói, người dùng | Quản lý kịch bản/bản dịch, duyệt giảng viên, xem số liệu ẩn danh; **không đọc run cá nhân** | M2 |

### 2.2 User story (tất cả là Must)

| ID | Là một… tôi muốn… | Cổng |
|----|-------------------|------|
| US-01 | Người chơi: đăng ký bằng email và bắt đầu chơi trong 3 phút | M1 |
| US-02 | Người chơi: chọn kịch bản và dựng startup (sản phẩm, khách hàng, mô hình B2C; B2B mở ở M2, đội ngũ, chi phí khởi động) | M1/M2 |
| US-03 | Người chơi: mỗi kỳ đặt giá, marketing, nhân sự, vận hành rồi chạy mô phỏng | M1 |
| US-04 | Người chơi: thấy KPI và cảnh báo trước khi quyết định | M1 |
| US-05 | Người chơi: đọc lời giải thích vì sao có kết quả đó | M1 |
| US-06 | Người chơi: xử lý biến cố bằng lựa chọn có đánh đổi | M1 |
| US-07 | Người chơi: gọi vốn hoặc từ chối và thấy hệ quả (tiền mặt, sở hữu) | M1 |
| US-08 | Người chơi: xem báo cáo cuối với điểm bền vững, mục tiêu, chất lượng quyết định | M1 |
| US-09 | Người chơi: quay lại kỳ k, đổi quyết định và so sánh hai nhánh | M2 |
| US-10 | Người chơi: làm quiz ngắn để kiểm tra mức hiểu | M2 |
| US-11 | Giảng viên: tạo lớp, xem tiến độ và điểm học viên | M3 |
| US-12 | Quản trị: chỉnh tham số kịch bản và xuất bản phiên bản mới | M2 |
| US-13 | Người chơi: đăng ký/đăng nhập bằng Google hoặc số điện thoại | M2 |
| US-14 | Người chơi: dùng thử Pro, xem hạn mức, nâng cấp và thanh toán sandbox | M2 |
| US-15 | Giảng viên: xuất bảng điểm CSV của lớp | M3 |
| US-16 | Admin: duyệt yêu cầu làm giảng viên và quản lý gói/mã/đơn | M2 |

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

### 4.2 State schema (đầy đủ)

```js
State = {
  turn_no: 1,                         // 1..12
  product_key: 'juice',              // 'juice' | 'tea'; quyết định M, p_ref, cogs
  cash: 70000000,
  debt: 0,                            // cache; nguồn sự thật là loan_schedule
  loan_schedule: [                    // từng khoản vay
    { id, principal, remaining, rate, installments_left, next_due_turn }
  ],
  receivable: 0,                      // B2B; B2C = 0
  share_AR: 0,                        // B2B = 0.4; B2C = 0
  business_model: 'B2C',              // 'B2C' | 'B2B'
  staff: 2,
  staff_pending: 0,                   // vào làm kỳ sau
  awareness: 0.05,
  equity_player: 1.0,
  equity_investors: [],               // { round_id, pct }
  price_last: 35000,
  quality_last: 0.60,
  marketing_last: { social:0, campus:0, ecommerce:0, kol:0 },
  rd_last: 0,
  message_last: 'health',
  history: [                          // tối đa 12 phần tử
    { turn, revenue, gross_profit, opex, net_profit, cash_end, burn,
      gross_margin, marketing_total, rd, price, quality, staff, fixed_cost,
      unmet_ratio, runway, awareness, funding_action }
      // funding_action: { type, amount, accepted } | null
  ],
  active_effects: [                   // xem 4.3
    { id, source_event, type, value, remaining_turns,
      stack_rule, applies_from }
  ],
  funding: {
    angel_rounds: [],
    cooldowns: { loan: 0, angel: 0 }, // số kỳ còn phải chờ
    last_funding_turn: null            // kỳ gần nhất đã dùng hành động gọi vốn
  },
  flags: {
    distress: false,                  // cash < 0 ở kỳ trước
    insolvent_turns: 0               // số kỳ liên tiếp cash < 0
  },
  config_version: 'healthy-drink@1',
  engine_version: '1.0.0'
}
```

### 4.3 Effect schema và decisions

```js
Effect = {
  id: 'EV-03-A',
  source_event: 'EV-03',
  type: 'f_event' | 'cogs_mult' | 'q_delta' | 'capacity_flat' | 'capacity_pct'
      | 'a_delta' | 'a_mult' | 'salary_mult' | 'rent_mult'
      | 'staff_delta' | 'staff_pending_delta'
      | 'price_delta' | 'price_override' | 'sales_override',
  value: 0.85,
  remaining_turns: 2,
  stack_rule: 'stack' | 'refresh' | 'max' | 'min',
  applies_from: 'start' | 'after_decisions'
}
```

- Mặc định `stack_rule = 'refresh'`: gặp lại thì làm mới thời hạn, không nhân dồn.
- `stack`: với hệ số nhân (`cogs_mult`, `a_mult`, `salary_mult`, `rent_mult`) thì nhân dồn; với đại lượng cộng (`q_delta`, `a_delta`, `capacity_flat`, `capacity_pct`, `staff_delta`, `price_delta`) thì cộng dồn. `max`/`min`: giữ giá trị lớn nhất/nhỏ nhất và làm mới thời hạn.
- `remaining_turns` giảm 1 sau khi resolve kỳ; effect hết hiệu lực khi về 0.
- `applies_from = 'start'` (mặc định): áp trước khi tính. `after_decisions` dành cho hiệu ứng phát sinh sau khi chốt quyết định (8 biến cố M1 không dùng). Biến cố bất ngờ vẫn áp ở `start`; khác biệt chỉ là UI không báo trước.
- `f_event` và `cogs_mult` được phép `stack` nếu config khai báo; mặc định vẫn `refresh`.
- `capacity_flat` dùng giá trị tuyệt đối (ví dụ +1.800 ly); `capacity_pct` dùng tỉ lệ (ví dụ −0,30).
- `price_delta` cộng vào giá người chơi đã chọn; `price_override` thay bằng giá tuyệt đối. Cả hai clamp về `[15.000, 80.000]` **trước khi** tính `D`.
- `sales_override` đặt thẳng `Sales` sau khi có `D`/`Cap`; không dùng để đổi giá.
- `staff_delta` đổi `staff` ngay trong kỳ; `staff_pending_delta` cộng vào `staff_pending` cho kỳ sau. `staff` luôn clamp ≥ 0.
- Thứ tự áp dụng: `f_event` → `cogs_mult` → `q_delta` → `staff_delta` → `staff_pending_delta` → `capacity_flat` → `capacity_pct` → `a_mult` → `a_delta` → `salary_mult` → `rent_mult` → `price_delta` → `price_override` → `sales_override`.
- Clamp sau mỗi bước: `A∈[0,1]`, `q∈[0,1]`, `Cap≥0`, `price∈[15000,80000]`.

Decisions mỗi kỳ:

| Quyết định | Phạm vi | Ghi chú |
|-----------|---------|---------|
| Giá bán `p` | 15.000–80.000đ, bước 1.000 | Áp dụng ngay trong kỳ |
| Marketing | ≥0 từng kênh: social, campus, ecommerce, kol | Tổng ≤ max(0, 40% tiền mặt đầu kỳ) (trần cứng) |
| Thông điệp | `price` / `health` / `convenience` | Nhân vào `fit_c` |
| Chất lượng nguyên liệu | `basic` / `standard` / `premium` | Đổi q và cogs ngay |
| R&D | 0–10.000.000đ | +q tối đa 0,10 trong kỳ |
| Nhân sự | Tuyển (vào kỳ sau) / cho nghỉ (trả 1 tháng lương) | Công suất = staff × 1.800 |
| Phương án biến cố | Theo từng biến cố | Bắt buộc nếu biến cố báo trước có lựa chọn |
| Gọi vốn (tùy chọn) | Tự tài trợ / vay / thiên thần | Tối đa 1 hành động/kỳ, trước khi chạy kỳ; xem 4.7 |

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

- `M`, `p_ref`, `cogs` lấy từ `config.products[state.product_key]` (sản phẩm đã chọn ở wizard); bảng 4.5 chỉ là mặc định cho nước ép.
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

### 4.5 Tham số mặc định (kịch bản đồ uống, Finance duyệt)

| Ký hiệu | Giá trị | Ý nghĩa |
|---------|---------|---------|
| Vốn ban đầu | 100.000.000đ | Vốn ảo |
| Chi phí khởi động | 30.000.000đ | Thiết bị 20M + cải tạo 10M; trừ ở kỳ 0 |
| M | 6.000 | Nhu cầu nền tối đa/kỳ |
| p_ref | 35.000đ | Giá tham chiếu |
| ε | 1,5 | Co giãn cầu theo giá |
| A khởi đầu | 0,05 | Nhận biết lúc khai trương |
| d | 0,10 | Quên thương hiệu mỗi kỳ |
| k | 0,04 | Hiệu quả marketing |
| eff_c | social 1,0 · campus 0,8 · ecommerce 1,2 · kol 1,5 (±40%) | Hiệu quả kênh |
| cogs_unit | basic 12.000 · standard 15.000 · premium 20.000 | Giá vốn/ly |
| q_tier | 0,40 · 0,60 · 0,85 | Chất lượng theo tier |
| Lương | `salary_per_staff` 7.000.000đ/người/kỳ | |
| cap_per_staff | 1.800 ly/người/kỳ | |
| Thuê | 8.000.000đ/kỳ | |
| Chi phí khác | 2.000.000đ/kỳ | |
| r_loan | 1%/kỳ | Lãi vay |
| overdraft_rate | 2%/kỳ | Lãi tiền mặt âm |
| Nhân viên ban đầu | 2 | |

> Bảng trên là **mặc định cho Nước ép & sinh tố**. Nếu wizard chọn **Trà trái cây & cold brew**: `M 6.500`, `p_ref 32.000`, cogs 11.000/14.000/19.000 (xem 5.2); các tham số còn lại giữ nguyên. `M`, `p_ref`, `cogs` của sản phẩm đã chọn được ghi vào state/config của run.

### 4.6 Golden test (giữ nguyên, đã kiểm tra)

Kỳ 1: tháng 8, `F_season = 1,00`, không biến cố. Vốn sau khởi động 70.000.000đ. Giá 35.000đ; standard (q=0,6; cogs 15.000); 2 nhân viên; marketing 5.000.000đ social (fit 1,0); R&D 0.

> Đây là **test công thức** với `fit_c = 1,0`. Run thật lấy `fit_c` từ bảng 5.2 (ví dụ sinh viên × social = 1,3), nên kết quả sẽ khác; golden test chỉ để khóa công thức và làm tròn.

| Bước | Kết quả |
|------|---------|
| Gain marketing | 0,181269 |
| A_eff | 0,217205 |
| D | 1.381,4 → bán 1.381 |
| Doanh thu | 48.335.000đ |
| COGS | 20.715.000đ |
| Lợi nhuận gộp | 27.620.000đ |
| Opex | 29.000.000đ |
| Lãi ròng | −1.380.000đ |
| Tiền cuối | 68.620.000đ |
| Gross margin | 0,5714 |
| Runway | 49,7 (dùng burn kỳ 1) |
| Awareness | 0,2172 |

Biến thể 1: giá 45.000đ, ε=1,5 → 947 ly, doanh thu 42.615.000đ, lãi ròng −590.000đ.
Biến thể 2: giá 45.000đ, ε=2,2 → 794 ly, doanh thu 35.730.000đ, lãi ròng −5.180.000đ.

Test bổ sung bắt buộc:
- Giá 15.000đ và 80.000đ; marketing 0; staff 0; vay tối đa; EV-03 + EV-04 cùng hiệu lực; kỳ 12; fork giữa chừng.
- `D = M` khi giá rất thấp (kiểm tra trần nhu cầu).
- `cash_end` âm 1 kỳ, sau đó dương lại; âm 2 kỳ → bankrupt.

### 4.7 Gọi vốn

Cửa sổ gọi vốn mở ở **đầu kỳ** (trước khi gửi quyết định) và đóng khi quyết định được gửi. Vốn nhận được cộng vào `cash_start` của kỳ đó.

| Lựa chọn | Mở từ | Cơ chế | Điều kiện |
|----------|-------|--------|-----------|
| Tự tài trợ | Luôn | Không thay đổi gì | – |
| Vay nhỏ | Đầu kỳ 2 (sau kết quả kỳ 1) | Tối đa 50.000.000đ **tổng dư nợ**; lãi 1%/kỳ; trả gốc đều 6 kỳ từ kỳ sau | Gross profit kỳ trước > 0; (runway ≥ 1 **hoặc** `cash_start < 0`); không còn dư nợ |
| Thiên thần | Đầu kỳ 4 (sau kết quả kỳ 3) | 100–300 triệu; định giá theo ARR | Doanh thu TB 3 kỳ ≥ 10 triệu/kỳ; biên gộp > 0 |
| VC | Đầu kỳ 9 | Khóa, chưa build ở v1.0 | – |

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

## 5. Kịch bản M1: startup đồ uống lành mạnh

### 5.1 Bối cảnh và mục tiêu

| Mục | Giá trị |
|-----|---------|
| Bối cảnh | Quầy nước ép, sinh tố, trà trái cây gần ký túc xá/trường đại học ở Hà Nội |
| Thời gian | 12 kỳ, tháng 8 → tháng 7; một run 30–40 phút |
| Vốn | 100.000.000đ; trừ 30.000.000đ khởi động |
| Mục tiêu | Doanh thu kỳ 12 ≥ 90M · bán ≥ 2.500 ly · awareness ≥ 45% · không cạn tiền |
| Mô hình M1 | B2C |
| Mô hình M2 | B2B đầy đủ (khoản phải thu, share_AR) |

### 5.2 Wizard S04 – mapping lựa chọn → tham số

| Bước | Lựa chọn | Tác động |
|------|----------|----------|
| 1. Sản phẩm | Nước ép & sinh tố | `p_ref 35.000`, `M 6.000`, cogs 12/15/20k |
| 1. Sản phẩm | Trà trái cây & cold brew | `p_ref 32.000`, `M 6.500`, cogs 11/14/19k |
| 2. Khách hàng | Sinh viên | Channel fit 1,3 / 1,0 / 0,8 / 1,0; message fit giá 1,2 · sức khỏe 1,0 · tiện lợi 1,0 |
| 2. Khách hàng | Nhân viên văn phòng | Channel fit 0,6 / 1,0 / 1,3 / 1,0; message fit giá 0,9 · sức khỏe 1,1 · tiện lợi 1,2 |
| 3. Mô hình | B2C | `share_AR = 0`; M1 mở |
| 3. Mô hình | B2B | `share_AR = 0,4`; thu tiền kỳ sau; M2 mở |
| 4. Đội ngũ | 2 nhân viên | Cố định ở M1; M2 cho chọn 1–3 |
| 4. Chất lượng | basic / standard / premium | Chỉ là **mặc định**; mỗi kỳ đổi được |
| 5. Chi phí khởi động | Xem lại 30M | Thiết bị 20M + cải tạo 10M; không phân bổ tự do |

Quy tắc:

- Không sang bước sau nếu thiếu lựa chọn bắt buộc.
- B2B hiển thị nhưng khóa ở M1, có nhãn “Mở ở Alpha”.
- Nút Quay lại ở mọi bước; draft wizard lưu theo user.
- Sau bước 5, hiện tóm tắt: loại hình, khách hàng, mô hình, đội ngũ, tiền mặt còn lại 70M.

### 5.3 Mùa vụ

| Kỳ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|----|---|---|---|---|---|---|---|---|---|----|----|----|
| Tháng | 8 | 9 | 10 | 11 | 12 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| F_season | 1,00 | 1,15 | 1,05 | 1,00 | 0,95 | 0,90 | 0,70 | 1,00 | 1,05 | 1,10 | 1,05 | 0,90 |

- Kỳ 2: tựu trường; kỳ 7: Tết; kỳ 10: mùa nóng.
- Tết được **mô hình hóa** ở kỳ 7, không phụ thuộc ngày thực. Nếu muốn chính xác theo năm, thêm `start_year` ở v0.4; v1.0 không làm.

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

Luật rút:

- Kỳ 1–2: không có biến cố ngẫu nhiên.
- Mỗi kỳ: tối đa **1 biến cố lịch + 1 biến cố ngẫu nhiên**.
- Biến cố lịch luôn xảy ra; không dùng RNG.
- Biến cố ngẫu nhiên kiểm tra theo thứ tự `EV-03 → EV-04 → EV-05 → EV-06 → EV-07 → EV-08`; dừng ở lần thành công đầu.
- Điều kiện đánh giá trên `state_start`, trừ khi config ghi `source: 'after_decisions'`.
- Biến cố `advance`: hiện ở đầu kỳ, bắt buộc chọn phương án trước khi gửi (trừ EV-02, xem dưới).
- Biến cố `surprise`: rút ở đầu kỳ nhưng chỉ hiện và áp dụng ở màn kết quả; không có lựa chọn.
- `duration` tính cả kỳ hiện tại; `refresh` làm mới thời hạn, không cộng dồn.

**Xác suất thực tế** (khi mọi điều kiện đều đúng):

| Biến cố | Xác suất danh nghĩa | Xác suất vô điều kiện |
|---------|---------------------|------------------------|
| EV-03 | 20% | 20,0% |
| EV-04 | 15% | 12,0% |
| EV-05 | 10% | 6,8% |
| EV-06 | 12% | 7,3% |
| EV-07 | 8% | 4,3% |
| EV-08 | 8% | 4,0% |
| Không có biến cố ngẫu nhiên | – | ≈ 45,6% |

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

> **Không còn mức thấp hơn Must.** Mọi FR dưới đây là **Must** cho v1.0. Cột “Cổng” chỉ là thứ tự phát hành.

### 6.1 Tài khoản, gói dịch vụ, ngôn ngữ, giao diện

| ID | Yêu cầu | Ưu tiên | Cổng | Tiêu chí chấp nhận |
|----|---------|---------|------|---------------------|
| FR-01 | Đăng ký/đăng nhập email + mật khẩu; tick đồng ý thu thập dữ liệu | Must | M1 | Mật khẩu ≥ 8 ký tự; Argon2id; email trùng báo lỗi rõ; chưa tick không tạo được tài khoản |
| FR-02 | Đăng xuất, đổi mật khẩu, xóa tài khoản | Must | M1 | Xóa = soft-delete + xóa PII; run giữ dạng giả danh; phiên bị hủy ngay |
| FR-03 | Quên mật khẩu qua email | Must | M1 | Token băm, hết hạn 30 phút, dùng một lần; email gửi qua `EmailProvider` |
| FR-04 | Chuyển ngôn ngữ Việt/Anh | Must | M1 | Nút ở header mọi màn hình; URL `/vi` `/en`; đổi giữa chừng không mất draft, không tính lại kết quả; nhớ cookie + `users.locale` |
| FR-05 | Mọi nội dung đủ hai ngôn ngữ | Must | M1 | UI, kịch bản, biến cố, giải thích, quiz, trang Giả định; CI báo lỗi nếu thiếu khóa |
| FR-06 | Sáng/Tối/Theo hệ thống | Must | M1 | Mặc định theo hệ thống; nhớ lựa chọn; không nháy sai màu |
| FR-07 | Tương phản và biểu đồ đúng cả hai theme | Must | M1 | Chữ ≥ 4,5:1; biểu đồ đổi màu không reload; cảnh báo có biểu tượng, không chỉ màu |
| FR-08 | Định dạng số/tiền/ngày theo ngôn ngữ | Must | M1 | vi: 35.000đ, 48,3 triệu; en: 35,000 VND, 48.3 million; luôn VNĐ |
| FR-09 | Xác minh email | Must | M1 | Token một lần, hết hạn 24h; chưa xác minh vẫn chơi được nhưng nhắc ở Cài đặt |
| FR-10 | Chọn kịch bản, tạo run mới | Must | M1 | Seed sinh bằng crypto, lưu cố định; mở lại đúng kỳ |
| FR-11 | Wizard dựng startup 5 bước | Must | M1 | Đủ 5 bước theo 5.2; không sang bước thiếu; có Quay lại; draft lưu |
| FR-12 | Tóm tắt startup trước kỳ 1 | Must | M1 | Hiện loại hình, khách hàng, mô hình, đội ngũ, tiền mặt còn lại |
| FR-13 | Đăng nhập/đăng ký Google (OIDC + PKCE) | Must | M2 | Chỉ nhận email `email_verified=true`; kiểm state/nonce; không tự gộp tài khoản |
| FR-14 | Đăng nhập bằng số điện thoại (OTP) | Must | M2 | E.164; mã 6 số, hết hạn 5 phút, tối đa 5 lần thử; 3 mã/giờ/số và /IP; captcha |
| FR-15 | Liên kết/gỡ phương thức đăng nhập | Must | M2 | Phải xác thực lại; không gỡ được phương thức cuối |
| FR-16 | Gói Free/Pro, hạn mức, dùng thử, mã ưu đãi | Must | M2 | Theo bảng 6.7; kiểm ở server; 403 `plan_required`/`quota_exceeded`; hết hạn không xóa dữ liệu |
| FR-17 | Thanh toán sandbox + webhook | Must | M2 | Chữ ký hợp lệ; webhook lặp không tạo thêm gói; số tiền tính ở server |
| FR-18 | Admin quản lý gói/mã/đơn/hoàn tiền | Must | M2 | Danh tính che bớt; mọi thao tác ghi `audit_logs` |
| FR-19 | Màn hình Gói & nâng cấp; danh sách chờ | Must | M2 | Hiện hạn mức còn lại theo bảng 6.7, quyền lợi Pro, nút nâng cấp; ghi nhận waitlist |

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
| FR-80 | Giảng viên tạo lớp + mã tham gia | Must | M3 | Mã 6–8 ký tự, hết hạn 14 ngày, thu hồi được |
| FR-81 | Dashboard tiến độ lớp | Must | M3 | Kỳ hiện tại, điểm, cảnh báo từng học viên; chỉ lớp của mình |
| FR-82 | Xuất bảng điểm CSV | Must | M3 | Chỉ tên trong lớp + điểm; không PII |
| FR-83 | Học viên vào/rời lớp | Must | M3 | Thông báo rõ giảng viên thấy gì; rời lớp mất quyền xem ngay |
| FR-90 | Kịch bản bằng config có phiên bản | Must | M1 | Publish thành `scenario_versions` bất biến; run cũ giữ bản cũ |
| FR-91 | Mặc định từ chối ở mọi Route Handler | Must | M1 | Mỗi endpoint khai báo vai trò; thiếu khai báo → CI fail |
| FR-92 | Truy cập theo quyền sở hữu | Must | M1 | Truy vấn kèm `user_id`/`instructor_id`; không thuộc quyền → 404 |
| FR-93 | Yêu cầu làm giảng viên | Must | M2 | Admin duyệt; đổi vai trò; hủy phiên cũ; audit |
| FR-94 | Chơi cá nhân hoặc trong lớp | Must | M3 | Run cá nhân không hiện với giảng viên |
| FR-95 | Quản lý lớp | Must | M3 | Thu hồi mã, xóa học viên, lưu trữ lớp |
| FR-96 | Nhật ký kiểm toán | Must | M2 | Đủ hành động mục 6.6; không chứa PII/nội dung quyết định |
| FR-97 | Admin publish/diff/rollback kịch bản | Must | M2 | Publish tạo version mới; diff config; rollback không sửa version cũ |
| FR-98 | CSRF double-submit | Must | M1 | Cookie `csrf_token` + header; login/register cũng kiểm |
| FR-99 | Rate limit dùng chung | Must | M1 | Bảng `rate_limits`; login 5/phút/IP+email; OTP 3/giờ/số+IP |
| FR-100 | Xóa tài khoản kiểu tombstone | Must | M1 | Ẩn email/tên; giữ `user_id`; không cascade xóa run |
| FR-101 | Health + observability | Must | M1 | `/health`; log có request id; không log mật khẩu/token |
| FR-102 | TOTP cho admin | Must | M3 | Bắt buộc với admin; secret mã hóa; có backup code |
| FR-103 | RLS cho runs/turns | Must | M3 | Bật ở Beta; `app.user_id` mỗi transaction; test IDOR vẫn xanh |
| FR-106 | Nhắc hết hạn gói | Must | M3 | Trước 3 ngày qua email/SMS; không tự gia hạn |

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
| Dùng thử Pro | `trial_7d` | 0đ | 7 ngày | Một lần/tài khoản; cần số điện thoại hoặc Google đã xác minh |
| Startup Lab | `startup_lab` | 149.000đ/tháng (dự kiến) | – | Chưa bán ở Alpha; chỉ thẻ “Sắp ra mắt” + waitlist |

| Tính năng | Free | Pro |
|-----------|------|-----|
| Kịch bản | 1 (đồ uống lành mạnh) | Tất cả kịch bản đã publish |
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
- Mobile-first từ 360px; bảng quyết định → accordion trên điện thoại.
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
| S04 | Wizard 5 bước | Theo 5.2 | M1 |
| S05 | Dashboard kỳ | Kỳ, tháng, tiền mặt, runway, KPI, biểu đồ, cảnh báo, banner biến cố | M1 |
| S06 | Bảng quyết định | 4 tab + thanh tóm tắt + Chạy kỳ | M1 |
| S07 | Hộp thoại biến cố | Mô tả, phương án, đánh đổi | M1 |
| S08 | Kết quả kỳ | Lãi lỗ, dòng tiền, KPI, giải thích, Kỳ tiếp/Gọi vốn | M1 |
| S09 | Gọi vốn | Thẻ lựa chọn, mô phỏng pha loãng | M1 |
| S10 | Báo cáo cuối | Điểm, biểu đồ, bài học, Chơi lại; quiz ở M2 | M1/M2 |
| S11 | So sánh 2 run | Bảng KPI, biểu đồ chồng | M2 |
| S12 | Lớp học (giảng viên) | Danh sách học viên, tiến độ, xuất CSV | M3 |
| S13 | Trang Giả định | Tham số, công thức, giới hạn — sinh từ config | M1 |
| S14 | Admin – Kịch bản | Publish, diff, rollback | M2 |
| S15 | Admin – Giảng viên | Duyệt/từ chối yêu cầu | M2 |
| S16 | Admin – Gói & đơn | Plans, coupons, orders, refund | M2 |
| S17 | Cài đặt tài khoản | Phương thức đăng nhập, ngôn ngữ, theme, xóa tài khoản | M1/M2 |
| S18 | Gói & nâng cấp | Hạn mức, Pro, dùng thử, mã ưu đãi | M2 |
| S19 | Lớp của tôi (học viên) | Nhập mã, trạng thái lớp | M3 |
| S20 | Thanh toán | Chuyển cổng, trạng thái đơn | M2 |

---

## 8. Kiến trúc kỹ thuật

### 8.1 Công nghệ (đã khóa)

| Lớp | Lựa chọn | Ghi chú |
|-----|----------|---------|
| Framework | Next.js 16.x (App Router), JavaScript + JSDoc + `checkJs` | Pin phiên bản cụ thể ở S0; không chuyển TypeScript |
| Runtime | Node.js 22 LTS | Pin trong `.nvmrc` và Docker |
| CSDL | PostgreSQL 16 | `pg` (node-postgres), migration SQL |
| Xác thực | Tự viết phiên + bảng `sessions` | Argon2id: memory 64MB, time 3, parallelism 1; session token 32 byte, hash SHA-256 |
| Song ngữ | `next-intl`, `/vi` `/en`, `messages/*.json` | API nằm ngoài `[locale]` |
| Theme | CSS variables + `next-themes` | `:root` và `[data-theme=dark]` |
| Validation | Zod | Schema dùng chung client/server |
| Biểu đồ | **Recharts** | Đọc màu từ CSS variables; re-render khi đổi theme |
| Config | YAML (`yaml`) → publish JSONB | `scenario_versions` là nguồn chạy thật |
| Kiểm thử | Vitest + Playwright | Unit engine, integration API, E2E |
| Chất lượng | ESLint, Prettier, GitHub Actions | lint + unit + E2E + `npm audit` |
| Dev | Docker Compose (app + PostgreSQL) | |
| Triển khai | **Vercel + Neon** (M1/M2) | Beta có thể chuyển VPS Docker nếu cần kiểm soát dữ liệu |
| Email | **Resend** qua `EmailProvider` | Dev in ra log; đổi provider không sửa business logic |
| Rate limit | Bảng `rate_limits` trong PostgreSQL | Không dùng in-memory vì serverless |
| Lỗi/observability | Sentry (M2) + log JSON có `request_id` | Không log PII/token |

### 8.2 Cấu trúc thư mục

```
startup-simulator/
├─ app/
│  ├─ [locale]/
│  │  ├─ layout.js  page.js
│  │  ├─ (auth)/
│  │  ├─ scenarios/  runs/[id]/
│  │  ├─ settings/  plans/  classes/
│  │  ├─ admin/          # admin cũng nằm dưới [locale] để phủ song ngữ
│  │  └─ assumptions/
│  └─ api/v1/
├─ lib/
│  ├─ engine/        # THUẦN: simulator, demand, finance, events, funding, kpi, scoring, explainer, rng, config
│  ├─ services/      # runService, turnService, fundingService
│  ├─ repo/          # pg queries
│  ├─ auth/          # session, csrf, password, rateLimit
│  ├─ config/        # load, validate, publish YAML → JSONB
│  ├─ validation/    # Zod schemas
│  └─ i18n/
├─ messages/         # vi.json, en.json
├─ styles/           # tokens.css
├─ config/scenarios/ # healthy-drink.v1.yaml
├─ migrations/
├─ tests/
└─ docs/
```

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

### 9.2 DDL bổ sung (rút gọn)

```sql
CREATE TABLE scenario_versions (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code          TEXT NOT NULL,
  version       INT  NOT NULL,
  config_json   JSONB NOT NULL,
  config_hash   TEXT NOT NULL,
  published_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_by  BIGINT REFERENCES users(id),
  is_active     BOOLEAN NOT NULL DEFAULT false,
  UNIQUE (code, version)
);

CREATE UNIQUE INDEX scenario_versions_one_active
  ON scenario_versions (code) WHERE is_active;

CREATE TABLE turn_drafts (
  run_id        BIGINT NOT NULL REFERENCES runs(id) ON DELETE CASCADE,
  turn_no       SMALLINT NOT NULL,
  decisions_json JSONB NOT NULL,
  event_choices_json JSONB NOT NULL DEFAULT '{}',
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (run_id, turn_no)
);

CREATE TABLE password_reset_tokens (
  id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash TEXT NOT NULL UNIQUE,
  expires_at TIMESTAMPTZ NOT NULL,
  used_at    TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE email_verification_tokens (
  id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash TEXT NOT NULL UNIQUE,
  expires_at TIMESTAMPTZ NOT NULL,
  used_at    TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rate_limits (
  key          TEXT NOT NULL,
  window_start TIMESTAMPTZ NOT NULL,
  count        INT NOT NULL DEFAULT 0,
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (key, window_start)
);
```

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
| POST | /auth/totp/setup, /auth/totp/verify | Bật/xác minh TOTP cho admin | M3 |
| GET, POST, DELETE | /me/identities, /me/identities/link, /me/identities/{id} | Liệt kê/liên kết/gỡ phương thức | M2 |
| GET, PATCH, DELETE | /me | Xem/sửa locale, theme; xóa tài khoản | M1 |
| GET | /scenarios, /scenarios/{id} | Danh sách/chi tiết bản đã publish | M1 |
| POST | /runs | Tạo run | M1 |
| GET | /runs, /runs/{id} | Danh sách/chi tiết run | M1 |
| GET, PUT | /runs/{id}/turns/{turn}/draft | Đọc/ghi draft | M1 |
| POST | /runs/{id}/turns/preview | Chi phí cam kết + khoảng tiền mặt | M1 |
| POST | /runs/{id}/turns | Gửi quyết định, nhận TurnResult | M1 |
| GET, POST | /runs/{id}/funding | Xem lựa chọn/gọi vốn cho kỳ hiện tại | M1 |
| GET | /runs/{id}/report | Báo cáo cuối + điểm | M1 |
| POST | /runs/{id}/fork | Tạo run con | M2 |
| GET | /compare?a=&b= | So sánh 2 run | M2 |
| GET, POST | /quiz, /quiz/answers | Quiz | M2 |
| POST | /events | Analytics | M2 |
| POST, GET | /classes, /classes/{id}/progress | Tạo/lấy lớp và tiến độ | M3 |
| POST | /classes/join, /classes/{id}/leave | Vào/rời lớp bằng mã | M3 |
| GET | /classes/{id}/students/{uid} | Chi tiết học viên trong lớp | M3 |
| PATCH | /classes/{id} | Thu hồi mã, xóa học viên, lưu trữ | M3 |
| GET | /classes/{id}/export.csv | Xuất bảng điểm | M3 |
| POST | /instructor-requests | Gửi yêu cầu làm giảng viên | M2 |
| GET | /plans, /me/subscription | Gói/hạn mức | M2 |
| POST | /me/trial, /coupons/redeem, /orders | Dùng thử/mã/đơn | M2 |
| GET | /orders/{id} | Trạng thái đơn | M2 |
| POST | /payments/{provider}/webhook | Webhook (chữ ký) | M2 |
| POST | /waitlist | Danh sách chờ | M2 |
| GET, POST | /admin/scenarios | Danh sách/tạo bản nháp kịch bản | M2 |
| GET | /admin/scenarios/{id}, /admin/scenarios/{id}/diff | Chi tiết/so sánh config | M2 |
| POST | /admin/scenarios/{id}/publish, /admin/scenarios/{id}/rollback | Publish/rollback (tạo version mới) | M2 |
| GET, PATCH | /admin/instructor-requests | Duyệt giảng viên | M2 |
| GET, POST | /admin/coupons, /admin/orders, /admin/orders/{id}/refund | Gói/đơn | M2 |
| GET | /admin/metrics | Số liệu tổng hợp ẩn danh | M2 |
| GET | /health | Health check | M1 |

`GET /runs/{id}/funding?turn_no=` trả các lựa chọn đủ điều kiện + hạn mức. `POST` nhận `{ turn_no, type, amount? }`, chỉ chấp nhận `turn_no = current_turn + 1`; gọi lặp cùng `(turn_no, type)` trả kết quả cũ.

### 10.3 Mã lỗi

`401` chưa đăng nhập · `403` sai vai trò/gói (`plan_required`, `quota_exceeded`) · `404` không tìm thấy/không thuộc quyền · `409` sai `turn_no`/kỳ đã tính · `422` quyết định không hợp lệ (kèm fields; gồm `marketing_cap_exceeded` khi vượt trần marketing) · `429` quá tần suất.

### 10.4 Ví dụ gửi kỳ 1 (giữ nguyên golden test)

```json
POST /api/v1/runs/12/turns
{
  "turn_no": 1,
  "decisions": {
    "price": 35000,
    "quality_tier": "standard",
    "rd_spend": 0,
    "marketing": { "social": 5000000, "campus": 0, "ecommerce": 0, "kol": 0 },
    "message": "health",
    "hires": 0,
    "fires": 0
  },
  "event_choice": null
}
```

```json
200
{
  "turn_no": 1,
  "status": "resolved",
  "financials": {
    "revenue": 48335000, "cogs": 20715000, "gross_profit": 27620000,
    "opex": 29000000, "interest": 0, "net_profit": -1380000,
    "cash_start_pre": 70000000, "funding": 0, "cash_start": 70000000,
    "receipts": 48335000, "payments": 49715000, "cash_end": 68620000
  },
  "kpis": { "gross_margin": 0.5714, "runway": 49.7, "awareness": 0.2172 },
  "factors": { "A_eff": 0.217205, "F_price": 1.0, "F_quality": 1.06,
               "F_season": 1.0, "F_event": 1.0, "D": 1381.4, "sales": 1381 },
  "explanations": [ { "id": "EXP-00", "params": {}, "impact": 0 } ],
  "warnings": [],
  "next": { "turn_no": 2, "pre_events": ["EV-01"], "funding_window": ["loan"] }
}
```

---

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
| Giao diện | Sáng/Tối/System theo 8.7 |
| Trình duyệt | 2 phiên bản mới nhất Chrome, Edge, Firefox, Safari; từ 360px |
| Observability | Log JSON có `request_id`, `user_id` (không PII); Sentry M2; `/health` |
| Kết nối CSDL | Dùng pooler của Neon; giới hạn pool; transaction ngắn |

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

Ngưỡng chấp nhận:

- Không chiến lược nào thắng > 40%.
- Chiến lược cân bằng thắng 25–40%.
- Marketing ồ ạt phá sản ≥ 60%.
- Tỉ lệ phá sản lần đầu của người mới: 20–35% (chốt sau playtest).
- Không có seed nào bất khả thi hoặc âm vô hạn.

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

### 12.6 Chỉ số cổng Alpha

| Chỉ số | Định nghĩa | Mục tiêu |
|--------|------------|----------|
| Hoàn thành kỳ 1 không trợ giúp | Gửi kỳ 1 cùng phiên, `help_opened ≤ 2` / số bắt đầu | ≥ 70% |
| Hiểu vì sao lãi/lỗ | Đúng quiz sau kỳ 1 | ≥ 60% |
| Chơi lại trong 7 ngày | `run_started` hoặc `fork_created` lần 2 / số bắt đầu | ≥ 40% |

---

## 13. Lộ trình

### 13.1 Tổng quan

| Giai đoạn | Thời gian | Nội dung | Cổng ra |
|-----------|-----------|----------|---------|
| S0 | T11–12/2026 | Chốt spec v0.3; repo, CI, Docker, schema, wireframe, Excel mẫu, khảo sát | Spec + repo xanh |
| M1 – MVP | T1–4/2027 (S1–S8) | Các FR Must-M1; 1 kịch bản; 12 kỳ; auth email; i18n; theme; engine; 8 biến cố; funding; scoring; report | 3 người ngoài chơi xong |
| M2 – Alpha | T5–8/2027 (A1–A8) | Fork/compare; quiz; analytics; kịch bản 2; B2B; Google/phone; Free/Pro; admin publish; audit | 100–150 người Alpha |
| M3 – Beta | T9–12/2027 (B1–B8) | Lớp học; dashboard giảng viên; kịch bản 3; thanh toán thật; PDF/CSV; TOTP; RLS | v1.0 |

### 13.2 Chuyển các hạng mục trước đây ở mức thấp hơn thành Must

| Hạng mục | Cổng mới |
|----------|----------|
| FR-03 quên mật khẩu | M1 |
| FR-70/71 fork + so sánh | M2 |
| FR-72 quiz | M2 |
| FR-73 analytics | M2 |
| FR-80/81 lớp học + dashboard | M3 |
| FR-93 yêu cầu giảng viên | M2 |
| FR-94/95 chơi trong lớp + quản lý lớp | M3 |
| FR-96 audit log | M2 |
| FR-13 Google (v0.2: FR-97) | M2 |
| FR-14 số điện thoại (v0.2: FR-98) | M2 |
| FR-15 liên kết phương thức (v0.2: FR-99) | M2 |
| FR-16/17/18 gói Free/Pro, thanh toán, admin gói (v0.2: FR-100..FR-103, FR-105) | M2 |
| FR-19 màn hình Gói & nâng cấp (v0.2: FR-104) | M2 |
| FR-106 nhắc hết hạn gói | M3 |
| US-09..US-16 | M2/M3 |

> Không còn hạng mục nào ở mức thấp hơn Must. FR-106 được nâng luôn lên Must-M3 để bảng không còn ngoại lệ.
>
> **FR mới của v0.3 (không có trong v0.2):** FR-09 xác minh email, FR-27 autosave draft, FR-74 B2B đầy đủ, FR-75 xuất PDF/CSV, FR-82 xuất CSV lớp, FR-83 vào/rời lớp, FR-98 CSRF, FR-99 rate limit, FR-100 tombstone, FR-101 health, FR-102 TOTP, FR-103 RLS. Đây là các FR bắt buộc bổ sung để đóng lỗ hổng P0, không phải FR chuyển từ mức thấp hơn.
>
> Các số **FR-104/FR-105 chỉ là số cũ của v0.2**, không tồn tại trong bảng FR v0.3; chúng được gộp vào FR-16..FR-19.

### 13.3 Sprint M1 (giữ 8 sprint)

| Sprint | Đầu ra | Chủ trì |
|--------|--------|---------|
| S1 | Engine v0 + golden test; PostgreSQL; auth; khung phân quyền; i18n; tokens; schema config; publish script | IT-1, IT-3, IT-2 |
| S2 | Marketing/awareness/capacity; API runs/turns/draft/preview; wizard S04 | IT-1, IT-2 |
| S3 | Dashboard; S06; S08; biểu đồ | IT-2, IT-1 |
| S4 | EventEngine + 8 biến cố; S07; nội dung | IT-1, IT-2 |
| S5 | Funding + S09 | IT-1, Finance-2 |
| S6 | Explainer; scoring; S10; S13 | IT-1, IT-2 |
| S7 | Test biên; bot; ma trận quyền; bảo mật; a11y; mobile; rà dịch | IT-3 + cả nhóm |
| S8 | Sửa lỗi; staging; backup; demo; tuyển Alpha | IT-3, Marketing |

---

## 14. Rủi ro và quyết định

### 14.1 Quyết định đã chốt

| Câu hỏi | Quyết định | Người chốt | Ngày |
|---------|------------|------------|------|
| ORM hay pg thuần | `pg` + migration SQL | IT-3 | 01/12/2026 |
| Auth.js hay tự viết | Tự viết phiên + bảng `sessions` | IT-3 | 01/12/2026 |
| TypeScript | Không; JS + JSDoc + `checkJs` | IT-3 | 01/12/2026 |
| Deploy | Vercel + Neon cho M1/M2; xem lại VPS ở M3 | IT-3 | 01/12/2026 |
| Chart lib | Recharts | IT-2 | 01/12/2026 |
| Email | Resend qua adapter | IT-3 | 01/12/2026 |
| Rate limit | PostgreSQL `rate_limits` | IT-3 | 01/12/2026 |
| Config publish | M1 script; M2 admin UI | IT-3 + Finance-2 | 01/12/2026 |
| Guest mode | Không có trong v1.0 | Nhóm | 01/12/2026 |
| Thuế | Không có trong v1.0 | Finance-2 | 01/12/2026 |
| B2B | Must-M2 | Nhóm | 01/12/2026 |
| Dịch | Marketing chủ trì; Finance duyệt thuật ngữ; 1 người rà cuối | Marketing | 01/12/2026 |

### 14.2 Còn mở (có owner + hạn)

| Câu hỏi | Owner | Hạn |
|---------|-------|-----|
| Nhà cung cấp SMS | IT-3 + Finance-2 | A1 (T5/2027) |
| Cổng thanh toán | IT-3 + Finance-2 | A1 |
| Hồ sơ pháp lý/thuế/hóa đơn | Finance-2 | trước thanh toán thật (M3) |
| Hosting Beta (Vercel hay VPS) | IT-3 | B1 (T9/2027) |
| Ngưỡng cân bằng cuối | Finance-1 + IT-1 | S7 |
| Phiên bản Next/Node chính xác | IT-3 | S0 |

### 14.3 Rủi ro chính

| Rủi ro | Giảm thiểu |
|--------|------------|
| Mô hình lệch thực tế/khó cân bằng | Bot từ S2; Finance duyệt; công khai giả định |
| Phân bổ marketing dồn về kênh có eff/fit cao nhất | Bot so sánh; nếu lệch, thêm phí tối thiểu mỗi kênh hoặc giảm `k` theo kênh |
| R&D bị lấn át (10M cho ~5,7% nhu cầu) | Theo dõi tỉ lệ chọn trong bot/playtest; điều chỉnh `rd_max_bonus` hoặc thêm hiệu ứng trễ |
| Vay 1%/kỳ quá rẻ | Theo dõi đòn bẩy; điều chỉnh lãi, hạn mức hoặc điều kiện |
| Mục tiêu bám A≈0,45, giá 25–35k, 2 nhân viên | Bot + playtest; nới mục tiêu hoặc đổi tham số nếu tỉ lệ thắng quá thấp |
| Phạm vi Must tăng | Cổng M1/M2/M3; khóa FR; thay đổi phải qua nhóm |
| Finance khó đọc code | YAML + trang Giả định sinh tự động + Excel mẫu |
| Giải thích chung chung | Mẫu gắn số liệu; thử 5 sinh viên trước Alpha |
| Lộ PII | Thu tối thiểu; tombstone; audit; test IDOR |
| Dịch thiếu/lệch | CI so khóa; Finance duyệt thuật ngữ |
| Theme tối sai tương phản | Tokens; axe; ảnh Playwright |
| Sai số float | Chỉ server; 1e-9; golden; engine_version |
| OTP/thanh toán bị lạm dụng | Captcha; rate limit; chữ ký; idempotency |
| Không kịp 8 sprint | Buffer S8; nếu trễ, dời hạng mục sang M2 nhưng vẫn giữ Must, không cắt |

---

## 15. Phụ lục

### 15.1 Config kịch bản (rút gọn, đã bổ sung)

```yaml
scenario: healthy-drink
version: 1
name: { vi: Quầy đồ uống lành mạnh, en: Healthy Drink Stand }
turns: 12
start_month: 8
products:
  juice:   { p_ref: 35000, M: 6000, cogs: { basic: 12000, standard: 15000, premium: 20000 } }
  tea:     { p_ref: 32000, M: 6500, cogs: { basic: 11000, standard: 14000, premium: 19000 } }
initial:
  cash: 100000000
  startup_cost: 30000000
  staff: 2
  awareness: 0.05
market:
  elasticity: 1.5
  awareness_decay: 0.10
  marketing_k: 0.04
  season: [1.00, 1.15, 1.05, 1.00, 0.95, 0.90, 0.70, 1.00, 1.05, 1.10, 1.05, 0.90]
  cap_demand_at_M: true
product:
  quality_tier:
    basic:    { q: 0.40 }
    standard: { q: 0.60 }
    premium:  { q: 0.85 }
  rd_max_bonus: 0.10
channels:
  social:    { eff: 1.0 }
  campus:    { eff: 0.8 }
  ecommerce: { eff: 1.2 }
  kol:       { eff: 1.5, variance: 0.40 }
costs:
  salary_per_staff: 7000000
  capacity_per_staff: 1800
  rent: 8000000
  other: 2000000
  overdraft_rate: 0.02
loan:  { max_total: 50000000, rate: 0.01, term: 6, opens_turn: 2 }
angel:
  min: 100000000
  max: 300000000
  opens_turn: 4
  min_pre_money: 200000000
  min_avg_revenue: 10000000
  max_equity_per_round: 0.49
goals:
  revenue_last_turn: 90000000
  sales_last_turn: 2500
  awareness: 0.45
events:
  - id: EV-03
    kind: random
    announce: advance
    from_turn: 3
    probability: 0.20
    duration: 2
    stack_rule: refresh
    condition: null
    options:
      - id: A
        label: { vi: Giảm 5.000đ so với giá đã chọn, en: Cut price by 5,000 VND from chosen price }
        effects: [ { type: price_delta, value: -5000 }, { type: f_event, value: 1.00 } ]
      - id: B
        label: { vi: Thêm 3.000.000đ marketing, en: Add 3,000,000 VND marketing }
        effects: [ { type: f_event, value: 0.93 } ]
        cost: 3000000
      - id: C
        label: { vi: Bỏ qua, en: Ignore }
        effects: [ { type: f_event, value: 0.85 } ]
  # EV-01, EV-02, EV-04..EV-08 khai báo cùng schema
scoring:
  weights: { sustain: 40, goals: 30, decision: 30 }
  sustain: { cash_positive: 10, runway_3: 10, avg_profit_3: 20 }
  goals: { revenue: 15, sales: 10, awareness: 5 }
  rules: 6
  badges:
    sustainable: 30
    growth_mom: 0.10
    growth_revenue: 60000000
```

### 15.2 Thuật ngữ

Giữ nguyên bảng v0.2: run, seed, fork, golden test, burn rate, runway, biên gộp, CAC, MoM, ARR, pre-money, pha loãng, locale, design token. Bổ sung:

- **Cổng (gate):** mốc phát hành M1/M2/M3; không phải mức ưu tiên.
- **Scenario version:** bản config bất biến đã publish.
- **Tombstone:** bản ghi user đã xóa PII, giữ khóa để run không mồ côi.
- **Draft:** quyết định đang nhập, chưa resolve.
- **Distress:** đang có tiền mặt âm 1 kỳ.

### 15.3 Definition of Done (mỗi hạng mục)

1. Code được review; test xanh trên CI.
2. Tham số mới có trong config + trang Giả định.
3. Chuỗi UI đủ vi/en; nội dung kịch bản đủ vi/en.
4. Không hard-code màu; đúng cả light/dark.
5. Đúng 360px; không lỗi console.
6. Có test cho hành vi mới; không giảm coverage engine.
7. Không log PII/token; không thêm secret vào repo.
8. Mọi FR (đều Must): có test ma trận quyền + IDOR nếu liên quan tài nguyên.

### 15.4 Checklist trước khi bắt đầu S1

- [ ] Spec v0.3 được cả nhóm ký.
- [ ] 12 quyết định ở 14.1 có trong repo `docs/decisions.md`.
- [ ] Schema `state/effect/event/config` được review bởi IT-1 + Finance-1.
- [ ] Golden test chạy được bằng Vitest trước khi có UI.
- [ ] `scenario_versions` + publish script chạy được ở local.
- [ ] CI có lint, unit, E2E skeleton, `npm audit`.
- [ ] Wireframe S04–S10 + S13 được duyệt.
- [ ] Bảng Excel mẫu khớp công thức 4.4.
- [ ] 3 chỉ số cổng Alpha có dashboard đo được.
- [ ] Kế hoạch tuyển 100–150 người Alpha được duyệt.
